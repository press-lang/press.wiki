# Functions

## Definition

```
def(name, params)(body)
```

- The first bracket holds the function name and its parameters. The second bracket holds the body.
- `params` is a comma-separated list; empty is allowed: `def(hello)(42)`.
- `body` is a single expression, often a [block](Blocks).
- The older form `def (name(params))(body)` is accepted as well, e.g. `def (hello())(42)`.
- An empty body is rejected.
- Duplicate function definitions are a codegen error.

```
def(add, a, b)( a + b )
add(1, 2)
```

## Calls

```
name(arg1, arg2, ...)
```

Each call evaluates the body in a fresh scope where parameters are bound to copies of the argument values. Press has no aliasing: the callee cannot change the caller's array or object argument, and the caller gets an independent copy of the returned value. Argument count must match the arity; mismatches are caught by the type checker and codegen.

The body's value is the call's value. Recursion is allowed.

## `return`

```
return(expr)
```

`return(expr)` evaluates `expr` and returns it from the current function immediately. `return()` with no expression is a parse error.

Compiled `return` emits a real function return and handles ARC ownership: a borrowed result is retained for the caller and a fresh result is transferred. In the interpreter, `return` sets the pending return value for the current call.

## Numeric ABI and tail calls

The compiler infers a representation for each function. When a function's return value and all parameters are numeric, it uses an unboxed `f64` ABI; otherwise it uses the uniform `press_val` (`i64`) ABI. Self-recursive calls in tail position are marked as LLVM tail calls, so recursive numeric functions run in constant stack space.

## Tags

Functions can be defined under a tag:

```
def(@mytag)
def(f(x)@mytag)( x + 1 )
f(2)@mytag
```

See [Tags](Tags).

## Foreign calls

A `name(args)@language` call is a foreign call unless it names a tagged Press function. A bare call may resolve to a stolen foreign library. See [Foreign Calls](Foreign-Calls) and [Resolution](Resolution).
