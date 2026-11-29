Two screens give you the whole picture at once: **Mission control** for the agents themselves and **Overview** for the numbers.

## Mission control

Mission control (`Alt+3`) shows every live agent session as a tile, so you can follow several agents without switching tabs.

![Mission control with three agents: one needs permission, one is working, one is done](images/mission-control.png)

**The header** counts the agents and how many need you, are working or are done. The filter next to it shows:

- **All**: every session, including stale ones and idle ones you have already seen;
- **Needs you**: waiting for permission or an answer, or ended with an error;
- **Working**;
- **Done**: finished work you haven't looked at yet.

**Mark all as seen** (shown while there is unseen work) clears every Done at once.

**Each tile** shows the project, agent and model, the state and how long it has lasted, and a preview: the last five non-empty lines of the agent's terminal, refreshed about once a second while Mission control is visible. The preview is read from the screen and is never logged or stored. The footer shows the waiting time, context use or the running tool, active subagents and the cost (or tokens when the model has no price). Tiles that need you are outlined.

**Click a tile** to jump to the agent's workspace and tab; this also marks its work as seen.

![The Needs you filter shows only the agent waiting for permission](images/mission-control-needs-you.png)

**Sessions started outside Kotilo** (in another terminal) are marked **Running outside Kotilo**. They have no preview and cannot be opened; the tile shows what Kotilo knows instead: a pending permission, the agent's last notification or its current tool.

Below the tiles sits the **Worktrees** panel, described in [Worktrees](Worktrees).

## Overview

Overview (`Alt+2`) shows the numbers at a glance:

- a summary line: sessions, how many need you, how many are working;
- the **active 5-hour block** with time left, burn rate and a projection;
- **Totals**: today and this week side by side;
- **Plan limits** as reported by the agents (Codex, and Claude Code with the [status line helper](Agent-integrations#claude-code-plan-limits));
- **Waiting for you** with **Open mission control**;
- **Project progress** from your todo files.

![Overview: usage this block, totals, plan limits, waiting for you, project progress](images/overview.png)

Costs are local estimates from the price table (Settings → Usage & costs), not official figures. Limits are the agent's own latest report.
