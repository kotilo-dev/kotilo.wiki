Two optional ways to see your agents without opening the app: a robot snail on the taskbar, and Kotilo Deck on a second screen.

## The mascot

Kotilo's robot snail can sit on your desktop and show the combined state of all agents, including sessions started outside Kotilo. It is off by default: turn it on in **Settings → Mascot** ("Show the robot snail on the desktop"), or with **Turn on** in the one-time suggestion when an agent first starts working. Windows only for now.

![The snail in each state, in light and dark](images/mascot-states.png)

| Snail | Meaning |
|---|---|
| Red core with a pulsing halo and "!" | An agent waits for your permission |
| Red core and "!" (no halo) | An agent stopped with an error |
| Red core and "?" | An agent waits for your answer |
| Amber, with sweat drops | Agents are working and the current 5-hour block is projected to cross your usage threshold |
| Amber, walking | Agents are working |
| Blue, a short hop | An agent finished a longer turn (only with "Celebrate finished work") |
| Blue, standing calmly | Finished work you haven't looked at yet |
| Dimmed, "Zz" | Nothing is running, or Do not disturb / quiet hours are on |

- **Click** the snail to bring Kotilo up. With a permission, an answer or an error waiting, it opens the agent that has waited longest; while sweating it opens Usage; while calm blue it opens the oldest unseen finished work.
- **Right-click** for **Hide for 1 hour**, **Turn off mascot**, **Mascot settings…** and, while the assistant is on, **Open assistant**.
- **Drag** it along the taskbar to move it; the place is remembered.

![Settings, Mascot: size, placement and Celebrate finished work](images/settings-mascot.png)

Settings: **Size** (Small, Medium, Large), **Placement** ("Walk along the taskbar" or "Sit in the corner") and **Celebrate finished work**. The snail walks only while agents work and uses no CPU otherwise. It stays on the primary monitor, hides during full-screen apps, games and presentations, and doesn't walk when Windows animation effects are off.

## Kotilo Deck

[Kotilo Deck](https://github.com/kotilo-dev/kotilo-deck) is a separate second-screen dashboard app. When it runs on the same computer, Kotilo connects to it by itself, with nothing to set up.

- The deck's **Agent Status** widget shows your agents, the permission requests waiting for you and today's tokens and cost.
- You can **approve or deny from the deck**. A deck decision takes exactly the same path as the permission card: it sends the agent's own "allow once" or "deny" key to that terminal, and the card shows the result. Requests the card can only answer in the terminal show on the deck as waiting, without buttons.
- **Pomodoro:** while a deck timer runs, Kotilo's status bar shows its phase and countdown.
- **Open Kotilo desktop** on the deck brings this window to the front (`kotilo://open`).

![A permission approved from Kotilo Deck: the note under the terminal confirms the key that was sent](images/deck-approved.png)

**Privacy.** The connection stays on this computer (`127.0.0.1`). Both apps prove they know the key in `~/.kotilo/companion.token` without sending it, so no other program can pose as the deck. Kotilo needs Kotilo Deck 1.0.1 or later.

**Settings → Agents → Connect to Kotilo Deck** (on by default) turns it off and shows the connection state. Without the deck nothing changes and nothing is reported as an error.

![Connect to Kotilo Deck, connected to version 1.0.1](images/settings-deck.png)
