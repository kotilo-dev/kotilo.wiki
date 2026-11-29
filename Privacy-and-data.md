Kotilo runs on your computer and keeps its data there. This page lists what it stores, where, and every network connection it makes.

## Promises

- **No telemetry.** No analytics, crash reports or tracking of any kind.
- **No transcript content at rest.** Agent prompts and responses are never written to Kotilo's database or logs; only counts and metadata (times, states, token counts, file paths). Dictated audio is never stored; the recognised text is kept in a local dictation history that you can clear or turn off. The only prompt text Kotilo keeps is a prompt you save yourself.
- **Never touches agent credentials.** Kotilo does not read, copy, store or send any agent's login or token files.
- **Agent config files stay yours.** Hooks are installed only when you ask, backup-first, and only Kotilo's own entries are ever added or removed.
- **Keys in the vault.** API keys for AI endpoints live in Windows Credential Manager, never in settings or logs.

## Network connections

Kotilo connects to the network only in these cases, all of which you control:

| Connection | When | How to turn it off |
|---|---|---|
| GitHub Releases | Update check, a few seconds after start | Settings → About & diagnostics → **Check for updates on start** |
| Hugging Face | Downloading a Whisper speech model | Only when you pick a model |
| Your AI provider | When an AI feature runs (assistant, daily summary, dictation cleanup) | Settings → AI; choose a local endpoint for **Fully local** |

The background service listens only on `127.0.0.1` and accepts only requests that carry its access token. The Kotilo Deck connection stays on `127.0.0.1` as well.

Full text: [privacy policy](https://github.com/kotilo-dev/kotilo/blob/main/docs/legal/privacy.md).

## Where data lives (Windows)

| Location | Contents |
|---|---|
| `%APPDATA%\kotilo\state.json` | Workspaces, open tabs, panel and window layout, terminal tabs, UI language |
| `%APPDATA%\kotilo\settings.json` | App settings, saved prompts and quick commands |
| `%APPDATA%\kotilo\adapters\<id>\adapter.json` | Custom agent definitions |
| `%LOCALAPPDATA%\kotilo\hub\` | The background service: `hub.db` (sessions, usage, tasks, dictation history), its `settings.json`, `pricing.json`, `logs\` and `bin\kotilo-hook.exe` |
| `%LOCALAPPDATA%\kotilo\logs\kotilo.log` | The app's log (5 files of about 1 MB, rotated at start) |
| `%LOCALAPPDATA%\kotilo\diagnostics\` | Zips written by **Collect diagnostics** (5 most recent kept) |
| `~/.kotilo/companion.token` | The shared key for Kotilo Deck |
| `<workspace>/.kotilo/` | Pasted images (`attachments/`), worktrees, `docs.toml`, `watch.json` |

If `state.json` or `settings.json` becomes invalid JSON, Kotilo starts with defaults and renames the bad file to `*.corrupt`, so nothing is lost silently.

## What the logs contain

Startup and shutdown, terminal start failures, hook errors and error messages. Never terminal input or output, clipboard contents, file contents or agent prompts and responses. The background service keeps daily logs for 14 days.
