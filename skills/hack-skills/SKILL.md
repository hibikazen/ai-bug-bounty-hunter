---
name: hack-skills
description: Selective router into yaklang/hack-skills (102 agent skills, MIT): 2 EVM/DeFi playbooks + 6 web playbooks (IDOR/BOLA, auth bypass, race condition, business logic, subdomain takeover). Use when hunting a web2 target or a web/app lane, or when an EVM/DeFi audit needs the classic checklist — read the selected skill from the repo clone first.
---

# Hack-Skills (selective router)

Upstream: `yaklang/hack-skills` (MIT, 2,776 stars, created 2026-04-07, commit `6fbf0bc`).
Repo copy (pristine, read-only reference): `~/workspace/tools/hack-skills/`.
This skill is a **router + index**, not a copy of the pack: only 8 of the
pack's 102 skills are selected here. Read the files below from the repo
when the work needs them.

## Why a router, not a full install

Installing all 102 skills would flood the catalog with out-of-scope
material: Active Directory attack chains, Windows/macOS/Linux privilege
escalation, binary exploitation, kernel exploitation, CTF crypto, forensics
and steganography. That is pentest/CTF breadth, not bounty hunting.
What this pack uniquely adds on top of `agentic-bug-hunter` +
`security-audit` + `cbh-hunt-patterns` is the **classic EVM/DeFi
checklist** and **deep web playbooks** (business-logic 711 lines,
race-condition 526, auth-bypass 441) — that is what this skill routes to.

## Honest limits — read before trusting these playbooks

- The two blockchain skills are **classic textbook level**: reentrancy
  (4 variants), overflow pre/post Solidity 0.8, `tx.origin`, delegatecall,
  signature replay, CREATE2, flash-loan oracle manipulation, MEV
  sandwich/JIT/liquidation, first-depositor vault attack, governance
  flash-borrow, bridge exploits, fee-on-transfer tokens.
- **Zero Solana / Anchor / SVM / Rust / Move.** Zero EIP-7702, ERC-4337,
  EIP-1153 transient storage (only EIP-712 errors mentioned). No
  2024–2026 deltas (permit2, Uniswap v4 hooks, LST depeg, ZK bridges).
  For Solana work, use `agentic-bug-hunter`; for current EVM deltas, use
  `references/web3-2026-deltas.md` there.
- A playbook match is a **hypothesis, not a finding**. Hunt with the
  `agentic-bug-hunter` workflow (scope first, 7-Question Gate, kill weak
  findings fast), validate with `security-audit`'s adversarial discipline,
  and re-derive the central claim from live contract getters before
  filing (`bounty_filing_verification`). No PoC, no filing.
- The pack's own Harmless PoC Policy neutralises destructive proofs
  (`SLEEP` instead of `DROP`, no `FLUSHALL`/shutdown) while keeping RCE
  and reverse shells as access primitives — aligned with our PoC-first
  discipline, not a substitute for it.

## When to use

- **EVM/DeFi audit**: read `smart-contract-vulnerabilities` first for the
  class checklist, then `defi-attack-patterns` when the bug is part of a
  protocol-level exploit (oracle, flash loan, governance, bridge).
- **Web2 target or a web/app lane** of a Web3 program (frontend, admin
  panel, indexer API, mobile backend): read the matching web skill below
  before testing that class — each one has payloads, bypass matrices and
  verification criteria.
- Do NOT use for smart-contract work beyond the classic checklist, and do
  NOT use the 94 unselected skills in the clone for bounty work without a
  fresh evaluation — they were excluded deliberately.

## Selected skills index (8)

Base path: `~/workspace/tools/hack-skills/skills/`

### Blockchain & smart contract (2)

- `smart-contract-vulnerabilities/SKILL.md` (314 lines) + `SOLIDITY_VULN_PATTERNS.md` (460 lines) — Reentrancy x4 (single, cross-function, cross-contract, read-only incl. Curve `get_virtual_price()` case), integer overflow, access control (`tx.origin` vs `msg.sender`), delegatecall storage collision, randomness, flash loans, signature replay, front-running/MEV, CREATE2. Side-by-side vulnerable vs fixed code in the patterns file.
- `defi-attack-patterns/SKILL.md` (355 lines) — Flash-loan oracle manipulation (spot vs TWAP vs Chainlink staleness incl. L2 sequencer risk), MEV sandwich/JIT/liquidation, precision loss, governance exploits, bridge vulnerabilities, token-standard pitfalls (FoT).

### Web — auth & authorization (3)

- `idor-broken-object-authorization/SKILL.md` (336 lines) — 8-category systematic IDOR testing, ORM filter-chain leaks (Django/Prisma/Ransack). Use when requests expose object IDs, tenant boundaries or writable fields.
- `api-authorization-and-bola/SKILL.md` (47 lines) — BOLA/BFLA, mass assignment, object-level authz. Short router-style file; pair it with the IDOR skill above for depth.
- `authbypass-authentication-flaws/SKILL.md` (441 lines) — Password-reset 22-pattern matrix, captcha bypass (20 methods), insecure randomness (UUID v1 / `mt_rand` / ObjectId). Use for login, recovery, MFA and session-boundary flaws.

### Web — business logic & race (2)

- `business-logic-vulnerabilities/SKILL.md` (711 lines) + `CHECKLIST.md` (375) + `METHODOLOGY.md` (337) + `SCENARIOS.md` (1,095) — Payment manipulation matrix (10 attacks), state-machine bypass, coupon/stock race. Deepest file in the selection; read METHODOLOGY + CHECKLIST before testing a payment/coupon workflow.
- `race-condition/SKILL.md` (526 lines) — TOCTOU model, HTTP/1.1 last-byte sync, HTTP/2 single-packet attack, Turbo Intruder templates. Use for one-time operations (coupons, rewards, claims), rate-limit bypass and limit-overrun checks.

### Web — infrastructure (1)

- `subdomain-takeover/SKILL.md` (247 lines) — Dangling DNS (CNAME/NS/A), cloud-service fingerprinting, verification bypass, multi-provider takeover playbooks. Use when recon finds dangling records.

## Not installed (deliberately)

The other 94 skills in the clone (AD/Kerberos/NTLM, Windows/macOS/Linux
privesc, container/K8s escape, pwn/heap/kernel/V8, RE, crypto-CTF,
forensics/stego, mobile, LLM prompt-injection beyond scope) were evaluated
2026-11-30 and excluded: out of scope for bounty hunting as Andra runs it
(smart-contract first, PoC-proven, email-only, no fee, no passport KYC).
The pack's master entry `hack/SKILL.md` (248 lines, quality gate + router
for authorized pentest) also lives in the clone — read on demand for a
web/API pentest engagement, but our methodology already lives in
`agentic-bug-hunter`, so it is not installed as a skill.

## Updating

To pull upstream fixes: `git -C ~/workspace/tools/hack-skills pull --ff-only`
(verify with `git log --oneline -5` first; the clone must stay pristine —
never commit hunting notes into it). If an update adds a genuinely new
blockchain/web skill, evaluate it before adding it to the index above.
