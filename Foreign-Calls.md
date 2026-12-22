# Foreign Calls

## Explicit calls

```
function(args)@language
```

The call target comes first, then `@language`. The language token ends at whitespace, a quote, a comma, or `)`.

Rules from codegen:

1. If `(language, function)` is a tagged Press function created with `def(name(params)@tag)`, Press runs that function.
2. If `function` is an untagged Press function, the call is an error: `` `f` has no tag; call it without `@tag` ``.
3. If `language` is an installed plugin tag, the call goes through the plugin host. The function must be declared in the plugin manifest; otherwise it is a build error listing the declared functions.
4. Otherwise it is a foreign language call. If the resolved language declares a shim, the language must have been stolen first (`steal(... @ language)`), or codegen errors with `foreign call ... requires a steal first`. Aliases are canonicalized for this check.
5. The call goes through `press_foreign` with a per-callsite cache slot keyed by `language#function`.

Foreign arguments are passed as an array of boxed `press_val`s. The first argument list without values passes a null pointer and count 0. The result crosses back as a boxed `press_val`.

## Automatic steals

Use `steal(*AUTO*)` for Go or `steal(*AUTO* @ language)` for any registry language. The scanner maps dotted calls by module qualifier (`fmt.Println`, `math.sqrt`, `path.join`) and common bare calls through per-language tables (Go, Python, JavaScript/TypeScript, Lua, Ruby, PHP). It writes normal language entries and `pressINDEX` member lists with arities. Qualifier names map to module paths per language, and the resolver matches a module-qualified call against a stolen library whose path or last path segment matches that module.

```
steal(*AUTO*)
fmt.Println("hello")@go
```

```
steal(*AUTO* @ python)
print(math.sqrt(9)@python)@python
```

See [Steal and Use](Steal-and-Use) for details.

## Bare calls

A bare call `name(args)` is resolved once per module:

- If `name` is a Press function, builtin, or bound variable, it stays a Press call.
- If `name` is an `as` alias, a member of an indexed library, or an unindexed stolen library, the resolver rewrites it into an explicit `ForeignCall`.
- Ambiguity and unknown names are compile errors.

See [Resolution](Resolution) for the exact order.

## Errors at run time

Shim errors and guest traps produce `TAG_ERROR` values with a message pointer. They do not unwind the host. Use [try](Try) to handle them.

`PRESS_STATUS_OK = 0`, `PRESS_STATUS_ERR = 1`, `PRESS_STATUS_THROW = 2`. Guest exceptions map to `PRESS_STATUS_THROW`.

## Interpreter stubs

The REPL interpreter does not load libraries. A resolved bare foreign call and an explicit `@language` call (when not a tagged Press function) evaluate to `null`. Tagged Press functions still run normally.

## Example

```
steal( builtins @ python "true" )
print(inc(41)@python)@python
```

`inc(41)@python` resolves through the Python shim for `builtins`. Its result goes to `print(...)@python`.
