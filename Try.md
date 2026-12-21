# Try

Form:

```
try(body)(handler)
```

`try` evaluates `body`. If `body` produces a normal value, `try` returns that value and does not evaluate `handler`. If `body` produces an error value, `try` binds the error message to `err` as a string and evaluates `handler`.

```
try( inc(1)@python )( "failed" )
try( inc(1)@python )( err )
```

## Compiled behavior

- Error values use `TAG_ERROR`, whose payload is a NUL-terminated message pointer.
- If the payload is null, the message becomes the string `"press error"`.
- `err` is bound only inside the handler. A previous binding named `err` is restored afterward.
- Foreign-call failures and WASM guest traps produce `TAG_ERROR` values. Guest exceptions map to `PRESS_STATUS_THROW` at the shim boundary.
- The normal and error paths merge into one value. The type checker joins the body type and handler type; incompatible types become `any`.

## Interpreter behavior

The interpreter catches `Err(String)` from evaluating the body, binds `err` to that string, and evaluates the handler. This includes interpreter-level errors such as unknown variables and array bounds errors.

## Type checking

The type checker types `err` as a string in the handler and joins the branch types. See [Type Checker](Type-Checker).
