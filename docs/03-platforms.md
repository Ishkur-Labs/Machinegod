# 03 — Platforms

This document lists where `mgod` runs, and what the programs it builds will run on.

## Where `mgod` runs

| Order | System | How it is checked |
| :- | :- | :- |
| 1 | Linux on x86-64 | On the development computer, and in continuous integration (CI) from M1.5 |
| 2 | macOS | In CI, from M1.5 |
| 3 | Windows | In CI, from M1.5 |

M1.5 records the exact system versions and processors that CI uses. Building `mgod` needs the Rust
version that `rust-toolchain.toml` pins, from M1.1, and nothing else.

## What `mgod build` will target

Native executables come after Gate A, so all of these are in the
[roadmap's backlog](roadmap.md#backlog-each-needs-a-trigger-or-a-decision). ADR-0018 (our own native
back end) sets the order.

| Order | Target | Milestone |
| :- | :- | :- |
| 1 | Linux on x86-64 | M7 |
| 2 | AArch64, the 64-bit Arm processors that macOS and most Linux boards need | M7 |
| 3 | macOS and Windows | M7 |
| 4 | Raspberry Pi 4, running Linux | M9 |
| 5 | Raspberry Pi Pico 2, on its RISC-V cores, with no operating system | M14 |

ADR-0012 explains the choice of boards. Nobody needs to buy one before M9.

## What each platform needs

- **macOS:** executables must be signed before they run on AArch64, so the back end will have to sign
  them.
- **Raspberry Pi 4:** the pin registers that Linux offers on their own, without the rest of memory. If
  no trustworthy register file exists for its chip, a person checks the few device descriptions that
  M9 writes by hand from the data sheet.
- **Raspberry Pi Pico 2:** startup code, interrupts, and direct memory access (DMA), which lets a
  device read and write memory by itself. The importer's test file will be `RP2350.svd` from the
  `pico-sdk` repository. It is data under a BSD license, so keep the notice with any copy.

## Invariants on every platform

1. `cargo xtask ci` passes with the same commands and flags (M1.5).
2. The same seed gives the same test inputs (M1.3).
3. The same source gives the same standard form, byte for byte (M2.5).
4. The same program and input give the same output and the same errors (M2.7).

From M1.5, CI runs the tests for these on all three systems.
