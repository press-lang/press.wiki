# Guest ABI

Press fits every stolen library through one WASM guest ABI, version 1.

## Values

`press_val` is a 64-bit `u64` using Press NaN-boxing: inline numbers (`f64`),
booleans, null, strings, arrays, objects, guest handles and errors.

## Import module `press`

- `press_call(handle, name, args) -> value` — dynamic dispatch (classes,
  modules, namespaces, static members).
- `press_callback(id, args) -> value` — guest calls back into Press code;
  re-entrant calls are supported.
- `press_make_handle(value) -> handle` / `press_release(handle)` — long-lived
  guest objects use an opaque handle table.
- `press_string`, `press_array`, `press_object` — value builders.

WASI preview 1 stays the base for files, paths, environment, args, clocks,
randomness and sockets. Native OS modules such as `press:window` and
`press:gpu` are not provided by this build: a guest that imports them fails
at lower time with a named `missing import` error. `press_callback` is
implemented in the runtime, but no end-to-end guest test exercises it yet.

## Exports

A guest module exports its library members by name plus the ABI helpers
`print`, `concat`, `raise`, `release` when the library does not define them.
The lowerer wraps each export in the press shim ABI.

## No host bridge

No produced binary starts a language process. A package with native files and
no WASM source path fails at build time with a named error.
