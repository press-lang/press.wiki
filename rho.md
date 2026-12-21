# rho

`rho` is the package tool, builder, and terminal UI for press. It is built from `src/rho.rs` with helper modules under `src/rho/` and `src/rho_ui/`.

## Commands

`rho` has exactly four top-level commands:

| Command | Page | Purpose |
|---------|------|---------|
| `rho init` | [rho init](rho-init) | Create `pressSRC/main.pressl` and `rho.list` |
| `rho build [<path>] [options]` | [rho build](rho-build) | Scan, install/prepare libraries, compile and link |
| `rho code [<prompt>]` | [rho code](rho-code) | Write Press code with a coding agent |
| `rho help` | [rho help](rho-help) | Print the usage guide |

`rho help`, `rho --help` and `rho -h` print the same guide.

Any other command prints `Unknown command: <name>`, prints the guide, and exits with status 1. The old commands `index`, `sandbox`, `env`, `plugin` and `manage` are not commands; indexing is part of `rho build`, and plugins/environments are managed from the no-argument menu.

## No arguments

- In a terminal (stdin and stdout are both terminals), `rho` opens the chooser [Menu](Menu).
- Outside a terminal, `rho` prints the usage guide and exits.

The chooser has five entries: `init`, `build`, `code`, `manage`, `help`. It is the only way to reach the `manage` view.

## Hidden agent mode

`rho --agent <subcommand>` enables experimental agent features. Without `--agent`, those subcommands do not exist. See [rho --agent](rho-agent).

## Store

`rho` uses the global store from `PRESS_RHO_HOME`, or `$HOME/.rho` when unset. `rho` prepends its own executable directory to `PATH` at startup so companion binaries such as `press_wasm_frontend` and `wasm_frontend_default` are found.
