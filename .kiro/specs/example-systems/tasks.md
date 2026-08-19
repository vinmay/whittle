# Implementation Plan

The election example is built alongside `invariant-checking` and is what its
detection gate is verified against. Tasks 10–15, the lock example, are optional —
a second demonstration of a capability the election example already establishes.

- [ ] 1. Create the election example structure
    - `examples/election/` with `node.py`, `sim.py`, `NOTES.md`
    - Import only the public API from `whittle`, never a submodule
    - _Requirements: 1.4_

- [ ] 2. Implement the election message types
    - Frozen dataclasses `RequestVote`, `VoteGranted`, `Heartbeat`
    - Chosen so trace rendering is stable and readable
    - _Requirements: 1.5_

- [ ] 3. Implement the election node
    - Volatile `role` and `votes_received`; durable `term`
    - `on_start` reloads the durable term and sets a randomised election timeout from `ctx.random()`
    - Election timeout: increment and persist term, become candidate, self-vote, request votes from other nodes in sorted order
    - `RequestVote`: grant when the term is at least ours and we have not voted
    - `VoteGranted`: count to quorum, become leader, send heartbeats
    - `Heartbeat` at a term at least ours: step down
    - Keep it to roughly 80 readable lines
    - _Requirements: 1.1, 1.2, 1.6_

- [ ] 4. Inject the election bug
    - Hold `voted_for` in volatile state only, omitting the `ctx.persist` call
    - Add a clearly-labelled deliberate-bug comment naming the missing call and the one-line fix
    - _Requirements: 2.1, 2.2, 2.3, 2.4_

- [ ] 5. Write the `at_most_one_leader` invariant
    - Five lines or fewer, guarding on `view.running(n)` so crashed nodes are handled explicitly
    - _Requirements: 3.1, 3.2, 3.3, 3.4_

- [ ] 6. Write the election `sim.py`
    - `nodes()` returning three identifier-to-factory entries with correct late binding
    - `workload`, `invariants`, `policy`
    - _Requirements: 1.4, 4.5_

- [ ] 7. Verify the election bug is findable and shrinkable
    - A sweep from seed 0 finds the violation within 1,000 seeds under the default fault policy — no hand-tuned policy
    - The failing run applies on the order of hundreds of faults
    - Shrinking reduces it to fewer than ten faults
    - Record the first failing seed for the documentation
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5_

- [ ] 8. Implement the fixed election variant
    - `node_fixed.py` differing by exactly the one `ctx.persist` line
    - A test asserting a 1,000-seed sweep finds no violation
    - _Requirements: 2.6, 8.4_

- [ ] 9. Write `examples/election/NOTES.md`
    - System description, the bug with its source excerpt, why it is realistic, the command and first failing seed, the minimised trace, the one-line fix, and a plain statement that it is a simplified teaching example
    - Paste the trace from actual output — never hand-write it
    - _Requirements: 2.5, 7.1, 7.3, 7.4_

- [ ] 10. Create the lock example structure
    - `examples/lock/` with `node.py`, `sim.py`, `NOTES.md`
    - _Requirements: 5.1_

- [ ] 11. Implement the lock system
    - Coordinator plus two clients; frozen dataclass messages `AcquireRequest`, `LeaseGranted`, `Renew`
    - Coordinator grants a 3,000 ms lease, persists holder and expiry, and clears the holder on a lease timer
    - Client renews every 1,000 ms
    - Roughly 80 lines; exercises the timer path, not only the message path
    - _Requirements: 5.1, 5.2, 5.3, 5.4_

- [ ] 12. Inject the lock bug
    - The client keeps `held` true regardless of renewal acknowledgement
    - Clearly-labelled deliberate-bug comment naming the missing lease re-check
    - _Requirements: 6.1, 6.2, 6.3, 6.4_

- [ ] 13. Write the `mutual_exclusion` invariant and lock `sim.py`
    - Five lines or fewer, guarding on `view.running(n)`
    - `sim.py` exposing the same four functions
    - _Requirements: 6.5_

- [ ] 14. Verify the lock bug is findable
    - A sweep finds the mutual-exclusion violation within 1,000 seeds under the default policy, driven by a partition rather than a crash
    - Record the first failing seed
    - _Requirements: 6.6_

- [ ] 15. Write `examples/lock/NOTES.md`
    - Same seven-part structure as the election note, trace pasted from real output
    - _Requirements: 7.1, 7.3, 7.4_

- [ ] 16. Summarise both examples in the README
    - What bug each contains and why it is realistic
    - _Requirements: 7.2_

- [ ] 17. Wire the examples into the test suite
    - Per example: bounded sweep finds the expected violation; the documented seed still fails with the same signature; shrinking yields under ten faults
    - Election fixed variant survives 1,000 seeds
    - All of it runs in CI on every commit
    - _Requirements: 8.1, 8.2, 8.3, 8.4, 8.5_

- [ ] 18. Add a trace regeneration script
    - Regenerate the `NOTES.md` trace excerpts from real output so they cannot drift
    - _Requirements: 7.3_
