# Repository instructions

- Inspect the default branch, existing code and open pull requests before changes. Work through focused pull requests; never modify upstream repositories.
- Complete authorized work without repeated approval; continue independent workstreams when blocked and report actual results.
- Prefer simple, maintainable solutions. Preserve unrelated behavior and user data. Protect Hetzner API tokens, DNS record updates and cleanup, certificate issuance.
- Validate using `bash -n hook.sh` and ShellCheck when available; mock Hetzner API responses. Never test against real accounts or production systems without explicit authorization.
- Review the full diff, update affected documentation, add regression coverage when applicable and report verification limitations. Never bypass required checks.
