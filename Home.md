Kotilo is a free, open-source desktop workspace for people who run AI coding agents. Every agent runs unmodified in a real terminal, signed in with your own account, and Kotilo shows what each one is doing: working, waiting for your permission, waiting for an answer, done or failed. You can answer a permission request from a card, watch all agents on one screen, review what they changed, and keep an eye on tokens, cost and plan limits. It runs on Windows 11, Linux and macOS (beta), in English and Turkish.

![An agent asks for permission: the card shows the command and its risk; allow once, always allow or deny](images/permission-card.png)

Kotilo works with Claude Code, Codex CLI, GitHub Copilot CLI, Gemini CLI, Qwen Code, Factory Droid, OpenCode and Cursor CLI, and with any other agent you describe in an `adapter.json` file. It does not replace or wrap the agents, does not talk to their services for you and never touches their login or token files.

## What you see in the app

The rail on the far left switches screens. `Alt+1` … `Alt+9` reach them from anywhere, even from inside a terminal.

| Screen | What it does | Guide |
|---|---|---|
| Workspace (`Alt+1`) | Workspaces and files, terminals with agents, the viewer and the timeline | [Workspaces and files](Workspaces-and-files), [Terminals](Terminals), [Agents and permissions](Agents-and-permissions) |
| Overview (`Alt+2`) | The current 5-hour block, today and this week, plan limits, who is waiting for you | [Mission control and overview](Mission-control-and-overview) |
| Mission control (`Alt+3`) | Every live agent session as a tile with its latest output, plus worktrees | [Mission control and overview](Mission-control-and-overview), [Worktrees](Worktrees) |
| Usage (`Alt+4`) | Tokens and estimated cost by day, week, 5-hour block, project, model and agent | [Usage, limits and reports](Usage-limits-and-reports) |
| Reports (`Alt+5`) | Daily summaries, how long agents waited for you, cost reports with export | [Usage, limits and reports](Usage-limits-and-reports) |
| Projects (`Alt+6`) | Progress from todo files, git state, display names and customers | [Projects, tasks and sessions](Projects-tasks-and-sessions) |
| Tasks (`Alt+7`) | Your own notes and to-dos | [Projects, tasks and sessions](Projects-tasks-and-sessions) |
| Sessions (`Alt+8`) | Past and running agent sessions; resume one in a new tab | [Projects, tasks and sessions](Projects-tasks-and-sessions) |
| Dictation (`Alt+9`) | Local speech-to-text models and history | [Dictation, AI and assistant](Dictation-AI-and-assistant) |
| Settings (`Ctrl+,`) | Appearance, terminals, agents, notifications, AI and more | [Settings and themes](Settings-and-themes) |

![Mission control: every agent session with its state and latest output](images/mission-control.png)

## Pages in this wiki

1. [Installation](Installation): Windows, Linux, macOS, updates, uninstalling
2. [Getting started](Getting-started): first workspace, agent integration, first agent
3. [Workspaces and files](Workspaces-and-files): workspaces, groups, file tree, viewer
4. [Terminals](Terminals): tabs, split panes, quick commands, links, images
5. [Agents and permissions](Agents-and-permissions): states, the Agents panel, permission card, composer
6. [Agent integrations](Agent-integrations): supported agents, hooks, custom agents, the Agent Integration Protocol
7. [Mission control and overview](Mission-control-and-overview)
8. [Timeline and review](Timeline-and-review): plan, tool calls, changed files, diffs, review notes
9. [Worktrees](Worktrees): several agents on one repository
10. [Docs check](Docs-check): missing paths and stale docs, in the app and in CI
11. [Agent context](Agent-context): what an agent reads before you type
12. [Notifications and watch rules](Notifications-and-watch-rules)
13. [Usage, limits and reports](Usage-limits-and-reports)
14. [Projects, tasks and sessions](Projects-tasks-and-sessions)
15. [Dictation, AI and assistant](Dictation-AI-and-assistant)
16. [Mascot and Kotilo Deck](Mascot-and-Kotilo-Deck)
17. [Settings and themes](Settings-and-themes)
18. [Keyboard shortcuts](Keyboard-shortcuts)
19. [Privacy and data](Privacy-and-data)
20. [Troubleshooting](Troubleshooting)

## Links

- Download: [latest release](https://github.com/kotilo-dev/kotilo/releases/latest)
- Product page: https://kotilo.dev/desktop/
- Questions: [GitHub Discussions](https://github.com/kotilo-dev/kotilo/discussions) · Bugs and ideas: [GitHub Issues](https://github.com/kotilo-dev/kotilo/issues)
- The same guide is built into the app: press **F1** or click **?** in the status bar.

*Screenshots show version 0.11.1 in the default Kotilo Dark theme. They come from the app's end-to-end tests and use invented demo projects and numbers.*
