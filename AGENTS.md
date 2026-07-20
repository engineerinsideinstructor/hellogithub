# AGENTS.md

## Cursor Cloud specific instructions

### Repository state

This repository (`hellogithub`) is currently a placeholder/documentation repo. It contains only:

- `README.md` — "Hello World"
- `Feature-test.md` — "Hello feature world..."
- `.gitignore` — GitHub's default Python template (no Python code is present yet)

There is **no application code, no dependency manifest, no build system, no test suite, and no runnable service** at this time. As a result there is nothing to install, build, lint, run, or test.

### Environment

The VM already provides the tooling that would be needed if code is added:

- Python `3.12.x`
- Node.js `22.x`
- Git `2.43.x`

The startup/update script is intentionally a near no-op: it only installs dependencies if a recognized manifest (`requirements.txt`, `pyproject.toml`, or `package.json`) later appears at the repo root. When real application code and a dependency manifest are added, revisit the update script and this file to add the appropriate install/build/lint/test/run commands.
