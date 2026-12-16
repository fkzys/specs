## 4. PYTHON

- CLI entry points use `argparse` with `--version` and exit through `main()`
- Packages provide `__main__.py` calling `main()`
- Errors print to stderr with `Error:` prefix and exit 1
- Tests are pytest-compatible classes; filesystem work uses `tmp_path`; subprocess calls are mocked
- SOPS helper runs `sops -d file`, parses with `yaml.safe_load`, and reports `CalledProcessError` and missing `sops` on stderr

## 5. C

- `CFLAGS ?= -O2 -Wall -Wextra -Werror`
- Errors print `project: description: strerror(errno)` to stderr
- Resolve paths with `realpath(file, NULL)` before use and `free` the result
