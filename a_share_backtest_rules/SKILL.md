# A-Share Backtest Market Rules

## Gate every backtest on T+1 first

- Treat Shanghai and Shenzhen as T+1 markets, so shares bought today cannot be sold today.

- Hold every simulated position at least to the next trading day, and reject any strategy leg that buys and sells on the same day.

- Report a same-day variant only as mechanism evidence, never as an executable return, because the trade cannot happen in the real market.

- Check the intraday leg of a mixed strategy separately, since the overnight leg can be legal while the intraday leg repeats the same error.

## Build limit thresholds from board, status and date

- Compute every limit up and limit down threshold as a function of board, ST status and date, and never hardcode one threshold for a whole market.

- Test board before ST status, because ChiNext and STAR ST stocks keep a 20 percent limit while a status-first check wrongly applies 4.9 percent.

- Apply the ChiNext reform breakpoint of 2020-08-24, with a 10 percent limit before the reform and 20 percent after it, or about 3,501 true limit ups go missing from training.

- Apply the main board ST switch of 2026-07-06, with a 5 percent limit before that date and 10 percent after it, because post-switch limit ups were 28 percent false without the switch.

- Run a threshold self-check before any training run, and require zero mis-detections on the known cases before you spend compute on the full build.

## Use adjusted prices for features and pctChg for labels

- Build price features from adjusted close, because raw close jumps on ex-rights days and the jump is not a market move.

- Keep labels on pctChg, which already handles the adjustment, and never relabel from raw price changes.

- Recheck any feature that uses open, high, low or close for the same ex-rights distortion before you trust its importance ranking.

## Record the rule version before you publish numbers

- Write the rule version and its effective date into the run record, so a later reader can tell which threshold set produced the numbers.

- Rerun the threshold self-check whenever the data window extends past a breakpoint, because label impact grows as more post-breakpoint days enter the sample.

- Keep published conclusions separate from the numbers that support them, and restate the baseline whenever a rule fix moves a metric.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user which market the strategy targets before you build the gate, because Hong Kong and US markets do not share these T+1 and limit rules.

- Reuse the verified clean-rerun threshold function instead of rewriting one, when the project already holds it, and diff your counts against its self-check before you run.
