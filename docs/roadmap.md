# Roadmap

This file says what Machinegod will build, in what order, and how each step is checked. The
[overview](00-overview.md) says why.

## How to use this file

- Work from the top down. A task is unblocked when every task in its `Depends` line is ticked.
- M0 needs the owner, so M1 can go ahead while M0's runs are waiting.
- Tick a task only after its acceptance criteria are met and its `Verify` commands ran and passed, as
  "Definition of done" in [`CLAUDE.md`](../CLAUDE.md) says.
- A person checks each milestone's gate. Its `Evidence:` lines record what they saw.
- Within each milestone, work moves from Linux on x86-64 to macOS and Windows, which run in continuous
  integration (CI).
- `⏳ needs …` marks a check that a session can't run by itself.
- Run commands from the root of the repository, unless the task says otherwise.

---

## M0 — We know what agents get wrong today

**Goal:** A baseline shows how often agents fail in Python, TypeScript, Go, and Rust, and which of
those failures this language would stop. The benchmark kit stays outside this repository, as
"Benchmark" in [the quality document](04-quality.md) says.

- [ ] **M0.1 — bench: check the kit**
  - ⏳ needs the test kit: unzip `machinegod-bench` beside this repository, then run the `Verify`
    command. On December 26, 2026, the kit wasn't on the computer where this roadmap was written.
  - Depends: —
  - Do:
    - Put the kit in a folder beside this repository, never inside it.
    - Read its instructions, and add a `Note:` to M0.2 with the exact commands that start runs and
      print results.
    - Check that it holds ten tasks and 337 hidden tests, and covers Python, TypeScript, Go, and Rust.
  - Accept:
    - The kit's own check passes.
    - M0.2 names the commands it needs.
  - Verify: `python3 bench.py selftest`, in the kit's folder (expect `The kit works.`)

- [ ] **M0.2 — bench: run the pilot**
  - Note (2026-12-26): the owner reports that the kit was checked with working solutions and a fake
    server, and that it hasn't yet run with a real account.
  - ⏳ needs the owner's Claude subscription: the owner starts the 40 runs.
  - Depends: M0.1
  - Do:
    - Run each of the ten tasks once in each of the four languages, in a container or on a spare
      computer.
    - Keep the transcripts outside this repository.
  - Accept:
    - 40 runs are recorded, each with its result, its failed tests, its tokens, and its turns.
  - Verify: the kit's results command, which M0.1 records here (expect 40 runs)

- [ ] **M0.3 — bench: sort the failures**
  - Depends: M0.2
  - Do:
    - Write `docs/baseline.md`. List each failed test by its kind of failure, and what would stop it:
      types, effects, a rule, a test, or nothing planned.
    - Mark which failures were silent: the program compiled and passed the visible tests.
    - Name kinds of failure only. Never quote a hidden test, because this repository is public.
  - Accept:
    - Every failed test from the pilot is counted once.
    - The document gives the share of silent failures that this design would stop.
  - Verify: compare the total in `docs/baseline.md` with the kit's results (expect the same number of
    failed tests); the owner confirms that no hidden test is quoted

- [ ] **M0.4 — bench: replace easy tasks and add new ones**
  - ⏳ needs the owner: write the held-back tasks in a separate session, and keep them out of reach of
    agents that work on this project.
  - Depends: M0.3
  - Do:
    - Replace each task that every language solved.
    - Bring the kit to at least 15 tasks, a third of them held back.
  - Accept:
    - No task is solved every time in every language.
    - At least 15 tasks exist, and at least a third are held back.
  - Verify: `python3 bench.py selftest`, in the kit's folder (expect `The kit works.`); the owner
    confirms the two counts

- [ ] **M0.5 — bench: run the full baseline**
  - ⏳ needs the owner's Claude subscription: the owner starts three runs for each task and language, on
    two Claude models.
  - Depends: M0.4
  - Do:
    - Run every task, including the held-back ones.
    - Add the new failures to `docs/baseline.md`, sorted as M0.3 sorts them.
    - Record the two models, and the best solve rate and token count for each language. Gate A is
      measured against them.
  - Accept:
    - Three runs are recorded for each task, language, and model.
    - `docs/baseline.md` holds the numbers that Gate A needs.
  - Verify: the kit's results command, which M0.1 records (expect 24 runs for each task: three runs,
    four languages, and two models)

**Gate (M0):** not passed.

