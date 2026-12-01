# Check a bounty program before hunting

## Verify the program on its primary source

- Open the program page on its own platform before you clone anything and read the live status there.

- Treat an aggregator listing as a lead only and never as proof that a program is live or paused.

- Read the full terms on the primary source before pass 1 and record the scope, the reward tiers, any fee or stake, the KYC timing and document type, the payout currency and method, the submission channel, the submission format and the testing rules.

- Check the live join or submit flow on the platform page before pass 1 and record whether KYC gates joining or submitting, not only payout.

- Treat a platform flag such as kycRequired as a join gate unless the platform page states in its own words that KYC applies only at payout.

- Stop before pass 1 when KYC gates joining or submitting and the user will not complete it, and bank the program instead of hunting it.

- Stop before pass 1 when no published submission channel exists for the program and bank the program instead of hunting it.

- Stop when the primary source shows the program paused, on hold, closed or out of scope for the work you plan.

- Compare the KYC document type against the identification the user actually holds and do not hunt a program that needs a passport at payout when the user has none unless the user explicitly approves it.

- Treat any submission fee or stake as a hard stop and bank the program instead of hunting it.

## Probe an email only channel before pass 1

- Send a short liveness inquiry to the published report address before pass 1 when email is the only submission channel.

- Put no vulnerability details and no attachment in the inquiry and ask only whether the address is monitored for bounty reports.

- Treat an immediate bounce as proof the mailbox is dead and park the hunt, record the bounce text and set a retry for a later date.

- Proceed when the inquiry does not bounce and do not wait days for a human reply before starting pass 1.

- Look for another published contact only to ask for a working report address when every published mailbox bounces and never send vulnerability details through a social channel.

## Record the format the program mandates

- Record the submission format the program mandates in the hunt notes before you draft anything.

- Use the Drive link route for the proof of concept when the submission form has no file upload and share the link only when the team asks or the user approves.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for sending the liveness inquiry and for reading a bounce or an acknowledgement.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Remedy](https://hunt.r.xyz/) for the live program page and status. Carry the program name into the browser task and verify the status and the terms there.

- [HackerOne](https://www.hackerone.com/) for the live program page and status. Carry the program name into the browser task and verify the scope and the terms there.

- [Immunefi](https://immunefi.com/) for the live program page and status. Carry the program name into the browser task and verify the scope and the terms there.

## Alternatives for better results

- Bank a program that fails the gate and recheck it later instead of spending a hunt pass on a report you cannot file.

- Move to the next program on the shortlist when one fails the gate so the hunt time goes to a fileable target.
