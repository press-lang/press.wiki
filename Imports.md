# Imports

Form:

```
import(module)
```

`module` is a name made of letters, digits, `_`, `-`, `/` or `.`. The parser resolves it relative to the current directory as `<module>.pressl`:

- `import(utils)` reads `utils.pressl` in the project root
- `import(std/math)` reads `std/math.pressl`

The module file must exist. A missing file is an error (`module '...' not found at ...`). Circular imports are detected with a stack of canonical paths and produce `circular import detected: ...`.

`import` returns `null`.

## Compiled path

The compiled path (`compile_import`) reads the module file, groups it into logical lines, and processes only `def` forms:

- `def(name, params)(body)` defines an untagged function in the current module
- `def(name(params)@tag)(body)` defines a tagged function
- The older `def (name(params))(body)` and `def (name(params)@tag)(body)` forms are accepted
- `def(@tag)` is accepted and ignored here
- Non-`def` lines in the imported file are skipped

The imported functions are declared and compiled into the importing module, so calls in the importing file can use them.

## Interpreter path

The interpreter reads the imported module, parses definitions into an imported environment, and evaluates top-level non-definition expressions in that temporary environment. It then merges:

- functions (existing names in the importer win)
- tags
- tagged functions (existing names in the importer win)

Variables created in the imported file are not merged into the importer.

## Imports vs steals

`import` is for Press modules. It does not install or load libraries from other languages. Use [steal](Steal-and-Use) for that.
