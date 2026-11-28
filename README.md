<div align="center">

# 🏝️ Dynamic Island for Windows
<img width="1400" height="128" alt="ada_kapali" src="https://github.com/user-attachments/assets/69ab0dcb-1d7b-4c9f-80b5-38743dd275d6" />


**Windows için hafif, oyun odaklı Dynamic Island**
Müzik, bildirimler, RGB halka, Minecraft AFK, iPhone'dan uzaktan kontrol — hepsi ekranın üstündeki küçük bir adada.

![Platform](https://img.shields.io/badge/platform-Windows%2010%20%7C%2011-0078D6?logo=windows)
![.NET](https://img.shields.io/badge/.NET-8%20(WPF)-512BD4?logo=dotnet)
![Dil](https://img.shields.io/badge/arayüz-Türkçe-red)
![Sürüm](https://img.shields.io/badge/sürüm-2.0.1-blue)

</div>

---

## İçindekiler

- [Neden?](#neden)
- [Özellikler](#özellikler)
- [Kurulum](#kurulum)
- [Kısayol tuşları](#kısayol-tuşları)
- [iPhone'dan uzaktan kontrol](#iphonedan-uzaktan-kontrol)
- [Mimari](#mimari)
- [Performans tasarımı](#performans-tasarımı)
- [Gizlilik ve internet kullanımı](#gizlilik-ve-internet-kullanımı)
- [Güvenlik modeli](#güvenlik-modeli)
- [Veriler nerede saklanır?](#veriler-nerede-saklanır)
- [Sık sorulanlar](#sık-sorulanlar)

---

## Neden?

Mevcut Windows "Dynamic Island" uygulamaları genelde ağır (yüksek RAM/CPU), oyunda tam ekranı bozuyor, sekmeleri ve kapatma düğmelerini kapatıyor, çoklu monitörde sorun çıkarıyor. Bu proje sıfırdan şu hedeflerle yazıldı:

- **Oyun sırasında neredeyse sıfır yük** — oyun algılanınca arka plan işleri durur.
- **Ekrana uyum** — monitörün yenileme hızında (60–240 Hz) akıcı animasyon, DPI ve çoklu monitör desteği.
- **Hiçbir şeyin önüne geçmemek** — pencere sekmeleri / kapatma düğmesiyle çakışınca ada kenara kayar.
- **En az internet** — sadece gerekeni, sıkıştırılmış ve önbellekli olarak.
- **Tek dosyalık kurulum** — .NET kurmaya gerek yok, yönetici izni istemez.

---

## Özellikler

### 🎵 Müzik
- Spotify, YouTube Music, tarayıcı vb. — Windows medya kontrolleriyle (SMTC) **her oynatıcıyla** çalışır.
- Albüm kapağı, ilerleme çubuğu, ileri/geri/duraklat, birden fazla oynatıcı arasında geçiş.
- **Senkronize şarkı sözleri** (lrclib.net) — genişletilmiş adada ve istenirse kapalı adada; satır uzunluğuna göre ada genişler.
- Şarkı arama ve **playlist kısayolları** (Spotify / YouTube Music bağlantıları).
- **Uygulama bazında ses mikseri** — oyundan çıkmadan Spotify'ın sesini kısıp oyunu açabilirsin.
- **Kulaklık ⇄ hoparlör** tek tıkla (Alt+O), Bluetooth **kulaklık şarjı** göstergesi.

### 🌈 RGB halka
- Modlar: **Kapalı · Sabit · Gökkuşağı · Nefes · Müzik ritmi · Albüm rengi**.
- **Müzik ritmi** modu Windows ses seviyesi göstergesinden çalışır (ses kaydı/analizi yok): otomatik kazanç, vuruş algılama, şarkı yükseldikçe parlayan dış ışıma.
- **Akıllı durum renkleri:** pil zayıf, zamanlayıcı bitiyor, kamera/mikrofon açık vb. durumlarda renk değiştirir.
- Hız ve kare hızı ayarlanabilir.

### 🎨 Görünüm
- **Ada** veya **Çentik** stili, 6 tema (Apple OLED, Açık, Spotify Neon, Brave Sunset, Cyberpunk, Buzul Cyan).
- Ayarlanabilir **şeffaflık** (kapalı/açık ayrı), **arka plan resmi** (şeffaflığa uyar).
- 6 konum (üst/alt × sol/orta/sağ) — **sağ tıkla veya sağ tuşla sürükleyip köşeye fırlat**.
- Her monitörde bağımsız ada; Per-Monitor v2 DPI.
- **Şarj animasyonu:** kablo takılınca iPhone'daki gibi dolan yeşil pil + yeşil ışıma.

### 🎮 Oyun
- Tam ekran / oyun algılama → ada **gizlenir**, **hayalet** olur (saydam, tıklamalar oyuna geçer) ya da normal kalır.
- Oyunda **fareyle adanın üstüne gelince açılır** — oyundan çıkmadan müzik/ses ayarı.
- **Verimlilik modu (EcoQoS):** oyundayken uygulama Windows'a "düşük öncelikli" bildirilir, bellek boşaltılır.
- **Nişangah (Alt+X):** ekran ortasında, tıklamaları oyuna geçiren işaret (nokta / halka / artı / keskin nişancı).

### ⛏️ Minecraft AFK
- **3 mod:** merkez görüş · zamanlayıcı · **akıllı nişan**.
- **Akıllı nişan:** ekranda Enderman gözlerini (mor) ve gövdesini bulur, **en yakın** olana döner ve vurur; kılıç bekleme süresine uyar; kimse yoksa eski bakışa döner.
- Otomatik yemek yeme, menü/envanter açılınca bekleme, sadece Minecraft öndeyken çalışma.
- **Duraklat / Devam / Bitir** — bitirince istatistikler (vuruş, yemek, süre, toplam) saklanır.
- Kısayol (Alt+K) ve **"+" menüsünden Minecraft başlatıcı** kısayolu.

> ⚠️ AFK özelliği tek oyunculu / kendi dünyan için tasarlandı. Çok oyunculu sunucularda otomasyon kurallara aykırı olabilir.

### 🧰 Araçlar
- **Zamanlayıcı / cooldown**, **kronometre** (tur kaydı), **hava durumu** (Windows konumu veya şehir).
- **Dosya tepsisi** (sürükle-bırak ile geçici raf), **pano geçmişi** (Ctrl+Alt+V).
- **Kısayollar:** sık kullanılan uygulamalar tek tıkla.
- **Gizlilik göstergeleri:** kamera / mikrofonu kullanan uygulama adıyla gösterilir.
- Ses, parlaklık, pil açılır bildirimleri; **ping** göstergesi (isteğe bağlı).

### ⚙️ Ayarlar
- Kategorili, sade ayar penceresi; **değişiklikler anında uygulanır**.
- **Başlangıç uygulamaları yöneticisi** — Görev Yöneticisi'ndeki "Başlangıç" listesinin aynısı: aç/kapat, ekle, kaldır.
- Windows ile başlat, kare hızı (Otomatik = monitör Hz), GPU hızlandırma.

### 📱 iPhone'dan uzaktan kontrol
Ayrıntılar [aşağıda](#iphonedan-uzaktan-kontrol). Kısaca: durum, kilitle/uyku/kapat, müzik, Minecraft AFK, **dosya arayıp telefona indirme**, **canlı ekran + dokunarak fare/klavye kontrolü**, konum, **kütüphane modu** (şarj çekilirse telefona alarm bildirimi).

---

## Kurulum

1. [Releases](../../releases) sayfasından `DynamicIsland-Setup.exe` dosyasını indir.
2. Çalıştır → **Kur**. Yönetici izni gerekmez; `%LocalAppData%\Programs\DynamicIsland` içine kurulur.
3. İlk açılışta SmartScreen uyarısı çıkarsa: **Ek bilgi → Yine de çalıştır** (exe imzasız).

**Gereksinimler:** Windows 10 (2004 / 19041) veya Windows 11, x64. Ayrıca .NET kurmak gerekmez — kurulum kendi .NET'ini taşır.

**Kaldırma:** *Ayarlar → Uygulamalar → Dynamic Island → Kaldır* (ayarların da silinip silinmeyeceğini sorar).

---

## Kısayol tuşları

| Tuş | İşlev |
|---|---|
| `Alt + D` | Adayı aç / kapat |
| `Alt + M` | Fareyi adaya ışınla |
| `Alt + P` | Müziği oynat / duraklat |
| `Alt + K` | Minecraft AFK başlat / duraklat |
| `Alt + X` | Nişangahı aç / kapat |
| `Alt + O` | Ses çıkışı: kulaklık ⇄ hoparlör |
| `Ctrl + Alt + V` | Pano geçmişi |

Kapalı adanın üzerinde **fare tekerleği** → ses seviyesi. **Sağ tık** → konum seçici.

---

## iPhone'dan uzaktan kontrol

Varsayılan olarak **kapalıdır**; kapalıyken ne sunucu açılır ne de internete bir şey gönderilir.

### Kurulum
1. *Ayarlar → Uzaktan kontrol* → **Bu ağı ev ağım yap** → **Uzaktan kontrolü aç**.
2. iPhone kamerasıyla QR'ı okut → **Eşleştirme kodu iste** → adada çıkan 6 haneli kodu gir.
3. Safari → Paylaş → **Ana Ekrana Ekle** (uygulama gibi açılır).
4. (İsteğe bağlı) App Store'dan **ntfy** kur, ikinci QR'daki konuya abone ol → bildirimler ve doğrulama kodları.

### Panelde neler var?

| Bölüm | Ne yapar |
|---|---|
| Durum | Pil / şarj, ağ, kulaklık şarjı, zamanlayıcı, kütüphane modu |
| Bilgisayar | Kilitle · Uyku · Yeniden başlat · Kapat (onaylı) · Kütüphane modu |
| Müzik | Oynat/duraklat, önceki/sonraki, ses seviyesi, çıkış değiştir |
| Minecraft AFK | Başlat / duraklat / bitir, canlı istatistik |
| Ekran ve kontrol | Ekran görüntüsü, **canlı izleme (MJPEG, ~30 fps)**, **dokunarak kontrol** |
| Dosyalar | Kullanıcı klasörlerinde arama, resim önizleme, telefona indirme |
| Konum | Sadece istenince; Apple Haritalar'da açar |

### Dokunarak kontrol
**🖱 Kontrol**'e basınca telefona ntfy ile **6 haneli doğrulama kodu** gelir; kod girilince oturum açılır.

| Hareket | Bilgisayarda |
|---|---|
| Dokun | Sol tık |
| İki kez dokun | Çift tık (dosya/klasör açar) |
| Basılı tut | Sağ tık menüsü |
| Tek parmakla sürükle | İmleci gezdir |
| İki parmak | Yakınlaştır / kaydır |

Ayrıca: kaydırma, yazı gönderme, Enter / Esc / Tab / Alt+Tab / Win / Kopyala / Yapıştır / ok tuşları, tam ekran (yatay).

### Kütüphane modu
Bilgisayarı **kilitler, ekranı kapatır, uykuya girmesini engeller** ve:
- Şarj kablosu **çekilirse** → yüksek öncelikli bildirim,
- Ağ **değişir / kopar** → bildirim (bağlantı dönünce gönderilir),
- Belirli aralıkla (15/30/60 dk) durum raporu.

Bilgisayar **hiçbir zaman ses / alarm çalmaz** (kütüphane ortamı için bilinçli tercih). Kilit açılınca mod kendiliğinden kapanır.

ntfy'den komut: `PIN durum` · `PIN konum` · `PIN kilitle`

---

## Mimari

Uygulama .NET 8 ile yazıldı; arayüz XAML kullanılmadan **kodla kurulan WPF**. Tüm servisler `Hub` adlı merkezî statik sınıf üzerinden haberleşir (basit olay yayını: `Hub.Raise("battery")`, `Hub.Pop(...)`).

```mermaid
flowchart TB
    subgraph Windows
        SMTC[Medya kontrolleri<br/>SMTC]
        CoreAudio[Core Audio<br/>ses / oturumlar / ölçer]
        WinEvent[SetWinEventHook<br/>pencere olayları]
        Power[Güç / pil olayları]
        BT[Bluetooth aygıtları]
        Geo[Windows konumu]
    end

    subgraph Uygulama
        Hub((Hub<br/>durum + olaylar))
        Media[MediaService]
        Audio[AudioService]
        Head[HeadsetSvc]
        Weather[WeatherSvc]
        Mc[McAfk]
        Island[IslandWindow<br/>her monitörde bir tane]
        Settings[SettingsWindow]
        Remote[RemoteSvc<br/>yerel HTTP sunucu]
        Ntfy[NtfySvc]
        Lib[Library]
    end

    Phone[(iPhone paneli<br/>PWA)]
    NtfyCloud[(ntfy.sh)]

    SMTC --> Media --> Hub
    CoreAudio --> Audio --> Hub
    BT --> Head --> Hub
    WinEvent --> Hub
    Power --> Hub
    Geo --> Weather --> Hub
    Hub <--> Island
    Hub <--> Settings
    Hub <--> Mc
    Hub <--> Remote
    Remote <-->|yerel ağ, imzalı istekler| Phone
    Hub --> Lib --> Ntfy
    Ntfy <-->|sadece dışa bağlantı| NtfyCloud
    NtfyCloud --> Phone
```

### Bileşenler

| Sınıf | Görev |
|---|---|
| `Program` | Giriş noktası, tek örnek kilidi (mutex), DPI, `--uninstall` |
| `Settings` | JSON ayarları (`%AppData%\DynamicIsland\settings.json`) |
| `Theme`, `U` | Renk temaları ve arayüz yardımcıları |
| `Hub` | Merkez: zamanlayıcılar, kısayol tuşları, tepsi simgesi, pil/gizlilik/parlaklık, olay yayını, oyun algılama |
| `IslandWindow` | Adanın kendisi: kapalı / açılır bildirim / genişletilmiş / seçici durumları, animasyonlar, RGB halka, sekmeler |
| `CrosshairWindow` | Tıklama geçirgen nişangah penceresi |
| `McAfk` | Minecraft AFK: ekran örnekleme, Enderman bulma, nişan kontrolü, vuruş/yemek |
| `MediaService` | SMTC oturumları, albüm kapağı, şarkı sözleri (disk önbellekli) |
| `AudioService` | Ana ses, uygulama bazında ses, çıkış aygıtı değiştirme, seviye ölçer |
| `HeadsetSvc` | Bluetooth kulaklık şarjı + bağlan/kop izleyici |
| `WeatherSvc` | Open-Meteo hava durumu, Windows konumu / şehir |
| `SettingsWindow` | Kategorili ayar penceresi, anında uygulama |
| `StartupMgr` | Başlangıç uygulamaları (Run anahtarları + StartupApproved) |
| `RemoteSvc` | Minimal HTTP/1.1 sunucu, imza doğrulama, uç noktalar |
| `Capturer` | Ekran yakalama + JPEG, tekrar kullanılan bitmap'ler, değişmeyen kareyi atlama |
| `RemoteInput` | Telefondan fare/klavye (SendInput) |
| `Files` | Güvenli dosya arama / indirme / küçük resim |
| `NtfySvc` | ntfy bildirim gönderme + PIN'li komut dinleme |
| `Library` | Kütüphane modu |
| `RemotePanel` | Gömülü iPhone paneli (HTML/CSS/JS, saf JS SHA-256/HMAC) |
| `Uninstaller` | Kaldırma |
| `Native` | Win32 P/Invoke ve COM arayüzleri |

Kurulum sihirbazı Windows'ta hazır gelen .NET Framework 4.8 ile çalışır ve uygulamayı içinde taşır; kurulum dosyası deterministik derlenir, derleyen bilgisayara ait yol/kullanıcı bilgisi içermez.

### Ada durumları

```mermaid
stateDiagram-v2
    [*] --> Kapali
    Kapali --> Bildirim: ses / şarkı / şarj / zamanlayıcı…
    Bildirim --> Kapali: süre doldu
    Kapali --> Genis: tıkla / Alt+D (oyunda: fareyle üstüne gel)
    Genis --> Kapali: dışarı tıkla
    Kapali --> Secici: sağ tık
    Secici --> Kapali: konum seçildi
```

### Kullanılan Windows API'leri
WPF (kodla), WinRT **GlobalSystemMediaTransportControls**, **Core Audio** COM (`IMMDeviceEnumerator`, `IAudioEndpointVolume`, `IAudioMeterInformation`, `IAudioSessionManager2`, `IPolicyConfig`), `SetWinEventHook`, `SHQueryUserNotificationState`, `Windows.Devices.Enumeration`, `Windows.Devices.Geolocation`, `Windows.Networking.Connectivity`, `SetProcessInformation` (EcoQoS), `SendInput`, `ExitWindowsEx`, `SetThreadExecutionState`.

---

## Performans tasarımı

- **Olay odaklı:** sürekli yoklama yerine Windows olay kancaları (pencere, güç, ses, Bluetooth).
- **Oyunda dur:** hava durumu, gizlilik taraması, şarkı sözü indirme, kulaklık taraması oyun sırasında yapılmaz.
- **EcoQoS + bellek boşaltma** oyundayken; Server GC kapalı, eşzamanlı GC kapalı.
- **Animasyonlar** monitörün gerçek Hz'inde (Timeline.DesiredFrameRate), GPU hızlandırmalı.
- **Ekran örnekleme** tek BitBlt ile küçük bölgeden (Minecraft), canlı izlemede bitmap'ler tekrar kullanılır.
- Arka plan resmi ekran boyutuna küçültülerek **bir kez** yüklenir.

---

## Gizlilik ve internet kullanımı

Uygulamanın internete çıktığı **tüm** yerler:

| Ne | Nereye | Ne zaman | Not |
|---|---|---|---|
| Hava durumu | `api.open-meteo.com` | Saatte bir (kotalı ağda 3 saatte bir), oyunda hiç | Koordinat ~5 km'ye yuvarlanır |
| Şehir adı | `api.bigdatacloud.net` | Sadece konum değişince | |
| Konum (yedek) | `ipapi.co` | Windows konumu kapalıysa | IP tahmini kaydedilmez |
| Şarkı sözleri | `lrclib.net` | Şarkı başına **bir kez** | Diskte önbellek; oyunda hiç |
| Playlist adı | Spotify / YouTube oEmbed | Sadece playlist eklerken | |
| Ping | Seçtiğin adres | Sadece açıksan | |
| Bildirimler | `ntfy.sh` | Sadece uzaktan kontrol **açıksa** | Port açılmaz, dışa bağlantı |

- Tüm istekler **gzip/brotli sıkıştırmalı**.
- Telefon paneli (canlı ekran, dosyalar) **yerel ağda** kalır, internete çıkmaz.
- Telemetri, analitik, reklam **yok**.

---

## Güvenlik modeli

| Katman | Uygulama |
|---|---|
| Varsayılan kapalı | Uzaktan kontrol elle açılmadıkça sunucu yok, dış bağlantı yok |
| Sadece ev ağı | Sunucu yalnızca "ev ağı" olarak seçilen Wi-Fi'da açılır |
| Sadece yerel IP | 10.x / 172.16–31.x / 192.168.x dışından gelen bağlantı reddedilir |
| Eşleştirme | Kod sadece bilgisayar ekranında görünür; 5 yanlış denemede 5 dk kilit; kilitliyken eşleştirme yok; en fazla 3 telefon |
| İmzalı istekler | Anahtar eşleştirmeden sonra ağdan hiç geçmez; her istek **HMAC-SHA256** ile imzalı, zaman damgalı ve tek seferlik (tekrar oynatılamaz) |
| Saklama | Bilgisayarda anahtarın sadece SHA-256 özeti tutulur |
| Kontrol doğrulaması | Fare/klavye için ntfy ile gelen ayrı 6 haneli kod; 10 dk işlem yoksa oturum biter; kilitlenince tüm oturumlar kapanır |
| Görünürlük | Yeni eşleşmede ntfy uyarısı; kontrol sırasında adada turuncu uyarı |
| Dosya erişimi | Sadece kullanıcı klasörleri; AppData, .ssh, .git, gizli/sistem dosyaları ve şifre/anahtar dosyaları hariç |
| Acil kapatma | Tepsi menüsü → "Uzaktan kontrolü hemen kapat" |

> Panel yerel ağda HTTP kullanır (iOS'ta kendi imzalı sertifika zahmetli olduğu için); bu yüzden kimlik doğrulama TLS yerine istek imzalamaya dayanır.

---

## Veriler nerede saklanır?

| Yol | İçerik |
|---|---|
| `%AppData%\DynamicIsland\settings.json` | Tüm ayarlar |
| `%AppData%\DynamicIsland\lyrics\` | Şarkı sözü önbelleği |
| `%AppData%\DynamicIsland\error.log` | Hata günlüğü (256 KB'ı geçince sıfırlanır) |
| `%AppData%\DynamicIsland\bg_*` | Seçilen arka plan resmi |
| `%LocalAppData%\Programs\DynamicIsland\` | Kurulu uygulama |

Hiçbir veri bir sunucuya yüklenmez.

---

## Sık sorulanlar

**SmartScreen "bilgisayarınızı korudu" diyor.**
Exe imzasız olduğu için. *Ek bilgi → Yine de çalıştır*.

**Şarkı sözleri gelmiyor.**
Şarkı lrclib.net'te yoksa gösterilemez. Başlıktaki "(Official Video)", "Remastered", "feat." gibi ekler otomatik temizlenir.

**Hava durumu yanlış şehir.**
Windows konumunu aç (*Ayarlar → Gizlilik → Konum*) ya da *Ayarlar → Widget'lar → Şehir* alanına şehir yaz.

**ntfy kodu gelmiyor.**
ntfy uygulamasında ayarlardaki konuya abone olduğundan ve bildirim izni verdiğinden emin ol.

**Canlı izleme 60 fps değil.**
Panel ekranı JPEG olarak gönderir (~30 fps). Oyun akışı için Sunshine + Moonlight önerilir.

**Kütüphane modunda bilgisayar uyudu.**
Kapak kapanınca Windows uyur; kapağı açık bırak ya da *"kapak kapatılınca: hiçbir şey yapma"* (prizdeyken) ayarla.

---

## Kaynak kodu

Kaynak kodu şu an herkese açık değildir. Bu depo kurulum dosyası ([Releases](../../releases)) ve dokümantasyon içindir. Hata ve öneriler için [Issues](../../issues) bölümünü kullanabilirsin.

---

## Yol haritası

- [ ] Kod imzalama
- [ ] Otomatik güncelleme
- [ ] winget paketi
- [ ] İngilizce arayüz
- [ ] Telefondan bilgisayara dosya gönderme
- [ ] Pomodoro / odak modu

---

<div align="center">
Windows için ❤️ ile yapıldı
</div>
