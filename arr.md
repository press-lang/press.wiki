# arr

```
arr(n) -> array
```

Allocate an array of `n` slots, each filled with the number `+0.0`.

## Arguments

- `n` — number of slots. Required (arity 1). The type checker requires a number.

## Behavior

- `n` is converted from `f64` to `i64` (truncating toward zero).
- Negative values clamp to 0.
- Compiled code allocates through `press_arc_alloc` with the ARC header before the payload. The block is zeroed, which decodes as the number `+0.0`.
- Returns an array value.

## Example

```
update(a = arr(4))
len(a)          # 4
get(a, 0)       # 0
```

## Errors

- Wrong argument count: `arr() takes 1 arg, got N`.
- Type checker: argument of `arr` must be a number.

## See also

- [Arrays](Arrays)
- [len](len), [get](get), [set](set)
