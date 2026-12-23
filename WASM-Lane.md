# WASM Lane

Every language uses one path: a build-time WASM frontend produces a `.wasm`
guest module, the build validates it, lowers it to LLVM IR, and links the
lowered object plus one shared runtime object into the native binary. No
produced binary starts a host language process.

## WASM frontend

`press_wasm_frontend <language> {lib} {sandbox} {output}` is a binary in this
workspace (version string `press_wasm_frontend 2.0.0`).

Supported languages: `lua`, `python`, `python-binary`, `python-wheel`, `ruby`,
`javascript`, `typescript`, `java`, `kotlin`, `c`, `cpp`, `rust`, `go`,
`csharp`, `php`, `swift`.

Real drivers implemented:

- `c` / `cpp`: compiles sandbox source files with clang (`--target=wasm32`,
  using a WASI sysroot when `WASI_SDK_PATH` or the sandbox toolchain provides
  one) and emits ABI glue for `print`, `concat`, `raise`, `release`.
- `rust`: builds the installed crate for `wasm32-wasip1` with cargo and a
  generated `extern "C"` wrapper for scalar `pub fn` members.
- `javascript` / `typescript`: embeds the library source into a small C glue
  module that links a prebuilt QuickJS 2024-01-13 + wasi-libc archive
  vendored at `press/src/backends/quickjs/libpress_qjs_rt.a`. Real JavaScript
  runs inside the guest. TypeScript is handled by stripping type annotations,
  `interface`/`type` declarations and `as` casts; ESM and CommonJS forms are
  adapted into one script. Native C sources in the library are compiled for
  wasm32-wasi against vendored QuickJS headers and registered as `js_init_module_*`
  modules. No Node process or host bridge is involved.
- `lua`: embeds the library source into a C glue module linked against the
  prebuilt Lua 5.4.7 + wasi-libc archive at
  `press/src/backends/lua/libpress_lua_rt.a`; `pcall`/`error` use lowered
  legacy exceptions. Native C sources in a rock are compiled against vendored
  Lua headers and registered as `luaopen_*` modules.
- `ruby`: embeds the library source into a C glue module linked against the
  prebuilt mruby 3.3.0 + wasi-libc archive at
  `press/src/backends/ruby/libpress_ruby_rt.a` (core, compiler, stdlib gems);
  `begin`/`rescue` use lowered legacy exceptions. Native C sources in a gem are
  compiled against vendored mruby headers and registered as
  `mrb_*_gem_init` modules.
- `python` / `python-binary` / `python-wheel`: embeds a three-line Python
  guest into a C glue module linked against the prebuilt CPython 3.13.11 +
  wasi-libc archive at `press/src/backends/python/libpress_python_rt.a`
  (frozen stdlib, built-in extension modules). Sandbox `.py` files are copied
  into the guest virtual filesystem; native C/C++ extensions are compiled
  against vendored CPython headers and registered with
  `PyImport_AppendInittab` before `Py_Initialize()`. No Python process or host
  bridge is involved.
- `go`: copies the sandbox Go package into a temporary module, adds
  `//go:wasmexport` wrappers (plus the guest ABI builtins) and builds a
  `wasm32-wasip1` reactor with host Go >= 1.24 (`-buildmode=c-shared`).
  External module dependencies resolve from the sandbox `go.mod`/`go.sum` and
  `pkg/mod` cache (the cache `rho` fills with `go get`).
  `wasm_lower` calls the reactor `_initialize` export once from guest init.
- `php`: embeds a three-line PHP guest into a C glue module linked against the
  prebuilt PHP 8.2.6 embed build (`--enable-embed=static`) + wasi-libc archive
  at `press/src/backends/php/libpress_php_rt.a`; `try`/`catch`/`throw` lower
  through legacy WebAssembly exceptions. Native C/C++ extensions in the library
  are compiled for wasm32-wasi against vendored PHP headers and registered via
  `zend_startup_module`.
- `swift`: copies the sandbox Swift sources into a temporary SwiftPM package,
  adds `@_cdecl` `Double` wrappers (plus guest ABI builtins), and builds with
  host Swift >= 6.1 and an installed SwiftWasm `wasm32-unknown-wasi` SDK
  (`swift build --swift-sdk <id> -c release --disable-sandbox`). The SDK is
  installed with `swift sdk install` and pinned in `docs/RUNTIME-DIGESTS.md`;
  the lowered `.wasm` runs in the native binary with no Swift on `PATH`.
- `java` / `kotlin`: compiles sandbox sources with host `javac` or `kotlinc`
  to Java 8 bytecode, generates a `PressWrap` class with TeaVM `@Export`
  scalar wrappers and guest ABI builtins, and translates through the vendored
  TeaVM 0.10.0 (`webassembly-wasi` target) jars in
  `press/src/backends/java/teavm/jars/`. The result is a core WASI module; no
  JVM, Kotlin runtime or TeaVM runs at run time.