- [ ] At least one in three silent failures is of a kind that this design would stop. If not, the owner
  decides whether to go on.
  - Check: the share in `docs/baseline.md`, over the full baseline (expect one third or
    more)
  - Evidence: —

---

## M1 — A workspace where every check runs

**Goal:** Anyone can clone the repository and run every check with one command, on Linux, macOS, and
Windows.

- [ ] **M1.1 — repo: Cargo workspace and lints**
  - Depends: —
  - Do:
    - Create the layout and the 13 crates in [the architecture](01-architecture.md), "Source layout" and
      "Crates and layers". Give each crate a doc comment that says its job.
    - Pin Rust 1.100.1 in `rust-toolchain.toml`, with `clippy`, `rustfmt`, and `llvm-tools`.
    - Set edition 2024, `rust-version = "1.100"`, and the license in `[workspace.package]`, and the lints
      in `[workspace.lints]`. Every crate inherits both.
    - Commit `Cargo.lock`.
  - Accept:
    - Every crate builds with no warnings.
    - Each crate depends only on the crates in its row.
  - Verify: `cargo build --workspace --locked` (expect no warnings);
    `cargo clippy --workspace --all-targets --locked -- -D warnings` (expect success);
    `cargo fmt --all --check` (expect no output)

- [ ] **M1.2 — xtask: one command for every check**
  - Depends: M1.1
  - Do:
    - Add the `cargo xtask` alias in `.cargo/config.toml`.
    - Build `cargo xtask ci`. It runs the format, lint, test, API documentation, and third-party code
      checks in [the quality document](04-quality.md), "Automated checks", and stops at the first
      failure.
    - Print the computer's processor, memory, operating system, and Rust version. Record the development
      computer's in [the overview](00-overview.md), "Budgets".
  - Accept:
    - A change that breaks any one check makes the command fail and name that check.
    - A third-party package in `Cargo.lock` makes it fail.
  - Verify: `cargo xtask ci` (expect success, with every check listed); `cargo test -p xtask --locked`
    (expect success, with a test for each check's failure)

- [ ] **M1.3 — testkit: seeded inputs and shrinking**
  - Depends: M1.1
  - Do:
    - Build a random number generator with a seed, generators for numbers, text, and lists, and a
      shrinker, in `mgod-testkit`.
    - Print the seed when a test fails, so the failure can be repeated.
  - Accept:
    - The same seed gives the same inputs on every platform.
    - A failure shrinks to a small case.
  - Verify: `cargo test -p mgod-testkit --locked` (expect success, with a test that compares the inputs
    from one seed with saved ones, and one that shrinks a planted failure to a known smallest case)

- [ ] **M1.4 — xtask: coverage and document checks**
  - Depends: M1.2
  - Do:
    - Build `cargo xtask coverage` with the compiler's `-C instrument-coverage` option and the
      toolchain's `llvm-tools` (ADR-0028, coverage from Rust's own tools). The floor is 100% of lines and
      regions.
    - Build `cargo xtask roadmap`. It refuses a task ID used twice, a task that depends on a later one, a
      ticked task whose dependency isn't ticked, a backlog item without a trigger, a decision record out
      of order, and a citation of a task or record that doesn't exist.
    - Run both from `cargo xtask ci`, and name `cargo xtask roadmap` in **Checked documents** in
      `.claude/rules/roadmap-and-docs.md`.
  - Accept:
    - A line that no test runs makes `cargo xtask ci` fail and names the line.
    - Each kind of broken roadmap makes it fail and names the line.
  - Verify: `cargo xtask coverage` (expect 100% of lines and regions); `cargo xtask roadmap` (expect
    success); `cargo test -p xtask --locked` (expect success, with a test for each refusal)

- [ ] **M1.7 — xtask: check the crate layers**
  - Depends: M1.4
  - Do:
    - Make `cargo xtask ci` compare each crate's dependencies with its row in
      [the architecture](01-architecture.md), "Crates and layers".
    - Allow `mgod-testkit` as a dev-dependency anywhere.
  - Accept:
    - A crate that uses one its row doesn't list makes the command fail, and the message names both.
    - A crate that the table doesn't list makes it fail.
  - Verify: `cargo xtask ci` (expect success, with the layer check listed);
    `cargo test -p xtask --locked` (expect success, with a test for each refusal)

