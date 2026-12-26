# Subsystem: `rules`

`mgod-rules` checks finished code for problems that types don't catch: lint rules, complexity limits,
layers, and security rules. `mgod verify` runs it. A rule is an error or it doesn't exist (ADR-0022, no
warnings). M3.8 builds the layers, M3.9 the complexity limits and the first five lint rules, and M3.10
the first security rules.

## Why these rules wait for `verify`

An unused variable halfway through an edit isn't a mistake. If `mgod check` refused it, the agent would
spend a retry on code that it was about to use. So `check` reports only what is certainly wrong, and
`verify` holds the finished code to every rule. The trade is that an agent can see a rule's error late.

## Strictness

- Types, effects, and memory safety can't be switched off.
- Other rules allow a written exception, such as `allow complexity: "generated table"`. `mgod verify`
  lists every one.
- A lint rule ships only if it is never wrong on the project's test programs and names its fix.

## Complexity

Agents and people both lose track of long, deeply nested functions.

| Limit | Starting value |
| :- | :- |
| Cognitive complexity per function, a score that grows with branches and nesting | 15 |
| Nesting depth | 4 |
| Function length | 60 lines |
| Slow patterns, such as searching a list inside a loop | An error that suggests `Set` or `Map` |

M5.5 measures whether these limits help.

## Layers

The project file, `mgod.toml`, says which part of a program may import which, and which effects each
part may use directly. Circular imports are always an error.

```toml
[layers]                      # who may import whom
api     = ["service"]
service = ["store", "model"]
store   = ["model"]
model   = []

[effects]                     # what each layer may use directly
api     = ["net.listen"]
service = ["clock"]
store   = ["files"]
model   = []
```

## Security rules

Static application security testing (SAST) reads code for known kinds of security problem without
running it. Types block the most common holes first ([standard library spec](stdlib.md)), because
scanners miss most problems: they flagged about 4 to 6% of the programs that failed a security test, in
a study that ADR-0001 cites.

The rules will look for:

- unchecked outside input used as a path or an address
- secrets written in code
- weak cryptography
- network calls with no time limit
- packages with known problems

M3.10 builds the rules that the prototype's library makes possible, and M12, in the backlog, the rest.
M12 also adds output in the Static Analysis Results Interchange Format (SARIF), which GitHub code
scanning reads.

Never describe a clean scan as proof that a program is secure.

## Invariants

1. No rule reports a problem in a correct test program.
2. Every rule names its fix.
3. `mgod verify` lists every exception that a program allows.
4. A program that breaks a layer or an effect limit doesn't pass `mgod verify`.

## Tests

- Invariants 1 and 2: M3.9 and M3.10 run every rule on every test program, and on a wrong program for
  each rule.
- Invariant 3: M3.11 checks the list.
- Invariant 4: M3.8 tests each kind of import and effect that the example above forbids, and a hostile
  `mgod.toml`.
