# Arrays

Arrays are fixed-length native blocks allocated with `arr(n)`. The block layout is:

```
[len: i64][slot 0: press_val][slot 1: press_val]...
```

A value of `TAG_ARRAY` holds the payload pointer in its 48-bit payload.

```
update(a = arr(10))  # 10-element array, zero-filled
get(a, 3)            # read slot 3
set(a, 3, 42)        # write slot 3
len(a)               # 10
free(a)              # release early
```

## Semantics

Arrays never alias. `let(a = arr(2), b = a)(...)` gives `b` a deep copy of `a`; `set(b, 0, 7)` does not change `a`. Storing an array in a variable, object field, array slot or function argument copies it.

- `arr(n)` truncates `n` to an integer, clamps negative counts to zero, and fills slots with the number `+0.0` (zeroed memory decodes as `+0.0`).
- `get(a, i)` truncates `i` to an integer. An index below 0 or at/above the length returns `null`. A non-array value with a non-object tag also returns `null`.
- `set(a, i, v)` truncates `i` to an integer. In bounds, it stores `v` and returns `v`. Out of bounds, compiled code prints `set(): index out of bounds` and returns `null`; the interpreter returns an error.
- `len(a)` returns the length as a number.
- Index arguments must be numbers when the collection is known to be an array (type checker).

## ARC

Arrays are allocated through `press_arc_alloc` with the 16-byte ARC header before the payload. Storing a value into an array slot stores a deep copy and releases the displaced value. Array release walks its elements.

## `free`

In compiled code, `free(a)` calls the ARC release path on the array and returns `null`. It does not zero the handle; using the array after `free` is a use-after-free. Non-array/object values are ignored.

The interpreter clears the array's contents, so its length becomes 0.

## See also

- [arr](arr), [len](len), [get](get), [set](set), [free](free)
- [Objects](Objects)
- [Memory and ARC](Memory-ARC)