- [ ] **M1.5 — ci: Linux, macOS, and Windows**
  - Depends: M1.4
  - Do:
    - Add `.github/workflows/ci.yml`. It runs `cargo xtask ci` on all three systems for every pull
      request and every push to `main`.
    - Use only actions from the `actions` and `github` organizations, each pinned to a full commit hash,
      and give the workflow read-only access.
    - Record the exact systems and processors in [the platforms document](03-platforms.md).
  - Accept:
    - All three systems pass on GitHub.
  - Verify: `gh run list --workflow ci.yml --limit 1` after a push (expect `completed` and `success`)

- [ ] **M1.6 — repo: license and GitHub settings**
  - Note (2026-12-26): the owner chose to decide the first question below when this task starts.
  - ⏳ needs the owner: run `/apply-apache-license` and `/set-up-github`, and change the repository's
    settings on GitHub.
  - Depends: M1.5
  - Decide first: the rules and skills in `.claude/` come from Doctrina under the MIT License. Should
    they be relicensed as Apache-2.0 here, or keep the MIT License with its notice?
  - Do:
    - Apply the Apache License 2.0 to every file that the owner's answer covers (ADR-0019, Apache-2.0
      and public).
    - Add the security policy and the other GitHub files, and keep "Documentation" in `CONTRIBUTING.md`.
    - Require the three CI jobs from M1.5 before `main` takes a change.
  - Accept:
    - Every Rust source file carries the license notice.
    - A pull request with a failing check can't be merged.
  - Verify: `git grep -L 'Licensed under the Apache License' -- '*.rs'` (expect no output);
    `gh api repos/Ishkur-Labs/Machinegod/rules/branches/main` (expect a `required_status_checks` rule
    that names the three jobs)

**Gate (M1):** not passed.

- [ ] A fresh clone passes every check on all three systems.
  - Check: `cargo xtask ci` in a new clone on Linux, and the CI jobs on macOS and Windows (expect
    success)
  - Evidence: —

---

## M2 — A program runs

**Goal:** `mgod run` runs a Machinegod program with several files, and `mgod check` reports its
mistakes. Both accept the harmless habits that agents bring from Rust.

- [ ] **M2.1 — language: grammar and examples**
  - Depends: M0.3
  - Decide first: the six questions in [the language spec](specs/language.md), "Open questions": how a
    list or map changes, which loops exist, where a program starts, what a trailing `;` means, what ends
    a statement, and how a file names its imports.
  - Do:
    - Replace "Open questions" with the owner's answers, and add the full grammar.
    - Adjust the design for what M0.3 found, and name the kind of failure behind each change.
    - List every reserved word, including those that [the low-level spec](specs/low-level.md) needs.
    - Write at least three more example programs, none like a benchmark task, for the gate below.
  - Accept:
    - The grammar covers every construct in the examples and in [the syntax spec](specs/syntax.md).
    - No open question is left.
  - Verify: `grep -c 'Open questions' docs/specs/language.md` (expect `0`); the owner reads the grammar
    and approves it

- [ ] **M2.2 — diag: codes, text, and JSON**
  - Depends: M1.2
  - Do:
    - Build `mgod-diag` as [the diagnostics spec](specs/diagnostics.md) describes: codes, positions, the
      text form, the JSON form, and numbered fixes.
    - Add `cargobay-codec`, after checking its owners and tree again
      ([dependency policy](02-dependency-policy.md), "`cargobay-codec`").
    - Record the JSON field names in the spec.
  - Accept:
    - The error in the spec's "Text form" prints exactly as shown.
    - The JSON form holds the same facts.
    - A repeated or missing code makes a test fail.
  - Verify: `cargo test -p mgod-diag --locked` (expect success); `cargo xtask ci` (expect success)

- [ ] **M2.3 — syntax: lexer**
  - Depends: M1.3, M2.1, M2.2
  - Do:
    - Build the lexer in `mgod-syntax` as [the syntax spec](specs/syntax.md), "Lexer", describes.
    - Choose the limit on file size, and record it under "Limits".
    - Fuzz it with `mgod-testkit`: random bytes, broken UTF-8, and cut-off strings.
  - Accept:
    - Hostile input never stops it.
    - A file one byte over the limit is refused with an error that names the limit.
  - Verify: `cargo test -p mgod-syntax --locked` (expect success); `cargo xtask ci` (expect success)

- [ ] **M2.4 — syntax: forgiving parser**
  - Depends: M2.3, M1.3
  - Do:
    - Build the parser as [the syntax spec](specs/syntax.md), "Parser", describes, with recovery after a
      mistake.
    - Choose the limits on nesting depth and on the number of errors, and record them under "Limits".
    - Plant one mistake at a time in the test programs, and change their indentation.
  - Accept:
    - One mistake gives one error.
    - Fuzzing finds no crash.
    - Indentation never changes the tree.
  - Verify: `cargo test -p mgod-syntax --locked` (expect success); `cargo xtask ci` (expect success)

