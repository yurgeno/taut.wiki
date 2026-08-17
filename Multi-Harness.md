# Multi-harness

TAUT's sources are harness-neutral; **harnesses are pluggable adapters** over
the same artifacts. One workspace can carry several toolchains side by side,
each through its harness's native mechanisms.

## What renders where (today's adapters)

| | claude-code | codex |
|---|---|---|
| Always-on instructions | `CLAUDE.md` | `AGENTS.md` |
| Skills | `.claude/skills/<name>/SKILL.md` | `.agents/skills/<name>/SKILL.md` |
| Agents | `.claude/agents/<role>.md` | via its config surface |
| Config (model, permissions, hooks) | `.claude/settings.json` | `.codex/config.toml` |
| MCP servers | `.mcp.json` | `.codex/config.toml` |
| Gate wiring | PreToolUse hooks + prompt sweep + session banner | PreToolUse + prompt sweep + session banner |

The per-harness trees are **disjoint by construction** — enabling both never
collides. Toggle harnesses from the panel or `taut.mjs apply
--enable-harness/--disable-harness` without a re-setup; secrets, selections
and memory survive every switch.

## Model profiles ride along

The pack's model ladder pins model + reasoning effort per role, **per
harness**, enforced through each harness's own config surface
(`settings.json` model/effort — workspace settings beat user defaults;
`config.toml` model keys). The gate advises when a live session deviates from
the pin.

## The design rules

- **Capability mapping, not lowest common denominator.** Each adapter maps the
  artifact model onto its harness's native mechanisms as fully as that harness
  allows; where a capability is weaker, the degradation is **recorded and
  surfaced** (lock, panel) — never hidden.
- **Enforcement strength may differ per adapter** and is honestly reported;
  see [[Security Model]].
- **The adapter set is open.** Supporting a new harness means adding its id to
  the registry (`lib/constants.mts`) plus its adapter seams — packs and
  workspaces never change shape. Adapter contributions are welcome:
  [CONTRIBUTING](https://github.com/yurgeno/taut/blob/master/CONTRIBUTING.md).
