# gc

```
gc() -> null
```

Run one manual, non-recursive mark-and-sweep collection pass and return `null`. `gc()` is a builtin and does the same thing as [tidy](tidy).

## Arguments

None. Passing arguments is an error (`tidy()/gc() takes no arguments`).

## Behavior

Compiled code calls `press_gc_tidy` in `press_rt`:

- Takes the heap write lock, resets the allocation counter, and runs the cycle collector.
- Returns the `TAG_NULL` value.

Interpreter:

- Marks from the current frame's variables, captured caller roots, the pending return value, and the last top-level result.
- Sweeps every tracked array/object cell that is not marked by clearing it.
- Returns `null`.

Automatic reclamation also runs every 1024 allocations; see [tidy](tidy) and [Memory and ARC](Memory-ARC).

## Example

```
gc()
```

## See also

- [tidy](tidy)
- [Memory and ARC](Memory-ARC)
- [Builtins](Builtins)
