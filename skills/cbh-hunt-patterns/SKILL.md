---
name: cbh-hunt-patterns
description: Pattern-backed web2 bug hunting from the Claude-BugHunter bundle (681 disclosed-report patterns, 433 cited, across 36 classes + 58 per-class hunt skills). Use when hunting a web2 target or a web/app lane, before diving into a specific vulnerability class.
---

# Claude-BugHunter Pattern Library (router skill)

Upstream: `elementalsouls/Claude-BugHunter` (MIT code, CC BY 4.0 content).
Repo copy (pristine, read-only reference): `~/workspace/tools/Claude-BugHunter/`.
This skill is a **router + index**, not a copy of the bundle: the bundle's 83
skills are NOT installed here. Read the files below from the repo when the
work needs them.

## Why a router, not a full install

Claude-BugHunter and Agentic-Bug-Hunter share lineage — their core skills
(`bb-methodology`, `bug-bounty`, `triage-validation`, `security-arsenal`,
`web3-audit`, `report-writing`, `meme-coin-audit`, `web2-recon`) are
near-identical siblings (verified by diff 2026-11-19: web3-audit differs by
only 56 lines). Installing all 83 skills would duplicate the catalog. The
enterprise red-team skills (M365/Entra, Okta, vCenter, enterprise VPN,
SharePoint, NTLM) target external red-team engagements, not bounty hunting.
The 15 slash commands are Claude-Code-only and the `engine/` + `cbh` CLI
duplicate this setup's subagent orchestration. What this bundle uniquely adds
is the **disclosed-report pattern library + per-class hunt depth** — that is
what this skill routes to.

## When to use

- Hunting a **web2 target** (web app, API, SaaS, GraphQL, OAuth, mobile
  backend) or a **web/app lane** of a Web3 program (frontend, admin panel,
  indexer API).
- Before diving into a specific vulnerability class: read that class's
  pattern file + hunt skill first, so the hunt starts from paid-finding
  shapes instead of abstract OWASP descriptions.
- Do NOT use for smart-contract auditing — that is `agentic-bug-hunter`'s
  `web3-audit` (+ `references/web3-2026-deltas.md`, harvested from this
  bundle). Do NOT use the enterprise red-team skills for bounty work.

## How to use (per class)

1. Read the pattern file:
   `~/workspace/tools/Claude-BugHunter/docs/disclosed-reports/hunt-<class>.md`
   — cited HackerOne reports with bounty amounts, pattern shapes, key tricks,
   and why each pattern matters. 36 classes, 681 patterns, 433 individually
   cited. Treat cited reports as calibration, not proof: a matching shape is
   a hypothesis until this target's evidence confirms it.
2. Read the hunt skill:
   `~/workspace/tools/Claude-BugHunter/skills/hunt-<class>/SKILL.md`
   — per-class detection patterns, payloads, bypass tables, chain templates.
3. Hunt with the workflow from `agentic-bug-hunter` (scope first,
   7-Question Gate, kill weak findings fast) and validate with
   `security-audit`'s adversarial-validation discipline. Patterns inform the
   hunt; they never replace evidence from this target.

## Pattern library index (36 classes)

ato, auth-bypass, brute-force, business-logic, cache-poison, captcha-bypass,
clickjacking, cloud-misconfig, cors, csrf, deserialization, dom, file-upload,
forgot-password, graphql, host-header, html-injection, http-smuggling, idor,
jwt-crypto, ldap, lfi, mfa-bypass, nosqli, oauth, open-redirect,
race-condition, rce, saml, session, source-leak, sqli, ssrf, ssti,
tls-network, xss.

## Hunt skills index (58 classes)

Same 36 as above, plus: api-misconfig, aspnet, cicd, dispatch,
exceptional-conditions, fintech-graphql, grpc, k8s, laravel, llm-ai, misc,
nextjs, nodejs, ntlm-info, rag-vector, shadow-api, sharepoint, spa-api,
springboot, subdomain, websocket, xxe.

Framework/surface skills (`hunt-nextjs`, `hunt-laravel`, `hunt-springboot`,
`hunt-nodejs`, `hunt-aspnet`, `hunt-fintech-graphql`, `hunt-llm-ai`,
`hunt-rag-vector`) have no pattern file — read the skill alone.

## Deliberately NOT used

- Enterprise platform skills (`m365-entra-attack`, `okta-attack`,
  `vmware-vcenter-attack`, `enterprise-vpn-attack`, `cloud-iam-deep`,
  `hunt-sharepoint`, `hunt-ntlm-info`, `hunt-k8s`) — red-team scope.
- Mobile red-team pipelines (`apk-redteam-pipeline`,
  `ios-redteam-pipeline`) — out of current scope.
- `engine/`, `cbh` CLI, slash commands, Burp MCP, HackerOne MCP — duplicate
  existing orchestration or need accounts/tooling not in use here.
- Core skills duplicated by Agentic-Bug-Hunter — use the ABH copies; the
  CBH deltas worth keeping were harvested into
  `agentic-bug-hunter/references/web3-2026-deltas.md`.
