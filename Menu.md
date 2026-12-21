# Menu

Running `rho` with no arguments in a terminal (stdin and stdout are terminals) opens the ratatui chooser. Outside a terminal, `rho` prints the usage guide instead.

## Commands

The chooser lists five commands:

| Entry | Description |
|-------|-------------|
| `init` | Create the project layout (`pressSRC/main.pressl` and `rho.list`) |
| `build` | Find a `main.pressl` anywhere on the disk, then build it |
| `code` | Type a prompt and have an agent write Press code |
| `manage` | Manage plugins and language environments |
| `help` | Show the usage guide |

Choosing `manage` runs `cmd_manage` in `rho` (see [Manage](Manage)). Other commands are dispatched as if typed on the command line.

## Keys

| Key | Action |
|-----|--------|
| `↑` / `k`, `↓` / `j` | Move selection |
| `Enter` | Run selected command |
| `/` | Search for a project directory |
| `q` / `Esc` | Quit |

The current directory is the default project directory for the chosen command.

## Project search with `/`

Pressing `/` searches the home directory for directories containing a `.pressl` file or a `rho.list`.

- Search depth is limited to 12 levels below home.
- Hidden directories and these names are skipped: `target`, `node_modules`, `proc`, `sys`, `dev`, `run`, `boot`, `lost+found`, `snap`.
- Type to filter: every whitespace-separated term must appear in the project path (case-insensitive).
- `↑`/`↓` move, `Backspace` deletes a filter character, `Enter` picks, `Esc` cancels.

Picking a project with `/` sets the working directory for the next command.

## Build search

Choosing `build` opens a project search from the filesystem root for directories containing `main.pressl`. A `pressSRC` directory maps to its project directory. When you pick a project, `rho` changes to that directory and runs `rho build <project>`.

The same filter and keys apply. `Esc` cancels the search and returns to the menu.
