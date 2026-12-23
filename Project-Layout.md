# Project Layout

## Entry point

`rho build` falls back to these entry points in order:

1. `pressSRC/main.pressl`
2. `main.pressl` in the project root

You can also pass a `.pressl` file path to `rho build`. If the file is inside a directory named `pressSRC`, the project root is its parent directory.

All `.pressl` files under the project root are scanned for `steal()` and `use()` forms. Only the entry file is compiled; other files are compiled when imported with `import()` or when their definitions are needed by the build scan.

## Files

| Path | Role | Committed? |
|------|------|------------|
| `pressSRC/main.pressl` | Default entry source | Yes |
| `main.pressl` | Fallback entry source | Yes |
| `rho.list` | Dependency record and user settings | Yes |
| `press-plugins.json` | Plugin pins (versions and digests) | Yes |
| `plugin.json` | Plugin manifest for plugin projects (written by `rho build` when absent) | Yes (plugin projects) |
| `bin/<name>.Rhoplugin` | Built plugin binary | No (generated, git-ignored) |
| `pressINDEX/<language>/<library>.json` | Member lists written by `rho build` | No (generated, git-ignored) |
| `press.ll` | Human-readable LLVM IR of unit 0 | No |
| `press.o`, `press_unit_<N>.o` | LLVM object files | No |
| `press_plugins_gen.rs` | Generated plugin table for `press_rt` | No |
| `press-dictionary.md` | Language and plugin dictionary written by `rho code` | No |
| `<binary>` | Compiled executable (default `press`) | No |
| `pressSRC/*.pressl` | Source files | Yes |
| `ecosystems/*.toml` | Optional project-local registry overrides | Yes |

## Source language notes

- Statements are grouped into logical lines by parenthesis balance. An expression can span multiple lines.
- A line whose first non-space character is `#` is a comment.
- Top-level `def` forms must be complete logical lines.
- The compiler runs static type checking and foreign-name resolution before LLVM codegen.

## Language packages are global

Installed packages do not live in the project tree. They are installed under the global store:

```
$PRESS_RHO_HOME/            (or $HOME/.rho/ when unset)
  <language>/               language sandbox and .rho-environment.json manifest
    toolchain/              optional backend runtime installed without root
  shims/                    cached compiled shim objects
  runtime/<language>/<version>/   cached pinned runtimes
  plugins/<tag>/<version>/  installed plugins
  permissions.toml              agent tool permissions (optional)
  agents.json                   agent scan result
```

Libraries are compiled to WASM and linked into the produced binary at build time, so the binary does not read the store at run time. `PRESS_RHO_HOME` selects the store used by `rho` build and other `rho` commands.
