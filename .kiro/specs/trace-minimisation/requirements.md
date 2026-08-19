# Requirements — Trace Minimisation

## Introduction

This is the capability the project is built around. Handing back a failing seed
reproduces the bug but does not explain it: a 300-fault run tells the engineer
that something in those 300 faults matters, without saying which. Minimisation
reduces that run to the handful of faults that actually cause the failure, and
renders them as a trace a human can read in ten seconds.

Delta debugging operates over the **fault schedule**, never over the raw event
log. The event log is a consequence; the schedule is the cause, and the cause is
what shrinks.

This spec covers `shrink.py` and `trace.py`.

## Glossary

- **Candidate** — a fault schedule derived from the original by removing faults.
- **Reproduces** — a candidate run that fails with the same failure signature as
  the original.
- **Fixpoint** — a pass over the schedule in which no fault could be removed.
- **Minimised schedule** — the schedule at fixpoint.

## Requirements

### Requirement 1 — Shrinking algorithm

**User story:** As an engineer holding a failing seed, I want the tool to remove
every fault that is not needed, so that I am left with the minimum reproduction.

#### Acceptance criteria

1. THE shrinker SHALL accept a seed, a failing `FaultSchedule`, and a run
   function, and SHALL return a minimised `FaultSchedule`.
2. THE shrinker SHALL attempt removal of each fault in turn, retaining a removal
   only WHEN the resulting run fails the same way as the original.
3. THE shrinker SHALL repeat passes until a full pass removes nothing, reaching
   a fixpoint.
4. WHEN a candidate run succeeds, is step-limited, or fails with a different
   signature THEN the removal SHALL be rejected and the fault retained.
5. THE shrinker SHALL guarantee that the returned schedule still reproduces the
   original failure signature, and SHALL verify this with a final confirming run.
6. IF the original schedule does not reproduce the failure on a verification run
   THEN the shrinker SHALL raise `IrreproducibleFailureError` rather than return
   a misleading result.
7. THE shrinker SHALL be deterministic: the same seed and schedule SHALL yield
   the same minimised schedule on every machine.
8. THE shrinker SHALL use naive one-at-a-time removal, and SHALL NOT implement
   binary partitioning unless measurement shows naive removal is too slow.

### Requirement 2 — Bounding the work

**User story:** As an engineer, I want shrinking to finish in seconds, so that it
fits inside an interactive edit-run loop.

#### Acceptance criteria

1. THE shrinker SHALL accept a maximum number of candidate runs and SHALL stop
   when it is reached, returning the best schedule found so far.
2. THE shrinker SHALL accept a wall-clock budget and SHALL stop when it is
   exceeded, returning the best schedule found so far.
3. WHEN the shrinker stops on a bound rather than at a fixpoint THEN the result
   SHALL be flagged as not fully minimised.
4. THE shrinker SHALL report the number of candidate runs performed, the
   starting fault count, and the final fault count.
5. THE shrinker SHALL emit bounded progress output showing the fault count
   falling, suitable for watching while it runs.
6. SHRINKING a schedule of roughly 300 faults SHALL complete in under 30 seconds
   for a bundled example.

### Requirement 3 — Single-pass mode

**User story:** As an engineer shrinking a slow system under test, I want a
faster reduction that gives up on full minimality, so that I get a smaller
reproduction without waiting for a fixpoint.

#### Acceptance criteria

1. THE shrinker SHALL support a single-pass mode that attempts each removal once
   and does not iterate to a fixpoint.
2. THE single-pass mode SHALL still return a verified-reproducing schedule, and
   SHALL report `minimal` as false so the weaker guarantee is visible.
3. THE single-pass mode SHALL be the only supported reduction of shrinking
   behaviour; shrinking SHALL NOT be made optional or removable, since it is the
   capability the project is built around.

### Requirement 4 — Trace rendering

**User story:** As an engineer reading a minimised failure, I want a few
readable lines, so that I understand the bug without reading a log.

#### Acceptance criteria

1. THE renderer SHALL emit one line per dispatched step containing the virtual
   time, the step number, the event kind, the participating node identifiers, and
   a stable rendering of the message.
2. THE renderer SHALL mark each line that corresponds to an applied fault, naming
   the fault kind.
3. THE renderer SHALL emit a final block naming the violated invariant, the
   virtual time, the seed, and the replay command.
4. THE renderer SHALL align columns so that the output is scannable at a glance.
5. THE renderer SHALL NOT emit memory addresses, default object `repr` output,
   or any value whose ordering depends on hash randomisation.
6. WHEN a message payload has no stable rendering THEN the renderer SHALL emit a
   deterministic type-and-fields summary rather than the default `repr`.
7. THE renderer SHALL support a compact mode showing only fault-bearing steps and
   the steps immediately surrounding them.
8. THE rendering of a given run SHALL be byte-identical across machines and
   operating systems.

### Requirement 5 — Before-and-after reporting

**User story:** As an engineer who has just shrunk a failing run, I want to see
the size of the reduction, so that I know how much of the original run was noise.

#### Acceptance criteria

1. WHEN shrinking completes THEN the tool SHALL report the fault count before and
   after, and the step count before and after.
2. THE tool SHALL render the minimised trace in full, WHERE the minimised run is
   short enough to be read whole.
3. THE tool SHALL print the replay command for the minimised schedule.
4. THE minimised schedule SHALL be writable to a file and re-runnable from that
   file without the original run.

### Requirement 6 — Correctness guarantees

**User story:** As an engineer trusting a minimised reproduction, I want to know
what it does and does not guarantee, so that I am not misled.

#### Acceptance criteria

1. THE documentation SHALL state that shrinking is greedy and finds a local
   minimum, not a global one.
2. THE documentation SHALL state that removing a fault can shift later decision
   points, and that such candidates are rejected rather than silently accepted.
3. THE shrinker SHALL never return a schedule that has not been verified to
   reproduce the original failure signature.
4. THE shrinker SHALL never accept a candidate that fails with a different
   invariant, and the test suite SHALL contain a case with two distinct bugs
   asserting that shrinking stays on the original one.
