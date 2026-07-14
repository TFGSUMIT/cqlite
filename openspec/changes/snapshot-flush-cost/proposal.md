# Snapshot read-mode flush cost — bound per-query flush churn (issue #2306)

## Routing

**Design-driven** (OpenSpec + Seam 1). Spun out of #2305 per owner decision (2026-07-09): the
snapshot-mode *semantics* are settled; what remains is an operational-cost mitigation whose
mechanism (connector behavior vs. flight-image architecture vs. upstream contribution) is a
product/architecture call the owner makes at Seam 1. That is exactly the design-driven front door,
not an oracle-pinned bug.

## Problem (grounded)

In the default catalog mode `cqlite.read-mode=snapshot` (#2105), the connector takes a fresh
Cassandra Sidecar snapshot **per query, per table, on every replica host the scan reads**:
`SnapshotManager.snapshotFor` (`SnapshotManager.java:82`) → `SidecarClient.createSnapshot`
(`SidecarClient.java:82`) issues `PUT /api/v1/keyspaces/{ks}/tables/{table}/snapshots/{name}`
(`SidecarClient.java:105-108`). The Sidecar HTTP create-snapshot endpoint exposes **only** `?ttl=`
(`snapshotCreatePath`, `SidecarClient.java:111-116`) — it has **no `skipFlush` parameter** (verified
on #2305 against `ghcr.io/apache/cassandra-sidecar:latest` = 0.5-SNAPSHOT; `skipFlush` exists only at
the JMX layer, in no HTTP handler, in any released version).

Cassandra's snapshot creation flushes the queried table's memtable by design. Therefore **every
default-mode Trino query forces a memtable flush** on the production cluster. Under a query-heavy
workload this produces a stream of tiny SSTables (one flush per query per table per host) and the
compaction churn to reconcile them — a write-amplification side effect of *reads*. This is a real
operational tax on the field cluster (Epic AM #2226), distinct from the read semantics themselves.

## Accepted constraint (from #2305 — NOT re-litigated here)

Snapshot-mode read semantics are **accepted as documented behavior**: a snapshot-mode query is a
per-query, point-in-time read that **includes durable memtable state** (the flush is part of the
point-in-time semantics; connector README "Read mode" §, `trino-connector/README.md:238-250`). Any
mitigation in this change MUST preserve those semantics or bound the deviation explicitly and
visibly. `live` mode (on-disk-only, no snapshot, no flush) is unchanged and out of scope.

## Options evaluated (owner picks the mechanism at Seam 1)

| # | Option | What it changes | Pro | Con / risk |
|---|--------|-----------------|-----|------------|
| 1 | **Snapshot reuse / TTL batching** (connector-side) | `SnapshotManager` reuses a recent snapshot for the same (host, keyspace, table) across queries within a freshness window instead of one-per-query | Ships in our code; no image/upstream dependency; cuts flush count by the query-arrival-rate × window; interacts cleanly with the #2227 per-host model (memoization key extends from per-query to per-window) | **Weakens the point-in-time guarantee**: a reused snapshot is stale by up to the window. Must be opt-in and the staleness bound documented + observable. Adds a reaper/expiry the current per-query design deliberately avoided. |
| 2 | **Flight-side creation via `nodetool snapshot --skip-flush`** | Move snapshot creation off `SidecarClient` (HTTP) into cqlite-flight using nodetool/JMX (`--skip-flush` sets the JMX option) | Eliminates the flush entirely while keeping snapshot isolation and full point-in-time-of-on-disk semantics | Large architectural change: adds nodetool/JMX to the flight image, moves creation off the Sidecar path, and **reworks the #2227 per-replica-host model** (per-host JMX reachability, auth). High blast radius mid-field-program. |
| 3 | **Upstream apache/cassandra-sidecar contribution** | Add `skipFlush` to the HTTP create-snapshot endpoint | Cleanest long-term fix; keeps our architecture identical (just add `?skipFlush=true`) | **We do not control the timeline** — merge + release + field-image adoption is quarters, not this cycle. Cannot be the primary deliverable of a scoped issue. |

## Recommendation

**Option 1 (snapshot reuse / TTL batching), opt-in, as the shippable primary mitigation — and file
Option 3 (upstream skipFlush) as the durable follow-up.** One-line why: it is the only option that
lands entirely in our own connector code this cycle, cuts the flush rate by a tunable factor, and
composes with the existing #2227 per-host memoization — while Option 2's flight-image/JMX rework and
Option 3's external release timeline are both out of a single issue's reach. The point-in-time
weakening is bounded by a configurable freshness window, defaulted OFF (semantics unchanged unless
the operator opts in) and made observable, so #2305's accepted semantics remain the default. Option
3 is the right *eventual* fix (it removes the flush with zero semantic cost) but must be tracked
separately because its timeline is upstream, not ours.

**The owner may override to Option 2, or to "accept the cost" (documented-cost fallback).** The spec
below is written so its measurement + documentation requirements hold regardless of the pick; only
the mitigation-behavior requirement is Option-1-specific and is clearly marked.

## Non-goals

- **Re-litigating flush-on-snapshot semantics.** Accepted on #2305 (owner decision 2026-07-09):
  snapshot mode = point-in-time incl. durable memtable state. This change does not change the
  default read semantics.
- **Changing `live` mode.** No snapshot, no flush there — untouched.
- **Landing the upstream Sidecar `skipFlush` contribution within this issue.** Option 3's timeline is
  upstream; if selected as the durable fix it is a separately-tracked follow-up, not a deliverable
  gated inside this change.
- **Building the #2289 field-repro harness.** This change *uses* that harness to host the flush-rate
  measurement; it does not build or modify it (owned by #2289).
- **Multi-node placement / failover rework** (#2227 / #2241) — this change composes with the existing
  per-host model, it does not redesign it.
- **No pre-`na` format work / no core SSTable parser change** — this is connector-layer only.

## Doctrine impact

- **Connector docs** (`trino-connector/README.md`, "Read mode" + "Snapshot lifecycle" §): document
  the chosen mitigation (the freshness-window knob + its staleness bound, or the accept-the-cost
  decision) and the measured flush-rate result.
- **Website `agents-developing/`**: no doctrine-rule change — this is a connector-behavior change with
  no agent-workflow surface. (Revisit only if the owner picks Option 2 and JMX-in-image becomes a
  standing deployment contract.)
- **No-heuristics / wiring-evidence unaffected**: the mitigation infers nothing from bytes; every
  requirement below is proven by a public-surface test (the snapshot request/memoization path) plus
  the harness-measured flush rate — not a helper-only unit test.

## Definition of done

`scripts/agent-gate.sh` PASS (SUMMARY pasted) + spec-auditor **C** PASS (every requirement satisfied
with a public-surface test as evidence) + roborev clean. The flush-rate acceptance number is measured
via the #2289 harness and recorded in the connector docs. Then archive.
