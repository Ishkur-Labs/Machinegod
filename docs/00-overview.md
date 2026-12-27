# 00 — Overview

## Purpose

Machinegod is a compiled programming language for AI agents to write. It is for command-line tools
and back-end services first, and then for systems-level work that talks to hardware (ADR-0003, which
sets that order, and ADR-0008, which adds hardware).

**The rule that shapes the rest:** a wrong program should fail to compile, and the error should say
how to fix it.

The project has two priorities, in this order (ADR-0002, accuracy before tokens):

1. **Accuracy.** Agents get the code right more often.
2. **Tokens.** A finished, correct change costs fewer tokens in total. Tokens are the pieces of text
   that a model reads and writes, and that usage is counted in. The total covers the language guide,
   the code read, reasoning, the code written, errors, and retries.

The claim to prove is fewer *silent failures*: changes that compile and pass the visible tests but
are wrong. The [roadmap](roadmap.md) tests that claim at two points. Gate A, at the end of M5, tests
the prototype. Gate B, part of M13 in the backlog, tests the finished language.

## Goals

1. On the project's benchmark, agents writing Machinegod solve at least as many tasks as in the best
   of Python, TypeScript, Go, and Rust, with fewer silent failures and no more tokens (Gate B).
2. Ordinary code can't read freed memory, write out of bounds, or race on shared data. Only an unsafe
   module or a C library can, and each unsafe module is listed and approved by a person
   ([low-level spec](specs/low-level.md)).
3. Memory is managed without a garbage collector and without ownership marks in ordinary code
   ([memory spec](specs/memory.md)).
4. Every function's signature states its inputs, output, errors, and side effects, and the compiler
   checks all four.
5. One program, `mgod`, provides the type checker, formatter, linter, complexity analysis, dependency
   rules, tests, fuzzing, static application security testing (SAST), language server, Model Context
   Protocol (MCP) server, package manager, and build system.
6. `mgod build` produces a native executable that needs nothing else installed.
7. The language guide fits in 3,000 tokens. Low-level features have a guide of their own.
8. A driver for a described device needs no unsafe code, and its tests run without the hardware.

## Non-goals

- A garbage collector (ADR-0007), or reference counts that the programmer can't see (ADR-0013, one
  owner per value).
- `unsafe` blocks inside ordinary code, null, exceptions, inheritance, function overloading, macros,
  global variables that change, wildcard imports, and reflection (ADR-0027, no features that hide
  what code does).
- Output for the Java virtual machine or WebAssembly before Gate B (ADR-0005, native executables
  first).
- Calling a C library from ordinary code. It runs in its own process, or an unsafe module calls it
  (ADR-0010).
- A short, symbol-heavy syntax (ADR-0002, and ADR-0004, which makes the language look like Rust).
- User-defined traits, contracts, and parallel code in the prototype (ADR-0023, the prototype's
  limits).
- Low-level code in the prototype. The prototype only reserves the words (ADR-0008).
- Rewriting the compiler in Machinegod before version 1.0 (ADR-0025, the compiler stays in Rust).

## Budgets

M1.2 records the computer that the time and memory budgets are measured on. ADR-0029 says how the
guide's tokens are counted, and ADR-0030 counts the agent skill's in the same way. The benchmark kit
counts the tokens for each task.

| Budget | Target |
| :- | :- |
| `mgod guide` | At most 3,000 tokens |
| The agent skill, which sends agents to the guide | At most 500 tokens |
| `mgod check` after one edit, 50,000-line project | Under 200 ms |
| Solve rate at Gate A | Within 5 points of the best other language |
| Tokens per solved task at Gate A | At most 1.25 times the best other language |
| Tokens per solved task at Gate B | No more than the best other language |
| Native programs, against the same job in Rust (memory trial, M6) | At most 2 times the time and the peak memory |

## Assumptions

Revisit these if any turns out to be wrong.

- Familiar syntax lets models use what they already know about Rust.
- Silent failures are common enough in existing languages to leave room for improvement. M0 tests
  this.
- Results from Claude carry over to other models. Only Claude is tested before Gate B.
- The planned memory method performs in a real compiler as it did in hand-written C. The memory trial
  tests this.

## Scope estimate

S is one or two roadmap tasks, M is three to six, L is seven to 15, and XL is more than that.

| Area | Size | Why |
| :- | :- | :- |
| Parser, formatter, and diagnostics | M | Forgiving input needs careful recovery |
| Types and effects | L | The heart of the accuracy claim |
| Interpreter and prototype library | M | Speed doesn't matter yet |
| Lint, complexity, layer, and first SAST rules | M | Each rule must never be wrong |
| Lookup, edit, and MCP server | S | Built on the checker's data |
| Memory analysis | L | Each step can be added separately |
| Native back end for three systems | XL | Machine code, executable formats, and signing |
| Hardware on Linux | L | Descriptions, the importer, fakes, and unsafe modules |
| Programs with no operating system | L | Another processor family, startup code, direct memory access, and interrupts |
| Full standard library and services | XL | No direct use of existing libraries |
| Package manager and language server | L | Two separate tools |

## Top risks and mitigations

| Risk | Mitigation |
| :- | :- |
| Models have never seen Machinegod, so they start behind | Familiar syntax, a short guide taught by example, an agent skill that points to it, and Gate A before the large investments |
| Agents write Rust out of habit | Accept what is harmless and explain the rest ([syntax spec](specs/syntax.md), "Rust habits") |
| Strict rules cause more retries than they prevent bugs | Test the rules at Gate A, and drop those that don't pay off |
| The memory method is slow in practice | Trial before the back end. Optimized reference counting can replace it without changing any program. |
| No libraries | A large standard library first, then C libraries in their own process or behind an unsafe module |
| Unsafe modules spread | They need a listed reason and a person's approval, and `mgod audit` will count them |
| A driver passes its tests and fails on the device | Check fakes against recorded traffic from real hardware |
| Tuning to the benchmark | Keep at least a third of the tasks unseen until M5.3 |
| A clean security scan gives false confidence | Types block common holes first. Never describe a scan as proof. |
| The scope is large | Nothing after M5 is planned in detail until Gate A passes |
