# Contributing

Contributions to Dehydrated Hetzner Cloud Hook are welcome. Follow the [code of conduct](CODE_OF_CONDUCT.md), [accessibility guide](ACCESSIBILITY.md) and [support guidance](SUPPORT.md).

Read [README.md](README.md) for prerequisites. Keep changes focused, preserve existing behavior and use synthetic credentials and fixtures. Validate using `bash -n hook.sh` and ShellCheck when available; mock Hetzner API responses. Never test destructive operations on production systems.

## Pull requests

1. Search existing issues and pull requests; create a dedicated branch.
2. Explain the problem and change, update documentation and include relevant regression coverage.
3. Review the diff for secrets, unrelated edits and security implications.
4. Report checks run and limitations. Respect existing license and attribution requirements.

Report vulnerabilities privately using [SECURITY.md](SECURITY.md).
