Open Settings with `Ctrl+,`, the gear at the bottom of the rail, or the command palette. The section list is on the left, with a filter box at the top.

![Settings, Appearance: mode, dark theme and light theme pickers](images/settings-appearance.png)

## App settings (apply at once)

| Section | What you can set |
|---|---|
| Appearance | Mode (Dark, Light, System), the dark and the light theme, language, background opacity and blur, interface scale, interface font |
| Mascot | See [Mascot and Kotilo Deck](Mascot-and-Kotilo-Deck) |
| Editor | Editor font family and size (8–32) |
| Terminal | Font family (default Geist Mono) and size, default shell, copy on select, multi-line paste warning, colour scheme and **Import from Windows Terminal…**, OSC 52 clipboard, bundled ConPTY, worktree branch prefix |
| Quick commands | Saved shell commands and agent prompts; see [Terminals](Terminals#quick-commands) |
| Files | Hidden patterns, respect `.gitignore`, copy the path after saving a clipboard image, docs check dots |
| Agents | Agent commands for **New agent**, agent notifications, summary when you're back, Kotilo Deck, [agent integrations](Agent-integrations), custom agents |
| About & diagnostics | Version, licence, links, **Check for updates**, **Check for updates on start**, open-source licences, **Collect diagnostics**, **Copy version info**, **Verbose logging**, **Open logs folder**, keep running in the tray |

## Background service settings (Save changes)

Notifications, Usage & costs, Projects, Tasks, Dictation and AI are kept by Kotilo's background service. They edit a draft: **Save changes** sends it and **Discard** drops it. A dot marks sections with unsaved changes; if the service rejects a value, the field and its section are marked.

## Themes

The mode is **Dark** (default), **Light** or **System** (follows Windows). Pick one theme for dark mode and one for light mode, so System switches between your two picks. There are 28 themes:

- **Dark:** Kotilo Dark (default), Catppuccin Mocha, Macchiato and Frappé, Tokyo Night, Storm and Moon, Rosé Pine and Rosé Pine Moon, Dracula, Nord, One Dark, Gruvbox Dark, Solarized Dark, GitHub Dark, Kanagawa Wave and Dragon, Everforest Dark.
- **Light:** Kotilo Light (default), Catppuccin Latte, Tokyo Night Day, Rosé Pine Dawn, One Light, Gruvbox Light, Solarized Light, GitHub Light, Kanagawa Lotus, Everforest Light.

A theme colours the whole app, the editor and, unless they have a scheme of their own, the terminals. Switching applies at once; **Toggle theme** in the command palette switches between dark and light.

<table>
  <tr>
    <td width="50%"><img src="images/theme-catppuccin-mocha.png" alt="The workspace in Catppuccin Mocha"></td>
    <td width="50%"><img src="images/theme-tokyo-night.png" alt="The workspace in Tokyo Night"></td>
  </tr>
  <tr>
    <td align="center">Catppuccin Mocha</td>
    <td align="center">Tokyo Night</td>
  </tr>
  <tr>
    <td width="50%"><img src="images/theme-catppuccin-latte.png" alt="The workspace in Catppuccin Latte"></td>
    <td width="50%"><img src="images/theme-opacity.png" alt="A translucent window: the desktop shows through the background"></td>
  </tr>
  <tr>
    <td align="center">Catppuccin Latte (light)</td>
    <td align="center">Background opacity below 100 %</td>
  </tr>
</table>

**Background opacity** (30–100 %) lets the desktop show through the window background and terminals while text stays solid, like Windows Terminal. **Blur the background** adds an acrylic blur (Windows only).

## Terminal colour schemes

Settings → Terminal → **Color scheme** gives terminals colours of their own: any theme, Campbell, or a scheme imported from Windows Terminal. **Import from Windows Terminal…** lists the schemes Windows Terminal knows (yours and its built-in ones); tick the ones you want. Their colours are copied into Kotilo; Windows Terminal's settings are only read. A change applies to open tabs at once.

![Import from Windows Terminal: tick the schemes to copy](images/terminal-scheme-import.png)

## Interface scale and fonts

- **Interface scale** (90–200 %) grows panels, menus and pages like Windows display scaling. The terminal and the editor keep their own font size. Also in the command palette: **Increase / Decrease / Reset interface scale**. Only the main window scales; the dictation overlay, the mascot and the assistant do not.
- **Interface font:** pick from **Installed fonts…** or type any installed font; empty uses the built-in font. On Windows the editor and terminal font fields offer the same list; on macOS and Linux they are free text.

## Language

English or Turkish. "Same as Windows" uses Turkish when Windows prefers it, English otherwise. The whole interface and the built-in help switch at once. Toasts use the notification language in Settings → Notifications.

## About & diagnostics

![About & diagnostics: version, links, updates, diagnostics and open-source licences](images/settings-about.png)

This section shows the version and build, the licence (Apache-2.0) and project links, and has the update check, **Collect diagnostics** and the searchable list of open-source licences. See [Troubleshooting](Troubleshooting) for what to do with a diagnostics zip.
