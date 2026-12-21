# Builtins

Native builtins are lowered directly by the compiler. They are always press names and never resolve to a stolen foreign library, even when a steal is in scope. The list is defined in `src/resolve.rs` (`builtin_names`) and kept in sync with codegen dispatch, type checking, and `rho_dictionary` documentation.

| Builtin | Arity | Summary |
|---------|-------|---------|
| [arr](arr) | 1 | Allocate a zero-filled array |
| [len](len) | 1 | Length of an array/object, or string byte length in the interpreter |
| [get](get) | 2 | Read an array slot or object key |
| [set](set) | 3 | Write an array slot or replace an object key |
| [free](free) | 1 | Release an array or object early |
| [tidy](tidy) | 0 | Run one manual mark-and-sweep pass |
| [gc](gc) | 0 | Run one manual mark-and-sweep pass (same as `tidy()`) |
| [band](band) | 2 | Integer bitwise AND |
| [bor](bor) | 2 | Integer bitwise OR |
| [bxor](bxor) | 2 | Integer bitwise XOR |
| [bnot](bnot) | 1 | Integer bitwise NOT |
| [shl](shl) | 2 | Integer left shift |
| [shr](shr) | 2 | Arithmetic right shift |
| [hash](hash) | 1 | Deterministic 53-bit hash |
| [spawn](spawn) | 2 | Run a one-argument Press function on a thread |
| [join](join) | 1 | Wait for a spawn handle |

## Dispatch order

In a call expression:

1. `spawn` and `join` go to the thread builtins.
2. `tidy` and `gc` go to the ARC tidy builtin.
3. `arr`, `len`, `get`, `set`, `free` go to the collection builtins.
4. `band`, `bor`, `bxor`, `bnot`, `shl`, `shr`, `hash` go to the integer builtins.
5. Otherwise the name is a Press function, tagged Press function, resolved foreign call, or an error.

The resolver treats builtins as press-scope names, so a bare builtin call is never rewritten to a foreign call.

Both `tidy()` and `gc()` are explicit collection points; garbage collection also runs automatically.
