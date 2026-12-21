# Steal and Use

`steal()` records a library dependency from another language ecosystem. `rho build` scans all `.pressl` files for these forms, writes them to `rho.list`, and prepares the library in the global store.

## Accepted form

```
steal( library @ language )
steal( library @ language "custom command" )
steal( library @ language as alias )
steal( library @ language as alias "custom command" )
```

Parts:

- `library` — letters, digits, `_`, `-`, `/` or `.`
- `language` — one language key or alias (for example `python`, `js`, `c`)
- `as alias` — optional local alias, letters/digits/`_` only
- `"custom command"` — optional quoted command that replaces the language's install template
- `use( library @ language )` — pulls a library's members into bare-call scope without a library head. No alias and no command.

The `@ language` must be inside the parentheses. The old form `steal( library ) @ language` is rejected with a parse error. `steal(` and `use(` must start with `(` immediately after the keyword.

Alias names must be unique across all steals and uses in a module; duplicate aliases are a compile error.

## Custom command

A custom command runs through `sh -c` with the language sandbox directory (`$HOME/.rho/<language>/`, or `$PRESS_RHO_HOME/<language>/`) as the working directory. Before running, these placeholders are replaced:

- `{lib}` — the library name
- `{sandbox}` — the absolute path of the language sandbox directory

Example:

```
steal( lib @ c "git clone https://example.com/lib.git {sandbox}/{lib}" )
steal( lib2 @ c "sudo apt install -y libfoo-dev" )
```

Relative paths in a custom command therefore resolve inside the language sandbox, not the project root.

## What `rho build` does with them

- Scans every `.pressl` file under the project root using the real parser, including steals nested in `def`, `let`, blocks, branches and calls.
- Writes `pressINDEX/<language>/<library>.json` with an empty `members` list for each entry.
- Writes `rho.list` with one entry per steal/use: `{ "language", "library", "command" }`, grouped by language. Existing `binary`, `runtimes` and `bridge` fields are preserved.
- Resolves language aliases, prepares the language environment, and records installs in the environment manifest.
- Fills empty `pressINDEX` member lists from the installed sandbox when it can scan members.

## Runtime value

In compiled code, `steal(...)` lowers to a call that returns the string `steal{} recorded (install-only; no runtime binding)`. `use(...)` returns `null`. In the interpreter both return `null`.

## Steal names are module-scoped

`steal()` and `use()` bindings are collected per module and used by the shared resolver for bare calls. They also declare the stolen languages that explicit `@language` calls require. See [Resolution](Resolution) and [Foreign Calls](Foreign-Calls).
