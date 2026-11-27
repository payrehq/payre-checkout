# Repository Guidelines & CI/CD Standards

## Public Repository CI/CD Management

1. **Trigger & Path Filtering**: Only non-runtime documentation (`README.md`, `LICENSE`, `.gitignore`) is excluded from CI triggers. Never blanket-exclude `.github/**`.
2. **Supported Node.js Runtime**: Run validation and package publishing using supported Node.js 22 LTS.
3. **Concurrency Control**: Outdated commits are automatically cancelled on branch pushes. Release tags (`v*`) are protected from cancellation.
4. **Timeouts**: All jobs specify explicit timeouts (`timeout-minutes: 10–15`).
