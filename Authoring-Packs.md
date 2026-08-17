# Authoring packs — orientation

The complete walkthrough is
[docs/TUTORIAL.md](https://github.com/yurgeno/taut/blob/master/docs/TUTORIAL.md)
(builds the `react-demo` pack file by file); the reference for every field is
[docs/PACK.md](https://github.com/yurgeno/taut/blob/master/docs/PACK.md).
This page is the map.

## Pack layout

```
your-pack/
├─ pack.json                  # pack descriptor (name shows in status/panel)
├─ skills/<name>/SKILL.md     # shared skills (optional layer)
├─ agents/<name>.md           # shared agents
├─ docs/LAWS.md               # core document — ships into EVERY workspace
├─ docs/FLOW-<name>.md        # flow = documented launch order over skills
├─ catalog/mcp.json           # MCP pins + env variable NAMES
└─ <project>/                 # one folder per project / deployment
   ├─ deployment.json         # values: repo map, mode, model ladder, …
   ├─ skills/ · runbooks/     # project-specific artifacts
   └─ repos/<repo>/…          # per-repo working knowledge
```

A skill declares its own wiring in frontmatter — `metadata.taut`:
which `agents` it launches, which `repos` it binds to, what it `requires`
(e.g. `atlas`), its `role`. Agents are installed **only** when a selected
skill names them.

## What the compile validates

The only meaningful check of a pack is **compiling it** — that is exactly what
CI should run. A compile fails on: broken frontmatter, unbalanced capability
markers, an artifact bound to a repository outside the map, a flow sequence
naming a skill that does not exist, unresolvable runbook/descriptor
references, a malformed MCP catalog, a `sessionTier` naming no ladder rung.
Full list: [PACK.md §10](https://github.com/yurgeno/taut/blob/master/docs/PACK.md).

What it cannot catch: whether your instructions are *good*. That is what
review is for.

## Habits that keep a pack healthy

- **One job per skill**; compose small skills into flows.
- **Harness-neutral bodies** — never write a mount path (`.claude/…`) inside
  a skill or agent body; name the other artifact instead. The same source
  compiles for every enabled harness.
- **Names, never values** — the catalog declares env variable NAMES; values
  live in each developer's `<workspace>/.taut/local.env`.
- **Explicit stops** — a skill ends by showing an artifact, not by momentum.
- **Descriptors state what is TRUE of the repo**, anchored to the commit they
  were derived from; a stale descriptor is worse than none.
- **Validate before you push; let CI compile the pack on every merge request.**
