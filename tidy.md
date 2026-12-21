# tidy

```
tidy() -> null
```

Run one manual, non-recursive mark-and-sweep collection pass and return `null`.

## Arguments

None. Passing arguments is an error (`tidy()/gc() takes no arguments`).

## Behavior

Compiled code calls `press_gc_tidy` in `press_rt`:

- Takes the heap write lock, resets the allocation counter, and runs the cycle collector.
- Returns the `TAG_NULL` value.

Interpreter:

- Marks from the current frame's variables, captured caller roots, the pending return value, and the last top-level result.
- Sweeps every tracked array/object cell that is not marked by clearing it, breaking reference cycles.
- Returns `null`.

## Automatic reclamation

You do not need to call `tidy()`. Both compiled code and the interpreter reclaim unreachable reference cycles automatically:

- `press_rt` registers every ARC block and runs an opportunistic cycle collector from the allocation path. It uses trial deletion and runs at most every 1024 allocations.
- The interpreter runs the same mark-and-sweep pass automatically when allocations since the last pass reach 1024, at top-level evaluation boundaries.

`gc()` is a press builtin and behaves the same as `tidy()`; see [gc](gc).

## Example

```
tidy()
```

## See also

- [Memory and ARC](Memory-ARC)
- [free](free)
