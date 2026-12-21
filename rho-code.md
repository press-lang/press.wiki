# rho code

```
rho code [<prompt>]
```

Write Press code with a coding agent. `rho` writes the Press dictionary to `press-dictionary.md` in the current directory, then starts the agent with a prompt that names that file and tells it to check its work with `rho build`.

## Agent detection

`rho code` uses `supported_agents()`: detected agents with an executable on `PATH` and a known interactive prompt command line. If no supported agent is found, it prints an error and exits with status 1.

Supported agents and how the initial prompt is passed:

| Agent id | Arguments |
|----------|-----------|
| `claude`, `codex`, `cursor`, `droid`, `vibe`, `auggie` | `<prompt>` |
| `opencode`, `kilo`, `junie` | `--prompt <prompt>` |
| `gemini`, `qwen`, `cline`, `copilot`, `agy` | `-i <prompt>` |
| `kiro` | `chat <prompt>` |
| `devin` | `-- <prompt>` |
| `goose` | `run --text <prompt> --interactive` |

Other known agents (for example `kimi`, `crush`, `amp`, `grok`, `pi`, `openclaw`, `nanocoder`, `blackbox`, `qoder`, `codebuddy`, `trae`, `iflow`, `stakpak`, `vtcode`, `openhands`, `hermes`, `zeroclaw`, `pool`, `cortex`, `autohand`, `deepagents`, `fast-agent`, `ante`, `mcode`, `octomind`) are detected by `rho --agent agents scan` but are not offered by `rho code`. All 42 known agents support both MCP and ACP.

## Prompt screen

Run `rho code` with no prompt in a terminal to open the prompt screen:

- Left: type the request.
- Right: the Press dictionary. `↑`/`↓` scroll one line; `PgUp`/`PgDn` scroll 10 lines.
- `Tab` / `Shift+Tab` cycle the detected agents.
- `Enter` sends; an empty prompt shows `Type a prompt first.`
- `Esc` cancels and exits.

## With a prompt argument

`rho code <prompt>` skips the prompt screen. `RHO_AGENT` selects an agent by id if supported; otherwise the first supported agent is used.

## Dictionary

`press-dictionary.md` contains:

- The language reference: program layout, values, bindings, conditionals/loops/functions, arrays, imports and foreign calls, plugin calls
- All 15 native builtins with descriptions
- The installed plugins with tag, version, install path, and each declared function with its timeout
- Skipped plugin directories, if any

The file is regenerated on each run, so it follows plugin installs and removals. `LANGUAGE_REFERENCE` and `BUILTIN_DOCS` live in `src/rho_dictionary.rs`; a unit test checks that every builtin in `resolve::builtin_names()` is documented.

## Agent prompt

The composed prompt says:

- Write Press source in `.pressl` files; entry point is `pressSRC/main.pressl` or `main.pressl`
- Use only syntax, builtins, languages and plugin tags listed in the dictionary
- Run `rho build` in the project root to check the work
- Do not edit `press-dictionary.md`; rho regenerates it

The agent runs with the current directory as its working directory. Its exit status is passed through.
