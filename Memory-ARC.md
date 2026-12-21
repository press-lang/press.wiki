# Memory and ARC

## ARC is mandatory

`rho build` always uses automatic reference counting. There are no ARC flags: `--arc` and `--no-arc` are rejected as unknown build options.

Each allocated block has a 16-byte header immediately before its payload:

```
strong: u32 @0
weak:   u32 @4
kind:   u16 @8
flags:  u16 @10
aux:    u32 @12   (allocation size in 16-byte units)
```

Flags:

- bit 0: block lives in `.rodata` (immortal); retain/release never write it
- bit 1: debug builds only; the block is poisoned after free

`aux` lets a block be freed without knowing its allocation site.

## Counting modes

- LOCAL: plain non-atomic increments/decrements.
- ATOMIC: `fetch_add` / `fetch_sub` plus acquire fence, matching `std::sync::Arc` ordering.
- The whole program uses ATOMIC when any `spawn` is reachable in the analysis; otherwise LOCAL. The choice is a compile-time constant, so generated code calls the matching pair with no runtime branch.

## No aliasing: values copy

Press does not allow aliasing. Arrays, objects and strings are copied deeply and get fresh ARC blocks. Numbers, booleans and null are immediate values.

Copies are made at every ownership boundary:

- `let` bindings: `let(a = arr(2), b = a)(...)` makes `b` an independent copy of `a`.
- `update(name = value)`: the variable stores a fresh copy.
- Function arguments and return values: the callee receives copies and returns a copy.
- Object literal fields and `set(collection, key, value)` values: stored values are copies.
- `spawn(f, arg)`: the new thread receives a copy of `arg`.

The runtime function `press_value_copy` does the deep copy in compiled code. The interpreter uses `deep_copy`.

## Ownership rules

Compiled code follows these rules:

1. A discarded fresh temporary is released. The last value of a block transfers out.
2. Storing into a variable, array slot, or object value takes ownership of a fresh deep copy; the displaced value is released.
3. `return` values are owned: the caller receives a fresh copy.
4. `free(a)` is a release call; release walks array elements and object keys/values.
5. `let` bindings own their copies; each binding release at scope exit unless its value moved to the result.
6. Function epilogue retains a borrowed return value unless the body is a direct self-call or an `if` provably returning an immediate/parameter.

String literals carry immortal headers in `.rodata`. Numeric values stay unboxed and never touch the heap on the arithmetic path.

## Cycles

Unreachable reference cycles are reclaimed automatically:

- Compiled code: `press_rt` registers every ARC block and runs an opportunistic trial-deletion cycle collector from the allocation path, at most every 1024 allocations. `HEAP_LOCK` keeps the collector consistent with retain/release, including in ATOMIC programs.
- Interpreter: tracks arrays and objects with weak handles and runs a mark-and-sweep pass when allocations since the last pass reach 1024, at top-level evaluation boundaries.

For a deterministic pass, call `tidy()` or `gc()`; both are builtins and run the same pass.

## `tidy()`

For a deterministic, explicit pass, call [tidy](tidy). It runs one non-recursive mark-and-sweep / cycle collection pass and returns `null`.

- In the interpreter, roots are the current frame's variables, captured caller roots, the pending return value, and the last top-level result. Tidy in a callee keeps values referenced by callers.
- In compiled code, `press_gc_tidy` takes the heap write lock, resets the allocation counter, and runs the cycle collector.

## Debug diagnostics

`rho build --debug` builds `press_rt` with:

- `press-arc-debug`: poison freed payloads so use-after-free is detected
- `press-arc-leak`: print a leak report at exit

This is diagnostic only; the exit code is unchanged. The feature set joins the runtime cache key so debug and release archives never mix.
