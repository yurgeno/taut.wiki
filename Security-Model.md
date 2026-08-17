# Security model — what is enforced, and what is honestly not

## The enforcement surface

- **The integrity gate** — wired into the harness's hooks. A managed skill or
  agent whose file was edited outside the pipeline is **blocked at invocation**
  (fail-closed); drifted core artifacts flag every prompt; managed invocations
  are logged to instance telemetry. Heal with `repair`, or change the pack and
  recompile.
- **Strict mode** — only the compiled toolchain runs: foreign skills,
  workspace-file-backed agents and MCP servers not in the manifest are denied
  at invocation. Harness built-ins stay untouched. `normal` mode relaxes this
  for private experimentation while the managed set stays guarded.
- **`taut.lock`** — engine commit + pack commit + sha256 per installed file:
  full provenance for any session, one line to audit.
- **The panel** — loopback-only; every mutating action is token-guarded.

## Secrets

The pack declares env variable **NAMES** only (`catalog/mcp.json`). Values
live in each developer's `<workspace>/.taut/local.env` — outside git, outside
the pack. MCP servers launch through the bundled launcher
(`.taut/mcp-launch.mjs`), which reads that file itself at server start:
**nothing is ever exported into your shell profile**, and rotating a secret is
editing one local file.

## The honest boundary

The gate is a **guardrail, not a vault**. It rides the harness's hook
mechanism and runs on a machine its user controls — it reliably stops
accidents, drift and "just a quick local tweak", and it makes every
bypass loud. It is **not** a cryptographic boundary against a determined local
user. Two consequences:

1. Treat it as drift-control and provenance, not as protection from a hostile
   colleague — that threat is handled where it belongs: in your pack repo's
   review process (protected branches, CI-gated merges).
2. Cryptographic signing of pack releases and locks is on the [[Roadmap]] —
   from checksums to signatures.

## Reporting

Found a hole in the enforcement surface (gate bypass, strict-mode escape,
panel token guard)? Please report privately —
[SECURITY.md](https://github.com/yurgeno/taut/blob/master/SECURITY.md).
