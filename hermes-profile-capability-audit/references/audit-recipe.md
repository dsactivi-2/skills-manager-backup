# Profile Capability Audit — Recipe

Goal: verify what a *specific* Hermes profile actually has (skills / MCP / tools /
where each lives), instead of trusting a claim like "7 skills, 1 MCP".

## Core pitfalls

- `skills_list` (the tool) = **global** catalog. Never answer profile inventory from it.
- Folder count ≠ skill count (category dirs bundle many SKILL.md).
- `.bundled_manifest` = **bundled subset only**, not full installed count.
- Full count: `hermes -p <name> skills list` summary line and/or SKILL.md count under `skills/` excluding `.hub` / `.archive` / quarantine.
- Default profile home is `~/.hermes` (not under `profiles/`).

## Authoritative sources

| What | Source | Notes |
|------|--------|-------|
| MCP | `config.yaml` → `mcp_servers` | Check `enabled`; keys in profile `.env` |
| Skills full | `hermes -p <name> skills list` + SKILL.md count | Prefer CLI summary line |
| Skills bundled | `skills/.bundled_manifest` | Subset only |
| Disabled | `skills.disabled` | Empty = none |
| Toolsets | `platform_toolsets` + `hermes tools list` | Parse tools list with Python; macOS awk breaks on ✓ |
| Usage | `skills/.usage.json` | Curator sidecar |

## Read-only stdio verification outside the launcher

1. Prefer `hermes -p <name> mcp test <server>` when the launcher preflight is clear. If the launcher cannot safely run, test an already installed, trusted stdio entrypoint independently. Do not trigger installs or updates. This tests the server, not Hermes tool registration.
2. Resolve the exact enabled `command`, `args`, working directory and environment from the target profile. Start with `subprocess.Popen` using an argv list, pipes and no shell. Set `HERMES_HOME` to the profile directory; pass only required runtime variables and target credentials in memory. Do not inherit default-profile service credentials, print secrets or source an env file as shell code.
3. Send newline-delimited JSON-RPC: `initialize` with supported protocol version, capabilities and clientInfo → `notifications/initialized` (no id) → `tools/list` → `tools/call` for one listed, schema-checked, read-only operation. Match response IDs, follow pagination before reporting totals, bound the entire exchange and reap the child in `finally`.
4. Reject RPC errors, `isError`, embedded service errors and unexpected data shapes. Validate a minimal result in memory (for example, `project-all` returning project records with `projectId`); report only status and non-sensitive counts. A legitimate empty list confirms the response, not access to any particular resource. Never infer write permissions from a read.

## MCP inventory and selective removal

1. Start from the verified installation root, not a possibly named `HERMES_HOME`. Include default and registered named profiles, even empty ones. Inspect hidden, deleted, measurement and symlinked directories separately; resolve shared config and skill paths before counting or writing. Reject ambiguous targets. A directory alone does not establish a distinct profile.
2. Parse each `config.yaml` locally. Use `servers = config.get('mcp_servers') or {}`. Track `enabled is False` separately from an omitted switch. Index `(profile, exact_name)` pairs in both directions; count names, assignments and zero-server profiles. Match by key, not by fuzzy URL or hosting domain. A hosted application can be unrelated to its hosting provider's MCP.
3. Check absolute command paths with `os.access(path, os.X_OK)` and referenced local entrypoints separately. Compare `manage_connections(action='status', kind='mcp')` to the active profile only. Do not propagate that status or tool count to sibling profiles. For a requested live test use the profile's own read-only probe; discovery does not establish account permissions.
4. Freeze the numbered selection and its profile membership. Compare the dry-run set with that selection, including disabled-only filters, and show the protected exceptions. Keep raw YAML and credentials out of output. Preserve a private recovery copy before changes. A request to remove a configuration is not permission to revoke tokens, uninstall an app or delete an external service.
5. For config-only batches, verify the installed `hermes_cli/config_store.py` API first. In a separate process per approved profile, using the managed Python, checkout as cwd and `HERMES_HOME` set to the exact profile directory, use the following pattern. `approved` is the exact key list from the dry run; `before` is the parsed per-profile snapshot, kept private. Use only simple keys without dots because the store interprets dots as path separators.

