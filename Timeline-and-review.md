The Timeline on the right edge of the Workspace screen shows what the agent in the focused terminal is doing and what it has changed. From there you can open diffs, leave review notes on lines and hand them back to the agent.

![The Timeline: the agent's plan, its tool calls and the changed files](images/timeline.png)

## What the Timeline shows

It follows the active tab (in a split, the half that last had focus). When that tab has no agent, it shows the most recently active session of the workspace folder. Hide or show it with the arrow at its top or **View: Toggle Timeline** in the command palette; drag its left edge to resize. A button at the top also shows or hides the viewer.

- **Plan:** the agent's current to-do list with progress, for example `3 / 5` (Claude Code's TodoWrite list).
- **Activity:** tool calls, newest first, with a letter per kind (read, edit, write, command, search, sub-task), the file or command, and whether it is running, done, failed or denied, with its duration. A **New prompt** line marks where each of your prompts started. A small warning mark shows a [watch rule](Notifications-and-watch-rules) match.
- **Changed files:** the workspace's uncommitted git changes against `HEAD`, with `+added −removed` counts. Files the agent edited or wrote come first under **Touched by the agent**; everything else (including changes from the agent's shell commands) is under **Other changes**.

Activity and the plan live only in the background service's memory: the last 200 tool calls per session, dropped 10 minutes after the session ends. File contents and tool output are never part of it. Copilot CLI and Cursor CLI report tools only after they finish, so they show finished entries only. Changed files come from running `git` read-only, so `git` must be on `PATH`.

## Diffs

Click a changed file to open a read-only **diff tab** in the viewer: `HEAD` on the left, your working copy on the right. The viewer widens for it. Binary files and `HEAD` versions over 2 MB show a notice instead.

![A diff tab next to the Timeline](images/timeline-diff.png)

## Review notes

Review notes let you comment on the agent's changes the way you would in a pull request, then send all comments back as one prompt.

1. In a diff tab, hover a line of the working copy and click **+** in the margin. You can also select lines and press **C**, or right-click → **Add review note**.
2. Write what should change and press `Enter`. The note stays under its lines and follows them when the file changes; if the lines disappear it is marked **Lines changed**.
3. **Resolve** folds a note away; **Reopen** brings it back.
4. **Send N notes to…** in the diff header lists the agents running in the workspace. It puts every open note of the workspace (all files) into that agent's composer as one prompt, with file, lines and code. You read it and send it.

![Review notes under the changed lines of a diff](images/review-notes.png)

![The notes arrive in the agent's composer as one prompt](images/review-notes-sent.png)

Notes that are still open go along again next time. The changed-files list shows each file's open notes. Notes are kept in memory only and are gone after a restart.
