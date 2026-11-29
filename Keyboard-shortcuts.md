On macOS, use ⌘ where this page says Ctrl (inside a terminal, Ctrl still goes to the shell).

## Where a shortcut works

- **Global:** works everywhere, also while a terminal is focused. The key never reaches the shell.
- **Not in a terminal:** works everywhere except in a focused terminal, where the key goes to the program instead.
- **Terminal only:** handled only while a terminal is focused.

This matters most for `Ctrl+P`: in a terminal it goes to the shell or agent (so their own `Ctrl+P` keeps working). `Ctrl+Shift+P` and `Ctrl+,` are global and always open.

## Command palette and quick open

`Ctrl+Shift+P` opens the **command palette**: every command, grouped as "Category: Title", with its shortcut on the right. An empty query shows your recent commands first. `Ctrl+P` opens **quick open**, a fuzzy file search in the active workspace. Typing `>` switches from files to commands, deleting it switches back.

![The command palette](images/command-palette.png)

![Quick open](images/quick-open.png)

## Global

| Shortcut | Action |
|---|---|
| `Alt+1` … `Alt+9` | Workspace, Overview, Mission control, Usage, Reports, Projects, Tasks, Sessions, Dictation |
| `Ctrl+,` | Settings |
| `Ctrl+Shift+P` | Command palette |
| `Ctrl+1` … `Ctrl+9` | Switch to the Nth workspace |
| `Ctrl+B` | Show/hide the left column |
| `Ctrl+J` | Show/hide the terminal |
| `Ctrl+Shift+U` | Show/hide the viewer |
| `` Ctrl+` `` | Focus the workspace's terminal (creates one if needed) |
| `Ctrl+Shift+A` | Jump to the next agent that waits for you |
| `Ctrl+Tab` / `Ctrl+Shift+Tab` | Next / previous viewer tab |
| `F1` | Help |

## System-wide

These work in every app while Kotilo runs (Windows). Change them in Settings → Dictation and Settings → AI.

| Shortcut | Action |
|---|---|
| `Ctrl+Alt+D` | Dictate: hold to talk, or tap to start and tap to finish |
| `Esc` | Cancel the dictation in progress |
| `Ctrl+Alt+Shift+D` | Paste the last dictation again |
| `Ctrl+Alt+Space` | Open/close the assistant (when turned on) |

## Terminal

| Shortcut | Action |
|---|---|
| `Ctrl+C` | Copy the selection; without a selection, interrupt (SIGINT) |
| `Ctrl+V` | Paste text; with an image on the clipboard, send `^V` to the program |
| `Ctrl+Shift+C` / `Ctrl+Shift+V` | Always copy / always paste |
| `Shift+Insert` | Paste |
| Right-click | Copy the selection, otherwise paste |
| `Ctrl+Shift+F` | Search the terminal (`Enter` next, `Shift+Enter` previous, `Esc` close) |
| `Ctrl`+click | Open a file path or URL |

Everything not listed as global (including `Ctrl+P`, `Ctrl+S`, `Ctrl+W`) goes straight to the program in the terminal.

## Permission card and composer

| Shortcut | Where | Action |
|---|---|---|
| `Enter` | Permission card | **Allow once** (the agent's own key) |
| `Esc` | Permission card | **Deny** |
| `Tab` / `Shift+Tab` | Permission card | Move between the buttons |
| `Enter` | Composer | Send |
| `Shift+Enter` | Composer | New line |
| `@` + text | Composer | File suggestions (`↑`/`↓`, `Enter` or `Tab` inserts) |
| `Ctrl+V` | Composer | Attach the clipboard image |
| `Esc` | Composer | Back to the terminal |

## File tree

| Shortcut | Action |
|---|---|
| `↑` / `↓` | Move the selection |
| `←` / `→` | Collapse / expand |
| `Enter` | Open in a preview tab |
| `Ctrl+Enter` | Open in a pinned tab |
| `F2` | Rename |
| `Delete` | Delete (to the Recycle Bin) |
| `Ctrl+V` | Save the clipboard image into the selected folder |

## Viewer and editor

| Shortcut | Action |
|---|---|
| `Ctrl+S` | Save |
| `Ctrl+W` | Close the tab |
| `Ctrl+Shift+M` | Markdown: Edit ↔ Preview |
| `Shift+Alt+F` | Format JSON or XML |
| `Ctrl+F` | Search (in a PDF: in-document search) |

Monaco's own shortcuts (find and replace, multi-cursor, folding) work as usual.

## Review notes and dialogs

| Shortcut | Action |
|---|---|
| `C` (lines selected in a diff) | Add a review note |
| `Shift+F10` (on a workspace row) | Open its menu |
| `Esc` | Close a dialog or menu |
| `Enter` | Confirm the focused (primary) button of a dialog |

The Timeline and splitting the terminal have no shortcut; use **View: Toggle Timeline** and the tab menu's **Split right**.
