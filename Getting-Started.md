# Getting Started

## Binaries

The Cargo workspace builds these binaries:

| Binary | Path | Role |
|--------|------|------|
| `presslang` | `src/main.rs` | REPL interpreter for the expression subset |
| `rho` | `src/rho.rs` | Package tool, builder, chooser menu, plugin/environment manager |
| `press_bench` | `src/bench_bin.rs` | Benchmark harness used by `bench/run.sh` |
| `press_wasm_frontend` | `src/bin/press_wasm_frontend.rs` | Build-time WASM guest generator |
| `wasm_frontend_default` | `src/bin/wasm_frontend_default.rs` | Fallback frontend used only for explicit tests |

## Build

```bash
LLVM_SYS_211_PREFIX=/usr/lib/llvm-21 cargo build --release
```

The compiler uses LLVM 21 through `inkwell`. Set `LLVM_SYS_211_PREFIX` when LLVM 21 is not found on `PATH`.

## First project

```bash
mkdir -p pressSRC
cat > pressSRC/main.pressl <<'EOF'
steal( builtins @ python "true" )
print(inc(41)@python)@python
EOF
rho build
```

`rho build` scans the project, writes `rho.list` and `pressINDEX/`, prepares the language environment, compiles the program and links `./press` in the project root. On success it prints `Build successful: <path>`. On failure it writes one JSON object to stderr and exits non-zero.

Run the built program:

```bash
./press
```

## First project from `rho init`

```bash
mkdir demo && cd demo
rho init
```

`rho init` creates `pressSRC/main.pressl` with a starter program and an empty `rho.list`. It refuses to run when `pressSRC/`, `main.pressl` or `rho.list` already exists.

## Pure Press program

A project with no `steal()` forms builds with LLVM only:

```bash
mkdir -p pressSRC
printf 'def(add, a, b)(a + b)\nupdate(x = add(1, 2))\nupdate(x = x + 3)\n' > pressSRC/main.pressl
rho build
```

Top-level expressions run for their effects. Output comes from stolen languages or plugins.

## REPL

```bash
./target/release/presslang
press> 1 + 2 * 3
Result: Number(7.0)
```

The REPL evaluates the expression subset with the interpreter. See [REPL](REPL).
