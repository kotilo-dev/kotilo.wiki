Kotilo's terminals are real shells (ConPTY on Windows, a PTY on Linux and macOS). Agents run in them unmodified, exactly as they would in Windows Terminal.

## Tabs

- **+** opens a tab with your default shell; **▾** next to it lists every detected profile: PowerShell 7, Windows PowerShell, cmd, Git Bash and WSL, whichever are installed.
- **New agent ▾** starts a tab running an installed agent, then any extra commands from **Settings → Agents → Agent commands**.
- Each workspace has its own tabs. They keep running, with 10,000 lines of scrollback, when you switch workspace or screen.
- Agent tabs show the agent's avatar and its live title.
- Closing a tab with a running program asks first and lists the processes.

**Restored agent tabs are not started automatically.** After a restart an agent tab shows **Start `<command>`** and **Start shell only**, so nothing runs (or spends tokens) until you click.

![A restored tab offers Start claude or Start shell only](images/restore-start.png)

**Tab menu** (right-click a tab): **Split right**, **Copy recent output** (the last 1,000 lines), **Reset terminal** (turns off mouse modes and the alternate screen a crashed program left on, without restarting the shell) and **Close**.

![The tab menu: split right, copy recent output, reset terminal, close](images/terminal-tab-menu.png)

## Copy and paste

Kotilo follows Windows Terminal:

- `Ctrl+C` copies when text is selected, otherwise it interrupts (SIGINT).
- `Ctrl+V` pastes. With an image on the clipboard it sends `^V`, so an agent's own image paste still works.
- `Ctrl+Shift+C` / `Ctrl+Shift+V` always copy and paste.
- Right-click copies a selection, otherwise pastes. **Copy on select** in Settings → Terminal copies every selection.
- Pasting several lines into a plain shell asks first ("Paste N lines into the terminal?"). Agents that use bracketed paste get the block directly.
- Programs such as tmux, vim or an SSH session can put text on the clipboard with OSC 52; they can never read it. Turn this off with **Let programs copy to the clipboard**.

## Links

`Ctrl`+click a file path in the output (for example `src/foo.ts:42`) to open it in the viewer at that line, or a URL to open it in your browser. A plain click on a link shows its actions: open it, or copy the link or path.

![Clicking a link offers open in browser or copy link](images/terminal-link-menu.png)

`Ctrl+Shift+F` searches the terminal.

## Split pane

The terminal panel can show two tabs side by side, for example two agents at once:

- right-click a tab → **Split right**,
- drag a tab onto the right half of the terminal area, or
- click the split button in an agent's header strip.

Each half has its own title row, header strip, permission card and composer. The **×** in a half's title row, the tab menu's **Close split** or the header button takes a half away; its tab stays open. Splitting never closes or duplicates a terminal, and the split is remembered across restarts. The [Timeline](Timeline-and-review) follows the half that last had focus.

![Two agents side by side: Claude Code working on the left, Codex waiting for permission on the right](images/split-pane.png)

## Quick commands

Quick commands are shell commands and agent prompts you run often, saved once and started with a click.

**Run one** from the **lightning button** in the terminal header, or from the command palette (**Run: <name>** for commands, **Prompt: <name>** for prompts).

![The quick commands menu: commands, prompts and Manage quick commands](images/quick-commands-menu.png)

- A **shell command** is typed into the current terminal and run, if a plain shell runs there. If an agent runs in the tab, the command opens in a new tab instead, so it never lands in an agent's input.
- An **agent prompt** goes into the composer of the current agent (or the workspace's first running agent). Nothing is sent until you send it.

**Manage them** in **Settings → Quick commands**: **Add** asks for the type, a name, the text and where it is available (all workspaces or one folder). Prompts you save from the composer appear here too.

![Settings, Quick commands with an agent prompt and a shell command](images/quick-commands-settings.png)

## Fonts, icons and images

- **Font:** Geist Mono by default; change family and size (8–32) in Settings → Terminal. On Windows the font fields offer a list of installed fonts.
- **Prompt icons:** if a Nerd Font is installed (for oh-my-posh, starship and similar prompts), terminals use it in front of the default font. Settings → Terminal shows which one.
- **Images:** sixel and iTerm inline images work, for example `fastfetch --logo-type sixel`. On Windows Kotilo ships Microsoft's own ConPTY (the one Windows Terminal uses) for this. If a terminal misbehaves, turn off **Use the bundled console host (ConPTY)** and restart.
- **Colours:** terminals follow the app theme or use a scheme of their own, including schemes imported from Windows Terminal. See [Settings and themes](Settings-and-themes).
