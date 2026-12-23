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
| `builtin_check` | Shell template (`{lib}` replaced); exit 0 means the library is built in, so package installation is skipped |
| `tool` | Shell command that checks the backend toolchain |
| `pkg_apt`, `pkg_dnf`, `pkg_zypper`, `pkg_pacman` | Package names for the host package manager |
| `backend` | Legacy marker; informational |
| `import_t` | Legacy import snippet template |
| `shim` | Shim file name, e.g. `libpress_shim_python.so`; the getter symbol is derived from it |
| `shim_src` | Static WASM guest path, relative to the press checkout (only `wasm-aot`) |
| `shim_cxxflags`, `shim_ldflags` | Legacy flags; informational |
| `shim_lang` | Legacy (`wasm-aot` only); the WASM lane is the single build path |
| `threadsafe` | `none`, `serialized`, or `free` |
| `frontend` | Build-time command; placeholders `{lib}`, `{sandbox}`, `{output}`, `{language}`, `{root}` |
| `frontend_tool` | Shell command that checks the frontend tool |
| `frontend_version` | Command that prints the frontend version for cache keys |
| `frontend_imports` | Legacy import bindings; accepted and ignored |
| `runtime` | Guest runtime asset name needed in the store (`$STORE/runtime/<language>/<version>/`) |
| `wasm_target` | WASM target the frontend emits, e.g. `wasm32-wasip1` |
| `imports` | Guest ABI import modules required by the module (`press`, `wasi_snapshot_preview1`) |
| `capabilities` | Legacy; accepted and ignored |

## Current registry

| Key(s) | Name | Manager | Install template | `threadsafe` |
|--------|------|---------|------------------|--------------|
| `python` (`py`, `py3`) | Python | pip | `pip3 install --target {sandbox} {lib}` | `free` |
| `python-binary` | Python (binary wheel) | pip | `pip3 install --target {sandbox} --only-binary :all: {lib}` | `free` |
| `python-wheel` | Python (wheel) | pip | `pip3 install --target {sandbox} --only-binary pygame {lib}` | `free` |
| `javascript` (`js`, `node`, `nodejs`) | JavaScript | npm | `npm install --prefix {sandbox} {lib}` | `free` |
| `typescript` | TypeScript | npm | `npm install --prefix {sandbox} --save-dev {lib}` | `free` |
| `rust` | Rust | cargo | sandboxed `cargo add` and `cargo fetch` | `free` |
| `go` | Go | go | sandboxed `go get` | `free` |
| `ruby` (`rb`, `ruby3`, `mri`) | Ruby | gem | `gem install --install-dir {sandbox} --no-document {lib}` | `none` |
| `lua` (`lua5`, `lua54`) | Lua | luarocks | `luarocks --tree {sandbox} install {lib}` | `free` |
| `java` (`jvm`) | Java | jvm | download `group/artifact/version` jar from Maven Central into `jars/` | `free` |
| `kotlin` | Kotlin | kotlin | download `group/artifact/version` jar from Maven Central into `jars/` | `free` |
| `c` | C | apt | resolve apt dependencies, `apt-get download`, extract with `dpkg-deb -x` into sandbox | `free` |
| `cpp` | C++ | apt | resolve apt dependencies, `apt-get download`, extract with `dpkg-deb -x` into sandbox | `free` |
| `csharp` | C# | dotnet | `dotnet new console` and `dotnet add package {lib}` | `free` |
| `php` | PHP | composer | `composer init` and `composer require {lib}` | `free` |
| `swift` | Swift | swift | shallow `git clone https://{lib}` into `pkgs/{lib}` | `free` |
| `wasm-aot` (`wasmaot`) | WebAssembly (AOT) | none | none | `free` |

All keys above except `wasm-aot` declare a real `frontend` command that invokes `press_wasm_frontend <language> {lib} {sandbox} {output}`, plus `runtime`, `wasm_target` and `imports`. `wasm-aot` uses `shim_lang = "wasm-aot"` with `shim_src = "src/backends/wasm-aot/bootstrap.wasm"`. There is no host bridge and no per-language native shim crate.

## How libraries are installed

`rho build` prepares one canonical environment per language (aliases share the canonical environment, e.g. `py` uses `python`). For each entry:

1. If the manifest already records the library with the same install signature (custom command or install template), it is reused.
2. A custom command from `steal()` runs first with `{lib}` and `{sandbox}` replaced, working directory set to the language sandbox.
3. If `builtin_check` exits 0, the install step is skipped and the log says the library is built in.
4. If the language has an `install` template, the template runs in the sandbox at build time so the language's own package manager installs the library, and the result is recorded in the manifest. The installed files are then compiled to a WASM guest by the `frontend` command; no language runtime is started at run time.
5. If no install path exists, it logs that the library was recorded and must be installed manually into the sandbox.

Toolchain checks run before the build UI. For a WASM-frontend language the build-time requirement is `frontend_tool`; the produced binary never starts a language runtime. Native packages and frontend toolchains are installed at build time when missing (into `<store>/<language>/toolchain/` without root on Debian/Ubuntu when apt/dpkg is available, otherwise through the host package manager after confirmation).

## Validate at parse

- `shim_lang`, when present, must be `rust`, `wasm-aot`, or `wasm-frontend` (legacy spelling; the lane is chosen by the `frontend` command).
- `threadsafe` must be `serialized`, `free`, or `none`.

Both are enforced by `parse_registry_toml`.
