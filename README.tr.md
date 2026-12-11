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

- 🔓 **Giriş gerekmez** – uygulama herkese açık sohbeti sıradan bir izleyici gibi okur ve sohbete hiçbir şey yazmaz. Şifre gerekmez.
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

## Kendi yayıncı temanız (anahtarla)

<div align="center"><img src="docs/motyw-streamera.png" width="860" alt="Yayıncı teması"></div>

Size özel tasarlanmış bir tema alabilirsiniz: arka planda fotoğraflarınız, başlıkta ve çarkın ortasında logonuz, kendi renkleriniz ve kazananın üzerinde kendi yazınız – uygulamada ve OBS katmanında.

1. Bir anahtar alırsınız, örn. `ABCD-EFGH-JKLM`.
2. Tema listesinde (sağ üst köşe) **🔑 Tema anahtarı gir…** seçeneğini seçin, anahtarı yazın ve **Etkinleştir**'e tıklayın.
3. Tema hemen açılır ve **⭐ ad** olarak kalıcı olarak sizde kalır – normal temalarla arasında geçiş yapabilirsiniz.

> 🔑 Her anahtar **yalnızca bir kez** çalışır – kullanıldıktan sonra sunucu onu geçersiz kılar, bu yüzden hiçbir bilgisayarda tekrar çalışmaz. Kendi temanızı mı istiyorsunuz? [kick.com/czerygamer](https://kick.com/czerygamer) üzerinden yazın.

## SSS

**Şifre girmem gerekiyor mu?** Hayır. Uygulama yalnızca herkese açık sohbeti okur.

**Kanala bağlanmıyor.** Kanal adını, seçili platformu ve internet bağlantınızı kontrol edin.

**Katman OBS'de görünmüyor.** Stream Raffly çalışıyor olmalı (tepside gizli olabilir). Adresi ve 1920 × 1080 boyutunu kontrol edin.

**Verilerim nerede?** Liste, ayarlar ve geçmiş bilgisayarınızda saklanır. Hiçbir yere gönderilmez – uygulama yalnızca Kick/Twitch sohbetine ve güncellemeleri denetlemek için GitHub'a (tema anahtarı girildiğinde ise anahtarı ve kanal adınızı alan tema sunucusuna) bağlanır.

📄 Tam PDF kılavuzu (Lehçe) her [sürümde](https://github.com/CzeryGamer/stream-raffly/releases/latest) bulunur (`Instrukcja.pdf`).

---

<div align="center">

Stream Raffly © 2026 **CzeryGamer** · [kick.com/czerygamer](https://kick.com/czerygamer) · [kullanım koşulları (PL)](LICENSE.txt)

<sub>Kick ve Twitch, ilgili sahiplerinin ticari markalarıdır; bu uygulamanın onlarla bir bağlantısı yoktur.</sub>

</div>
