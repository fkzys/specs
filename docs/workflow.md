## 12. VERSIONING

- Releases use annotated signed tags: `git tag -s -a v0.0.1 -m 'v0.0.1'`
- All commits are signed with `git commit -S`
- Commits follow Conventional Commits: `<type>(<scope>): <description>`
- Types: `feat`, `fix`, `docs`, `ci`, `refactor`, `test`, `chore`

## 13. CI

GitHub Actions workflow `.github/workflows/ci.yml` uses `paths` whitelists on `push` and `pull_request`; `paths-ignore` is not used.

Tests are called directly, not through `make test`:

- Shell: `bash tests/test_config.sh` or a loop over test files
- Python: `python -m pytest tests/ -v`
- Go: `go test ./... -v -count=1`
- C#: `dotnet test Project.Tests/Project.Tests.csproj`

Linting: `shellcheck` for shell, `ruff` and `mypy` for Python, `cppcheck` for C, `go vet` or `golangci-lint` for Go. Shell coverage runs through `bash-coverage -p .`; `--min-coverage` is optional.
