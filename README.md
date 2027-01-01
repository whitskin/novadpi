# NovaDPI

![Platform](https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-lightgrey)
![Rust](https://img.shields.io/badge/Rust-1.x-orange)
![Release](https://img.shields.io/github/v/release/whitskin/novadpi)
[![Downloads](https://img.shields.io/github/downloads/whitskin/novadpi/total)](https://github.com/whitskin/novadpi/releases)

Windows için, DPI (Deep Packet Inspection) tabanlı erişim engellerini aşmak üzere tasarlanmış, native masaüstü uygulamasıdır. Motor olarak [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI) (ValdikSS) kullanılır; NovaDPI bu motorun üzerinde pratik bir arayüz, otomatik ayar bulma, DNS yönetimi ve tanılama araçları sunar.

Uygulama tarayıcı kullanmaz: arayüz, uygulamanın kendi WebView2 penceresinde çalışır.

## Özellikler

### Bağlantı ve DPI profilleri

- **7 hazır profil:** Türkiye (önerilen), TTL 3, Otomatik TTL (Mod 5), Yanlış Sıra (Mod 6), Yanlış Sağlama (Mod 7), Karma (Mod 8) ve QUIC Engelli (Mod 9).
- **Uzman modu:** Pasif DPI, QUIC/HTTP3 ve Host başlığı müdahaleleri, HTTP/HTTPS parça boyutu, native ve ters sırada parçalama, sahte paket TTL yöntemi, yanlış sağlama/sıra seçenekleri ve büyük paket işleme.
- **Otomatik ayar bul:** Yönlendirme, DNS ve profilleri sırayla dener; en çok siteyi açan ayarı bulup kaydeder.
- **Tüm profilleri test et:** Her hazır profili tek tek dener, kaç hedefin açıldığını gösterir.
- **Motor sağlığı:** Motor sessizce kapanırsa son çıktıları günlüğe yazar; seçili ayar motoru düşürürse otomatik basit modla yeniden dener.
- **Otomatik yeniden bağlanma:** Motor beklenmedik şekilde kapanırsa (ayarlanabilir) yeniden başlatılır.
- **Tek tıkla düzelt:** Önce mevcut ayarı denenir; açılmazsa otomatik tarama ile en uygun ayar bulunur.
- **Sistem tepsisi:** Pencere kapalıyken bile tepsi simgesinden Bağlan/Kes, Pencereyi aç ve Kapat.
- **Ağ değişimi takibi:** Wi-Fi/ağ geçidi değişirse bağlantı otomatik tazelenir.

### DNS

- **Windows DNS (DoH ile):** Cloudflare, Google, Quad9 veya AdGuard. Uygulama, eski DNS'inizi yedekler ve bağlantı kesildiğinde geri yükler.
- **DNS yönlendirme:** Yandex (`:1253`) veya OpenDNS (`:5353`) üzerinden sorgu yönlendirme.
- **DNS hız testi:** Sunucuları ölçer; en hızlısını tek dokunuşla Windows DNS yapar.

### Test ve tanılama

- **Erişim testi:** Discord alt alanları ve Roblox dahil belirlediğiniz siteleri ölçer; hızlı site çipleriyle (Discord, YouTube, X, Roblox) tek dokunuşla sorgu yapar (bağlantı süresi + hata türü).
- **Medya yükleme testi:** Discord medya yüklemesinin ara sıra kopmasını yakalar.
- **Son test özeti:** Son testin sonucu ana kartta özetlenir (ör. "7/9 açık · 21:43").
- **Tanılama raporu:** Ayarlar, test sonuçları ve son günlük satırlarıyla tek tıkla kopyalanabilir rapor.
- **Gecikme grafiği ve istatistikler:** Bağlantı açıkken discord.com gecikmesi, başarılı ölçüm oranı, yeniden başlatma sayısı ve canlı süre.
- **Oturum geçmişi:** Günün toplam bağlantı süresi ve son oturumlar.
- **Zamanlayıcı:** 30 / 60 / 120 dakika sonra otomatik kesme.
- **Ağ onarımı:** Kapat, DNS'i geri yükle, önbelleği temizle.

### Otomasyon ve kişisel ayarlar

- **Profiller:** DPI + DNS ayarlarınızı isimle kaydedin, yükleyin veya silin.
- **Ayarları paylaş:** JSON olarak kopyalayın, başka bir bilgisayara yapıştırarak içe aktarın veya dosyaya kaydedip dosyadan yükleyin.
- **Taşınabilir mod:** Exe'nin yanına `portable.txt` koyun; tüm veriler (ayarlar, motor, WebView2) exe klasöründe tutulur.
- **Windows ile başlat** ve **açılınca otomatik bağlan**.
- **Pencereyi kapatınca arka planda çalış:** Pencere kapanır, koruma sürer.
- **Güncelleme denetimi:** GitHub Releases üzerinden SHA-256 doğrulamasıyla güvenli otomatik güncelleme. Güncelleme notları uygulama içindeki pencerede gösterilir.

### Arayüz

- **Tema:** Açık / Koyu / Otomatik (sistem).
- **Dil:** Türkçe, English, Deutsch, Русский veya sistem dili.
- Pencere boyutu ve konumu hatırlanır.
- **Günlük:** Arama, kopyalama, dosyaya indirme ve temizleme.
- **Kısayollar:** `Ctrl+Enter` bağlan/kes, `Ctrl+K` komut paleti, `Alt+1…4` sayfa değiştir, `?` kısayol yardımı.
- Pencere kapatıldığında (arka plan modu kapalıysa) motor ve DNS ayarları anında geri yüklenerek süreç tamamen sonlanır.

## Kurulum

### Kullanıcı kurulumu (önerilen)

1. [Releases](https://github.com/whitskin/novadpi/releases) sayfasından en son `NovaDPI-Setup.exe` dosyasını indirin.
2. Kurulumu çalıştırın (başlangıç menüsü ve masaüstü kısayolu seçenekleri sunulur).
3. Uygulamayı açın, **Bağlan**'a basın ve yönetici iznine onay verin.

Gereksinimler:

- Windows 10/11 (x64)
- [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/tr-tr/microsoft-edge/webview2/) (genelde yüklüdür, değilse uygulama sizi yönlendirir)
- İlk kullanımda motorun indirilmesi için internet bağlantısı

Program, kullanıcı klasörüne kurulur (`%LOCALAPPDATA%\Programs\NovaDPI`); verileri `%LOCALAPPDATA%\NovaDPI` altında tutar.

## Kullanım

1. **Bağlan** sekmesinde bir bağlantı profili seçin (çoğu ağda "Türkiye" veya "Otomatik TTL" yeterlidir).
2. Geniş güç düğmesiyle bağlantıyı başlatın. Durum kartı, profil ve DNS bilgisini gösterir.
3. Açılmayan bir site olursa **Otomatik ayar bul**'u çalıştırın; uygulama sizin için en uygun ayarı bulur.
4. **DPI** sekmesinde uzman ayarları, **DNS** sekmesinde Windows DNS ve yönlendirme seçenekleri bulunur. **Ayarlar** sekmesinde başlangıç davranışı, tema, dil, profiller ve günlük yer alır.

> İpucu: Discord gibi agresif engelli servislerde Mod 5 (Otomatik TTL) veya Uzman modu gerekebilir; "Otomatik ayar bul" sizin ağınız için en iyisini bulur.

## Kaldırma

NovaDPI, Denetim Masası / Ayarlar'daki kaldırma kaydından kaldırıldığında şunları temizler:

- Uygulama dosyaları ve verileri (ayarlar, profiller, motor)
- WebView2 verisi, jeton dosyası
- Windows başlangıç görevi (`NovaDPI-Rust`)
- WinDivert sürücüsü/servisi
- Eski sürümlerden kalan `%ProgramFiles%\NovaDPI` (veya `KalkanDPI`) klasörleri

Akıllı DNS kullanılıyorsa kaldırma öncesi uygulamadan bağlantıyı kesmeniz istenir; böylece DNS ayarınız geri yüklenir.

## Geliştiriciler için derleme

Önkoşullar: Rust (`rustup`), MSVC derleme araçları, Inno Setup 6 (kurulum paketi için).

```bat
derle.bat     :: NovaDPI.exe üretir (gerekirse MSVC araçlarını kurar)
kurulum.bat   :: NovaDPI-Setup.exe üretir (sürüm Cargo.toml'den alınır)
yayinla.bat   :: GitHub Release oluşturur ve kurulum paketini yükler (gh CLI gerekir)
```

Sürüm yükseltmek için `Cargo.toml` içindeki `version` alanını değiştirin; yayınlama betikleri sürümü buradan okur.

### Proje yapısı

| Dosya | Açıklama |
|---|---|
| `src/main.rs` | Yerel sunucu (127.0.0.1:47653), uygulama durumu ve pencere açılışı |
| `src/features.rs` | Motor indirme/hazırlama, DNS yönetimi, testler, profiller, otomatik tarama |
| `src/window.rs` | WebView2 uygulama penceresi |
| `src/update.rs` | GitHub Releases üzerinden güncelleme denetimi |
| `src/win.rs` | Windows API çağrıları (yükseltme, süreç işi, pencere) |
| `ui.html` | Arayüz (tek dosya HTML/CSS/JS) |
| `lang/` | Arayüz çevirileri (`tr` gömülü, `en`/`de`/`ru` JSON) |
| `setup.iss` | Inno Setup kurulum betiği |

## SSS

**Antivirüsüm uyarı veriyor.**
Motor ve WinDivert sürücüsü ağ trafiğine müdahale ettiği için bazı antivirüsler bunları işaretleyebilir. NovaDPI yalnızca resmî GoodbyeDPI sürümlerini indirir ve özet (SHA-256) doğrular. Yine de uyarıda bulunursanız dosyanın kaynağını kontrol edin; eksik sürücü dosyası varsa program bunu tespit edip yeniden indirir.

**Bağlan'a basınca motor hemen kapanıyor.**
Günlüğe bakın: güncel sürüm motorun kendi hata satırlarını ve çıkış kodunu yazar. Genelde sebep eksik/engellenmiş WinDivert dosyalarıdır; antivirüsün karantinasını kontrol edip motoru yeniden indirmeyi deneyin. Ayarlarınız motoru düşürüyorsa uygulama otomatik basit modla tekrar dener.

**İnternetim düzeldiğinde DNS'im geri gelmedi mi?**
Korumayı NovaDPI içinden kesin; orijinal DNS'iniz otomatik geri yüklenir. Kaldırma sırasında da bu kontrol edilir.

**Pencereyi kapatınca program arka planda çalışmaya devam ediyor.**
Bu, Ayarlar'daki "Pencereyi kapatınca arka planda çalış" seçeneği açıksa beklenen davranıştır. Tamamen kapatmak için seçeneği kapatın veya **Kapat ve çık**'ı kullanın.

## Teşekkür

- [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI) — ValdikSS ve katkıda bulunanları (motor)
- [wry](https://github.com/tauri-apps/wry) / [tao](https://github.com/tauri-apps/tao) — WebView2 penceresi altyapısı

---

NovaDPI, ağınızdaki engelleri aşmak için size araç sunar; bulunduğunuz ülkenin mevzuatını ve ağ kurallarını göz önünde bulundurun.
