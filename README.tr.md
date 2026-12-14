<div align="center">

<img src="docs/icon.png" width="110" alt="Stream Raffly">

# Stream Raffly

**Kick ve Twitch sohbetinden çekilişler – rulet, çark ve OBS katmanı ile**

[🇵🇱 Polski](README.md) · [🇬🇧 English](README.en.md) · [🇩🇪 Deutsch](README.de.md) · [🇷🇺 Русский](README.ru.md) · **🇹🇷 Türkçe**

<a href="https://apps.microsoft.com/detail/9P90PWKKS9RR"><img src="https://get.microsoft.com/images/tr%20dark.svg" width="220" alt="Microsoft Store'dan indirin"></a>

[![İndir](https://img.shields.io/github/v/release/CzeryGamer/stream-raffly?label=%C4%B0ndir&style=for-the-badge&color=53fc18&labelColor=0b140a)](https://github.com/CzeryGamer/stream-raffly/releases/latest)
![Windows 10/11](https://img.shields.io/badge/Windows-10%20%2F%2011-0b140a?style=for-the-badge)
[![Kick](https://img.shields.io/badge/kick.com-czerygamer-53fc18?style=for-the-badge&labelColor=0b140a)](https://kick.com/czerygamer)

<img src="docs/ruletka.png" width="860" alt="Stream Raffly ruleti">

</div>

## Nedir?

**Stream Raffly**, yayınınızdaki çekilişler için ücretsiz bir Windows uygulamasıdır. İzleyiciler sohbete bir anahtar kelime yazar (ör. `!cekilis`), siz de tek tıkla ve gösterişli bir animasyonla kazananı seçersiniz – hem uygulamada hem de OBS üzerinden yayında.

- 🔓 **Girişsiz çekilişler** – uygulama herkese açık sohbeti sıradan bir izleyici gibi okur. Şifre gerekmez. Sohbet botu isteğe bağlıdır.
- 🟩 **Kick ve Twitch** – üstten geçiş yapın, her platformun kendi katılımcıları vardır.
- 🎰 **Rulet veya çark** – sesli, süresi ve hızı ayarlanabilir.
- ♾️ **Katılımcı sınırı yok** – rulette herkes geçer, çarkta herkesin kendi dilimi vardır (binlerce kişide dilimler sadece incelir).
- 👥 **Aynı anda 5 kazanana kadar** – birden fazla rulet aynı anda döner.
- ♛ **Royal modu** – bir moderatör veya VIP çıkarsa rulet altın ROYAL kartında durur ve yeniden döner.
- ⏱ **Yanıt süresi** – kazanan sohbete yazmak zorundadır; yazmazsa yeniden çekin (veya bunu otomatik yaptırın).
- 🎥 **OBS katmanı** – yayında rulet, kazanan ve katılım sayacı, ayrıca OBS yuvası olarak kontrol paneli.
- ⌨️ **Genel klavye kısayolları** – oyundayken bile çalışır.
- 📜 **Kazanan geçmişi** – ✓ / ✗ işaretleri ve arama ile.
- 🔄 **Otomatik güncellemeler** – GitHub'daki yeni sürüm tek tıkla kurulur.
- 🌍 **5 dil:** Polski, English, Deutsch, Русский, Türkçe · temalar: Yeşil, Açık, Koyu, Kick, Twitch.
- ⭐ **Kendi yayıncı temanız** – size özel hazırlanmış bir tema (fotoğraflarınız, logonuz, renkleriniz, kazanan yazısı), tek kullanımlık bir anahtarla açılır.
- 🤖 **Sohbet botu (Kick ve Twitch)** – kanalınızı bağladıktan sonra katılımı ve kazananları **StreamRaffly** olarak duyurur; **Widget'lar** sekmesinde sohbet komutları, zamanlayıcılar ve kanal puanı sesleri vardır (OBS'de de).
- 💎 **Stream Raffly PRO** – 50'ye kadar kanal puanı sesi ve kanal puanıyla ödül çekilişi. [Daha fazla ↓](#pro)
- 🎲 **Adil:** kazanan, animasyon başlamadan önce güvenli bir rastgele sayı üreteciyle seçilir.

## İndirme ve kurulum

### ✅ Önerilen: Microsoft Store

**[Stream Raffly'yi Microsoft Store'dan indirin](https://apps.microsoft.com/detail/9P90PWKKS9RR)** – tek tıkla kurulur. Uygulama Microsoft tarafından doğrulanmış ve imzalanmıştır, bu yüzden **Windows uyarısı çıkmaz** ve güncellemeler Store üzerinden otomatik yüklenir.

### Veya: GitHub'dan kurulum dosyası

1. **[En son sürümü](https://github.com/CzeryGamer/stream-raffly/releases/latest)** açın ve **`Stream-Raffly-Setup-….exe`** dosyasını indirin.
2. Çalıştırın. Windows *“Windows bilgisayarınızı korudu”* uyarısı gösterebilir – kurulum dosyasının ücretli dijital imzası yoktur. **Ek bilgi → Yine de çalıştır**'a tıklayın.
3. Kurulumu tamamlayın. Masaüstünde ve Başlat menüsünde **Stream Raffly** kısayolu görünür.
4. Sağ üstteki dil listesinden **Türkçe**'yi seçin – seçim hatırlanır.

> **Güncellemeler:** 1.9.0 sürümünden beri uygulama GitHub'ı kendisi denetler. Yeni sürüm çıktığında değişiklikleri gösteren bir pencere açılır – **İndir ve kur**'a tıklayın. Katılımcılar, geçmiş ve ayarlar korunur.

## 4 adımda ilk çekilişiniz

1. **Platformu seçin** (Kick / Twitch), kanal adını yazın (`kick.com/` veya `twitch.tv/` sonrasındaki kısım) ve **Bağlan**'a tıklayın.
2. **Anahtar kelimeyi ayarlayın**, ör. `!cekilis` (veya “Her mesaj”), kazanan sayısını ve seçenekleri belirleyin: katılım süresi, yalnızca aboneler / yalnızca moderatörler, aboneler için daha fazla şans, benzersiz kazananlar.
3. **Katılımı başlat**'a tıklayın – sohbete anahtar kelimeyi yazan herkes listeye eklenir (yalnızca bir kez).
4. **Çek**'e (veya Boşluk tuşuna) ya da animasyonsuz **⚡ Hemen**'e tıklayın. Kazanan penceresinde kazananın sohbet mesajları görünür.

<div align="center">
<img src="docs/zwyciezcy.png" width="49%" alt="Kazananlar penceresi"> <img src="docs/kolo.png" width="49%" alt="Çark">
</div>

## OBS'ye ekleme

Sol paneldeki **Uygulama ve OBS** bölümünde üç adres vardır (📋 ile kopyalayın):

| Adres | OBS'ye nasıl eklenir |
|---|---|
| **Katman: rulet + kazanan** | *Kaynaklar → + → Tarayıcı*, adresi yapıştırın, boyut **1920 × 1080**. Arka plan saydamdır – yalnızca çekiliş sırasında görünür. |
| **Katılım sayacı** | Ayrı bir “Tarayıcı” kaynağı, boyut **600 × 140**. |
| **OBS çubuğu** | Oyunun üstünde ayrı bir “Tarayıcı” kaynağı **1920 × 1080**: ödül, katılım durumu, katılımcı sayısı ve kazananla kayan bir çubuk. Nereden kayacağını (alt / üst / sol / sağ), kenardan uzaklığı ve ne zaman görüneceğini (her zaman, her X dakikada Y saniye, katılım açıkken, elle) siz seçersiniz. |
| **Kontrol paneli** | *Yuvalar → Özel Tarayıcı Yuvaları* – OBS'den çıkmadan Başlat, Çek, Yeniden çek, Kapat. |

> ⚠️ Kontrol paneli adresi gizli bir anahtar içerir – yayında göstermeyin.

<div align="center"><img src="docs/obs.png" width="760" alt="OBS katmanı – birden fazla kazanan"></div>

## Klavye kısayolları

Her programda (oyunda da) ve uygulama sistem tepsisinde gizliyken çalışır:

| Kısayol | İşlem |
|---|---|
| `Ctrl+Alt+F5` | katılımı başlat / kapat |
| `Ctrl+Alt+F6` | çek |
| `Ctrl+Alt+F7` | yeniden çek |
| `Ctrl+Alt+F8` | kazanan penceresini kapat |
| `Ctrl+Alt+F9` | OBS çubuğunu göster |

**Klavye kısayolları** bölümünden değiştirin: bir kısayola tıklayın ve yeni tuşlara basın.

## Royal modu ve kart renkleri

<img src="docs/royal.png" width="420" align="right" alt="Royal modu">

Kart renkleri: 🟥 kanal sahibi · 🟨 abone · 🟩 moderatör · 🩷 VIP · 🟦 izleyici.

**Royal modu** (*Animasyon ve ses* bölümü, yalnızca rulet): bir moderatör veya VIP çıkarsa rulet altın **ROYAL** kartında durur ve yalnızca moderatörler ile VIP'ler arasında yeniden döner. Şanslar değişmez – bu bir yayın efektidir.

<br clear="right">

<a id="pro"></a>
## Sohbet botu, Widget'lar ve PRO (1.12'de yeni)

### 1. Botu bağlayın

<img src="docs/bot-en.png" width="260" align="right" alt="Sohbet botu">

1. **Uygulama** sekmesini (⚙️) açın → **Sohbet botu** bölümü (Kick ya da Twitch – üstte seçilen platforma göre).
2. **Kick'e bağlan** / **Twitch'e bağlan** düğmesine tıklayın ve Kick/Twitch sayfasında giriş yapın. Uygulama şifrenizi görmez.
3. Botu moderatör yapın – sohbetinize `/mod StreamRaffly` yazın. Aksi halde kısıtlı bir sohbet (ör. yalnızca takipçiler) mesajlarını engelleyebilir. Bot moderatör olunca uygulama yeşil ✓ gösterir.
4. **Test gönder** düğmesine tıklayın – sohbette **StreamRaffly**'den bir mesaj görünür.

Bot katılımın başlayıp bittiğini ve kazananları duyurur. **Bot sohbete yazar** anahtarı tüm mesajlarını kapatır (ör. başka bir bot kullanıyorsanız).

<br clear="right">

### 2. Kanal puanı sesleri

<div align="center"><img src="docs/dzwieki-en.png" width="860" alt="Kanal puanı sesleri"></div>

1. **Widget'lar** (🧩) → **Sesler** → **+ Ses ekle** ve MP3/WAV/OGG dosyalarını seçin.
2. Ödülün adını ve puan fiyatını ayarlayın, ardından **Ödülleri Kick/Twitch'e gönder** düğmesine tıklayın. Uygulama ödülleri kanalınızda kendisi oluşturur.
3. Bir izleyici ödülü alır – ses uygulamada ya da OBS'de çalar. İzleyicilerin her zaman duyması için OBS'ye `…/dzwieki` adresli bir **Tarayıcı** kaynağı ekleyin ve **Sesi OBS ile kontrol et** seçeneğini işaretleyin.

Ücretsiz: 5 ses. PRO: 50'ye kadar.

### 3. Komutlar ve zamanlayıcılar

<div align="center"><img src="docs/komendy-en.png" width="860" alt="Sohbet komutları"></div>

- **Komutlar:** izleyici örneğin `!discord` yazar, bot sizin metninizle yanıt verir. `{user}` izleyicinin adını ekler. Bekleme süresi ve „yalnızca moderatörler“ ayarlanabilir.
- **Zamanlayıcılar:** bot her X dakikada bir mesaj yazar – ama yalnızca sohbette en az Y mesaj olduysa (boş sohbete spam yok).

<div align="center"><img src="docs/timery-en.png" width="860" alt="Zamanlayıcılar"></div>

### 4. Kanal puanıyla ödül çekilişi (PRO)

<div align="center"><img src="docs/losowanie-za-punkty-en.png" width="860" alt="Kanal puanıyla ödül çekilişi"></div>

1. **Widget'lar** → **Puan çekilişi** → ödül başlığını, fiyatı ve dönme süresini ayarlayın.
2. Eşyaları ekleyin: resim (kareye tıklayın), ad, % şans ve renk. Şansların toplamı %100 olmalı.
3. Animasyonu görmek için **▶ Çekilişi test et**, ardından **Ödülleri Kick/Twitch'e gönder** düğmesine tıklayın.
4. OBS'ye `…/skrzynka` adresli (1920 × 1080) bir **Tarayıcı** kaynağı ekleyin. İzleyici ödülü aldığında yayında ödül şeridi döner ve bot sohbette tebrik eder. Kazanılanlar **Kazanç geçmişi**ne düşer; verdiklerinizi orada işaretlersiniz.

<div align="center"><img src="docs/obs-losowanie-en.png" width="860" alt="OBS'de çekiliş"><br><img src="docs/obs-wynik-en.png" width="640" alt="OBS'de sonuç"></div>

### 5. Stream Raffly PRO

<img src="docs/pro-en.png" width="320" align="right" alt="Stream Raffly PRO">

| | Ücretsiz | PRO |
|---|---|---|
| Çekilişler, OBS katmanları, Stream Deck, kısayollar | ✅ | ✅ |
| Bot, komutlar, zamanlayıcılar | ✅ | ✅ |
| Kanal puanı sesleri | 5 | 50'ye kadar |
| Kanal puanıyla ödül çekilişi | – | ✅ |

**PRO aylık 2,99 $ ya da yıllık 24,99 $** (−%30). Uygulamada **Tüm PRO özelliklerinin kilidini aç** düğmesiyle satın alın. Ödemeyi Polar.sh yürütür.

- PRO bağlı kanala atanır ve o kanalı bağladığınızda her bilgisayarda çalışır.
- Ödemeden hemen sonra kendiliğinden açılır.
- Aboneliği istediğiniz zaman Polar müşteri portalından iptal edebilirsiniz (bağlantı onay e-postasında).

> ℹ️ Twitch'te kanal puanı ödülleri yalnızca Affiliate ya da Partner kanallarında vardır.

<br clear="right">

## Kendi yayıncı temanız (anahtarla)

<div align="center"><img src="docs/motyw-streamera.png" width="860" alt="Yayıncı teması"></div>

Size özel tasarlanmış bir tema alabilirsiniz: arka planda fotoğraflarınız, başlıkta ve çarkın ortasında logonuz, kendi renkleriniz ve kazananın üzerinde kendi yazınız – uygulamada ve OBS katmanında.

1. Bir anahtar alırsınız, örn. `ABCD-EFGH-JKLM`.
2. Tema listesinde (sağ üst köşe) **🔑 Tema anahtarı gir…** seçeneğini seçin, anahtarı yazın ve **Etkinleştir**'e tıklayın.
3. Tema hemen açılır ve **⭐ ad** olarak kalıcı olarak sizde kalır – normal temalarla arasında geçiş yapabilirsiniz.

> 🔑 Her anahtar **yalnızca bir kez** çalışır – kullanıldıktan sonra sunucu onu geçersiz kılar, bu yüzden hiçbir bilgisayarda tekrar çalışmaz. Kendi temanızı mı istiyorsunuz? [kick.com/czerygamer](https://kick.com/czerygamer) üzerinden yazın.

## SSS

**Şifre girmem gerekiyor mu?** Hayır. Çekilişler herkese açık sohbeti kullanır. Botu Kick/Twitch sayfasında giriş yaparak bağlarsınız – uygulama şifrenizi görmez.

**Kanala bağlanmıyor.** Kanal adını, seçili platformu ve internet bağlantınızı kontrol edin.

**Katman OBS'de görünmüyor.** Stream Raffly çalışıyor olmalı (tepside gizli olabilir). Adresi ve 1920 × 1080 boyutunu kontrol edin.

**Verilerim nerede?** Liste, ayarlar ve geçmiş bilgisayarınızda saklanır. Hiçbir yere gönderilmez – uygulama yalnızca Kick/Twitch sohbetine ve güncellemeleri denetlemek için GitHub'a (tema anahtarı girildiğinde ise anahtarı ve kanal adınızı alan tema sunucusuna) bağlanır. Bot bağlıyken uygulama Stream Raffly sunucusuyla da (bot girişi, PRO durumu), PRO satın alırken ise Polar.sh ile bağlantı kurar.

📄 Tam PDF kılavuzu (Lehçe) her [sürümde](https://github.com/CzeryGamer/stream-raffly/releases/latest) bulunur (`Instrukcja.pdf`).

---

<div align="center">

Stream Raffly © 2026 **CzeryGamer** · [kick.com/czerygamer](https://kick.com/czerygamer) · [kullanım koşulları (PL)](LICENSE.txt)

<sub>Kick ve Twitch, ilgili sahiplerinin ticari markalarıdır; bu uygulamanın onlarla bir bağlantısı yoktur.</sub>

</div>
