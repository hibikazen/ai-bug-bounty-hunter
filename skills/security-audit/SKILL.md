---
name: security-audit
description: Multi-phase security audit workflow (Cloudflare's security-audit skill): reconnaissance with a coverage ledger, coverage-led hunting waves with critic passes, adversarial candidate validation, schema-validated findings. Use for full codebase audits; guidance mode for focused security questions.
---

# Security Audit (Cloudflare)

Upstream: `cloudflare/security-audit-skill` (MIT), the skill that seeded
Cloudflare's vulnerability discovery harness. Repo copy (pristine upstream):
`~/workspace/tools/security-audit-skill/`. This skill dir holds a working copy
of the upstream skill files plus the bounty adaptations below.

## When to use

- **Full audit mode** — an explicit request to audit or pen-test a codebase,
  or a bug bounty hunt pass. Run all six phases.
- **Guidance mode** — security questions, focused reviews, triage, or
  investigating one specific finding. Use only the relevant parts; do not
  run all six phases or create audit artifacts.

## The workflow (six phases)

Read [references/UPSTREAM-SKILL.md](references/UPSTREAM-SKILL.md) first — it
is the authoritative workflow. Summary:

1. **Reconnaissance** — map architecture, trust boundaries, input surfaces,
   prior evidence; write `architecture.md` + deterministic
   `coverage-ledger.json`. See [references/RECONNAISSANCE.md](references/RECONNAISSANCE.md).
2. **Coverage-led hunting** — isolated hunters own ledger units; a fresh
   coverage critic after each wave finds gaps (unmapped entry points,
   unchecked parallel paths, missing lifecycle modes). See
   [references/HUNTING.md](references/HUNTING.md) and
   [references/ATTACK-CLASSES.md](references/ATTACK-CLASSES.md) plus the
   domain companion for the target type.
3. **Candidate validation** — every unique candidate goes to a fresh verifier
   that tries to **disprove** it from source + bounded local evidence.
4. **Structured output** — `findings.json` with three distinct verdicts:
   `confirmed` (complete source trace + bounded observed result + severity),
   `needs_validation` (exact unresolved fact, **no severity**),
   `rejected` (disproved, kept so future runs don't repeat it). Validate
   with `validators/validate-findings.cjs` and
   `validators/validate-coverage-ledger.cjs` (zero-dependency Node; 65/65
   tests pass on this VM).
5. **Independent record verification** — fresh agents verify the final
   records (not the hunter write-ups). Material replacements get another
   independent verifier.
6. **Target-neutral reporting** — derive `REPORT.md`,
   `FINDINGS-DETAIL.md`, `NEEDS-VALIDATION.md` from the verified records.
   Never let prose and JSON disagree.

See [references/VALIDATION-AND-REPORTING.md](references/VALIDATION-AND-REPORTING.md)
for phases 3–6.

## Domain companions (in references/)

Pick by target type: `WEB-PROTOCOL-AND-AUTH.md`, `CLIENT-SIDE.md`,
`CLOUD-AND-DEPLOYMENT.md`, `SUPPLY-CHAIN-AND-RELEASE.md`,
`PROTOCOLS-RPC-AND-MESSAGING.md`, `RESOURCE-EXHAUSTION-AND-AVAILABILITY.md`,
`DATA-ISOLATION-AND-LIFECYCLE.md`, `DESKTOP-MOBILE-AND-LOCAL-IPC.md`,
`MEMORY-SAFETY-AND-BINARY.md`, `AI-AND-LLM.md`.

**Gap: there is no Web3 / smart-contract companion.** For Solidity/Solana
hunts, pair this skill with `agentic-bug-hunter` (web3-audit classes,
7-Question Gate, PoC requirements) and `rea` (closed-source bytecode).
This skill governs the *workflow*; agentic-bug-hunter governs the
bounty-specific gates (scope, severity tiers per program, PoC rules).

## Bounty adaptations (how this differs from upstream)

- **Output paths.** Bounty hunts write to the existing recon layout
  (`bughunter/recon/<target>/`: `terms.md`, `protocol-map.md`,
  `leads-<slice>.md`, `leads-pass<N>.md`), NOT
  `~/security-audit-skill/<repo>/run-<N>`. The coverage ledger and
  findings.json live beside them when used.
- **Sandbox → local forks + read-only RPC.** This VM has no OS-enforced
  sandbox as the skill requires. The bounty equivalent: PoC execution
  happens only on local forks (Foundry/anvil, LiteSVM, local validator);
  live chain reads are read-only `eth_call`/RPC queries. Live mainnet /
  testnet testing is already banned by program terms — never do it.
  Where upstream says "needs_validation if sandbox unavailable", a
  local-fork PoC is the bounded local evidence; a fact only observable
  live (e.g. an oracle heartbeat) is the needs_validation blocker.
- **Subagents.** Muse `subagent.spawn` is the skill's Task tool;
  the coordinator is the parent. Workers write their own slice files;
  the parent (main chat) owns the synthesis + findings. The skill's
  strict descriptor-based artifact promotion does not apply here —
  subagents return results through the runtime, not a shared filesystem.
- **Verdicts map to bounty language.** `confirmed` = a survivor that
  passed the 7-Question Gate with a PoC. `needs_validation` = a
  conditional / watch item (exact trigger recorded, no severity claimed).
  `rejected` = a kill (record the disproving reason so a later pass
  doesn't re-open it without changed evidence).
- **Multi-run additivity.** Prior passes' ledgers/findings carry forward:
  revalidate changed source, never treat a prior `rejected` as coverage
  of its unit, never imply one pass exhausts the target.
- **Reports.** Bounty reports follow program terms + the Indonesian
  report guide (`agentic-bug-hunter/references/laporan-bug-bounty.md`)
  and are sent as HTML. The skill's REPORT.md is an internal artifact,
  not the submission.

## Core principles (do not dilute)

- Only confirm established boundary failures: name the lower-trust
  principal, the crossed boundary, and the concrete observed result.
- Severity requires demonstrated impact; overall severity cannot exceed
  demonstrated impact. Defense-in-depth gaps are hardening notes, not
  findings.
- The agent that checks a finding is never the agent that found it.
- A clean run may have zero confirmed records. State that plainly;
  never invent LOW findings to fill a report.
