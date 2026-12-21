# free

```
free(x) -> null
```

Release an array or object early.

## Arguments

- `x` — an array or object. Required (arity 1). Type checker accepts any type and returns `any`.

## Behavior

Compiled code calls `press_arr_free`:

- If `x` is `TAG_ARRAY` or `TAG_OBJECT`, its payload pointer is non-null, and ARC is enabled, it calls the ARC release path on the value. Release walks array elements and object keys/values.
- It does not clear or null the caller's handle. Using the collection after `free` is a use-after-free, like C.
- Non-array/object values are ignored.
- Always returns `null`.

Interpreter:

- Clears the array or object contents in place, so `len(x)` becomes `0`.
- Other values are ignored.
- Returns `null`.

## Example

```
update(a = arr(100))
free(a)
```

## Errors

- Wrong argument count: `free() takes 1 arg, got N`.

## See also

- [Memory and ARC](Memory-ARC)
- [tidy](tidy)
- [Arrays](Arrays), [Objects](Objects)
