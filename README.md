<div align="center">

<img src="docs/icon.png" width="110" alt="Stream Raffly">

# Stream Raffly

**Losowania z czatu Kick i Twitch – z ruletką, kołem fortuny i nakładką OBS**

**🇵🇱 Polski** · [🇬🇧 English](README.en.md) · [🇩🇪 Deutsch](README.de.md) · [🇷🇺 Русский](README.ru.md)

<a href="https://apps.microsoft.com/detail/9P90PWKKS9RR"><img src="https://get.microsoft.com/images/pl%20dark.svg" width="220" alt="Pobierz z Microsoft Store"></a>

[![Pobierz](https://img.shields.io/github/v/release/CzeryGamer/stream-raffly?label=Pobierz&style=for-the-badge&color=53fc18&labelColor=0b140a)](https://github.com/CzeryGamer/stream-raffly/releases/latest)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011-0b140a?style=for-the-badge)
[![Kick](https://img.shields.io/badge/kick.com-czerygamer-53fc18?style=for-the-badge&labelColor=0b140a)](https://kick.com/czerygamer)

<img src="docs/ruletka.png" width="860" alt="Ruletka w Stream Raffly">

</div>

## Co to jest?

**Stream Raffly** to darmowa aplikacja na Windows do giveawayów na streamie. Widzowie wpisują na czacie słowo (np. `!giveaway`), a Ty jednym kliknięciem losujesz zwycięzcę z efektowną animacją – w aplikacji i na streamie w OBS.

- 🔓 **Losowania bez logowania** – aplikacja czyta publiczny czat jak zwykły widz. Nie podajesz żadnego hasła. Bot na czacie jest opcjonalny.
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
- 🌍 **4 języki:** polski, English, Deutsch, Русский · motywy: Zielony, Jasny, Ciemny, Kick, Twitch.
- ⭐ **Własny motyw streamera** – motyw zrobiony specjalnie dla Ciebie (Twoje zdjęcia, logo, kolory, napis dla zwycięzcy), aktywowany jednorazowym kluczem.
- 🤖 **Bot na czacie (Kick i Twitch)** – po połączeniu kanału ogłasza zapisy i zwycięzców jako **StreamRaffly**, a w zakładce **Widgety** masz komendy czatu, timery i dźwięki za punkty kanału (także w OBS).
- 💎 **Stream Raffly PRO** – do 50 dźwięków za punkty kanału, losowanie nagród i wróżby za punkty kanału oraz wyścig widzów. [Więcej ↓](#pro)
- 🎲 **Uczciwie:** zwycięzca jest wybierany bezpiecznym generatorem losowym jeszcze przed animacją.
- 🥠 **Wróżby za punkty kanału (PRO)** – widz odbiera nagrodę, a na streamie wjeżdża ciasteczko, pęka i wylatuje karteczka z losową wróżbą, która na koniec się spala. [Więcej ↓](#wrozby)
- 🏎️ **Wyścig widzów (PRO)** – widzowie dołączają komendą `!start` i dostają auto ze swoim nickiem, a czat dopinguje kierowców, żeby jechali szybciej. [Więcej ↓](#wyscig)
- 🎵 **Song request (za darmo)** – widzowie zamawiają piosenki z YouTube komendą `!sr`, a w OBS wysuwa się okienko „Teraz gra” z kręcącą się płytą (equalizer w PRO). [Więcej ↓](#song-request)
- 💚 **Wesprzyj** – baner z prezentem 3D, którym możesz pokazać aplikację widzom. Domyślnie wyłączony.
- 🚀 **Aplikacja jest cały czas rozwijana** – regularnie dochodzą nowe funkcje, a aktualizacje instalują się same.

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

<a id="pro"></a>
## Bot na czacie, Widgety i PRO (nowość w 1.12)

### 1. Połącz bota

<img src="docs/bot.png" width="260" align="right" alt="Bot na czacie">

1. Otwórz zakładkę **Aplikacja** (⚙️) → sekcja **Bot na czacie Kick** (albo Twitch – zależnie od platformy wybranej u góry).
2. Kliknij **Połącz z Kick** / **Połącz z Twitch** i zaloguj się na stronie Kick/Twitch. Aplikacja nie widzi Twojego hasła.
3. Dodaj bota jako moderatora – wpisz na swoim czacie `/mod StreamRaffly`. Bez tego czat z ograniczeniami (np. tylko dla obserwujących) może blokować jego wiadomości. Gdy bot jest moderatorem, aplikacja pokaże zielone ✓.
4. Kliknij **Wyślij test** – na czacie pojawi się wiadomość od **StreamRaffly**.

Bot ogłasza start i koniec zapisów oraz zwycięzców. Przełącznik **Bot pisze na czacie** wyłącza wszystkie jego wiadomości (np. gdy wolisz innego bota).

<br clear="right">

### 2. Dźwięki za punkty kanału

<div align="center"><img src="docs/dzwieki.png" width="860" alt="Dźwięki za punkty kanału"></div>

1. **Widgety** (🧩) → **Dźwięki** → **+ Dodaj dźwięki** i wybierz pliki MP3/WAV/OGG.
2. Ustaw nazwę nagrody i cenę w punktach, potem kliknij **Wyślij nagrody na Kick/Twitch**. Aplikacja sama utworzy nagrody na Twoim kanale.
3. Widz odbiera nagrodę – dźwięk gra w aplikacji albo w OBS. Żeby widzowie zawsze go słyszeli, dodaj w OBS źródło **Przeglądarka** z adresem `…/dzwieki` i zaznacz **Steruj dźwiękiem przez OBS**.

Za darmo masz 5 dźwięków, z PRO – do 50.

### 3. Komendy i timery

<div align="center"><img src="docs/komendy.png" width="860" alt="Komendy czatu"></div>

- **Komendy:** widz wpisuje np. `!discord`, a bot odpowiada Twoim tekstem. `{user}` wstawia nick widza. Możesz ustawić przerwę między odpowiedziami i „tylko moderatorzy”.
- **Timery:** bot co X minut pisze wiadomość – ale tylko wtedy, gdy na czacie było co najmniej Y wiadomości (nie spamuje pustego czatu).

<div align="center"><img src="docs/timery.png" width="860" alt="Timery"></div>

### 4. Losowanie za punkty kanału (PRO)

<div align="center"><img src="docs/losowanie-za-punkty.png" width="860" alt="Losowanie za punkty kanału"></div>

1. **Widgety** → **Losowanie za punkty** → ustaw tytuł nagrody, cenę i czas kręcenia.
2. Dodaj przedmioty: obrazek (kliknij kwadrat), nazwę, szansę w % i kolor. Suma szans musi wynosić 100%.
3. Kliknij **▶ Testuj losowanie**, żeby zobaczyć animację, a potem **Wyślij nagrody na Kick/Twitch**.
4. W OBS dodaj źródło **Przeglądarka** z adresem `…/skrzynka` (1920 × 1080). Gdy widz odbierze nagrodę, na streamie kręci się pasek z nagrodami, a bot gratuluje na czacie. Wygrane trafiają do **Historii wygranych**, gdzie odhaczasz, co już wydałeś.

<div align="center"><img src="docs/obs-losowanie.png" width="860" alt="Losowanie w OBS"><br><img src="docs/obs-wynik.png" width="640" alt="Wynik losowania w OBS"></div>

<a id="wrozby"></a>
### 5. Wróżby za punkty kanału (PRO)

<div align="center"><img src="docs/wrozby-obs.png" width="860" alt="Wróżba za punkty w OBS"></div>

1. W lewym menu, w grupie **PRO**, otwórz **Wróżby za punkty** → ustaw tytuł nagrody, cenę i ile sekund karteczka ma być na ekranie.
2. Wpisz swoje wróżby (na start masz 50 gotowych, limit to 50). Każda ma takie same szanse, a ta sama nie wypadnie dwa razy pod rząd.
3. Kliknij **🥠 Testuj w OBS**, a potem **Wyślij nagrody na Kick**.
4. W OBS dodaj źródło **Przeglądarka** z adresem wróżby (1920 × 1080). Gdy widz odbierze nagrodę, ciasteczko wjeżdża z prawej, drży, pęka i wylatuje karteczka z wróżbą. Pod ciasteczkiem widać nick widza, a na koniec karteczka spala się razem z nim. Dźwięki (świst, trzask, ogień) możesz wyłączyć.

<a id="song-request"></a>
### 6. Song request – piosenki od widzów (za darmo)

<div align="center"><img src="docs/song-request.png" width="860" alt="Song request"></div>

1. Połącz czat (nazwa kanału u góry → **Połącz**). Bot jest opcjonalny – z nim widzowie dostają odpowiedzi na czacie.
2. W zakładce **Song request** kliknij **Kopiuj adres**, a w OBS dodaj źródło **Przeglądarka** o rozmiarze **800 × 240** i przesuń je, gdzie chcesz.
3. Włącz **Przyjmuj piosenki z czatu**. Dopóki tego nie zrobisz, komenda `!sr` nic nie robi.

Widz pisze `!sr link z YouTube` i piosenka trafia do kolejki. Film gra w rogu aplikacji, a Ty ustawiasz głośność w procentach.

- **Zasady:** kto może zamawiać, najdłuższa piosenka, ile piosenek na osobę i minimum wyświetleń filmu. Transmisje na żywo nie przechodzą.
- **Nakładka:** kręcąca się płyta albo equalizer (PRO), mała lub duża, tło od 0 do 100%.
- `!song` pokazuje, co gra, a moderator komendą `!skip` przechodzi do następnej piosenki.

<div align="center"><img src="docs/song-disc.webp" width="49%" alt="Nakładka Teraz gra w OBS"> <img src="docs/song-eq.webp" width="49%" alt="Nakładka Teraz gra w OBS – equalizer"></div>

> ⚠️ Znana muzyka na streamie może dostać zgłoszenie praw autorskich (DMCA). Decyzja i odpowiedzialność są po stronie streamera.

<a id="wyscig"></a>
### 7. Wyścig widzów (PRO)

<div align="center"><img src="docs/wyscig.webp" width="860" alt="Wyścig widzów w OBS"></div>

1. W grupie **PRO** otwórz **Wyścig widzów** i wpisz, o co jadą. Ustaw czas na dołączenie, liczbę miejsc (2–50) i długość wyścigu.
2. Dodaj w OBS źródło **Przeglądarka** (1280 × 520) z adresem z zakładki. Bez OBS wyścig zobaczysz w aplikacji, także na pełnym ekranie.
3. Kliknij **🏁 Otwórz zapisy**. Widzowie piszą `!start`, a gdy miejsca się skończą, wyścig rusza sam.

- **Doping:** `!gaz nick` daje autu boosta na kilka sekund. Im więcej osób dopinguje, tym mocniejszy. Doping jednej osoby liczy się raz na 3 sekundy, więc spam nic nie daje.
- **Uczciwie:** kolejność zapisu i rodzaj auta nie mają znaczenia. Boost zwiększa szanse, ale nie gwarantuje wygranej.
- Bez PRO w zakładce leci pokaz wyścigu.

### 8. Stream Raffly PRO

<img src="docs/pro.png" width="320" align="right" alt="Stream Raffly PRO">

| | Za darmo | PRO |
|---|---|---|
| Losowania, nakładki OBS, skróty | ✅ | ✅ |
| Stream Deck | 🔜 wkrótce | 🔜 wkrótce |
| Bot, komendy, timery | ✅ | ✅ |
| Song request z YouTube | ✅ | ✅ |
| Dźwięki za punkty kanału | 5 | do 50 |
| Losowanie za punkty kanału | – | ✅ |
| Wróżby za punkty kanału | – | ✅ |
| Wyścig widzów | – | ✅ |
| Equalizer w nakładce song request | – | ✅ |

**PRO kosztuje 2,99 $ miesięcznie albo 24,99 $ rocznie** (−30%). Kupisz je w aplikacji przyciskiem **Odblokuj wszystkie funkcje PRO**. Płatność obsługuje Polar.sh.

- PRO przypisuje się do połączonego kanału i działa na każdym komputerze, gdy połączysz ten kanał.
- Włącza się samo zaraz po zapłacie.
- Subskrypcję anulujesz w każdej chwili w panelu klienta Polar (link w mailu z potwierdzeniem).

> ℹ️ Na Twitchu nagrody za punkty kanału ma tylko kanał z Affiliate albo Partner.

<br clear="right">

## Własny motyw streamera (na klucz)

<div align="center"><img src="docs/motyw-streamera.png" width="860" alt="Motyw streamera"></div>

Możesz mieć motyw zaprojektowany specjalnie dla Ciebie: Twoje zdjęcia w tle, logo w nagłówku i w środku koła, Twoje kolory i własny napis nad zwycięzcą – w aplikacji i w nakładce OBS.

1. Dostajesz klucz, np. `ABCD-EFGH-JKLM`.
2. W liście motywów (prawy górny róg) wybierz **🔑 Wpisz klucz motywu…**, wpisz klucz i kliknij **Aktywuj**.
3. Motyw od razu się włącza i zostaje u Ciebie na stałe jako **⭐ nazwa** – możesz przełączać się między nim a zwykłymi motywami.

> 🔑 Każdy klucz działa **tylko raz** – po użyciu serwer go unieważnia, więc nie zadziała ponownie na żadnym komputerze. Chcesz własny motyw? Napisz na [kick.com/czerygamer](https://kick.com/czerygamer).

## Najczęstsze pytania

**Czy muszę podawać hasło?** Nie. Losowania działają na publicznym czacie. Bota łączysz, logując się na stronie Kick/Twitch – aplikacja nie widzi hasła.

**Nie łączy się z kanałem.** Sprawdź pisownię nazwy kanału, wybraną platformę i internet.

**Nakładka nie pojawia się w OBS.** Stream Raffly musi być włączony (może być schowany przy zegarze). Sprawdź adres i rozmiar 1920 × 1080.

**Gdzie są moje dane?** Lista, ustawienia i historia zapisują się na Twoim komputerze. Nic nie jest wysyłane na zewnątrz – aplikacja łączy się tylko z czatem Kick/Twitch i z GitHubem, żeby sprawdzić aktualizacje (a przy wpisaniu klucza motywu – z serwerem motywów, który dostaje klucz i nazwę Twojego kanału). Po połączeniu bota aplikacja łączy się też z serwerem Stream Raffly (logowanie bota, status PRO), a przy zakupie PRO – z Polar.sh. Song request korzysta z YouTube: filmy gra oficjalny odtwarzacz YouTube, a numer zamówionego filmu trafia na serwer Stream Raffly, który sprawdza w YouTube liczbę wyświetleń i długość (bez nicków widzów). Używając tej funkcji, akceptujesz [warunki YouTube](https://www.youtube.com/t/terms) i [politykę prywatności Google](https://policies.google.com/privacy).

📄 Pełna instrukcja w PDF jest w każdym [wydaniu](https://github.com/CzeryGamer/stream-raffly/releases/latest) (plik `Instrukcja.pdf`).

## Podoba Ci się Stream Raffly?

⭐ **Zostaw gwiazdkę** tu na GitHubie (przycisk *Star* u góry) i [oceń aplikację w Microsoft Store](https://apps.microsoft.com/detail/9P90PWKKS9RR) – to pomaga innym streamerom ją znaleźć. Pomysły, pytania i opinie wpisuj w [dyskusjach](https://github.com/CzeryGamer/stream-raffly/discussions).

---

<div align="center">

Stream Raffly © 2026 **CzeryGamer** · [kick.com/czerygamer](https://kick.com/czerygamer) · [warunki użytkowania](LICENSE.txt)

<sub>Kick i Twitch są znakami towarowymi ich właścicieli; aplikacja nie jest z nimi powiązana.</sub>

</div>