- `csharp`: copies sandbox `.cs` sources into a temporary `net10.0`
  `wasi-wasm` project, generates a C wrapper that invokes public static scalar
  methods through the Mono WASI APIs (`mono_wasm_assembly_load`,
  `mono_runtime_invoke`), and publishes with host .NET 10.0.116 SDK +
  `wasi-experimental` workload and wasi-sdk 25 (`--skip-wit-component`). The
  resulting core WASI module is lowered; no .NET process runs at run time.

The QuickJS archive is patched only to disable `CONFIG_STACK_CHECK` and
`CONFIG_ATOMICS` under `__wasi__` (the 256 KiB QuickJS stack limit underflows
the low wasm32 stack address, and OS-thread atomics do not exist in the
single-threaded guest). Lowered QuickJS code calls libm symbols such as
`nearbyint`, so the Linux link appends the host `libm` when present.

An empty library gets a small pure-WASM numeric module so registry-wide build
tests stay meaningful. Non-empty sources with no supported functions, or
native-only packages with no source, fail with a named error. They never emit
a stub for real library code and never start a host process.

Member names come from `PRESS_WASM_MEMBERS` and arities from
`PRESS_WASM_MEMBER_SIGS`. Custom sections are `press.library` and
`press.members`; there is no `press.bridge` section.

## Registry frontend entries

Each frontend TOML declares:

```
frontend = "press_wasm_frontend <language> {lib} {sandbox} {output}"
frontend_tool = "press_wasm_frontend --version"
frontend_version = "press_wasm_frontend --version"
runtime = "wasi-sdk"
wasm_target = "wasm32-wasip1"
imports = ["press", "wasi_snapshot_preview1"]
threadsafe = "free"
```

`rho build` runs the frontend for the stolen libraries of one language. The
output object is cached in `$HOME/.rho/shims` with a content/digest-based name;
the cache key includes the frontend version and sandbox tree hash.

## Shared runtime object

Each wasm-frontend language links one shared runtime object
(`press_wasm_runtime_<language>.<short>.o`). `wasm-aot` links the generic
runtime object. The runtime version is part of the cache key.

## WASM to LLVM lowering

`src/wasm_lower.rs` validates and lowers a `.wasm` module to an inkwell module.

Supported scope:

- Types: `i32`, `i64`, `f32`, `f64`, `v128`, funcref, typed function
  references, `exnref`, GC struct/array/i31 references
- `i32` and `i64` index memories (multi-memory, memory64 and shared memory
  supported)
- Multi-value, sign-extension, saturating truncation, bulk memory,
  reference-types funcref tables, extended const, full standard and relaxed
  SIMD, wide arithmetic, tail calls
- Legacy exception handling (`tag` section, `try`/`catch`/`catch_all`/`throw`,
  `delegate`, `rethrow`, user-space unwinding across calls) and the new
  exception proposal (`try_table` with `catch`/`catch_ref`/`catch_all`/
  `catch_all_ref`, `throw_ref`, `exnref` values)
- Function references (`ref.func`/`ref.null`, `call_ref`, `return_call_ref`,
  `ref.as_non_null`, `br_on_null`, `br_on_non_null`)
- GC (recursive/sub types, structs, packed fields, arrays, `i31`, `ref.eq`,
  `ref.test`/`ref.cast`, `br_on_cast`/`br_on_cast_fail`,
  `any.convert_extern`/`extern.convert_any`, array data/element segment
  initialisers; references are `i8*` heap objects with a nominal type-id
  header, and allocations are reclaimed by boundary mark/sweep at export
  boundaries and `shim_fini`)
- Threads/atomics operators, including atomic loads/stores, RMW, cmpxchg,
  wait/notify and fence. Shared linear memory uses `MAP_SHARED`; on Linux
  `wait`/`notify` use futex-backed host waits, with a sequential fallback on
  other hosts (guest state stays one instance per host thread)
- Imports: the WASI p1 subset implemented in-module (`fd_*`, `path_*`,
  `sock_accept/recv/send/shutdown`, `poll_oneoff`, stdio, clock/random,
  args/environ) plus bound runtime helpers. Any other function import fails
  with a named missing-import error.
- Memory: `mmap(PROT_NONE)` reservation of the declared maximum (or 4 GiB for
  unbounded memories) with `mprotect` commits on instantiation and growth,
  plus explicit bounds checks by default.
- Guest traps become a trap code returned through an out-parameter and surface
  as `TAG_ERROR` + `PRESS_STATUS_THROW`.

Unhandled exceptions surface as `wasm trap: unhandled exception`.

Rejected at validate time with `stage: "validate"`: continuation/stack-switching
(`contref`) and the component model.

Lowering errors use `stage: "lower"`.

## Open items

- `contref`/stack-switching and component-model binaries are rejected at
  validate with named errors. They are not lowered.
- Native-extension fixtures exist for JavaScript, Lua, Ruby, Python and PHP.
  TypeScript uses the same QuickJS path. Other languages have no
  native-extension fixture.
- Threads use shared memory and futex-backed wait/notify on Linux; other hosts
  use the sequential fallback. GC objects are reclaimed by boundary mark/sweep.

See [Guest ABI](Guest-ABI) and [Host Bridge](Host-Bridge).
