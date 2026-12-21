# Manage

`manage` is available only from the no-argument chooser [Menu](Menu). There is no `rho manage` command; typing it is an unknown-command error.

## Password check

Before opening the manage view, `cmd_manage` verifies the system password:

- If running as root, it continues.
- Otherwise it runs `sudo -v` with inherited stdio.
- If that fails, it prints `Error: \`manage\` requires the system password` and exits with status 1.

## Manage chooser

The view has two entries:

- Plugins
- Language environments

Keys: `↑`/`k`, `↓`/`j` move; `Enter` opens; `q`/`Esc` quits. After the chosen manager exits, control returns to the shell.

## Plugin manager

The plugin manager searches the home directory for directories containing `plugin.json` or a `.Rhoplugin` binary. You can install a project directory, a `plugin.json`, or a `.Rhoplugin` file.

Search screen:

- Type to filter, `Backspace` deletes, `↑`/`↓` move, `Enter` reviews a plugin, `Esc` cancels.
- Reviewing reads only the manifest and computes an install plan; no plugin code runs yet.

Review screen:

- Shows tag and version, what installing runs (`describe_install`), planned actions, digest if already built, functions with timeouts, protocol version, install target, build step if any, and a warning that the plugin is not sandboxed.
- `↑`/`↓` or `j`/`k` scroll; `y`/`Y` builds and installs; `n`/`Esc` goes back.
- This is the only place plugins are installed. Confirming replaces an installed version of the same tag/version.

Outcome screen:

- Shows the result, including a pin hint when the current project has `press-plugins.json` or `.pressl` files: `pin it for this project: add <tag> <version> to press-plugins.json`.
- Any key returns to the search.

## Environment manager

Lists language environments under the store root (`$HOME/.rho` or `PRESS_RHO_HOME`) with their size and recorded libraries. Dot-directories, `shims`, `plugins` and `runtime` are not listed as environments.

| Key | Action |
|-----|--------|
| `↑` / `k`, `↓` / `j` | Move selection |
| `d` / `D` / `Delete` | Clear the selected language environment (asks confirmation) |
| `a` / `A` | Clear all language environments (asks confirmation) |
| `r` / `R` | Refresh the list |
| `q` / `Esc` | Quit |

Confirmation accepts `y`/`Y` to clear and `n`/`N`/`q`/`Esc` to cancel.

Clearing a language removes its directory and manifest. Clearing all removes every managed language directory, including per-language compiled shim objects. The shared `shims/` directory, hidden directories, the `plugins/` tree, and `runtime/` are kept.
