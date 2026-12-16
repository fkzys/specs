# fkzys-spec

![License](https://img.shields.io/badge/license-CC--BY--SA%204.0%20%2F%20AGPL--3.0--or--later-blue)
[![Spec](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/fkzys/specs/refs/heads/main/version.json&maxAge=300)](https://github.com/fkzys/specs)

Conventions for fkzys projects.

## Docs
- **[scope](docs/scope.md)**
    - [What belongs here](docs/scope.md#what-belongs-here)
    - [What is NOT a package](docs/scope.md#what-is-not-a-package)
    - [Rule priority](docs/scope.md#rule-priority)
    - [Repository layout](docs/scope.md#1-repository-layout)
- **[shell](docs/shell.md)**
    - [Strictness](docs/shell.md#strictness)
    - [CLI contract](docs/shell.md#cli-contract)
    - [Library sourcing](docs/shell.md#library-sourcing)
    - [Errors](docs/shell.md#errors)
    - [Config parsing](docs/shell.md#config-parsing)
    - [Cleanup trap](docs/shell.md#cleanup-trap)
    - [Naming and locals](docs/shell.md#naming-and-locals)
    - [shopt and globs](docs/shell.md#shopt-and-globs)
    - [Path validation](docs/shell.md#path-validation)
    - [Input validation](docs/shell.md#input-validation)
- **[makefile](docs/makefile.md)**
    - [Makefile](docs/makefile.md#3-makefile)
    - [Completions and man pages](docs/makefile.md#8-completions-and-man-pages)
- **[python-c](docs/python-c.md)**
    - [Python](docs/python-c.md#4-python)
    - [C](docs/python-c.md#5-c)
- **[infra](docs/infra.md)**
    - [Infrastructure](docs/infra.md#9-infrastructure)
    - [Depends](docs/infra.md#10-depends)
- **[go](docs/go.md)**
- **[testing](docs/testing.md)**
    - [Documentation file](docs/testing.md#documentation-file)
    - [Bash harness](docs/testing.md#bash-harness)
    - [Shell coverage](docs/testing.md#shell-coverage)
- **[csharp](docs/csharp.md)**
- **[workflow](docs/workflow.md)**
    - [Versioning](docs/workflow.md#12-versioning)
    - [CI](docs/workflow.md#13-ci)
- **[async-hooks](docs/async-hooks.md)**
    - [Problem](docs/async-hooks.md#problem)
    - [Anti-pattern: sleep and retries](docs/async-hooks.md#anti-pattern-sleep-and-retries)
    - [Pattern](docs/async-hooks.md#pattern)
    - [Barrier synchronization](docs/async-hooks.md#barrier-synchronization)
    - [Applicability](docs/async-hooks.md#applicability)
    - [Debugging](docs/async-hooks.md#debugging)
    - [Example: lf](docs/async-hooks.md#example-lf)

## License

CC BY-SA 4.0 for specification text and AGPL-3.0-or-later for code patterns. See [COPYRIGHT](COPYRIGHT.md).
