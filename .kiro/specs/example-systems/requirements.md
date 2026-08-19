# Requirements — Example Systems

## Introduction

The examples are the evidence. A testing tool that ships without a bug it
demonstrably finds is a claim, not a tool. Two examples are specified: leader
election with a persistence bug, and a distributed lock with a lease bug. Both
bugs are realistic — they are the mistakes engineers actually make — and both are
clearly labelled as deliberately injected, so nobody mistakes an example for a
production-grade implementation.

The examples are deliberately simplified rather than modelled on any published
consensus algorithm. The point on display is the tool, not the protocol, and a
partial implementation of a named algorithm invites the accurate criticism that it
is not that algorithm.

## Requirements

### Requirement 1 — Election example: the system

**User story:** As a user evaluating Whittle, I want a small system I can read in
two minutes, so that my attention goes to the tool rather than to puzzling over
the example.

#### Acceptance criteria

1. THE example SHALL implement a simplified term-based leader election over three
   nodes.
2. THE node implementation SHALL fit in roughly 80 lines and SHALL be readable
   without reference to any consensus paper.
3. THE example SHALL be documented as a deliberately simplified election
   protocol, and SHALL NOT be described as an implementation of any published
   consensus algorithm, nor as production-ready.
4. NODES SHALL use only the `Node` and `Context` contract, and SHALL NOT import a
   Whittle submodule directly.
5. MESSAGE payloads SHALL be dataclasses so that trace rendering is stable and
   readable.
6. THE node SHALL hold volatile state in instance attributes and durable state
   through `ctx.persist`, so that the crash boundary is visible in the source.

### Requirement 2 — Election example: the bug

**User story:** As a user, I want the bug to be the kind of mistake I could make,
so that the demonstration is convincing.

#### Acceptance criteria

1. THE node SHALL fail to persist its `voted_for` record for the current term.
2. WHEN a node crashes after voting and then restarts THEN it SHALL have lost the
   record of having voted and SHALL be able to vote a second time in the same
   term.
3. WHEN a node double-votes in a term THEN two nodes SHALL be able to reach a
   quorum in that term, producing two simultaneous leaders.
4. THE bug SHALL be marked in the source with a clearly-labelled comment stating
   that it is deliberate and naming the missing `persist` call.
5. THE example directory SHALL contain a note explaining the bug, why it is
   realistic, and the one-line fix.
6. THE example SHALL include a fixed variant, or a documented one-line edit, and
   a test asserting that with the fix applied a sweep of at least 1,000 seeds
   finds no violation.

### Requirement 3 — Election example: the invariant

**User story:** As a user, I want to see how a safety property is expressed, so
that I can write my own.

#### Acceptance criteria

1. THE example SHALL define an `at_most_one_leader` invariant over the node set.
2. THE invariant SHALL fit in five lines or fewer.
3. THE invariant SHALL account for crashed nodes explicitly rather than assuming
   every node has a live instance.
4. WHEN the double-vote occurs THEN the invariant SHALL report a violation naming
   the term in the rendered node states.

### Requirement 4 — Election example: findability

**User story:** As a user trying the tool for the first time, I want the bug found
in under a second, so that the result reads as reliable rather than lucky.

#### Acceptance criteria

1. A sweep starting at seed 0 SHALL find a violation within the first 1,000
   seeds.
2. THE first failing seed SHALL be documented in the example's note, so that a
   reader can reproduce it directly.
3. THE failing run SHALL apply on the order of hundreds of faults, so that the
   shrink demonstration has something to reduce.
4. THE failing run SHALL shrink to fewer than ten faults.
5. THE bug SHALL be findable with the default fault policy, and SHALL NOT require
   a hand-tuned policy to surface.

### Requirement 5 — Lock example: the system

**User story:** As a user, I want a second example with a different failure shape,
so that I can see the tool is not tuned to one bug.

#### Acceptance criteria

1. THE example SHALL implement a lease-based distributed lock with one coordinator
   and two clients.
2. THE lock SHALL be granted for a bounded lease duration expressed in virtual
   milliseconds.
3. THE node implementation SHALL fit in roughly 80 lines.
4. THE example SHALL use timers for lease expiry, exercising the timer path
   rather than only the message path.
5. THIS example is optional; the election example already establishes that the
   tool finds and minimises a real bug.

### Requirement 6 — Lock example: the bug

**User story:** As a user, I want a bug caused by a partition rather than a crash,
so that the two examples exercise different fault kinds.

#### Acceptance criteria

1. THE lock holder SHALL assume its lease remains valid across a network
   partition, rather than treating loss of contact as loss of the lease.
2. WHEN a partition separates the holder from the coordinator for longer than the
   lease duration THEN the coordinator SHALL grant the lock to the other client
   while the original holder still believes it holds it.
3. THE resulting state SHALL violate mutual exclusion, with two clients holding
   the lock simultaneously.
4. THE bug SHALL be marked in the source with a clearly-labelled deliberate-bug
   comment.
5. THE example SHALL define a `mutual_exclusion` invariant of five lines or fewer.
6. THE bug SHALL be findable within 1,000 seeds under the default fault policy.

### Requirement 7 — Documentation of the examples

**User story:** As a reader of the repository, I want each example's bug explained
in a paragraph, so that the value is legible without running anything.

#### Acceptance criteria

1. EACH example directory SHALL contain a note stating what the system does, what
   the bug is, why it is realistic, how Whittle finds it, and what the fix is.
2. THE README SHALL summarise both examples in a short section.
3. EACH note SHALL include the minimised trace for a known failing seed, copied
   from actual output rather than written by hand.
4. THE notes SHALL state plainly that the systems are simplified teaching
   examples with deliberately injected bugs.

### Requirement 8 — Examples as tests

**User story:** As a maintainer, I want the examples exercised in continuous
integration, so that they cannot rot.

#### Acceptance criteria

1. THE test suite SHALL contain a test per example asserting that a bounded sweep
   finds the expected invariant violation.
2. THE test suite SHALL assert that the known failing seed still fails with the
   same failure signature.
3. THE test suite SHALL assert that shrinking the known failing seed produces
   fewer than ten faults.
4. THE test suite SHALL assert that the fixed variant of the election example
   survives at least 1,000 seeds.
5. THESE tests SHALL run in continuous integration on every commit.
