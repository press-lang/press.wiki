# Variables

## `let`

Form (two brackets, the body is the second bracket):

```
let( bindings )( body )
```

- Bindings are separated by `,` or `;` in the first bracket.
- The second bracket holds the body expression.
- A binding is `name = default` or just `name` (value `null`).
- Defaults are evaluated in order. Bindings become visible in the body.

```
let( x = 3 )( x )
let( a = 1, b = a + 1 )( b )
let( x )( x )              # null
```

The single-bracket form `let( bindings; body )` is still accepted for old code.

A `let` expression evaluates to its body's value. Outer variables of the same name are restored after the `let` body finishes.

### No aliasing: bindings copy values

Press does not allow aliasing. Every `let` binding gets an independent copy of its value. Arrays, objects and strings are copied deeply.

```
let( a = arr(2), b = a )( (set(b, 0, 7), get(a, 0)) )   # 0, not 7
```

`b` copies `a`'s array. `set(b, 0, 7)` changes only `b`. The same copy rule applies to function arguments, return values, object literal fields, `set` values and `update` values.

### Top-level statement form

At top level, `let( bindings )` with no body binds the names for all following top-level statements:

```
let( x = 10 )
update(y = x + 1)
```

In the compiled path, the analysis folds each bodyless top-level `let` around the remaining top-level statements. Inside a function or nested expression, a bodyless `let` only scopes its own (null) body and yields `null`.

## `update`

Form:

```
update(name = expr)
```

`update` introduces a mutable variable or replaces the value of an existing one. The expression evaluates to the assigned value. The parentheses are required; `update x = 1` is a parse error.

```
update(x = 1)
update(x = x + 1)
x                 # 2
```

Several assignments can go in one call: `update(a = 1, b = a)`.

Compiled code stores mutable variables in an entry-block stack slot, so `update` inside a loop is visible on the next iteration and updates survive branches. The type checker requires a new value to have the same type as the existing variable.

Mutable variables that are never updated stay as SSA registers; numeric ones stay unboxed.

## Scope summary

- Function parameters are bound in a fresh scope per call and receive copies of the arguments.
- `update` writes the current scope's variable with a fresh copy of the value.
- `let` restores shadowed outer bindings when its body exits.
- Variables are not exported by `import()`; see [Imports](Imports).
