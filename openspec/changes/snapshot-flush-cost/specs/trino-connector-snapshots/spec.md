# trino-connector-snapshots

## ADDED Requirements

### Requirement: Per-query snapshot flush cost is measured under a query-heavy default-mode workload

The connector's default snapshot read-mode SHALL have its per-query memtable-flush /
SSTable-creation rate **measured** under a query-heavy workload, so the operational cost is a known
number rather than an assumption. The measurement SHALL run on the #2289 field-repro harness stack
(Cassandra + Sidecar + cqlite-flight + Trino), against a field-shaped table, and SHALL record the
flush / SSTable-creation count attributable to a fixed number of default-mode queries. The measured
number SHALL be recorded in the connector documentation. The measurement SHALL use a real signal from
the running stack (e.g. `nodetool tablestats` SSTable/flush deltas or on-disk SSTable-generation
count) and SHALL NOT fabricate or estimate the count.

This requirement holds regardless of which mitigation the owner selects — it is the number that
justifies the mitigation (or the accept-the-cost decision).

#### Scenario: Baseline flush count scales with query count in default mode

- **GIVEN** the #2289 field-repro stack with a field-shaped table and `cqlite.read-mode=snapshot`
  (per-query snapshots, no reuse)
- **WHEN** the harness issues K default-mode `SELECT` queries against that one table on a single node
- **THEN** the harness measures and reports the resulting flush / SSTable-creation count from a real
  stack signal (not a fabricated number)
- **AND** the measured count is on the order of one flush per query per host (≈ K), confirming the
  operational cost is real and query-rate-proportional
- **AND** the measured number is recorded in the connector documentation.

#### Scenario: The measurement is single-node-adjudicable

- **WHEN** the flush-rate measurement runs on the single-node Docker stack
- **THEN** it produces a valid flush-count result without requiring the 3-node kit
- **AND** the harness step documents that single-node suffices for the flush-count metric because this
  measurement does not depend on multi-node placement (#2227), which single-node cannot adjudicate.

### Requirement: Snapshot reuse bounds the flush rate and is opt-in (recommended mitigation — Option 1)

When enabled, the connector SHALL reuse an existing snapshot for the same `(host, keyspace, table)`
across queries that arrive within a configured freshness window, instead of creating a fresh snapshot
per query — reducing the flush rate to at most one flush per window per table per host. Reuse SHALL be
**opt-in and default-off**: with the window disabled (unset / blank / zero), the connector's behavior
SHALL be byte-identical to today's one-snapshot-per-query path and the #2305 point-in-time semantics
SHALL be unchanged. Reuse SHALL compose with the #2227 per-replica-host model (the reuse decision is
per host).

> **Owner-selectable at Seam 1.** This requirement specifies the *recommended* mitigation (Option 1:
> snapshot reuse within a freshness window). If the owner selects Option 2 (flight-side
> `nodetool --skip-flush`) or accept-the-cost, this requirement is replaced by the selected
> mechanism's behavior (Option 2: flush-free flight-side creation) or dropped (accept-the-cost); the
> measurement and documentation requirements in this spec are unchanged in every case.

#### Scenario: Reuse disabled is the default and unchanged

- **GIVEN** a connector configuration with the reuse window unset (or blank / zero)
- **WHEN** two distinct queries scan the same table on the same host in snapshot mode
- **THEN** each query creates its own per-query snapshot (`cqlite-<queryId>`), exactly as today
- **AND** no reuse-related behavior, snapshot name, or config is engaged (the default path is
  unchanged).

#### Scenario: Two queries within the window share one snapshot (one flush, not two)

- **GIVEN** a connector configuration with a reuse window W set and a snapshot TTL ≥ W
- **WHEN** two queries scan the same `(keyspace, table)` on the same host, both within one window W
- **THEN** the first query creates the window-bucketed snapshot (one Sidecar `PUT`, one flush) and the
  second query reuses it with **no additional Sidecar `PUT`** (no second flush)
- **AND** both queries' tickets name the same reused snapshot, so both read the same immutable file set.

#### Scenario: A later window takes a fresh snapshot

