# Type Checker

Before LLVM codegen and before foreign calls are lowered, the compiler checks the whole program with an inferred type checker (`src/types.rs`).

## How it works

- The language has no type annotations.
- Types are inferred with unification variables.
- Types: number, string, boolean, null, array, object, and `any`.
- `any` acts as a wildcard: it unifies with every type without fixing the other side.
- Foreign-call results are typed `any`.
- If two branches of `if` or `try` have incompatible types, the merged type becomes `any` instead of an error.

## Checks

The checker rejects:

- Unknown variables
- Arithmetic, comparison, and unary minus on non-number operands
- `arr` argument that is not a number
- `len` argument that is not an array, object, or string
- `get`/`set` on a non-collection
- Non-number key for `get`/`set` on an array
- Non-string key for `get`/`set` on an object
- Storing a value of the wrong element type into a known array
- Bit builtin arguments that are not numbers
- Wrong argument count to a user function
- `if`/`loop` conditions that are not number or boolean
- `update` that changes the type of an existing variable
- A `spawn` target with arity other than 1
- Function body type mismatch with an explicit `return` value

Allowed:

- Calling a user function with the right arity; parameters and the return type are unified across the body, call sites and returns.
- `get` on an array returns the array's element type.
- `len` on an unconstrained variable leaves the variable free so one helper can accept multiple collection kinds.
- `try` binds `err` as a string in the handler.
- Unknown call names are not rejected here; they are handled by foreign-name resolution or codegen.

## Scope

The checker checks each function once with its parameters and return type, then checks top-level body statements. It does not run in the REPL interpreter; the REPL evaluates dynamically.

## Order in the build

Program analysis runs:

1. Parse and collect definitions and top-level expressions
2. Fold top-level `let` statements
3. Build the module steal/use scope and rewrite bare foreign calls
4. Run the type checker
5. Infer parameter/return representations (numeric `f64` ABI vs boxed ABI)
6. Validate `pressUI` `run()` calls

Then codegen runs.