```python
from copy import deepcopy
from hermes_cli.config_store import ConfigStore
import yaml

path = home / 'config.yaml'
assert not path.is_symlink() and path.resolve() == path
store = ConfigStore.for_home(home)
assert store.config_path == path
version = store.cas_version()
assert yaml.safe_load(path.read_bytes()) == before
expected = deepcopy(before)
for key in approved:
    assert key and '.' not in key
    del expected['mcp_servers'][key]
store.patch_keys(unset_keys=['mcp_servers.' + k for k in approved],
                 expected_version=version)
after = yaml.safe_load(path.read_bytes())
for doc in (after, expected):
    if doc.get('mcp_servers') == {}:
        doc.pop('mcp_servers')
assert after == expected
```

6. Stop on a stale version or unexpected delta. Writes are atomic per file, not across profiles. Re-read all scoped profiles and compare against the originals minus only approved pairs, including unchanged profiles. Report partial progress if interrupted. Reload MCP discovery separately from any gateway restart.

## Audit refresh and documentation

- Rebuild the profile table and server table from the same fresh snapshot. Compare the exported pair set and row count to the source and check each profile total; aggregate totals alone can hide a swapped assignment. Use semicolon CSV with UTF-8 BOM for Excel, no raw command arguments, URLs, tokens or headers. Preserve the verification date of untouched audit sections.
- When documentation edits are authorized, use `hermes-profile-soul-agents` and `agents-md`. Check profile roots, active workspace mirrors, specs, handoffs and operating guides. Correct stale tool routes and login instructions, not unrelated product names, installed skills or historical evidence. Keep one bidirectional inventory and link it from instructions instead of freezing tool counts there. Back up, compare, lint and verify the final text. Distinguish `/reload-mcp` from a fresh session for startup instructions.
- When MD5 is requested, hash the final scoped documents and exports after all edits, excluding the manifest, backups and credentials. Verify every entry independently (`md5 -q` on macOS); report a new manifest as new. Checksums detect file changes, not correctness or authenticity.

## Version and pin audit

- Before invoking the launcher, inspect `installs/*/source-completion-pending` and map each marker to its installation; a diagnostic invocation may resume update work. Compare source HEAD, local diff, bundle install stamps and stable feed separately. Protect intentional local lock overrides before recommending an update.
- Compare `pm/lock.json` with the matching release and target stable tag, `tools/facts.json` with present store entries, and actual executable versions with shell PATH. A cached version is not a pin. Read `packages.venv.environment` and `resolved_lock` from the relevant installation's `facts.json`; do not assume checkout `venv` is active.
- Run `uv pip check --python <managed-venv>/bin/python` and capture both streams. If present, use the checkout's `pm.pip_check.unexpected_incompatibilities(report, resolved_lock_path)` on the original report. Distinguish a documented override from an unexpected conflict; an unparsed report is not a pass.
- Separate direct exact requirements, ranges, platform markers, resolver locks and installed distributions. Compare registry latest with the supported branch and upstream release pin. Cite manifest comments or Git history for the reason; label individual motives unknown when unsupported. Recommend coordinated updates rather than upgrading a managed environment package by package.

## Fast commands

```bash
hermes profile show <name>
hermes -p <name> mcp list
hermes -p <name> skills list | tail -5
hermes -p <name> tools list
scripts/hermes-profile-inventory.sh <name>
```

## Gotchas

- Typos: batbares / barbarez → `barbares`
- Never `grep -r` over `$HOME` — scope `~/.hermes`
- After skill/MCP copy: `/reload-skills`, `/reload-mcp`, or new session
- Field example: barbares ~69 manifest lines vs 85 full skills — both valid for different questions
