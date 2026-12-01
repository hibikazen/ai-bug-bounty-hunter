# Pre-submission triage gate + self-duplicate check

Harvested from mdpsec/bug-bounty-hunting-prompts (phases 09–10), adapted to
this setup. The full pack is web2 + bound to the author's private
infrastructure (browser fleet, CDP leases, mitmproxy, email/OOB/PoC hosting)
and was NOT installed as a skill; these three ideas transfer cleanly to
Web3 bounty hunting. Repo reference: `~/workspace/tools/bug-bounty-hunting-prompts/`.

## 1. Independent triage gate (before any submission)

After a finding passes the 7-Question Gate and the report draft exists, run
one final independent pass **as the platform's first-line triager** — a fresh
reviewer who did not hunt or validate the finding:

- Re-verify every claim in the report against the evidence (source trace,
  PoC output, live state). Reproduce the PoC once more if it is cheap.
- Downgrade or reject unsupported impact. Severity follows demonstrated
  impact only.
- **Never upgrade severity from a new angle discovered at the gate.** A new
  angle is a spin-off lead for a later cycle, not a reason to edit this
  report. Record it in the hunt notes and stop.
- Do not accept the finding merely because earlier passes accepted it.
  Review independently.
- Check scope, classification, commands, and submission format one last time.

## 2. Self-duplicate check (before any submission)

Compare the report against our own prior submissions to the same program
AND against other reports from the same hunt run. Decide vulnerability
identity, not writing similarity:

- Compare: underlying defective behavior, affected component + trust
  boundary, exploit primitive + attacker prerequisites, proven impact,
  and whether the same remediation would fix both.
- Same CWE, title, severity, or impact language alone is NOT a duplicate.
  Different endpoints can still be duplicates when the same control and
  the same fix cover both.
- Verdicts: `LIKELY_DUPLICATE` (same root cause + same remediation strongly
  supported), `POSSIBLE_DUPLICATE` (meaningful overlap, evidence incomplete
  or a regression may apply), `NOT_DUPLICATE` (only when every candidate
  was checked and a material distinction is supported).
- **Uncertainty is POSSIBLE_DUPLICATE, never NOT_DUPLICATE.**
- Second decision for every possible/likely duplicate: does the new report
  contain proven information that would materially strengthen the canonical
  report (severity, impact, scope, exploitability, reproducibility)? If
  yes, fold it into the canonical as an update instead of filing a new
  report. Never mark a fact material merely to preserve the new report.

## 3. Submission floors

- Final Low or Informational severity is below the submission floor:
  do not submit.
- Pure denial-of-service / availability-only impact is out at every
  severity: do not submit (matches program terms and the 7-Question Gate).
- A severity move within Medium/High/Critical is not a rejection by itself;
  correct the report and file at the proven severity.

## 4. External duplicate sweep (before any submission)

Andra's standing rule (2026-11-22): check whether the finding is already
known BEFORE filing, so triagers don't keep receiving our duplicates. Run
this sweep for every finding, and record the result per finding:

1. The in-scope repo's GitHub issue trackers (open + closed) — search the
   defect's distinctive terms (function names, error strings, mechanism
   keywords). A public issue tracker is a known-issue source.
2. The platform's disclosed reports for the program/asset (HackerOne
   Hacktivity, Immunefi disclosed reports, etc.) — search by asset and by
   mechanism keywords.
3. Audit reports + known-issue lists for the target (the kill-filter
   already catalogues these during the hunt — re-check it at the gate).
4. Count undisclosed resolved reports on the asset (HackerOne shows the
   count per asset) and flag it as residual risk in the filing decision.

Hard limit, state it honestly: undisclosed/private reports cannot be
checked from outside. A clean sweep means "no public duplicate found", not
"definitely not a duplicate" — never present it as a guarantee. When an
asset has undisclosed resolved reports, say so in the filing decision and
let Andra weigh the risk.
