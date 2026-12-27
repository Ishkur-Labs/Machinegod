# Subsystem: `cli`

`mgod-cli` is the `mgod` program: the one command that people and agents run (ADR-0015, every tool in
one program). It reads arguments, calls `mgod-engine`, and prints results. M2.8 builds `run` and
`check`, and later tasks add the other commands.

## Why there is one command

An agent that must find, install, and learn separate tools spends tokens before it writes any code. One
program with short commands is quicker to learn, and the guide can cover all of it. The cost is that
the program must be released as one piece.

## Commands

| Command | Result | Task |
| :- | :- | :- |
| `mgod run` | Runs the program | M2.8 |
| `mgod check` | A quick check, for use while editing | M2.8, then M3.6 |
| `mgod test` | Runs the tests | M3.6 |
| `mgod fuzz` | Runs longer fuzzing | M3.7 |
| `mgod verify` | Every check, for use when finished | M3.11 |
| `mgod look` | Finds modules, functions, and types | M4.1 |
| `mgod edit`, `mgod fix` | Replaces one definition, or applies a numbered fix | M4.2 |
| `mgod mcp` | The Model Context Protocol (MCP) server | M4.3 |
| `mgod guide` | The whole language, taught through examples | M4.4 |
| `mgod skill` | The agent skill, printed or installed in a project | M4.9 |
| `mgod build` | A native executable | M7, in the backlog |
| `mgod device`, `mgod audit` | Hardware descriptions, and a list of unsafe modules | M9, in the backlog |
| `mgod add` | Adds a package | M10, in the backlog |
| `mgod lsp` | The language server for editors | M11, in the backlog |

[The engine spec](engine.md) says what `look`, `edit`, `fix`, `check`, and `verify` do.

## Output

- Text by default, and JSON with `--json` ([diagnostics spec](diagnostics.md)).
- A program's own output goes to standard output, and errors go to standard error.
- The exit code is zero only when the command succeeded. M2.8 chooses the other codes and records them
  here.

## The guide

`mgod guide` prints the whole language as a set of worked examples, in at most 3,000 tokens. ADR-0029
says how the tokens are counted. Low-level features will have a guide of their own. No example may match
a benchmark task.

## The agent skill

An agent skill is a short file of instructions that a coding agent loads when a task matches the skill's
description. Machinegod's will send the agent to `mgod guide` instead of teaching the language itself, so
the lesson always matches the installed `mgod` (ADR-0030, a skill that points to the guide). M4.9 builds
it from this draft, and then replaces the draft with a link to the file:

```text
---
name: machinegod
description: "Write, check, and fix programs in the Machinegod language. Use for any task with a .mgod file, an mgod.toml project, or the mgod command."
license: Apache-2.0
---

Machinegod looks like Rust, but it has no references, lifetimes, or ownership marks. Don't write it
from memory.

1. Run `mgod guide` before you write any code.
2. Use `mgod look` to find types and functions instead of reading whole files.
3. Use `mgod edit` to replace a definition. It also checks the result.
4. Run `mgod verify` before you finish.

If the `look` and `edit` tools are connected, use them in place of those two commands. If `mgod` isn't
installed, say so and stop.
```

The file will be `skills/machinegod/SKILL.md`, and `mgod` will carry a copy of it:

- `mgod skill` prints the skill.
- `mgod skill install` writes it to `.claude/skills/machinegod/` for Claude Code and to
  `.agents/skills/machinegod/` for most other agents, both in the project's folder. Running it again
  after an update replaces the old copies. M4.9 chooses what it does outside a project, and records that
  here.

The skill takes at most 500 tokens, counted as the guide's are. It follows the
[Agent Skills format](https://agentskills.io/specification), which sets these rules:

- The name has 1 to 64 characters: lowercase letters, digits, and single hyphens, with no hyphen at
  either end. It matches the name of the skill's folder.
- The description has 1 to 1,024 characters, and says what the skill does and when to use it.
- `SKILL.md` stays under 500 lines, which the format recommends and M4.9 enforces.

## Invariants

1. A command that fails never exits with zero.
2. Every example in the guide runs.
3. The guide stays under its size.
4. `--json` output holds nothing but JSON.
5. The skill that `mgod` prints, the copies that it installs, and the file in this repository are
   identical.
6. Every command that the skill names exists.
7. The skill follows the format's rules and stays under its size.

## Tests

- Invariants 1 and 4: M2.8 runs the built program with real arguments, both right and wrong.
- Invariants 2 and 3: M4.4 runs each example and checks the size.
- Invariants 5 to 7: M4.9 compares the copies, checks that the built program has each named command,
  and checks the format's rules and the size.
