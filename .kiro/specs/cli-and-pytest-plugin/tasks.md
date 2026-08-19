# Implementation Plan

The CLI is built alongside the shrinker, since `whittle shrink` is what makes the
shrinker usable. Tasks 10–12, the pytest plugin, are optional.

- [ ] 1. Implement simulation module discovery
    - Accept a module path or a directory path; import `sim.py` from a directory
    - Load by file path with `importlib.util.spec_from_file_location`, adding the parent directory to `sys.path` so relative imports inside examples work
    - Require `nodes()`; default `workload`, `invariants`, and `policy` when absent
    - Print a warning when no invariants are supplied, since nothing can be detected
    - One-line error and non-zero exit when the target cannot be imported or lacks `nodes()`
    - _Requirements: 1.1, 1.2, 1.3, 1.4, 1.5, 1.6_

- [ ] 2. Build the argparse skeleton
    - `argparse` only, no third-party dependency
    - Subcommands `run`, `replay`, `shrink`; `--version`; usage with no arguments
    - Per-command `--help` with a description and per-flag help text
    - _Requirements: 5.1, 5.2, 5.3, 5.7_

- [ ] 3. Implement error handling and exit statuses
    - Typed `WhittleError` prints one line to stderr and exits 2, no traceback
    - Unexpected exceptions propagate with their traceback
    - Statuses: 0 clean, 1 bug found, 2 tool or usage error
    - Write the exit status matrix test
    - _Requirements: 5.4, 5.5, 2.4, 2.5_

- [ ] 4. Implement `whittle run`
    - Flags `--seeds` (default 100), `--start-seed`, `--max-steps`, `--policy`, `--exhaustive`, `--quiet`
    - Header line naming target, node count, and invariant count
    - On failure: failure block, fault count, and suggested replay and shrink commands
    - On success: seeds run and total step count
    - Bounded progress; silent under `--quiet`
    - Exhaustive mode reports each distinct signature with its lowest failing seed
    - _Requirements: 2.1, 2.2, 2.3, 2.4, 2.5, 2.6, 2.7_

- [ ] 5. Implement `whittle replay`
    - Flags `--schedule`, `--compact`, `--max-steps`
    - RNG-driven without `--schedule`; schedule-driven with it
    - Full trace followed by the failure block
    - _Requirements: 3.1, 3.2, 3.3, 3.4, 3.6_

- [ ] 6. Guarantee byte-identical CLI output
    - Emit no colour codes or terminal control sequences anywhere
    - Write a test asserting output contains no ESC characters
    - Write a test capturing two `replay` invocations and asserting equal bytes
    - _Requirements: 3.5, 5.6_

- [ ] 7. Implement `whittle shrink`
    - Flags `--out`, `--max-runs`, `--budget`, `--single-pass`
    - Reproduce the seed, capture the schedule, shrink, print before/after counts
    - Live progress with the falling fault count
    - Print the minimised trace in full when short enough
    - Write the minimised schedule to `--out` and print a replay command referencing it
    - Non-failing seed prints one line and exits non-zero
    - _Requirements: 4.1, 4.2, 4.3, 4.4, 4.5, 4.6, 4.7_

- [ ] 8. Write CLI smoke and discovery tests
    - Each command invoked in-process against a bundled example, asserting exit status and key output lines
    - Missing `sim.py`, missing `nodes()`, and an import failure inside the target each produce a one-line message and no traceback
    - `--help` on every command exits 0 and mentions every flag
    - _Requirements: 1.5, 5.2, 5.4_

- [ ] 9. Verify the documented transcript
    - Run the exact `run` → `shrink` → `replay` sequence from the design document
    - Confirm the output matches the design's illustrated transcript closely enough to use in the README above the fold
    - Confirm two `replay` runs piped to files diff to nothing
    - _Requirements: 2.3, 3.5, 4.2, 4.3_

- [ ] 10. Implement the pytest plugin
    - `@whittle.simulate(seeds=N)` decorator turning a test into a seed sweep
    - Arguments `seeds`, `start_seed`, `policy`, `max_steps`, `shrink` (default off)
    - Failure raises `AssertionError` whose message carries the failure summary and a directly-runnable replay command
    - Register via the `pytest11` entry point; import pytest lazily so the installed package keeps zero runtime dependencies
    - _Requirements: 6.1, 6.2, 6.3, 6.4, 6.5, 6.6, 6.7_

- [ ] 11. Write plugin tests with `pytester`
    - A passing sweep, a failing sweep whose message contains a runnable replay command, and `shrink=True` reducing the reported fault count
    - _Requirements: 6.3, 6.5_

- [ ] 12. Document the plain-pytest equivalent
    - A three-line `whittle.sweep` loop in the documentation, so the plugin is honestly presented as sugar rather than as the only way in
    - This is what users get if the plugin is never built
    - _Requirements: 6.8_
