# press wiki

press is a small ahead-of-time compiled language. It compiles through LLVM 21 and uses the `rho` package tool to install and connect libraries from other language ecosystems. A REPL binary, `presslang`, evaluates a subset of the language in an interpreter.

This wiki describes the language and tools as they exist in the current source code. Each native builtin function has its own page.

## License

MIT. See [`LICENSE`](../LICENSE) at the repository root. Dependency licence texts live in [`press/license/`](../press/license/) and [`pressUI/license/`](../pressUI/license/).

## Start here

- [Getting Started](Getting-Started) — build the tools and run a first program
- [Installation](Installation) — `install.sh` and release packages
- [Building](Building) — LLVM 21, targets, CI, tests
- [Project Layout](Project-Layout) — source files, `rho.list`, generated files

## Language

- [Syntax](Syntax) — statements, comments, literals, names
- [Values](Values) — numbers, strings, booleans, null, arrays, objects, NaN-boxing
- [Operators](Operators) — arithmetic, comparisons, precedence, unary minus
- [Variables](Variables) — `let(bindings)(body)` and `update(...)`; values copy, never alias
- [Functions](Functions) — `def`, calls, `return`, recursion, tail calls
- [Tags](Tags) — `def(@tag)` and tagged functions
- [Conditionals](Conditionals) — `if` / `else`
- [Loops](Loops) — `loop`
- [Blocks](Blocks) — `(a, b)` and `(a; b)`
- [Try](Try) — `try(body)(handler)` and error values
- [Imports](Imports) — `import(module)`
- [Arrays](Arrays) — `arr`, `get`, `set`, `len`, `free`
- [Objects](Objects) — object literals, keys, `get`, `set`, `len`, `free`
- [Truthiness](Truthiness) — condition rules and runtime truthiness
- [Type Checker](Type-Checker) — static checks before codegen
- [Memory and ARC](Memory-ARC) — reference counting, cycles, `tidy()` and `gc()`
- [Limitations](Limitations) — platforms, 32-bit, cycles, spawn rules

## Native builtins

Every builtin is lowered directly by the compiler and never resolves to a foreign library.

| Builtin | Page |
|---------|------|
| `arr(n)` | [arr](arr) |
| `len(x)` | [len](len) |
| `get(x, k)` | [get](get) |
| `set(x, k, v)` | [set](set) |
| `free(x)` | [free](free) |
| `tidy()` | [tidy](tidy) |
| `gc()` | [gc](gc) |
| `band(a, b)` | [band](band) |
| `bor(a, b)` | [bor](bor) |
| `bxor(a, b)` | [bxor](bxor) |
| `bnot(a)` | [bnot](bnot) |
| `shl(a, n)` | [shl](shl) |
| `shr(a, n)` | [shr](shr) |
| `hash(v)` | [hash](hash) |
| `spawn(f, arg)` | [spawn](spawn) |
| `join(h)` | [join](join) |

See also [Builtins](Builtins) for the full list and dispatch rules.

## Foreign ecosystems

- [Steal and Use](Steal-and-Use) — `steal()` and `use()` forms, including `steal(*AUTO*)` inference
- [Foreign Calls](Foreign-Calls) — explicit `@language` calls and resolution
- [Resolution](Resolution) — shared resolver order, aliases, ambiguity
- [Ecosystems](Ecosystems) — registry TOML files and package managers
- [Host Bridge](Host-Bridge) — removed; every library goes through the WASM lane
- [WASM Lane](WASM-Lane) — WASM frontend, lowering, validation
- [Runtime Pins](Runtime-Pins) — `runtimes` in `rho.list`
- [pressUI](PressUI) — declarative UI plugin

## rho and tools

- [rho](rho) — commands overview
- [rho init](rho-init)
- [rho build](rho-build) — build pipeline, flags, JSON errors
- [rho code](rho-code) — Press dictionary and coding agents
- [rho help](rho-help)
- [Menu](Menu) — no-argument chooser and project search
- [Manage](Manage) — plugin and environment managers
- [rho --agent](rho-agent) — agent scan, tools, dispatch
- [Permissions](Permissions) — `permissions.toml`
- [Plugins](Plugins) — manifest, protocol, pinning, store
- [Environment Store](Environment-Store) — global `$HOME/.rho` layout
- [rho.list](rho.list) — dependency record format
- [REPL](REPL) — `presslang`
- [Compiler Architecture](Compiler-Architecture) — pipeline, codegen, runtime
- [Testing](Testing) — test files and CI
