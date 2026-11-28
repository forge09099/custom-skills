# Check a VPS deal by measured speed

## Find the deal without page by page scanning

- Open the LowEndTalk megathread index first and read only its first floors for new entries.

- Pick new entries by their posted time and jump straight to the linked page.

- Never scan the thread page by page from the start.

- Check stock, price, specs and renewal price on the vendor official page before measuring anything.

- Treat a sold out deal or a deal with no written renewal price as not reportable as a buyable baseline and say so plainly.

## Measure it from G98

- Measure from G98, not from the local machine and not from a forum post.

- Use the vendor official Looking Glass or speed test mirror and record its address in the report.

- Run a 20 packet ping and record latency and packet loss.

- Run the official download test where one exists and record the speed.

- Install a missing measurement tool on G98 first, such as iperf3, instead of reporting that the tool is missing.

- Never use a test IP from a forum post as the measurement and never invent a number when a measurement fails.

- When a measurement fails, say which measurement failed and withhold the deal numbers.

## Report or withhold

- Report only deals that are in stock, good value and measured.

- Give price, specs, latency, packet loss, download speed, stock state and renewal price in one short report.

- Lead with one line of conclusion plus the key numbers.

- Note when ordering picks only a city and not a network segment, so the delivered segment is luck and may differ from the tested one.

- Keep the standing baseline in the report only as a comparison and remeasure it before repeating its numbers as current.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [LowEndTalk](https://lowendtalk.com/) for new VPS deals. Carry the megathread index into the task and verify price, stock and renewal on the vendor official page.

- Use the vendor official site for its Looking Glass or speed test mirror. Carry the mirror address into the G98 measurement and verify latency, loss and download there.

## Alternatives for better results

- Run repeated MTR rounds over the day for a shortlisted deal before recommending it, since one evening peak can differ sharply from the morning.

- Prefer a deal with a measured download test over one with ping only when the two are otherwise close.

- Recheck a price rise deadline before reporting a deal that is about to get more expensive.
