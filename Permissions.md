# Permissions

Agent tools are gated by `$PRESS_RHO_HOME/permissions.toml` (or `$HOME/.rho/permissions.toml`).

## File format

```toml
[tools]
build = "allow"
help = "allow"
manage-install = "allow"
manage-uninstall = "deny"
"mcp:fs:read" = "allow"

[agents.claude.tools]
build = "deny"

[mcp.fs.tools]
read = "deny"

[agents.claude.mcp.fs.tools]
read = "allow"
```

Accepted value spellings (case-insensitive):

- Allow: `allow`, `true`, `yes`, `1`
- Deny: `deny`, `false`, `no`, `0`

Keys and values may be quoted with `"` or `'`. Comments start with `#` (or `;` on a whole line). Malformed lines and unknown sections are ignored.

## Known tools

`known_tools()` returns: `build`, `help`, `manage-install`, `manage-uninstall`.

Uninstall is special: `manage-uninstall`, `manage uninstall` and `manage-uninstall` are always denied, even if the file says allow.

MCP tools are named `mcp:<server>:<name>`. `mcp:<server>` (no second colon) is treated as `(server, "*")`.

## Resolution order

`is_agent_tool_allowed(store_root, agent, tool)`:

1. Uninstall tools: always denied.
2. Missing or unreadable file: allowed (except uninstall).
3. With an agent and an `mcp:` tool:
   - `[agents.<agent>.mcp.<server>.tools]` entry for `<name>`
   - then the same agent+MCP table with key `"*"` (when name is not `*`)
   - then `[mcp.<server>.tools]` entry for `<name>`
   - then the same MCP table with key `"*"` (when name is not `*`)
   - then `[agents.<agent>.tools]` entry for the full `mcp:...` string
   - then `[tools]` entry for the tool
   - otherwise allowed
4. With an agent and a non-MCP tool:
   - `[agents.<agent>.tools]` entry
   - then `[tools]` entry
   - otherwise allowed
5. Without an agent and an `mcp:` tool:
   - `[mcp.<server>.tools]` entry for `<name>`, then `"*"`
   - then `[tools]`
   - otherwise allowed
6. Without an agent and a non-MCP tool: `[tools]`, otherwise allowed.

## Enforcement

`enforce_for_agent` returns an error string:

- With agent: ``permission denied for agent `<agent>` tool `<tool>` (stage: permissions)``
- Without agent: ``permission denied for tool `<tool>` (stage: permissions)``

`rho --agent` commands print a JSON object with `ok: false`, `tool`, `agent`, `stage: "permissions"`, `error` and exit with status 1 when denied.

## Inspecting

```
rho --agent tools list [--as <agent>]
rho --agent tools check <tool> [--as <agent>]
```

`list` prints each known tool with its `allowed` value and always exits 0. `check` exits non-zero when denied.
