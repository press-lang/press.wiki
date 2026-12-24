# spawn

```
spawn(function_name, argument) -> handle
```

Run a one-argument Press function on a new thread.

## Arguments

- `function_name` — the name of a Press function defined in the program, written as a bare name (not a string or expression).
- `argument` — the single value passed to that function.

Arity is 2. The type checker and codegen require the target function to take exactly one argument.

## Behavior

Compiled code:

- On Windows, `spawn()` is a compile error (no pthreads). Windows is not supported for now.
- Allocates a boxed argument and a 64-byte block for the `pthread_t`.
- Starts a thread that runs a trampoline for the target function, then frees the argument box. The target's return value is discarded.
- Returns a `TAG_CELL` handle.
- The new thread gets its own deep copy of the argument. Press has no aliasing, so the thread cannot change caller arrays or objects through the argument.

Thread safety with foreign calls:

- If the target function reaches a foreign call, codegen reads the language's `threadsafe` class from the ecosystem registry.
- Classes `serialized` and `free` are allowed; `none` and unknown languages are rejected at compile time.
- In the current registry, all languages are `free` except `ruby`, which is `none`. A spawn target that reaches `@ruby` is rejected.
- There is no host bridge: foreign calls in a spawned thread run native lowered WASM code with the same thread-safety rules as above.

ARC:

- If any `spawn` is reachable, the whole program uses the ATOMIC retain/release pair (`press_retain_atomic` / `press_release_atomic`). Otherwise it uses the LOCAL pair.

Interpreter:

- Requires a known Press function with exactly one parameter.
- Runs the function inline on the current thread and returns `null`.
- There is no real overlap or handle.

## Example

```
def(worker, n)(
  print(n)@python
)
update(t = spawn(worker, 7))
join(t)
```

## Errors

- Wrong argument count: `spawn() takes 2 args, got N`.
- First argument not a bare function name: `spawn() expects a press function name as its first argument`.
- Unknown target: `spawn(): unknown function ...`.
- Target arity not 1: `spawn(): target must take exactly one argument`.
- Foreign target rejected: error names the thread class and the language's TOML file.

## See also

- [join](join)
- [Limitations](Limitations)
- [`threadsafe` in Ecosystems](Ecosystems)
