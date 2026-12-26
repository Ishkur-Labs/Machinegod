# 02 — Dependency policy

[The dependency rule](../.claude/rules/dependencies.md) is this project's policy for code that it
didn't write. It says what counts as a dependency, when one is allowed, and how to ask. This document
keeps only what the rule leaves to the project: the build-or-buy decisions, and the exceptions.

ADR-0024 (no third-party code) is the decision behind the policy.

## Approved exceptions

None. When the owner approves one, add it here and to **Approved exceptions** in the rule, with its
version and its reason.

## Register of build-or-buy decisions

| Need | Decision | Used by | Status |
| :- | :- | :- | :- |
| Reading and writing JSON and TOML | Use `cargobay-codec` 0.2.0 from crates.io, a first-party package | `mgod-diag`, `mgod-engine`, `mgod-mcp`, and `mgod-stdlib` | M2.2 adds it |
| Random test inputs and shrinking | Build in `mgod-testkit` | Tests in every crate | M1.3 |
| Test coverage | Use Rust's own instrumentation and `llvm-tools`, which `rustup` installs (ADR-0028) | `xtask` | M1.4 |
| MCP messages | Build in `mgod-mcp` | `mgod-mcp` | M4.3 |
| Password hashing and secure random tokens | Open. A homemade version would be a security hole, so this may qualify for an exception. | `mgod-stdlib` | The owner decides in M4.5 |
| Transport Layer Security (TLS), which encrypts network traffic | Open, for the same reason | `mgod-stdlib` | The owner decides when M8 is planned |
| Machine code and executable files | Build our own back end (ADR-0018) | A crate that M7 adds | In the backlog, as M7 |

### `cargobay-codec`

These facts were read from crates.io on December 26, 2026:

- Its only owner is `jabbott-iii`, one of the **Allowed publishers** in the rule.
- Its source is in `https://github.com/jabbott-iii/Cargobay`.
- Its license is Apache-2.0.
- Version 0.2.0 brings in no packages when another project uses it. Its one dependency,
  `cargobay-core`, is only for its own tests.

Check the owners and the tree again in the change that adds it. The package also reads JSON with
comments, so M3.5 must check that it can refuse everything that the JSON standard, RFC 8259, refuses.
