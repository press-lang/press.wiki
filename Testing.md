# Testing

Run the full test suite:

```bash
cargo test
```

## Test files

- `tests/repl_test.rs` — REPL end-to-end: `def`, `let`, `if`, `loop`, `steal`, literals
- `tests/codegen_test.rs` — LLVM IR shape: arithmetic path has no heap/ARC calls, NaN-boxing, native arrays, numeric `f64` ABI, builtins, `spawn` thread-safety rejection and serialized allowance, update across loop iterations, ARC return/binding behaviour
- `tests/parser_eval_test/` — parser and interpreter behavior (`parse.rs`, `eval.rs`, `truthy.rs`, `misc.rs`, `foreign.rs`, `helpers.rs`)
- `tests/resolve_test.rs` — steal/use resolution order, module-qualified calls, aliases, shadowing, ambiguity errors
- `tests/rho_test.rs` — AST-based scanner, auto-steal expansion, and `rho.list` entry collection, comments, multiline steals, rejected outside-parens form
- `tests/import_all_languages_test.rs` — checks the compiled registry matches `ecosystems/*.toml` exactly, then parses, resolves, scans and LLVM-compiles `steal( lib @ <language> )` for every key, alias and `use()` spelling
- `tests/wasm_lower_test.rs` — WASM to LLVM lane: differential vs Node on fixtures, WASI imports, multi-result ABI, `wasm-smith` fuzz gate; skips when `wat2wasm`/`node`/`rustc` are absent
- `tests/registry_wasm_frontend_all_test.rs` — all-backend WASM frontend registry/build checks
- `tests/registry_wasm_frontend_build_test.rs` — real Python build/run, spawn, native-package handling without a bridge, third-party package installation, fallback frontend refusal
- `tests/wasm_lane_m1_test.rs` — M1 lane proof: a C library, a Rust crate and every other language key compile to WASM at build time, lower through `wasm_lower`, and run with no language runtime on `PATH`
- `tests/quickjs_lane_test.rs` — real QuickJS JavaScript/TypeScript features (loops, closures, arrays, regex, exceptions, recursion, TS interfaces) and a native C extension run with no Node on `PATH`
- `tests/lua_lane_test.rs` — real Lua 5.4 features (loops, tables, closures, recursion, `pcall`/`error` through legacy exceptions) and a native rock (C extension) run with no Lua on `PATH`
- `tests/ruby_lane_test.rs` — real mruby 3.3 features (blocks, arrays, lambdas, recursion, `begin`/`rescue`) and a native gem (C extension) run with no Ruby on `PATH`
- `tests/python_lane_test.rs` — real CPython 3.13 features (loops, containers, classes, recursion, exceptions, closures, stdlib imports) and a native C extension run with no Python on `PATH`
- `tests/managed_lane_test.rs` — real Java (TeaVM), Kotlin (`kotlinc` + TeaVM) and C# (.NET 10 WASI/Mono) fixtures (loops, recursion, strings, floating point, Bool) run with no host runtime on `PATH`
- `tests/go_lane_test.rs` — real Go >= 1.24 wasip1 reactor features (slices, maps, closures, recursion, goroutines/channels, `strings`) and an external Go module dependency (`github.com/google/uuid`) run with no Go on `PATH`
- `tests/php_lane_test.rs` — real PHP 8.2 embed features (loops, arrays, closures, recursion, `try`/`catch`, `json_decode`) and a statically registered native C extension run with no PHP on `PATH`
- `tests/swift_lane_test.rs` — real Swift >= 6.1 + SwiftWasm `wasm32-unknown-wasi` SDK features (loops, recursion, strings, floating point, `Bool`) run with no Swift on `PATH` (skips without the SDK)
- `tests/guest_abi_test.rs` — Guest ABI v1 `press` imports, handles/callbacks, and named unknown-import errors
- `tests/wasm_lower_test.rs` — WASM lowering and differential tests (threads/atomics, relaxed SIMD, multi-memory, memory64, WASI)
- `tests/wasm_eh_test.rs`, `tests/wasm_funcref_test.rs`, `tests/wasm_gc_test.rs` — new exception handling, function references and GC lowering with native runs
- `tests/runtime_digest_test.rs` — embedded runtime archive versions and SHA-256 match `docs/RUNTIME-DIGESTS.md`, including the TeaVM jar manifest
- `tests/m5_coverage_test.rs` — C and Rust native-source fixtures plus one installed-layout library per runtime language (JavaScript, TypeScript, Lua, Ruby, Python, PHP, Go, Swift, Java, Kotlin, C#) build and run with `PATH=/nonexistent`
- `tests/arc_test.rs` — mandatory ARC (no ARC flags), `tidy()` IR, ARC loop, string literal loop, ATOMIC under `spawn`, bounded RSS, flow fixtures
- `tests/reproducibility_test.rs` — deterministic IR through real `rho build`
- `tests/pressui_test.rs` — pressUI parse/UTF-8/detection, lowering to `press_foreign`, multiline view compile, compile-time view errors
- `tests/target32_test.rs` — 32-bit gate: builds and runs an i686 program via `PRESS_TARGET`; skips when the target or CRT/libc is missing

Unit tests also exist inside library modules (ecosystem TOML parse, value NaN-boxing, environment store, permissions, plugins, dictionary builtin coverage, rho UI, etc.).

## CI matrix

CI runs only on Linux. Windows and macOS jobs are removed; those platforms are not supported for now. `test.yml` runs in the prebuilt Ubuntu, Fedora and Arch containers (`docker/ci/*.Dockerfile`) and on a Linux aarch64 (`ubuntu-24.04-arm`) runner, plus a `test-32bit` job and the compiler/rho build workflow. The Ubuntu job runs `cargo check --all-targets`, `cargo test --no-fail-fast`, the M5 WASM lane coverage gate, the determinism gate, the no-C gate and the `press-rt` loom check. The Linux/aarch64 job runs the WASM lowering, runtime digest, registry and M5 coverage tests. The Docker images carry LLVM 21, the Rust toolchain and the backend toolchains (Python, Ruby, Lua, JDK, Kotlin, Go >= 1.24 and Swift >= 6.1 with the wasm SDK in the Ubuntu image) so runtime lane tests execute instead of skipping.
