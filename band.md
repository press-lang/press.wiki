# band

```
band(a, b) -> number
```

Integer bitwise AND.

## Arguments

- `a`, `b` — numbers. Required (arity 2). The type checker requires numbers.

## Behavior

- press has one numeric type (`f64`). Both arguments are converted to `i64` (truncating toward zero), operated on as signed 64-bit integers, and converted back to `f64`.
- Values with magnitude above 2^53 are not exact in the result.
- Interpreter applies the same `f64 -> i64` conversion and uses `a & b`.

```
band(12, 10)    # 8
```

## Errors

- Wrong argument count: `band() takes 2 arg(s), got N`.
- Type checker: both arguments must be numbers.

## See also

- [Operators](Operators)
- [bor](bor), [bxor](bxor), [bnot](bnot), [shl](shl), [shr](shr)
