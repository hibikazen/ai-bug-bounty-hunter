# Verify a bounty report before filing

## Re-derive the central claim from live state

- Read the report draft and write down its central claim in one sentence before you check anything else.

- Read the live contract getters that set the claimed parameter and record each returned value with the block number and the call you used.

- Read the official docs for the claimed invariant and record what the docs say the end state is.

- Compare the PoC measurement against the claimed end state and treat a mid-window or intermediate value as a different claim from the end state value.

- Stop the filing when any getter or doc contradicts the central claim and rewrite the claim from the live values before you continue.

- Treat a passing PoC as proof of the mechanism only and never as proof that the thesis is true.

## Check recovery before claiming a freeze or a loss

- List every self-service call that could recover the frozen funds or restore the function and test each one on a fork or a read-only call before you claim the loss is permanent.

- Check whether an admin or owner call can restore the function and record whether that call is live and callable today.

- Drop the freeze claim when a free self-service call restores the funds or the function.

- Record the residual risk when the only recovery path needs an upgrade or a privileged call that no one has executed.

## Verify the proof of concept from a clean extraction

- Build the PoC zip with relative paths only and search the zip contents for absolute paths before you verify it.

- Extract the zip into a fresh empty directory and run the PoC from that directory without touching the original working copy.

- Run the full PoC command set the triager will run and record the pass count from the clean extraction.

- Fix the PoC and re-run the clean extraction when the first run fails and never send a zip that only passed from the original working copy.

- Attach the verified zip only after the clean extraction passes and record the pass count in the filing notes.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for sending the verified report and for reading an acknowledgement or a correction reply.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Run the triage gate at ~/workspace/custom-skills/agentic-bug-hunter/references/triage-gate.md before this verification and treat a gate failure as a stop.

- Ask the user to weigh the residual duplicate risk when the public sweep is clean but undisclosed reports exist for the asset.

- Hold the filing for a fresh live re-measurement when the impact numbers moved between the PoC run and the send time.
