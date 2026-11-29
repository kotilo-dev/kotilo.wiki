Kotilo is published on [GitHub Releases](https://github.com/kotilo-dev/kotilo/releases). Pick the file for your system below. All builds are betas and are not code-signed yet (see [Signing](#signing)).

## Windows

1. Download `Kotilo_<version>_x64-setup.exe` (or `_arm64-setup.exe` for ARM machines).
2. Run it. The installer is per-user: it installs into `%LOCALAPPDATA%\kotilo`, creates Start Menu and desktop shortcuts and needs **no administrator rights**.
3. Start Kotilo and continue with [Getting started](Getting-started).

**Requirements:** Windows 11 (x64 or ARM64) and the Microsoft Edge WebView2 Runtime. Most Windows 11 machines already have WebView2; if it is missing, the installer downloads it from Microsoft.

**SmartScreen and Smart App Control.** Because the installer is not signed, SmartScreen may show "Windows protected your PC" / "Unknown publisher". Choose **More info → Run anyway** if you trust the download. Smart App Control blocks unsigned apps completely; with it turned on you need a signed release or a build from source.

## Linux (x64)

Download one package:

| Distribution | Command |
|---|---|
| Debian, Ubuntu | `sudo apt install ./Kotilo_<version>_amd64.deb` |
| Fedora, openSUSE | `sudo dnf install ./Kotilo-<version>-1.x86_64.rpm` |
| Any distribution | `chmod +x Kotilo_<version>_amd64.AppImage`, then run it |

You need a desktop with WebKitGTK 4.1 (Ubuntu 22.04, Debian 12, Fedora 38 or later); the `.deb` and `.rpm` pull it in. Terminals use your login shell (`$SHELL`), then zsh, bash, fish or pwsh. The tray icon needs AppIndicator support (on GNOME, the AppIndicator extension).

**Not on Linux yet:** dictation, the mascot, global hotkeys, the taskbar badge, the "while you were away" summary and saving API keys for OpenAI-compatible AI providers (the installed agent CLI works as an AI provider).

## macOS (beta)

macOS 14 Sonoma or later. Download `Kotilo_<version>_aarch64.dmg` (Apple Silicon) or `Kotilo_<version>_x64.dmg` (Intel), open it and drag Kotilo to Applications. Shortcuts use ⌘ where Windows uses Ctrl; inside a terminal ⌘C/⌘V copy and paste while Ctrl+C and Ctrl+V go to the shell.

**First launch.** The beta is not signed with an Apple Developer ID, so macOS blocks the first start ("Apple could not verify 'Kotilo' is free of malware…"). Since macOS 15, Control-click → Open no longer skips this. Instead:

1. Double-click Kotilo in Applications and click **Done** in the warning.
2. Open **System Settings → Privacy & Security** and scroll down to **Security**.
3. Next to the message about Kotilo, click **Open Anyway** (shown for about an hour after the blocked start), enter your password, then click **Open**.

If macOS says the app is damaged, run `xattr -dr com.apple.quarantine /Applications/Kotilo.app`.

**Not on macOS yet:** dictation, the mascot, global hotkeys, the Dock badge, the "while you were away" summary and saving API keys for OpenAI-compatible AI providers.

## Updates

Kotilo checks GitHub Releases a few seconds after it starts. When a new version exists, a prompt shows what is new with **Install and restart** and **Later**.

![Update prompt with release notes, Later and Install and restart](images/update-prompt.png)

- **Settings → About & diagnostics → Check for updates** checks by hand.
- **Check for updates on start** turns the automatic check off.
- Installing over an existing version keeps all your data: workspaces, settings, terminal layout and usage history live outside the program folder (see [Privacy and data](Privacy-and-data)).

## Uninstalling

1. **First remove the agent integrations**: open **Settings → Agents** and click **Uninstall** on each agent card. The uninstaller does not edit your agents' settings files.
2. Run the uninstaller from the Start Menu or from Windows Settings → Apps.

The uninstaller removes the app, its shortcuts and its registry entry. Your data folders stay; delete them yourself for a completely clean removal (paths in [Privacy and data](Privacy-and-data)). If you skipped step 1, the hook helper left in `%LOCALAPPDATA%\kotilo\hub\bin` keeps your agents' hooks from failing: it always exits silently.

## Signing

Kotilo has applied for free code signing from the [SignPath Foundation](https://signpath.org/). Until the application is accepted, every release (up to and including 0.11.1) is unsigned, and the Linux packages are not signed either. Release binaries are built only by GitHub Actions from the public repository. Details: [Code signing policy](https://github.com/kotilo-dev/kotilo#code-signing-policy).

## Building from source

See [Build from source](https://github.com/kotilo-dev/kotilo#build-from-source) in the README and [CONTRIBUTING.md](https://github.com/kotilo-dev/kotilo/blob/main/CONTRIBUTING.md).
