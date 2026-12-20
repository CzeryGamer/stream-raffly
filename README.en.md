<div align="center">

<img src="docs/icon.png" width="110" alt="Stream Raffly">

# Stream Raffly

**Kick & Twitch chat giveaways – with a roulette, a prize wheel and an OBS overlay**

[🇵🇱 Polski](README.md) · **🇬🇧 English** · [🇩🇪 Deutsch](README.de.md) · [🇷🇺 Русский](README.ru.md)

<a href="https://apps.microsoft.com/detail/9P90PWKKS9RR"><img src="https://get.microsoft.com/images/en-us%20dark.svg" width="220" alt="Get it from Microsoft Store"></a>

[![Download](https://img.shields.io/github/v/release/CzeryGamer/stream-raffly?label=Download&style=for-the-badge&color=53fc18&labelColor=0b140a)](https://github.com/CzeryGamer/stream-raffly/releases/latest)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011-0b140a?style=for-the-badge)
[![Kick](https://img.shields.io/badge/kick.com-czerygamer-53fc18?style=for-the-badge&labelColor=0b140a)](https://kick.com/czerygamer)

<img src="docs/ruletka.png" width="860" alt="Stream Raffly roulette">

</div>

## What is it?

**Stream Raffly** is a free Windows app for giveaways on your stream. Viewers type a keyword in chat (e.g. `!giveaway`) and you pick a winner with one click and a flashy animation – in the app and on stream in OBS.

- 🔓 **Giveaways without login** – the app reads the public chat like a regular viewer. No password needed. The chat bot is optional.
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
- 🌍 **4 languages:** Polski, English, Deutsch, Русский · themes: Green, Light, Dark, Kick, Twitch.
- ⭐ **Your own streamer theme** – a theme made just for you (your photos, logo, colours, winner caption), unlocked with a one-time key.
- 🤖 **Chat bot (Kick and Twitch)** – once you connect your channel it announces entries and winners as **StreamRaffly**, and the **Widgets** tab gives you chat commands, timers and channel point sounds (also in OBS).
- 💎 **Stream Raffly PRO** – up to 50 channel point sounds, a prize draw and fortunes for channel points, and the viewer race. [More ↓](#pro)
- 🎲 **Fair:** the winner is chosen by a secure random generator before the animation starts.
- 🥠 **Fortunes for channel points (PRO)** – a viewer redeems a reward and a fortune cookie flies in on stream, cracks open and a slip with a random fortune pops out, then burns away. [More ↓](#fortunes)
- 🏎️ **Viewer race (PRO)** – viewers join with `!start` and get a car with their name on it, and chat cheers for the drivers to make them go faster. [More ↓](#race)
- 🎵 **Song request (free)** – viewers request YouTube songs with `!sr`, and a “Now playing” box with a spinning record (equalizer in PRO) slides in on OBS. [More ↓](#song-request)
- 💚 **Support us** – a banner with a 3D gift you can use to show the app to your viewers. Off by default.
- 🚀 **Constantly developed** – new features arrive regularly and updates install themselves.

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

<a id="pro"></a>
## Chat bot, Widgets and PRO (new in 1.12)

### 1. Connect the bot

<img src="docs/bot-en.png" width="260" align="right" alt="Chat bot">

1. Open the **App** tab (⚙️) → **Chat bot** section (Kick or Twitch – it follows the platform picked at the top).
2. Click **Connect to Kick** / **Connect to Twitch** and sign in on the Kick/Twitch page. The app never sees your password.
3. Make the bot a moderator – type `/mod StreamRaffly` in your chat. Without it, a restricted chat (e.g. followers-only) may block its messages. Once the bot is a moderator, the app shows a green ✓.
4. Click **Send test** – a message from **StreamRaffly** appears in chat.

The bot announces when entries open and close, and the winners. The **Bot posts in chat** switch turns all its messages off (e.g. if you prefer another bot).

<br clear="right">

### 2. Channel point sounds

<div align="center"><img src="docs/dzwieki-en.png" width="860" alt="Channel point sounds"></div>

1. **Widgets** (🧩) → **Sounds** → **+ Add sounds** and pick MP3/WAV/OGG files.
2. Set the reward name and the cost in points, then click **Send rewards to Kick/Twitch**. The app creates the rewards on your channel.
3. A viewer redeems a reward – the sound plays in the app or in OBS. To make sure viewers always hear it, add a **Browser** source in OBS with the `…/dzwieki` address and tick **Control audio via OBS**.

Free: 5 sounds. PRO: up to 50.

### 3. Commands and timers

<div align="center"><img src="docs/komendy-en.png" width="860" alt="Chat commands"></div>

- **Commands:** a viewer types e.g. `!discord` and the bot replies with your text. `{user}` inserts the viewer's name. You can set a cooldown and "moderators only".
- **Timers:** the bot posts a message every X minutes – but only if there were at least Y messages in chat (no spamming an empty chat).

<div align="center"><img src="docs/timery-en.png" width="860" alt="Timers"></div>

### 4. Channel point prize draw (PRO)

<div align="center"><img src="docs/losowanie-za-punkty-en.png" width="860" alt="Channel point prize draw"></div>

1. **Widgets** → **Point draws** → set the reward title, cost and spin time.
2. Add items: image (click the square), name, chance in % and colour. The chances must add up to 100%.
3. Click **▶ Test draw** to see the animation, then **Send rewards to Kick/Twitch**.
4. In OBS add a **Browser** source with the `…/skrzynka` address (1920 × 1080). When a viewer redeems the reward, a strip of prizes spins on stream and the bot congratulates them in chat. Wins go to the **Win history**, where you tick off what you've handed out.

<div align="center"><img src="docs/obs-losowanie-en.png" width="860" alt="Prize draw in OBS"><br><img src="docs/obs-wynik-en.png" width="640" alt="Prize draw result in OBS"></div>

<a id="fortunes"></a>
### 5. Fortunes for channel points (PRO)

<div align="center"><img src="docs/wrozby-obs.png" width="860" alt="Fortune for points in OBS"></div>

1. In the left menu, in the **PRO** group, open **Fortunes for points** → set the reward title, the price and how many seconds the slip stays on screen.
2. Write your fortunes (50 ready to use, up to 50 in total). Each has the same chance, and the same one never comes up twice in a row.
3. Click **🥠 Test in OBS**, then **Send rewards to Kick**.
4. In OBS add a **Browser** source with the fortune address (1920 × 1080). When a viewer redeems the reward, the cookie flies in from the right, shakes, cracks and a slip with the fortune pops out. The viewer's name shows under the cookie, and at the end the slip burns away together with it. Sounds (whoosh, crack, fire) can be turned off.

<a id="song-request"></a>
### 6. Song request – songs from your viewers (free)

<div align="center"><img src="docs/song-request-en.png" width="860" alt="Song request"></div>

1. Connect the chat (channel name at the top → **Connect**). The bot is optional – with it, viewers get replies in chat.
2. In the **Song request** tab click **Copy address**, then in OBS add a **Browser** source sized **800 × 240** and move it wherever you like.
3. Turn on song requests (step 3 in the tab). Until you do, the `!sr` command does nothing.

A viewer types `!sr YouTube link` and the song joins the queue. The video plays in the corner of the app and you set the volume in percent.

- **Rules:** who can request, longest song, songs per person and a minimum number of views. Live streams are not accepted.
- **Overlay:** spinning record or equalizer (PRO), small or large, background from 0 to 100%.
- `!song` shows what is playing, and moderators use `!skip` to go to the next song.

<div align="center"><img src="docs/song-disc-en.webp" width="49%" alt="Now playing overlay in OBS"> <img src="docs/song-eq-en.webp" width="49%" alt="Now playing overlay in OBS – equalizer"></div>

> ⚠️ Well-known music on stream may get a copyright claim (DMCA). The decision and responsibility are the streamer's.

<a id="race"></a>
### 7. Viewer race (PRO)

<div align="center"><img src="docs/wyscig-en.webp" width="860" alt="Viewer race in OBS"></div>

1. In the **PRO** group open **Viewer race** and type what they race for. Set the time to join, the number of spots (2–50) and the race length.
2. In OBS add a **Browser** source (1280 × 520) with the address from the tab. Without OBS you see the race in the app, also in full screen.
3. Click **🏁 Open sign-ups**. Viewers type `!start`, and when all spots are taken the race starts by itself.

- **Cheering:** `!gas name` gives the car a boost for a few seconds. The more people cheer, the stronger it is. One person's cheer counts once every 3 seconds, so spam does nothing.
- **Fair play:** the order of joining and the type of car make no difference. A boost raises the chances but does not guarantee a win.
- Without PRO the tab plays a demo of the race.

### 8. Stream Raffly PRO

<img src="docs/pro-en.png" width="320" align="right" alt="Stream Raffly PRO">

| | Free | PRO |
|---|---|---|
| Giveaways, OBS overlays, hotkeys | ✅ | ✅ |
| Stream Deck | 🔜 coming soon | 🔜 coming soon |
| Bot, commands, timers | ✅ | ✅ |
| YouTube song request | ✅ | ✅ |
| Channel point sounds | 5 | up to 50 |
| Channel point prize draw | – | ✅ |
| Fortunes for channel points | – | ✅ |
| Viewer race | – | ✅ |
| Equalizer in the song request overlay | – | ✅ |

**PRO costs $2.99 a month or $24.99 a year** (−30%). Buy it in the app with **Unlock all PRO features**. Payments are handled by Polar.sh.

- PRO is tied to the connected channel and works on any computer once you connect that channel.
- It turns on by itself right after payment.
- Cancel anytime in the Polar customer portal (link in the confirmation email).

> ℹ️ On Twitch, channel point rewards are only available to Affiliate or Partner channels.

<br clear="right">

## Your own streamer theme (with a key)

<div align="center"><img src="docs/motyw-streamera.png" width="860" alt="Streamer theme"></div>

You can get a theme designed just for you: your photos in the background, your logo in the header and in the middle of the wheel, your colours and your own caption above the winner – in the app and in the OBS overlay.

1. You get a key, e.g. `ABCD-EFGH-JKLM`.
2. In the theme list (top-right corner) choose **🔑 Enter theme key…**, type the key and click **Activate**.
3. The theme switches on right away and stays with you for good as **⭐ name** – you can switch between it and the regular themes.

> 🔑 Each key works **only once** – after use the server invalidates it, so it won't work again on any computer. Want your own theme? Write to [kick.com/czerygamer](https://kick.com/czerygamer).

## FAQ

**Do I need to enter a password?** No. Giveaways use the public chat. You connect the bot by signing in on the Kick/Twitch page – the app never sees your password.

**It won't connect to the channel.** Check the channel name, the selected platform and your internet.

**The overlay doesn't show up in OBS.** Stream Raffly has to be running (it can be hidden in the tray). Check the address and the 1920 × 1080 size.

**Where is my data?** The list, settings and history are saved on your computer. Nothing is sent anywhere – the app only connects to the Kick/Twitch chat and to GitHub to check for updates (and, when you enter a theme key, to the theme server, which receives the key and your channel name). With the bot connected, the app also talks to the Stream Raffly server (bot sign-in, PRO status), and when you buy PRO – to Polar.sh. Song request uses YouTube: videos play in the official YouTube player, and the ID of a requested video is sent to the Stream Raffly server, which checks its view count and length on YouTube (no viewer names). By using this feature you accept the [YouTube Terms](https://www.youtube.com/t/terms) and the [Google Privacy Policy](https://policies.google.com/privacy).

📄 The full PDF manual (Polish) is in every [release](https://github.com/CzeryGamer/stream-raffly/releases/latest) (`Instrukcja.pdf`).

## Enjoying Stream Raffly?

⭐ **Leave a star** here on GitHub (the *Star* button at the top) and [rate the app in the Microsoft Store](https://apps.microsoft.com/detail/9P90PWKKS9RR) – it helps other streamers find it. Share ideas, questions and feedback in [Discussions](https://github.com/CzeryGamer/stream-raffly/discussions).

---

<div align="center">

Stream Raffly © 2026 **CzeryGamer** · [kick.com/czerygamer](https://kick.com/czerygamer) · [terms of use (PL)](LICENSE.txt)

<sub>Kick and Twitch are trademarks of their respective owners; this app is not affiliated with them.</sub>

</div>
