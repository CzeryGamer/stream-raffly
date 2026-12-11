<div align="center">

<img src="docs/icon.png" width="110" alt="Stream Raffly">

# Stream Raffly

**Gewinnspiele aus dem Kick- und Twitch-Chat – mit Roulette, Glücksrad und OBS-Overlay**

[🇵🇱 Polski](README.md) · [🇬🇧 English](README.en.md) · **🇩🇪 Deutsch** · [🇷🇺 Русский](README.ru.md) · [🇹🇷 Türkçe](README.tr.md)

<a href="https://apps.microsoft.com/detail/9P90PWKKS9RR"><img src="https://get.microsoft.com/images/de%20dark.svg" width="220" alt="Im Microsoft Store herunterladen"></a>

[![Download](https://img.shields.io/github/v/release/CzeryGamer/stream-raffly?label=Download&style=for-the-badge&color=53fc18&labelColor=0b140a)](https://github.com/CzeryGamer/stream-raffly/releases/latest)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011-0b140a?style=for-the-badge)
[![Kick](https://img.shields.io/badge/kick.com-czerygamer-53fc18?style=for-the-badge&labelColor=0b140a)](https://kick.com/czerygamer)

<img src="docs/ruletka.png" width="860" alt="Stream Raffly Roulette">

</div>

## Was ist das?

**Stream Raffly** ist eine kostenlose Windows-App für Gewinnspiele im Stream. Zuschauer schreiben ein Stichwort in den Chat (z. B. `!giveaway`) und du ziehst mit einem Klick und einer auffälligen Animation den Gewinner – in der App und im Stream über OBS.

- 🔓 **Ohne Anmeldung** – die App liest den öffentlichen Chat wie ein normaler Zuschauer und schreibt nichts hinein. Kein Passwort nötig.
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
- 🌍 **5 Sprachen:** Polski, English, Deutsch, Русский, Türkçe · Designs: Grün, Hell, Dunkel, Kick, Twitch.
- ⭐ **Eigenes Streamer-Theme** – ein Theme nur für dich (deine Fotos, Logo, Farben, Gewinner-Schriftzug), freigeschaltet mit einem einmaligen Schlüssel.
- 🎲 **Fair:** der Gewinner wird vor der Animation mit einem sicheren Zufallsgenerator bestimmt.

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

## Eigenes Streamer-Theme (mit Schlüssel)

<div align="center"><img src="docs/motyw-streamera.png" width="860" alt="Streamer-Theme"></div>

Du kannst ein Theme bekommen, das nur für dich gestaltet ist: deine Fotos im Hintergrund, dein Logo im Kopfbereich und in der Mitte des Glücksrads, deine Farben und ein eigener Schriftzug über dem Gewinner – in der App und im OBS-Overlay.

1. Du bekommst einen Schlüssel, z. B. `ABCD-EFGH-JKLM`.
2. Wähle in der Theme-Liste (oben rechts) **🔑 Theme-Schlüssel eingeben…**, gib den Schlüssel ein und klicke auf **Aktivieren**.
3. Das Theme wird sofort aktiv und bleibt dauerhaft bei dir als **⭐ Name** – du kannst zwischen ihm und den normalen Themes wechseln.

> 🔑 Jeder Schlüssel funktioniert **nur einmal** – nach der Nutzung macht ihn der Server ungültig, er funktioniert also auf keinem Computer erneut. Du willst ein eigenes Theme? Schreib an [kick.com/czerygamer](https://kick.com/czerygamer).

## Häufige Fragen

**Muss ich ein Passwort eingeben?** Nein. Die App liest nur den öffentlichen Chat.

**Keine Verbindung zum Kanal.** Kanalnamen, gewählte Plattform und Internet prüfen.

**Das Overlay erscheint nicht in OBS.** Stream Raffly muss laufen (darf im Infobereich versteckt sein). Adresse und Größe 1920 × 1080 prüfen.

**Wo sind meine Daten?** Liste, Einstellungen und Verlauf werden auf deinem Computer gespeichert. Nichts wird weitergegeben – die App verbindet sich nur mit dem Kick-/Twitch-Chat und mit GitHub, um nach Updates zu suchen (und beim Eingeben eines Theme-Schlüssels mit dem Theme-Server, der den Schlüssel und deinen Kanalnamen erhält).

📄 Die vollständige PDF-Anleitung (Polnisch) liegt jedem [Release](https://github.com/CzeryGamer/stream-raffly/releases/latest) bei (`Instrukcja.pdf`).

---

<div align="center">

Stream Raffly © 2026 **CzeryGamer** · [kick.com/czerygamer](https://kick.com/czerygamer) · [Nutzungsbedingungen (PL)](LICENSE.txt)

<sub>Kick und Twitch sind Marken ihrer jeweiligen Inhaber; die App steht in keiner Verbindung zu ihnen.</sub>

</div>
