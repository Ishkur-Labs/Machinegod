# Subsystem: `interp`

`mgod-interp` runs checked programs directly, without producing machine code. It runs tests, and it
runs the prototype's programs (ADR-0023, the prototype's limits). M2.7 builds it.

## Why an interpreter comes first

Gate A asks whether agents write better code in this language, not whether that code is fast. An
interpreter answers that with far less work than a native back end (ADR-0006, a prototype first). It
stays useful later, because comparing its results with native code finds bugs in both. The cost is
speed: its programs run slowly.

## How it will run a program

- It reads the typed tree from `mgod-types`, so it never sees a program that didn't check.
- It behaves as if every value were copied when it is passed. A function therefore can't change its
  caller's value.
- Each effect goes through one interface, so a test can replace it ([effects spec](effects.md)).

## How a program stops

A program that breaks a rule while it runs stops with an error that names the function and the line:

- overflow of an `Int`
- reading past the end of a list
- recursion that is too deep

These errors use the same form as compile errors ([diagnostics spec](diagnostics.md)). M2.7 chooses
the recursion limit and records it here.

## Invariants

1. No program makes the interpreter itself crash.
2. The same program and input give the same output.
3. A program that breaks a rule while it runs stops with an error, and never goes on with a wrong
   value.

## Tests

- Invariant 1: M2.7 runs generated programs that check, with `mgod-testkit`.
- Invariant 2: M2.7 runs every test program twice and compares the output. From M1.5, continuous
  integration (CI) does so on three systems.
- Invariant 3: M2.7 has a test for each way to stop, with its exact error.
- From M7, every test program will also run as native code, and both results must match.
