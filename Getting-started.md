This page takes you from a fresh install to your first agent with live status and a permission card. It takes about five minutes.

## 1. Add a workspace

A workspace is a project folder. Open the **Workspace** screen (`Alt+1`) and either:

- click **+** in the Workspaces panel header and pick one or more folders,
- drag a folder from Explorer onto the window, or
- run **Workspaces: Add workspace…** from the command palette (`Ctrl+Shift+P`).

![The Workspace screen: files on the left, the terminal in the middle, the viewer and the timeline on the right](images/workspace.png)

The Workspace screen has four columns: **Workspaces / Files** and **Agents** on the left, the **Terminal** in the middle, the **Viewer** next to it and the **Timeline** on the far right. Drag the dividers to resize them; `Ctrl+B`, `Ctrl+J` and `Ctrl+Shift+U` hide and show the left column, the terminal and the viewer.

## 2. Install the integration for your agents

Kotilo learns an agent's state from the hooks (or plugin) that the agent already supports. Nothing is installed until you ask.

1. Open **Settings → Agents** (`Ctrl+,`, then **Agents**).
2. Under **Agent integrations**, each agent has a card that says whether its program was found on `PATH` and whether its hooks are installed.
3. Click **Install** on the agents you use.

![Settings, Agents: launch commands, the Kotilo Deck switch and one card per agent integration](images/settings-agents.png)

Every install makes a backup of the agent's settings file first and keeps everything else in it. **Uninstall** removes only Kotilo's own entries. Some agents need one more step, which the card tells you about:

- **Codex** runs new hooks only after you approve them: open Codex, run `/hooks` and approve the Kotilo entries.
- **Gemini CLI** runs hooks only in folders you trusted in Gemini.
- **OpenCode** needs a restart after the plugin is installed.

More in [Agent integrations](Agent-integrations).

## 3. Start an agent

In the terminal panel, click **New agent ▾** and pick an agent. It starts in a new tab in the workspace folder. You can also start one from a plain shell tab by typing its command (`claude`, `codex`, …): Kotilo recognises it either way.

As soon as the agent works, a header strip appears above its terminal with the project, branch, model, state, context use, session tokens or cost and the agent's plan limit. The terminal gets an amber frame while the agent works and a red-orange frame while it waits for you.

## 4. Answer a permission request

When the agent asks to run a command or edit a file, a card appears over the bottom of its terminal:

![A Codex permission card with the command, a risk label and the buttons](images/workspace-two-agents.png)

- **Allow once** (`Enter`) and **Deny** (`Esc`) press the agent's own keys in its terminal, so the result is exactly the same as answering the prompt yourself.
- **Always allow in this project** uses the agent's own "always allow" option where it has one.
- **Answer in terminal** hides the card and puts the focus in the terminal.

Details in [Agents and permissions](Agents-and-permissions).

## 5. Look around

- **Mission control** (`Alt+3`) shows every running agent as a tile. See [Mission control and overview](Mission-control-and-overview).
- The **Timeline** on the right shows the agent's plan, its tool calls and the files it changed. See [Timeline and review](Timeline-and-review).
- **Usage** (`Alt+4`) shows tokens and estimated cost. See [Usage, limits and reports](Usage-limits-and-reports).
- **Settings → Appearance** has 28 themes and an interface scale. See [Settings and themes](Settings-and-themes).

Press **F1** at any time for the built-in guide. It has the same content as this wiki, follows the app's language and works offline.

![The built-in help, opened with F1](images/help.png)
