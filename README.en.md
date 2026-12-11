<div align="center">

<img src="docs/icon.png" width="110" alt="Stream Raffly">

# Stream Raffly

**Kick & Twitch chat giveaways – with a roulette, a prize wheel and an OBS overlay**

[🇵🇱 Polski](README.md) · **🇬🇧 English** · [🇩🇪 Deutsch](README.de.md) · [🇷🇺 Русский](README.ru.md) · [🇹🇷 Türkçe](README.tr.md)

<a href="https://apps.microsoft.com/detail/9P90PWKKS9RR"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="220" alt="Get it from Microsoft Store"></a>

[![Download](https://img.shields.io/github/v/release/CzeryGamer/stream-raffly?label=Download&style=for-the-badge&color=53fc18&labelColor=0b140a)](https://github.com/CzeryGamer/stream-raffly/releases/latest)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011-0b140a?style=for-the-badge)
[![Kick](https://img.shields.io/badge/kick.com-czerygamer-53fc18?style=for-the-badge&labelColor=0b140a)](https://kick.com/czerygamer)

<img src="docs/ruletka.png" width="860" alt="Stream Raffly roulette">

</div>

## What is it?

**Stream Raffly** is a free Windows app for giveaways on your stream. Viewers type a keyword in chat (e.g. `!giveaway`) and you pick a winner with one click and a flashy animation – in the app and on stream in OBS.

- 🔓 **No login** – the app reads the public chat like a regular viewer and never writes in it. No password needed.
- 🟩 **Kick and Twitch** – switch at the top, each platform has its own entrants.
- 🎰 **Roulette or prize wheel** – with sounds, adjustable duration and speed.
- ♾️ **No entrant limit** – everyone rolls past on the roulette, everyone gets a slice of the wheel (with thousands of people the slices just get thinner).
- 👥 **Up to 5 winners at once** – several roulettes spin at the same time.
- ♛ **Royal mode** – when a moderator or VIP comes up, the roulette stops on a golden ROYAL card and spins again.
- ⏱ **Time to claim** – the winner has to speak up in chat; if they don't, draw again (or let it happen automatically).
- 🎥 **OBS overlay** – roulette, winner and entry counter on stream, plus a control panel as an OBS dock.
- ⌨️ **Global hotkeys** that work even in-game.
- 📜 **Winner history** with ✓ / ✗ and search.
- 🔄 **Automatic updates** – a new version from GitHub installs with one click.
- 🌍 **5 languages:** Polski, English, Deutsch, Русский, Türkçe · themes: Green, Light, Dark, Kick, Twitch.
- ⭐ **Your own streamer theme** – a theme made just for you (your photos, logo, colours, winner caption), unlocked with a one-time key.
- 🎲 **Fair:** the winner is chosen by a secure random generator before the animation starts.

## Download and install

### ✅ Recommended: Microsoft Store

**[Get Stream Raffly from the Microsoft Store](https://apps.microsoft.com/detail/9P90PWKKS9RR)** – click **Get** and you're done. The app is verified and signed by Microsoft, so **there is no Windows warning**, and updates install automatically through the Store.

### Or: installer from GitHub

1. Open the **[latest release](https://github.com/CzeryGamer/stream-raffly/releases/latest)** and download **`Stream-Raffly-Setup-….exe`**.
2. Run it. Windows may show *“Windows protected your PC”* – the installer has no paid code signature. Click **More info → Run anyway**.
3. Go through the installer. A **Stream Raffly** shortcut appears on the desktop and in the Start menu.

> **Updates:** since version 1.9.0 the app checks GitHub by itself. When a new version is out, a window with the changes pops up – click **Download and install**. Entrants, history and settings stay. (Older versions: update once manually by installing 1.9.0 over them.)

## Your first giveaway in 4 steps

1. **Pick the platform** (Kick / Twitch), type the channel name (what comes after `kick.com/` or `twitch.tv/`) and click **Connect**.
2. **Set the keyword**, e.g. `!giveaway` (or “Any message”), the number of winners and options: entry time, subscribers only / moderators only, better odds for subs, unique winners.
3. Click **Open entries** – everyone who types the keyword in chat is added (only once).
4. Click **Draw** (or Space) or **⚡ Instant** without animation. The winner window shows their chat messages.

<div align="center">
<img src="docs/zwyciezcy.png" width="49%" alt="Winners window"> <img src="docs/kolo.png" width="49%" alt="Prize wheel">
</div>

## Adding it to OBS

In the left panel, section **App & OBS**, there are three addresses (copy them with 📋):

| Address | How to add it in OBS |
|---|---|
| **Overlay: roulette + winner** | *Sources → + → Browser*, paste the address, size **1920 × 1080**. Transparent background – visible only during a draw. |
| **Entry counter** | A separate “Browser” source, size **600 × 140**. |
| **OBS bar** | A separate “Browser” source **1920 × 1080** above your game: a slide-in bar with the prize, entry status, participant count and the winner. You choose where it slides in from (bottom / top / left / right), the distance from the edge and when it shows (always, every X minutes for Y seconds, while entries are open, manually). |
| **Control panel** | *Docks → Custom Browser Docks* – Start, Draw, Redraw, Close without leaving OBS. |

> ⚠️ The control panel address contains a secret key – don't show it on stream.

<div align="center"><img src="docs/obs.png" width="760" alt="OBS overlay – several winners"></div>

## Keyboard shortcuts

They work in any program (also in-game) and while the app is hidden in the tray:

| Hotkey | Action |
|---|---|
| `Ctrl+Alt+F5` | start / close entries |
| `Ctrl+Alt+F6` | draw |
| `Ctrl+Alt+F7` | draw again |
| `Ctrl+Alt+F8` | close the winner window |
| `Ctrl+Alt+F9` | show the OBS bar |

Change them in the **Keyboard shortcuts** section: click a hotkey and press the new keys.

## Royal mode and card colours

<img src="docs/royal.png" width="420" align="right" alt="Royal mode">

Card colours: 🟥 channel owner · 🟨 subscriber · 🟩 moderator · 🩷 VIP · 🟦 viewer.

**Royal mode** (*Animation & sound* section, roulette only): when a moderator or VIP comes up, the roulette stops on a golden **ROYAL** card and spins again – among mods and VIPs only. The odds don't change – it's a show effect.

<br clear="right">

## Your own streamer theme (with a key)

<div align="center"><img src="docs/motyw-streamera.png" width="860" alt="Streamer theme"></div>

You can get a theme designed just for you: your photos in the background, your logo in the header and in the middle of the wheel, your colours and your own caption above the winner – in the app and in the OBS overlay.

1. You get a key, e.g. `ABCD-EFGH-JKLM`.
2. In the theme list (top-right corner) choose **🔑 Enter theme key…**, type the key and click **Activate**.
3. The theme switches on right away and stays with you for good as **⭐ name** – you can switch between it and the regular themes.

> 🔑 Each key works **only once** – after use the server invalidates it, so it won't work again on any computer. Want your own theme? Write to [kick.com/czerygamer](https://kick.com/czerygamer).

## FAQ

**Do I need to enter a password?** No. The app only reads the public chat.

**It won't connect to the channel.** Check the channel name, the selected platform and your internet.

**The overlay doesn't show up in OBS.** Stream Raffly has to be running (it can be hidden in the tray). Check the address and the 1920 × 1080 size.

**Where is my data?** The list, settings and history are saved on your computer. Nothing is sent anywhere – the app only connects to the Kick/Twitch chat and to GitHub to check for updates (and, when you enter a theme key, to the theme server, which receives the key and your channel name).

📄 The full PDF manual (Polish) is in every [release](https://github.com/CzeryGamer/stream-raffly/releases/latest) (`Instrukcja.pdf`).

---

<div align="center">

Stream Raffly © 2026 **CzeryGamer** · [kick.com/czerygamer](https://kick.com/czerygamer) · [terms of use (PL)](LICENSE.txt)

<sub>Kick and Twitch are trademarks of their respective owners; this app is not affiliated with them.</sub>

</div>
