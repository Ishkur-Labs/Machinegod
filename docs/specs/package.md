# Subsystem: `package`

This spec describes how a Machinegod project will use code from another one, and how builds stay
repeatable. Package management is part of `mgod` (ADR-0015, every tool in one program). It is M10 in the
roadmap's backlog, and it waits until a second Machinegod project needs code from the first.

## Why packages declare their effects

A package that starts reading files or calling the network after an update is a common kind of attack.
Effects are already in every signature (ADR-0014), so a package can declare them as a whole, and the
compiler can enforce that. The cost is that some updates stop and wait for a person.

## Packages

- A package declares its effects, and the compiler enforces them, except inside unsafe modules.
- An update that asks for more effects, or that adds or changes an unsafe module, stops until a person
  approves it.
- There are no install or build scripts.
- A lock file pins every package by its contents.
- Packages come from Git at first.

## Builds

- A build redoes only what changed.
- The same input gives the same output.

## Invariants

1. A package never uses an effect that it doesn't declare, outside its unsafe modules.
2. No package runs code while it is added or built.
3. A package whose contents don't match the lock file is refused.
4. Two builds of the same input give the same bytes.

## Tests

M10 adds a test for each invariant. They include a package that asks for a new effect in an update, and
one whose contents were changed after it was locked.
