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

## Invariants

1. A command that fails never exits with zero.
2. Every example in the guide runs.
3. The guide stays under its size.
4. `--json` output holds nothing but JSON.

## Tests

- Invariants 1 and 4: M2.8 runs the built program with real arguments, both right and wrong.
- Invariants 2 and 3: M4.4 runs each example and checks the size.
