These three screens help you keep track of work across projects and days.

## Projects

Projects (`Alt+6`) are found from agent activity. **Add project folder…** tracks one that has no activity yet.

![Projects: todo progress, the next open item, todo files and project details](images/projects.png)

Each project shows:

- its **todo progress**, from files that match the todo file pattern in Settings → Projects (for example `tasks/todo.md`);
- the **next open item** and the last activity;
- its **git state**: branch, changed files, ahead/behind.

Select a project to list its todo files. **Open** opens one in the viewer, and clicking an open item opens it at its line (when the project is one of your workspaces). Under **Project details** you can set a display name, a customer (used by cost reports) and hide the project.

## Tasks

Tasks (`Alt+7`) are your own notes and to-dos, separate from project todo files.

![Tasks: quick add, filters, general notes and project tasks](images/tasks.png)

- Type in **Quick add** and press `Enter`. The first line is the title, the rest is detail.
- A task can have a due date and time, a priority and a project.
- Filter by open, completed or all, and search by text or project. Overdue tasks and tasks due today are marked.
- Due reminders are set in Settings → Tasks.

## Sessions

Sessions (`Alt+8`) lists every agent session Kotilo has seen in the last 7, 30 or 90 days, newest first: the agent, model, project folder, last activity, tokens, estimated cost and duration.

![Sessions grouped by project, with Resume buttons](images/sessions.png)

- **Search** matches the project, folder, model, agent and session ID.
- **This workspace** keeps the sessions whose folder is in the active workspace.
- **Group** by project, agent or not at all.

**Resume** opens a new terminal tab in the session's folder and runs the agent's own resume command:

| Agent | Command |
|---|---|
| Claude Code | `claude --resume <id>` |
| Codex CLI | `codex resume <id>` |
| Gemini CLI | `gemini --resume <id>` |
| GitHub Copilot CLI | `copilot --resume <id>` |
| Cursor CLI | `cursor-agent --resume <id>` |
| Factory Droid | `droid --resume <id>` |
| Qwen Code | `qwen --resume <id>` |
| OpenCode | `opencode --session <id>` |

The button's tooltip shows the exact command. If the folder is not a workspace yet, it is added as one. A session that is still running shows its state instead: **Go to** jumps to it when it runs in a Kotilo terminal. **…** copies the resume command, the session ID or the folder. Custom agents can offer Resume with `launch.resumeArgs` in their `adapter.json`.

The list holds metadata only, never prompts or answers.
