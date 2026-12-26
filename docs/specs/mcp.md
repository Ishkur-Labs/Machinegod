# Subsystem: `mcp`

`mgod-mcp` lets an agent use Machinegod's tools through the Model Context Protocol (MCP), a standard way
for agents to call tools. It offers three tools and adds no behavior of its own (ADR-0020, lookup and
MCP built in). M4.3 builds it, and `mgod mcp` starts it over standard input and output.

## Why only three tools

An agent's session carries the description of every tool, used or not, so each tool costs tokens every
time. Three tools cover the work: finding things, changing things, and running things. The cost is that
each tool takes more kinds of request.

## Tools

| Tool | What it does |
| :- | :- |
| `look` | The three forms of lookup in [the engine spec](engine.md) |
| `edit` | Replaces one definition or applies a numbered fix, and returns the check results |
| `run` | Runs the program or its tests |

M4.3 writes each tool's inputs, results, and description here. Agents without MCP get the same results
from the command line.

## Limits

Messages come from outside the program, so M4.3 sets a limit on the size and the nesting depth of a
message and records both here. `look` and `edit` will read and write files only inside the project's
folder. `run` can do whatever the program's effects allow, because it runs the program.

## Invariants

1. No message makes the server crash or hang.
2. Every result matches the command line's.
3. No `look` or `edit` request reads or writes a file outside the project's folder.
4. Only protocol messages go to standard output.

## Tests

M4.3 tests all four. It fuzzes the message reader, compares each tool with the command line, and sends
paths that try to leave the folder, such as `../`. The task also connects Claude Code to the server and
uses each tool once.
