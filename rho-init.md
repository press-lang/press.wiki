# rho init

```
rho init
```

Create the starter project layout in the current directory.

## What it creates

- `pressSRC/` directory
- `pressSRC/main.pressl` with this starter program:

  ```
  steal( builtins @ python "true" )
  print("hello world")@python
  ```

- `rho.list` — an empty dependency record (`{"languages": {}, "runtimes": {}, "bridge": []}`)

On success it prints:

```
initialised press project in <dir>
  pressSRC/main.pressl
  rho.list
```

## Refusal

`rho init` refuses to run if any of these already exists:

- `pressSRC`
- `main.pressl`
- `rho.list`

It prints `Error: refusing to initialise: <path> already exists` and exits with status 1.
