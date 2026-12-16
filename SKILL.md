---
name: fkzys-spec
description: Conventions for fkzys projects: shell, Makefile, tests, CI, Go, C#, Python, C, async hooks. Use before writing or reviewing code of the user.
---

Read only the file for the current task. Paths are relative to the directory containing SKILL.md.

| Task | File |
|------|------|
| Project layout, package exceptions, rule priority | docs/scope.md |
| Bash script, library, config parser, path validation | docs/shell.md |
| Makefile, completions, man pages | docs/makefile.md |
| Python, C | docs/python-c.md |
| Infrastructure, SOPS, depends | docs/infra.md |
| Go | docs/go.md |
| Shell tests, harness, coverage | docs/testing.md |
| C#, .NET | docs/csharp.md |
| CI, versioning, commits, tags | docs/workflow.md |
| Async hooks, daemon IPC | docs/async-hooks.md |

Security rules override convenience: verify-lib sourcing, no eval,
root-owned config, _validate_path.
