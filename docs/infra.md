## 9. INFRASTRUCTURE

Infrastructure repositories are not packages. They follow Python patterns, use Jinja2 templates for service configs, and keep secrets in SOPS-encrypted files. Deployment targets and hosts resolve from SOPS data; tests mock SSH and HTTP.

## 10. DEPENDS

One dependency per line; `#` starts a comment.

```
system:python3
system:btrfs
system:ukify
gitpkg:verify-lib
```

- `system:<pkg>` resolves through the system package manager
- `gitpkg:<name>` resolves through gitpkg collections
- Go projects use `go.mod` and `go.sum` instead
