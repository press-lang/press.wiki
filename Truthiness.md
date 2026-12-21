# Truthiness

Conditions in `if` and `loop` are evaluated to a boolean.

## Static rule

The type checker requires a condition to be a number or a boolean, or a value typed `any` or an unconstrained variable. Strings, arrays, objects and null are rejected as conditions in compiled programs.

- Number: true when not equal to `0.0` (`UNE` comparison, so NaN is true); `+0.0` and `-0.0` are false.
- Boolean: `true` is true, `false` is false.
- `any` and unconstrained variables are accepted.

## Runtime `press_truthy`

For boxed values, codegen calls `press_truthy`:

| Value | Truthy? |
|-------|---------|
| Number | non-zero |
| `true` | yes |
| `false` | no |
| Null | no |
| String | yes when first byte is not NUL |
| Array, object, foreign, cell | yes (opaque) |
| Error value | no |

## Interpreter truthiness

`Interp::is_truthy` follows these rules:

- Null: false
- Boolean: its value
- Number: non-zero
- String: non-empty
- Array: non-empty
- Object: non-empty

The interpreter therefore allows strings, arrays and objects as conditions, and treats empty collections and empty strings as false. Compiled programs reject those conditions in the type checker.

## Unboxed comparison

Codegen lowers numeric and boolean conditions directly to an LLVM `i1` without boxing; only boxed values call `press_truthy`.
