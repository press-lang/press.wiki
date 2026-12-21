# Ecosystems

Languages are registry data, not per-language Rust code. Each language is one TOML file in `ecosystems/`, embedded at compile time in `environment_languages()`.

## Adding a language

Create a new TOML file and embed it in `environment_languages()` in `src/ecosystem.rs`. `tests/import_all_languages_test.rs` checks that the embedded registry matches the files in `ecosystems/` exactly and compiles a `steal( lib @ <language> )` for every key, alias and `use()` spelling.

A project can override the registry without recompiling `rho`:

- Place TOML files in `<project>/ecosystems/` (used automatically by `rho build` when `PRESS_RHO_REGISTRY` is unset)
- Set `PRESS_RHO_REGISTRY` or `PRESS_RHO_ECOSYSTEMS` to a directory of TOML files

Overrides replace embedded entries key by key and can add new languages. `load_registry_from_dir` on a missing directory returns the embedded registry.

Unknown language keys are allowed as custom slots with no toolchain, manager, install template, or shim. Reserved names are rejected: `shims`, `runtime`, names starting with `.`, and names with whitespace, quotes, `/` or `\`.

## TOML fields

| Key | Meaning |
|-----|---------|
| `key` | Primary language key (required) |
| `name` | Display name (required) |
| `aliases` | Alternate spellings, e.g. `["py", "py3"]` |
| `manager` | Package manager label (informational) |
| `install` | Install template for one library; `{lib}` and `{sandbox}` are replaced |
| `tool` | Shell command that checks the backend toolchain |
| `pkg_apt`, `pkg_dnf`, `pkg_zypper`, `pkg_pacman` | Package names for the host package manager |
| `backend` | Legacy marker; informational |
| `import_t` | Legacy import snippet template |
| `shim` | Shim file name, e.g. `libpress_shim_python.so`; the getter symbol is derived from it |
| `shim_src` | Static WASM guest path, relative to the press checkout |
| `shim_cxxflags`, `shim_ldflags` | Legacy flags for Rust/native shims |
| `shim_lang` | `rust`, `wasm-aot`, or `wasm-frontend` |
| `threadsafe` | `none`, `serialized`, or `free` |
| `frontend` | Build-time command; placeholders `{lib}`, `{sandbox}`, `{output}`, `{language}`, `{root}` |
| `frontend_tool` | Shell command that checks the frontend tool |
| `frontend_version` | Command that prints the frontend version for cache keys |
| `frontend_imports` | `module.name=runtime_symbol` bindings |
| `capabilities` | Legacy; accepted and ignored |

## Current registry

| Key(s) | Name | Manager | Install template | `threadsafe` |
|--------|------|---------|------------------|--------------|
| `python` (`py`, `py3`) | Python | pip | `pip3 install --target {sandbox} {lib}` | `free` |
| `python-binary` | Python (binary wheel) | pip | `pip3 install --target {sandbox} --only-binary :all: {lib}` | `free` |
| `python-wheel` | Python (wheel) | pip | `pip3 install --target {sandbox} --only-binary pygame {lib}` | `free` |
| `javascript` (`js`, `node`, `nodejs`) | JavaScript | npm | `npm install --prefix {sandbox} {lib}` | `free` |
| `typescript` | TypeScript | npm | `npm install --prefix {sandbox} --save-dev {lib}` | `free` |
| `rust` | Rust | cargo | sandboxed `cargo add` | `free` |
| `go` | Go | go | sandboxed `go get` | `free` |
| `ruby` (`rb`, `ruby3`, `mri`) | Ruby | gem | `gem install --install-dir {sandbox} --no-document {lib}` | `none` |
| `lua` (`lua5`, `lua54`) | Lua | luarocks | `luarocks --tree {sandbox} install {lib}` | `free` |
| `java` (`jvm`) | Java | jvm | none | `free` |
| `kotlin` | Kotlin | kotlin | none | `free` |
| `c` | C | none | none | `free` |
| `cpp` | C++ | none | none | `free` |
| `csharp` | C# | dotnet | none | `free` |
| `php` | PHP | composer | none | `free` |
| `swift` | Swift | swift | none | `free` |
| `wasm-aot` (`wasmaot`) | WebAssembly (AOT) | none | none | `free` |

All keys above except `wasm-aot` use `shim_lang = "wasm-frontend"` with a `frontend` command that invokes `press_wasm_frontend <language> {lib} {sandbox} {output}`. `wasm-aot` uses `shim_lang = "wasm-aot"` with `shim_src = "src/backends/wasm-aot/bootstrap.wasm"`.

## How libraries are installed

`rho build` prepares one canonical environment per language (aliases share the canonical environment, e.g. `py` uses `python`). For each entry:

1. If the manifest already records the library with the same install signature (custom command or install template), it is reused.
2. A custom command from `steal()` runs first with `{lib}` and `{sandbox}` replaced, working directory set to the language sandbox.
3. For a language with `shim_lang = "wasm-frontend"`, `rho build` logs `recorded ... (wasm-frontend; no backend install needed)` and does not run the backend install template.
4. Otherwise, if the language has an `install` template, the template runs in the sandbox and is recorded in the manifest.
5. If no install path exists, it logs that the library was recorded and must be installed manually into the sandbox.

Toolchain checks run before the build UI. For `wasm-frontend` languages the backend `tool` is skipped and `frontend_tool` is checked instead.

## Validate at parse

- `shim_lang` must be `rust`, `wasm-aot`, or `wasm-frontend`.
- `threadsafe` must be `serialized`, `free`, or `none`.

Both are enforced by `parse_registry_toml`.
