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
- `tests/registry_wasm_frontend_build_test.rs` — real Python build/run, spawn through bridge, automatic host bridge for native files, third-party package installation, fallback frontend refusal
- `tests/arc_test.rs` — mandatory ARC (no ARC flags), `tidy()` IR, ARC loop, string literal loop, ATOMIC under `spawn`, bounded RSS, flow fixtures
- `tests/reproducibility_test.rs` — deterministic IR through real `rho build`
- `tests/pressui_test.rs` — pressUI parse/UTF-8/detection, lowering to `press_foreign`, multiline view compile, compile-time view errors
- `tests/target32_test.rs` — 32-bit gate: builds and runs an i686 program via `PRESS_TARGET`; skips when the target or CRT/libc is missing

Unit tests also exist inside library modules (ecosystem TOML parse, value NaN-boxing, environment store, permissions, plugins, dictionary builtin coverage, rho UI, etc.).

## CI matrix

`test.yml` runs on `ubuntu-latest`, `macos-latest`, `windows-latest`, Fedora and Arch containers:

- `cargo check --all-targets`
- `cargo fmt --check`
- `cargo clippy --all-targets`
- `cargo test --no-fail-fast`

The Ubuntu job installs `python3`, `ruby-dev`, `liblua5.4-dev`, and `default-jdk`. Fedora and Arch jobs install equivalent packages plus LLVM 21 so backend tests execute instead of skipping. A separate `test-32bit` job installs the i686 Rust target, `gcc-multilib` and `libc6-dev-i386` and runs `tests/target32_test.rs`.
