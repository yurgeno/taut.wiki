# Quickstart — five minutes with the community pack

Requires **Node ≥ 24** (the compiler runs TypeScript natively — no build step)
and git, on **Linux or macOS** — the only supported and tested platforms
(Windows: inside WSL).

The engine ships no content — install the public starter pack,
[taut-data-community](https://github.com/yurgeno/taut-data-community), alongside
it. The pack is generic: setup scans YOUR landscape, connects the repositories
it finds, and scaffolds a descriptor per repo in the workspace.

```bash
git clone https://github.com/yurgeno/taut.git
git clone https://github.com/yurgeno/taut-data-community.git ~/taut-data
cd taut
node taut.mjs setup
```

Two things to know before you answer:

1. **Member repos are scanned from the workspace folder's PARENT** (two levels
   deep) — give a workspace path inside the folder that holds your
   repositories; the folder is created if it does not exist.
2. After compiling, open the workspace with your harness and run
   **`/workspace-init`** — it studies each connected repository (read-only) and
   fills the workspace-owned descriptors with verified working knowledge. Then
   `/workspace-check` proves the workspace is READY.

Setup asks, in order: data pack → deployment → workspace folder → member repos
→ harness(es) → Atlas (say `disable` unless you know what it is) → mode →
session language (only when the deployment declares a choice) → skills → MCP
servers — then compiles.

Open the compiled workspace with your harness and work. From the workspace
folder:

```bash
node ui          # the acting panel (status, toggles, update/repair)
node ui status   # actualization: your pins vs engine & pack HEADs
node ui check    # readiness: integrity, live gate probe, repos, MCP
```

## Next steps

- **Adapt the community pack** — rename its `starter/` project, write your laws,
  curate the repo map: [manual/ADAPTING.md](https://github.com/yurgeno/taut-data-community/blob/master/manual/ADAPTING.md).
- **Author your own pack** — [docs/TUTORIAL.md](https://github.com/yurgeno/taut/blob/master/docs/TUTORIAL.md)
  builds one file by file; [[Authoring Packs]] is the orientation.
- **Fill secrets** (if your pack pins MCP servers that need them) in
  `<workspace>/.taut/local.env` — names are prefilled, values never enter git,
  and nothing needs to be exported: the bundled launcher reads the file itself.
- **Working on TAUT itself?** `npm install && npm test` (typecheck + suite;
  dev-dependencies only).
