<div align="center">

<img src="docs/icon.png" width="110" alt="Stream Raffly">

# Stream Raffly

**Gewinnspiele aus dem Kick- und Twitch-Chat – mit Roulette, Glücksrad und OBS-Overlay**

[🇵🇱 Polski](README.md) · [🇬🇧 English](README.en.md) · **🇩🇪 Deutsch** · [🇷🇺 Русский](README.ru.md)

<a href="https://apps.microsoft.com/detail/9P90PWKKS9RR"><img src="https://get.microsoft.com/images/de%20dark.svg" width="220" alt="Im Microsoft Store herunterladen"></a>

[![Download](https://img.shields.io/github/v/release/CzeryGamer/stream-raffly?label=Download&style=for-the-badge&color=53fc18&labelColor=0b140a)](https://github.com/CzeryGamer/stream-raffly/releases/latest)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011-0b140a?style=for-the-badge)
[![Kick](https://img.shields.io/badge/kick.com-czerygamer-53fc18?style=for-the-badge&labelColor=0b140a)](https://kick.com/czerygamer)

<img src="docs/ruletka.png" width="860" alt="Stream Raffly Roulette">

</div>

## Was ist das?

**Stream Raffly** ist eine kostenlose Windows-App für Gewinnspiele im Stream. Zuschauer schreiben ein Stichwort in den Chat (z. B. `!giveaway`) und du ziehst mit einem Klick und einer auffälligen Animation den Gewinner – in der App und im Stream über OBS.

- 🔓 **Verlosungen ohne Anmeldung** – die App liest den öffentlichen Chat wie ein normaler Zuschauer. Kein Passwort nötig. Der Chat-Bot ist optional.
- 🟩 **Kick und Twitch** – Umschalter oben, jede Plattform hat eigene Teilnehmer.
- 🎰 **Roulette oder Glücksrad** – mit Sounds, einstellbarer Dauer und Geschwindigkeit.
- ♾️ **Keine Teilnehmergrenze** – im Roulette fährt jeder vorbei, auf dem Rad hat jeder sein Feld (bei Tausenden Teilnehmern werden die Felder einfach schmaler).
- 👥 **Bis zu 5 Gewinner gleichzeitig** – mehrere Roulettes drehen sich auf einmal.
- ♛ **Royal-Modus** – trifft es einen Moderator oder VIP, stoppt das Roulette auf einer goldenen ROYAL-Karte und dreht sich erneut.
- ⏱ **Zeit zum Melden** – der Gewinner muss sich im Chat melden; sonst ziehst du neu (oder automatisch).
- 🎥 **OBS-Overlay** – Roulette, Gewinner und Teilnehmerzähler im Stream, dazu ein Steuerpanel als OBS-Dock.
- ⌨️ **Globale Tastenkürzel**, die auch im Spiel funktionieren.
- 📜 **Gewinnerverlauf** mit ✓ / ✗ und Suche.
- 🔄 **Automatische Updates** – eine neue Version von GitHub wird mit einem Klick installiert.
- 🌍 **4 Sprachen:** Polski, English, Deutsch, Русский · Designs: Grün, Hell, Dunkel, Kick, Twitch.
- ⭐ **Eigenes Streamer-Theme** – ein Theme nur für dich (deine Fotos, Logo, Farben, Gewinner-Schriftzug), freigeschaltet mit einem einmaligen Schlüssel.
- 🤖 **Chat-Bot (Kick und Twitch)** – nach dem Verbinden deines Kanals kündigt er Teilnahme und Gewinner als **StreamRaffly** an, und im Tab **Widgets** findest du Chat-Befehle, Timer und Sounds für Kanalpunkte (auch in OBS).
- 💎 **Stream Raffly PRO** – bis zu 50 Sounds für Kanalpunkte, eine Preisverlosung und Glückskekse für Kanalpunkte sowie das Zuschauerrennen. [Mehr ↓](#pro)
- 🎲 **Fair:** der Gewinner wird vor der Animation mit einem sicheren Zufallsgenerator bestimmt.
- 🥠 **Glückskekse für Kanalpunkte (PRO)** – ein Zuschauer löst eine Belohnung ein, im Stream fliegt ein Glückskeks herein, bricht auf und ein Zettel mit einer zufälligen Weissagung kommt heraus, der am Ende verbrennt. [Mehr ↓](#gluckskekse)
- 🏎️ **Zuschauerrennen (PRO)** – Zuschauer steigen mit `!start` ein und bekommen ein Auto mit ihrem Namen, und der Chat feuert die Fahrer an, damit sie schneller fahren. [Mehr ↓](#race)
- 🎵 **Song Request (kostenlos)** – Zuschauer wünschen sich mit `!sr` YouTube-Songs, und in OBS fährt ein „Läuft gerade“-Fenster mit drehender Schallplatte (Equalizer in PRO) ein. [Mehr ↓](#song-request)
- 💚 **Unterstützen** – ein Banner mit einem 3D-Geschenk, mit dem du die App deinen Zuschauern zeigen kannst. Standardmäßig aus.
- 🚀 **Wird ständig weiterentwickelt** – regelmäßig kommen neue Funktionen dazu, Updates installieren sich von selbst.

## Download und Installation

### ✅ Empfohlen: Microsoft Store

**[Stream Raffly im Microsoft Store holen](https://apps.microsoft.com/detail/9P90PWKKS9RR)** – mit einem Klick installiert. Die App ist von Microsoft geprüft und signiert, daher erscheint **keine Windows-Warnung**, und Updates kommen automatisch über den Store.

### Oder: Installer von GitHub

1. Öffne das **[neueste Release](https://github.com/CzeryGamer/stream-raffly/releases/latest)** und lade **`Stream-Raffly-Setup-….exe`** herunter.
2. Starte die Datei. Windows zeigt evtl. *„Der Computer wurde durch Windows geschützt“* – der Installer hat keine kostenpflichtige Signatur. Klicke **Weitere Informationen → Trotzdem ausführen**.
3. Folge dem Installer. Eine Verknüpfung **Stream Raffly** erscheint auf dem Desktop und im Startmenü.

> **Updates:** ab Version 1.9.0 prüft die App GitHub selbst. Gibt es eine neue Version, erscheint ein Fenster mit den Änderungen – klicke **Herunterladen und installieren**. Teilnehmer, Verlauf und Einstellungen bleiben. (Ältere Versionen einmal manuell aktualisieren: 1.9.0 darüber installieren.)

## Das erste Gewinnspiel in 4 Schritten

1. **Plattform wählen** (Kick / Twitch), Kanalnamen eingeben (was nach `kick.com/` bzw. `twitch.tv/` steht) und **Verbinden** klicken.
2. **Stichwort festlegen**, z. B. `!giveaway` (oder „Jede Nachricht“), Anzahl der Gewinner und Optionen: Anmeldezeit, nur Abonnenten / nur Moderatoren, höhere Chancen für Abos, einmalige Gewinner.
3. **Teilnahme starten** – wer das Stichwort schreibt, kommt auf die Liste (nur einmal).
4. **Auslosen** (oder Leertaste) bzw. **⚡ Sofort** ohne Animation. Das Gewinnerfenster zeigt seine Chatnachrichten.

<div align="center">
<img src="docs/zwyciezcy.png" width="49%" alt="Gewinnerfenster"> <img src="docs/kolo.png" width="49%" alt="Glücksrad">
</div>

## In OBS einbinden

Im linken Bereich, Abschnitt **App & OBS**, findest du drei Adressen (Kopieren mit 📋):

| Adresse | So fügst du sie in OBS hinzu |
|---|---|
| **Overlay: Roulette + Gewinner** | *Quellen → + → Browser*, Adresse einfügen, Größe **1920 × 1080**. Transparenter Hintergrund – nur während der Ziehung sichtbar. |
| **Teilnehmerzähler** | Eigene „Browser“-Quelle, Größe **600 × 140**. |
| **OBS-Leiste** | Eigene „Browser“-Quelle **1920 × 1080** über dem Spiel: einfahrende Leiste mit Preis, Teilnahme-Status, Teilnehmerzahl und Gewinner. Du wählst, von wo sie einfährt (unten / oben / links / rechts), den Abstand zum Rand und wann sie erscheint (immer, alle X Minuten für Y Sekunden, während die Teilnahme offen ist, manuell). |
| **Steuerpanel** | *Docks → Benutzerdefinierte Browser-Docks* – Start, Ziehen, Neu ziehen, Schließen ohne OBS zu verlassen. |

> ⚠️ Die Adresse des Steuerpanels enthält einen geheimen Schlüssel – nicht im Stream zeigen.

<div align="center"><img src="docs/obs.png" width="760" alt="OBS-Overlay – mehrere Gewinner"></div>

## Tastenkürzel

Sie funktionieren in jedem Programm (auch im Spiel) und wenn die App im Infobereich versteckt ist:

| Kürzel | Aktion |
|---|---|
| `Ctrl+Alt+F5` | Anmeldung starten / schließen |
| `Ctrl+Alt+F6` | ziehen |
| `Ctrl+Alt+F7` | neu ziehen |
| `Ctrl+Alt+F8` | Gewinnerfenster schließen |
| `Ctrl+Alt+F9` | OBS-Leiste zeigen |

Ändern im Abschnitt **Tastenkürzel**: Kürzel anklicken und neue Tasten drücken.

## Royal-Modus und Kartenfarben

<img src="docs/royal.png" width="420" align="right" alt="Royal-Modus">

Kartenfarben: 🟥 Kanalinhaber · 🟨 Abonnent · 🟩 Moderator · 🩷 VIP · 🟦 Zuschauer.

**Royal-Modus** (Abschnitt *Animation & Sound*, nur Roulette): trifft es einen Moderator oder VIP, stoppt das Roulette auf einer goldenen **ROYAL**-Karte und dreht sich erneut – nur unter Mods und VIPs. Die Chancen ändern sich nicht – es ist ein Showeffekt.

<br clear="right">

<a id="pro"></a>
## Chat-Bot, Widgets und PRO (neu in 1.12)

### 1. Bot verbinden

<img src="docs/bot-en.png" width="260" align="right" alt="Chat-Bot">

1. Öffne den Tab **App** (⚙️) → Abschnitt **Chat-Bot** (Kick oder Twitch – je nach oben gewählter Plattform).
2. Klicke auf **Mit Kick verbinden** / **Mit Twitch verbinden** und melde dich auf der Kick-/Twitch-Seite an. Die App sieht dein Passwort nicht.
3. Mach den Bot zum Moderator – schreib `/mod StreamRaffly` in deinen Chat. Sonst kann ein eingeschränkter Chat (z. B. nur Follower) seine Nachrichten blockieren. Ist der Bot Moderator, zeigt die App ein grünes ✓.
4. Klicke auf **Test senden** – im Chat erscheint eine Nachricht von **StreamRaffly**.

Der Bot kündigt Start und Ende der Teilnahme sowie die Gewinner an. Der Schalter **Bot schreibt im Chat** schaltet alle seine Nachrichten ab (z. B. wenn du einen anderen Bot nutzt).

<br clear="right">

### 2. Sounds für Kanalpunkte

<div align="center"><img src="docs/dzwieki-en.png" width="860" alt="Sounds für Kanalpunkte"></div>

1. **Widgets** (🧩) → **Sounds** → **+ Sounds hinzufügen** und MP3/WAV/OGG-Dateien wählen.
2. Name der Belohnung und Preis in Punkten festlegen, dann **Belohnungen an Kick/Twitch senden** klicken. Die App erstellt die Belohnungen auf deinem Kanal.
3. Ein Zuschauer löst eine Belohnung ein – der Sound spielt in der App oder in OBS. Damit Zuschauer ihn immer hören, füge in OBS eine **Browser**-Quelle mit der Adresse `…/dzwieki` hinzu und aktiviere **Audio über OBS steuern**.

Kostenlos: 5 Sounds. PRO: bis zu 50.

### 3. Befehle und Timer

<div align="center"><img src="docs/komendy-en.png" width="860" alt="Chat-Befehle"></div>

- **Befehle:** Ein Zuschauer schreibt z. B. `!discord` und der Bot antwortet mit deinem Text. `{user}` setzt den Namen des Zuschauers ein. Abklingzeit und „nur Moderatoren“ sind einstellbar.
- **Timer:** Der Bot schreibt alle X Minuten eine Nachricht – aber nur, wenn im Chat mindestens Y Nachrichten kamen (kein Spam in einem leeren Chat).

<div align="center"><img src="docs/timery-en.png" width="860" alt="Timer"></div>

### 4. Preisverlosung für Kanalpunkte (PRO)

<div align="center"><img src="docs/losowanie-za-punkty-en.png" width="860" alt="Preisverlosung für Kanalpunkte"></div>

1. **Widgets** → **Punkte-Verlosung** → Titel der Belohnung, Preis und Drehzeit festlegen.
2. Gegenstände hinzufügen: Bild (Quadrat anklicken), Name, Chance in % und Farbe. Die Chancen müssen zusammen 100 % ergeben.
3. **▶ Verlosung testen** zeigt die Animation, danach **Belohnungen an Kick/Twitch senden**.
4. Füge in OBS eine **Browser**-Quelle mit der Adresse `…/skrzynka` (1920 × 1080) hinzu. Löst ein Zuschauer die Belohnung ein, dreht sich auf dem Stream eine Leiste mit Preisen und der Bot gratuliert im Chat. Gewinne landen im **Gewinnverlauf**, wo du abhakst, was du schon ausgegeben hast.

<div align="center"><img src="docs/obs-losowanie-en.png" width="860" alt="Verlosung in OBS"><br><img src="docs/obs-wynik-en.png" width="640" alt="Ergebnis in OBS"></div>

<a id="gluckskekse"></a>
### 5. Glückskekse für Kanalpunkte (PRO)

<div align="center"><img src="docs/wrozby-obs.png" width="860" alt="Glückskeks für Punkte in OBS"></div>

1. Öffne im linken Menü in der Gruppe **PRO** **Glückskekse für Punkte** → Titel der Belohnung, Preis und Anzeigedauer des Zettels einstellen.
2. Schreibe deine Weissagungen (50 sind schon fertig, maximal 50). Jede hat die gleiche Chance, und dieselbe kommt nie zweimal hintereinander.
3. Klicke **🥠 In OBS testen** und dann **Belohnungen an Kick senden**.
4. Füge in OBS eine **Browser**-Quelle mit der Glückskeks-Adresse hinzu (1920 × 1080). Löst ein Zuschauer die Belohnung ein, fliegt der Keks von rechts herein, wackelt, bricht auf und ein Zettel mit der Weissagung kommt heraus. Unter dem Keks steht der Name des Zuschauers, am Ende verbrennt der Zettel zusammen mit ihm. Sounds (Wusch, Knacken, Feuer) lassen sich ausschalten.

<a id="song-request"></a>
### 6. Song Request – Songs von Zuschauern (kostenlos)

<div align="center"><img src="docs/song-request-en.png" width="860" alt="Song Request"></div>

1. Verbinde den Chat (Kanalname oben → **Verbinden**). Der Bot ist optional – mit ihm bekommen Zuschauer Antworten im Chat.
2. Kopiere im Tab **Song Request** die Adresse, füge in OBS eine **Browser**-Quelle mit **800 × 240** hinzu und schiebe sie, wohin du willst.
3. Schalte die Songwünsche ein (Schritt 3 im Tab). Bis dahin macht der Befehl `!sr` nichts.

Ein Zuschauer schreibt `!sr YouTube-Link` und der Song kommt in die Warteschlange. Das Video läuft in der Ecke der App, die Lautstärke stellst du in Prozent ein.

- **Regeln:** wer wünschen darf, maximale Länge, Songs pro Person und Mindestanzahl an Aufrufen. Livestreams werden nicht angenommen.
- **Overlay:** drehende Schallplatte oder Equalizer (PRO), klein oder groß, Hintergrund von 0 bis 100 %.
- `!song` zeigt, was läuft, und Moderatoren springen mit `!skip` zum nächsten Song.

<div align="center"><img src="docs/song-disc-en.webp" width="49%" alt="Overlay in OBS"> <img src="docs/song-eq-en.webp" width="49%" alt="Overlay in OBS – equalizer"></div>

> ⚠️ Bekannte Musik im Stream kann eine Urheberrechtsmeldung (DMCA) bekommen. Entscheidung und Verantwortung liegen beim Streamer.

<a id="race"></a>
### 7. Zuschauerrennen (PRO)

<div align="center"><img src="docs/wyscig-en.webp" width="860" alt="Zuschauerrennen in OBS"></div>

1. Öffne in der Gruppe **PRO** das **Zuschauerrennen** und schreib, worum es geht. Stelle Einstiegszeit, Plätze (2–50) und Renndauer ein.
2. Füge in OBS eine **Browser**-Quelle (1280 × 520) mit der Adresse aus dem Tab hinzu. Ohne OBS siehst du das Rennen in der App, auch im Vollbild.
3. Klicke **🏁 Anmeldung öffnen**. Zuschauer schreiben `!start`. Sind alle Plätze voll, startet das Rennen von selbst.

- **Anfeuern:** `!gas Name` gibt dem Auto ein paar Sekunden Boost. Je mehr Leute anfeuern, desto stärker. Das Anfeuern einer Person zählt einmal alle 3 Sekunden, Spam bringt also nichts.
- **Fair:** Reihenfolge der Anmeldung und Autotyp spielen keine Rolle. Ein Boost erhöht die Chancen, garantiert aber keinen Sieg.
- Ohne PRO läuft im Tab eine Demo des Rennens.

### 8. Stream Raffly PRO

<img src="docs/pro-en.png" width="320" align="right" alt="Stream Raffly PRO">

| | Kostenlos | PRO |
|---|---|---|
| Verlosungen, OBS-Overlays, Hotkeys | ✅ | ✅ |
| Stream Deck | 🔜 bald verfügbar | 🔜 bald verfügbar |
| Bot, Befehle, Timer | ✅ | ✅ |
| Song Request von YouTube | ✅ | ✅ |
| Sounds für Kanalpunkte | 5 | bis zu 50 |
| Preisverlosung für Kanalpunkte | – | ✅ |
| Glückskekse für Kanalpunkte | – | ✅ |
| Zuschauerrennen | – | ✅ |
| Equalizer im Song-Request-Overlay | – | ✅ |

**PRO kostet 2,99 $ im Monat oder 24,99 $ im Jahr** (−30 %). Du kaufst es in der App mit **Alle PRO-Funktionen freischalten**. Die Zahlung läuft über Polar.sh.

- PRO gehört zum verbundenen Kanal und funktioniert auf jedem Computer, sobald du diesen Kanal verbindest.
- Es schaltet sich direkt nach der Zahlung von selbst ein.
- Kündigen kannst du jederzeit im Polar-Kundenportal (Link in der Bestätigungs-E-Mail).

> ℹ️ Auf Twitch gibt es Kanalpunkte-Belohnungen nur für Affiliate- oder Partner-Kanäle.

<br clear="right">

## Eigenes Streamer-Theme (mit Schlüssel)

<div align="center"><img src="docs/motyw-streamera.png" width="860" alt="Streamer-Theme"></div>

Du kannst ein Theme bekommen, das nur für dich gestaltet ist: deine Fotos im Hintergrund, dein Logo im Kopfbereich und in der Mitte des Glücksrads, deine Farben und ein eigener Schriftzug über dem Gewinner – in der App und im OBS-Overlay.

1. Du bekommst einen Schlüssel, z. B. `ABCD-EFGH-JKLM`.
2. Wähle in der Theme-Liste (oben rechts) **🔑 Theme-Schlüssel eingeben…**, gib den Schlüssel ein und klicke auf **Aktivieren**.
3. Das Theme wird sofort aktiv und bleibt dauerhaft bei dir als **⭐ Name** – du kannst zwischen ihm und den normalen Themes wechseln.

> 🔑 Jeder Schlüssel funktioniert **nur einmal** – nach der Nutzung macht ihn der Server ungültig, er funktioniert also auf keinem Computer erneut. Du willst ein eigenes Theme? Schreib an [kick.com/czerygamer](https://kick.com/czerygamer).

## Häufige Fragen

**Muss ich ein Passwort eingeben?** Nein. Verlosungen nutzen den öffentlichen Chat. Den Bot verbindest du über die Anmeldung auf der Kick-/Twitch-Seite – die App sieht dein Passwort nicht.

**Keine Verbindung zum Kanal.** Kanalnamen, gewählte Plattform und Internet prüfen.

**Das Overlay erscheint nicht in OBS.** Stream Raffly muss laufen (darf im Infobereich versteckt sein). Adresse und Größe 1920 × 1080 prüfen.

**Wo sind meine Daten?** Liste, Einstellungen und Verlauf werden auf deinem Computer gespeichert. Nichts wird weitergegeben – die App verbindet sich nur mit dem Kick-/Twitch-Chat und mit GitHub, um nach Updates zu suchen (und beim Eingeben eines Theme-Schlüssels mit dem Theme-Server, der den Schlüssel und deinen Kanalnamen erhält). Mit verbundenem Bot spricht die App auch mit dem Stream-Raffly-Server (Bot-Anmeldung, PRO-Status), und beim Kauf von PRO mit Polar.sh. Song Request nutzt YouTube: Videos laufen im offiziellen YouTube-Player, und die ID eines gewünschten Videos geht an den Stream-Raffly-Server, der Aufrufe und Länge bei YouTube prüft (ohne Zuschauernamen). Mit der Nutzung akzeptierst du die [YouTube-Nutzungsbedingungen](https://www.youtube.com/t/terms) und die [Google-Datenschutzerklärung](https://policies.google.com/privacy).

📄 Die vollständige PDF-Anleitung (Polnisch) liegt jedem [Release](https://github.com/CzeryGamer/stream-raffly/releases/latest) bei (`Instrukcja.pdf`).

## Gefällt dir Stream Raffly?

⭐ **Gib uns einen Stern** hier auf GitHub (Button *Star* oben) und [bewerte die App im Microsoft Store](https://apps.microsoft.com/detail/9P90PWKKS9RR) – so finden sie auch andere Streamer. Ideen, Fragen und Feedback gehören in die [Diskussionen](https://github.com/CzeryGamer/stream-raffly/discussions).

---

<div align="center">

Stream Raffly © 2026 **CzeryGamer** · [kick.com/czerygamer](https://kick.com/czerygamer) · [Nutzungsbedingungen (PL)](LICENSE.txt)

<sub>Kick und Twitch sind Marken ihrer jeweiligen Inhaber; die App steht in keiner Verbindung zu ihnen.</sub>

</div>
