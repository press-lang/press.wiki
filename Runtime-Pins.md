# Runtime Pins

A project can pin a language runtime in `rho.list`:

```json
{
  "runtimes": {
    "python": {
      "version": "3.12.7",
      "url": "https://example.invalid/python.tar.gz",
      "sha256": "abc..."
    }
  }
}
```

Pins are cached under `$HOME/.rho/runtime/<language>/<version>/` (or `$PRESS_RHO_HOME`).

## Build behavior

`ensure_project_runtimes` runs on every build after scanning and `rho.list` rewrite:

1. For each listed pin:
   - If the version directory exists in the cache, the build logs `using cached runtime ...` and continues.
   - If missing: in a terminal, asks `[Y/n]` to install from the URL and verify the SHA-256; in a non-terminal build, fails with the exact install command.
   - On install, stores the runtime in the cache and writes the pin if the user has not written one.
2. If no pin exists for a `wasm-frontend` language:
   - In a terminal or when `PRESS_RUNTIME_MANIFEST` is set, looks up the newest upstream release and offers it. Non-terminal builds with no manifest skip this step so CI does not wait on the network.
   - If the newest version is already cached, it writes the pin and continues.
   - If not cached and the build is non-terminal, it fails with the install command.
   - If the user confirms in a terminal, it installs, writes the pin, and records it in `list.runtimes`.

## Looking up the newest release

`press::runtime::latest_runtime(language)`:

- If `PRESS_RUNTIME_MANIFEST` points to a JSON file, reads pins from it. The file maps language to a pin, a pin array, or a `pins` object.
- Otherwise uses a built-in catalog (`src/runtime.rs` `builtin_catalog`): Python 3.12.7, Ruby 2.7.0, Lua 5.4.7, QuickJS 2024-01-13, TeaVM 0.10.0 (Java/Kotlin). These are not the archives embedded in the guest, which are pinned in `press/docs/RUNTIME-DIGESTS.md`.

## Embedded runtime digests

The embedded guest runtimes (QuickJS 2024-01-13, Lua 5.4.7, mruby 3.3.0,
CPython 3.13.11 and PHP 8.2.6) and the vendored TeaVM 0.10.0 jar manifest are
pinned by version and SHA-256 in `press/docs/RUNTIME-DIGESTS.md`;
`tests/runtime_digest_test.rs` fails if an archive or manifest changes without
a pin update.

| Language | Version | URL |
|----------|---------|-----|
| `python`, `python-binary`, `python-wheel` | 3.12.7 | indygreg python-build-standalone wasm32-wasi tarball |
| `ruby` | 2.7.0 | `ruby.wasm` |
| `lua` | 5.4.7 | `lua-5.4.7.tar.gz` |
| `javascript`, `typescript` | 2024-01-13 | QuickJS 2024-01-13 |
| `php` | 8.2.6 | PHP 8.2.6 embed build for wasm32-wasi |
| `java`, `kotlin` | 0.10.0 | TeaVM 0.10.0 (vendored jars) |
| `go` | host >= 1.24 | Go wasip1 reactor built at build time |
| `swift` | SDK 6.1 | SwiftWasm `wasm32-unknown-wasi` SDK at build time |
| `csharp` | host .NET 10.0.116 | .NET WASI/Mono built at build time |

Pins from a manifest use version comparison to choose the newest.

## Checksums

A pin may carry a `sha256`. If empty, install resolves it from the upstream URL with `.sha256` or `.sha256sum` appended (local source first, then `curl`). The downloaded file is verified against the checksum before installation.

## Install command

`press::runtime::install_command(store, language, pin)` produces the command printed to the user when a runtime is missing and the build cannot ask. It downloads and unpacks into the cache directory.

## Cache key interaction

A pinned runtime version joins the shim cache key. Changing the pin causes the shim object to rebuild.
