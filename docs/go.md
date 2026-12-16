## 6. GO

- Parse CLI manually in `main` → `run() error`; do not use `flag` or cobra unless justified
- Wrap errors with `%w`; print once to stderr in `main`; `os.Exit(1)`
- Check all error returns; in `defer` cleanup assign ignored errors explicitly with `_ =`; never use bare `defer` on a function returning `error`
- Config uses TOML with `github.com/BurntSushi/toml` and validates after decode
- Templates use `text/template` with `Option("missingkey=error")`
- Secure temp dirs prefer `$XDG_RUNTIME_DIR/<project>` then `$HOME/.local/state/<project>/tmp`, created mode `0700`
- Scripts execute from a `0700` temp file removed via `defer`
- Tests use the standard `testing` package, table subtests, `t.TempDir()`, `skipIfNotRoot` for root-only tests, and injected functions for filesystem predicates
- Lint with `golangci-lint`; enable at least `errcheck` and `staticcheck`
- Build with build flags listed in §3
