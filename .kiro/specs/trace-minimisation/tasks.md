# Implementation Plan

Blocked on the `fault-injection` replay gate — schedule-driven replay must be
exact before a shrink result means anything. Gate — the election split-brain
shrinks from hundreds of faults to under ten, and the minimised schedule still
reproduces the same failure.

- [ ] 1. Implement `ShrinkResult`
    - Frozen dataclass with schedule, run count, `minimal` flag, and before/after fault and step counts
    - _Requirements: 2.3, 2.4, 5.1_

- [ ] 2. Implement the naive shrinking loop
    - Verify the original schedule reproduces; raise `IrreproducibleFailureError` if not
    - One-at-a-time removal, accepting a removal only when `failed_same_way` against the original failure signature
    - Iterate passes to a fixpoint, snapshotting each pass with `list(current)`
    - Do not implement binary partitioning over subsets
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.6, 1.8_

- [ ] 3. Add the final confirming run
    - Re-run the minimised schedule and assert the same failure signature
    - Raise `IrreproducibleFailureError` rather than return an unverified schedule
    - _Requirements: 1.5, 6.3_

- [ ] 4. Add bounds and single-pass mode
    - `max_runs` and a wall-clock budget, both checked inside the inner loop
    - Return the best schedule found so far with `minimal=False` on a bounded stop
    - `single_pass=True` attempts each removal once without iterating to a fixpoint
    - _Requirements: 2.1, 2.2, 2.3, 3.1, 3.2_

- [ ] 5. Add shrinker progress output
    - One rate-limited line per accepted removal showing the falling fault count and the run number
    - A closing line with final count, run count, and elapsed time
    - Legible at an ordinary terminal font size
    - _Requirements: 2.5_

- [ ] 6. Write the two-bug test
    - A system with two distinct invariant violations reachable from one seed
    - Assert the minimised schedule still violates the **original** invariant
    - This is the most important test in the spec — it proves the shrinker does not drift to a different bug
    - _Requirements: 6.4_

- [ ] 7. Write the remaining shrinker tests
    - Known-minimum synthetic system: assert exactly the three necessary faults survive
    - Every returned schedule reproduces, over a sweep of seeds
    - Non-failing input raises `IrreproducibleFailureError`
    - Both bounds stop the shrinker and set `minimal=False`
    - The same seed and schedule yield an identical minimised schedule across runs
    - _Requirements: 1.5, 1.6, 1.7, 2.1, 2.2, 2.3_

- [ ] 8. Implement deterministic payload rendering
    - `__whittle_repr__` hook, then dataclass, then `NamedTuple`, then structural rendering of primitives and containers with sorted dict keys and sorted sets
    - Opaque fallback of `Name(<opaque>)`
    - Never call default `repr` on a user object
    - Write the payload rendering test covering all five cases
    - _Requirements: 4.5, 4.6_

- [ ] 9. Implement the trace line renderer
    - Fixed columns: virtual time, step number, event kind, participants, payload, fault marker
    - Column widths computed from the run's own maxima
    - Mark fault-bearing lines with the fault kind
    - _Requirements: 4.1, 4.2, 4.4_

- [ ] 10. Implement the failure block
    - Violated invariant, virtual time, step, seed
    - Node states in sorted identifier order with aligned fields
    - A copy-pasteable replay command
    - _Requirements: 4.3, 5.3_

- [ ] 11. Implement compact mode
    - Only fault-bearing steps plus a configurable surrounding window
    - Elided ranges rendered as `... N steps ...`
    - _Requirements: 4.7_

- [ ] 12. Write renderer determinism tests
    - Two runs of one seed produce byte-identical rendered traces
    - A checked-in golden trace file guards against drift across platforms
    - _Requirements: 4.8_

- [ ] 13. Implement before-and-after reporting
    - Fault and step counts before and after shrinking
    - Full minimised trace when short enough to read whole
    - Write the minimised schedule to a file and re-run from that file alone
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

- [ ] 14. Document the guarantees
    - Greedy, local minimum not global — stated in `docs/limitations.md`
    - Decision-point drift rejects candidates rather than silently accepting them
    - _Requirements: 6.1, 6.2_

- [ ] 15. Verify the minimisation gate
    - The election split-brain shrinks from hundreds of faults to under ten
    - The minimised schedule reproduces the same invariant violation
    - Shrinking a ~300-fault schedule completes in under 30 seconds
    - _Requirements: 1.5, 2.6, 5.1_
