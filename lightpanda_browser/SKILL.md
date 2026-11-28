# Lightpanda Headless Browser

## Choose the interface

- Reach for Lightpanda when a page needs JavaScript execution and the work is extraction or automation at volume, where a full Chromium would cost too much memory and time.

- Use the `fetch` command for one off page extraction with no session to keep.

- Use the `serve` command with CDP when Puppeteer or Playwright code drives the session and cookies or multiple pages matter.

- Add `--protocol webdriver` to `serve` when the client speaks WebDriver Classic or BiDi, and pass both protocol flags when one process must serve CDP and BiDi together.

- Use the `mcp` command when an agent should browse interactively through structured tools during a task.

- Use the `agent` command for a natural language browsing task inside one process, and save the session as a PandaScript when the same task will repeat.

- Replay a saved PandaScript with the `run` command so the repeat costs no model tokens and behaves deterministically.

## Install and verify

- Check for the binary already installed on this machine at `~/workspace/tools/lightpanda/lightpanda` and run `./lightpanda version` before downloading anything.

- Download the nightly binary through the gh proxy when a fresh install is needed, because direct GitHub release downloads often stall from this machine and from G98.

  - Run `curl -L -o lightpanda https://gh-proxy.com/https://github.com/lightpanda-io/browser/releases/download/nightly/lightpanda-x86_64-linux` and then `chmod a+x ./lightpanda`.
  - Pick the aarch64 Linux file name on arm64 hosts and the matching macOS file name on Macs.

- Verify every new binary with `./lightpanda version` before running real work, and record the version string in the task report.

- Set the environment variable `LIGHTPANDA_DISABLE_TELEMETRY=true` for every run unless the user asks otherwise, because Lightpanda sends usage telemetry by default.

- Check the glibc floor before blaming the binary on a new host, because the Linux nightly needs glibc 2.35 on x86_64 and 2.38 on arm64 and it cannot run on musl systems or on Android directly.

- Use the official Docker image `lightpanda/browser` with port 9222 published on 127.0.0.1 when the host cannot meet the binary requirements.

## Fetch and extract

- Dump a page as markdown for reading with `./lightpanda fetch --dump markdown <url>` and as html when the raw DOM is the deliverable.

- Dump `structured_data` when the task wants JSON-LD, OpenGraph, Twitter card, meta and link tags as JSON without parsing the page by hand.

- Dump png or pdf only for a text only rendering of the page, because Lightpanda has no graphical rendering engine and these outputs are not visual screenshots.

- Tune waiting with `--wait-until`, `--wait-ms`, `--wait-selector` and `--wait-script` when content arrives late, and name the wait you used in the report.

- Add `--obey-robots` for scraping runs, because the flag is off by default and the target site rules still apply.

- Test the exact target site on one harmless page before a bulk run, because web platform coverage is still partial and a page that works in Chrome can fail here.

## Drive it over CDP

- Start the server bound to localhost with `./lightpanda serve --host 127.0.0.1 --port 9222` and keep it bound there unless the user asks for a wider bind.

- Confirm the server is alive with `curl -s http://127.0.0.1:9222/json/version` and expect a Lightpanda version field before connecting any client.

- Connect Puppeteer through `browserWSEndpoint` set to `ws://127.0.0.1:9222` and keep the rest of the script unchanged from its Chromium form.

- Start long lived servers detached with `setsid nohup` on this machine and recheck the process after about a minute, because background processes started plainly can die with the launching session.

- Stop the server you started when the task ends, and say in the report whether anything is still listening on port 9222.

## Use MCP and agent mode

- List the MCP tools before wiring a client with `./lightpanda mcp --list-tools`, and restrict the exposed set with the `--tools` flag when the client context should stay small.

- Wire an MCP client to the command `lightpanda` with the single argument `mcp` for stdio transport.

- Serve several agents from one process with `lightpanda mcp --port 9223`, and give each client its own session id header so pages, cookies and memory stay isolated unless sharing is the point.

- Drive agent mode with `./lightpanda agent --task "<task>"` when an installed provider key is already in the environment, and never write a provider key into a script, a log or this skill.

- Export a finished agent session with the `/save` command inside the session, then treat the saved PandaScript as the durable artifact worth keeping.

## Know the limits and fall back

- Fall back to the platform browser through `browser.browse` for sign in flows, purchases, CAPTCHA or bot walls and any site where Lightpanda fails the harmless page test, because those flows need a real Chromium with saved logins.

- Fall back to plain HTTP fetching for static pages with no JavaScript, because starting a browser for them wastes the speed advantage.

- Expect gaps in newer web APIs and check the published Web Platform Tests results at perf.lightpanda.io when a failure looks like a missing API rather than a site block.

- Treat a failed fetch as a result about that site in Lightpanda only, and verify through the fallback route before telling the user the page or option does not exist.

- Remember the browser itself is AGPL-3.0 licensed when embedding it into anything that will be distributed, while the upstream agent skill is Apache-2.0.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Lightpanda browser repository](https://github.com/lightpanda-io/browser) for the README, releases and build from source instructions. Verify the installed version and the flags you plan to use against this page when they may have changed.

- [Lightpanda documentation](https://lightpanda.io/docs) for the full flag, tool and PandaScript reference. Carry the exact command you intend to run back from this source before a first use.

- [Lightpanda agent skill](https://github.com/lightpanda-io/agent-skill) for the upstream skill and its pandascript companion. Read it when the user wants the upstream wording or the plugin install route.

- [Lightpanda demo site](https://demo-browser.lightpanda.io/) for harmless test pages. Run the first extraction test here before touching a real target.

## Alternatives for better results

- Benchmark one representative page in Lightpanda and in the fallback browser when volume is the reason for choosing it, and keep the faster route that still returns complete data.

- Prefer a saved PandaScript over repeated agent mode runs for a stable task, because the replay is deterministic and costs no tokens.

- Run several isolated MCP sessions in one process instead of several browser processes when many agents read different sites at once, because the memory saving is the main win.
