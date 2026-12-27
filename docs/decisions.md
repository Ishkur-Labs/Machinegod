# Decision Log

This file records why Machinegod is built the way it is. Each entry is an architecture decision
record (ADR): one significant decision, what led to it, and what would change it. Records are
numbered in order and never renumbered. An accepted decision is never edited; a new record
supersedes it.

The project's owner accepted records 0001 to 0030 on December 26, 2026. Most were first decided on
December 25 or 26, 2026, before this log existed.

Several records cite published research. Most of those papers are preprints, and this project hasn't
reproduced any of their results.

## ADR-0001 — Build a new language, separate from Lunite

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** AI agents write code in languages that were designed for people. Some of their
  changes compile and pass the visible tests but are wrong. This project calls those *silent
  failures*. In one set of tests, 62 to 87% of working programs failed a security test
  ([Static Analysis Guidance for Secure LLM Code Generation](https://arxiv.org/pdf/2611.26312)).
  Choosing among Python, Java, Rust, and OCaml made little difference to how many problems agents
  solved
  ([The Best Programming Language for Tokenmaxxing](https://arxiv.org/html/2607.22807v1)). The
  owner also has Lunite, a scripting language that runs inside Rust applications, which has a
  different purpose. The owner confirmed the names on 2026-12-26 and reported that a trademark check
  came back clear for Machinegod, `mgod`, and `mgod-lang`.
- **Decision:** Build a new compiled language for AI agents to write, named Machinegod. The program
  is `mgod`, source files end in `.mgod`, and the compiler's crates start with `mgod-`. It shares no
  code, crates, or decisions with Lunite.
- **Consequences:**
  - Good: every rule of the language can serve one purpose, which is that a wrong program fails to
    compile.
  - Bad: models have never seen the language, and it starts with no libraries and no users.
  - Follow-up: M0 measures how often existing languages let silent failures through.
- **Alternatives considered:**
  - Extend Lunite: it is a scripting language for embedding, so its goals would pull against these.
  - Add checks to an existing language: this is the fallback if the prototype fails twice at Gate A
    (ADR-0006).
- **Revisit when:** the M0 gate finds that fewer than one in three silent failures is of a kind this
  design would stop.

## ADR-0002 — Put accuracy before tokens

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** A language for agents can aim for correct changes or for cheap ones. Models read and
  write text in tokens, pieces of a few characters each, and usage is counted in them. The full cost
  of a change includes the language guide, the code read, reasoning, the code written, errors, and
  retries. The two aims can conflict: a stricter rule prevents mistakes but may cause another retry.
  The language does change the cost. In the study that ADR-0001 cites, agents solved about as many
  problems in OCaml as in Python, but used 1.28 to 1.69 times the tokens.
- **Decision:** Accuracy comes first, and tokens second. When the two conflict, accuracy wins.
- **Consequences:**
  - Good: design arguments have a settled order, and the benchmark reports its measures in the same
    order.
  - Bad: the language may cost more tokens than another on some tasks. The budgets in
    [the overview](00-overview.md) limit by how much.
- **Alternatives considered:**
  - Tokens first, with a short, symbol-heavy syntax: in the project's measurements, it cut code
    tokens by about a third, but it looks like nothing that models have seen.
- **Revisit when:** a gate shows Machinegod within its accuracy budget but over its token budget.

## ADR-0003 — Serve command-line tools and back-end services first

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** A new language can't cover every use at once. Command-line tools and back-end services
  are common work for agents, and they need no user interface library.
- **Decision:** Design the language and its library for command-line tools and back-end services
  first, and for systems-level work after that (ADR-0008).
- **Consequences:**
  - Good: the first standard library covers text, collections, files, JSON, and dates.
  - Bad: graphical apps, web front ends, and games aren't served.
- **Alternatives considered:**
  - Systems-level work first: it needs native code and low-level features before anything can be
    measured.
- **Revisit when:** Gate B passes.

## ADR-0004 — Look like Rust, without ownership

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Models know the syntax they were trained on, so an unfamiliar one starts behind. On an
  invented language, examples in the prompt raised correctness by about 24 points
  ([Syntax Without Semantics](https://arxiv.org/html/2605.15607v1)). Forbidding one harmless spacing
  habit cut correct answers from 24.2% to 4.6%
  ([When Constraints Backfire](https://arxiv.org/pdf/2606.21619)). Rust's types and errors suit the
  goal, but 16.7% of the compile errors in model-written Rust were about ownership and lifetimes
  ([A Comprehensive Study of Errors in LLM-Generated Code](https://arxiv.org/pdf/2608.00661)).
  Ownership is Rust's system of marks that say which part of a program may use or free a value. The
  project also counted three programs with OpenAI's `o200k_base` tokenizer: 822 tokens in the draft
  syntax, 800 in Python, 940 in Rust, 1,021 in TypeScript, and 1,069 in Go. No compiler existed then,
  so the draft versions had never run.
- **Decision:** Models should recognize Machinegod as Rust without ownership. Harmless Rust habits
  are accepted and saved in one standard form. The rest are refused with a message that names the
  alternative.
- **Consequences:**
  - Good: agents can use what they already know, and the guide can stay short.
  - Bad: agents will write Rust features that Machinegod doesn't have, so the parser must handle
    them (M2.9).
  - Bad: anything that looks like Rust must behave like Rust, which limits the design.
- **Alternatives considered:**
  - A short, symbol-heavy syntax: see ADR-0002.
  - Python-like syntax: indentation would carry meaning, so a misplaced space could change what code
    does.
- **Revisit when:** the Gate A results show that most failures come from confusing Machinegod with
  Rust.

## ADR-0005 — Compile to native executables first

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Command-line tools and services are easiest to hand over as one file that needs
  nothing else installed. Hardware work needs machine code.
- **Decision:** `mgod build` will produce a native executable. Output for the Java virtual machine or
  WebAssembly waits until Gate B at the earliest.
- **Consequences:**
  - Good: a finished program runs on a computer that has no Machinegod tools.
  - Bad: each processor and operating system needs its own work in the back end (ADR-0018).
- **Alternatives considered:**
  - The Java virtual machine or WebAssembly first: users would have to install a runtime, and neither
    reaches hardware registers.
- **Revisit when:** Gate B passes.

## ADR-0006 — Prove the idea with a prototype before the real compiler

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** The native back end, the full library, and the hardware work are each large. Whether
  the language helps agents at all can be measured without them.
- **Decision:** Build a prototype first, and test it against other languages at Gate A, the end of
  M5. Nothing after M5 is planned in detail until Gate A passes. If the gate fails, go back to M5.2
  once. If it fails twice, stop building the language, and propose putting its tools on top of an
  existing one.
- **Consequences:**
  - Good: the largest investments wait for evidence.
  - Bad: the prototype can't show how fast compiled programs will be.
- **Alternatives considered:**
  - Build the real compiler at once: months of work would rest on an untested claim.
- **Revisit when:** Gate A has been evaluated.

## ADR-0007 — Be strict by default, with no garbage collector

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** The compiler can stop only the mistakes it can see. About 94% of the compile errors in
  model-written TypeScript were type errors
  ([Type-Constrained Code Generation with Language Models](https://arxiv.org/abs/2504.09246)), so
  strict types catch much of what models get wrong. A garbage collector, which finds and frees unused
  memory while a program runs, makes memory safe but adds pauses and a runtime. Hardware work can't
  always accept either. The owner allowed the exception for unsafe modules and C libraries on
  2026-12-26.
- **Decision:** The language is strict by default and has no garbage collector. Ordinary code is fully
  memory safe: it can't read freed memory, write out of bounds, or race on shared data. Only an
  unsafe module or a C library can break that guarantee (ADR-0009, ADR-0010).
- **Consequences:**
  - Good: whole classes of silent failure can't be written.
  - Bad: strict rules may cause more retries than they prevent mistakes. Gate A tests the rules, and
    those that don't pay off are dropped.
- **Alternatives considered:**
  - A garbage collector: it rules out programs with no operating system.
  - Strictness that a project can turn off: agents would turn it off to get past an error.
- **Revisit when:** the comparison in M5.5 shows that a rule costs more solved tasks than it saves.

## ADR-0008 — Support systems-level work and hardware

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Agents also write drivers and firmware, and their mistakes there are hard to see.
  AI-written firmware compiled in 99.7% of tasks, and 19.9% of it then failed on the simulated device
  ([EmbedGym](https://arxiv.org/html/2611.21845v1)). With full access to the simulator, agents passed
  89.1% of tasks.
- **Decision:** Machinegod will support work that talks to hardware, after command-line tools and
  services. The prototype has no low-level code. It only reserves the words that the low-level
  features need.
- **Consequences:**
  - Good: the memory design and the back end account for hardware from the start.
  - Bad: the scope grows by two large areas, Linux hardware and programs with no operating system.
- **Alternatives considered:**
  - Leave low-level work out: agents would write the riskiest code in the least safe language.
- **Revisit when:** M9, hardware on Linux, is about to be planned.

## ADR-0009 — Climb four steps to low-level code

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Low-level code gives up some of the guarantee in ADR-0007, and each kind gives up a
  different amount. About 4% of Android's Rust code is unsafe, and Google estimates that its Rust has
  over 1,000 times fewer memory safety vulnerabilities per line than its C and C++
  ([Rust in Android](https://blog.google/security/rust-in-android-move-fast-fix-things/)). Asterinas,
  an operating system kernel in Rust, keeps the code that safety depends on to 14% of the total
  ([Asterinas](https://arxiv.org/pdf/2506.03876)). When mistakes were planted in drivers, 1.6 to 5.2
  times more went unnoticed in hand-written C than in drivers built from a device description
  ([Devil](https://www.usenix.org/legacy/events/osdi00/full_papers/merillon/merillon_html/index.html)).
- **Decision** (the owner approved the four steps, and a person's approval of every unsafe module, on
  2026-12-26): Low-level work uses the lowest of four steps that does the job: devices through the
  operating system, described devices, separate processes, and unsafe modules. An unsafe module is a
  whole file, listed with a reason, whose exact contents a person approves.
- **Consequences:**
  - Good: ordinary code keeps the full guarantee, and the risky code is listed in one place.
  - Bad: an unsafe module needs a person each time it changes.
  - Follow-up: M9 builds the four steps. [The low-level spec](specs/low-level.md) describes them.
- **Alternatives considered:**
  - `unsafe` blocks anywhere, as in Rust: an agent can add one without much thought, and a reviewer
    can miss it.
  - No low-level code, with every driver in C: agents would write the riskiest part in the least safe
    language.
  - A mathematical proof of every driver: it is the strongest guarantee, but too slow and too hard to
    require. It could be added later for unsafe modules.
- **Revisit when:** a driver on the project's first board can't be written with the four steps.

## ADR-0010 — Run C libraries in their own process, or call them from an unsafe module

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Much useful code exists only as C libraries, and a mistake in one can corrupt the whole
  program that loads it.
- **Decision:** Ordinary code never calls a C library directly. The library runs in a process of its
  own and exchanges typed messages with the program, or an unsafe module calls it (ADR-0009).
- **Consequences:**
  - Good: a crash in the library becomes an error that the program can handle.
  - Bad: each call to a separate process costs more than a direct one.
- **Alternatives considered:**
  - Direct calls from ordinary code: one mistake in the library would break the guarantee in
    ADR-0007 for the whole program.
- **Revisit when:** a service misses its budget because of calls to a library in its own process.

## ADR-0011 — Build real services before hardware support

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Services and hardware support are both large, and both need native executables first
  (ADR-0005). The order decides which users wait longer.
- **Decision:** Build the network, the HTTP server, and database access (M8) before hardware support
  (M9).
- **Consequences:**
  - Good: the first users in ADR-0003 are served first.
  - Bad: the low-level design stays untested until M9.
- **Alternatives considered:**
  - Hardware first: it needs AArch64 output and a board before anyone can use the result.
- **Revisit when:** M7, native executables, is done.

## ADR-0012 — Start hardware work on a Raspberry Pi 4, then a Raspberry Pi Pico 2

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** The first board needs good documentation, a simulator, and a safe way for a program to
  reach its registers (the addresses that control a device). The Raspberry Pi 4's
  [data sheet](https://datasheets.raspberrypi.com/bcm2711/bcm2711-peripherals.pdf) covers its pins,
  serial ports, SPI, and I2C, two common ways to connect chips. The data sheet says that some devices
  aren't fully documented. Linux offers the pin registers on their own, without the rest of memory.
  The QEMU simulator
  [includes the board](https://github.com/qemu/qemu/blob/master/docs/system/arm/raspi.rst). For work
  with no operating system, the Raspberry Pi Pico 2's maker publishes a register file, and the chip
  can limit which memory its direct memory access (DMA) engine reaches.
- **Decision** (the owner left the choice to the project's agent on 2026-12-26): Start on a Raspberry
  Pi 4 running Linux. Then use a Raspberry Pi Pico 2 on its RISC-V cores, with no operating system.
- **Consequences:**
  - Good: nobody needs to buy a board before M9.
  - Good: the Pico 2 also has Arm cores, so a later Arm version can use the same board.
  - Bad: Linux doesn't normally let a program start DMA by itself, so DMA waits for the Pico 2.
  - Follow-up: before M14 is planned, check whether a simulator supports the Pico 2.
- **Alternatives considered:**
  - The Raspberry Pi 5: its data sheet was released as a partial draft.
- **Revisit when:** the Raspberry Pi 4's data sheet turns out not to cover a device that M9 needs.

## ADR-0013 — Give each value one owner that the compiler manages

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Without a garbage collector (ADR-0007) or ownership marks (ADR-0004), the compiler must
  work out when to free memory. The project compared memory methods in C code that imitates each one:

  | Test | This method | Optimized reference counting | Ordinary Rust |
  | :- | :- | :- | :- |
  | 400,000 small requests | 1,547 ms | 2,252 ms | 2,115 ms |
  | Updating a large tree | 186 ms | 168 ms | 391 ms |

  Changing one number in a list of 100,000 took 2 ns in place and about 17,000 ns when the list had to
  be copied first. The computer wasn't recorded, so M6 repeats the comparison in a real compiler.
- **Decision:** Every value has one owner, and ordinary code says nothing about memory. The compiler
  works out borrowing, last use, and reuse. `Shared<T>` holds large data that many values read, and
  `Table<T>` with `Id<T>` holds linked data such as graphs.
- **Consequences:**
  - Good: there are no pointers, references, or lifetimes in ordinary code.
  - Bad: large hidden copies are the main danger, so `mgod verify` must report them.
  - Follow-up: M6, the memory trial, builds the method one step at a time.
    [The memory spec](specs/memory.md) describes it.
- **Alternatives considered:**
  - Reference counting, where each value counts its users: it was slower on small requests, and it
    can replace this method without changing any program.
  - Ownership marks, as in Rust: models make mistakes with them (ADR-0004).
- **Revisit when:** the memory trial misses its budget of 2 times Rust's time and peak memory.

## ADR-0014 — Check typed effects

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** A function that reads a file, calls the network, or uses the clock can surprise its
  caller. In most languages, nothing in its signature says so.
- **Decision:** A function's signature lists its side effects after `uses`, and the compiler checks
  the list through every call. The exact set of effects and their syntax may still change.
- **Consequences:**
  - Good: a reader, or a rule about layers, can see what a function may do without reading its body.
  - Good: tests can replace any effect, so they need no real files, network, or clock.
  - Bad: a new effect deep in a program changes the signature of each function above it.
- **Alternatives considered:**
  - No tracking: a hidden side effect is one kind of silent failure.
- **Revisit when:** the Gate A results show that missing effects cause more retries than any other
  error.

## ADR-0015 — Ship every tool in one program

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** In most languages, the type checker, formatter, linter, test runner, and package
  manager are separate programs, and an agent must find, install, and learn each one.
- **Decision:** One program, `mgod`, will hold them all. That covers the type checker, formatter,
  linter, complexity analysis, dependency rules, tests, fuzzing, security scanning, language server,
  Model Context Protocol (MCP) server, package manager, and build system.
- **Consequences:**
  - Good: every tool uses the same parsed and typed data, so they can't disagree.
  - Bad: the project must build all of them itself.
- **Alternatives considered:**
  - Separate programs: they would repeat the parser's work and could disagree about a program.
- **Revisit when:** one of the tools needs to be released more often than the compiler.

## ADR-0016 — Benchmark only with the owner's Claude subscription

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** The benchmark runs Claude Code on each task, which uses up a paid allowance. During a
  run, the agent can use any command.
- **Decision:** Only the owner starts benchmark runs, and they use the owner's Claude subscription and
  nothing else.
- **Consequences:**
  - Good: the cost stays known and under one person's control.
  - Bad: M0.2, M0.5, and most of M5 wait for the owner.
  - Bad: results before Gate B come only from Claude, so they may not carry over to other models.
  - Follow-up: runs belong in a container or on a spare computer.
- **Alternatives considered:**
  - Paid API access: the owner ruled out any other way to pay.
- **Revisit when:** Gate B is planned, because it needs another model family.

## ADR-0017 — Don't use SSPUR

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** SSPUR was considered while the language was being planned.
- **Decision:** The project doesn't install, run, or depend on SSPUR.
- **Consequences:**
  - Good: nothing in the plan rests on it.
- **Alternatives considered:**
  - Use it: it is too small to depend on.
- **Revisit when:** the owner asks for it.

## ADR-0018 — Write our own native back end

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** A back end turns checked programs into machine code. It needs three things: no
  third-party code (ADR-0024), nothing for users to install, and support for low-level work
  (ADR-0008).
- **Decision** (the owner chose this option on 2026-12-26): Write the back end in this repository, and
  have it write executable files itself. Start with Linux on x86-64, then add AArch64, which macOS and
  most Linux boards need. Design for low-level work from the start: register access that is never
  removed or reordered, atomic operations (steps that other threads can't interrupt), and a built-in
  assembler.
- **Consequences:**
  - Good: there is no third-party code, and users need no linker (a tool that joins compiled pieces
    into one program).
  - Bad: this is the largest single piece of work in the project.
  - Follow-up: the memory trial (M6) may generate Rust or C, because that code is thrown away.
- **Alternatives considered:**
  - Cranelift, a code generator written in Rust: it is well tested and much faster to build with. It
    brings in 37 third-party packages, counted on 2026-12-25 for version 0.139.1, and its output still
    needs linking.
  - Generate Rust or C and compile that: it is little work, but users would need that compiler
    installed.
- **Revisit when:** the back end misses its budgets. Only the owner can reopen this decision.

## ADR-0019 — Use the Apache-2.0 license, in a public repository

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** The repository was created with the Apache License 2.0, and it is public.
- **Decision:** Machinegod is released under Apache-2.0 and developed in public from the start.
- **Consequences:**
  - Good: anyone can read, use, and check the work, and the license includes a patent grant.
  - Bad: everything pushed is public, so hidden tests, held-back benchmark tasks, and run transcripts
    must never be committed.
  - Follow-up: M1.6 applies the license to every file and settles the MIT-licensed files in
    `.claude/`.
- **Alternatives considered:**
  - A private repository until the first release: nobody else could check the claims.
- **Revisit when:** a dependency or a contributor needs terms that Apache-2.0 can't meet.

## ADR-0020 — Build lookup and the MCP server into the compiler

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Agents do better in an unfamiliar language when they can look things up. Claude Sonnet
  4.5 solved 45% of code-writing tasks unaided in Cangjie, a newer language. With documentation
  search, type lookup, and compiler feedback, it solved 82%
  ([Inference-time Acquisition of Unfamiliar Programming Languages](https://arxiv.org/html/2602.06976)).
  The Model Context Protocol (MCP) is a standard way for an agent to call tools. Tool descriptions
  cost tokens in every session. In the project's measurements, the signatures of three programs took
  163 tokens, against 822 for their full source.
- **Decision:** `mgod` includes lookup by name, type, or phrase, and an MCP server with three tools:
  `look`, `edit`, and `run`. The command line gives the same results.
- **Consequences:**
  - Good: an agent can learn a module's interface without reading its code.
  - Bad: every tool description must stay short.
  - Follow-up: M5.4 measures what lookup adds.
- **Alternatives considered:**
  - A separate MCP server: it would repeat the compiler's work (ADR-0015).
  - More tools: each one costs tokens in every session, even when nobody uses it.
- **Revisit when:** M5.4 shows no gain from lookup.

## ADR-0021 — Return errors as values

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** An exception can leave a function without anything in its signature saying so, which
  breaks the rule that the signature tells the whole story.
- **Decision:** A function that can fail returns `Result<T, E>`. The `?` operator passes an error to
  the caller, and ignoring a `Result` is an error.
- **Consequences:**
  - Good: every failure is visible in a signature, and models know the pattern from Rust.
  - Bad: code that handles errors is longer than with exceptions.
- **Alternatives considered:**
  - Exceptions: a caller can't see them, so a missed one is a silent failure.
- **Revisit when:** the Gate A results show that error handling is a leading cause of failed tasks.

## ADR-0022 — Keep one level of strictness, with no warnings

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Agents tend to finish when a program compiles, and warnings add text to read without
  stopping anything.
- **Decision:** `mgod` reports something as an error, or it doesn't report it. A rule about finished
  code, such as one against unused variables, runs only in `mgod verify`.
- **Consequences:**
  - Good: every message needs action, and the output stays short.
  - Bad: a rule that is sometimes wrong can't ship, because it would block correct code.
- **Alternatives considered:**
  - Warnings: an agent can ignore them, and they cost tokens each time.
- **Revisit when:** a useful rule can't ship because it is wrong on a few correct programs.

## ADR-0023 — Limit the prototype to methods, an interpreter, and one request at a time

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Gate A needs a language that can solve the benchmark's tasks. It doesn't need a fast
  one or a complete one.
- **Decision:** The prototype has methods but no traits (shared interfaces that types implement). It
  runs programs with an interpreter, answers one request at a time, and has no contracts or parallel
  code.
- **Consequences:**
  - Good: the prototype stays small enough to finish before the large investments.
  - Bad: its programs run slowly, and it can't show how traits would affect accuracy.
- **Alternatives considered:**
  - Include traits: they add a large part to the type checker, and every data type can already be
    compared, sorted, printed, and turned into JSON without them.
- **Revisit when:** two standard library modules need the same missing interface.

## ADR-0024 — Use no third-party code

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** A third-party package can change or be taken over, and each one brings in others. A
  compiler is a tempting target, because every program it builds trusts it.
- **Decision:** The compiler uses Rust's standard library, code written here, and packages from the
  owner's own accounts. A third-party package needs an exception that the owner approves and
  records. [The dependency policy](02-dependency-policy.md) covers the details.
- **Consequences:**
  - Good: the whole program can be read and checked in one place.
  - Bad: the project writes its own parser, back end, test tools, and protocol code.
  - Follow-up: the owner decides about password hashing in M4.5, and about Transport Layer Security
    (TLS) when M8 is planned.
- **Alternatives considered:**
  - Common packages from crates.io: they would save time, but they bring in trees of code that nobody
    here has read.
- **Revisit when:** the project needs something that would be a security hole if written here.

## ADR-0025 — Keep the compiler in Rust until after Gate B

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** Many languages are later rewritten in themselves, which is called self-hosting. Agents
  write this compiler, and they know Rust well but have never seen Machinegod. The compiler is also
  what makes programs safe, so it belongs in the language where its bugs are easiest to find.
- **Decision:** The compiler stays in Rust until version 1.0 at the earliest. As much of the standard
  library as possible is written in Machinegod. After Gate B, port the formatter to Machinegod as a
  test. Consider the whole compiler only if agents make fewer silent failures in the port than in the
  Rust version, and the port runs in at most twice the time.
- **Consequences:**
  - Good: a change to the language doesn't also change the compiler that compiles it.
  - Bad: the project gives up, for now, a large real program that proves the language and gives models
    good code to learn from.
- **Alternatives considered:**
  - Self-host early: every language change would have to change its own compiler. A Rust version would
    still be needed to build the first compiler on a new system.
- **Revisit when:** Gate B passes.

## ADR-0026 — Keep prototype code that meets the rules

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** The prototype was first agreed as code to throw away. This repository's rules already
  ask for tests, coverage, and reviewed design from the first task.
- **Decision:** If Gate A passes, parts of the prototype that meet the repository's rules may be kept.
- **Consequences:**
  - Good: careful work isn't done twice.
  - Bad: a weak design could survive because it already exists.
- **Alternatives considered:**
  - Throw all of it away: the lexer, parser, and type checker would be written twice for the same
    language.
- **Revisit when:** Gate A passes, part by part.

## ADR-0027 — Leave out features that hide what code does

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** The signature should tell the whole story, and a wrong program should fail to compile.
  Some common features work against that, because their effects can't be seen where they are used.
- **Decision:** The language has no null, exceptions, inheritance, function overloading, macros,
  global variables that change, wildcard imports, or reflection (code that inspects types while the
  program runs). Ordinary code has no `unsafe` blocks (ADR-0009).
- **Consequences:**
  - Good: a name in a file leads to one definition, and a call does only what its signature says.
  - Bad: some patterns that agents know from other languages need another form, and the error message
    must name it.
- **Alternatives considered:**
  - Allow some of them with a lint rule: an exception to the rule would become the usual way out.
- **Revisit when:** the Gate A results show that tasks fail because one of these is missing.

## ADR-0028 — Measure coverage with Rust's own tools

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** The testing rule asks for a coverage floor and for mutation testing, which changes the
  code in small ways and checks that a test fails. The usual tools, `cargo-llvm-cov` and
  `cargo-mutants`, are third-party code (ADR-0024). Rust's compiler can record coverage by itself, and
  `rustup` installs the `llvm-tools` that read it. Stable Rust can't measure branches.
- **Decision** (the owner agreed on 2026-12-26): Measure coverage with the compiler's own
  instrumentation and `llvm-tools`. The floor is 100% of lines and regions, the small stretches of
  code that the compiler counts. There is no mutation testing.
- **Consequences:**
  - Good: the floor starts at 100% while the code is small, so it never has to catch up.
  - Bad: nothing checks that the tests would notice a small change to the code.
  - Follow-up: M1.4 builds `cargo xtask coverage`.
- **Alternatives considered:**
  - An exception for `cargo-llvm-cov` and `cargo-mutants`: neither is impossible to avoid, which the
    dependency rule requires.
- **Revisit when:** a bug is found in a line that the tests ran but didn't check.

## ADR-0029 — Count the guide's tokens outside the repository

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** The guide may take at most 3,000 tokens. Each model splits text in its own way, so a
  token count depends on the tokenizer. The earlier measurements used OpenAI's `o200k_base`. A
  tokenizer is third-party code, so the repository's own checks can't use one (ADR-0024).
- **Decision** (the owner agreed on 2026-12-26): The owner counts the guide's tokens with `o200k_base`,
  outside the repository. A test then holds the guide to a size in bytes that matches the count.
- **Consequences:**
  - Good: the check needs no third-party code and gives the same answer every time.
  - Bad: Claude's own count may differ from this one.
  - Follow-up: M4.4 sets the size.
- **Alternatives considered:**
  - A tokenizer in the test tools: it isn't impossible to avoid, so the dependency rule refuses it.
- **Revisit when:** the guide's language or format changes enough that bytes no longer track tokens.

## ADR-0030 — Ship an agent skill that points to the guide

- **Status:** Accepted
- **Date:** 2026-12-26
- **Context:** `mgod guide` teaches the language only to an agent that knows to run it. An agent skill
  is a short file of instructions that a coding agent loads when a task matches the skill's
  description. The [Agent Skills format](https://agentskills.io/specification) is an open format for
  such files, and only a skill's name and description, about 100 tokens, load in every session. Two
  other languages ship skills, as of December 26, 2026:
  - Mojo publishes [its skills](https://github.com/modular/skills) in a repository of their own,
    because models [write outdated Mojo](https://mojolang.org/docs/tools/skills/). The skill for its
    syntax is about 36 KB, and says that stable versions of Mojo may differ from it.
  - Zero, a toolchain for agents, has
    [a skill of about 6 KB](https://github.com/vercel-labs/zerolang/tree/HEAD/skills/zerolang). Its own
    command prints the copy that came with the installed version.
- **Decision** (the owner agreed on 2026-12-26): Ship one skill, named `machinegod`, inside `mgod`. It
  tells the agent to run `mgod guide` and names the main commands, and it doesn't teach the language
  itself. It takes at most 500 tokens, counted as ADR-0029 counts the guide's. `mgod skill` prints it,
  and `mgod skill install` adds it to a project.
- **Consequences:**
  - Good: the language is taught in one place, and that text always matches the installed `mgod`.
  - Good: a session that doesn't use Machinegod pays only for the name and description.
  - Bad: the agent must run one more command before it writes code, and it may skip that step.
  - Bad: an installed skill is a copy, so its short text can still fall behind a newer `mgod`.
  - Follow-up: M4.9 builds the skill, and M5.1 records how often agents load it and run the guide.
- **Alternatives considered:**
  - Put the whole guide in the skill: an installed copy would teach old syntax after an update.
  - Keep the skill in a repository of its own, as Mojo does: nothing would tie it to the installed
    version.
  - Leave the instructions to each project's own agent file, such as `CLAUDE.md`: every project would
    have to write them, and they would load in every session.
- **Revisit when:** the M5.1 pilot shows that agents don't load the skill, or load it and skip the guide.
