# hash

```
hash(v) -> number
```

Deterministic 53-bit hash of a value, returned as a number.

## Arguments

- `v` — any value. Required (arity 1). The type checker accepts any type and returns a number.

## Behavior

Compiled code calls `press_hash`:

- FNV-1a with offset basis `0xcbf29ce484222325` and prime `0x00000100000001b3`.
- Strings: hashes bytes until the first NUL byte.
- Every other value: hashes the eight bytes of the `press_val` representation (for numbers, the `f64` bits; for booleans/null, tagged bits; for arrays/objects/handles, the tagged pointer bits).
- The result is masked to 53 bits (`0x001f_ffff_ffff_ffff`) and converted to `f64`, so it is exact.

Interpreter `hash_value`:

- Strings: same FNV-1a over bytes.
- Numbers: FNV-1a over the `f64` bits.
- Booleans and null: FNV-1a over their encoded tagged value.
- Arrays and objects: FNV-1a over their length. This differs from compiled code, which hashes pointer bits.

```
hash("abc")
```

## Properties

- Hash values are deterministic for strings and numbers.
- The result is an integer in `0 .. 2^53 - 1`.
- Different values usually produce different hashes; a collision is possible.

## Errors

- Wrong argument count: `hash() takes 1 arg(s), got N`.

## See also

- [Values](Values)
- [band](band), [bor](bor)
