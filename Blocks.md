# Blocks

A block is a parenthesized sequence of two or more expressions separated by `,` or `;`:

```
(a, b, c)
(a; b; c)
```

The expressions run in order from left to right. The block's value is the last expression's value.

Parentheses with a single expression are plain grouping, not a block:

```
(1 + 2)          # grouping
(update(x = 1), update(y = 2), x + y)   # block
```

Blocks are used wherever an expression is allowed, including:

- `def` bodies: `def(f, x)( let(y = x * 2)( y + 1 ) )`
- `if` branches: `if(ok)( (update(a = 1), update(b = 2)) )else( 0 )`
- loop bodies: `loop(n < 10)( update(n = n + 1) )`
- `try` body and handler
- function arguments and return expressions

In compiled code, intermediate block values are discarded; a discarded fresh temporary is released under ARC and the last value transfers out.

A parse error occurs if two expressions in a block are not separated by `,` or `;`.
