# Subsystem: `fmt`

`mgod-fmt` prints a syntax tree in the standard form, the one accepted spelling of a program. `mgod
edit` and `mgod check` run it on every file they touch, so formatting never causes a retry. ADR-0004
(looks like Rust) accepts harmless variations, and this crate is what removes them. M2.5 builds it.

## Why there is one form and no settings

Settings would let two projects spell the same program differently, and models would see both. With one
form, a reader always finds the same shape, and a comparison between two versions shows only real
changes. The cost is that nobody can choose a style.

## The standard form

- Two spaces for each level, as in [the language example](language.md).
- The standard spelling of every Rust habit that needs no type information. `mgod-engine` applies the
  others after type checking ([syntax spec](syntax.md), "Rewrites that need types").
- Comments stay beside the code they describe.

M2.5 settles line length, blank lines, and how long lists wrap, and records each choice here.

## Invariants

1. Formatting twice gives the same bytes as formatting once.
2. Formatting never changes what a program does.
3. Formatting never loses a comment.
4. The result is the same on every platform.

## Tests

M2.5 tests all four. It formats every test program and many generated ones, parses the result, and
compares the trees, the comments, and the bytes. From M1.5, continuous integration (CI) runs those
tests on three systems.

After Gate B, the formatter is the first part of the compiler to be ported to Machinegod, as a test
of self-hosting (ADR-0025, the compiler stays in Rust until then).
