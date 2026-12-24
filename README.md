# EasyOps

[English](#english) | [Türkçe](#türkçe)

![EasyOps — Modern Server & Infrastructure Management](./screenshots/01-hero-banner.jpg)

---

## English

**EasyOps** is a cross-platform desktop application (Windows & macOS) for managing Linux VPS and dedicated servers from a single, secure workspace—no browser tabs or manual CLI juggling required.

> This repository distributes compiled official release binaries (**Releases**) only.

### Download (Latest Release)

| Platform | Architecture | Download |
|---|---|---|
| **Windows** | x64 (`exe` installer) | [EasyOps_1.1.2_x64-setup.exe](https://github.com/StarrkF/EasyOps-Releases/releases/download/v1.1.2/EasyOps_1.1.2_x64-setup.exe) |
| **macOS** | Apple Silicon (`arm64` `dmg`) | [EasyOps_1.1.2_aarch64.dmg](https://github.com/StarrkF/EasyOps-Releases/releases/download/v1.1.2/EasyOps_1.1.2_aarch64.dmg) |

See all versions and release notes on the [Releases](https://github.com/StarrkF/EasyOps-Releases/releases) page.

### Key Features

- **SSH Connection Manager:** Multi-server profiles with private key, password, or SSH Agent auth and instant server switching.
- **Dashboard & Resource Monitor:** Live CPU, RAM, Disk, and Network area/donut charts, per-app process breakdown, and `TERM`/`KILL` actions.
- **Interactive SSH Terminal:** Multi-tab real PTY shell powered by `xterm.js` with copy/paste and `sudo` support.
- **Docker & Nginx Managers:** Manage containers, images, volumes, Compose projects, and Nginx configs with `nginx -t` validation and safe reload.
- **Database Manager:** PostgreSQL & MySQL browser, read-only-first SQL editor, CSV/Excel export, and backup/restore over SSH tunnels.
- **File Manager & Log Center:** SFTP explorer, inline code editor with automatic `.bak` backups, archive/binary downloads, and live log streaming.
- **Ops Tools:** Git deployments, file backups, SSL expiry & cron management, disk analyzer, open ports, and audit history.
- **Polished UX:** Dark/Light/System themes, accent colors, font scaling, bilingual UI (**TR / EN**), `Ctrl/⌘ + K` command palette, and built-in **User Guide (`F1`)**.

### Security Highlights

- **OS-Native Credential Storage:** Passwords and private keys live in Windows Credential Manager / macOS Keychain—never plain text on disk.
- **TOFU Host Key Verification:** Verifies SSH fingerprints and blocks unexpected changes (MITM protection).
- **Sandboxed Desktop Architecture:** Built with **Tauri v2 + Rust** (native OS webview, strict CSP, and an authenticated loopback-only WebSocket bridge).
- **Least-Privilege Operations:** SSH-tunneled database access (no public DB ports) and scoped `psm-helper` sudo support.
- **Automated Release Verification:** Every release is scanned with Microsoft Defender and ClamAV and published with SHA-256 checksums — see [SECURITY.md](./SECURITY.md) and the [Security Archive](./security/README.md).

### Screenshots

#### Live Dashboard
![EasyOps Dashboard](./screenshots/02-dashboard.png)

#### CPU & RAM Resource Monitor
![EasyOps Resource Monitor](./screenshots/03-resource-monitor.png)

#### Remote File Manager & Code Editor
![EasyOps File Manager](./screenshots/04-file-manager.png)

#### Interactive SSH Terminal
![EasyOps SSH Terminal](./screenshots/05-terminal.png)

### Installation & Upgrade Notes (Unsigned Builds)

- **Windows:** Run `EasyOps_1.1.2_x64-setup.exe`. If SmartScreen appears, click **More info → Run anyway**. When upgrading, the installer asks if you want to remove any previous version first (your server profiles and keyring credentials are preserved).
- **macOS (Apple Silicon):** Open `EasyOps_1.1.2_aarch64.dmg` and drag **EasyOps** to **Applications** (choose **Replace** when upgrading). If macOS warns on first launch, run:
  ```bash
  xattr -cr "/Applications/EasyOps.app"
  ```

---

## Türkçe

**EasyOps**, Linux VPS ve dedicated sunucularınızı tek bir güvenli masaüstü uygulamasından (Windows & macOS) yönetmenizi sağlar; tarayıcı sekmeleri veya sürekli terminal penceresi açma ihtiyacını ortadan kaldırır.

> Bu depo yalnızca uygulamanın derlenmiş son sürümlerini (**Releases**) dağıtmak için kullanılır.

### İndir (Son Sürüm)

| Platform | Mimari | İndirme |
|---|---|---|
| **Windows** | x64 (`exe` kurulum) | [EasyOps_1.1.2_x64-setup.exe](https://github.com/StarrkF/EasyOps-Releases/releases/download/v1.1.2/EasyOps_1.1.2_x64-setup.exe) |
| **macOS** | Apple Silicon (`arm64` `dmg`) | [EasyOps_1.1.2_aarch64.dmg](https://github.com/StarrkF/EasyOps-Releases/releases/download/v1.1.2/EasyOps_1.1.2_aarch64.dmg) |

Tüm sürümler ve sürüm notları için [Releases](https://github.com/StarrkF/EasyOps-Releases/releases) sayfasını ziyaret edin.

### Öne Çıkan Özellikler

- **SSH Bağlantı Yöneticisi:** Private key, parola veya SSH Agent desteğiyle çoklu sunucu profili ve anlık geçiş.
- **Dashboard & Kaynak İzleyici:** Canlı CPU, RAM, Disk ve Ağ grafikleri, uygulama bazlı tüketim analizi ve `TERM`/`KILL` yönetimi.
- **İnteraktif SSH Terminali:** `xterm.js` tabanlı çok sekmeli gerçek PTY shell, kopyala/yapıştır ve `sudo` desteği.
- **Docker & Nginx Yönetimi:** Container, image, volume, Compose projeleri ve `nginx -t` doğrulamalı güvenli Nginx düzenleme/reload.
- **Veritabanı Yöneticisi:** SSH tüneli üzerinden PostgreSQL ve MySQL gezgini, salt okunur korumalı SQL editörü, CSV/Excel dışa aktarma ve yedekleme.
- **Dosya Yöneticisi & Log Merkezi:** SFTP gezgini, otomatik `.bak` yedekli kod editörü, arşiv/ikili dosya indirme ve canlı log takibi.
- **Ops Araçları:** Git deployment, dosya yedekleme, SSL bitiş tarihi ve cron yönetimi, disk analizi, açık portlar ve işlem (audit) geçmişi.
- **Modern Arayüz:** Koyu/Aydınlık/Sistem temaları, vurgu rengi ve yazı boyutu ayarları, **TR / EN** dil desteği, `Ctrl/⌘ + K` komut paleti ve dahili **Kullanım Kılavuzu (`F1`)**.

### Güvenlik Vurguları

- **İşletim Sistemi Kasası:** Şifre ve SSH anahtarları diske düz metin yazılmaz; Windows Credential Manager / macOS Keychain üzerinde saklanır.
- **TOFU Host Key Doğrulaması:** SSH parmak izlerini kontrol eder ve beklenmedik değişikliklerde bağlantıyı engeller (MITM koruması).
- **İzole Masaüstü Mimarisi:** **Tauri v2 + Rust** tabanlı yerel masaüstü mimarisi, sıkı CSP politikası ve yalnızca loopback üzerinde kimlik doğrulamalı WebSocket köprüsü.
- **Minimum Yetki Prensibi:** Veritabanı portlarını internete açmadan SSH tüneli üzerinden bağlantı ve sınırlı yetkili `psm-helper` sudo desteği.
- **Otomatik Sürüm Doğrulama:** Her sürüm Microsoft Defender ve ClamAV ile taranır, SHA-256 özetleriyle yayımlanır — bkz. [SECURITY.md](./SECURITY.md) ve [Güvenlik Arşivi](./security/README.md).

### Ekran Görüntüleri

#### Canlı Dashboard
![EasyOps Dashboard](./screenshots/02-dashboard.png)

#### CPU & RAM Kaynak İzleyici
![EasyOps Kaynak İzleyici](./screenshots/03-resource-monitor.png)

#### Uzak Dosya Yöneticisi & Kod Editörü
![EasyOps Dosya Yöneticisi](./screenshots/04-file-manager.png)

#### İnteraktif SSH Terminali
![EasyOps SSH Terminali](./screenshots/05-terminal.png)

### Kurulum & Güncelleme Notları (İmzasız Sürümler)

- **Windows:** `EasyOps_1.1.2_x64-setup.exe` dosyasını çalıştırın. SmartScreen çıkarsa **Ek bilgi → Yine de çalıştır** seçin. Güncelleme sırasında eski sürüm algılanırsa kurulum sihirbazı önce kaldırmayı sorar (sunucu profilleriniz ve kasa kayıtlarınız korunur).
- **macOS (Apple Silicon):** `EasyOps_1.1.2_aarch64.dmg` dosyasını açıp **EasyOps** uygulamasını **Applications** klasörüne sürükleyin (güncellemede **Değiştir** seçin). İlk açılışta uyarı çıkarsa Terminal'de çalıştırın:
  ```bash
  xattr -cr "/Applications/EasyOps.app"
  ```
