# Web3 audit — 2026 deltas (from Claude-BugHunter)

Harvested from `elementalsouls/Claude-BugHunter`'s `web3-audit` skill
("Operator Notes", engagement-derived 2026 additions). CBH and
Agentic-Bug-Hunter share lineage — their web3-audit skills differ by only
56 lines (verified by diff 2026-11-19); this file is the CBH-only delta.
Full source: `~/workspace/tools/Claude-BugHunter/skills/web3-audit/SKILL.md`.

## Bug classes still paying in 2026

- **Flash-loan attacks** remain top-paid on Immunefi. The primitive
  (borrow big, manipulate oracle, drain, repay) keeps reappearing because
  new protocols ship composability assumptions that don't hold under
  flash-loaned imbalance.
- **Reentrancy IS still paying** — new protocols keep shipping ERC-777 /
  hooks / callbacks. The 2023–2025 paid corpus has 40+ reentrancy bugs
  against post-Checks-Effects-Interactions codebases (cross-function
  reentrancy, read-only reentrancy via view functions called mid-flight).
- **Oracle manipulation** still pays heavily but is harder. Most projects
  use Chainlink now — the target is the **secondary** oracle (TWAP from a
  low-liquidity Uniswap V2 pair, the protocol's own internal oracle, a
  stale fallback path). Audit the failover chain, not just the primary feed.

## What's new since the vendored content was written

- **EIP-1153 (transient storage, 2024)** — new reentrancy classes:
  transient-storage reads cached across one transaction can desync from
  persistent storage. Audit any `tload`/`tstore` usage for
  read-after-external-call.
- **EIP-7702 (Pectra, 2025)** — EOA-to-smart-account upgrades. New
  ATO-like primitives via re-delegation: an EOA signed-once can delegate
  to an attacker-controlled contract, then signature replay across
  delegations.
- **Account abstraction (ERC-4337 bundlers)** — paymaster sponsorship
  abuse and bundler griefing. Paymaster contracts without strict sender
  allowlists drain on first call.
- **ZK-rollup bridge bugs** — proof-replay across rollups, off-chain
  prover compromise, sequencer censorship leading to forced-inclusion
  edge cases.
- **LST/LRT depeg dynamics** — liquid-staking/restaking tokens that assume
  a 1:1 peg under loss conditions; oracle assumes peg, market reflects
  depeg, liquidation logic breaks.

## Tool stack for 2026

- EVM: Foundry (`forge test --gas-report --debug`, `forge fuzz`,
  `forge inspect` for storage layout); Slither + Echidna; Mythril for
  symbolic execution on smaller contracts; tenderly.co for forking +
  simulation.
- Solana: Anchor framework, sealevel-attacks corpus (curated PoCs by
  Anchor maintainers), soteria-sec / sec3 scanner.
- Move (Aptos, Sui): move-prover, `aptos move test`.
- Cross-chain: Hyperlane and LayerZero each have audit-tooling repos;
  bridge bugs require simulating both endpoints, not just one.

## Pre-dive kill signals

- TVL under $500K isn't worth audit time unless the bounty floor is high.
- Audit firm already covered it = low ROI unless you find what they
  missed — read the audit report's **scope-exclusion** section for what
  they explicitly did NOT audit (oracles, governance, off-chain
  components, frontend, admin path).
- Multisig > 5 signers + timelock > 48h = low rug-pull risk; a finding
  requiring team-malicious assumptions is low-impact and likely out of
  scope per Immunefi's "centralization risk" exclusion.

## Reporting discipline (Immunefi)

- Foundry PoC is required; submission without PoC is auto-rejected.
- The PoC must be a **single `forge test` invocation** proving the impact,
  with explicit `assertEq` on the drained balance / minted token /
  corrupted state. A PoC needing manual setup ("first deploy this, then
  call that") usually gets downgraded.
- Severity claims must use the program's severity matrix exactly — a
  critical against a $500K protocol pays differently than against a $500M
  one. Read the program's specific severity assignment before claiming
  Critical.
