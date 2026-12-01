---
name: rea
description: Reverse-engineer closed-source targets for bug bounty hunting with the REA CLI (EVM bytecode, native binaries, JS/Electron apps). Use when a claim depends on a shipped binary or deployed bytecode, not on available source.
---

# REA — Reverse Engineer Anything

Use REA when the source is unavailable and the answer depends on a shipped
artifact: deployed-but-unverified EVM bytecode, a closed-source program binary
(Solana `.so` is ELF), a packaged JS/Electron app, or a WASM module. For
ordinary analysis of a complete source repository, use normal repository tools
and do not reach for REA.

## Installation (this VM)

- CLI: `~/.local/bin/rea`, version 6.9.0 (`npm install --global --prefix ~/.local rea-agents`).
- Repo (read-only reference + docs): `~/workspace/tools/rea` (morluto/rea, depth-1 clone, 2026-11-19).
- Node v24.22.1 meets REA's minimum (24.x >= 24.22.1). EVM path needs
  util-linux `prlimit` at `/usr/bin/prlimit` (present).
- No MCP server is registered: `rea setup` supports Claude Code / Codex /
  Cursor / Gemini CLI / Grok Build, not Muse. Work through the CLI. Manual
  stdio registration is possible later via the custom-connector-setup skill
  if MCP turns out to be worth it.
- **Providers NOT installed** (bring-your-own, install only when a hunt needs
  one): Ghidra, Hopper, IDA, Kuna (native decompile), JADX/apktool (Android),
  WABT 1.0.42 (WASM), pwntools (offline ELF layout / crash records). REA
  itself installs no engines and changes no user configuration.

## Workflows

See [references/bounty-workflows.md](references/bounty-workflows.md) for the
full command cheat sheet. The three bounty-relevant primitives:

### 1. EVM bytecode — interface inference (no engine needed)

```bash
# Pull deployed runtime bytecode, then infer the dispatch interface.
cast code <impl-address> --rpc-url <rpc> > /tmp/target.hex
rea inspect-evm-interface /tmp/target.hex hex --json > /tmp/target-evm.json
```

Returns inferred selectors, byte offsets, argument strings and state
mutability (via bundled EVMole 0.9.3, offline). Selectors/args/mutability are
**inferences, not a verified ABI** — function names are not looked up.
EOF-style EF00 containers return `unsupported_target`. No CFG, storage layout,
decompile, or proxy resolution in this primitive (separate increments).

Proven on this VM (2026-11-19): Venus Hub impl `0xb94925bF…` (BSC, 23,914
bytes, closed source) → 75 functions incl. ERC20 dispatch. Evidence saved at
`bughunter/recon/venus/hub-impl-evm-interface.json`.

### 2. Native binaries / ELF (static inspection needs no engine)

Built-in static inspection: ELF sections/segments/symbols, Go module info,
Rust crate metadata (cargo-auditable), DWARF units, hardening flags, PE
imports/certificates. Full pseudocode/decompile needs a native provider
(Ghidra/Hopper/IDA/Kuna) — not installed.

Solana `.so` programs are ELF: `inspect_artifact` / offline ELF layout can
map sections and symbols of a closed-source program (e.g. Kamino Liquidity),
but sBPF disassembly quality through a native provider is unverified — treat
any such result as exploratory until cross-checked.

### 3. JavaScript / Electron apps (no engine needed)

```bash
rea analyze-javascript-application /absolute/path/to/app --json
rea audit-release-exposure /absolute/path/to/artifact
```

Returns modules, imports, source maps, routes, IPC boundaries, native
add-ons, and what static analysis of the shipped artifact recovers. Use for
web/app lanes where only the shipped bundle is available. Linux needs a
procps-compatible `ps`.

## Evidence discipline

REA returns Evidence records with explicit confidence (`inferred` for EVM
interfaces). Preserve the distinction the tool makes: observation vs
derivation vs inference vs unknown. A recovered selector is not a confirmed
function; an empty result does not prove no callable interface. Keep the
full JSON Evidence file with the hunt's recon notes; quote selectors/offsets
from it, don't re-derive them by hand.

## Upstream docs (in the cloned repo)

- `docs/guides/evm/evm-bytecode.md` — EVM evidence semantics + limits.
- `docs/guides/native/native-investigation.md` — native analysis + providers.
- `docs/guides/javascript/javascript-application-workflows.md` — JS/Electron.
- `.agents/skills/reverse-engineer-anything/SKILL.md` — upstream agent skill
  (MCP-oriented; the CLI commands map 1:1 to the MCP tools).
- `docs/reference/mcp-contracts.md` — full tool catalog.
