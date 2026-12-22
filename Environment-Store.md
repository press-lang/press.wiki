# Environment Store

Dependencies live in one global store, not in project directories.

## Root

1. `PRESS_RHO_HOME` when set and non-empty
2. otherwise `$HOME/.rho`
3. otherwise `.rho`

The path is made absolute against the current directory.

## Layout

```
<root>/
  <language>/                  language sandbox
    .rho-environment.json      installation manifest
    .install.lock              OS file lock held during installs
    .lock/                     temporary manifest update lock directory
    toolchain/                 optional backend runtime installed without root
                               (binaries under usr/bin and libraries under usr/lib;
                               .ready records the installed package list)
  shims/                       cached compiled shim and runtime objects
  runtime/<language>/<version>/   cached pinned runtimes
  plugins/<tag>/<version>/     installed plugins
  agents.json                  agent scan index
  permissions.toml             agent permissions
```

Names starting with `.`, `shims`, `runtime` and `plugins` are not language environment names, so store listings ignore them.

## Manifest

Each language directory has `.rho-environment.json`:

```json
{
  "language": "python",
  "libraries": {
    "requests": { "library": "requests", "command": null }
  }
}
```

- `is_installed(language, library, command)` returns true when the library is recorded with the same install command. The command is the install signature: a changed install template does not reuse an old install.
- `mark_installed` records a successful installation atomically with a temporary file and rename, while holding the language lock.
- Installed libraries are listed in the environment manager UI.

## Locks

- `lock_installs(language)` takes an exclusive OS file lock on `.install.lock`. A crashed process releases it automatically. `rho build` holds it across check, install and record so concurrent builds do not install the same package twice.
- Manifest updates use a directory lock `.lock` with a 30-second stale timeout and a 600-attempt retry loop.

## Environment management

- `environments()` lists every managed language directory with its name, path, recorded libraries, and total byte size.
- `clear_language(name)` removes one language directory and everything in it.
- `clear_all()` removes every managed language directory. It keeps `shims/`, `plugins/`, `runtime/`, and hidden directories.
- `shims_dir()` is `<root>/shims`.
- `plugins_dir()` is `<root>/plugins`.
- `runtime_dir(language, version)` is `<root>/runtime/<language>/<version>`.
- `has_runtime(language, version)` checks whether a pinned runtime is present.

## Sandbox toolchains

When a project uses a host bridge and a backend tool is missing, `rho build` can install the language's `pkg_apt` packages into `<root>/<language>/toolchain/` without root (`apt-cache`, `apt-get download`, `dpkg-deb -x`). On later builds the sandbox toolchain is added to `PATH`, `LD_LIBRARY_PATH` (and `RUBYLIB` for Ruby, `JAVA_HOME` when a JDK is present) before toolchain checks and bridge host processes run. A `.ready` file stores the package list that was installed.

## Aliases

Language aliases share one canonical environment. For example, `python`, `py` and `py3` all map to the `python` directory. `canonical_environments` merges aliases before installing.

## Baked path

The store path used at build time is baked into compiled shims/bridges, so a produced binary finds its libraries without `PRESS_RHO_HOME` exported. Setting `PRESS_RHO_HOME` at run time overrides the baked path.
