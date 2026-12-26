# Subsystem: `effects`

An effect is something a function does besides returning a value, such as reading a file or calling
the network. Every function lists its effects after `uses`, and the compiler checks the list through
every call (ADR-0014, typed effects). M3.2 builds the check, in `mgod-types`. M3.4 builds the first
effects that touch the outside world, and their replacements for tests.

## Why effects are in the signature

A hidden side effect is a common way for a change to be wrong while its tests pass. When the
signature lists the effects, a reader or a rule can see them without reading the body, and a test can
replace them. The cost is that a new effect deep in a program changes the signature of each function
above it. The compiler will offer a numbered fix for that.

## The effects

The set and the syntax may still change.

| Effect | Allows | Built in |
| :- | :- | :- |
| `console`, `env` | The screen, and environment variables | M3.4 |
| `process` | Running programs | M8, in the backlog |
| `files.read`, `files.write` | Files. `files` means both. | M3.4 |
| `net.connect`, `net.listen` | Network calls out and in | M8, in the backlog |
| `clock`, `random` | Time and randomness | M3.4 |
| `device`, `device.dangerous` | Hardware ([low-level spec](low-level.md)) | M9, in the backlog |

`device` won't include `device.dangerous`, so a function that can write a dangerous field always says
so.

```rust
fn save(todo: Todo) -> Result<(), SaveError> uses files.write, clock {
```

## Rules

- A function without `uses` can't have side effects.
- Effects are checked through every call. A missing one is an error with a numbered fix.
- A function passed as a value carries its effects, so `items.map(f)` uses whatever `f` uses.
- Errors stay in `Result` and are not effects.
- A project can limit which effects each layer uses ([rules spec](rules.md)).

## Replacing effects in tests

A test can replace any effect:

```rust
test "stamps the date" with clock.fixed("2026-12-25"), files.memory() {
```

`clock.fixed` returns the same time on every call, and `files.memory` keeps files in memory. M3.4
will give each of its effects a replacement.

## Invariants

1. A program that checks has no side effect that its caller's signature leaves out.
2. Every effect has a replacement for tests.
3. A test that replaces all of its effects touches nothing outside the program.

## Tests

- Invariant 1: M3.2 removes each effect from the signatures of a test program, one at a time, and
  expects the exact error and fix.
- Invariants 2 and 3: M3.4 runs one test for each effect with its replacement, and checks that the
  real file, screen, or clock wasn't used.
