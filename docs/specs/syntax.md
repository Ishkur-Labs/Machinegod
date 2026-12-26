# Subsystem: `syntax`

`mgod-syntax` turns source text into a syntax tree. It accepts harmless variations in spelling,
including habits from Rust, and refuses the rest with a message that names the alternative (ADR-0004,
looks like Rust). M2.3 builds the lexer, M2.4 the parser, and M2.9 the Rust habits.

## Why the parser is forgiving

Forbidding one harmless spacing habit cut correct answers from 24.2% to 4.6% in one study, which
ADR-0004 cites. A retry over spelling costs tokens and teaches nothing. So the parser accepts a
variation when its meaning is certain, and `mgod-fmt` saves it in the standard form. When the meaning
could differ, the parser refuses and explains. The cost is a larger parser that needs careful recovery
after a mistake.

## Lexer

The lexer splits text into tokens: names, numbers, strings, and symbols. It will accept any bytes. A
file that isn't valid UTF-8, or that holds a character with no meaning, gives an error with its
position.

## Parser

The parser builds the tree and keeps going after a mistake, so one run can report every separate
mistake. It keeps comments and the position of each token.

## Limits

Source text can be hostile, so the parser needs a limit on file size, on nesting depth, and on the
number of errors it reports. M2.3 sets the first, and M2.4 the others. Both record the values here.

## Rust habits

### Accepted, and saved in the standard form

| An agent writes | Saved as |
| :- | :- |
| `&x`, `x.clone()`, `Box::new(x)` | `x` |
| `items.iter().map(f).collect()`, when the result is a list | `items.map(f)` |
| `Vec<T>`, `Option<T>`, `&str`, `i64`, `f64` | `[T]`, `T?`, `String`, `Int`, `Float` |
| `println!("{x}")`, `format!("{x}")` | `print(f"{x}")`, `f"{x}"` |
| `Set::from(x)`, and `and` for `&&` | `Set.from(x)`, and `&&` |
| `#[derive(...)]`, and lifetimes such as `'a` | Removed |
| A stray `;` | Removed, once M2.1 says where a `;` is stray |

### Refused, with a message that names the alternative

| An agent writes | The message points to |
| :- | :- |
| `&mut x` as an argument | Returning the new value |
| `.unwrap()`, `.expect()` | `?`, `let ... else`, or `match`. Both are allowed in tests. |
| `items.sort()` | `items.sorted()`, which returns a new list |
| `i32`, `usize`, `x as T` | `Int`, or a conversion that can report failure. Fixed sizes belong in low-level code. |
| `Rc`, `RefCell`, `Mutex` | Passing and returning values. These types aren't available. |
| `unsafe { ... }` | A described device, a separate process, or an unsafe module ([low-level spec](low-level.md)) |

### Rewrites that need types

The parser can't tell whether `.collect()` produces a list, or whether a name such as `Vec` was
defined by the program itself. For those, it marks the spelling in the tree. After type checking,
`mgod-types` reports the rewrite, and `mgod-engine` applies it. When the type rules the rewrite out,
the result is an error that names the alternative.

## Invariants

1. No input makes the lexer or parser crash or hang.
2. One mistake gives one error.
3. Every accepted habit has the same meaning as its standard form.
4. Input over a limit is refused with an error that names the limit.

## Tests

- Invariant 1: M2.3 and M2.4 fuzz the lexer and the parser with `mgod-testkit`.
- Invariant 2: M2.4 plants one mistake at a time in the test programs.
- Invariant 3: M2.9 runs each accepted row both ways and compares the results.
- Invariant 4: M2.3 and M2.4 test the first value over each limit.
