# Resolution

The module scope and name resolution are implemented once in `src/resolve.rs` and shared by codegen and the interpreter, so both resolve bare calls the same way.

## Building the scope

`build_scope` walks every statement and collects `steal()` and `use()` bindings, including ones nested in `def`, `let`, `if`, `loop`, `try`, blocks, calls, objects, returns and updates. It also:

- Rejects duplicate aliases.
- Reads `pressINDEX/<language>/<library>.json` when given an index directory, loading each `members` list.

Codegen analysis passes no index directory; `rho build` supplies member data through `pressINDEX` for scanning tools, while the compiled resolver uses the members map only when the caller provides index data. In practice, the interpreter and `build_scope` with an index directory use members; codegen's `build_scope(..., None)` sees no member lists.

## Scope names

- Builtins are always press names and never foreign.
- Press values in scope: defined functions, builtins, and top-level bound variables (for the rewrite pass).
- `steal( lib @ lang as alias )` and `use( lib @ lang )` aliases.
- Steal library heads (rank 0) and use members (rank 1).

## Resolution order for a bare call

`resolve_call(name, scope, press_names)`:

1. If `name` is a press name or builtin, return `None` (keep the Press call).
2. If `name` matches an `as` alias in any steal or use, return that target.
3. Consider steal heads and use members that can serve `name`:
   - If index data exists for that binding, the name must be in `members`.
   - If no binding in the module has index data, every steal/use can serve any name not claimed by Press.
4. No candidate: error `unknown function ...`, listing steal heads and aliases as "did you mean" candidates.
5. One candidate: return it.
6. Multiple candidates: steal heads outrank use members. If the best rank has one candidate, return it. If several share the best rank, error `ambiguous ...`, naming the claimants and suggesting `as` aliases or an explicit `name()@lang`.

## Explicit suffixes

`name(args)@lang` is a `ForeignCall` before rewriting and is left untouched by the resolver. It always wins over inference, but a shim-backed language still requires a matching `steal(... @ lang)` in the module (see [Foreign Calls](Foreign-Calls)).

## Language aliases

`language_key` canonicalizes a language tag through the registry (`py` -> `python`). Unknown custom tags keep their lowercased spelling. The steal check compares canonical keys.

## `rewrite_expr`

`rewrite_expr` recursively rewrites bare `FunctionCall`s that resolve to foreign into `ForeignCall`. It adds:

- Function parameters to the press-name set for that function body
- `err` to press names in a `try` handler
- `let` bindings to the scope in `let` bodies
