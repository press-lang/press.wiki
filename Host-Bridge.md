# Host Bridge (removed)

The native-package host bridge is removed. `rho build` no longer starts a
Python, Node, Ruby, Lua, PHP, Go, Java, .NET or any other language process,
and produced binaries do not link bridge support objects.

Every stolen library goes through the single WASM lane:

1. A language frontend compiles the installed package to a real `.wasm` module
   at build time (`press_wasm_frontend`).
2. `src/wasm_lower.rs` validates and lowers the module to LLVM IR.
3. The lowered object is linked into the native Press binary.

Native files (a Python C extension, Node addon, Ruby extension, JNI library,
and so on) must be compiled to WASM from source by the frontend. A package
with native files and no source path is a build error that names the native
file; there is no fallback to a host process. A `bridge` list in `rho.list` is
read-only and ignored with a warning.

See [WASM Lane](WASM-Lane) and [Guest ABI](Guest-ABI).
