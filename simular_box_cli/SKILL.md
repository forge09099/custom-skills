# Simular Box CLI

## Know the two routes before you start

- Reach the box through the official CLI `@simular-ai/box` on npm when the user wants terminal operation, a wake schedule, an offload, or a local AI app connected.

- Reach the same box through the existing MCP connector for shell, files, browser, screenshots and desktop control when no CLI sign-in exists on this machine.

- Treat the CLI sign-in and the MCP personal key as separate credentials. The CLI keeps its own device token on the computer where it logged in, and the MCP connector keeps its key in the registered connection.

- Never put a personal key, device token or password in a command argument, a file or chat. The CLI reads a key from stdin with `login --token -`, and its `fill` command reads secrets from a hidden prompt or stdin.

## Run the CLI

- Run the CLI without installing it globally, with `npx --yes @simular-ai/box <command>` from a scratch directory such as /tmp.

- Add `--json` to any command when a later step must parse the result, and read the exit code before trusting the output.

- Check the installed version with `npx --yes @simular-ai/box version`. Version 1.2.1 was verified on this machine on 2026-11-19.

- Read a subcommand help page with `npx --yes @simular-ai/box <command> --help` before using flags you have not used in this conversation. Help output is the source of truth for flags.

## Check sign-in before anything that touches a box

- Check the sign-in state first with `npx --yes @simular-ai/box auth status --json`.

- Stop and hand the sign-in to the user when the CLI reports it is not signed in. Sign-in runs with `npx --yes @simular-ai/box login` in the browser, or with a personal key the user supplies through a secure route.

- Continue through the MCP connector instead when the task cannot wait for a CLI sign-in, and tell the user which route you used.

- List the boxes after a successful sign-in with `npx --yes @simular-ai/box ls --json`, and confirm the target box name or id before any change.

## Operate the box

- Wake a box with `npx --yes @simular-ai/box wake [box]` and put it back to sleep with `npx --yes @simular-ai/box sleep [box]`. A sleeping box keeps its programs and memory for the next wake.

- Run one command in a box with `npx --yes @simular-ai/box exec --box <name or id> -c "<shell command line>"`, and use `rsh` when a tool such as rsync or git needs the box as its remote shell.

- Save state on demand with `npx --yes @simular-ai/box save [box]`, and list kept snapshots with `npx --yes @simular-ai/box snapshots [box]` before any restore.

- Ask the user before `delete`, `upgrade` or `create`, because those change cost, state or the running image. The free account holds one box, so a create on that account needs the user to choose first.

- Read usage with `npx --yes @simular-ai/box usage --json` when a question turns on credits or the daily cap, and cross-check against the MCP connector billing call when the two disagree.

## Set a wake schedule

- Use the CLI schedule when the box must wake on its own, because the MCP tool set has no schedule tool. This matters for the free box, which is deleted after about 14 days of continuous sleep under the plan rules the user supplied.

- List existing schedules with `npx --yes @simular-ai/box schedule list --json` before setting one, because `schedule set` replaces the box schedule.

- Set a schedule with `npx --yes @simular-ai/box schedule set --box <name or id> --cron "<five field cron>" --tz <IANA timezone> --awake-for <duration such as 30m>`. The box wakes a minute before each cron time and sleeps again after the awake window unless someone uses it.

- Remove a schedule with `npx --yes @simular-ai/box schedule clear [box]`, and report that a box the schedule already woke stays up.

## Connect local AI apps and offload work

- Connect the box to local AI apps such as Claude Code, Codex or Cursor with `npx --yes @simular-ai/box connect`, and check the result with `npx --yes @simular-ai/box doctor`. Doctor exits 1 when something needs fixing, so report what it names instead of retrying blindly.

- Remove the connection with `npx --yes @simular-ai/box remove` when the user asks to disconnect an app, and leave other apps untouched.

- Move a repo coding task into the box with `npx --yes @simular-ai/box offload` from the repo directory, after writing the hand-over the command asks for. Exit codes carry the outcome, with 0 done, 1 failed with nothing changed, 3 blocked by the preflight and 5 warnings that need the user yes before `--yes`.

- Bring the work back with `npx --yes @simular-ai/box back`, which waits for the box agent to go idle and then merges its commits against the offload snapshot.

- Check an offload in flight with `npx --yes @simular-ai/box offload status`, and read what the box agent posted with `npx --yes @simular-ai/box offload inbox`.

## Available connectors

- [Simular Box](~/workspace/custom-connectors/custom.simular-box/CONNECTOR.md) for the MCP route to the same box, with its 37 verified tools for shell, files, browser, screenshots, desktop control and box state.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Box by Simular](https://box.simular.ai) for the live box view, the personal key page at box.simular.ai/keys and the billing page. Carry the box name or id into the page and verify state there when a CLI result and an MCP result disagree.

## Alternatives for better results

- Prefer the MCP connector for one-off shell, file and browser work, because it is already signed in on this machine and needs no new device login.

- Prefer the CLI for wake schedules, offloads and local app connections, because the MCP tool set offers none of those.

- Verify the CLI route end to end after the user signs the CLI in. Sign-in, ls, wake, usage and schedule set and list were verified on this machine on 2026-11-19 after the browser login, while `exec` failed twice with an http2 protocol error in this VM, so run commands through the MCP connector shell here until that is retested.
