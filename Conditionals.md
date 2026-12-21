# Conditionals

Form:

```
if (condition) (then)
if (condition) (then)else(else)
if (condition) (then) else (else)
```

- The condition is in parentheses and may be any expression (comparisons, calls, blocks).
- The then-branch and else-branch are in parentheses; each is one expression, often a block.
- Whitespace before `else` is allowed: both `)else(` and `) else (` work.
- Without an else branch, a false condition produces `null`.
- The expression evaluates to the chosen branch's value.

```
if (1) ( 42 )
if (0) ( 1 )else( 2 )
if (x < 10) ( (update y = 1, y) ) else ( 0 )
```

## Condition rules

The static type checker requires an `if` condition to be a number or a boolean (or `any` / an unconstrained variable). A number is true when it is not zero; a boolean is true only when `true`.

When the two branches have incompatible types, the merged result is typed `any`; the program still compiles.

Codegen keeps numeric and boolean conditions unboxed. Other boxed values go through `press_truthy`. See [Truthiness](Truthiness).
