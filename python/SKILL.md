---
name: python
description: "Class-level umbrella for Python development tooling: CLI first-run setup for pipx/uv apps, debugpy/pdb remote debugging, and related Python workflows."
tags: ["python", "debugging", "cli", "devops"]
---

# Python Umbrella Skill

Consolidated skill for Python-related agent tasks.

## CLI First-Run Setup
Install, launch, and verify Python-based CLI/web apps on macOS, especially pipx/uv-hosted tools that need bootstrap, startup token, or LAN exposure.

### Project-local SDK and CLI

1. Check the project's Python constraints and environment manager. For a new pip project, verify `python3 --version`, create `python3 -m venv .venv` with a compatible interpreter, and exclude `.venv/` from Git. Reuse an existing project environment rather than recreating it.
2. Install with `.venv/bin/python -I -m pip install PACKAGE` and verify with `.venv/bin/python -I -m pip check`. If diagnostics disagree, inspect `.venv/bin/python -I -c 'import sys, modal; print(sys.executable, modal.__file__)'` (substitute the actual import). Check the editor interpreter before changing dependencies — the agent or editor may resolve a different environment.
3. Run `.venv/bin/CLI` explicitly. If inherited Python paths contaminate imports, use `(unset PYTHONPATH PYTHONHOME; .venv/bin/CLI ...)` — activation alone does not clear them, and `-I` can hide local modules needed by the application.
4. For authenticated services, verify the intended account with a read-only API call before browser setup. Reuse working credentials unless a new login or rotation was requested. Never print tokens. Verify the requested operation separately — listing resources does not prove remote execution.

For Modal, check `.venv/bin/modal app list --json` for successful exit and a JSON array without displaying its contents. If authentication is needed, use `.venv/bin/python -m modal setup` and repeat the probe. For an authorized quickstart, run `.venv/bin/modal run get_started.py`; verify the remote worker output, expected return value and successful completion. Report the run URL. A default `@app.function()` run does not verify GPU access. When asked to verify an earlier run, inspect the local script and query `.venv/bin/modal app logs <app-id> --timestamps --show-function-call-id` using the ID from that run's URL instead of starting another billable job. Attribute worker output to the remote logs and the local entrypoint's printed return value to the original CLI output; do not infer one from the other.

## Debugging
Debug Python: pdb REPL + debugpy remote (DAP). Covers local breakpoints, post-mortem, remote attach, pytest integration, and Hermes-specific processes.

See original `python-debugpy` for recipes, pitfalls, and cross-references to systematic-debugging.

## References
- Original skill bodies archived.
- `references/building-python-mcp-servers.md` — Patterns for building custom MCP servers in Python, Liferay portal scraping without browser, venv isolation pitfalls, and Hermes registration.
