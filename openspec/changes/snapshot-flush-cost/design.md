# Design — snapshot read-mode flush cost mitigation (issue #2306)

## Context

`cqlite.read-mode=snapshot` is the default (#2105). The connector's per-query snapshot lifecycle is:

- **Create** at split planning (`CqliteFlightSplitManager.getSplits`, `CqliteFlightSplitManager.java:66`)
  via `SnapshotManager.snapshotFor` (`SnapshotManager.java:82`), memoized per
  `(queryId, host, keyspace, table)` so re-planning never double-PUTs (`createOnHost`,
  `SnapshotManager.java:145`). The snapshot name is deterministic: `cqlite-<queryId>`
  (`snapshotName`, `SnapshotManager.java:239`).
- **PUT** via `SidecarClient.createSnapshot` → `PUT .../snapshots/{name}[?ttl=…]`
  (`SidecarClient.java:82,111-116`). The endpoint accepts **only** `?ttl=` — no `skipFlush`
  (verified on #2305).
- **Clean up** best-effort at query end (`SnapshotManager.cleanup`, `SnapshotManager.java:209`, called
  from `CqliteFlightMetadata.cleanupQuery:113`), with a `cqlite.snapshot-ttl` (default `6h`,
  `CqliteFlightConfig.java:48`) backstop against leaks.

Because Cassandra flushes the memtable on snapshot creation, and the connector creates one snapshot
**per query** (deterministic name keyed on `queryId`), the flush count scales directly with query
arrival rate — the operational cost this change bounds.

## Recommended design: opt-in snapshot reuse within a freshness window (Option 1)

### The knob

A new connector property `cqlite.snapshot-reuse-window` (default **`0` / blank = disabled** → today's
exact one-snapshot-per-query behavior; semantics unchanged unless the operator opts in). When set to a
duration (Cassandra-style `Ns`/`Nm`/`Nh`, the same grammar as `cqlite.snapshot-ttl`), a snapshot
already created for a `(host, keyspace, table)` within the window is **reused** by a later query
instead of taking a fresh one.

### Where it lives

`SnapshotManager` today keys memoization on `queryId` (`created: Map<queryId, Map<SnapshotKey, …>>`,
`SnapshotManager.java:61`) and names snapshots `cqlite-<queryId>`. Reuse changes two things and
nothing else in the split/ticket path:

1. **Snapshot identity becomes window-bucketed, not per-query.** The reuse-eligible name is
   `cqlite-reuse-<keyspace>-<table>-<windowEpoch>` where `windowEpoch = floor(now / window)`, so all
   queries in one window and one table share one snapshot per host. Per-query mode (window disabled)
   keeps `cqlite-<queryId>` verbatim — no behavior change on the default path.
2. **Memoization key drops `queryId`** when reuse is on: the cache is keyed on
   `(host, keyspace, table, windowEpoch)`, so a second query in the same window resolves the existing
   future with **no new PUT** (the same off-lock, fail-closed `createOnHost` mechanism, unchanged).

Everything downstream is untouched: the split manager still stamps the returned name into every
ticket (`CqliteFlightSplitManager.java:82-83`), the Rust producer still resolves
`<table-dir>/snapshots/<name>/` (`cqlite-flight/src/producer.rs`), and #2227's per-replica-host
fan-out still applies (the reuse cache is per-host, so each host's snapshot is reused independently).

### Cleanup / lifecycle under reuse

Per-query cleanup (`cleanup(queryId)`) must NOT delete a reused snapshot another in-flight query still
reads. Under reuse:

- **The `cqlite.snapshot-ttl` backstop becomes the primary reaper** for reuse-named snapshots — a
  window-bucketed snapshot is left to expire via TTL (it is shared and outlives any single query), so
  `cleanup` skips reuse-named snapshots and only deletes per-query (`cqlite-<queryId>`) ones. This is
  why reuse **requires a non-blank TTL**: config validation fails closed if reuse is enabled with the
  TTL disabled (otherwise reuse would leak snapshots indefinitely).
- TTL SHOULD be ≥ the reuse window so a snapshot survives its whole window of readers; config
  validation warns (not fails) if `ttl < window`.

### Staleness bound (the #2305 semantics interaction)

A reused snapshot is stale by **at most the reuse window** relative to a fresh per-query snapshot. This
is a *bounded, opt-in, documented* relaxation of the #2305 point-in-time-incl-memtable guarantee:

- **Default (window disabled): zero relaxation** — every query gets its own fresh snapshot; #2305
  semantics hold exactly.
- **Window enabled**: the read is "point-in-time as of ≤ window ago." The bound is explicit
  (the configured window), documented in the README next to the #2305 semantics note, and
  **observable**: the ticket / a query-completion signal reports whether the snapshot was freshly
  created or reused-with-age-N so an operator can see the staleness they opted into. This never
  silently violates the default contract — it is a knob the operator turns on with eyes open.

### Why it beats the alternatives

- **vs. Option 2 (flight-side nodetool/JMX `--skip-flush`)**: Option 2 removes the flush entirely with
  no staleness cost, but requires nodetool/JMX in the flight image and a rework of the #2227 per-host
  addressing to per-host JMX reachability + auth — a large architectural change mid-field-program.
  Option 1 ships in one connector class with no image or topology change.
- **vs. Option 3 (upstream Sidecar `skipFlush`)**: Option 3 is the cleanest eventual fix (add
  `?skipFlush=true` to the existing PUT — a one-line connector change once upstream ships it) with zero
  semantic cost, but the upstream merge + release + field-image adoption timeline is outside our
  control and cannot gate a scoped issue. Recommend filing it as the durable follow-up.
- **vs. accept-the-cost**: valid if the measured flush rate turns out operationally tolerable — which
  is precisely why the measurement (below) is a first-class requirement and gates the decision.

## Measurement plan (acceptance) — hosted on the #2289 harness

The #2289 field-repro harness (`trino-connector/docker/field-repro.sh` +
`field-repro-snapshot.sh`) already brings up the Cassandra + Sidecar + cqlite-flight + Trino compose
stack, loads field-shaped data (`loadtest.keyvalue`, ≥100k partitions), and issues Sidecar snapshot
PUTs on the exact `createSnapshot` HTTP route. This change adds a **flush-rate measurement step**
(not a new harness): run a query-heavy default-mode workload (N sequential/parallel `SELECT`s against
one table) and measure the resulting flush / tiny-SSTable creation count on the Cassandra node.

- **Signal source**: `nodetool tablestats <ks>.<table>` "SSTable count" / flush count deltas across
  the workload, and/or the on-disk SSTable-generation count under the table data dir (the harness
  already inspects data/snapshot dirs — `field-repro-snapshot.sh` records listings). Use whatever the
  local stack exposes; no fabricated signal (the #2289 discipline).
- **Baseline vs. mitigated**: measure flush count for K queries with reuse **disabled** (expect ≈ K
  flushes/table/host) and with reuse **enabled** at window W (expect ≈ K / (queries-per-window)
  flushes — one flush per window, not per query). The delta is the headline acceptance number,
  recorded in the connector docs.
- **Tiering** (#2289): Docker single-node measures the flush-rate reduction; the 3-node kit (#2103)
  is only needed if a multi-node placement interaction (#2227) is suspected — single-node cannot
  adjudicate that, and this change does not change placement, so single-node suffices for the flush
  count.

## Interaction with #2227 (per-replica-host model)

#2227 established that a snapshot PUT is instance-local, so the connector creates the snapshot on
**every** replica host a split reads (per-host fan-out, `SnapshotManager.snapshotFor` /
`availableHosts`). Reuse composes cleanly: the reuse cache key already includes `host`, so each host's
window-bucketed snapshot is created/reused independently. Fail-closed on a PRIMARY host and
best-effort on fallback-only hosts (#2241) are unchanged — reuse only changes *when* a PUT is skipped
(cache hit within window), never *which* hosts must have the snapshot.

## If the owner picks Option 2 or accept-the-cost

- **Option 2**: the mitigation-behavior requirement below is replaced by a flight-side-creation
  requirement (nodetool/JMX `--skip-flush`, per-host reachability, #2227 rework); the measurement +
  documentation requirements are unchanged (flush rate should then drop to ≈ 0).
- **Accept-the-cost**: the mitigation-behavior requirement is dropped; the measurement requirement
  stands (the number justifies the decision) and the documentation requirement becomes a
  documented-cost note in the connector README. `tasks.md` marks these as the owner-selectable
  branches.
