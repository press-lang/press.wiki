# Limitations

These are deliberate decisions in the current source.

## Platforms

- Supported CI targets: Linux x86-64/aarch64, macOS, Windows (x86-64). Fedora and Arch containers are also tested.
- On Windows, `rho build` works. The plugin host and native host bridge use standard pipes, not Unix sockets. `spawn()` uses `CreateThread`. Simple registry commands run directly (an argv-style split); lines with POSIX shell syntax fall back to `cmd /C`.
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

- Compiled `set(obj, key, value)` replaces an existing key or adds a new key. The entry table grows by doubling its capacity.
- `len(string)` returns the byte length in compiled code and in the interpreter.

## Threads

- `spawn` targets that reach a foreign call are allowed only for `threadsafe` classes `serialized` and `free`; `none` is rejected at compile time.
- In the current registry only `ruby` is `none`; the rest are `free`.
- The target function may take any number of arguments (`spawn(f, a, b, ...)`); `join(handle)` waits and returns the target's return value.
- The interpreter runs `spawn` inline and `join` returns the value `spawn` produced; only actual thread overlap is missing.

## Interpreter scope

`presslang` evaluates the expression subset. It runs the static type checker on each input before evaluation. Foreign calls go through the host bridge (`python3`, `node`, `ruby`, ...) and load the stolen library in its own runtime; scripted `print(...)@lang` writes to stdout.

## Unsupported syntax

- `update x = 1` without parentheses is rejected; use `update(x = 1)`.
- `steal( lib ) @ language` is rejected; put `@ language` inside the parentheses.
- Trailing `//` comments are not syntax; only lines starting with `#` are comments.
- `gc()` and `tidy()` are both builtins.
