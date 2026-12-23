<p align="center">
  <img src="assets/halo-banner.webp" width="840" alt="Halo: your Mac's notch, put to work. The Halo cat icon above a MacBook notch showing an agent's status.">
</p>

<p align="center">
  Halo turns the notch into a Dynamic Island for your AI agents, clipboard, screenshots, music and Mac.
</p>

<p align="center">
  <a href="https://github.com/bishwamandal/halo/releases/latest"><strong>Download for Mac</strong></a>
  &nbsp;·&nbsp; macOS 14 or later &nbsp;·&nbsp; Apple silicon and Intel
</p>

<p align="center">
  <img src="assets/halo-tools.webp" width="480" alt="Animation: Clean Safely moves 710 MB to the Trash, then Lock Keyboard locks the keys while a cloth wipes the dust off, and holding esc unlocks them.">
  <br>
  <sub>New: the Tools tab. <a href="https://github.com/bishwamandal/halo/raw/main/assets/halo-tools.mp4">Download the video with sound</a></sub>
</p>

---

## Why Halo

The notch takes up the middle of your screen and does nothing. Halo makes it the place you glance at to see what your coding agents are doing, what you just copied, what's playing and how your Mac is holding up. It can also clean up old caches, and lock the keyboard while you wipe it.

Hover over the notch and the island opens. Move away and it tucks back in. It doesn't take focus from the app you're working in.

- **Built for people who work with AI agents.** See every Claude Code and Codex session, answer their questions and send them the next task, all from the notch.
- **Native and light.** A real macOS app written in Swift. It uses no CPU while idle and about 1–2% with the System page open.
- **Private by default.** Your clipboard, screenshots and sessions stay on your Mac. Halo has no account and no sign-up.

## What's inside

Hover over the notch, click it, or press **⌃⌥V**. With your pointer on the island, press a number key to jump to a tab: **1** is the first one.

### Sessions

<p align="center"><img src="assets/halo-sessions.webp" width="840" alt="The Sessions tab: one session needs you, one is working, and one is done with its latest reply open"></p>

Talk to your running agents without switching windows.

- Each running Claude Code and Codex session is a card with its latest reply, updated as the agent works.
- Type the next task and press Return. Halo types it into that session's own window (Terminal, iTerm, Ghostty, VS Code and others), or sends it in Claude Desktop or the Codex app.
- Type `/` anywhere in a message for skills (`$` in Codex), or at the start for commands.
- Paste a screenshot or image with ⌘V and it goes along with your message.
- See how many lines a session changed, and in which files.
- **Answer from the Notch:** when Claude Code asks for permission, asks a question or shows a plan, the notch opens with exactly what it's asking. Choose Yes, No or an answer, or type your own. Codex shell approvals work too, if you turn them on.

Sessions is off until you turn it on in Settings.

### Agents

<p align="center"><img src="assets/halo-agents.webp" width="840" alt="The Agents tab: four Claude Code accounts with session and weekly usage, and when each one runs out or resets"></p>

Live status and plan usage for **Claude Code**, **Codex** and **Antigravity**.

- Every session on your Mac, marked **Working**, **Needs you** or **Done**. Click one to jump to its terminal or app.
- Session and weekly limits for each account, with a pace mark that tells you when you'll run out before the reset ("Runs out ~35m").
- Alerts at 80% and 100%, and a banner with a soft sound when an agent finishes or needs you.
- Several Claude Code accounts at once (work and personal, for example), each with its own card.
- More providers: **GitHub Copilot**, **Cursor**, **Grok** and **Devin** appear by themselves when they're signed in on your Mac. You can add **MiniMax**, **Ollama**, **LM Studio**, **DeepSeek** and **OpenRouter** in Settings.

### Library

<p align="center"><img src="assets/halo-library.webp" width="840" alt="The Library tab: copied text and links as cards, with filters for screenshots, images, text and files"></p>

Everything you copy and every screenshot you take, in one grid, with filters for screenshots, images, text and files.

- Text, images, files, and every screenshot macOS saves (⇧⌘3, ⇧⌘4).
- Click a card to copy it again, or drag it into any app.
- Nothing appears twice. Images are matched by their pixels, so the same picture copied from another app isn't added again.
- **Copy New Screenshots:** every screenshot also lands on the clipboard, so ⌘V pastes it right away.
- **Temporary Screenshots:** keep screenshots off your Desktop and have them deleted after 1 hour, 12 hours, a day or a week. Pin the ones you want to keep.

### System

Your Mac at a glance: CPU, memory, temperature, network, battery and the apps using the most. It only measures while the page is open.

### Tools

