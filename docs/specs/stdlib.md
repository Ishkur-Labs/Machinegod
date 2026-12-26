# Subsystem: `stdlib`

`mgod-stdlib` holds the standard library: the signatures that the checker reads and the code that the
interpreter runs. Its names are the ones that models expect. There are no packages to install yet, so
it must cover command-line tools and services on its own (ADR-0003, command-line tools and services
first). M3.3, M3.4, M3.5, and M4.5 build the prototype's part of it.

## Why the library is large

On an invented language, problems that needed a large library went worst, in a study that ADR-0004
cites. An agent that can't find a function writes its own, and that code may be wrong. A large library
with familiar names prevents both. The cost is a lot of code to write and test, because ADR-0024 rules
out third-party packages. As much of it as possible is written in Machinegod (ADR-0025).

## Contents

| Part | What it holds | Task |
| :- | :- | :- |
| Text and numbers | `String`, `Int`, `Float`, and conversions that can report failure | M3.3 |
| Collections | `[T]`, `Map`, `Set`, `Queue`, and `Table` with `Id` | M3.3 |
| The outside world | Console, files, environment variables, clock, and random numbers, each with a replacement for tests | M3.4 |
| Data | JSON that follows RFC 8259 strictly, dates, and request types | M3.5 |
| Passwords and tokens | Password hashing, and secure random tokens | M4.5 |
| Large shared data | `Shared<T>` ([memory spec](memory.md)) | M6, in the backlog |
| Services | Network, HTTP server, database access, and running programs | M8, in the backlog |

## Types that prevent security holes

Scanners miss most problems, so types come first. A scan never counts as proof.

| Hole | What the library will do | Task |
| :- | :- | :- |
| SQL injection | Queries accept only `sql"... {x}"`, which sends `x` separately from the query | M8 |
| Command injection | `process` takes a program and a list of arguments, with no shell | M8 |
| Script injection | `html"... {x}"` escapes `x` | M8 |
| Leaked secrets | `Secret` values can't be printed, logged, or returned as JSON | M4.5 |
| Unprotected pages | A route must say `public` or name its access check | M8 |

## Invariants

1. Every public function has documentation with an example that a test runs.
2. No function has a side effect that its signature leaves out.
3. JSON that breaks RFC 8259 is refused with its position.
4. A `Secret` never appears in output.

## Tests

- Invariant 1: M3.3 adds the check, and later tasks keep it passing.
- Invariant 2: M3.4 checks it, with [the effect check](effects.md).
- Invariant 3: M3.5 tests each rule of the standard, and input that breaks it.
- Invariant 4: M4.5 tries to print, log, and convert a `Secret`, and expects each to be refused.
