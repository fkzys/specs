## 0. SCOPE

### What belongs here

- Rules that span multiple projects: structure, security, testing, CI, versioning
- Exception rules and their reasons
- Non-obvious platform constraints and workarounds

### What does NOT belong here

- Full function bodies, Makefiles, and configs copied from a single project
- Project-specific domain logic: subtitle parsing, Anki, GTK, Terraform modules
- Changelogs, TODOs, screenshots

### What is NOT a package

Infrastructure and data repositories do not use `Makefile`, `depends`, `bin/`, `lib/`, `tests/README.md`, or `verify-lib`.

| Type | Examples | What applies |
|------|----------|--------------|
| Infrastructure as code | `infra`, `tf-infra` | Python patterns, SOPS, Jinja2, README |
| Container images | `sing-box` | Dockerfile conventions, CI validation |
| Dotfiles / config | `dotfiles`, `rootfiles` | dotm patterns: `dotm.toml`, `perms`, `.sops.yaml` |
| Data / rule sets | `sing-box_srs` | `build.sh` with `set -euo pipefail` |
| Profiles / docs | `gitlab-profile`, `packages` | README only |

### Rule priority

1. Security: `verify-lib`, ownership checks, no `eval`, no `/tmp` for scripts, `_validate_path`
2. Correctness: `set -euo pipefail`, error handling, config validation
3. Consistency: naming, structure, Makefile targets
4. Convenience: shortcuts, defaults

## 1. REPOSITORY LAYOUT

| Path | Purpose |
|------|---------|
| `bin/` | Entry points |
| `lib/` | Shared libraries |
| `etc/` | Default configs installed to `/etc/` |
| `completions/` | `_cmd` for zsh, `cmd.bash` for bash |
| `man/` | Markdown man sources |
| `tests/` | Shell/Python/C test suite with `tests/README.md` |
| `depends` | Dependencies for shell, Python, C; not Go |
| `Makefile` | Build, install, uninstall, clean, test, man |
| `backup/`, `hooks/`, `systemd/`, `extras/` | Optional project directories |

Go projects use `cmd/<name>/`, `internal/`, `go.mod`, and `tests.md`. C# projects use `<Project>/`, `<Project>.Tests/`, `.csproj`, and `tests.md`.
