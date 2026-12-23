# Installation

## Release packages

The `build.yml` workflow runs on tag pushes. It builds `presslang` and `rho` on Linux and Windows and attaches these files to a GitHub Release (no macOS package is built):

- `presslang` and `rho` (Linux binaries)
- `presslang-windows-<arch>.zip`
- `presslang.deb` (Ubuntu/Debian)
- `presslang.rpm` (Fedora)
- `presslang.pkg.tar.zst` (Arch Linux)

Each Linux package installs `presslang` and `rho` into `/usr/bin`.

```bash
# Ubuntu/Debian
sudo apt install ./presslang.deb
# Fedora
sudo dnf install ./presslang.rpm
# Arch Linux
sudo pacman -U ./presslang.pkg.tar.zst
```

Other workflows (`build-compiler-rho.yml`) produce package artifacts for each distro with a version like `0.1.0+gitc82acee`. The Fedora and Arch jobs build against the distro shared `libLLVM` using the `llvm-force-dynamic` feature.

## Source install with `install.sh`

`install.sh` builds and installs `rho` and `presslang` from a source checkout. Supported platforms:

- Linux: x86_64, aarch64, i686
- macOS: x86_64, arm64 (source build only; not tested in CI)
- Windows x86_64 (Git Bash / MSYS2)

Steps:

1. Print the status of every dependency: `rustup`, LLVM 21, `lld`, a C linker, `git`, and `curl` or `wget`.
2. Install missing dependencies.
3. Build the two release binaries with the version from `Cargo.toml` plus the short commit.
4. Copy them into `$PREFIX/bin` (default `$HOME/.local/bin`).
5. Remove dependencies that the script installed and that did not exist before.

Usage:

```bash
./install.sh              # Linux / macOS
./install.sh --keep-deps  # keep installed dependencies
# Windows: run the same command from Git Bash
```

Environment variables:

- `PREFIX` — install prefix, default `$HOME/.local`
- `KEEP_DEPS=1` — same as `--keep-deps`
- `LLVM_SYS_211_PREFIX` — directory holding LLVM 21
- `PRESS_VERSION` — override the version string

Dependency removal compares package-manager packages against a snapshot taken before the first install. Temporary `rustup` toolchains, temporary Windows LLVM, and added apt.llvm.org repository files are also removed.

## Requirements for `rho build`

- LLVM 21 development files and `ld.lld` (or `LLVM_SYS_211_PREFIX`)
- No C toolchain is needed for compilation itself: press emits objects in-process, lowers WASM in-process, builds the Rust `press_rt` plugin host, and links with `ld.lld` directly
- Host toolchains for the languages a project steals: for example `python3`/pip, `npm`, `cargo`, `go`, `ruby`, `lua`, JDK for Java/Kotlin, and so on

If a host toolchain listed by a language's `tool` or `frontend_tool` is missing, `rho build` first tries to install the distro packages into the language sandbox (`$PRESS_RHO_HOME/<language>/toolchain`) without root when `apt-get`, `apt-cache` and `dpkg-deb` are available (Debian/Ubuntu). Otherwise it checks for a package manager (`apt`, `dnf`, `zypper`, `pacman`), asks before installing in a terminal, and prints the exact install command in a non-terminal run. Package names come from `pkg_<manager>` keys in `ecosystems/*.toml`. For WASM-frontend languages the build-time requirement is `frontend_tool`; the produced binary never starts a language runtime.

## Windows

On Windows the compiler, `rho help`, `rho build` parsing, and portable tests run. `rho build` is not supported yet on Windows because the plugin host and `spawn()` use Unix interfaces.
