# InstaBox CLI and SDKs

## Choose the route

- Use the registered API connector first for listing machines, checking state and running commands, because its key is already stored and verified on this machine.

- Use the official CLI when the user wants SSH, an interactive shell, or the agent toolkit on their own computer. One command, `npx instabox@latest`, signs in, installs the `instabox` CLI and adds the official agent skills.

- Use the TypeScript SDK `@insforge/instabox-sdk` or the Python SDK `instabox-sdk` when the user is building a program that creates and drives machines itself. Note that the PyPI project named only `instabox` belongs to someone else.

- Use the hosted MCP server at `https://api.instabox.sh/mcp` when another agent client needs InstaBox tools, added with `instabox mcp init <client>`.

- Keep every route on the same API key discipline. Keys start with `ibk_`, carry scopes, and live in secret storage or an environment variable on the user's own server, never in code, chat or a browser.

## Work through the connector

- Prove access with the machines list before any change in a conversation, following the connector doc.

- Run commands in the free machine with the connector exec command, and read `exitCode` and `timedOut` before treating output as complete.

- Store work and data under `/data` inside the machine, because that disk is the persistent one. The root disk is smaller and the home directory lives under `/data/home`.

- Split or checkpoint any job that could pass the run cap. This account shows a 120 minute max run and auto-suspend after 1800 seconds idle, so a silent long job can be paused mid-flight.

- Check the machine state after a pause before resuming work, and read what already finished from files under `/data` instead of rerunning from zero.

## Work through the CLI

- Install or refresh the CLI with `npx instabox@latest` on the user's own computer, and let its browser sign-in belong to the user.

- Drive machines with `instabox create --name <name>`, `instabox ssh <name>` for a shell and `instabox exec <name> -- <command>` for one command, as the official quick start documents.

- Create additional keys with `instabox keys create` only when the user asks for a new key, and name the scopes on the command so the key stays restricted.

- Prefer the connector over a fresh CLI sign-in on this VM, because the CLI sign-in here is untested while the connector is verified.

## Respect the free account shape

- Treat the free workspace as a one machine account. The existing free-machine fills the slot, so creating another machine is a user decision, not a default step.

- Ask before any delete, because the registered key carries no delete scope and a delete removes the machine and its snapshots.

- Report the run cap and the idle pause whenever you hand the user a plan that runs longer than about two hours, and offer a checkpointed split instead.

## Available connectors

- [InstaBox](~/workspace/custom-connectors/custom.instabox/CONNECTOR.md) for the verified REST API route with the registered muse-local key, covering machine lists, exec, usage and snapshots.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [InstaBox docs](https://instabox.sh/docs/start.md) for the quick start, the SDK integration pages and the API reference. Carry the machine name or id into the dashboard and verify state there when an API result looks stale.

## Alternatives for better results

- Run heavy CPU batches on this machine before the other free boxes, because its exec path is a plain API call that returns stdout and the exit code in one response, verified working on 2026-11-19.

- Fall back to the Simular Box MCP shell for desktop or browser work inside a machine, because InstaBox exec is a headless shell and its desktop goes through a separate VNC route.
