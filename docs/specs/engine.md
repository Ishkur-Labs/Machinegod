# Subsystem: `engine`

`mgod-engine` joins the other crates into the operations that agents use: look, edit, fix, check, and
verify. The command line and the Model Context Protocol (MCP) server both call it, so they always give
the same results (ADR-0020, lookup and MCP built in). M2.8 builds the first part of `check`, M3.11
builds `verify`, and M4.1 and M4.2 build the rest.

## Why lookup and editing are here

In a study that ADR-0020 cites, documentation search, type lookup, and compiler feedback raised the
share of solved tasks in an unfamiliar language from 45% to 82%. Reading whole files is the costly way
to learn an interface: signatures took about a fifth of the tokens in the project's own measurements.
The checker already holds this data, so lookup adds little code.

## Look

| Form | Result |
| :- | :- |
| `look inv` | A module's types and signatures, without bodies |
| `look inv.total` | One function, plus the signatures of whatever it calls |
| `look "String -> Int?"` | The functions that match a type, a name, or a phrase |

## Edit and fix

- `edit inv.total` replaces one definition by its name, formats it, and checks it. It returns the check
  results, so checking is never a step to remember.
- `fix 1` applies a numbered fix. A fix gets a number only when exactly one is possible.
- `edit` and `fix` also apply the rewrites that need types ([syntax spec](syntax.md)).

## Check and verify

| | `check` | `verify` |
| :- | :- | :- |
| When to use it | While editing | When the change is finished |
| What it runs | Types, effects, and the affected tests that have no side effects | Everything in `check`, plus lint, security rules, complexity, layers, all tests, and short fuzzing |

`check` formats the files it reads, so formatting never causes a retry. `verify` also lists every
written exception to a rule, and fails if no test runs a changed line.

## Speed

`check` has a budget: under 200 ms after one edit in a project of 50,000 lines
([overview](../00-overview.md), "Budgets"). To meet it, the engine keeps the results for each definition
and does again only what the edit affects. M4.8 tests the budget.

## Invariants

1. The command line and the MCP server give the same results for the same request.
2. `edit` changes one definition and nothing else, apart from formatting.
3. A failed `edit` or `fix` leaves the file as it was.
4. A program that passes `verify` also passes `check`.

## Tests

- Invariant 1: M4.3 sends each request both ways and compares the results.
- Invariants 2 and 3: M4.2 compares the files before and after each edit, including ones that fail.
- Invariant 4: M3.11 runs both on every test program.