- **GIVEN** the reuse window W is set and a query created a snapshot in window N
- **WHEN** a query for the same table arrives in a later window (> W later)
- **THEN** it does NOT reuse window N's snapshot and creates a fresh window-bucketed snapshot (a new
  flush), bounding staleness to at most W.

#### Scenario: Reuse composes with the #2227 per-host fan-out

- **GIVEN** the reuse window is set and a multi-host scan whose splits fan out across replica hosts
- **WHEN** a snapshot already exists within the window on some hosts but not others
- **THEN** each host is decided independently: hosts with a live in-window snapshot reuse it (no PUT),
  hosts without one create it (per-host, fail-closed on a required primary as #2227/#2241 specify)
- **AND** the reuse cache key includes the host, so a reuse hit on one host never suppresses a needed
  create on another.

### Requirement: Reuse cannot leak snapshots and its staleness is bounded and observable

When snapshot reuse is enabled, the connector SHALL guarantee that reused snapshots are eventually
reclaimed and that the staleness the operator opted into is both bounded by the window and observable.
Enabling reuse SHALL require a non-blank snapshot TTL (reuse depends on the TTL backstop as its
primary reaper, since a shared window snapshot outlives any single query's cleanup); a configuration
enabling reuse with the TTL disabled SHALL fail closed at catalog load with an actionable error.

#### Scenario: Reuse without a TTL fails closed at config load

- **GIVEN** a catalog configuration that enables the reuse window but sets `cqlite.snapshot-ttl` blank
  (disabled)
- **WHEN** the connector loads the configuration
- **THEN** it rejects the configuration at load time with an actionable error naming both properties
  and explaining that reuse requires a TTL backstop to reclaim shared window snapshots
- **AND** no query runs against the invalid configuration.

#### Scenario: A reused snapshot is not deleted by an individual query's cleanup

- **GIVEN** reuse is enabled and two queries in one window share a reused snapshot on a host
- **WHEN** the first query completes and its per-query cleanup runs
- **THEN** cleanup does NOT delete the shared reuse-named snapshot (the second query still reads it)
- **AND** the shared snapshot is reclaimed by the TTL backstop after it falls out of use.

#### Scenario: The staleness of a reused read is bounded by the window and observable

- **GIVEN** reuse is enabled with window W and a query reuses an existing in-window snapshot
- **WHEN** that query runs
- **THEN** the data it reads is point-in-time as of at most W ago (never staler than the window)
- **AND** the query exposes an observable signal distinguishing a freshly-created snapshot from a
  reused one (so an operator can see the staleness they opted into) — reuse never silently relaxes the
  default point-in-time contract.

### Requirement: The chosen mitigation (or accept-the-cost decision) is documented in the connector docs

The connector documentation (`trino-connector/README.md`) SHALL document the outcome of this change:
the selected mitigation and its operator-facing controls, or — if the owner selects accept-the-cost —
an explicit statement that the per-query flush cost is accepted, with the measured rate. The
documentation SHALL sit alongside the existing #2305 read-mode semantics note and SHALL NOT contradict
the accepted point-in-time semantics (it bounds or accepts the *operational* cost, not the read
semantics).

#### Scenario: Reuse mitigation is documented with its staleness bound

- **GIVEN** the owner selected the snapshot-reuse mitigation
- **WHEN** a reader consults the connector README "Read mode" / "Snapshot lifecycle" section
- **THEN** it documents the reuse-window property, its default (off), the required TTL relationship,
  the bounded staleness (≤ window), and the measured flush-rate reduction
- **AND** it explicitly states that the default (reuse off) preserves the #2305 point-in-time
  semantics unchanged.

#### Scenario: Accept-the-cost is documented with the measured rate

- **GIVEN** the owner instead selected accept-the-cost
- **WHEN** a reader consults the connector README read-mode section
- **THEN** it explicitly states that per-query snapshot flush cost is accepted operational behavior in
  default snapshot mode, cites the measured flush rate from the #2289 harness, and points to `live`
  mode as the no-flush alternative for cost-sensitive workloads.
