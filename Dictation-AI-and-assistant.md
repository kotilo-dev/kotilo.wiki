Kotilo has a few AI features of its own: local dictation, a small assistant, daily summaries and dictation cleanup. Speech recognition always runs on your computer. The other features run on a provider you pick: an agent CLI you already have, or any OpenAI-compatible endpoint, including fully local ones.

Dictation, the assistant's global shortcut and saved API keys are Windows-only for now.

## Dictation

Dictation turns speech into text with Whisper, on your computer. Audio is never stored.

**Live dictation.** Put the cursor where the text should go (an editor, a chat box, a terminal, in Kotilo or any other app) and use the shortcut, `Ctrl+Alt+D` by default:

- **hold** it while you speak and release to finish, or
- **tap** it to start and tap again to finish;
- `Esc` or ✕ on the overlay cancels.

![The dictation overlay while listening](images/dictation-overlay.png)

A small overlay at the bottom of the screen shows the level, the time and the next step (listening, transcribing, AI cleanup, result). It never takes focus, so the text goes into the window you started from. Recording stops by itself after the maximum length (5 minutes by default).

The text is pasted (the clipboard is restored afterwards) or typed, as set in Settings → Dictation; terminals get `Shift+Insert`. A window that runs as administrator can't receive input from Kotilo; the text is then left on the clipboard. `Ctrl+Alt+Shift+D` pastes the last dictation again. Optional outputs are the clipboard and a Markdown file. Turkish and English are recognised (or automatic); words in the vocabulary list are spelled as written there.

**The Dictation screen** (`Alt+9`) downloads a speech model (Large is more accurate and fast with a graphics card; Small is lighter), shows the shortcut and warns when another program uses it, and keeps the dictation history (copy, delete, clear; it can be turned off).

![The Dictation screen: speech models and history](images/dictation.png)

The composer under every agent terminal has its own microphone button, which uses the same model; see [Agents and permissions](Agents-and-permissions#the-composer).

## AI providers

The assistant, the daily summary and dictation cleanup each run on a provider you pick in **Settings → AI**, with an optional model.

![Settings, AI: a provider per feature, agent CLIs and OpenAI-compatible endpoints](images/settings-ai.png)

- **Agent CLIs.** Your installed agents (Claude Code, Codex, Copilot, OpenCode, …) run headless, with tools off, under your own sign-in. These runs use your own subscription or quota and never show up as sessions. Agents marked **Not verified** use a headless command from their docs that hasn't been checked against your version yet.
- **OpenAI-compatible endpoints.** Any server that speaks the OpenAI chat API: **Ollama** (`http://127.0.0.1:11434/v1`), **LM Studio** (`http://127.0.0.1:1234/v1`), **llama.cpp** (`http://127.0.0.1:8080/v1`) or a hosted API. **Add endpoint…** asks for a name, the base URL, a default model (**Load models** lists what the server offers) and an optional API key. Endpoints on this computer get a **Local** badge.

**Keys** go straight into Windows Credential Manager. They are never written to the settings file or the logs; the app only shows **Key saved**. Deleting an endpoint deletes its key too.

**Test** sends a fixed "Reply with OK" prompt and shows how long it took, or why it failed (not installed, not signed in, unreachable, key rejected, timed out, …).

**Fully local** appears when every AI feature that is on uses an endpoint on this computer, so nothing leaves it. Prompts and answers are never logged or stored; the log gets only the provider, the duration and the outcome.

## Assistant

The assistant is a small chat window for quick everyday questions ("how do I undo the last commit?", "what does this regex do?"). It is a general-purpose chat: it doesn't see your sessions, files, terminals or usage, and the AI runs with tools off.

![The assistant answering a git question, with the privacy note in the footer](images/assistant.png)

**Turn it on** in Settings → AI, in the **Assistant** row: **Turn on the assistant**, pick a **Shortcut** (default `Ctrl+Alt+Space`) and save. The shortcut works from any app and toggles the window. **Open assistant** in the same row, or in the mascot's menu, opens it too.

| Key | Action |
|---|---|
| `Enter` | Send |
| `Shift+Enter` | New line |
| `↑` in an empty box | Edit the last question (it and its answer are removed) |
| `Esc` | Stop the answer being written; otherwise close the window |
| `Ctrl+N` | New chat |

Answers stream in and support Markdown, tables and highlighted code, with copy buttons. **Stop** ends an answer and keeps what was written.

**Nothing is saved.** Every opening starts a new chat that exists only while the window is open. Kotilo writes no message, answer or title anywhere. When the assistant runs on an agent CLI, that CLI may keep its own copy in its session files: Kotilo starts Claude Code, Codex and Qwen Code without session files, and the footer warns for the others.
