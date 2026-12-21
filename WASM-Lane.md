# WASM Lane

Every backend language uses one path: a build-time WASM frontend produces a `.wasm` guest module, the build validates it, lowers it to LLVM IR, and links the lowered object plus one shared runtime object into the native binary.

## WASM frontend

`press_wasm_frontend <language> {lib} {sandbox} {output}` is a binary in this workspace (version string `press_wasm_frontend 1.2.0`).

Supported languages: `lua`, `python`, `python-binary`, `python-wheel`, `ruby`, `javascript`, `typescript`, `java`, `kotlin`, `c`, `cpp`, `rust`, `go`, `csharp`, `php`, `swift`.

Behavior:

- Scans the language sandbox for library files.
- Always sets `use_bridge = true`: member exports call the host bridge to run the installed library in its own language.
- Imports `env.press_rt_concat_raw` and `env.press_rt_put_raw` from the shared WASM runtime object, and `env.press_bridge_call` when the bridge is used.
- Emits deterministic guest modules with builtin exports (`inc`, `add`, `concat`, `print`, `raise`, `release`), one export per scanned or requested member, and a generic `dispatch` export.
- Member names come from `PRESS_WASM_MEMBERS` and arities from `PRESS_WASM_MEMBER_SIGS`.
- Adds custom sections: `press.library` (language, libraries, file payload), `press.bridge` (native files), `press.members` (member names).
- `--version` / `-v` prints the version.

## Registry frontend entries

Each `wasm-frontend` TOML has:

```
shim_lang = "wasm-frontend"
frontend = "press_wasm_frontend <language> {lib} {sandbox} {output}"
frontend_tool = "press_wasm_frontend --version"
frontend_version = "press_wasm_frontend --version"
frontend_imports = ["env.press_rt_concat_raw=press_rt_concat_raw", "env.press_rt_put_raw=press_rt_put_raw"]
threadsafe = "free"   # or "none" for ruby
```

`rho build` runs the frontend for the stolen libraries of one language. The output object is cached in `$HOME/.rho/shims` with a content/digest-based name; the cache key includes the frontend version and sandbox tree hash. A corrupt or mismatched cached object is rebuilt.

## Shared runtime object

Each language with a `wasm-frontend` shim links one shared runtime object (`press_wasm_runtime_<language>.<short>.o`). `wasm-aot` links the generic runtime object. The runtime version is part of the cache key.

## WASM to LLVM lowering

`src/wasm_lower.rs` validates and lowers a `.wasm` module to an inkwell module. Lowering version is `"3"`.

Supported scope:

- Types: `i32`, `i64`, `f32`, `f64`, `v128`, funcref tables
- One `i32` index memory
- Multi-value, sign-extension, saturating truncation, bulk memory, reference-types funcref tables, extended const, full SIMD (all standard SIMD operators)
- Imports: the WASI p1 subset implemented in-module (`fd_*`, `path_*`, `sock_accept/recv/send/shutdown`, `poll_oneoff`, stdio, clock/random, args/environ) with full host access. Any other function import must match a static `frontend_imports` binding or lowering fails with a named missing-import error.
- Memory: `mmap(PROT_NONE)` reservation of the declared maximum (or 4 GiB for unbounded memories) with `mprotect` commits on instantiation and growth, plus explicit bounds checks by default.
- Guest traps become a trap code returned through an out-parameter and surface as `TAG_ERROR` + `PRESS_STATUS_THROW`. Messages include `wasm trap: out of bounds memory access`, `wasm trap: table access out of bounds`, and others.
- Per-thread mode (`per_thread`) stores guest memory, globals, tables and init state in thread-local storage so `spawn` threads get fresh guest instances. Current registry `threadsafe = "free"` languages may use it.

Rejected at validate time with `stage: "validate"`:

- Relaxed SIMD, threads/shared memory, tail calls, multi-memory, exceptions, memory64, GC/function-references/component model, wide arithmetic

Lowering errors use `stage: "lower"`.

Options:

- `bounds_check` (default true)
- `language`, `module_name`, `symbol_prefix`, `getter`
- `preopen_dir` — exposed as WASI preopened fd 3; `rho build` bakes the language sandbox here
- `host_imports`
- `dump_ir` — write `.ll` next to the cache object; also enabled by `PRESS_WASM_DUMP_IR=1` or `rho build --dump-ir`
- `capabilities` — legacy, ignored

## Fallback frontend

`wasm_frontend_default` is not selected by any backend language. It emits a minimal valid WASM module for empty libraries and refuses non-empty libraries with a named error containing `no real WASM runtime frontend`. It never pretends to run a library.

## Static wasm-aot

`wasm-aot` (`wasmaot`) uses `shim_lang = "wasm-aot"`, `shim_src = "src/backends/wasm-aot/bootstrap.wasm"`, and the generic runtime object. It is lowered through the same lane.
