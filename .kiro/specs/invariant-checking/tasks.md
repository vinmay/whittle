# Implementation Plan

Built alongside the election example from `example-systems`, since an oracle with
nothing to catch cannot be verified. Gate — sweeping seeds 1..1000 over
`examples/election/` finds the split-brain, and the failing seed replays.

- [ ] 1. Implement `Invariant` and the decorator
    - Frozen dataclass carrying name, predicate, and stride
    - `@whittle.invariant` decorator taking the name from `__name__` by default
    - Reject empty names and duplicate registrations with `DuplicateInvariantError`
    - _Requirements: 1.1, 1.3, 1.4, 1.5_

- [ ] 2. Implement `StateView` and `NodeProxy`
    - `nodes()` returns sorted identifiers
    - `__getitem__` returns a read-only proxy; assignment raises `ReadOnlyViewError`
    - `durable(node_id)` works for crashed nodes; `view[node_id]` raises `NodeCrashedError` for them
    - `running(node_id)` exposes liveness
    - Write tests for read-only enforcement and crashed-node access
    - _Requirements: 1.2, 1.6, 1.7, 2.6_

- [ ] 3. Hook evaluation into the run loop
    - Evaluate all invariants after each dispatched step, in registration order
    - Honour `stride`, defaulting to 1
    - Halt on the first violation; do not continue
    - Catch predicate exceptions and report them as invariant errors, distinct from a returned false
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.7_

- [ ] 4. Implement `Failure`
    - Carry seed, invariant name, step, virtual time, fault schedule, queue history, signature, and rendered node states
    - `summary()` one-liner naming invariant, virtual time, and seed
    - Print the seed in a form directly pasteable into `whittle replay`
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.5_

- [ ] 5. Implement `FailureSignature` and `failed_same_way`
    - Fields: category, invariant name, exception type, node identifier
    - Exclude step, virtual time, and fault count
    - Include the invariant name so shrinking cannot drift to a different bug
    - `failed_same_way` returns false unless both results are failures with equal signatures; a step-limited result never matches
    - Write the signature stability and specificity tests
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6_

- [ ] 6. Implement the sweep driver
    - Ascending seed order; stop at the first failure by default
    - Exhaustive mode collecting signature to lowest failing seed
    - Report seeds run and total steps on a clean sweep
    - Bounded progress reporting — never a line per seed
    - Single-threaded; no parallel map
    - _Requirements: 5.1, 5.2, 5.3, 5.4, 5.5_

- [ ] 7. Write sweep determinism and performance tests
    - The same range reports the same first failing seed across repeated runs
    - 1,000 seeds of the election example complete well under 30 seconds, with a margin generous enough not to be flaky on slow CI
    - _Requirements: 5.6, 5.7_

- [ ] 8. Verify the detection gate
    - Sweeping seeds 1..1000 over `examples/election/` reports a split-brain violation with a seed
    - Replaying that seed reproduces the same failure with the same signature
    - _Requirements: 3.4, 4.1, 5.2, 5.6_
