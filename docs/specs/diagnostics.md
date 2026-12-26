# Subsystem: `diagnostics`

`mgod-diag` holds everything about an error message: its code, its position, its text, its JSON form,
and its fixes. Every other crate reports mistakes through it. A message names the cause and the fix,
so an agent can correct a mistake in one step. ADR-0022 (one level of strictness) means there are no
warnings. M2.2 builds this crate.

## Why messages are short

An agent reads every message, and pays for it in tokens. In the project's measurements, one type error
took 1,002 tokens in Rust's JSON output and 44 in the format below. A short message must still hold the
answer, so each one says what was wanted, what was found, and what would work.

## Text form

Text is the default:

```text
E204 inv.total:2 `*` wants Int, Int; got String, Int
  items.map(|i| i.sku * i.cents).sum()
  Int fields on Item: qty, cents
```

The first line holds the code, the function, the line inside that function, and the problem. The next
lines show the source and what would help.

## JSON form

`--json` prints the same facts for other programs, one JSON object for each error. M2.2 chooses the
field names and records them here.

## Rules for messages

- Report the cause, not its knock-on effects.
- Name the function as well as the line.
- Put the answer in the error: ``String has no `parse_int`; use to_int(self) -> Int?``.
- Codes never change meaning. A code that is no longer used is never given to another error.
- Never write a message to fit a benchmark task.

## Numbered fixes

When exactly one fix is possible, the error offers it with a number, and `mgod fix 1` applies it
(M4.2). When more than one is possible, the message lists the choices and offers no number.

## Invariants

1. Every error has a code, and each code has one meaning for good.
2. The text and JSON forms of an error hold the same facts.
3. One mistake gives one error.
4. A numbered fix always produces a program without that error.

## Tests

- Invariant 1: M2.2 keeps a list of every code with its meaning, and a test refuses a missing or
  repeated one.
- Invariant 2: M2.2 prints each test error both ways and compares them.
- Invariant 3: M2.4 plants one mistake at a time in the test programs and counts the errors.
- Invariant 4: M3.2 and M4.2 apply every offered fix and check the result.
