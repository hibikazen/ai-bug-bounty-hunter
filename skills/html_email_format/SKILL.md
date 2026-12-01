# Send email as HTML

## Convert Markdown to HTML before sending

- Convert any email body drafted in Markdown to HTML before you send it when the body contains headings, lists, code, or links.

- Produce the HTML from the Markdown source with `~/workspace/tools/venvs/mdconvert/bin/markdown_py` and save it beside the Markdown file so the pair stays together for later review.

- Wrap the converted body in the same div wrapper the Relay reports use and keep the heading and code styling from `~/workspace/bug-bounty/relay/reports/LEAD-1-bitcoin-replay-collision.html` so the result reads the same way in Gmail.

- Read the generated HTML file with `muse.read` before sending and confirm no raw Markdown markers remain such as hash headings or backtick code fences.

## Send with HTML and check the result

- Send the HTML body with the Gmail `--html` flag and use the same flag on a reply, a forward, or a draft when the body is HTML.

- Show the user the exact HTML rendering you will send when the base skill asks for a pre-send confirmation and name the format as HTML in that confirmation.

- Check the Sent folder after sending when the outcome is uncertain and confirm the sent copy is the HTML version before you try again.

- Send a plain text body only when the body has no Markdown formatting at all and the user asked for plain text.

## Repair a plain text send

- Send the HTML version as a reply in the same thread with no content changes when a plain text version already went out.

- Attach the same files to the HTML reply that the plain text send carried and say in one line that the reply is the same report formatted as HTML.

## Available connectors

- [Gmail](/opt/hatch/connectors/gmail/CONNECTOR.md) for sending HTML mail with the `--html` flag and for reading the Sent folder.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Save the HTML as a Gmail draft first when the user wants to preview the rendered result before you send it.
