---
name: recon-skills
description: Web2 recon and pentest skill pack (uphiago/recon-skills): 41 original recon skills, recon/pentest playbooks, cross-wave delta analysis, attack chains, plus original hunt skills (MCP security, Firebase, Supabase, mass assignment, prototype pollution). Use when starting recon on a web2 target or a web/app lane, or before a specific recon technique.
---

# Recon Skills Pack (router skill)

Upstream: `uphiago/recon-skills` (MIT, 137 skills).
Repo copy (pristine, read-only reference): `~/workspace/tools/recon-skills/`.
This skill is a **router + index**, not a copy of the pack: the pack's skills
are NOT installed here. Read the files below from the repo when the work
needs them.

## Why a router, not a full install

The pack's `redteam/` directory (~86 skills) is a fork of Claude-BugHunter:
verified by diff 2026-11-19, the differences vs CBH are only reformatting to
this repo's STYLE.md baseline (frontmatter + When to Use / Prerequisites /
How to Run sections), no substantive new content. That material is already
covered by `agentic-bug-hunter` + the `cbh-hunt-patterns` router. What this
pack uniquely adds is the **original recon depth** (`recon/`, `meta/`,
`chains/`) and ~20 original `redteam/` hunt skills — that is what this skill
routes to.

## When to use

- Starting **recon on a web2 target** (web app, API, SaaS) or a **web/app
  lane** of a Web3 program (frontend, admin panel, indexer API).
- Before a specific recon technique: read that skill first — each one has
  prerequisites, a bounded procedure, pitfalls, and verification criteria.
- Do NOT use for smart-contract auditing — that is `agentic-bug-hunter`'s
  `web3-audit`. Do NOT use the CBH-fork `redteam/` skills from this repo;
  use `cbh-hunt-patterns` / ABH instead.

## Quality notes

Skills follow a strict contract (When to Use / Prerequisites / How to Run /
Procedure / Pitfalls / Verification) and a hard evidence standard: a response
code alone never proves a vulnerability; verification must describe the
semantic evidence required. Commands assume standard Linux tooling and write
artifacts under `${OUTPUT_DIR:-./output}`. Several tools the skills call
(subfinder, httpx, nuclei, katana, ffuf, nmap) are NOT installed on this VM —
check availability before running a procedure and substitute (browser task,
local equivalent, or install) when a tool is missing. Never run a state-
changing step without explicit confirmation.

## Index — meta/ (engagement planning)

- `meta/recon-playbook` — end-to-end recon workflow + escalation gates.
  Start here for a broad web2 recon pass.
- `meta/pentest-playbook` — full pentest workflow.
- `meta/sector-recon-methodology` — sector-wide recon (many targets, one
  sector); includes `scripts/parallel_sector_probe.py`.
- `meta/cross-wave-delta-analysis` — compare recon waves to find what
  changed between passes (new hosts, endpoints, versions).
- `meta/attack-patterns-reference` — pattern catalog.
- `meta/google-dorks-catalog` — dork library for exposure hunting.
- `meta/evasion-stack-guide` — WAF/anti-bot evasion stack; authorized
  engagements only, use only when the program's rules allow it.

## Index — recon/ (discovery & enumeration, 41 skills)

Discovery: `subdomain-enumeration`, `port-mass-scan`,
`port-service-discovery`, `asn-infrastructure-mapping`,
`vhost-enumeration`, `origin-ip-discovery`, `visual-recon`.

Leaks & secrets: `source-leak-hunt`, `js-secrets-extraction`,
`github-secret-hunting`, `gitlab-public-recon`,
`hardcoded-credential-hunt`, `error-log-mining`.

Auth & API surface: `api-noauth-hunt`, `unauth-api-flow-hijack`,
`jwt-attack`, `401-403-bypass`, `http2-header-impersonation`,
`tls-fingerprint-impersonation`, `stealth-browser-launch`,
`staging-subdomain-hunt`, `subdomain-takeover-hunt`, `cms-detection`,
`email-security`, `s3-minio-content-type-xss`.

WordPress (the author's specialty — a large share of this pack):
`wp-mass-recon` (mass scoring), `wordpress-plugin-hunt`,
`wp-plugin-rest-auth-bypass`, `xmlrpc-exploitation`,
`cors-credential-wordpress`, `deep-invade` (chained follow-up for a
high-value WP target), `phpinfo-to-rce`.

Niche / usually out of bounty scope: `iot-camera-recon`,
`scada-hikvision-isapi`, `zimbra-attack`, `exchange-owa-attack`,
`flask-werkzeug-attack`, `humanize-automation`.

## Index — chains/ and infra/

- `chains/cross-attack-chains` — evidence-based attack-path construction
  from recon findings.
- `chains/wordpress-full-compromise` — full WP compromise chain.
- `infra/docker-privesc` — container escape; red-team scope, usually out
  of bounty scope.

## Index — redteam/ originals (NOT in Claude-BugHunter)

`hunt-mcp-security` (MCP server security — emerging class, relevant to
agent-harness targets), `hunt-firebase`, `hunt-supabase`,
`hunt-mass-assignment`, `hunt-prototype-pollution`, `hunt-nestjs`,
`hunt-information-disclosure`, `hunt-write-gap`,
`hunt-schema-enumeration`, `hunt-metrics-exposure`,
`wstg-web-pentest` (OWASP WSTG methodology), `llm-prompt-injection`,
`password-spray-methodology`, `cors-chain-automation`, `ops-proxyns`,
`recon-sector`, `recon-sector-expansion`,
`wordpress-cors-xmlrpc-rce-chain`, `wp-plugin-cve-hunt`.

## Deliberately NOT used

- `redteam/` CBH-fork skills (`bb-methodology`, `bug-bounty`,
  `triage-validation`, `security-arsenal`, `web3-audit`, `hunt-*` classes
  already in CBH, enterprise platform skills) — duplicates; use
  `agentic-bug-hunter` / `cbh-hunt-patterns`.
- Niche enterprise/IoT/SCADA skills listed above — out of current scope.
