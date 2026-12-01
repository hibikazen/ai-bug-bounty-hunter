# Skills

The live skill set from our bug bounty hunts (Nov–Dec 2026). Each folder
is one skill: a `SKILL.md` playbook (plus `skill.yaml` and references
where needed) that an AI agent loads when the task calls for it.

This is a snapshot of the exact skills used on the hunts, copied as-is on
1 Dec 2026. Skills that wrap an upstream project keep that project's
license files and are credited in [CREDITS.md](../CREDITS.md).

## How to use them

Copy the skill folders you need into your agent's skills directory, e.g.:

- Muse: `~/workspace/custom-skills/`
- Claude Code: `~/.claude/skills/`

Your agent loads a skill when its description matches the task. No install
step, no build — a skill is just instructions plus references.

> **Paths inside the skills point at our VM layout** (`~/workspace/tools/...`,
> `~/.local/bin/...`, `~/workspace/bug-bounty/...`). If your machine is
> laid out differently, adapt those paths — the workflow and the rules are
> what matter, not the exact directories.

## The skills

| Skill | What it is |
|---|---|
| `agentic-bug-hunter` | The core hunt workflow: scope-first, one bug class per pass, the triage gate, PoC discipline, and the Indonesian bug-bounty report guide. The CLI it documents lives in the [Agentic-Bug-Hunter](https://github.com/awarexone/Agentic-Bug-Hunter) repo. |
| `bounty_program_eligibility` | Verify a program on its PRIMARY source before pass 1; aggregators are leads only. Email-only channels get a short liveness inquiry first — a dead mailbox parks the hunt. |
| `bounty_filing_verification` | Pre-filing checklist: re-derive the central claim from live contract getters + official docs (a passing PoC proves the mechanism, not the thesis), check self-service recovery before claiming a freeze/loss, verify the PoC zip from a clean extraction. |
| `security-audit` | Cloudflare's 6-phase security-audit workflow, adapted for bounties: recon + coverage ledger, coverage-led hunting waves with critic passes, adversarial validation, schema-validated findings. Pair with `agentic-bug-hunter`. |
| `rea` | REA (Reverse Engineer Anything) CLI: EVM bytecode interface inference, ELF/JS static analysis for closed-source targets. |
| `evm-decompile` | Rebuild byte-identical Solidity for an unverified EVM contract (bytecode + signatures + compile-grid + differential fuzz proof), so Slither/fuzzers can run on it. Never submit to Sourcify without explicit approval — public and permanent. |
| `hack-skills` | Router over 8 skills (2 blockchain + 6 web) from yaklang/hack-skills, installed selectively. |
| `recon-skills` | Recon workflows: meta playbooks, discovery and enumeration, and the evidence standard (a response code alone never proves a vulnerability). |
| `cbh-hunt-patterns` | Hunt patterns from Claude-BugHunter: the disclosed-report pattern library and 2026 Web3 audit deltas. |
| `chrome-devtools-cli` | Chrome DevTools MCP CLI: run JavaScript in a page, navigate, and inspect — the capability the extension browser lacks. |
| `makefun_contest_entry` | make.fun coding-bounty entry workflow (build, verify, submit, track). |
| `humanizer` | Rewrite AI-sounding text without changing meaning. A writing filter, not a detector-evasion tool. |
| `antislop`, `antislop-ui`, `antislop-code`, `antislop-copywriting`, `antislop-human`, `antislop-layoutmobile`, `antislop-pixel` | Anti-slop filter for building UIs/apps: 40 rules in 3 tiers, liveliness dials, mandatory delivery-gate report. A filter, not a style guide. |
| `html_email_format` | Bounty reports and heads-up emails must be HTML, never plain-text markdown (plain text renders raw `##`/backticks in Gmail). |
| `wearable-device-skills` | Dynamic device capability discovery via device tools. |

## What is NOT here

- The tool binaries themselves (Foundry, Slither, Solana/Anchor, REA,
  the `bughunter` CLI). See [docs/06-tools.md](../docs/06-tools.md) for
  the tooling map.
- Hunt workspaces, PoCs, and reports. Those live in the hunter's own
  workspace, never in this kit.
- Credentials of any kind. If you find one here, it is a mistake — open
  an issue.
