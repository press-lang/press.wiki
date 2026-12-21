# bnot

```
bnot(a) -> number
```

Integer bitwise NOT.

## Arguments

- `a` — number. Required (arity 1). The type checker requires a number.

## Behavior

- `a` is converted from `f64` to `i64`, bitwise-inverted (`!a`), and converted back to `f64`.
- Results above 2^53 are not exact in magnitude.
- Interpreter uses `!a` on the converted `i64`.

```
bnot(0)         # -1
```

## Errors

- Wrong argument count: `bnot() takes 1 arg(s), got N`.
- Type checker: argument must be a number.

## See also

- [band](band), [bor](bor), [bxor](bxor), [shl](shl), [shr](shr)
