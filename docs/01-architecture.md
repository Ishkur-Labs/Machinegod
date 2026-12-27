# 01 — Architecture

Machinegod is one program, `mgod`, built from small Rust crates. Every tool in it reads the same
parsed and typed data (ADR-0015, every tool in one program). This document says what each crate does,
which may use which, and how a program moves through them.

## Principles

1. **One source of truth about a program.** The parser and the type checker run once, and the
   formatter, linter, tests, and lookup all use their results.
2. **Signatures are complete.** A signature states inputs, output, errors, and side effects. A change
   inside a function therefore never forces its callers to be checked again.
3. **Report the cause.** One mistake gives one error, and the error says how to fix it.
4. **No third-party code** (ADR-0024). [The dependency policy](02-dependency-policy.md) says what may
   be an exception.
5. **Dependencies run one way.** A crate uses only the crates that its row in the table below lists.

## Pipeline

A program moves through these stages:

1. **Forgiving parser** (`mgod-syntax`): reads source text, accepts harmless variations, and builds a
   syntax tree.
2. **Standard form** (`mgod-fmt`): prints the tree in the one accepted spelling.
3. **Types and effects** (`mgod-types`): resolves names, and checks types and side effects.
4. **Memory analysis:** decides when each value is borrowed, moved, reused, or freed. The memory
   trial (M6, in the backlog) adds it. The prototype's interpreter doesn't need it.
5. **Running the program:** the interpreter (`mgod-interp`) runs tests and the prototype. A native
   back end joins it in M7, also in the backlog.

Some rewrites to the standard form need types. For example, `items.iter().map(f).collect()` becomes
`items.map(f)` only when the result is a list. Those run after stage 3: `mgod-types` reports the
rewrite, and `mgod-engine` applies it.

## Crates and layers

M1.1 creates these crates, and M1.7 adds the check that keeps each one to its row.

| Crate | Job | May use |
| :- | :- | :- |
| `mgod-diag` | Error codes, source positions, and text and JSON output | — |
| `mgod-syntax` | Lexer, parser, and syntax tree | `mgod-diag` |
| `mgod-fmt` | The standard form | `mgod-syntax` |
| `mgod-types` | Names, types, and effects | `mgod-syntax`, `mgod-diag` |
| `mgod-stdlib` | Signatures and code of the standard library | `mgod-types` |
| `mgod-interp` | Runs checked programs | `mgod-types`, `mgod-stdlib` |
| `mgod-rules` | Lint, complexity, layers, and security rules | `mgod-types`, `mgod-diag` |
| `mgod-testing` | `test` and `fuzz` blocks | `mgod-interp` |
| `mgod-engine` | Look, edit, fix, check, and verify | All of the above |
| `mgod-mcp` | The Model Context Protocol (MCP) server | `mgod-engine` |
| `mgod-cli` | The `mgod` program | `mgod-engine`, `mgod-mcp` |
| `mgod-testkit` | The project's own test tools | — |
| `xtask` | The project's own checks, run as `cargo xtask` | — |

- Any crate may use `mgod-testkit` in its tests, as a dev-dependency.
- A first-party package, such as `cargobay-codec`, needs a row in the register in
  [the dependency policy](02-dependency-policy.md) that names the crates that use it.

## Source layout

M1.1 creates this layout, apart from `skills/`, which M4.9 adds:

```text
Cargo.toml            the workspace, its lints, and the versions it shares
rust-toolchain.toml   the pinned Rust version
crates/<name>/        one folder for each mgod- crate
xtask/                the project's own checks
tests/programs/       Machinegod programs that several crates test with
skills/machinegod/    the agent skill that mgod carries
docs/                 these documents
```

## Main control flow

`mgod check` on a project will take these steps:

1. `mgod-cli` reads the arguments and calls `mgod-engine`.
2. `mgod-engine` finds the project file, `mgod.toml`, and the source files that changed.
3. `mgod-syntax` parses each changed file, and `mgod-fmt` prints it in the standard form.
4. `mgod-types` checks each changed definition. It checks a caller again only when a signature
   changed.
5. `mgod-testing` runs the tests that the change affects and that have no side effects.
6. `mgod-diag` prints the errors as text, or as JSON with `--json`.

`mgod verify` will do the same for the whole project, and then run every rule, every test, and a short
round of fuzzing. [The engine spec](specs/engine.md) gives the details.

## Threading model

The compiler uses one thread, and no async runtime. The prototype runs a program on one thread too,
and answers one request at a time (ADR-0023, the prototype's limits). Parallel requests come with
services (M8, in the backlog).

## Configuration

Each Machinegod project has one configuration file, `mgod.toml`. It holds the layers, the effects that
each layer may use, and the list of unsafe modules. [The rules spec](specs/rules.md) and
[the low-level spec](specs/low-level.md) describe its sections. Types, effects, and memory safety have
no setting that turns them off.
