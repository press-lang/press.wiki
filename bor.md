# bor

```
bor(a, b) -> number
```

Integer bitwise OR.

## Arguments

- `a`, `b` — numbers. Required (arity 2). The type checker requires numbers.

## Behavior

- Both arguments are converted from `f64` to `i64`, ORed as signed 64-bit integers, and converted back to `f64`.
- Results above 2^53 are not exact.
- Interpreter uses the same conversion and computes `a | b`.

```
bor(12, 10)     # 14
```

## Errors

- Wrong argument count: `bor() takes 2 arg(s), got N`.
- Type checker: both arguments must be numbers.

## See also

- [band](band), [bxor](bxor), [bnot](bnot), [shl](shl), [shr](shr)
