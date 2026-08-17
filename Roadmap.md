# Roadmap — directions, not promises

These are the directions under active consideration, in rough priority order.
None carries a date; all are open to influence — open an
[issue](https://github.com/yurgeno/taut/issues) to argue priority, or a PR to
make one real.

### Signed workspaces
Pack releases and locks signed (ed25519 / Sigstore-class), with the gate
verifying signatures — upgrading workspace integrity from checksums to
cryptography, and closing the honest gap named in [[Security Model]].

### Pack authoring kit
`taut pack init` / `new-skill` / `publish`-style scaffolding: write your
skills and agents, and the CLI assembles, validates and packages a
distribution-ready pack from the command line. Authoring a pack should be a
guided path, not an expert craft.

### Staged rollouts
A pack update reaches a canary group of workspaces first; a regression is one
re-pin away from rolled back. Updates should be as safe as deploys.

### Skill test harness
Executable golden scenarios per skill (ticket in → artifact out), run by the
pack validation — growing the compile gate from "it compiles" to
"it behaves".

### Fleet telemetry
Usage and outcome signals from workspaces — what fires, fails, or gets
bypassed — feeding pack maintenance decisions with evidence instead of
anecdotes.

### More harness adapters
The adapter set is open by design; each new harness is an adapter, not a
rewrite. See [[Multi-Harness]] and
[CONTRIBUTING](https://github.com/yurgeno/taut/blob/master/CONTRIBUTING.md).
