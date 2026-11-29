Kotilo reads token usage from the agents' own local session files and databases, so you see what you spend without an extra account. Costs are estimates from a local price table, not official figures.

## Usage

The Usage screen (`Alt+4`) shows:

- **daily usage** for the last 30 days as tokens or cost, filterable by agent;
- **5-hour blocks** of the last 7 days, with tokens, cost and requests;
- a **breakdown** of the last 30 days by project, model or agent.

![Usage: daily tokens, 5-hour blocks and a breakdown by project](images/usage.png)

**Days | Weeks** switches the chart to the last 12 weeks (Monday to Sunday; the current week is partial). Next to it, the change compares this week so far with the same weekdays of last week.

![The weekly view of the last 12 weeks](images/usage-weeks.png)

A model without a price (for example some Codex models) shows "—". Add it to `pricing.json` (Settings → Usage & costs) to estimate its cost.

**Where the data comes from:** Claude Code transcripts, Codex session files, Gemini and Qwen chat recordings, Droid session settings, the OpenCode database, and Copilot CLI after a clean `/exit` (tokens only). Cursor CLI provides no usage data. A custom agent can send `usage` events through the [Agent Integration Protocol](Agent-integrations#agent-integration-protocol).

## Plan limits

Plan limits (for example the 5-hour and weekly windows) appear wherever they are useful: on Overview, in Mission control, in the agent header and in the tray.

![Plan limits on the Overview: Claude Code and Codex CLI, 5-hour and weekly](images/limits-overview.png)

- **Codex CLI** reports its limits in its session files; nothing to set up.
- **Claude Code** reports them only to its status line. Turn on **Show plan limits (status line)** in Settings → Agents → Claude Code. See [Claude Code plan limits](Agent-integrations#claude-code-plan-limits).
- The other agents don't report plan limits.

**Usage alerts** in Settings → Usage & costs send a toast when a 5-hour block passes the token counts you set, when today's estimated cost passes a threshold, or when the block is projected to run out early. The [mascot](Mascot-and-Kotilo-Deck) sweats while the block is projected to cross your threshold.

## Reports

The Reports screen (`Alt+5`) has three tabs:

- **Daily summary:** stored summaries with the day's numbers (active time, sessions, tokens, cost, waiting). New summaries are written by the AI provider you choose in [Settings → AI](Dictation-AI-and-assistant#ai-providers), at the time set in Settings → Usage & costs.
- **Waits:** how long you kept agents waiting over the last 7 days: totals, average and median, permission versus input, by hour of day and by project, and the longest waits.
- **Cost:** a date range grouped by customer, project, agent or model, with **Export CSV** and **Export Excel**. Customer labels are set on the Projects screen.

![Reports: the daily summary with the day at a glance](images/reports.png)
