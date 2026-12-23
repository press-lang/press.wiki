# Compiler Architecture

## Source layout

- `src/lib.rs` — library root
- `src/parser/` — expression parser (`exprs`, `decls`, `control`, `lang`, `literals`, `lines`)
- `src/expr.rs` — AST and interpreter value types
- `src/types.rs` — static type checker
- `src/resolve.rs` — shared steal/use name resolver and rewrite pass
- `src/eval.rs` — interpreter for the REPL
- `src/codegen/` — LLVM codegen (`mod`, `core`, `program`, `exprs`, `expr_calls`, `expr_control`, `calls`, `arr`, `analysis`, `arc`, `runtime`, `shim_runtime`, `util`)
- `src/value.rs` — NaN-boxing constants and helpers
- `src/abi.rs` — Rust mirror of the C shim ABI and compile-time getter table
- `src/press_shim.h` — stable foreign ABI header
- `src/wasm_lower.rs` — WASM validator and LLVM lowerer
- `src/wasm_runtime.rs` — shared WASM runtime object builder
- `src/guest_abi.rs` — Guest ABI v1 names, source member scanning, native-file detection and symbol helpers shared by the build pipeline and `press_wasm_frontend`
- `src/linker.rs` — `ld.lld` discovery and linking
- `src/emit.rs` — object emission
- `src/runtime.rs` — runtime pin lookup and install
- `src/ecosystem.rs` — registry loader and `rho.list` types
- `src/environment.rs` — global store
- `src/rho_scan.rs` — AST scans for steals, foreign targets, pressUI
- `src/plugins/` — plugin manifest, install, lock, store, wire
- `src/press-rt/` — plugin host + ARC runtime crate
- `src/rho.rs`, `src/rho/` — `rho` binary and commands
- `src/rho_ui/` — ratatui views for rho
- `src/rho_dictionary.rs` — Press dictionary and agent commands
- `src/rho_agent.rs` — agent detection
- `src/rho_permissions.rs` — `permissions.toml`
- `src/rho_bridge.rs` — agent tool dispatch and `fs` MCP server
- `src/rho_plugin.rs` — pin hint helper
- `src/probe.rs`, `src/probe_main.rs`, `src/bench_bin.rs` — probe/benchmark helpers

## Compilation pipeline

1. **Parse** — split into logical lines by paren balance, parse each `def` with `parse_def` and each other statement with `parse_expr`, check for trailing input.
2. **Fold top-level `let`** — bodyless top-level `let` statements scope the statements that follow.
3. **Resolve** — build the module steal/use scope, collect press names, rewrite bare foreign calls to explicit `ForeignCall`s. Resolver errors (unknown, ambiguous) stop the build.
4. **Type check** — whole-program inference and unification.
5. **Analyse** — per-function bodies/arities, parameter kinds from call sites, return representation, numeric ABI selection, spawn targets, `uses_free`, `uses_tidy`, stolen languages, tagged/untagged function sets.
6. **Validate pressUI runs** — when pressUI is used.
7. **Codegen** — partition sorted function names into `codegen_units` units round-robin; each unit creates an inkwell context and emits an object. Unit 0 owns the runtime surface, `main`, thread thunks and helper bodies.
8. **Shims and runtimes** — generate and lower WASM frontend modules, build shared WASM runtime objects, build `press_rt`.
9. **Link** — `ld.lld` links unit objects, shims, runtimes and `press_rt` into the binary.

## Codegen representations

- `Repr::Num(f64)`, `Repr::Bool(i1)`, `Repr::Boxed(i64 press_val)`, `Repr::Candidate(i64)`.
- Numeric values stay as raw `f64` registers until they cross an ABI boundary.
- Functions with numeric return and numeric parameters use an unboxed `f64` ABI; all other functions use the boxed `press_val` ABI.
- Mutable `update` variables get entry-block stack slots.
- Self-recursive tail calls are marked as tail calls.
- Named functions are declared `hidden` except `main`; symbol localization runs on unit 0.
- String literals live in globals (with immortal ARC headers), interned in a string table.
- Each foreign call site has a private cache global keyed `language#function`.

## Runtime symbols

Generated IR declares weak shim getters (`press_shim_<lang>`), so a binary with no shim returns an error value instead of failing to link. Other runtime entry points include:

- `press_foreign`, `press_steal`, `press_plugin_call`, `press_plugin_register`
- `press_arr_alloc`, `press_arr_len`, `press_arr_get`, `press_arr_set`, `press_arr_free`
- `press_hash`, `press_gc_tidy`, `press_truthy`
- `press_arc_alloc`, `press_retain` / `press_release` or `press_retain_atomic` / `press_release_atomic`
- pthread wrappers for `spawn` / `join`

## Interpreter

`Interp` shares the resolver scope with codegen but evaluates directly. It has its own heap tracking for arrays/objects, automatic cycle reclaim, return-value propagation, and module import handling.
