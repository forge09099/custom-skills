# Long-Lived Collector Watchdog

## Launch detached and confirm survival

- Start a long lived process with `setsid nohup <command> < /dev/null &`, so it survives the end of the session that launched it.

- Wait 60 seconds after launch and check that the process is still alive, because a launch that dies in the first minute looks successful until the data gap appears.

- Treat a 60 second check as a launch check only, not as proof the process will stay alive, because a process can die silently an hour later with no error in its log.

## Check liveness on a schedule

- Schedule a separate periodic check with `cron.add` that runs whether or not the collector is healthy, and give the check its own job so a dead collector cannot take the check down with it.

- Make the check read the process list and the newest output timestamp, and treat a stale timestamp or a missing process as a dead collector even when the log shows no error.

- Keep the check interval short enough that the worst data gap stays acceptable, and record the interval in the job record so a later reader knows how long a gap can be.

## Restart and record the gap

- Restart a dead collector from the same launch command and confirm it survives the 60 second check again, because a restart that dies the same way needs a fix rather than another restart.

- Write the start and end of every gap into the run record, with the cause when known, so the missing data is visible instead of silently absent.

- Prefer a restart that resumes from the last good output over one that replays the whole day, when the collector supports resume, because replay wastes time and can duplicate data.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Run a collector as a scheduled job with a short period instead of a single long lived process, when the work divides into small independent runs, because a fresh run each period limits how much one failure can lose.

- Add a heartbeat line to the collector output on every round, so the liveness check can tell a live but idle collector apart from a stuck one.
