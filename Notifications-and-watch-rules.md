Kotilo tells you when an agent needs you, even while you work in another window, and points out risky tool calls without ever blocking them.

## Notifications

While the background service runs, it decides when to notify, using the rules in **Settings → Notifications**:

- an agent needs permission, or waits for your answer;
- an agent finished, or went silent while working;
- reminders, errors and limits, completed todo items, context almost full;
- quiet hours and **Do not disturb**, and the notification language.

The app shows a Windows toast and flashes the taskbar button. No toast is shown when that agent's terminal is already visible in the focused window. **Settings → Agents → Notifications** turns all agent toasts off.

![Settings, Notifications: summary when you are back, notification language and the events to notify about](images/settings-notifications.png)

**Finished work reminder.** With **Remind me about finished work I haven't looked at** (off by default) you get one more toast when a finished turn is still unseen after the set time (30 minutes by default). It comes once per turn, also after a restart.

**Summary when you're back.** When you return after at least 10 minutes without mouse or keyboard input, one toast sums up what happened, for example "While you were away: 2 finished, 1 needs you". It appears only when something is waiting, and not during Do not disturb or quiet hours. Change the minutes (1–240) or turn it off with **Summary when I'm back**.

**Taskbar badge.** Kotilo's taskbar button shows a count of finished work you haven't looked at plus agents waiting for you, each counted once: orange while something waits, blue when it is only finished work.

**Tray.** The tray icon is always there. Its tooltip and menu show today's tokens and cost, the active 5-hour block, your plan limits and the agents waiting for you; click one to open it. Closing the window quits Kotilo unless **Keep running in the tray when the window is closed** (Settings → About & diagnostics) is on.

Clicking a toast does not jump to the pane (Windows notifications don't support that here); press `Ctrl+Shift+A` instead.

## Watch rules

Watch rules flag risky tool calls, such as reading a `.env` file, `git push --force` or `rm -rf` on an absolute path. They **never block anything**: the agent's own permission system decides, and the hook always lets the call through. So a closed or misconfigured Kotilo can never stop an agent.

A match shows up in three places:

1. **Permission card:** a **Rule: <name>** strip above the risk label.
2. **Timeline:** a warning mark on the tool row, with the rule name on hover.
3. **Toast:** "<rule> · <tool>" when the call ran without asking you. At most one toast per rule and session every 5 minutes; quiet hours and Do not disturb apply. The command itself is never in the toast.

![A force push matches the Force push rule; the permission card shows Rule: Force push](images/watch-rule-permission.png)

![The Timeline marks the tool call that matched a rule](images/watch-rule-timeline.png)

Rules are checked on every tool call, also the ones your allow list or a bypass mode lets through. Claude Code, Codex, Gemini, Droid, Qwen and OpenCode report a call before it runs, so the warning comes as it starts. Cursor and GitHub Copilot report it afterwards, so their warning comes after the fact.

### Managing rules

**Settings → Notifications → Watch rules**:

- turns the feature on or off;
- switches each **built-in rule** and its toast: secret files, force push, irreversible git commands, wide deletes, dropping database tables, piping a download into a shell;
- adds **your own rules**: a name, tool names, a command pattern (regular expression) and path patterns (globs). Every field you fill must match;
- **Try a command** shows which rules a sample command would hit.

![Built-in rules, your rules, the rule editor, Try a command and project rules](images/watch-rule-editor.png)

### Project rules

A project can bring its own rules in `.kotilo/watch.json`. They are used only after you tick **Use this project's rules** for that project, so a cloned repository cannot start sending you toasts on its own. Project rules can only add warnings, never turn off yours. Limits: 64 KB, 50 rules.

```json
{
  "rules": [
    { "id": "prod-db", "name": "Production database",
      "command": "psql\\s+.*prod\\.example\\.com", "notify": true },
    { "id": "migrations", "name": "Migration files", "paths": ["db/migrations/**"] }
  ]
}
```

A rule with an invalid pattern shows ⚠ and the reason on its row. Nothing about a match is stored on disk; the log names only the rule id.
