## 2. SHELL

### Strictness

- Entry points: `#!/bin/bash` and `set -euo pipefail`
- Libraries: `#!/usr/bin/env bash`
- Files that are both entry point and library use `#!/bin/bash`

Exceptions to `set -euo pipefail`:

- Test files use `set -uo pipefail` so failures are counted and all assertions run
- Thin wrapper scripts that `cd` and `exec` a binary
- Guard scripts with conditional control flow incompatible with `errexit`; they must include a comment explaining the omission and may skip `verify-lib` entry-point rules

### CLI contract

All user-facing entry points support `-h`/`--help` and `-V`/`--version`, each exiting 0. They also ship a man page and completions.

The `version` function lives in `lib/common.sh` when present. Entry points delegate to it:

```bash
case "${1:-}" in
    -V|--version) cmd_version; exit 0 ;;
    -h|--help)    print_usage; exit 0 ;;
    *)            main "$@" ;;
esac
```

### Library sourcing

All library sourcing passes through `verify-lib`:

```bash
readonly LIBDIR="/usr/lib/project"
_src() { local p; p=$(verify-lib "$1" "$LIBDIR/") && source "$p" || exit 1; }
_src "${LIBDIR}/common.sh"
```

Entry points that source `common.sh` set the project `*_NO_INIT` flag to skip expensive initialization for `--help` and `--version`:

```bash
readonly _GITPKG_NO_INIT=1
_src "${LIBDIR}/common.sh"
```

The variable is the project name uppercased with hyphens replaced by underscores. Test files should also set it for isolation.

### Errors

All errors go to stderr with `ERROR:` for fatal and `WARN:` for non-fatal; exit 1 on fatal errors.

```bash
echo "ERROR: Description of the error" >&2; exit 1
```

### Config parsing

Config files are parsed with an explicit key whitelist. Rules:

- Never use `eval`
- Verify config file ownership before reading; reject non-root files
- Trim whitespace and inline comments, strip surrounding quotes
- Assign whitelisted keys with `printf -v`
- Warn on unknown keys, do not execute them

### Cleanup trap

```bash
cleanup() {
    local exit_code=$?
    set +e
    # ... cleanup logic ...
    return $exit_code
}
trap cleanup EXIT
```

### Naming and locals

- Functions use `snake_case`; internal helpers are prefixed with `_`
- Library functions that mutate caller arrays take a nameref: `local -n _arr=$1`

### shopt and globs

Save and restore `shopt` state explicitly without `eval`. Set `shopt -s nullglob` before glob loops so unmatched patterns do not expand as literals.

### Path validation

Libraries handling filesystem paths, especially `DESTDIR` and install destinations, reject empty paths, absolute paths, `..` traversal, and newlines. Relative paths and filenames like `foo..bar` are accepted.

```bash
_validate_path() {
    [[ -n "$1" && ! "$1" =~ ^/ && ! "$1" =~ \.\. && ! "$1" =~ $'\n' ]] || return 1
    return 0
}
```

### Input validation

Validate external input with an anchored regex before use; reject invalid input with `ERROR:` on stderr and exit 1.
