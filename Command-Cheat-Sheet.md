# Command cheat sheet

`node taut.mjs --help` is the canonical, always-current reference. This page is
the at-a-glance version. Inside a compiled workspace every verb is also
available as `node ui <verb>`, pre-scoped to that workspace; bare `node ui`
opens the panel.

| Command | What it does |
|---|---|
| `taut.mjs setup` | compile a workspace from a pack (interactive, or `--answers <file> --yes`) |
| `taut.mjs status` | actualization: your engine + pack pins vs their HEADs, integrity, MCP pins |
| `taut.mjs check` | readiness self-test: integrity, live gate probe, repos, MCP handshakes |
| `taut.mjs verify` | hash every installed artifact against `taut.lock` |
| `taut.mjs update` | re-pin to current engine + pack and recompile (`--data-only` = pack only) |
| `taut.mjs repair` | restore the recorded state — heal drifted artifacts |
| `taut.mjs apply` | batched toggles: `--enable/--disable-skill · -mcp · -harness`, `--connect/--disconnect-repo`, `--mode strict\|normal`, `--chat-language <code>` (only when the deployment declares a session-language choice) |
| `taut.mjs repo-scaffold` | scaffold missing per-repo knowledge files |
| `taut.mjs panel [--port N]` | the acting panel (loopback-only; mutating actions token-guarded) |

Useful flags: `--workspace <dir>` (any verb, from outside the workspace),
`--json` (status/check/verify — machine-readable), `--data <dir>` (setup:
explicit pack).

## Non-interactive setup

```bash
node taut.mjs setup --answers answers.json --yes --data <pack>
```

`answers.json` keys: `deployment` (project name, or `"none"`), `workspace`,
`repos` (path list or `"scan"`), `harnesses` (any subset of the supported
set), `atlas` (the Atlas engine folder — the value IS the location; omit or
`false` to disable), `mode` (`normal`/`strict`), `chatLanguage` (a language
code — valid ONLY when the deployment declares a session-language choice),
`skills` / `mcp` (lists or `"all"`).

## How the pack is found

Resolution order, first hit wins:

1. `--data` / answers `data`
2. the workspace's own binding in `.taut/local.json`
3. `TAUT_DATA` environment variable
4. `<workspace-parent>/taut-data` — the **sibling convention**: one pack
   serves every workspace of a landscape
5. `~/taut-data` (global fallback — where the setup error suggests cloning
   [taut-data-community](https://github.com/yurgeno/taut-data-community))
6. the engine checkout itself (pre-split single-repo layout)

The chosen pack is recorded in `.taut/local.json` and **pinned** in
`taut.lock` next to the engine pin — `status` and `update` judge both axes.
