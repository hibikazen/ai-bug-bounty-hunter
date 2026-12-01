# Agentic Bug Hunter

## Confirm scope before any hunting

- Ask the user for the program name and the in scope assets before any active probing and repeat the scope back in the reply so it stays visible.

- Read the scope from the program page or the user supplied list and test only assets that appear on it.

- Treat passive reading as free to do at any time and treat every request that touches the target as active probing that needs confirmed scope.

- Stop when the user cannot confirm scope and offer passive preparation instead such as reading disclosed reports and mapping the tech stack.

## Run recon and map the surface

- Read the master workflow at ~/workspace/tools/Agentic-Bug-Hunter/SKILL.md and the recon playbook at ~/workspace/tools/Agentic-Bug-Hunter/skills/web2-recon/SKILL.md before the first hunt on a new target.

- Run the CLI by its full path with `muse.exec` and use `~/.local/bin/bughunter status` to see past recon findings and reports.

- Map subdomains, live hosts, and URLs with public sources and `browser.search` when the Go recon binaries are absent and record every live asset in a short list.

- Check the target tech stack from headers, JavaScript bundles, and public docs before choosing a bug class.

- Read at least three disclosed reports for the program when they exist and note which bug classes already paid out.

- Store recon notes under ~/workspace/tools/Agentic-Bug-Hunter/bughunter/recon/<target> so later hunts reuse them.

## Hunt one bug class at a time

- Pick one crown jewel first such as money movement, account access, or private data and hunt the feature that guards it rather than spraying endpoints.

- Pick one bug class per pass from the catalog at ~/workspace/tools/Agentic-Bug-Hunter/skills/web2-vuln-classes/SKILL.md and go deep on it before switching.

- Follow the class playbook in the matching sub skill under ~/workspace/tools/Agentic-Bug-Hunter/skills such as graphql-audit for GraphQL or llm-redteam for AI features.

- Use the web3 audit playbook at ~/workspace/tools/Agentic-Bug-Hunter/skills/web3-audit/SKILL.md and the guided path at ~/workspace/tools/Agentic-Bug-Hunter/web3/00-START-HERE.md for smart contract targets.

- For DeFi-specific attack depth (MEV sandwich/JIT/liquidation, precision loss, governance exploits, bridge patterns, proxy storage collisions), read ~/workspace/tools/Cybermes/skills/defi-attack-patterns/SKILL.md and ~/workspace/tools/Cybermes/skills/smart-contract-vulnerabilities/SKILL.md — the only non-duplicated Web3 content in the Cybermes bundle (its web3-audit is the Claude-BugHunter copy; the framework itself is NOT installed).

- Run the matching Python scanner from ~/workspace/tools/Agentic-Bug-Hunter/bughunter/tools with `muse.exec` when one exists and read its help output first to learn its flags.

- Test with two accounts when the bug class needs an attacker and a victim and keep the requests minimal and reversible.

- Chase the chain when a bug confirms and probe sibling endpoints in the same module for a second bug before reporting the first one alone.

- Switch targets after an hour without progress and after five minutes of nothing but 401, 403, or 404 responses.

## Validate with the 7-Question Gate and report

- Apply the gate from ~/workspace/tools/Agentic-Bug-Hunter/skills/triage-validation/SKILL.md to every finding before writing any report.

- Before submitting, run the independent triage gate + self-duplicate check at ~/workspace/custom-skills/agentic-bug-hunter/references/triage-gate.md (act as the platform triager; never upgrade severity from a new angle found at the gate; uncertainty is POSSIBLE_DUPLICATE, never NOT_DUPLICATE).

- Ask whether an attacker can exploit the finding right now against a real user who took no unusual action and whether it causes real harm such as stolen money, leaked personal data, account takeover, or code execution.

- Drop the finding when the answer is no and move on without writing a report.

- Prove impact with a reproducible request and response pair and confirm the data is not already public before claiming a leak.

- Write one report per chain with the templates in ~/workspace/tools/Agentic-Bug-Hunter/skills/report-writing/SKILL.md and include CVSS severity, steps to reproduce, and the observed impact.

- Follow the report guide at ~/workspace/custom-skills/agentic-bug-hunter/references/laporan-bug-bounty.md for structure, severity, and triage tips.

- For Web3 hunts, also read ~/workspace/custom-skills/agentic-bug-hunter/references/web3-2026-deltas.md (bug classes still paying in 2026, EIP-1153/7702/4337 + ZK-bridge + LST-depeg deltas, pre-dive kill signals, Immunefi PoC discipline) — harvested from Claude-BugHunter.

- Run `~/.local/bin/bughunter report --findings-dir <dir>` only after the gate passes and point it at the findings directory for the target.

## Hunt without a configured provider

- Act as the brain yourself because no LLM provider is configured for the CLI and its AI commands return UNKNOWN without one.

- Leave the ollama Python package uninstalled because its import crashes on this VM and the CLI already talks to Ollama over plain HTTP.

- Skip `bughunter setup` unless the user asks for CLI autonomy and offer it as an optional step with Ollama for local use or Groq for a free cloud tier.

- Skip install_tools.sh here because it targets macOS Homebrew and install Go binaries from Linux releases instead when a hunt needs them.

- Use `curl` and the Python scanners in bughunter/tools for probing until the Go binaries exist.

- Check installed providers at any time with `~/.local/bin/bughunter providers`.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Agentic Bug Hunter](https://github.com/awarexone/Agentic-Bug-Hunter) for upstream docs, updates, and the issue tracker. Pull the repo copy at ~/workspace/tools/Agentic-Bug-Hunter to pick up new versions and rerun the standalone installer after pulling.

- [HackerOne](https://www.hackerone.com/) for program scope, disclosed reports, and submission. Carry the program name and the confirmed scope into the browser task and verify the scope text there before active probing.

## Alternatives for better results

- Ask the user for a second test account when a hunt stalls on authorization checks because IDOR and access control bugs need an attacker and a victim account to prove.

- Prefer less saturated bug classes such as cache poisoning, race conditions, business logic, and CI/CD attacks when the common classes already have heavy competition on the program.

- Read the johnwick playbook at ~/workspace/tools/Agentic-Bug-Hunter/skills/johnwick/SKILL.md when a hunt needs deep unauthenticated impact or bypass techniques.
