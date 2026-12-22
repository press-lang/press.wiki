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

## Native bridge loaders

- Python, JavaScript/TypeScript, Ruby, Lua, PHP and C# use the language runtime to load installed packages. PHP registers Composer `autoload.php`; C# resolves DLLs from the NuGet cache and sandbox.
- Java and Kotlin use `PressBridge.java` with a class path built from `jars/` and package directories. Calls try static, Kotlin object and instance overloads.
- C and C++ loaders search sandbox libraries recursively, fall back to `press_fn_*` symbols, and pass arguments through ctypes. Return types are inferred from arguments and member names, so complex signatures can need a generated wrapper.
- Go compiles a generated plugin exposing `PressMembers` and callable functions.
- Rust and Swift compile a generated shared library wrapper. Rust exports typed `press_fn_*` functions. Swift exports JSON-encoded `press_call_*` functions: the loader calls them with JSON args and decodes the JSON result. Wrappers cover simple top-level functions with string, numeric and boolean arguments and returns; complex generic or class-based signatures are skipped.
- Call spellings found in project `.pressl` files are added to bridge descriptors, and source call arity overrides scanned arity.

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
- Third-party packages are installed into the language sandbox by `rho build` (pip, npm, gem, luarocks, composer, apt/Maven/dotnet/git, ...) and the loader scripts add the sandbox package paths (for example Ruby gem `lib` directories and Lua `share/lua` trees) before resolving the library. Libraries that `builtin_check` reports as part of the language's own standard library skip package installation.
- When a call needs the host bridge, `rho build` checks the backend runtime and installs missing packages into the language sandbox toolchain (`$PRESS_RHO_HOME/<language>/toolchain`, default `$HOME/.rho/<language>/toolchain`) without root on Debian/Ubuntu. Host processes inherit `PATH`, `LD_LIBRARY_PATH` (and `RUBYLIB` for Ruby) from that toolchain; other systems fall back to the normal package manager or install command.

## Build linkage

Every build with a `wasm-frontend` shim links the shared bridge runtime object and `press_rt`. See [WASM Lane](WASM-Lane).