- [ ] **M2.5 — fmt: one standard form**
  - Depends: M2.4
  - Do:
    - Build `mgod-fmt` as [the formatter spec](specs/fmt.md) describes.
    - Settle line length, blank lines, and wrapping, and record them there.
  - Accept:
    - Formatting twice changes nothing.
    - The tree and the comments are the same before and after.
  - Verify: `cargo test -p mgod-fmt --locked` (expect success); `cargo xtask ci` (expect success)

- [ ] **M2.6 — types: records, enums, generics, and methods**
  - Depends: M2.4
  - Do:
    - Build name resolution, inference, and checking in `mgod-types` as
      [the types spec](specs/types.md) describes, without the checks that M3.1 and M3.2 add.
    - Keep the language example and a wrong version of it for each check in `tests/programs/`.
  - Accept:
    - The example in [the language spec](specs/language.md) checks.
    - Each wrong version gives the right code, and only that code.
  - Verify: `cargo test -p mgod-types --locked` (expect success); `cargo xtask ci` (expect success)

- [ ] **M2.7 — interp: run checked programs**
  - Depends: M2.6
  - Do:
    - Build `mgod-interp` as [the interpreter spec](specs/interp.md) describes, with as much of
      `mgod-stdlib` as the example needs.
    - Choose the recursion limit, and record it there.
  - Accept:
    - The language example runs and prints its total.
    - Overflow, reading past the end of a list, and endless recursion each stop with an exact error.
    - No generated program that checks makes the interpreter crash.
  - Verify: `cargo test -p mgod-interp --locked` (expect success); `cargo xtask ci` (expect success)

- [ ] **M2.8 — cli: `run` and `check`**
  - Depends: M2.5, M2.7
  - Do:
    - Build `mgod run` and `mgod check` in `mgod-cli`, and the part of `mgod-engine` they need
      ([command-line spec](specs/cli.md)).
    - Read `mgod.toml` to find a project, and follow imports between its files.
    - Choose the exit codes, and record them in the spec.
  - Accept:
    - Both commands work on a project with several files.
    - A command that fails exits with a code other than zero, and `--json` prints only JSON.
  - Verify: `cargo test -p mgod-cli --locked` (expect success, with tests that run the built program);
    `cargo xtask ci` (expect success)

- [ ] **M2.9 — syntax: Rust habits**
  - Depends: M2.8
  - Do:
    - Accept or refuse each row in [the syntax spec](specs/syntax.md), "Rust habits".
    - Apply the rewrites that need types after type checking, as "Rewrites that need types" says.
  - Accept:
    - Every row in both tables has a test.
    - An accepted habit gives the same result as its standard form.
    - `.collect()` that doesn't produce a list is never rewritten as `.map()`.
  - Verify: `cargo test --workspace --locked` (expect success); `cargo xtask ci` (expect success)

**Gate (M2):** not passed.

- [ ] The language example and three other programs run correctly from files that contain Rust habits.
  - Check: `cargo run --locked -p mgod-cli -- run <program>` for each of the four (expect the output that
    a person worked out by hand)
  - Evidence: —

---

## M3 — Mistakes don't get through

**Goal:** `mgod verify` refuses programs that contain the kinds of mistake that M0 found, and says how
to fix them.

- [ ] **M3.1 — types: missing values, results, and complete matches**
  - Depends: M2.8
  - Do:
    - Add the checks for `T?`, `Result`, and `match` in [the types spec](specs/types.md).
  - Accept:
    - An unhandled case, an ignored `Result`, and a `T?` used without unpacking are each an error with an
      exact message.
  - Verify: `cargo test -p mgod-types --locked` (expect success); `cargo xtask ci` (expect success)

- [ ] **M3.2 — effects: checked through every call**
  - Depends: M3.1
  - Do:
    - Build the effect check in `mgod-types` as [the effects spec](specs/effects.md), "Rules",
      describes, including functions passed as values.
  - Accept:
    - A missing effect is an error with a numbered fix, and applying the fix makes the program check.
  - Verify: `cargo test -p mgod-types --locked` (expect success, with a test that removes each effect in
    turn); `cargo xtask ci` (expect success)

