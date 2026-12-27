# Contributing to Machinegod

The [overview](docs/00-overview.md) says what the project is for, the [roadmap](docs/roadmap.md) lists
the work in order, and the status line in the [README](README.md) says what is built.

M1.6 will add how to set up, check, and propose a change. Until then, open an issue to discuss an idea.

## Documentation

Update the documents in the same change as the work they describe.

| When you change | Update |
| :- | :- |
| How a part behaves or is designed | Its spec in [`docs/specs/`](docs/specs/) |
| A decision, or make a new one | A new record in [the decision log](docs/decisions.md), and every document that states the old decision |
| A roadmap task, by finishing it | Its tick and notes in [the roadmap](docs/roadmap.md), the status line in [`README.md`](README.md), and "Status" in [`CLAUDE.md`](CLAUDE.md) |
| A crate, or what a crate may use | "Crates and layers" in [the architecture](docs/01-architecture.md), and "Read before working" in `CLAUDE.md` |
| A dependency | The register in [the dependency policy](docs/02-dependency-policy.md) |
| A supported system or processor | [The platforms document](docs/03-platforms.md) |
| A check, a test tool, or CI | [The quality document](docs/04-quality.md) |
| A command or its output | [The command-line spec](docs/specs/cli.md), the guide once M4.4 builds it, and the agent skill once M4.9 does |
| An error message or its code | [The diagnostics spec](docs/specs/diagnostics.md) |
| A limit on outside input | The spec of the part that reads it |
| A goal, a non-goal, a budget, or an assumption | [The overview](docs/00-overview.md), after the owner agrees |
| Any document, by adding one | "Read before working" in `CLAUDE.md` |
