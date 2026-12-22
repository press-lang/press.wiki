# Syntax

Source files use the `.pressl` extension. Each file is a sequence of statements. A statement is one complete logical line.

## Logical lines

The parser groups physical lines by parenthesis balance (`(` minus `)`). A statement continues onto the next line while open parentheses remain. Parentheses inside strings and after a `#` are ignored for balance.

- Lines whose first non-space character is `#` are comments.
- Blank lines are ignored.

## Statements and definitions

All language forms are functions with one bracket `f(args)` or two brackets `f(args)(body)`:

- Single bracket: `update(x = 1)`, `steal(lib @ python)`, `steal(*AUTO*)`, `steal(*AUTO* @ language)`, `use(lib @ python)`, `import(module)`, `return(expr)`, `gc()`, `tidy()`, and ordinary calls such as `add(1, 2)`
- Double bracket: `let(bindings)(body)`, `if(cond)(then)`, `loop(cond)(body)`, `try(body)(handler)`, `def(name, params)(body)`, `def(@tag)`
- Old forms still accepted: `def (name(params))(body)` and `let(bindings; body)`

Every top-level statement is a `def` form or an expression.

There are no semicolon line terminators at top level. Statements end at the logical line boundary. Inside a block or the first bracket of `let`, `;` and `,` separate expressions.

## Names

A name is a sequence of letters, digits and `_`. Names may include dots (`pygame.draw.rect`); codegen treats a bound foreign library name as a receiver.

## Literals

- Numbers: `42`, `3.14`, `-7`, and scientific notation such as `6.674e-11`, `1e308`, `2E+3`
- Strings: `"hello"` with escapes `\n`, `\t`, `\\`, `\"`; any other `\x` yields `x`
- Booleans: `true`, `false`
- Null: `null`
- Arrays: created by `arr(n)`
- Objects: `{ "key": value, ... }`; keys must be string literals; `{}` is valid; a trailing comma is allowed

## Grouping and blocks

`( expr )` groups an expression. Parentheses with more than one expression separated by `,` or `;` form a [block](Blocks). Blocks are accepted anywhere an expression is accepted, including `def` bodies, `if` branches, loop bodies, `let` bodies and `try` handlers.

A bare `@ language` outside a call suffix is a parse error.

## Top-level execution

Top-level expressions run in order for their effects. A top-level `let(...)` without a body binds its names for the following top-level statements. The last top-level value is not printed by a compiled program.