- [ ] **M3.3 — stdlib: text, numbers, and collections**
  - Depends: M3.1
  - Do:
    - Build `String`, `[T]`, `Map`, `Set`, `Queue`, and `Table` with `Id`, and the number conversions
      ([standard library spec](specs/stdlib.md), "Contents").
    - Refuse a public function that has no documented example, and run every example as a test.
  - Accept:
    - Every function is documented and tested.
    - An out-of-date `Id` returns `None`.
  - Verify: `cargo test -p mgod-stdlib --locked` (expect success); `cargo xtask ci` (expect success)

- [ ] **M3.4 — stdlib: console, files, env, clock, and random**
  - Depends: M3.2, M3.3
  - Do:
    - Build the five parts, each with its effects and a replacement for tests
      ([effects spec](specs/effects.md), "Replacing effects in tests").
  - Accept:
    - A test with a replacement never touches the real file, screen, environment, or clock.
  - Verify: `cargo test -p mgod-stdlib --locked` (expect success, with a test for each replacement);
    `cargo xtask ci` (expect success)

- [ ] **M3.5 — stdlib: JSON, dates, and request types**
  - Depends: M3.3
  - Do:
    - Turn every data type into JSON and back, with `cargobay-codec` underneath.
    - Build dates, and the types for a request and its response.
    - Check that the codec can refuse comments and everything else that RFC 8259, the JSON standard,
      refuses.
  - Accept:
    - JSON follows RFC 8259 strictly, and input that breaks it is refused with its position.
    - Dates convert correctly across leap days, the ends of months, and the first and last dates that
      the library supports.
  - Verify: `cargo test -p mgod-stdlib --locked` (expect success, with a test for each rule of the
    standard); `cargo xtask ci` (expect success)

- [ ] **M3.6 — testing: `test` blocks**
  - Depends: M3.4
  - Do:
    - Build `test` blocks and `mgod test` as [the testing spec](specs/testing.md) describes.
    - Make `mgod check` run only the tests that a change affects and that have no side effects.
  - Accept:
    - Changing a function runs exactly the tests that reach it.
    - Tests give the same results in any order.
  - Verify: `cargo test -p mgod-testing -p mgod-cli --locked` (expect success); `cargo xtask ci` (expect
    success)

- [ ] **M3.7 — testing: `fuzz` blocks**
  - Depends: M3.6, M1.3
  - Do:
    - Build `fuzz` blocks and `mgod fuzz`, with inputs made from the parameter types.
    - Choose how long `verify` and `mgod fuzz` run each block, and record both in
      [the testing spec](specs/testing.md).
  - Accept:
    - A planted bug is found, shrunk to the smallest input, and saved as a `test`.
  - Verify: `cargo test -p mgod-testing --locked` (expect success, with a fixed seed);
    `cargo xtask ci` (expect success)

- [ ] **M3.8 — rules: layers and effect limits**
  - Depends: M3.2
  - Do:
    - Read `[layers]` and `[effects]` from `mgod.toml` as [the rules spec](specs/rules.md), "Layers",
      describes.
    - Test hostile project files: huge, deeply nested, cut off, and with paths that leave the project.
  - Accept:
    - The project file in the spec is enforced, and each import or effect it forbids is an error.
    - A circular import is always an error.
  - Verify: `cargo test -p mgod-rules -p mgod-engine --locked` (expect success); `cargo xtask ci`
    (expect success)

- [ ] **M3.9 — rules: complexity and five lint rules**
  - Depends: M3.1
  - Decide first: which five lint rules? Propose them from the failures in `docs/baseline.md`.
  - Do:
    - Build the limits in [the rules spec](specs/rules.md), "Complexity", and the five rules.
    - Build `allow` with a reason, and record the five rules in the spec.
  - Accept:
    - No rule is wrong on any program in `tests/programs/`.
    - Each rule names its fix.
  - Verify: `cargo test -p mgod-rules --locked` (expect success); `cargo xtask ci` (expect success)

- [ ] **M3.10 — rules: first SAST rules**
  - Depends: M3.4
  - Do:
    - Build the static application security testing (SAST) rules that the prototype's library makes
      possible ([rules spec](specs/rules.md), "Security rules").
    - Plant known holes in test programs, and record the share that the rules find.
  - Accept:
    - Every rule finds its planted hole, and none is wrong on a correct program.
    - The spec gives the share found, and says that a clean scan isn't proof.
  - Verify: `cargo test -p mgod-rules --locked` (expect success); `cargo xtask ci` (expect success)

