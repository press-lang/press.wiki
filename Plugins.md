# Plugins

A plugin is an external executable that owns one tag and exports functions. Press calls it with `name(args)@tag`.

You can write a plugin in another language against the protocol in `PROTOCOL.md`, or build it from Press source with `"plugins": true` in `rho.list`. See [Building a plugin from Press](#building-a-plugin-from-press). No Rust library is needed.

## Manifest: `plugin.json`

Located in the plugin directory. Unknown fields are rejected.

| Field | Rule |
|-------|------|
| `manifest_version` | Must be `1` |
| `protocol` | Must be `1` (host/plugin protocol version) |
| `tag` | `[A-Za-z][A-Za-z0-9_]{0,63}`; not reserved; no collision with a language key or alias (case-insensitive) |
| `version` | 1–64 chars, starts with a letter or digit, contains only letters, digits, `.`, `_`, `+`, `-`; not starting with `.` |
| `executable` | Relative path exactly `bin/<name>` (usually `bin/<name>.Rhoplugin`); no leading `/` and no `\` |
| `functions` | Non-empty list of `{ "name", "timeout" }`; names match `[A-Za-z_][A-Za-z0-9_]*`, no duplicates |
| `timeout` | `"default"` (idle deadline) or `"none"` (no idle deadline); defaults to `"default"` |
| `build_command` | Optional shell command run with `sh -c` in the source directory when the executable is missing |

Reserved tags: `press`, `rho`, `shim`, `shims`, `plugin`, `plugins`, `steal`, `use`, `arr`, `len`, `get`, `set`, `true`, `false`, `null`. Language conflict checks compare lowercased tags against every registry key and alias.

## Installation

Only the interactive [Manage](Manage) view installs plugins. The command line has no install command.

A plugin source is a directory with `plugin.json` (and usually `bin/<name>.Rhoplugin`), a `plugin.json` file, or a built `*.Rhoplugin` binary. A `.Rhoplugin` binary contains its manifest at the end of the file, so it installs by itself.

1. `plan_install` reads and validates the manifest (from `plugin.json` or from the embedded copy in a `.Rhoplugin` file), checks the executable (exists, non-empty, executable on Unix), computes its SHA-256, checks tag capitalization conflicts with installed tags, and reports whether it replaces an installed version. If the executable is missing, `build_command` must exist.
2. `describe_install` shows exactly what will run, the payload digest, functions with timeouts, protocol version, target directory, build step, and a warning that the plugin is not sandboxed.
3. `install(store, path, trust, force)` requires `trust = true` and `force = true` to replace an installed version.
4. If the executable must be built, `build_command` runs in the source directory; the executable must then exist.
5. The plugin executable is started and a handshake runs:
   - Host sends `HELLO` (message type 1) with the protocol version (u16 big-endian).
   - Plugin must answer `HELLO_REPLY` (type 10) with protocol, tag, version.
   - Protocol, tag (case-insensitive) and version must match the manifest.
   - Timeouts: handshake 10 s, graceful shutdown 2 s before kill, max frame 64 MiB.
6. Installation is published atomically into `plugins/<tag>/<version>/` (staging directory, then rename).

Removing a plugin (`plugins::remove`) deletes a version directory or all versions of a tag and removes an empty tag directory.

## Store layout

```
$STORE/plugins/<tag>/<version>/plugin.json
$STORE/plugins/<tag>/<version>/bin/<name>.Rhoplugin
```

`plugins::list(store)` validates every installed directory and returns healthy plugins plus notes for broken ones. A directory whose manifest tag/version disagrees with its path is reported as broken.

`plugins::find(store, tag, version)` finds a plugin by tag (case-insensitive directory match) and optional version. Without a version, exactly one installed version must exist.

## Project pinning: `press-plugins.json`

```json
{
  "plugins": {
    "pressui": {
      "version": "0.1.0",
      "sha256": "<digest>",
      "source": "optional note"
    }
  }
}
```

- `rho build` reads this file and never rewrites it.
- A missing file means no pinned plugins. A malformed file is an error.
- Pinned tags and versions are validated with the same rules as manifests.
- `resolve(store, tag)` looks up the exact pinned version, checks the executable, and checks that the installed digest matches the pinned `sha256` (if non-empty).
- When a project uses `@tag` for an installed plugin, the build adds that plugin's tag and functions to the program alongside builtins and other plugins, even without a pin. A pin with no matching install, or a digest mismatch, is an error.
- A pinned plugin is resolved at the pinned version only.

## Build-time bindings

`bindings_for(store, lock, tags_used)`:

- Skips tags not in the lock (they may be shim/language tags).
- Errors if a tag collides with a language ecosystem.
- Resolves the pinned plugin and verifies tag match.
- Maps each declared function to an idle timeout in milliseconds:
  - `timeout = "none"` -> 0 (no idle deadline)
  - `timeout = "default"` -> idle timeout (default 10,000 ms; override with `PRESS_PLUGIN_TIMEOUT_MS` if > 0)

Unpinned installed plugins used by `@tag` calls are also bound, at their installed version. The resulting table is written to `press_plugins_gen.rs` and compiled into `press_rt`, so a binary uses the bound plugin builds (pinned when pinned, installed otherwise).

## Building a plugin from Press

Set `"plugins": true` in `rho.list`:

```json
{
  "binary": "helloPlugin",
  "plugins": true
}
```

Then run `rho build`. The build:

1. Reads `plugin.json` from the project root when it exists. The manifest gives the tag, version, executable (`bin/<name>.Rhoplugin`), and exported functions. Every listed function must be a top-level Press `def` in the source. If the executable lacks `.Rhoplugin`, the build adds the extension and rewrites `plugin.json`.
2. Without `plugin.json`, derives the manifest: tag from `binary` (or the project directory name if `binary` is `press` or not a valid tag), version `0.1.0`, functions = every top-level `def` except `main` (each with timeout `default`), executable `bin/<binary>.Rhoplugin`, and `build_command: "rho build"`. It writes `plugin.json` to the project root.
3. Compiles the normal Press program plus wrappers for each exported function, and links `press_plugin_serve` from `press_rt`. Top-level functions can call builtins and other pinned or installed plugins as in any project.
4. Writes the binary to the manifest's `executable` path (for example `<project>/bin/helloPlugin.Rhoplugin`) and embeds the manifest at the end of the file.

The built program handles `HELLO`/`HELLO_REPLY`, `CALL`/`RESULT`, and `SHUTDOWN` on stdin/stdout. It checks the function name and argument count, and returns a plugin error value for an unknown function, a wrong argument count, or a value that cannot cross the protocol. Functions keep their normal Press ABI (numeric functions convert arguments and results at the plugin boundary).

The project directory now contains `plugin.json` and `bin/<name>.Rhoplugin`. The interactive [plugin manager](Manage) can install the project directory or the `.Rhoplugin` file alone. The plugin uses protocol version 1 directly and does not need `press-rs-lib` or `plugin.json` supplied by hand. After install, the plugin tag and functions join builtins and other plugins when other projects compile.

## Protocol and runtime

The plugin host runtime is in `src/press-rt` (protocol v1). One persistent child process per plugin tag serves calls over stdin/stdout frames; stderr is inherited. A plugin problem (missing, hung, crashed, bad protocol reply) becomes a Press error value at the call site.

Call syntax:

```
button("go", "Go", 20, 30)@pressUI
```

- The tag after `@` must match an installed plugin for the build (pinned or not), or a language key.
- Protocol v1 values: null, booleans, numbers, strings, and error values. Arrays and handles cannot cross into a plugin.
- Calling a function a plugin does not declare is a build error.

See [PressUI](PressUI) for a full plugin example.