<p align="center">
  <img src="assets/halo-cleaner.webp" width="410" alt="Cleaner: 710 MB is safe to clean, with a Clean Safely button">
  <img src="assets/halo-cleaning-mode.webp" width="410" alt="Cleaning Mode: the keyboard is locked, and holding esc unlocks it">
</p>

**Cleaner** shows how much is safe to clean: old caches, logs and developer leftovers.

- **Clean Safely** moves the safe items to the Trash in one click, so you can still put them back. The space comes back when you empty the Trash.
- **Review** lists everything by category, with each folder's location and size. Anything Halo isn't sure about starts unticked, for you to decide.

**Cleaning Mode** locks the keyboard, media keys included, so you can wipe it without typing. The screen goes black and your trackpad keeps working. Hold **esc** for 2 seconds or click **Unlock**. It also unlocks by itself after 10 minutes.

### Music

Apple Music, the Spotify app, and Spotify or YouTube Music in Chrome, Safari, Arc, Edge or Brave. Artwork, scrubbing, play, pause, skip and volume, with artwork and a live equalizer beside the camera while music plays. The Music tab appears when a track is loaded.

### And more

- **Window switcher:** an optional ⌘⇥ (or ⌥⇥) switcher with live window previews. macOS's own switcher comes back when Halo quits.
- **Notices from the notch:** volume, screenshots and agents finishing show beside the camera. Charging, low battery, usage limits and Halo updates grow out of the notch, then slide back in.
- **Every display:** each display gets its own island, and Macs without a notch get a small black tab at the top of the screen.

## Get started

1. **[Download the latest DMG](https://github.com/bishwamandal/halo/releases/latest)** and drag Halo into Applications.
2. Open Halo. Halo isn't notarized by Apple yet, so the first time macOS says it can't check it. Click **Done**, then open **System Settings → Privacy & Security** and click **Open Anyway**. You only do this once.
3. A short welcome window asks a few questions: whether Halo should handle ⌘⇥ and how screenshots should behave. Nothing changes until you choose.

Halo lives in the menu bar (the cat icon) and in the notch. It has no Dock icon.

## Updates

Halo checks for new versions every few minutes. When one is out, a banner drops from the notch. Click it and choose **Install and Relaunch**: Halo downloads the update, installs it only if it's signed exactly like your copy, and reopens. You can also choose **Check for Updates…** from the menu bar icon.

## Privacy

- Your library, settings and session messages stay on your Mac, in `~/Library/Application Support/Halo`.
- Password managers' hidden clipboard items are never saved.
- Cleaner only looks in a fixed list of places, such as caches, logs, developer builds, device backups and the Trash. It moves only what's marked safe or what you tick, and it always asks before emptying the Trash.
- Screenshots are referenced where you saved them, not copied.
- Claude Code usage comes from your own `claude` command. Halo doesn't ask you to sign in anywhere.
- Codex usage is read from the files Codex writes and from chatgpt.com, using the sign-in Codex already saved on your Mac. Halo only reads it and never changes or stores it.
- Antigravity, Ollama and LM Studio are only contacted on your Mac (`127.0.0.1`).
- Providers you add in Settings are contacted only after you add them, and API keys are kept in the macOS Keychain.
- The update check asks GitHub for the latest release and sends nothing about you.
- Every macOS setting Halo changes, such as where screenshots are saved or ⌘⇥, changes only with your consent and goes back when you turn the feature off.

## Permissions

All permissions are optional. Without one, the feature that needs it falls back gracefully, and you can grant them anytime in **Settings → Help**.

| Permission | What it's for | Without it |
|---|---|---|
| Screen Recording | Live previews in the window switcher | The switcher shows app icons |
| Accessibility | Bringing the exact window forward, typing your messages into sessions, and locking the keyboard | Switching brings the app forward; Sessions can't type for you; Cleaning Mode can't lock |
| Automation | Music and Spotify controls, finding music in browser tabs, selecting an agent's terminal tab | No music controls; the terminal app comes forward without changing tabs |

## Questions

**Does Halo slow my Mac down?**
No. It uses no CPU while idle. The animations beside the notch run in Core Animation, and the System page only measures while it's open.

**My Mac doesn't have a notch. Can I use Halo?**
Yes. Halo shows a small black tab at the top of the screen, and it works the same way.

**How do I remove Halo?**
If you turned on Sessions or Codex shell approvals, turn them off first in **Settings → Agents**, so Halo removes the hooks it added to Claude Code and Codex. Then choose **Quit Halo** from the menu bar icon and move Halo from Applications to the Trash.

**Something's wrong, or I have an idea.**
[Open an issue](https://github.com/bishwamandal/halo/issues). Please don't include API keys, tokens or other private details.

## License

Copyright © 2026 Bishwa Mandal. All rights reserved. Halo is distributed by its author from this page; copying, modifying or redistributing it needs permission.