- [ ] **M3.11 — cli: `verify`**
  - Depends: M3.5, M3.7, M3.8, M3.9, M3.10
  - Do:
    - Build `mgod verify` as [the engine spec](specs/engine.md), "Check and verify", describes.
    - Fail when no test runs a changed line.
  - Accept:
    - One command runs every check and lists every written exception.
    - A program that passes `verify` also passes `check`.
  - Verify: `cargo test -p mgod-engine -p mgod-cli --locked` (expect success); `cargo xtask ci` (expect
    success)

**Gate (M3):** not passed.

- [ ] For each kind of failure that `docs/baseline.md` says this design would stop, a test program that
  contains it is refused.
  - Check: `cargo run --locked -p mgod-cli -- verify <program>` for one program of each kind (expect an
    error that names the mistake)
  - Evidence: —

---

## M4 — Agents can use it

**Goal:** An agent that has never seen Machinegod can learn it from the guide, look things up, and
finish a task.

- [ ] **M4.1 — engine: `look`**
  - Depends: M3.3
  - Do:
    - Build the three forms in [the engine spec](specs/engine.md), "Look", and `mgod look`.
  - Accept:
    - All three forms work on the standard library and on a project with several files.
    - The result holds signatures and no function bodies.
  - Verify: `cargo test -p mgod-engine -p mgod-cli --locked` (expect success); `cargo xtask ci` (expect
    success)

- [ ] **M4.2 — engine: `edit` and `fix`**
  - Depends: M4.1
  - Do:
    - Build both as [the engine spec](specs/engine.md), "Edit and fix", describes, with `mgod edit` and
      `mgod fix`.
  - Accept:
    - A definition is replaced by its name, formatted, and checked, and nothing else changes.
    - A failed edit leaves the file as it was.
    - Every numbered fix removes its error.
  - Verify: `cargo test -p mgod-engine -p mgod-cli --locked` (expect success); `cargo xtask ci` (expect
    success)

- [ ] **M4.8 — engine: check speed**
  - Depends: M4.2
  - Do:
    - Generate a project of 50,000 lines from a fixed seed.
    - Build `cargo xtask check-speed`. It edits one function, times `mgod check`, and fails at 200 ms or
      more.
    - Add a test to `cargo xtask ci` that counts the definitions that one edit checks again. A count
      gives the same answer on every computer, and a time doesn't.
  - Accept:
    - `mgod check` after one edit takes under 200 ms on the computer that M1.2 recorded.
    - An edit inside a function checks no other function again.
  - Verify: `cargo xtask check-speed` on that computer (expect under 200 ms); `cargo xtask ci` (expect
    success)

- [ ] **M4.3 — mcp: `look`, `edit`, and `run`**
  - Depends: M4.2
  - Do:
    - Build `mgod-mcp` and `mgod mcp` as [the MCP spec](specs/mcp.md) describes. Record each tool's
      inputs, results, and description there, with the message limits.
    - Fuzz the message reader.
  - Accept:
    - Claude Code connects and uses all three tools.
    - Each tool gives the same result as the command line.
    - `look` and `edit` refuse a path outside the project's folder.
  - Verify: `cargo test -p mgod-mcp --locked` (expect success); `cargo xtask ci` (expect success); start
    `mgod mcp` from Claude Code, use each tool once, and note what it returned

- [ ] **M4.4 — cli: `guide`**
  - ⏳ needs the owner: count the guide's tokens with `o200k_base`, outside this repository.
  - Depends: M3.11
  - Do:
    - Write the guide as [the command-line spec](specs/cli.md), "The guide", describes, and build
      `mgod guide`.
    - Run every example in it as a test.
    - Set the size in bytes that matches the owner's count, and add a test that enforces it (ADR-0029,
      tokens are counted outside the repository).
  - Accept:
    - The guide takes at most 3,000 tokens.
    - Every example runs, and none is like a benchmark task.
  - Verify: `cargo test -p mgod-cli --locked` (expect success); `cargo xtask ci` (expect success); the
    owner's token count (expect 3,000 or fewer)

