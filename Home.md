# TAUT — Toolchain Actualization Under Trust

Compile, actualize and guard **agent workspaces**: versioned sources (skills,
subagents, laws, runbooks, per-repo knowledge, MCP pins, model profiles) become
a ready-to-work folder for your agent harness — hash-locked, runtime-guarded,
deliberately updatable. Zero runtime dependencies; TypeScript executed natively
by Node ≥ 24; Linux and macOS only (tested on both).

> **Where truth lives:** the canonical reference is versioned **with the code**
> in [`docs/`](https://github.com/yurgeno/taut/tree/master/docs) — it changes in
> the same commit as the behavior it describes. This wiki is the complementary
> layer: orientation, FAQ, recipes, and the roadmap.

## The model in one glance

| Piece | What it is | Lives |
|---|---|---|
| **Engine** | compiler · lock · integrity gate · panel — ships no content | this repository (Apache-2.0) |
| **Data pack** | everything your team's toolchain *says*: skills, agents, laws, runbooks, deployment values | your (usually private) pack repository |
| **Workspace** | the compiled folder you open with your harness | generated on each machine — disposable |

Change behavior by changing the **pack** and recompiling — never by editing the
workspace. A managed artifact edited outside the pipeline is blocked at
invocation by the gate.

## Start here

| You want to… | Go to |
|---|---|
| Try TAUT in five minutes | [[Quickstart]] |
| Get a ready-made pack for any project | [taut-data-community](https://github.com/yurgeno/taut-data-community) — the public starter pack |
| Understand the moving parts | [[Core Concepts]] |
| Look up a command | [[Command Cheat Sheet]] |
| Write your own pack | [[Authoring Packs]] → then [docs/TUTORIAL.md](https://github.com/yurgeno/taut/blob/master/docs/TUTORIAL.md) |
| Run several harnesses side by side | [[Multi-Harness]] |
| Understand what is (and is not) enforced | [[Security Model]] |
| Fix something | [[FAQ and Troubleshooting]] |
| See where this is going | [[Roadmap]] |

## Canonical references

- [README](https://github.com/yurgeno/taut#readme) — overview + quickstart
- [HANDBOOK](https://github.com/yurgeno/taut/blob/master/docs/HANDBOOK.md) — using compiled workspaces
- [PACK.md](https://github.com/yurgeno/taut/blob/master/docs/PACK.md) — the pack-authoring reference
- [TUTORIAL](https://github.com/yurgeno/taut/blob/master/docs/TUTORIAL.md) — a complete pack, file by file
- [taut-data-community](https://github.com/yurgeno/taut-data-community) — the public starter data pack (generic dev flow + workspace-init/-check)
- [CONTRIBUTING](https://github.com/yurgeno/taut/blob/master/CONTRIBUTING.md) · [SECURITY](https://github.com/yurgeno/taut/blob/master/SECURITY.md)
- `node taut.mjs --help` — the full command reference
