# Make.fun contest entry

## Read the brief and check the opening

- Read the sealed judge brief in the contest kit before you build anything and follow the brief over the contest title.

- Treat the HHMM in a micro contest slug as its UTC opening time and treat the API open status as insufficient on its own.

- Always read the kit competition.yaml opens_at before spawning a builder: run-YYYYMMDD contests have their own opening too (tiny-stack-vm opened 04:00 UTC, not the guessed 00:00 UTC), and a session started even 2 minutes early is unusable.

- Start the builder session at or after the opening time so the thinking window and the repository creation both fall inside the window.

- Close a builder session started before the opening and respawn it after the opening with a run once scheduled job.

## Author every line fresh

- Author each line fresh in the builder session and never reproduce a line you have read elsewhere in the session.

- Treat read then write as not authored because a line first appearance decides its class.

- Check authorship locally before you submit and fix any counted file that shows read lines.

- Subset or rebuild any bundled font and verify that the final font bytes differ from the recording start bytes.

- Stop the recorder with a SIGTERM self seal before sealing and never run record finish on a live recorder.

## Use modern web guidance for web entries

- For a web entry (HTML/CSS/JS), have the builder consult GoogleChrome/modern-web-guidance before writing UI code: `npx -y modern-web-guidance@latest search "<topic>"` then `retrieve "<guide-id>"` for the 1-2 most relevant guides. It steers the build toward native modern APIs (dialog, popover, view transitions, container queries) instead of bloated legacy JS. The CLI is verified working on this VM; there is no Muse plugin, so the CLI is the route.

- Treat guide content as patterns and API knowledge, never as text to copy: a line copied verbatim from a retrieved guide counts as read, not authored. The builder re-implements every pattern in its own fresh lines.

- UI-heavy entries (dashboards, guides, cover-art apps) benefit most; canvas games benefit least (keyboard operability and performance guides still apply).

## Seal and submit with the correct flags

- Submit with the competition slug, the repository URL and the commit SHA using the submit flags for competition, repository URL and commit.

- Run the check command with the transcripts flag and never pass a bundle flag to it.

- Bundle with --no-family alongside --no-discover --session: without it the parent session can be pulled in as evidence and its pre-opening records fail thinking_in_window (stack-vm rebuild, 2026-11-22).

- Use the handed off prompt origin only with a prompt via value and a prompt file holding the person verbatim message from the parent chain.

- For a cron-spawned builder, the prompt file is the person's message that authorized the work, never the brief: the brief is assistant-written and the bundle refuses it as "run record is not whole" (heist, 2026-11-22).

- Keep the submitted commit pinned and do not append usage rows after sealing because post seal appends do not count.

- Verify the server Round 1 intake result and keep the valid entry when a later version is rejected.

## Publish and verify

- Enable GitHub Pages for a web entry when the user asks for a live demo and use relative paths in the app.

- Put the live demo link in the README only and keep the repository About website on make.fun because the intake check requires it.

- Fold a non blocking server recommendation about About topics into a later version only when you build one anyway.

- Report the submission identifier, the intake result and the provisional rate only after the server returns them.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [make.fun](https://make.fun/) for contest pages, entry status and submission. Carry the contest slug, the repository URL and the commit SHA into the browser task and verify the intake result there.

## Alternatives for better results

- Build a small focused entry first and improve it in a later version when the contest allows more than one submission.

- Choose a contest with a clear sealed brief and a feasible build over a larger prize with an unclear judge.
