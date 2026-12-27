# Machinegod: guide for agents

Machinegod is a compiled programming language for AI agents to write. The rule that shapes the rest: a
wrong program should fail to compile, and the error should say how to fix it.

## Status

As of December 26, 2026, only the plan exists. There is no compiler, no crate, and no `mgod` command,
and no roadmap task is ticked. The first tasks that nothing blocks are M0.1 (check the benchmark kit),
which needs the owner, and M1.1 (create the Cargo workspace).

## Read before working

Read the documents for the area you are about to touch, and no more than that.

| Area | Read first |
| :- | :- |
| Any task | Its entry in [the roadmap](docs/roadmap.md) |
| Goals, budgets, and what is out of scope | [Overview](docs/00-overview.md) |
| A new crate, or a dependency between crates | [Architecture](docs/01-architecture.md) |
| Any code from outside this repository | [Dependency policy](docs/02-dependency-policy.md) |
| CI, a system, or a processor | [Platforms](docs/03-platforms.md) |
| Tests, checks, or the benchmark | [Quality](docs/04-quality.md) |
| Why something is the way it is | [Decision log](docs/decisions.md) |
| Syntax or meaning of the language | [Language](docs/specs/language.md) |
| Side effects, and replacing them in tests | [Effects](docs/specs/effects.md) |
| Ownership, copies, or memory limits | [Memory](docs/specs/memory.md) |
| `mgod-diag`, or any error message | [Diagnostics](docs/specs/diagnostics.md) |
| `mgod-syntax`, or a Rust habit | [Syntax](docs/specs/syntax.md) |
| `mgod-fmt` | [Formatter](docs/specs/fmt.md) |
| `mgod-types` | [Types](docs/specs/types.md) and [effects](docs/specs/effects.md) |
| `mgod-stdlib` | [Standard library](docs/specs/stdlib.md) |
| `mgod-interp` | [Interpreter](docs/specs/interp.md) |
| `mgod-rules`, or `mgod.toml` | [Rules](docs/specs/rules.md) |
| `mgod-testing` | [Testing](docs/specs/testing.md) |
| `mgod-engine` | [Engine](docs/specs/engine.md) |
| `mgod-mcp` | [MCP](docs/specs/mcp.md) |
| `mgod-cli`, the guide, or the agent skill | [Command line](docs/specs/cli.md) |
| Hardware, unsafe modules, or C libraries | [Low-level code](docs/specs/low-level.md) |
| Packages and builds | [Packages](docs/specs/package.md) |

## Definition of done

A task is done when all of these are true:

1. Every `Accept` line in the task is met.
2. Every command in its `Verify` line ran in this session and gave the expected result.
3. `cargo xtask ci` passes. Until M1.2 builds it, the three commands in M1.1's `Verify` line pass
   instead, from M1.1 on.
4. The documents that the change affects are updated, as "Documentation" in
   [`CONTRIBUTING.md`](CONTRIBUTING.md) lists.
5. The task is ticked, and "Status" above and the status line in [`README.md`](README.md) match the
   roadmap.

If a check needs something that the session doesn't have, leave the task unticked and add a
`⏳ needs …` line that names the check.

## Limits for agents

- Only the owner starts benchmark runs (ADR-0016, runs use only the owner's subscription).
- Never commit hidden tests, held-back tasks, solutions to benchmark tasks, or run transcripts. This
  repository is public.
- Never read a held-back task.
- Don't copy code, crates, or decisions from Lunite (ADR-0001, a separate language).
- Don't install or run SSPUR (ADR-0017).
