## SmartScreen warns on install or launch

Releases are not code-signed yet, so SmartScreen shows "Windows protected your PC" / "Unknown publisher". Click **More info → Run anyway**. This is expected and not a sign of a broken download. Smart App Control blocks unsigned apps entirely; see [Installation](Installation#windows).

## WebView2 is missing

If Kotilo fails to start with an error about WebView2, install the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/). The installer normally does this for you, but a locked-down or offline machine can end up without it.

## "Background service not running"

Overview, Mission control, Usage, Reports, Projects, Tasks, Dictation and some settings sections need Kotilo's background service. The app starts it and restarts it if it stops, so a short notice right after start is normal. If it stays:

- restart Kotilo;
- check the service's log in `%LOCALAPPDATA%\kotilo\hub\logs` (`hub-<date>.log`) and the app's log (Settings → About & diagnostics → **Open logs folder**).

Terminals, files, the viewer and basic agent states keep working meanwhile.

## Agent states or the permission card don't appear

- In **Settings → Agents → Agent integrations** the agent should be installed and up to date. Click **Install** or **Repair** if not.
- **Codex** runs new hooks only after you approve them: run `/hooks` in Codex and approve the Kotilo entries. This is needed again after an update changes them.
- **Gemini CLI** runs hooks only in trusted folders.
- An agent session started before the integration was installed keeps its old settings; start a new session.
- The permission card needs the background service. Without it, answer in the terminal as usual.

## The Timeline shows no activity or no changed files

- Activity and the plan come from the agent's integration and live only in memory, so after the background service restarts the Timeline is empty until the agent uses its next tool.
- **OpenCode** reports tool calls only with the current plugin: **Repair** its card and restart OpenCode.
- The plan appears only for agents that keep a to-do list through hooks (Claude Code).
- **Changed files** need `git` on `PATH` and a workspace inside a git repository.

## Hook errors after moving or uninstalling Kotilo

Kotilo's hook entries call `%LOCALAPPDATA%\kotilo\hub\bin\kotilo-hook.exe`. If an agent reports "command not found" for that path:

- **You uninstalled Kotilo without removing the integration:** reinstall Kotilo, click **Uninstall** on the agent's card, then remove Kotilo again. Or delete the entries that mention `kotilo-hook` from the agent's settings file by hand.
- **The helper is missing or old:** start Kotilo (it copies the helper into place) and click **Repair** on the card.

## "The agent's settings file can't be read"

Kotilo refuses to change a settings file that isn't valid JSON or has an unexpected `hooks` shape. Nothing was written. Fix the file, or restore one of the `.kotilo-backup-<timestamp>` copies next to it, and try again.

## A terminal shows garbage or ignores the mouse

Right-click the tab → **Reset terminal**. It turns off mouse modes and the alternate screen a crashed program left on, without restarting the shell. If terminals misbehave in general on Windows, turn off **Use the bundled console host (ConPTY)** in Settings → Terminal and restart.

## Reporting a problem

1. **Collect diagnostics:** Settings → About & diagnostics → **Collect diagnostics**, or **Help: Collect diagnostics** in the command palette. The zip is revealed in Explorer and its path copied. It contains versions, the app's logs, the settings and the non-sensitive parts of the layout (paths, never file contents), and a summary of open panes. It does **not** contain terminal output, file contents or agent conversations. Its `README.txt` lists exactly what is inside.
2. Write down what you did, what you expected and what happened, and whether it happens every time.
3. Add the agent and its version (`claude --version`, `codex --version`, …) and, if you can, a screenshot.
4. For background service problems, add the latest `hub-<date>.log` from `%LOCALAPPDATA%\kotilo\hub\logs`.
5. Open an issue: https://github.com/kotilo-dev/kotilo/issues/new/choose

If Kotilo does not start at all, zip `%LOCALAPPDATA%\kotilo\logs` by hand and say whether the WebView2 Runtime is installed.

Security issues go through [SECURITY.md](https://github.com/kotilo-dev/kotilo/blob/main/SECURITY.md), not public issues.
