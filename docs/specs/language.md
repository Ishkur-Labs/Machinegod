# Subsystem: `language`

This spec describes the Machinegod language as a programmer sees it: its design rules, its syntax,
and its basic types. It should read as Rust without ownership (ADR-0004). It keeps one level of
strictness (ADR-0022, no warnings), returns errors as values (ADR-0021), and leaves out features that
hide what code does (ADR-0027). M2.1 turns this draft into a full grammar, adjusted for what M0.3
learns from the pilot.

## Why it looks like Rust

Models write best in syntax they have seen. Rust also has the types and error handling that this
language needs. Its hardest part for models is ownership, the marks that say who may use or free a
value, so Machinegod leaves those out and lets the compiler do the work
([memory spec](memory.md)). The cost is that anything that looks like Rust must behave like Rust,
which rules out some shorter designs.

## Design rules

1. **Look familiar.** Use syntax that models already know.
2. **No false friends.** If something looks like a known feature, it behaves like it.
3. **Strict meaning, forgiving spelling.** Accept harmless variations and save them in one standard
   form. Never guess when the meaning could change.
4. **The signature tells the whole story.**
5. **Fail at compile time** wherever the compiler can know.
6. **Include the basics,** under the names models expect.
7. **New ideas must earn their place.** Only `uses` and `fuzz` are unusual in version 0.
8. **One level of strictness.** Something is an error, or it isn't reported.

## Example

```rust
type Item = { sku: String, qty: Int, cents: Int }

fn parse_line(line: String) -> Result<Item, String> {
  let parts = line.split(",")
  if parts.len() != 3 {
    return Err(f"expected 3 fields, got {parts.len()}")
  }
  let Some(qty) = parts[1].to_int() else {
    return Err(f"bad number in: {line}")
  }
  let Some(cents) = parts[2].to_int() else {
    return Err(f"bad number in: {line}")
  }
  Ok(Item { sku: parts[0], qty, cents })
}

fn total(items: [Item]) -> Int {
  items.map(|i| i.qty * i.cents).sum()
}

fn report(lines: [String]) -> Result<(), String> uses console {
  let items = lines.try_map(parse_line)?
  print(f"total: {total(items)}")
  Ok(())
}

test "total of nothing is zero" {
  assert total([]) == 0
}
```

M2.6 will check this program, and M2.7 will run it.

## Choices

| Area | Choice |
| :- | :- |
| Blocks | Braces. Indentation has no meaning, so a misplaced space can't change what code does. |
| Types | Required on function signatures, and inferred inside functions. There is no `any` type. |
| Behavior | Methods in `impl` blocks, with no traits yet (ADR-0023). Every data type can be compared, sorted, printed, and turned into JSON without extra code. |
| Missing values | `Int?`, with `Some` and `None` |
| Errors | `Result<T, E>` with `?`. Ignoring a `Result` is an error. |
| Alternatives | `enum` with `match`, and every case covered |
| Changing data | Fixed by default, and `let mut` to change. A function can't change its caller's value. |
| Numbers | `Int` is 64-bit and stops the program on overflow. `Float` is 64-bit. There are no automatic conversions. |
| Lists | `[T]`. Reading past the end stops the program. `get` returns `T?`. |
| Text | `String` is UTF-8. `f"total: {x}"` inserts values. Plain strings never do, so braces in JSON text are safe. |
| Files | The extension is `.mgod` |

Side effects have [a spec of their own](effects.md), and so do
[the Rust habits that the parser accepts](syntax.md).

## Reserved words

Version 0 has no low-level code, but it will reserve the words that code needs, so adding it later
breaks no program (ADR-0008). They include `device`, `interrupt`, `unsafe`, `extern`, `requires`, and
`ensures`. M2.1 sets the full list from [the low-level spec](low-level.md).

## Open questions

M2.1 settles these before the lexer is built:

1. **How does a list, map, or set change?** A function can't change its caller's value, and
   `items.sort()` is refused in favor of `items.sorted()`. The design doesn't yet say how to add or
   remove one item.
2. **Which loops exist?** The example uses `map`, but the design names no loop.
3. **Where does a program start,** and which effects may its first function use?
4. **What does a trailing `;` mean?** In Rust, `total;` at the end of a function discards the value.
   Dropping the `;` without a word would return the value instead, which breaks rule 3.
5. **What ends a statement?** The example uses line ends, so the grammar must say when an expression
   continues on the next line.
6. **How does a file name what it imports?** Wildcard and circular imports are ruled out, but the
   syntax isn't chosen.

## Invariants

1. Each construct has one standard spelling.
2. No construct that is spelled as in Rust means something else.
3. A program that checks never reads a missing value, ignores a `Result`, or leaves a case out of a
   `match`.
4. Changing the indentation of a program never changes its result.

## Tests

- Invariant 1: M2.5 formats every test program twice and compares the results.
- Invariant 2: M2.9 has a test for each row of the Rust habits, and a person reviews the grammar in
  M2.1.
- Invariant 3: M3.1 adds a refused program for each case.
- Invariant 4: M2.4 changes the indentation of every test program and compares the syntax trees.
