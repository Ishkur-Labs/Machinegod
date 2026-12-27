# 04 — Quality

[The testing rule](../.claude/rules/testing.md) says how tests are written and what they must never
do. This document lists the project's own test layers, tools, and checks, and the rules for its
benchmark.

## Test layers

| Layer | What it checks | Where it lives | From |
| :- | :- | :- | :- |
| Unit tests | One function or type | Beside the code | M1.1 |
| Integration tests | A crate through its public interface | Each crate's `tests/` | M1.1 |
| Generated inputs | A property that must hold for every input | Beside the code, with `mgod-testkit` | M1.3 |
| Fuzz tests | That hostile input never makes a parser crash or hang | `mgod-syntax` and `mgod-mcp` | M2.3 |
| Test programs | Whole Machinegod programs, with their exact output or errors | `tests/programs/` | M2.6 |
| Command tests | The built `mgod` program with real arguments | `mgod-cli`'s `tests/` | M2.8 |
| Benchmark | Whether agents write better code | Outside this repository | M0.1 |

From M7, the same test programs will run in the interpreter and as native code, and both results must
match.

## The project's own test tools

- **`mgod-testkit`** (M1.3) makes random inputs from a fixed seed, so a failure can be repeated. It
  also shrinks a failing input to a small one.
- **`cargo xtask ci`** (M1.2) runs every check with one command.

## Automated checks

`cargo xtask ci` will stop at the first failure. It gains its checks in this order:

| Check | What it refuses | Task |
| :- | :- | :- |
| Format | Code that `cargo fmt` would change | M1.2 |
| Lint | Any `clippy` or compiler warning | M1.2 |
| Tests | Any failing test | M1.2 |
| API documentation | A broken link or a missing doc comment | M1.2 |
| Third-party code | A package that isn't first party or an approved exception | M1.2 |
| Coverage | A line or region that no test runs (ADR-0028, coverage from Rust's own tools) | M1.4 |
| Roadmap and records | A broken task order, a missing trigger, or a task or record that doesn't exist | M1.4 |
| Crate layers | A crate that uses one its row in [the architecture](01-architecture.md) doesn't list | M1.7 |
| Check speed | An edit that makes `mgod check` do more work than it should | M4.8 |
| Guide | An example that doesn't run, or a guide over its size | M4.4 |
| Agent skill | A skill that breaks its format's rules, names a missing command, or is over its size | M4.9 |

## Continuous integration

From M1.5, GitHub Actions runs `cargo xtask ci` on Linux, macOS, and Windows for every change. From
M1.6, `main` takes a change only when all three pass. The workflow uses only actions from the
`actions` and `github` organizations, each pinned to a full commit hash.

## Benchmark

The benchmark measures whether agents do better in Machinegod than in Python, TypeScript, Go, and
Rust. Its test kit, `machinegod-bench`, gives an agent a task, runs hidden tests on the result, and
grades it.

- **The kit stays outside this repository,** in a folder beside it. Agents that are being tested must
  not see the hidden tests, and the kit uses third-party packages that this project doesn't allow.
- **Only the owner starts runs** (ADR-0016). They belong in a container or on a spare computer,
  because the agent can use any command during a run.
- **Never commit** hidden tests, held-back tasks, solutions to benchmark tasks, or run transcripts.
  This repository is public.
- **At least a third of the tasks are held back** from M0.4 on. They are written in a separate
  session, so agents that work on this project never see them.
- **Never fit the project to a task.** Don't write the guide, the agent skill, an error message, or a
  rule around a benchmark task. Use other examples.

The measures, in order of importance:

1. The solve rate: the share of tasks that pass every hidden test.
2. Silent failures, including failed security tests.
3. Tokens per solved task.
4. Turns: how many times the agent acts before it finishes.

## Review checklist

Before a task is ticked, check that:

- each `Accept` line in the task has a test, or a note that says who observed it
- each new error message names its cause and its fix
- each new rule or refusal was run on every program in `tests/programs/`, with no wrong result
- no example or message matches a benchmark task
- the spec says what the code does
