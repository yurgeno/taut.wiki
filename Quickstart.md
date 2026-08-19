# Quickstart — five minutes with the bundled example pack

Requires **Node ≥ 24** (the compiler runs TypeScript natively — no build step)
and git, on **Linux or macOS** — the only supported and tested platforms.

```bash
git clone https://github.com/yurgeno/taut.git
cd taut
node taut.mjs setup
```

The interactive setup resolves the bundled example pack (`taut-data/` — the
`react-demo` tutorial project). Two things to know before you answer:

1. **Member repos are scanned from the workspace folder's PARENT** — put the
   workspace next to your repositories.
2. The example's one mapped repo is fictional, so stub it first:

```bash
mkdir -p ~/react-land && git init -q ~/react-land/react-app
# then answer the workspace question with: ~/react-land/ws
```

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

- **Author your own pack** — [docs/TUTORIAL.md](https://github.com/yurgeno/taut/blob/master/docs/TUTORIAL.md)
  builds one file by file; [[Authoring Packs]] is the orientation.
- **Fill secrets** (if your pack pins MCP servers that need them) in
  `<workspace>/.taut/local.env` — names are prefilled, values never enter git,
  and nothing needs to be exported: the bundled launcher reads the file itself.
- **Working on TAUT itself?** `npm install && npm test` (typecheck + suite;
  dev-dependencies only).
