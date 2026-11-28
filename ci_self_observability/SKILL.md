# Self-observing CI workflows

## Make the workflow report its own failures

- Design every unattended workflow as if the agent can never open the run page. Logs the agent cannot pull from its side do not exist for debugging.

- Add a report step that always runs, using `if: failure()` or `if: always()`, so a failed run still publishes what happened.

- Upload the failing step logs and the parsed summary as run artifacts, and post the summary to the same place the run reports to, such as a branch, an issue, or a chat webhook.

- Prove the report path works before trusting it. Run the workflow with a deliberately failing step on a scratch branch and confirm the report lands.

## Keep exit codes honest and wait for readiness

- Turn on `set -o pipefail` in any step that pipes through `tee` or another filter, so a failure inside the pipeline fails the step instead of being marked success.

- Never assume a service is ready because its start command returned. Poll its health endpoint until it answers, with a generous cap such as 15 minutes on slow runners.

- Raise timeouts that assume a fast machine. On ARM runners a parse can take half an hour, so pass an explicit wait such as `--wait 1800` instead of a 60 second default.

- Check the published logs to see which step actually failed before announcing the root cause. A timing guess announced too early can be wrong, and the correction costs another cycle.

- Treat a container registry login failure as a possible redacted secret expression in the written workflow file before you change any credential. Open the workflow file first and check the login line for a redacted placeholder, and change credentials only if that line is intact.

## Keep parallel runs from clobbering each other

- Give each run its own report path, such as the run id or a timestamp, when several runs can be in flight at once.

- Never wipe a shared publish branch with `git rm -rf .` in the publish step. Parallel runs overwrite each other's reports.

- Keep `secrets` out of step `if:` expressions. GitHub Actions does not allow them there, so move the check into the run script itself.

## Read the workflow before the first run

- Read the workflow file before you set any secret or start the first run, and list every name that follows `secrets.` in the file.

- Set a secret only under a name that appears in that list, and never guess a conventional spelling when the workflow uses a different spelling.

- Check the `on:` triggers in the same read, and tell the user which event actually publishes a release before you promise one from a manual run.

- Confirm each listed secret exists under its exact name before the first run, and fix a missing or misspelled name before you rerun.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [GitHub Docs: GitHub Actions](https://docs.github.com/en/actions) for workflow syntax, expressions, and the `if:` condition reference. Carry the workflow file and the exact error text into `browser.browse`, and verify any syntax claim against the current docs page before pushing.

## Alternatives for better results

- Parse the workflow file with a YAML parser before pushing, so syntax errors never cost a runner cycle.

- Route token heavy traffic through CI with repo secrets and keep the agent side on public read APIs, so no approval card blocks a long unattended run.

- Keep project specific CI facts, such as runner labels and mirror URLs, in the repo docs, and keep this skill to the reusable method.
