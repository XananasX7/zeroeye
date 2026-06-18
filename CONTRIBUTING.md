# Contributing to Zeroeye

Thanks for your interest in contributing! This guide covers everything you need to get set up and submit a good PR.

## Prerequisites

- Python 3.9+
- Rust (stable) — [install via rustup](https://rustup.rs/)
- Go 1.21+ — for market/orderbook modules
- Node.js 18+ — for frontend

Install system deps (Debian/Ubuntu):

```bash
sudo apt update
sudo apt install -y build-essential pkg-config curl protobuf-compiler libssl-dev python3 python3-pip
curl https://sh.rustup.rs -sSf | sh -s -- -y
```

## Setup

```bash
git clone https://github.com/lobster-trap/zeroeye
cd zeroeye
python3 build.py
```

## PR Workflow

1. **Fork** the repo and create a branch from `main`:
   ```bash
   git checkout -b fix/your-feature
   ```

2. **Make your changes** — keep them focused and scoped to the issue.

3. **Run the build and diagnostics** before committing:
   ```bash
   python3 build.py
   ```
   Diagnostic artifacts are required in your PR. See [`.github/pull_request_template.md`](.github/pull_request_template.md) for details.

4. **Commit** with a clear message:
   ```bash
   git commit -m "fix: short description of what changed"
   ```

5. **Push and open a PR** against `main`. The PR title should follow the format `type: description` (e.g. `fix:`, `feat:`, `chore:`, `docs:`).

## Bounty Issues

Issues tagged with `bounty` carry a cash reward paid on successful PR merge. To claim a bounty:

- Comment on the issue to indicate you're working on it
- One bounty per contributor per issue
- PRs must pass all CI checks and include diagnostic artifacts

## Code Style

- Python: 4-space indent, type hints encouraged, `ruff` for linting
- Rust: `cargo fmt` before committing
- Go: `gofmt` before committing
- TypeScript/JS: 2-space indent

An `.editorconfig` is provided at the repo root — configure your editor to respect it.

## Questions?

Open an issue or check existing discussions.
