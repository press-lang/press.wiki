# bxor

```
bxor(a, b) -> number
```

Integer bitwise XOR.

## Arguments

- `a`, `b` — numbers. Required (arity 2). The type checker requires numbers.

## Behavior

- Both arguments are converted from `f64` to `i64`, XORed as signed 64-bit integers, and converted back to `f64`.
- Results above 2^53 are not exact.
- Interpreter uses the same conversion and computes `a ^ b`.

```
bxor(12, 10)    # 6
```

## Errors

- Wrong argument count: `bxor() takes 2 arg(s), got N`.
- Type checker: both arguments must be numbers.

## See also

- [band](band), [bor](bor), [bnot](bnot), [shl](shl), [shr](shr)
