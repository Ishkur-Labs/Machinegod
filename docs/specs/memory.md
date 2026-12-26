# Subsystem: `memory`

Outside unsafe modules, Machinegod has no pointers or references. Every value has one owner, and
ordinary code says nothing about memory (ADR-0013, one owner per value). There is no garbage collector
(ADR-0007). The memory trial, M6 in the backlog, builds the analysis. Until then, the prototype's
interpreter gives the same results without it.

## Why the compiler manages ownership

A garbage collector adds pauses and a runtime, which hardware work can't always accept. Rust avoids
one by asking the programmer to mark who owns each value, and models often get those marks wrong.
Machinegod keeps Rust's idea of one owner, but the compiler works out the rest. The trade is that a
large copy can hide in code that looks cheap, so `mgod verify` will have to report those.

## What the compiler will do

1. **One owner.** A function borrows what it is given, and can't keep or change it. Returning a value
   hands it over. Files and connections close when their owner ends.
2. **Last use.** A value is freed after its last use, or its memory is reused in place.
3. **Scratch space.** Values that can't outlive a request, a loop pass, or a test go in space that is
   cleared in one step. Each job can have a memory limit.
4. **One block.** A value that moves into longer-lived storage is copied out as one block.

Steps 2 to 4 change speed, never meaning. Step 1 is safe alone, so M6 builds it first and then adds the
others one at a time.

## Library types for other cases

- **`Shared<T>`** holds large data that many values read and nobody changes. It is the only counted
  type, and the programmer writes it on purpose. It comes with M6.
- **`Table<T>` with `Id<T>`** holds linked data such as graphs. An out-of-date id returns `None`. M3.3
  builds it.

## Hidden copies

The main danger is a large copy that nobody sees. From M6, `mgod verify` will report a copy inside a
loop, or a copy of a value with no size limit. The fix is `Shared`, or `.copy()` to say that the copy
is intended.

## What can still go wrong

| Risk | What happens |
| :- | :- |
| Use after free, double free, uninitialized data | Can't be written |
| Reading out of bounds | The program stops with an error |
| Two tasks changing the same data | Can't be written |
| Endless recursion, or no memory left | The program stops cleanly |
| A mistake in an unsafe module | Not covered. See [the low-level spec](low-level.md). |
| Bugs in the compiler or runtime | Still possible. Fuzz both, and compare interpreter and native results. |

## Invariants

1. Every test program gives the same result with each of steps 2 to 4 on and off.
2. No ordinary program reads freed or uninitialized memory.
3. A function never changes a value that its caller still holds.
4. A program that runs out of memory or recursion depth stops with an error, not a crash.

## Tests

- Invariants 1 and 2: M6 runs every test program with each step on and off, and compares the results.
- Invariant 3: M2.7 checks it in the interpreter, and M6 in native code.
- Invariant 4: M2.7 runs a program with endless recursion and expects the exact error. M6 adds the
  memory limit.
