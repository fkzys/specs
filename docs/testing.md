## 7. TESTING

### Documentation file

- Shell, Python, C: `tests/README.md` inside the test directory
- Go, C#: `tests.md` at repository root
- Each file lists test overview, running commands, how tests work, and test environment constraints

### Bash harness

Tests source `tests/test_harness.sh`; they do not run it directly. The harness provides `ok`/`fail`, assertion helpers, a temp `TESTDIR` cleaned on `EXIT`, mock creation with call logging, `reset_globals`, and `summary` exiting nonzero on failures. Default mocks belong only to the test files that need them; keep them out of the shared harness. Projects without external-command mocking may use a partial harness.

### Shell coverage

Shell coverage uses `BASH_ENV` with a `DEBUG` trap and `set -T`, collecting executed lines without modifying source files. `bash-coverage` from `fkzys-tools` implements this. Implementations must preserve three constraints:

1. Normalize all paths, absolute and relative, with `realpath -m` before include/exclude filtering; paths containing `../` otherwise break `*/tests/*` filters
2. Log `${BASH_SOURCE[1]:-${BASH_SOURCE[0]:-}}`; shebang-launched scripts have empty `BASH_SOURCE[1]`
3. Never toggle `set +T`/`set -T` inside the `DEBUG` trap; the trap fires on the toggle and breaks inheritance. Return early instead

Test files are excluded from reports. Blank lines, comments, and structural keywords are excluded from the executable-line denominator. `--min-coverage` may enforce a CI threshold.
