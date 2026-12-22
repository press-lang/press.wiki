# Steal and Use

`steal()` records a library dependency from another language ecosystem. `rho build` scans all `.pressl` files for these forms, writes them to `rho.list`, and prepares the library in the global store.

## Accepted form

```
steal( library @ language )
steal( library @ language "custom command" )
steal( library @ language as alias )
steal( library @ language as alias "custom command" )
steal(*AUTO*)
steal(*AUTO* @ language)
```

Parts:

- `library` — letters, digits, `_`, `-`, `/` or `.`
- `language` — one language key or alias (for example `python`, `js`, `c`)
- `as alias` — optional local alias, letters/digits/`_` only
- `"custom command"` — optional quoted command that replaces the language's install template
- `use( library @ language )` — pulls a library's members into bare-call scope without a library head. No alias and no command.

The `@ language` must be inside the parentheses. The old form `steal( library ) @ language` is rejected with a parse error. `steal(` and `use(` must start with `(` immediately after the keyword.

Alias names must be unique across all steals and uses in a module; duplicate aliases are a compile error.

## Auto steal

`steal(*AUTO*)` reads the calls in the module and steals the Go modules they need. `steal(*AUTO* @ language)` does the same for any registry language. `rho build` expands the marker into normal entries in `rho.list` and records the called member names and arities in `pressINDEX/<language>/<module>.json`.

- A dotted call uses its module qualifier: `fmt.Println` steals `fmt`, `math.sqrt` steals `math`, `path.join` steals `path`, and `json.Marshal` steals `encoding/json`. Qualifier names map to module paths per language (for example Ruby `JSON.parse` -> `json`, Java `Math.abs` -> `java.lang`, Go `json` -> `encoding/json`).
- Common bare calls use per-language tables for Go, Python, JavaScript/TypeScript, Lua, Ruby and PHP (for example Go `Println`, `ReadFile`, `Split`; Python `sqrt`, `getenv`, `dumps`; JavaScript `readFileSync`, `join`; Lua `format`, `insert`).
- Explicit `name(args)@language` calls also work with the same rules.
- With one auto marker, bare calls belong to that language. With several auto markers, tag calls with `@language` to bind them.
- A bare call or explicit `@language` call must use a language table or dotted qualifier that maps to a module.

```
steal(*AUTO*)
fmt.Println("hello")@go
update(name = ReadFile("data.txt"))
```

```
steal(*AUTO* @ python)
print(math.sqrt(9)@python)@python
```

The marker is not written to `rho.list`. It is a binding form like other `steal()` calls and returns `null` in compiled code. `as alias` and custom commands are not accepted on `*AUTO*`.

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
- Writes `pressINDEX/<language>/<library>.json` for each entry. Auto steals write called `members` and `member_arities`; call spellings in source also override scanned arity. Installed sandbox packages fill empty member lists by scanning their exports.
- Writes `rho.list` with one entry per steal/use: `{ "language", "library", "command" }`, grouped by language. Existing `binary`, `runtimes` and `bridge` fields are preserved.
- Resolves language aliases, prepares the language environment, and records installs in the environment manifest.
- When a source file calls into the host bridge for a language, checks the backend runtime and auto-installs missing runtime packages into the global sandbox toolchain (`$PRESS_RHO_HOME/<language>/toolchain`, default `$HOME/.rho/<language>/toolchain`). Bridge host processes use that sandbox toolchain automatically. For non-apt systems or manual installs, `rho build` falls back to the normal package manager or install command.
- Installs third-party packages into the language sandbox for every language (including `wasm-frontend` languages) unless `builtin_check` reports the library as built in.
- Fills empty `pressINDEX` member lists from the installed sandbox when it can scan members.

## Runtime value

In compiled code, `steal(...)` lowers to a call that returns the string `steal{} recorded (install-only; no runtime binding)`. `use(...)` returns `null`. In the interpreter both return `null`.

## Steal names are module-scoped

`steal()` and `use()` bindings are collected per module and used by the shared resolver for bare calls. They also declare the stolen languages that explicit `@language` calls require. See [Resolution](Resolution) and [Foreign Calls](Foreign-Calls).
