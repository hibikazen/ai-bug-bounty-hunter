---
name: evm-decompile
description: Rebuild byte-identical, fuzz-proven Solidity for an unverified EVM contract (address + RPC) so it can be audited with Slither/Foundry. Use when a hunt target's contract has no published source — read the upstream skill in the repo clone first, work per-target under the hunt workspace, and never submit to Sourcify or any explorer without Andra's explicit go.
---

# evm-decompile (Muse wrapper)

Upstream: `aaronjmars/evm-decompile` (MIT, created 2026-11-30, commit
`db81a17`, 2 commits, 0 stars at install — **brand-new and unproven**,
treat as experimental until it proves itself on a real target).
Repo copy (pristine, read-only reference): `~/workspace/tools/evm-decompile/`.
The upstream `SKILL.md` (86 lines) in that clone is the authority for the
flow; this file adapts it to this VM and to Andra's hunt workflow. The
upstream `install.sh` (`curl | bash`) was **not run** — clone + wrapper,
as with every other skill here.

## What it does, and why it matters here

Takes an unverified contract (address + RPC for its chain), fetches its
live code and deploy transaction, and rebuilds a `Contract.sol` that
compiles to the same runtime and creation bytecode. It proves the match
three ways: byte compare after a metadata strip, a 60-cell compile grid
over solc settings, and a differential fuzz test (10,000+ calls, rebuilt
vs live contract side by side). Output is real compiling Solidity + a
Foundry project — so Slither and fuzzers can run on it.

This fills the gap REA leaves: REA/EVMole only infers selectors +
interface (Venus Hub impl `0xb94925bF` → 75 inferred functions, no
CFG/storage/decompile). evm-decompile aims at testable source. Direct
candidates from past hunts: the PancakeSwap bCAKE Farm Booster impl
(`0xE4FAa3Ef…`, never read) and any future unverified impl in scope.

## When to use

- A contract in a hunt's scope has **no verified source** on the
  explorer/Sourcify, and the finding depends on its logic (not just its
  interface).
- Before a pass-1 wave stalls on "source not public": decompile first,
  then hunt the rebuilt source like any other target — but remember the
  rebuilt source is evidence of *bytecode behaviour*, not the author's
  code; a finding still needs a live PoC against the real contract
  (`bounty_filing_verification`).
- Do NOT use for Solana/SVM, zkSync Era, Starknet, or any chain with its
  own compiler. Proxies are untested upstream — expect partial results.

## How to use (Muse adaptation)

1. **Read the upstream skill first**: `~/workspace/tools/evm-decompile/SKILL.md`
   plus the references it names (`references/matching-playbook.md`,
   `references/settings-grid.md`, `references/fuzz-test.md`,
   `references/vm-runbook.md`). Follow its Flow (fetch → fingerprint →
   draft → grid → diff loop → fuzz → local prove → stop and report).
   `K` = `~/workspace/tools/evm-decompile/scripts/`. Run Python with `-I`.
2. **Work dir**: per target, under the hunt's workspace, e.g.
   `~/workspace/bug-bounty/<hunt>/decompile/<tag>/` (with the layout from
   the upstream skill: `chain/`, `fingerprint.json`, `Contract.sol`,
   `settings.json`, `result.json`, `forge/`). Never work inside the clone
   — it must stay pristine and git-ignored work dirs do not exist there.
3. **Setup on this VM (verified 2026-12-01)**:
   - Python 3.12 ✓, C compiler (cc/gcc) ✓, 4 vCPU / 6 GB RAM.
   - Foundry 1.9.0 at `~/.foundry/bin` — exec shells do NOT source
     `~/.bashrc`, so prefix every command:
     `export PATH="$HOME/.foundry/bin:$PATH"`.
   - No standalone `solc`. Get the exact version per target with
     `solc-select` from the slither venv:
     `~/workspace/tools/venvs/slither/bin/solc-select install <version>`
     then `use <version>` (already installed: 0.6.12, 0.8.6, 0.8.9,
     0.8.16, 0.8.17, …). The skill fetches the version from the CBOR
     metadata; `vm_setup.sh`'s solc fetch is for throwaway VMs, not local.
   - RPC URL per target in `$RPC_URL` (env var only — never print it,
     never write it to a file; `fetch_chain.py` and `verify_local.py`
     never print it). Use the working public RPC list from `~/TOOLS.md`;
     an **archive node is recommended** (`fetch_chain.py` finds the
     creation tx by binary search). No API keys beyond the RPC itself.
   - **No E2B**: no key, no `pip install e2b`. Heavy steps (grid, name
     brute force, fuzz) run locally on this VM. Large/via-IR contracts
     (5–8 KB) can take hours upstream; on 4 vCPU / 6 GB expect slower —
     run long jobs detached (`nohup … > log 2>&1 &`) and poll with short
     exec calls, never a long foreground wait.
   - `python3 -I ~/workspace/tools/evm-decompile/scripts/doctor.py`
     checks the setup (needs `$RPC_URL` for the RPC line).
4. **Limits of the run**: at most 30 diff rounds; plateau stop — if the
   best match percent has not moved in 6 rounds (or ~120 tool calls),
   stop, write `result.json` as partial with the best cell, remaining
   hunks and blocker, and report. Do not keep trying.
5. **Report honestly, always**: which names are real (signature DB) vs
   brute-forced collisions (same 4-byte selector, almost never the
   author's name); event names are proven by full 32-byte topic match.
   A wrong event name changes the bytes — never invent one; if an
   unknown event/error name blocks a full match, stop with a partial
   result and name the blocker.

## Hard rules (no exceptions)

- **Never submit to Sourcify or any explorer without Andra's explicit
  go.** Submission is public and permanent (source + collision names
  become visible, signature databases learn them). The upstream skill
  asks first; so do we — twice: the decompile itself never submits.
- Keys never go into a file or a VM. RPC URL in env vars only.
- A decompiled source is **not** the author's source and not proof of a
  finding on its own. Findings from rebuilt source must be re-proven
  against the live contract (fork PoC / live calls) before filing.
- Do not run the decompile against contracts outside a hunt's scope,
  and never against mainnet targets the program excludes.

## Honest limits (upstream, stated in its README)

- Source is bytecode-identical, not the author's original: comments,
  variable names and internal structure are reconstructed.
- Function/custom-error names not in a database are brute-forced to the
  same 4-byte selector; the report must say which names are real.
- An event/custom-error name no database knows can block a full match.
- The metadata hash never matches (it hashes the original source text),
  so Sourcify shows a partial `match`, never `exact_match`.
- Submitting to Sourcify is public and permanent; the skill always asks first.
- Proxies are untested.

## Updating

To pull upstream fixes: `git -C ~/workspace/tools/evm-decompile pull --ff-only`
(verify with `git log --oneline -5` first; the clone must stay pristine —
never commit hunting notes into it). Upstream is 2 commits old at install;
re-check its README before trusting a new release, and re-run
`tests/test_kit.py` (needs `solc`) after any pull.
