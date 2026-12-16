## 3. MAKEFILE

Required conventions:

- `PREFIX = /usr`, `DESTDIR =` empty by default, `pkgname` set
- Targets as needed: `build`, `install`, `uninstall`, `clean`, `test`, `man`
- `install` only installs files; it does not trigger `build` or `man`
- Existing config files are never overwritten
- `LICENSE` installs to `$(SHAREDIR)/licenses/$(pkgname)/LICENSE`
- Man pages build from `man/%.8.md` with `pandoc -s -t man`
- Factoring common install paths into variables is preferred

Multiple shell test files use a `UNIT_TESTS` variable and an `@for` loop:

```makefile
UNIT_TESTS = \
	tests/test_config.sh \
	tests/test_cli.sh

test:
	@for t in $(UNIT_TESTS); do \
		echo ""; \
		echo "━━━ $$t ━━━"; \
		bash "$$t" || exit 1; \
	done
```

Language targets:

- Shell: `bash tests/test.sh`
- Python: `python -m pytest tests/ -v`
- Go: `CGO_ENABLED=0 go build -trimpath -buildmode=pie -ldflags "-X main.version=$(VERSION)" -o $(BINARY) ./cmd/project/`; `go test ./...`; `test-root` with sudo when required
- C#: `dotnet build <Project>/<Project>.csproj -c Release`; `dotnet test <Tests>/<Tests>.csproj --no-build -v normal`

## 8. COMPLETIONS AND MAN PAGES

Completions: `completions/_project` for zsh and `completions/project.bash` for bash; complete `-h`, `--help`, `-V`, `--version`, and subcommands/options.

Man page naming:

| Pattern | Section |
|---------|---------|
| `man/project-name.8.md` | CLI commands |
| `man/project-name.conf.5.md` | Config file format |

Front matter: `title` uppercase, `section`, `header`, `footer` equal to project name only. Omit `date`; never put version or date in `footer`.

Section 8 requires NAME, SYNOPSIS, DESCRIPTION, COMMANDS, OPTIONS, EXAMPLES, EXIT STATUS, FILES when relevant, SEE ALSO. Section 5 requires NAME, SYNOPSIS, DESCRIPTION, OPTIONS, SECURITY, EXAMPLES, SEE ALSO.

`install` installs prebuilt man files only; the `man` target compiles them.
