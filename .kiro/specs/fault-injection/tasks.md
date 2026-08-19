# Implementation Plan

Depends on `deterministic-core`. Gate — a seeded run with drops, delays, and a
partition replays byte-identically from the seed alone, and also replays
identically from its recorded schedule. This is the load-bearing gate: the
shrinker cannot be built until it passes.

- [ ] 1. Implement `FaultPolicy`
    - Frozen dataclass with the fields and defaults from the design
    - `no_faults()` constructor with every probability at zero
    - Validate probabilities and bound pairs in `__post_init__`, raising `InvalidPolicyError`
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5_

- [ ] 2. Implement `DecisionKey` and `Fault`
    - Frozen, ordered dataclasses with primitive fields only
    - Sorted `participants` tuple; integer `magnitude`
    - _Requirements: 6.2, 7.7_

- [ ] 3. Implement `FaultSchedule`
    - Immutable container with `lookup`, `without`, `subset`, `__iter__`, `__len__`
    - `to_text` / `from_text` with fixed field order, sorted keys, integers only
    - Write tests: round-trip equality, `without` removes exactly one and preserves order, subsetting preserves order
    - _Requirements: 6.1, 6.3, 6.4, 6.5, 6.6_

- [ ] 4. Implement `SimNetwork` decision points
    - Per-kind ordinal counters incremented at every decision point regardless of outcome
    - RNG-driven mode: draw in the fixed order drop, duplicate, delay
    - Schedule-driven mode: look the key up, apply the recorded fault exactly, deliver normally on a miss, never consult the RNG for fault decisions
    - _Requirements: 2.1, 2.7, 7.2, 7.3, 7.4, 7.6, 7.7, 8.2_

- [ ] 5. Implement message faults
    - `drop`: no delivery event, fault recorded
    - `delay`: delivery at `now + drawn`, magnitude recorded
    - `duplicate`: two delivery events with independent latencies
    - No fault: delivery at `now + base_latency`
    - Write per-fault occurrence tests over a bounded seed sweep
    - _Requirements: 2.2, 2.3, 2.4, 2.5, 8.4_

- [ ] 6. Write the reordering test
    - Find a seed where two messages sent A-then-B are delivered B-then-A
    - Assert the observation rather than assuming delay implies reorder
    - _Requirements: 2.6_

- [ ] 7. Implement partitions
    - Split sorted node identifiers into two disjoint groups from the RNG
    - Hold an active `Partition` record with a healing time
    - Enforce the split at **delivery** time, not send time
    - Record the fault with both sorted group memberships and the healing time
    - Write the partition boundary test from the design
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5, 3.6_

- [ ] 8. Change the run signature to take node factories
    - `run` accepts a mapping of node identifier to a zero-argument factory
    - Restart constructs a genuinely fresh instance so volatile state cannot leak
    - Update the core spec's tests and any existing callers
    - _Requirements: 4.1, 4.5_

- [ ] 9. Implement crash and restart
    - Crash: clear volatile state and pending timers, set `running` false, retain the durable store, enqueue a restart, record the fault
    - Deliveries to a crashed node are dropped at delivery time and recorded
    - Restart: fresh instance, durable store reattached, `on_start` called, fault recorded
    - A crash decision against an already-crashed node is a no-op
    - Write the durability test: persist, crash, restart, assert durable survives and volatile does not
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7_

- [ ] 10. Thread the schedule through the runtime
    - `run` gains an optional `schedule` parameter passed to `SimNetwork`
    - Confirm `Context` itself is unchanged — the seam holds
    - _Requirements: 7.1_

- [ ] 11. Verify the replay-under-faults gate
    - A seeded run with drops, delays, and a partition produces byte-identical trace output across two RNG-driven runs
    - The same seed re-run in schedule-driven mode with its recorded schedule produces byte-identical trace output
    - Assert sorted iteration everywhere an RNG draw depends on node order
    - **Do not begin `trace-minimisation` until this passes.** The shrinker's entire correctness argument rests on a candidate schedule producing the run it describes; if replay is not exact, every shrink result is unfounded.
    - _Requirements: 7.5, 8.1, 8.3_

- [ ] 12. (Optional) Implement clock skew
    - Per-node offsets drawn once at run start in sorted order
    - `ctx.now` returns global time plus offset; the queue orders by true time
    - Trace renders true time with skew reported separately
    - Optional: no bundled example depends on clock skew to surface its bug
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_
