# len

```
len(x) -> number
```

Return the number of slots in an array or entries in an object.

## Arguments

- `x` — an array, object, or string. Required (arity 1).
- The type checker accepts arrays, objects, strings, `any`, and unconstrained variables. Anything else is a type error.

## Behavior

Compiled code calls `press_arr_len`:

- Array: returns its length header as a number.
- Object: returns its entry count as a number.
- Other tags (including strings): returns `0.0`.
- The result is converted from `i64` to `f64`.

The interpreter also supports strings and returns their byte length. It returns an error for any other value.

```
len(arr(10))              # 10
len({ "a": 1, "b": 2 })   # 2
```

## Errors

- Wrong argument count: `len() takes 1 arg, got N`.
- Type checker: argument of `len` must be array, object, or string.
- Interpreter: non-array/non-object/non-string gives `len() expects an array, object, or string`.

## See also

- [Arrays](Arrays), [Objects](Objects)
