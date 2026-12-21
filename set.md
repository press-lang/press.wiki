# set

```
set(collection, key, value) -> value
```

Store a copy of a value in an array slot, or replace an existing key in an object. Press has no aliasing, so the stored value is a deep copy.

## Arguments

- `collection` — an array or object (arity 3 total).
- `key` — a number index for arrays, a string key for objects.
- `value` — the value to store.

## Behavior

Array:

- `key` converts to an integer.
- In bounds: stores a deep copy of `value` (releases the displaced value under ARC) and returns `value`.
- Out of bounds: compiled code prints `set(): index out of bounds` and returns `null`; the interpreter returns an error `set() index out of bounds`.

Object:

- A string key that matches an existing entry replaces its value with a deep copy and returns `value`.
- Compiled code does not add missing keys: a missing key returns `null` and leaves the object unchanged.
- The interpreter appends a new entry when a string key is missing.
- A non-string key returns `null` in compiled code; the interpreter returns `set() key on an object must be a string`.

## Type checking

- On an array, key must be a number; value must match the array's element type if it is known; returns the value's type.
- On an object, key must be a string.

## Example

```
update(a = arr(3))
set(a, 1, 9)              # 9
update(m = { "a": 1 })
set(m, "a", 2)            # 2
```

## Errors

- Wrong argument count: `set() takes 3 args, got N`.
- Interpreter: `set() expects an array or object`.

## See also

- [Arrays](Arrays), [Objects](Objects), [get](get)
