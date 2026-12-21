# join

```
join(handle) -> null
```

Wait for a thread started by [spawn](spawn).

## Arguments

- `handle` — the value returned by `spawn`. Required (arity 1). The type checker accepts any type and returns `any`.

## Behavior

Compiled code:

- If the value has `TAG_CELL`, treats its payload as a pointer to a stored thread id, calls `pthread_join` on it, frees the handle block, and returns `null`.
- Otherwise it simply returns `null`.

Interpreter:

- Evaluates the argument and returns `null`. `spawn` already ran inline, so there is nothing to wait for.

## Example

```
update(t = spawn(work, 7))
join(t)
```

## Errors

- Wrong argument count: `join() takes 1 arg, got N`.

## See also

- [spawn](spawn)
- [Limitations](Limitations)
