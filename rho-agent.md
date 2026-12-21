# rho --agent

`rho --agent <subcommand>` enables experimental agent support. Without `--agent`, these subcommands do not exist.

Supported subcommands:

- `rho --agent agents scan | agents browse`
- `rho --agent tools check <tool> [--as <agent>]`
- `rho --agent tools list [--as <agent>]`
- `rho --agent build [<path>] [--as <agent>]`
- `rho --agent help [topic] [--as <agent>]`
- `rho --agent manage install [--as <agent>]` (install only; uninstall is never available)
- `rho --agent @press-rs-lib create --name <plugin> [--lang rust] [--path <dir>]`
- `rho --agent dispatch [--path <dir>]`

Any other subcommand prints an error and exits with status 1.

## Agent detection

`rho --agent agents scan` looks for known MCP+ACP agents:

- Checks each agent's binaries on `PATH` in preference order and its config directory under `$HOME`.
- Writes an index to `<store root>/agents.json` with schema 1.
- Prints the number found, the file path, and each agent name.

`rho --agent agents browse` needs a terminal. It reads `agents.json` (or scans and writes it if missing) and opens a read-only list: `↑`/`↓` or `j`/`k` move, `q`/`Esc` quit.

The 42 known agents in `src/rho_agent.rs`: claude, codex, cursor, cline, gemini, opencode, qwen, kilo, kiro, copilot, droid, kimi, vibe, crush, goose, amp, auggie, devin, grok, agy, junie, pi, openclaw, nanocoder, blackbox, qoder, codebuddy, trae, iflow, stakpak, vtcode, openhands, hermes, zeroclaw, pool, cortex, autohand, deepagents, fast-agent, ante, mcode, octomind.

## Tools and permissions

`rho --agent tools check <tool> [--as <agent>]`:

- Checks `permissions.toml` and prints `{"ok":true,"tool":...,"agent":...}` or exits 1 with a `stage: "permissions"` error.
- `--as <agent>` or `--as=<agent>` selects a per-agent policy.

`rho --agent tools list [--as <agent>]` prints `{"ok":true,"agent":...,"tools":[{"tool":...,"allowed":...}, ...]}` for known tools: `build`, `help`, `manage-install`, `manage-uninstall`.

See [Permissions](Permissions).

## Agent build and help

- `rho --agent build [<path>] [--as <agent>]` enforces the `build` permission, forces `--json`, and runs `rho build`.
- `rho --agent help [topic] [--as <agent>]` enforces the `help` permission and prints the usage guide. The optional topic is accepted and ignored.

## Agent manage

- `rho --agent manage install [--as <agent>]` enforces `manage-install`, then refuses with a JSON error: ``manage install` has no non-interactive CLI yet; use the rho TUI to install plugins`.
- `rho --agent manage uninstall [--as <agent>]` is always denied by the permissions policy.

## Plugin scaffold

`rho --agent @press-rs-lib create --name <plugin> [--lang rust] [--path <dir>]`:

- Requires `name`; the name must be a safe directory name.
- Only `rust` is scaffolded; any other language is a `stage: "validate"` error.
- Creates a plugin crate with a manifest and prints `{"ok":true,"tool":"@press-rs-lib create","name":...,"path":...}`.
- Permission-gated by the `@press-rs-lib create` tool.

## Dispatch

`rho --agent dispatch [--path <dir>]` reads one JSON object per line from stdin:

```json
{"tool": "...", "arguments": {...}, "agent": "..."}
```

and writes one result object per line to stdout. Blank lines are skipped; EOF ends the loop. `arguments` must be a JSON object (or null). Permissions are enforced before any tool runs.

The standard hub provides:

- Native tools: `build`, `help`, `manage-install`, `manage-uninstall`, `@press-rs-lib create`
- A built-in `fs` MCP server rooted at the working directory (`--path`, default current directory):
  - `mcp:fs:read` with `{"path": "..."}` — reads a UTF-8 file, confined to the root
  - `mcp:fs:list` with `{"path": "..."}` — lists directory entries, sorted
  - Paths that escape the root are errors

`build` accepts an optional `path` string argument and invokes `rho build --json <path>`; `help` accepts an optional `topic`; `@press-rs-lib create` accepts `name`, `lang`, and `path`. Malformed JSON lines return a `stage: "parse"` error.
