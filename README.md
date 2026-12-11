<div align="center">

<img src="docs/icon.png" width="110" alt="Stream Raffly">

# Stream Raffly

**Losowania z czatu Kick i Twitch – z ruletką, kołem fortuny i nakładką OBS**

**🇵🇱 Polski** · [🇬🇧 English](README.en.md) · [🇩🇪 Deutsch](README.de.md) · [🇷🇺 Русский](README.ru.md) · [🇹🇷 Türkçe](README.tr.md)

<a href="https://apps.microsoft.com/detail/9P90PWKKS9RR"><img src="https://get.microsoft.com/images/pl%20dark.svg" width="220" alt="Pobierz z Microsoft Store"></a>

[![Pobierz](https://img.shields.io/github/v/release/CzeryGamer/stream-raffly?label=Pobierz&style=for-the-badge&color=53fc18&labelColor=0b140a)](https://github.com/CzeryGamer/stream-raffly/releases/latest)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011-0b140a?style=for-the-badge)
[![Kick](https://img.shields.io/badge/kick.com-czerygamer-53fc18?style=for-the-badge&labelColor=0b140a)](https://kick.com/czerygamer)

<img src="docs/ruletka.png" width="860" alt="Ruletka w Stream Raffly">

</div>

## Co to jest?

**Stream Raffly** to darmowa aplikacja na Windows do giveawayów na streamie. Widzowie wpisują na czacie słowo (np. `!giveaway`), a Ty jednym kliknięciem losujesz zwycięzcę z efektowną animacją – w aplikacji i na streamie w OBS.

- 🔓 **Bez logowania** – aplikacja czyta publiczny czat jak zwykły widz i nic na nim nie pisze. Nie podajesz żadnego hasła.
- 🟩 **Kick i Twitch** – przełącznik u góry, każda platforma ma swoich uczestników.
- 🎰 **Ruletka albo koło fortuny** – z dźwiękami, regulowanym czasem i prędkością.
- ♾️ **Bez limitu uczestników** – przez ruletkę przejeżdża każdy, na kole każdy ma swój pasek (przy tysiącach osób paski się zwężają).
- 👥 **Do 5 zwycięzców naraz** – kilka ruletek kręci się jednocześnie.
- ♛ **Tryb Royal** – gdy wypadnie moderator albo VIP, ruletka staje na złotej karcie ROYAL i kręci się drugi raz.
- ⏱ **Czas na zgłoszenie** – zwycięzca musi odezwać się na czacie; jeśli nie zdąży, losujesz ponownie (albo robi to automat).
- 🎥 **Nakładka OBS** – ruletka, zwycięzca i licznik zapisów na streamie, plus panel sterowania jako dok OBS.
- ⌨️ **Skróty klawiszowe** działające także w grze.
- 📜 **Historia zwycięzców** z ✓ / ✗ i wyszukiwarką.
- 🔄 **Automatyczne aktualizacje** – nowa wersja z GitHuba instaluje się jednym kliknięciem.
- 🌍 **5 języków:** polski, English, Deutsch, Русский, Türkçe · motywy: Zielony, Jasny, Ciemny, Kick, Twitch.
- ⭐ **Własny motyw streamera** – motyw zrobiony specjalnie dla Ciebie (Twoje zdjęcia, logo, kolory, napis dla zwycięzcy), aktywowany jednorazowym kluczem.
- 🎲 **Uczciwie:** zwycięzca jest wybierany bezpiecznym generatorem losowym jeszcze przed animacją.

## Pobieranie i instalacja

### ✅ Polecane: Microsoft Store

**[Pobierz Stream Raffly z Microsoft Store](https://apps.microsoft.com/detail/9P90PWKKS9RR)** – kliknij **Pobierz** i gotowe. Aplikacja jest sprawdzona i podpisana przez Microsoft, więc **nie pojawi się żadne ostrzeżenie Windows**, a aktualizacje instalują się same przez Store.

### Albo: instalator z GitHuba

1. Wejdź w **[najnowsze wydanie](https://github.com/CzeryGamer/stream-raffly/releases/latest)** i pobierz plik **`Stream-Raffly-Setup-….exe`**.
2. Uruchom go. Windows może pokazać okno *„System Windows ochronił komputer”* – instalator nie ma płatnego podpisu cyfrowego. Kliknij **Więcej informacji → Uruchom mimo to**.
3. Przejdź przez instalator. Skrót **Stream Raffly** pojawi się na pulpicie i w menu Start.

> **Aktualizacje:** od wersji 1.9.0 aplikacja sama sprawdza GitHuba. Gdy pojawi się nowa wersja, wyskoczy okienko z opisem zmian – kliknij **Pobierz i zainstaluj**. Uczestnicy, historia i ustawienia zostają. (Starsze wersje zaktualizuj raz ręcznie, instalując 1.9.0 na starą.)

## Pierwsze losowanie w 4 krokach

1. **Wybierz platformę** (Kick / Twitch), wpisz nazwę kanału (to, co jest po `kick.com/` lub `twitch.tv/`) i kliknij **Połącz**.
2. **Ustaw słowo kluczowe**, np. `!giveaway` (albo „Każda wiadomość”), liczbę zwycięzców i opcje: czas zapisów, tylko subskrybenci / tylko moderatorzy, większe szanse subskrybentów, unikalni zwycięzcy.
3. Kliknij **Start zapisów** – każdy, kto napisze słowo na czacie, trafia na listę (tylko raz).
4. Kliknij **Losuj** (albo spacja) lub **⚡ Od razu** bez animacji. Pojawi się okno zwycięzcy z jego wiadomościami z czatu.

<div align="center">
<img src="docs/zwyciezcy.png" width="49%" alt="Okno zwycięzców"> <img src="docs/kolo.png" width="49%" alt="Koło fortuny">
</div>

## Podłączenie do OBS

W lewym panelu, w sekcji **Aplikacja i OBS**, są trzy adresy (kopiujesz je przyciskiem 📋):

| Adres | Jak dodać w OBS |
|---|---|
| **Nakładka: ruletka + zwycięzca** | *Źródła → + → Przeglądarka*, wklej adres, rozmiar **1920 × 1080**. Tło jest przezroczyste – widać ją tylko w czasie losowania. |
| **Licznik zapisów** | Osobne źródło „Przeglądarka”, rozmiar **600 × 140**. |
| **Pasek OBS** | Osobne źródło „Przeglądarka” **1920 × 1080** nad grą: wysuwany pasek z nagrodą („Do wygrania”), stanem zapisów, liczbą osób i zwycięzcą. Ustawiasz, skąd się wysuwa (dół / góra / lewa / prawa), odstęp od krawędzi i kiedy się pokazuje (zawsze, co X minut na Y sekund, gdy zapisy są otwarte, ręcznie). |
| **Panel sterowania** | *Doki → Własne doki przeglądarki* – Start, Losuj, Losuj ponownie, Zamknij bez wychodzenia z OBS. |

> ⚠️ Adres panelu sterowania zawiera tajny klucz – nie pokazuj go na streamie.

<div align="center"><img src="docs/obs.png" width="760" alt="Nakładka OBS – kilku zwycięzców"></div>

## Skróty klawiszowe

Działają w każdym programie (także w grze) i gdy aplikacja jest schowana przy zegarze:

| Skrót | Akcja |
|---|---|
| `Ctrl+Alt+F5` | start / zamknięcie zapisów |
| `Ctrl+Alt+F6` | losuj |
| `Ctrl+Alt+F7` | losuj ponownie |
| `Ctrl+Alt+F8` | zamknij okno zwycięzcy |
| `Ctrl+Alt+F9` | pokaż pasek OBS |

Zmienisz je w sekcji **Skróty klawiszowe**: kliknij skrót i naciśnij nowe klawisze.

## Tryb Royal i kolory kart

<img src="docs/royal.png" width="420" align="right" alt="Tryb Royal">

Kolory kart: 🟥 właściciel kanału · 🟨 subskrybent · 🟩 moderator · 🩷 VIP · 🟦 widz.

**Tryb Royal** (sekcja *Animacja i dźwięk*, tylko ruletka): gdy wypadnie moderator albo VIP, ruletka staje na złotej karcie **ROYAL** i kręci się drugi raz – tylko wśród modów i VIP-ów. Szanse się nie zmieniają – to efekt na streamie.

<br clear="right">

## Własny motyw streamera (na klucz)

<div align="center"><img src="docs/motyw-streamera.png" width="860" alt="Motyw streamera"></div>

Możesz mieć motyw zaprojektowany specjalnie dla Ciebie: Twoje zdjęcia w tle, logo w nagłówku i w środku koła, Twoje kolory i własny napis nad zwycięzcą – w aplikacji i w nakładce OBS.

1. Dostajesz klucz, np. `ABCD-EFGH-JKLM`.
2. W liście motywów (prawy górny róg) wybierz **🔑 Wpisz klucz motywu…**, wpisz klucz i kliknij **Aktywuj**.
3. Motyw od razu się włącza i zostaje u Ciebie na stałe jako **⭐ nazwa** – możesz przełączać się między nim a zwykłymi motywami.

> 🔑 Każdy klucz działa **tylko raz** – po użyciu serwer go unieważnia, więc nie zadziała ponownie na żadnym komputerze. Chcesz własny motyw? Napisz na [kick.com/czerygamer](https://kick.com/czerygamer).

## Najczęstsze pytania

**Czy muszę podawać hasło?** Nie. Aplikacja czyta tylko publiczny czat.

**Nie łączy się z kanałem.** Sprawdź pisownię nazwy kanału, wybraną platformę i internet.

**Nakładka nie pojawia się w OBS.** Stream Raffly musi być włączony (może być schowany przy zegarze). Sprawdź adres i rozmiar 1920 × 1080.

**Gdzie są moje dane?** Lista, ustawienia i historia zapisują się na Twoim komputerze. Nic nie jest wysyłane na zewnątrz – aplikacja łączy się tylko z czatem Kick/Twitch i z GitHubem, żeby sprawdzić aktualizacje (a przy wpisaniu klucza motywu – z serwerem motywów, który dostaje klucz i nazwę Twojego kanału).

📄 Pełna instrukcja w PDF jest w każdym [wydaniu](https://github.com/CzeryGamer/stream-raffly/releases/latest) (plik `Instrukcja.pdf`).

---

<div align="center">

Stream Raffly © 2026 **CzeryGamer** · [kick.com/czerygamer](https://kick.com/czerygamer) · [warunki użytkowania](LICENSE.txt)

<sub>Kick i Twitch są znakami towarowymi ich właścicieli; aplikacja nie jest z nimi powiązana.</sub>

</div>