- [ ] **M4.9 — cli: agent skill**
  - Note (2026-12-26): added at the owner's request.
  - ⏳ needs the owner: count the skill's tokens with `o200k_base`, outside this repository.
  - Depends: M4.2, M4.3, M4.4
  - Do:
    - Write `skills/machinegod/SKILL.md` from the draft in [the command-line spec](specs/cli.md), "The
      agent skill", and build it into `mgod` (ADR-0030, a skill that points to the guide).
    - Build `mgod skill`, which prints it, and `mgod skill install`, which writes it where Claude Code
      and most other agents look.
    - Test the rules of the Agent Skills format here, because the format's own checker is third-party
      code.
    - Set the size in bytes that matches the owner's count, and add a test that enforces it.
    - Add the limit to **Performance budgets** in [the testing rule](../.claude/rules/testing.md).
  - Accept:
    - The printed copy, the installed copies, and the file in this repository are identical.
    - Every command that the skill names exists.
    - The skill follows the format's rules and takes at most 500 tokens.
  - Verify: `cargo test -p mgod-cli --locked` (expect success); `cargo xtask ci` (expect success); the
    owner's token count (expect 500 or fewer)

- [ ] **M4.5 — stdlib: password hashing and tokens**
  - Depends: M3.5
  - Decide first: which exception to allow for password hashing and secure random tokens, if any
    ([dependency policy](02-dependency-policy.md)).
  - Do:
    - Build both on what the owner chose, behind one module, and add its row to the register.
    - Build `Secret`, which can't be printed, logged, or returned as JSON.
  - Accept:
    - Hashes match published test values for the chosen method.
    - Printing, logging, or converting a `Secret` is an error.
  - Verify: `cargo test -p mgod-stdlib --locked` (expect success); `cargo xtask ci` (expect success)

- [ ] **M4.6 — examples: a solution for each task that isn't held back**
  - Note (2026-12-26): the solutions stay in the kit, the owner's choice. In this public repository, they
    would show the tasks to the agents being tested.
  - Depends: M3.11, M4.5
  - Do:
    - Write a Machinegod solution for each task that isn't held back, in the kit's folder.
    - Where the language makes a solution awkward, add a `Note:` to M5.2 that names the problem and not
      the task.
  - Accept:
    - Every solution passes its hidden tests and `mgod verify`.
  - Verify: `python3 bench.py selftest`, in the kit's folder (expect `The kit works.`); `mgod verify` on
    each solution (expect success)

- [ ] **M4.7 — bench: add Machinegod to the kit**
  - Depends: M4.3, M4.4, M4.6, M4.9
  - Do:
    - Add Machinegod as a fifth language in the kit. The agent gets `mgod`, the guide, the installed
      agent skill, and the MCP server, as a real user's agent would. The skill's tokens count with the
      rest.
  - Accept:
    - The kit checks Machinegod in the same way as the other four languages.
  - Verify: `python3 bench.py selftest`, in the kit's folder (expect `The kit works.`, with Machinegod
    listed)

**Gate (M4):** not passed.

- [ ] An agent that has only `mgod` and the guide finishes one new task that isn't in the benchmark.
  - Check: the owner writes the task, starts the agent, and watches it work (expect a program that passes
    `mgod verify` and does what the task asked)
  - Evidence: —
- [ ] With the skill installed, an agent that is asked to change a `.mgod` file runs `mgod guide` without
  being told to.
  - Check: the owner installs the skill in a small project that isn't in the benchmark, asks an agent for
    one change without naming the guide or the skill, and watches it work (expect `mgod guide` to run
    before the first edit)
  - Evidence: —

---

## M5 — Gate A: it earns its place

**Goal:** The numbers show whether agents do better in Machinegod than in Python, TypeScript, Go, and
Rust, and the owner decides whether to go on.

- [ ] **M5.1 — bench: Machinegod pilot**
  - ⏳ needs the owner's Claude subscription: the owner starts one run for each task that isn't
    held back.
  - Depends: M4.7, M0.5
  - Do:
    - Run the pilot, and sort its failures as M0.3 does.
    - Count the runs in which the agent loaded the skill, and those in which it ran `mgod guide`. The
      transcripts show both, so this needs no extra runs.
  - Accept:
    - One run for each task is recorded, with no held-back task among them.
    - Both counts are recorded, and compared with "Revisit when" in ADR-0030 (a skill that points to the
      guide).
  - Verify: the kit's results command, which M0.1 records (expect one Machinegod run for each task that
    isn't held back)

- [ ] **M5.2 — language: fix what the pilot shows**
  - Depends: M5.1
  - Do:
    - Change the language, the messages, or the guide where the pilot shows a problem. Update the spec
      and its tests in the same change.
    - Never fit a change to one task.
  - Accept:
    - Each change names the kind of failure behind it.
    - Every earlier check still passes.
  - Verify: `cargo xtask ci` (expect success); the owner reads the list of changes

