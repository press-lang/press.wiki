# Objects

Objects are one value type used for both maps and structs. An object literal lists string keys:

```
{ "a": 42, "b": 7 }
{ "nested": { "x": 5 } }
{}
```

- Keys must be string literals.
- Entries are separated by commas. A trailing comma is allowed.
- An empty `{}` is a valid empty object.
- Entry order is preserved and lookup scans entries in order.

## Layout

Objects use `TAG_OBJECT` (which shares the value with `TAG_FOREIGN`, tag 6) and the same ARC block layout as arrays:

```
[count: i64][key: press_val][value: press_val] * count
```

Keys are stored as string values. The object header is 16 bytes under ARC.

## No aliasing

Objects never alias. Every binding, assignment, argument, return, object field and `set` value gets a deep copy. In `let(m = { "a": 1 }, n = m)( (set(n, "a", 2), get(m, "a")) )` the result is `1`: `n` copies `m`.

## Operations

```
update(m = { "a": 42, "b": 7 })
get(m, "a")            # 42; missing keys return null
set(m, "a", 9)         # replace an existing key; returns 9
len(m)                 # number of entries
free(m)                # release early
```

`get(m, key)`:

- A string key returns the value of the first matching entry, or `null` if missing.
- A non-string key returns `null`.
- The type checker requires a string key.

`set(m, key, v)`:

- A string key that matches an existing entry replaces that value and returns `v`.
- In compiled code, a key that is not present returns `null` and does not add an entry (the block has a fixed size). A non-string key also returns `null`.
- In the interpreter, a missing string key appends a new `(key, v)` entry.
- The type checker requires a string key.

`len(m)` returns the entry count.

`free(m)` follows the same rule as arrays: compiled code releases the object; the interpreter clears its entries.

## Type annotations

The type checker treats all object literals as an object type and does not track per-key types. `get` on an object returns an unconstrained value (`any`/variable).

## See also

- [get](get), [set](set), [len](len), [free](free)
- [Arrays](Arrays)
- [Values](Values)
