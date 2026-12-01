# REA bounty workflows — command cheat sheet

All commands run through the CLI (`~/.local/bin/rea`, 6.9.0). Add `--json`
for machine-readable Evidence. Save every Evidence JSON under the hunt's
recon dir — never rely on `/tmp` (512 MB tmpfs, wiped on reboot).

## EVM bytecode (closed-source / unverified contracts)

```bash
# 1. Pull runtime bytecode (cast is at ~/.foundry/bin/cast).
cast code <address> --rpc-url <rpc> > /tmp/<name>.hex

# 2. Infer the dispatch interface (selectors, offsets, args, mutability).
rea inspect-evm-interface /tmp/<name>.hex hex --json > recon/<name>-evm-interface.json

# Raw bytes instead of hex:
rea inspect-evm-interface /tmp/<name>.bin raw --json

# Large bytecode: raise the producer limits (defaults: 4 MiB in, 16 MiB out, 30 CPU-s).
rea inspect-evm-interface /tmp/<name>.hex hex --json \
  --producer-limits '{"input_bytes":8388608,"output_bytes":33554432}'
```

Reading the result: `normalized_result` (or the walked `functions` list) holds
one row per inferred function: `selector`, `bytecodeOffset`, `dispatch`,
`arguments`, `stateMutability`. Cross-check interesting selectors against a
4byte-style lookup or the program's docs; REA does not resolve names.
Known selectors to recognise on sight: `06fdde03` name, `095ea7b3` approve,
`23b872dd` transferFrom, `a9059cbb` transfer, `70a08231` balanceOf,
`18160ddd` totalSupply, `313ce567` decimals.

Limits: no CFG, no storage layout, no decompile, no proxy resolution, no
source lookup. EOF (EF00) containers unsupported. Empty candidates do not
prove no interface. Compiler-version bytes in the metadata trailer are
declarations, not verified identity.

Worked example (2026-11-19): Venus Hub impl `0xb94925bF8Cc70d0F00226fA1f07d895Cb5Fbef4f`
on BSC → 75 functions. Files: `bughunter/recon/venus/hub-impl-runtime.hex`,
`bughunter/recon/venus/hub-impl-evm-interface.json`.

## Native binaries / ELF (static, no engine)

```bash
# Inventory + static facts for any artifact (ELF/PE/Mach-O/archive/APK...).
rea inspect-artifact /absolute/path/to/file --json

# Offline ELF layout needs caller-supplied pwntools (NOT installed).
# Native pseudocode/decompile needs a provider: Ghidra, Hopper, IDA or Kuna
# (NOT installed). Check what is configured:
rea capabilities
```

Solana `.so` programs are ELF files: `inspect-artifact` maps sections and
symbols, and Rust binaries can yield embedded cargo-auditable crate metadata.
sBPF disassembly through a native provider is unverified — exploratory only.

## JavaScript / Electron apps (no engine)

```bash
# Reconstruct a local JS/Electron app (dir or .asar).
rea analyze-javascript-application /absolute/path/to/app --json

# What does static analysis of the shipped artifact recover?
rea audit-release-exposure /absolute/path/to/artifact

# Compare two versions of a JS app (regression / silent-change hunting).
rea compare-application-versions <old-evidence.json> <new-evidence.json>
```

## WASM (needs WABT 1.0.42 — NOT installed)

```bash
rea inspect-wasm-artifact /absolute/path/to/module.wasm --json
rea compare-wasm-interfaces <a-evidence.json> <b-evidence.json>
```

Relevant to Arbitrum-style WASM targets (module interface diffs). Install
WABT only if a hunt actually needs it.

## When NOT to use REA

- The source repo is complete and available — use normal code audit.
- You need EVM CFG / storage slots / decompilation — REA's EVM primitive
  does not do that; use Panoramix/evm-decompiler or manual analysis instead.
- You need live execution, traces, or fork behaviour — use Foundry/cast.
