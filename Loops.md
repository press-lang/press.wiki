# Loops

Form (double bracket, like a function call):

```
loop(condition)(body)
```

- The first bracket holds the condition; it is evaluated before each iteration.
- The second bracket holds the body.
- If the condition is falsy, the loop stops and returns `null`.
- If the condition is always truthy, the loop runs forever.
- The body's value is discarded each iteration.
- `loop(0)(42)` runs zero times and returns `null`.

```
update(n = 0)
loop(n < 3)( (update(n = n + 1)) )
```

## Mutable state in loops

Variables written with `update` anywhere in the loop condition or body get a stack slot before the first condition check. The slot starts from the current binding if one exists, or `null`.

## Conditions

As with `if`, the static type checker requires the condition to be a number or a boolean (or `any`).

## DISCARD and ARC

In compiled code, a loop body that produces a fresh temporary releases it after each iteration. Loop bodies are not compiled as tail-call positions.
