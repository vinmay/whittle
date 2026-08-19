# Requirements — Invariant Checking

## Introduction

The invariants are the oracle. Whittle cannot detect a bug the user has not
described; the whole value of the tool depends on invariants being cheap to
write, evaluated often, and precise about what broke.

This spec covers `invariants.py`, the `Failure` result, and the seed-sweep
driver that turns "run one seed" into "find a failing seed".

## Glossary

- **Invariant** — a named predicate over the set of node states, expected to hold
  after every step.
- **Violation** — an evaluation in which the predicate returns false or raises.
- **Sweep** — running a range of seeds until a violation is found or the range
  is exhausted.
- **Failure signature** — the identity of a failure, used to decide whether two
  runs failed "the same way".

## Requirements

### Requirement 1 — Defining invariants

**User story:** As an engineer, I want to express a safety property in a few
lines, so that writing invariants is not a barrier to using the tool.

#### Acceptance criteria

1. THE library SHALL provide an `Invariant` type constructed from a name and a
   predicate callable.
2. THE predicate SHALL receive a read-only view of all node objects keyed by
   sorted node identifier.
3. THE predicate SHALL return a boolean, WHERE true means the property holds.
4. THE library SHALL provide a decorator form for defining an invariant from a
   function, taking the invariant name from the function name when not given.
5. WHEN two invariants are registered with the same name THEN registration SHALL
   raise `DuplicateInvariantError`.
6. THE predicate SHALL be able to read persisted state as well as volatile node
   attributes.
7. WHERE a node is currently crashed, THE view SHALL still expose that node's
   durable store, so invariants can reason about durability.

### Requirement 2 — Evaluation

**User story:** As an engineer, I want invariants checked after every event, so
that the failure is reported at the earliest step it is observable.

#### Acceptance criteria

1. WHEN a step completes THEN every registered invariant SHALL be evaluated
   before the next event is popped.
2. THE invariants SHALL be evaluated in registration order, and that order SHALL
   be identical between two runs of the same seed.
3. WHEN an invariant returns false THEN the run SHALL halt immediately and
   return a `Failure`.
4. WHEN an invariant raises an exception THEN the run SHALL halt and report the
   exception as an invariant error, distinguishable from a returned false.
5. THE runtime SHALL NOT continue past the first violation, so the reported step
   is the earliest observable one.
6. WHERE a predicate mutates node state, THAT mutation SHALL be treated as a
   user error; the view passed to predicates SHALL be read-only and SHALL raise
   on attempted mutation.
7. THE per-step evaluation cost SHALL be documented, and the runtime SHALL
   support evaluating a subset of invariants at a configurable stride for
   expensive predicates.

### Requirement 3 — Failure reporting

**User story:** As an engineer reading a failure, I want the seed, the invariant,
the step, and the fault schedule, so that I can reproduce and then shrink it.

#### Acceptance criteria

1. THE `Failure` result SHALL carry the seed, the violated invariant's name, the
   step number, the virtual time, the recorded `FaultSchedule`, and the queue
   history.
2. THE `Failure` SHALL carry a failure signature derived from the invariant name
   and the failure category.
3. THE `Failure` SHALL render a one-line human summary naming the invariant, the
   virtual time, and the seed.
4. WHEN a failure is reported THEN the seed SHALL be printed in a form that can
   be pasted directly into `whittle replay`.
5. THE `Failure` SHALL expose the node states at the moment of violation in a
   rendered, deterministic form.

### Requirement 4 — Failure signatures

**User story:** As the shrinker, I want to know whether a candidate run failed
the same way as the original, so that I do not shrink toward a different bug.

#### Acceptance criteria

1. THE library SHALL provide `failed_same_way(original, candidate)` returning
   true only WHEN both are failures AND their failure signatures are equal.
2. THE failure signature SHALL include the violated invariant's name.
3. THE failure signature SHALL distinguish an invariant returning false from an
   invariant raising, and both from a node handler raising.
4. WHERE a node handler raised, THE signature SHALL include the exception type
   and the raising node's identifier, but SHALL NOT include the step number or
   virtual time.
5. THE signature SHALL NOT include the step number, the virtual time, or the
   fault count, so that a shorter run failing the same way still matches.
6. A step-limited result SHALL NOT match any failure signature.

### Requirement 5 — Seed sweeps

**User story:** As an engineer, I want to run a thousand seeds and be told which
one broke, so that finding the bug is one command.

#### Acceptance criteria

1. THE library SHALL provide a sweep function taking a seed range, a node
   factory mapping, a workload, invariants, and a fault policy.
2. THE sweep SHALL run seeds in ascending order and SHALL stop at the first
   failing seed by default.
3. WHERE exhaustive mode is requested, THE sweep SHALL run the full range and
   report every distinct failure signature found with its lowest failing seed.
4. WHEN the sweep completes with no failure THEN it SHALL report the number of
   seeds run and the total step count.
5. THE sweep SHALL report progress at a bounded interval without emitting a line
   per seed.
6. THE sweep SHALL be deterministic: the same range and configuration SHALL
   report the same first failing seed on every machine.
7. A sweep of 1,000 seeds over a bundled example SHALL complete in under 30
   seconds on a developer laptop.
