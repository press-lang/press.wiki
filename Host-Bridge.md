# Host Bridge

Some stolen libraries contain native files that a script frontend cannot lower to WASM: a Python C extension, a Node addon, a Ruby extension, a JNI library, and so on. Those libraries run through the host bridge instead.

## How the bridge is chosen

- `press_wasm_frontend` scans the language sandbox and marks native files with `bridge::is_native_extension(language, path)`.
- It records the decision in the module as a `press.bridge` custom section and reports the native files.
- `rho build` tells the user `using host bridge for <language>:<library>`.
- A project can force the bridge for a library with `rho.list` `"bridge": ["python:requests"]` (or just `"requests"`). `RhoList` exposes `bridge_requested(language, library)` for this check.

## Runtime model

The bridge runtime lives in `press_rt` (`src/press-rt/src/bridge.rs`):

- One persistent host process per language serves calls on the main thread. The process is keyed by language in a static map.
- A spawned thread gets a short-lived host process of its own.
- Host processes are killed at exit.
- Each language has a loader script embedded in the binary (`src/bridge_scripts.rs`) and an interpreter mapping:

| Language | Interpreter |
|----------|-------------|
| `python`, `python-binary`, `python-wheel` | `python3 -u -c <script>` |
| `javascript`, `typescript` | `node -e <script>` |
| `ruby` | `ruby -e <script>` |
| `lua`, `lua5`, `lua54` | `lua -e <script>` |
| `php` | `php -r <script>` |
| `go` | `go run <loader.go>` |
| `swift` | `swift <loader.swift>` |
| `java`, `kotlin` | `java <PressBridge.java>` |
| `csharp` | `dotnet run <loader.cs>` |
| `c`, `cpp`, `rust` | `sh -c <script>` |

The loader script lives in a temporary `press-bridge-<pid>-<language>` directory when the runner needs a real file (Java, Kotlin, Go, Swift, C#).

## Protocol

The host process speaks JSON lines on stdin/stdout:

```json
{"library": "lib", "fn": "inc", "args": [41]}
```

Reply:

```json
{"ok": true, "value": 42}
{"ok": false, "error": "message"}
```

- The host process runs with the language sandbox as its working directory.
- stderr is inherited, so logs reach the terminal.
- A failed call becomes an error value (`TAG_ERROR`) in Press, not a crash.
- The loader resolves `fn` as a dotted member path under the library (`lib.member`, `lib.sub.member`). Each language script implements its own mapping rules.

## Build linkage

Every build with a `wasm-frontend` shim links the shared bridge runtime object and `press_rt`. See [WASM Lane](WASM-Lane).
