# get

```
get(collection, key) -> value
```

Read an array slot or an object entry.

## Arguments

- `collection` — an array or object (arity 2 total).
- `key` — a number index for arrays, a string key for objects.

## Behavior

Array:

- `key` is converted to an integer (truncating toward zero).
- If `0 <= key < length`, returns the slot value.
- Otherwise returns `null`.
- A non-array, non-object value also returns `null` in compiled code.

Object:

- If `key` is a string, scans entries in order and returns the first matching value.
- A missing key returns `null`.
- A non-string key returns `null`.

Interpreter:

- Array: out-of-range index returns `null`.
- Object: non-string key returns `null`; missing key returns `null`.
- Other value kinds are an error.

## Type checking

- On an array, the key must be a number; the result has the array's element type.
- On an object, the key must be a string; the result is unconstrained.
- The first argument must be an array or object.

## Example

```
let(m = { "a": 42 })( get(m, "a") )  # 42
get(arr(3), 5)                        # null
```

## Errors

- Wrong argument count: `get() takes 2 args, got N`.
- Interpreter: `get() expects an array or object`.

## See also

- [Arrays](Arrays), [Objects](Objects), [set](set)
