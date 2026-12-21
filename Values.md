# Values

Press has no aliasing. Array, object and string values are copied deeply when they are bound, stored, passed or returned. Numbers, booleans and null are immediate values.

press has these value kinds:

| Kind | Examples | Notes |
|------|----------|-------|
| Number | `42`, `3.14`, `-7`, `1e308` | One numeric type, IEEE-754 `f64` |
| String | `"hello"`, `"line\nbreak"` | Double quotes, escapes `\n`, `\t`, `\\`, `\"` |
| Boolean | `true`, `false` |
| Null | `null` | Default value of unbound `let` bindings |
| Array | `arr(10)` | Fixed-length native block; see [Arrays](Arrays) |
| Object | `{ "a": 42, "b": 7 }` | Keyed map/struct with string keys; see [Objects](Objects) |
| Error value | foreign call failures | Internal tag; handled by [try](Try) |

## NaN-boxing

Every value that crosses an ABI boundary is a `press_val`: a 64-bit `u64`.

- A number is stored directly as its `f64` bit pattern.
- A real NaN is canonicalized to `0x7ff8000000000000` so it cannot be mistaken for a tagged value.
- Every other value uses the quiet-NaN bits plus a 4-bit tag in bits 48..51 and a 48-bit payload. Tags are offset by 8 in the encoding.

Tags in `src/value.rs`:

| Constant | Logical tag | Meaning |
|----------|-------------|---------|
| `TAG_NULL` | 1 | Null |
| `TAG_BOOL_FALSE` | 2 | False |
| `TAG_BOOL_TRUE` | 3 | True |
| `TAG_STR` | 4 | String pointer |
| `TAG_ARRAY` | 5 | Array payload pointer |
| `TAG_OBJECT` / `TAG_FOREIGN` | 6 | Object payload pointer; shares the foreign tag slot |
| `TAG_CELL` | 7 | Thread handle / cell payload |
| `TAG_ERROR` | 0 | Error message pointer (logical tag 0 stores as raw tag bits 8) |

The same constants and the C ABI are in `src/press_shim.h` and are checked against Rust constants by tests.

## Strings

Strings live in read-only memory for literals or in ARC blocks for computed strings. They are NUL-terminated and end at the first NUL byte. String literals under ARC carry an immortal ARC header, so retain and release never write to `.rodata`.

## Observing values in the REPL

`presslang` prints Rust `Debug` output, for example `Result: Number(7.0)` or `Result: String("hi")`. Compiled programs produce output only through stolen libraries or plugins.
