# Limitations

These are deliberate decisions in the current source.

## Platforms

- Supported CI targets: Linux x86-64/aarch64, macOS, Windows (x86-64). Fedora and Arch containers are also tested.
- On Windows, the compiler, `rho help`, parsing, type checking and portable tests run. `rho build` is not ported yet: the plugin host, native host bridge and `spawn()` use Unix interfaces. `spawn()` is a compile error on Windows; bridge/plugin paths return error values.
- macOS uses `ld64.lld` and the SDK.

## 32-bit targets

- `PRESS_TARGET=i686-unknown-linux-gnu` makes the 64-bit compiler emit and link a 32-bit Linux executable.
- Needs the i686 Rust target plus `gcc-multilib`/`libc6-dev-i386` or a sysroot via `PRESS_SYSROOT`.
- A `press_val` is a NaN-boxed `u64`; 32-bit pointers fit in the 48-bit payload.
- Other 32-bit targets are not tested. Building the compiler for a 32-bit host needs a 32-bit LLVM 21.

## Memory

- Automatic reference counting with cycle collection; no tracing GC.
- `gc()` and `tidy()` are builtins; there are no ARC flags.
- No aliasing: array, object and string values are copied deeply at bindings, updates, calls, returns and stores.
- `free()` in compiled code is a release; using the value after `free` is a use-after-free.

## Objects

- Compiled `set(obj, key, value)` only replaces an existing key; it cannot add a new key. The interpreter can add new keys.
- `len(string)` in compiled code returns `0.0`; the interpreter returns byte length.

## Threads

- `spawn` targets that reach a foreign call are allowed only for `threadsafe` classes `serialized` and `free`; `none` is rejected at compile time.
- In the current registry only `ruby` is `none`; the rest are `free`.
- The target function must take exactly one argument; its return value is discarded.
- The interpreter runs `spawn` inline and `join` is a no-op.

## Interpreter scope

`presslang` evaluates the expression subset. It does not load foreign libraries: resolved foreign calls and explicit `@language` calls (non-tagged) evaluate to `null`. It does not run the static type checker.

## Unsupported syntax

- `update x = 1` without parentheses is rejected; use `update(x = 1)`.
- `steal( lib ) @ language` is rejected; put `@ language` inside the parentheses.
- Trailing `//` comments are not syntax; only lines starting with `#` are comments.
- `gc()` and `tidy()` are both builtins.
