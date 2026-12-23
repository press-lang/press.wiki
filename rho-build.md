# rho build

```
rho build [<path>] [--json] [--jobs N] [--codegen-units N] [--timings=json] [--debug] [--dump-ir]
```

Build a press project.

## Path argument

`<path>` can be:

- A project directory
- A directory named `pressSRC` — its parent is used as the project root
- A `.pressl` file — its directory is the project root (or the parent of `pressSRC`), and the file is the entry point

With no path, the current directory is the project root. The entry point is `pressSRC/main.pressl` if it exists, otherwise `main.pressl`. At most one path argument is allowed.

## Options

| Option | Effect |
|--------|--------|
| `--json` | Print the success result as one JSON object; failures already use JSON |
| `--jobs N` or `--jobs=N` | Parallelism for codegen units and env/shim stages; default is available CPU count |
| `--codegen-units N` or `--codegen-units=N` | Deterministic codegen partition count; default 1 |
| `--timings=json` or `--timings` | Write one JSON timing line per build stage to stderr |
| `--debug` | Build ARC runtime with poisoning and exit-time leak report (diagnostic only) |
| `--dump-ir` or `--dump-wasm-ir` | Write lowered WASM LLVM IR next to each cached object |
| `--help` or `-h` | Print build usage |

Environment equivalents:

- `RHO_JSON=1|true|yes` — same as `--json`
- `RHO_TIMINGS=1|true|yes` — same as `--timings`
- `PRESS_WASM_DUMP_IR=1` — same as `--dump-ir`

Unknown options fail with a JSON error (`unknown build option '...'`). `--timings=<other>` fails with `--timings requires --timings=json`. `--arc` and `--no-arc` are rejected (ARC is mandatory).

## Pipeline

1. Ensure host toolchains for every language found in `.pressl` files. A missing toolchain is installed into the language sandbox (`$PRESS_RHO_HOME/<language>/toolchain`) without root when apt/dpkg is available; otherwise it may be installed through `apt`, `dnf`, `zypper` or `pacman` after confirmation in a terminal, and non-terminal runs error with the install command.
2. Scan all `.pressl` files under the project root with the AST scanner, expand `steal(*AUTO*)` markers, write `pressINDEX/<language>/<library>.json` (with auto-steal member lists and arities where found; empty placeholders otherwise), write member spellings, and rewrite `rho.list` (keeping user `binary`, `runtimes`, `bridge` (legacy, ignored), `plugins`).
3. Read the output binary name from `rho.list` (default `press`).
4. Check runtime pins and offer/install missing runtimes (see [Runtime Pins](Runtime-Pins)).
5. Prepare language environments in parallel: canonicalize aliases, lock each language sandbox, skip package installation for libraries reported by `builtin_check`, and install or reuse each library.
6. Fill empty `pressINDEX` member lists from installed sandboxes (`scan_library_members`).
7. Collect shims needed by languages in `rho.list`.
8. Resolve plugins used by explicit `@tag` calls against `press-plugins.json` and the store. Builds never install plugins. An installed plugin used without a pin joins the build at its installed version; a pin that is missing or whose digest mismatches is an error.
9. Analyze the entry source: parse, fold top-level lets, resolve steals/uses, type check, infer representations, validate pressUI runs.
10. Generate LLVM IR in parallel units (`--codegen-units`, bounded by `--jobs`). Writes `press.ll`, `press.o` (or `press_unit_N.o`).
11. Build the WASM guest modules in parallel: each language's `frontend` command emits a `.wasm` module for the installed libraries, `wasm_lower` validates and lowers each module to a native object, and a shared WASM runtime object is built once. Build `press_rt` (ARC/plugin host) when needed; generate `press_plugins_gen.rs`.
12. Link with `ld.lld` to `<project>/<binary>`. In plugin mode, link to the manifest executable (`bin/<name>.Rhoplugin`) and embed the manifest in the file.

When `rho.list` has `"plugins": true`, the build makes an installable plugin binary instead. It uses `plugin.json` from the project root if present, or generates one (tag from `binary` or the directory name, version `0.1.0`, all top-level `def`s except `main`). The binary is written to the manifest's `executable` path (`bin/<name>.Rhoplugin`), the manifest is embedded at the end of the file, and `main` serves plugin protocol version 1. See [Plugins](Plugins).

## Output and errors

Terminal progress shows each stage with a spinner, then `✔` or `✘` with its duration, plus a streaming log pane. `q` / `Esc` / `Ctrl+C` cancels the build. Non-terminal runs print the same stages as plain text.

On success (non-JSON):

```
Build successful: <path to binary>
```

On success with `--json`:

```json
{"ok":true,"command":"build","project":"/abs/project","output":"/abs/project/press"}
```

On failure, one JSON object is printed to stderr and the process exits with status 1:

```json
{"ok":false,"command":"build","project":"/abs/project","stage":"<stage>","error":"<message>"}
```

`stage` prefers a named lane stage (`validate`, `lower`, `frontend`, `runtime`) from the error prefix, otherwise the pipeline step that failed. A cancelled build prints:

```json
{"ok":false,"command":"build","project":"/abs/project","cancelled":true,"error":"build cancelled"}
```

and exits with status 130.

Diagnostics collected during the build are shown after the summary: an interactive pager (`n`/`j` next, `p`/`k` previous, `Enter` jump to `file:line`, `q`/`Esc` quit) in a terminal, or plain lines otherwise.

## Local registry overrides

If the project has an `ecosystems/` directory and `PRESS_RHO_REGISTRY` is unset, `rho build` sets `PRESS_RHO_REGISTRY` to that directory for the build. See [Ecosystems](Ecosystems).
