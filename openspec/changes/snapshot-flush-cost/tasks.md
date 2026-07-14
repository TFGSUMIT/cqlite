# Tasks — snapshot read-mode flush cost mitigation (issue #2306)

> **Seam 1 gate.** The mitigation mechanism is owner-selected at Seam 1. Tasks below assume the
> **recommended Option 1 (snapshot reuse)**; a different selection re-shapes the "Mitigation" section
> only (Option 2 = flight-side `nodetool --skip-flush`; accept-the-cost = drop the Mitigation section,
> keep Measurement + Documentation). The Measurement and Documentation sections are selection-agnostic.

## 1. Measurement (selection-agnostic — always runs)

- [ ] 1.1 Add a flush-rate measurement step to the #2289 field-repro harness path (surface:
  `trino-connector/docker/field-repro.sh` + `field-repro-snapshot.sh`) that issues K default-mode
  `SELECT`s against a field-shaped table and captures the flush / SSTable-creation count from a real
  stack signal (`nodetool tablestats` deltas and/or on-disk SSTable-generation count). No fabricated
  signal.
- [ ] 1.2 Prove the baseline: reuse-disabled run shows ≈ K flushes/table/host (exercises
  *Requirement: Per-query snapshot flush cost is measured* → "Baseline flush count scales" scenario).
- [ ] 1.3 Document that the flush-count metric is single-node-adjudicable and does not need the 3-node
  kit (exercises the "measurement is single-node-adjudicable" scenario).

## 2. Mitigation — Option 1: snapshot reuse (recommended; re-shaped if owner overrides)

- [ ] 2.1 Add `cqlite.snapshot-reuse-window` config (surface: `CqliteFlightConfig` — parse/validate,
  default off/blank/zero). Validate fail-closed: reuse enabled + blank TTL → reject at catalog load
  (exercises the "Reuse without a TTL fails closed at config load" scenario). Warn if `ttl < window`.
- [ ] 2.2 Extend `SnapshotManager` memoization to window-bucketed identity when reuse is on (surface:
  `SnapshotManager.snapshotFor` / `availableHosts` / `snapshotName`): key on
  `(host, keyspace, table, windowEpoch)`, name `cqlite-reuse-<ks>-<table>-<windowEpoch>`; keep
  `cqlite-<queryId>` verbatim when disabled. Exercises "Reuse disabled is the default and unchanged",
  "Two queries within the window share one snapshot", and "A later window takes a fresh snapshot".
- [ ] 2.3 Make `cleanup` skip reuse-named snapshots so an in-flight peer query is never starved; the
  TTL backstop reaps them (surface: `SnapshotManager.cleanup`). Exercises "A reused snapshot is not
  deleted by an individual query's cleanup".
- [ ] 2.4 Confirm reuse composes with the #2227 per-host fan-out — reuse cache key includes host, each
  host decided independently, fail-closed-on-primary unchanged (surface:
  `CqliteFlightSplitManager.getSplits` → `snapshotFor`/`availableHosts`). Exercises "Reuse composes
  with the #2227 per-host fan-out".
- [ ] 2.5 Add the observable freshly-created-vs-reused signal and assert staleness ≤ window (surface:
  the ticket / query-completion signal path). Exercises "The staleness of a reused read is bounded by
  the window and observable".
- [ ] 2.6 Run the harness with reuse enabled at window W; assert flush count drops to ≈ one per window
  (K / queries-per-window), not per query. Record the delta as the acceptance number.

## 3. Documentation (selection-agnostic — always runs)

- [ ] 3.1 Update `trino-connector/README.md` "Read mode" / "Snapshot lifecycle" §: document the
  selected mitigation (reuse-window property, default off, TTL relationship, bounded staleness ≤
  window, measured flush-rate reduction) OR — if accept-the-cost — the accepted-cost note with the
  measured rate and the `live`-mode alternative. Must not contradict the accepted #2305 semantics.
  Exercises the two "documented" scenarios.
- [ ] 3.2 If the owner selects Option 3 (upstream `skipFlush`) as the durable fix, file the
  apache/cassandra-sidecar contribution as a separately-tracked follow-up issue (not gated in this
  change).

## 4. Quality gates (delivery pipeline)

- [ ] 4.1 `--lite` each fix round (summary-file redirect); diff-scoped connector + harness targets.
- [ ] 4.2 rust-reviewer + roborev on the lite-green diff BEFORE the first full gate (review-first).
  Note: the connector is Java (Gradle) — run the connector test suite + harness step as the review's
  wiring evidence alongside any Rust/flight-side change.
- [ ] 4.3 Full `scripts/agent-gate.sh` ONCE, inside flow-closer (paste the `AGENT-GATE SUMMARY`).
- [ ] 4.4 spec-auditor **C** intent audit against `openspec/changes/snapshot-flush-cost/specs/**` —
  every requirement `satisfied` with a public-surface test as evidence (the reuse memoization / config
  path, the observable signal, and the harness-measured flush rate). `unmet`/uncovered blocks merge.
- [ ] 4.5 Final roborev pass clean; merge-on-green (`gh pr merge --squash --delete-branch`).
- [ ] 4.6 `flow-finalize`: `openspec archive snapshot-flush-cost` (sync delta into `openspec/specs/`),
  remove worktree + branch, close #2306 with a traceable comment recording the measured flush rate and
  the selected mitigation.
