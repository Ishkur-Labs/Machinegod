# Subsystem: `testing`

`mgod-testing` runs the `test` and `fuzz` blocks that sit beside the code in a Machinegod program. It
isn't about the compiler's own tests, which [the quality document](../04-quality.md) covers. M3.6 builds
`test` blocks, and M3.7 builds `fuzz` blocks.

## Why tests are part of the language

An agent writes more tests when they need no setup, and a test beside the code is found when the code
changes. Because effects are typed (ADR-0014), a test can replace the clock or the files without a
library. The cost is two more words in the language, `test` and `fuzz`.

## `test` blocks

```rust
test "total of nothing is zero" {
  assert total([]) == 0
}
```

- A test can replace any effect after `with` ([effects spec](effects.md)).
- `mgod check` runs only the tests that a change affects and that have no side effects.
- `mgod verify` runs all of them, and fails if no test runs a changed line.
- `.unwrap()` and `.expect()` are allowed in tests.

## `fuzz` blocks

```rust
fuzz "never stops the program"(line: String) { parse_line(line) }
```

Fuzzing runs code with many generated inputs to find one that breaks it. The inputs come from the types
of the parameters. A failure is shrunk to the smallest input that still fails, and saved as a `test`
beside the code.

- `mgod verify` runs each `fuzz` block for a short time.
- `mgod fuzz` runs them for longer.

M3.7 chooses both times and records them here.

## Invariants

1. A test gives the same result alone, in any order, and beside the others.
2. A saved failure fails again until the code is fixed.
3. `mgod check` never skips a test that a change affects.

## Tests

- Invariant 1: M3.6 runs a set of tests in several orders.
- Invariant 2: M3.7 plants a bug, and checks that it is found, shrunk, and saved.
- Invariant 3: M3.6 changes each function in a test program and compares the tests that ran with the
  calls that lead to it.
