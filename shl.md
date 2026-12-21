# shl

```
shl(a, n) -> number
```

Integer left shift.

## Arguments

- `a` — number to shift.
- `n` — shift count. Required (arity 2). Both must be numbers.

## Behavior

- `a` and `n` are converted from `f64` to `i64`.
- The shift count is masked to 0–63 (`n & 63`), because LLVM treats a shift of 64 or more as poison.
- `a << (n & 63)` is computed and converted back to `f64`.
- Interpreter uses `a.wrapping_shl((n & 63) as u32)`.

```
shl(1, 4)       # 16
```

## Errors

- Wrong argument count: `shl() takes 2 arg(s), got N`.
- Type checker: both arguments must be numbers.

## See also

- [shr](shr)
- [band](band), [bor](bor), [bxor](bxor), [bnot](bnot)
