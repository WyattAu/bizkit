# AGENTS.md: bizkit

**What this is**: Rust workspace (`crates/`), specified by `REQUIREMENTS.md`
(measurement tier MS-1, audit 2026-12-09 wave 2).

## Where the truth lives

| Concern | File |
|---|---|
| Requirements | `REQUIREMENTS.md` |
| Workspace manifest | `Cargo.toml` |
| Crates | `crates/` |

## Rules

Scripts are canonical; tests pass before every push; decisions get ADRs
in `docs/adr/`; never weaken a gate to go green (OMNI-CORE 1, AGENTS
rule 2 in engineering-standards).
