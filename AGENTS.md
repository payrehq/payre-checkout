# Repository Guidelines & CI/CD Standards

## CI/CD and GitHub Actions Resource Management

1. **Trigger & Path Filtering**: Changes to markdown, documentation (`docs/**`), and assets are ignored from triggering CI.
2. **Matrix Optimization**: Fast routine CI validation runs on standard LTS Node.js with dependency caching enabled, avoiding unnecessary matrix bloat on pushes.
3. **Concurrency Control**: Outdated commits are automatically cancelled on branch pushes. Release tags are preserved without cancellation.
4. **Timeouts**: All jobs specify explicit timeouts to prevent runaway processes.
