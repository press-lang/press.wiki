# shr

```
shr(a, n) -> number
```

Arithmetic right shift.

## Arguments

- `a` — number to shift.
- `n` — shift count. Required (arity 2). Both must be numbers.

## Behavior

- `a` and `n` are converted from `f64` to `i64`.
- The shift count is masked to 0–63 (`n & 63`).
- The shift is arithmetic (signed): the sign bit is preserved. The LLVM instruction uses the signed right-shift flag.
- The result is converted back to `f64`.
- Interpreter computes `a >> (n & 63)` on the signed `i64`.

```
shr(-8, 1)      # -4
```

## Errors

- Wrong argument count: `shr() takes 2 arg(s), got N`.
- Type checker: both arguments must be numbers.

## See also

- [shl](shl)
- [band](band), [bor](bor), [bxor](bxor), [bnot](bnot)
