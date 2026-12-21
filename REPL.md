# REPL

`presslang` is an interactive interpreter for the press expression subset. It prints:

```
Press Language (REPL for ad-hoc evaluation; build with `rho build`)
press>
```

Type `exit` or `quit` to stop.

## Input handling

The REPL recognizes and evaluates:

- `def ...` / `def(...)` definitions and `def(@tag)` tag creation
  - `def` prints `Defined: name(arity) = <body>` or `Defined: name(arity)@tag = <body>`
  - `def(@tag)` prints `Created tag: @tag`
- `let ...` / `let(...)` — prints `Defined: <value debug>`
- `update(...)` — prints `Updated: <value debug>`
- `import(...)` — prints `Result: Null` or an error
- `return(...)` — evaluates and prints the result or an error
- `loop(...)` — prints `Result: ...` or an error
- `if(...)` — prints `Result: ...` or an error
- `steal(...)` — prints `Result: Null`
- Any other expression: `Result: <debug>` or `Err: <message>`

Parse errors print `Parse: <message>`. Trailing text after a complete expression prints `Parse: trailing input after ...`.

## Interpreter semantics

- Numbers, strings, booleans, null, arrays, objects.
- All builtins: `arr`, `len`, `get`, `set`, `free`, `tidy`, `gc`, bit builtins, `hash`, `spawn`, `join`. `spawn` runs inline; `join` is a no-op.
- Tagged Press functions work through the shared `ForeignCall` shape.
- Foreign calls are not loaded: resolved bare foreign calls and explicit `@language` calls (when not tagged Press functions) return `null`.
- `try` catches interpreter errors and binds `err`.
- The interpreter does not run the static type checker.
- Values are deep-copied, never aliased. Memory is reference-counted with a mark-and-sweep cycle reclaim that runs automatically every 1024 allocations (at depth 0) and on `tidy()` or `gc()`.
- `import` merges functions, tags, and tagged functions into the environment; variables from the imported file are not merged.

## Differences from compiled programs

- Interpreter `free(x)` clears array/object contents (length becomes 0); compiled `free` releases the reference and leaves the handle.
- Interpreter `set(obj, new_key, v)` appends a new key; compiled `set` only replaces existing keys.
- Interpreter `len(string)` returns byte length; compiled `len` returns `0.0` for strings.
- Interpreter truthiness accepts strings, arrays and objects; compiled conditions are type-checked to number/boolean.
- Interpreter `hash` hashes array/object length; compiled `hash` hashes the value bits.
