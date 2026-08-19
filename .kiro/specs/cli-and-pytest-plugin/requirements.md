# Requirements — CLI and pytest Plugin

## Introduction

The CLI is how the tool is demonstrated and how a first-time user experiences it;
it is built first. The pytest plugin is a thin wrapper that puts simulation runs
in an existing test suite; it is sugar over the same functions the CLI calls, and
is therefore optional.

This spec covers `cli.py` and `pytest_plugin.py`.

## Glossary

- **Simulation module** — a Python module or directory that exposes the node
  factories, workload, invariants, and default fault policy for a system under
  test.
- **Schedule file** — a serialised `FaultSchedule` on disk.

## Requirements

### Requirement 1 — Simulation module discovery

**User story:** As a user, I want to point the CLI at a directory and have it
work, so that there is no configuration step.

#### Acceptance criteria

1. THE CLI SHALL accept either a module path or a directory path as its target.
2. WHERE a directory is given, THE CLI SHALL import `sim.py` from that directory.
3. THE simulation module SHALL expose `nodes()` returning a mapping of node
   identifier to a zero-argument node factory.
4. THE simulation module MAY expose `workload(ctx)`, `invariants()`, and
   `policy()`; each SHALL have a documented default when absent.
5. WHEN the target cannot be imported or does not expose `nodes()` THEN the CLI
   SHALL print a one-line error naming what is missing and exit with a non-zero
   status.
6. THE CLI SHALL NOT execute arbitrary code beyond importing the target module.

### Requirement 2 — `whittle run`

**User story:** As a user, I want one command that sweeps seeds and tells me
which one broke, so that finding a bug is a single step.

#### Acceptance criteria

1. THE CLI SHALL provide `whittle run <target>` accepting `--seeds`,
   `--start-seed`, `--max-steps`, `--policy`, `--exhaustive`, and `--quiet`.
2. WHERE `--seeds` is not given, THE default SHALL be 100.
3. WHEN a failing seed is found THEN the CLI SHALL print the failure summary, the
   failing seed, and the commands to replay and to shrink it.
4. WHEN no failure is found THEN the CLI SHALL print the number of seeds run and
   the total step count, and exit with status 0.
5. WHEN a failure is found THEN the CLI SHALL exit with status 1.
6. THE CLI SHALL print bounded progress during a sweep, and SHALL print none
   under `--quiet`.
7. WHERE `--exhaustive` is given, THE CLI SHALL report every distinct failure
   signature with its lowest failing seed.

### Requirement 3 — `whittle replay`

**User story:** As a user holding a seed from a bug report, I want to reproduce
the run exactly, so that the seed is a complete reproduction.

#### Acceptance criteria

1. THE CLI SHALL provide `whittle replay <target> <seed>` accepting
   `--schedule`, `--compact`, and `--max-steps`.
2. WHEN replay runs without `--schedule` THEN fault decisions SHALL come from the
   seeded RNG.
3. WHERE `--schedule` names a schedule file, FAULT decisions SHALL come from that
   file instead of the RNG.
4. THE replay SHALL print the full trace followed by the failure block.
5. WHEN the same replay command is run twice THEN the two outputs SHALL be
   byte-identical, such that `diff` of the two reports no differences.
6. WHERE `--compact` is given, THE trace SHALL show only fault-bearing steps and
   their surrounding window.

### Requirement 4 — `whittle shrink`

**User story:** As a user holding a failing seed, I want the minimum
reproduction, so that I can read the bug rather than a log.

#### Acceptance criteria

1. THE CLI SHALL provide `whittle shrink <target> <seed>` accepting `--out`,
   `--max-runs`, `--budget`, and `--single-pass`.
2. THE command SHALL run the seed, capture the failing schedule, shrink it, and
   print the before-and-after fault and step counts.
3. THE command SHALL print the minimised trace in full WHERE it is short enough
   to be read whole.
4. WHERE `--out` is given, THE minimised schedule SHALL be written to that path
   in the serialised schedule format.
5. THE command SHALL print a replay command referencing the written schedule
   file.
6. WHEN the seed does not fail THEN the command SHALL print a one-line message
   and exit with a non-zero status rather than shrinking nothing.
7. THE command SHALL show live progress with the fault count falling.

### Requirement 5 — CLI ergonomics

**User story:** As a first-time user, I want the tool to be legible without
reading documentation, so that the first thirty seconds go well.

#### Acceptance criteria

1. THE CLI SHALL print usage when invoked with no arguments and exit with status
   0.
2. EVERY command SHALL support `--help` with a one-line description and per-flag
   help text.
3. THE CLI SHALL be implemented with `argparse` from the standard library, with
   no third-party dependency.
4. WHEN a typed `WhittleError` propagates to the CLI THEN the CLI SHALL print a
   single-line message and exit non-zero, and SHALL NOT print a traceback.
5. WHERE an unexpected exception occurs, THE CLI SHALL print the traceback, since
   that is a bug in Whittle rather than in the user's system.
6. THE CLI SHALL emit no colour codes or terminal control sequences, so that
   piped output and `diff` comparisons stay byte-identical.
7. THE CLI SHALL print `whittle <version>` for `--version`.

### Requirement 6 — pytest plugin

**User story:** As an engineer with an existing test suite, I want simulation runs
to be ordinary tests, so that they run in continuous integration alongside
everything else.

#### Acceptance criteria

1. THE plugin SHALL provide a `@whittle.simulate(seeds=N)` decorator that turns a
   test function into a seed sweep.
2. THE decorated function SHALL declare the node factories, workload, and
   invariants and return them, or accept them as fixtures.
3. WHEN a seed fails THEN the test SHALL fail with the failure summary, the
   failing seed, and the replay command in the assertion message.
4. THE plugin SHALL support `seeds`, `start_seed`, `policy`, and `max_steps`
   arguments on the decorator.
5. WHERE a failure occurs, THE plugin SHALL optionally shrink before reporting,
   controlled by a `shrink=True` argument.
6. THE plugin SHALL register through the standard `pytest11` entry point and
   SHALL be inert when the package is imported outside pytest.
7. THE plugin SHALL add no runtime dependency to the installed package; pytest
   SHALL be a development dependency only.
8. THIS requirement is optional; the documented three-line `whittle.sweep` loop
   provides the same capability without the plugin.
