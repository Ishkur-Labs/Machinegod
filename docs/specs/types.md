# Subsystem: `types`

`mgod-types` resolves names, infers types, and checks types and effects. It is where most wrong
programs are caught (ADR-0007, strict by default). M2.6 builds records, enums, generics, and methods,
M3.1 the checks for missing values, results, and complete matches, and M3.2 the
[effects](effects.md).

## Why types carry the most weight

About 94% of the compile errors in model-written TypeScript were type errors, in a study that ADR-0007
cites. A strict type checker turns a silent failure into a message that the agent can act on. The cost
is that the checker must be exact: a wrong refusal blocks a correct program.

## What it will check

- **Records and enums.** A record lists its fields: `type Item = { sku: String, qty: Int }`. An `enum`
  lists its cases.
- **Generics.** A type or function can take a type, as `Result<T, E>` does.
- **Methods.** They live in `impl` blocks. There are no traits in the prototype (ADR-0023).
- **Built-in behavior.** Every data type can be compared, sorted, printed, and turned into JSON.
- **Inference.** Signatures state every type, and the checker works out the types inside a function.
- **Missing values.** `T?` must be unpacked before use.
- **Results.** Ignoring a `Result` is an error (ADR-0021, errors as values).
- **Matches.** A `match` covers every case.
- **Conversions.** None happen on their own.

## Checking one change

A signature is complete, so a change inside a function affects only that function. The checker will
keep its results for each definition, and check a caller again only when a signature that it uses
changes. The budget for `mgod check` depends on this (M4.8).

## Results for other crates

The checker gives other crates a typed tree: each name with its definition, each expression with its
type, and each call with its effects. `mgod-rules`, `mgod-interp`, and `mgod-engine` read it.

## Invariants

1. A program that checks never fails at run time because of a type.
2. A change inside a function never causes another function to be checked again.
3. Checking the same program twice gives the same errors in the same order.

## Tests

- Invariant 1: M2.7 runs every program that checks, and fuzzing generates more.
- Invariant 2: M4.8 counts the definitions that one edit checks again.
- Invariant 3: M2.6 checks each test program twice and compares the output.
- M2.6 also keeps a wrong version of the language example for each check, with its exact error.
