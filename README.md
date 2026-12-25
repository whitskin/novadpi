# NovaDPI

**Windows için DPI aşma aracı · A DPI circumvention tool for Windows**

[Türkçe](#türkçe) · [English](#english) · [İndir / Download](https://github.com/whitskin/novadpi/releases/latest)

---

## Türkçe

NovaDPI, [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI) motorunu tek tıkla kullanmanı sağlayan, Rust ile yazılmış bir arayüzdür. DPI ile engellenen sitelere erişmeye yardımcı olur.

### Özellikler

- Tek tıkla bağlanma ve hazır DPI profilleri
- Çalışan ayarı bulan otomatik tarama
- Şifreli Windows DNS (Cloudflare, Google, Quad9, AdGuard) ve eski DNS'i geri yükleme
- Erişim testi, tek site sorgulama, DNS hız testi ve gecikme grafiği
- Kayıtlı profiller, zamanlayıcı, tanılama raporu
- Windows ile başlatma ve açılışta otomatik bağlanma
- Açılışta otomatik güncelleme
- Türkçe, İngilizce ve Almanca arayüz; açık ve koyu tema

### Kurulum

1. [Son sürümden](https://github.com/whitskin/novadpi/releases/latest) `NovaDPI.exe` dosyasını indir.
2. Çalıştır ve yönetici iznini onayla.
3. **Bağlan** düğmesine bas. Site açılmazsa **Otomatik ayar bul** seçeneğini dene.

İlk bağlantıda GoodbyeDPI resmi GitHub sayfasından indirilir. Gereksinimler: Windows 10/11 (64 bit) ve Edge veya Chrome.

### Kaynaktan derleme

[Rust](https://rustup.rs) kurulu olmalı. `derle.bat` dosyasını çalıştır.

### Bilmen gerekenler

- IP adresinden engellenen siteler açılmaz; bunun için VPN gerekir.
- NovaDPI bir VPN değildir, IP adresini gizlemez.
- Bazı anti-cheat yazılımları WinDivert sürücüsüne takılabilir. Böyle oyunlardan önce programı kapat.
- Antivirüs WinDivert için uyarı verebilir. Dosyaları yalnızca resmi kaynaklardan indir.
- Exe imzalı olmadığı için Windows SmartScreen uyarı gösterebilir.
- DNS sorunu yaşarsan Windows ağ ayarlarından DNS'i **Otomatik** yap.

---

## English

NovaDPI is a Rust front end that runs the [GoodbyeDPI](https://github.com/ValdikSS/GoodbyeDPI) engine with one click. It helps you reach websites blocked by deep packet inspection (DPI).

### Features

- One-click connect with ready-made DPI profiles
- Automatic scan that finds a working setting
- Encrypted Windows DNS (Cloudflare, Google, Quad9, AdGuard) with restore of your previous DNS
- Access test, single-site check, DNS speed test and latency chart
- Saved profiles, disconnect timer, diagnostic report
- Start with Windows and connect on launch
- Automatic updates on launch
- Turkish, English and German interface; light and dark themes

Some log and error messages are currently in Turkish only.

### Installation

1. Download `NovaDPI.exe` from the [latest release](https://github.com/whitskin/novadpi/releases/latest).
2. Run it and approve the administrator prompt.
3. Press **Connect**. If a site does not load, try **Find settings automatically**.

GoodbyeDPI is downloaded from its official GitHub page on first connect. Requirements: Windows 10/11 (64-bit) and Edge or Chrome.

### Building from source

Install [Rust](https://rustup.rs), then run `derle.bat`.

### Good to know

- Sites blocked by IP address will not open; you need a VPN for those.
- NovaDPI is not a VPN and does not hide your IP address.
- Some anti-cheat software may object to the WinDivert driver. Close the app before playing those games.
- Antivirus tools may flag WinDivert. Download files from official sources only.
- The executable is unsigned, so Windows SmartScreen may show a warning.
- If DNS stops working, set DNS back to **Automatic** in Windows network settings.

---


Kullanım sorumluluğu kullanıcıya aittir.
Use at your own risk and follow the laws that apply to you.
