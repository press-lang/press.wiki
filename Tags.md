# Tags

Tags are names created with `def(@tag)`.

## Creating a tag

```
def(@mytag)
```

`def(@tag)` creates a tag. A tag name cannot be empty and cannot contain `@`, `(`, `)`, `"` or whitespace.

## Tagged functions

```
def (f(x)@mytag)( x + 1 )
f(2)@mytag            # 3
```

- A function defined with `@tag` belongs to that tag.
- The tag must be created with `def(@tag)` earlier in the same parsed program. Otherwise the parser reports that the tag is not created.
- Call tagged functions as `name(args)@tag`.
- Calling a tagged function without its tag is an error.
- Calling an untagged function with `@tag` is an error (`has no tag; call it without @...`).

The AST stores tagged function calls in the same `ForeignCall` shape as foreign calls. Codegen checks first whether `(tag, function)` names a tagged Press function, then whether `function` is an untagged Press function, and otherwise treats the call as a foreign call.

## Tags as foreign namespaces

`@tag` is also the namespace for ecosystems and plugins. A call such as `print("hi")@python` or `button(...)@pressUI` uses the same syntax:

- If `(tag, function)` is a tagged Press function, Press runs it.
- Otherwise it is a foreign or plugin call. The tag is looked up as an installed plugin first, then as a language ecosystem.

Plugin and language lookup folds case; tagged Press function lookup uses the exact tag spelling. See [Foreign Calls](Foreign-Calls) and [Plugins](Plugins).