- [ ] **M5.3 — bench: full runs, held-back tasks included**
  - ⏳ needs the owner's Claude subscription: the owner starts three runs for each task on two Claude
    models.
  - Depends: M5.2
  - Do:
    - Use the same two models as M0.5. If one is no longer offered, run the baseline again on its
      replacement.
  - Accept:
    - Three runs for each task and model are recorded, held-back tasks included.
  - Verify: the kit's results command, which M0.1 records (expect six Machinegod runs for each task)

- [ ] **M5.4 — bench: what lookup adds**
  - ⏳ needs the owner's Claude subscription: the owner starts both sets of runs.
  - Depends: M5.3
  - Do:
    - Run the tasks with the guide only.
    - Run them again with lookup, but with no answers in the error messages.
  - Accept:
    - Both sets are recorded beside the results of M5.3.
  - Verify: the kit's results command, which M0.1 records (expect both sets)

- [ ] **M5.5 — bench: what the limits add**
  - ⏳ needs the owner's Claude subscription: the owner starts both sets of runs.
  - Depends: M5.3
  - Do:
    - Run the tasks with and without the complexity limits in [the rules spec](specs/rules.md).
  - Accept:
    - Both sets are recorded beside the results of M5.3.
  - Verify: the kit's results command, which M0.1 records (expect both sets)

- [ ] **M5.6 — docs: the result**
  - Depends: M5.4, M5.5
  - Do:
    - Write `docs/gate-a.md` with the numbers, the limits of the test, and a recommendation.
    - Compare each number with its Gate A budget in [the overview](00-overview.md), on all tasks and on
      the held-back ones alone.
  - Accept:
    - Every number can be found in the kit's results.
    - The document says what the test can't show, such as how other models would do.
  - Verify: check each number in `docs/gate-a.md` against the kit's results (expect no difference); the
    owner reads it

**Gate (M5):** not passed. This is Gate A.

- [ ] The solve rate is within 5 points of the best other language, on the held-back tasks as well as
  overall.
  - Check: `docs/gate-a.md` (expect both differences at 5 points or less)
  - Evidence: —
- [ ] Tokens per solved task are at most 1.25 times the best other language, on the held-back tasks as
  well as overall.
  - Check: `docs/gate-a.md` (expect both ratios at 1.25 or less)
  - Evidence: —
- [ ] The owner decides to go on.
  - Check: the owner's decision, with its date
  - Evidence: —

If the gate fails, go back to M5.2 once. If it fails twice, stop building the language, and propose
putting its tools on top of an existing one (ADR-0006, a prototype first).

---

## Backlog (each needs a trigger or a decision)

Nothing here is planned in detail. When a trigger happens, plan the item with `/add-roadmap-tasks`.

| Item | Trigger / reason |
| :- | :- |
| M6: memory trial. Build the four steps in [the memory spec](specs/memory.md) one at a time, and compare them with Rust. | Gate A passes |
| M7: native executables with our own back end, on Linux, then macOS and Windows (ADR-0018) | The memory trial meets its budget |
| M8: real services. Network, Transport Layer Security (TLS), HTTP server, parallel requests, and a database through a C library in its own process. | `mgod build` produces a Linux executable |
| M9: low-level code on a Raspberry Pi 4 with Linux. Described devices, the importer, fakes, and unsafe modules ([low-level spec](specs/low-level.md)). | M8 is done, and `mgod build` produces an AArch64 Linux executable |
| M10: package manager and builds ([package spec](specs/package.md)) | A second Machinegod project needs code from the first |
| M11: language server | M10 is done, or a person edits Machinegod in an editor every week |
| M12: full SAST rules ([rules spec](specs/rules.md)) | The HTTP server answers a real request |
| M13: Gate B and the first stable release. Forty tasks, another model family, and rival languages such as Blood. | A real service has run in Machinegod for a month |
| M14: programs with no operating system, on a Raspberry Pi Pico 2. RISC-V code generation, direct memory access (DMA), and interrupts. | One driver from M9 works on a real Raspberry Pi 4 |
| Driver tasks in the benchmark, tested on simulated devices | M9's fakes match recorded traffic from one real device |
| Traits | Two standard library modules need the same missing interface |
| `requires` and `ensures` in ordinary code | Gate results show failures that contracts would have stopped |
| Mutation testing for users' code, which changes a program in small ways to see whether a test fails | A silent failure is traced to a test that checks nothing |
| Formatter port, then self-hosting (ADR-0025) | Gate B passes |
