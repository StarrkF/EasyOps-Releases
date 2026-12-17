# Personal Server Manager

[English](#english) | [Türkçe](#türkçe)

![Personal Server Manager — Dark & Light Theme](./screenshots/01-dashboard-themes.png)

---

## English

**Personal Server Manager** is a cross-platform desktop application (Windows & macOS) for managing your Linux servers (VPS / dedicated) from a single, unified workspace.

> This repository distributes compiled official release binaries (**Releases**) only.

### Download (Latest Release)

| Platform | Architecture | Download Link |
|---|---|---|
| **Windows** | x64 (`exe` installer) | [Personal-Server-Manager-Setup-win-x64.exe](https://github.com/StarrkF/PersonalServerManager-Releases/releases/latest/download/Personal-Server-Manager-Setup-win-x64.exe) |
| **macOS** | Apple Silicon (`arm64` `dmg`) | [Personal-Server-Manager-mac-arm64.dmg](https://github.com/StarrkF/PersonalServerManager-Releases/releases/latest/download/Personal-Server-Manager-mac-arm64.dmg) |

Visit the [Releases](https://github.com/StarrkF/PersonalServerManager-Releases/releases) page to see all versions and release notes.

### Key Features

- **SSH Connection Manager:** Multi-server profiles, TOFU (Trust On First Use) host key verification, and OS-native credential storage
- **Live Server Monitoring & Terminal:** Real-time CPU/RAM/disk telemetry and built-in interactive SSH terminal
- **Nginx & Docker Management:** Site configuration editing, config test/reload, and container/compose management
- **Database Manager:** PostgreSQL & MySQL querying, table browsing, export, and backup/restore over SSH tunnels
- **File Manager & Log Center:** Remote file editing, search, live log streaming, and server ops utilities
- **Theme & UI Customization:** Dark, Light, and System themes, accent color presets, and adjustable font/density controls

### Screenshots

#### Live Dashboard (Dark & Light Themes)
![Dashboard — Dark & Light Themes](./screenshots/01-dashboard-themes.png)

#### Multi-Server Overview
![Multi-Server Overview](./screenshots/02-overview.png)

#### Docker Manager
![Docker Manager](./screenshots/03-docker.png)

#### Interactive SSH Terminal
![Interactive SSH Terminal](./screenshots/04-terminal.png)

#### Remote File Manager
![Remote File Manager](./screenshots/05-file-manager.png)

#### Theme & Appearance Settings
![Theme & Appearance Settings](./screenshots/06-appearance.png)

### Installation Notes (Unsigned Builds)

Because the installers are not yet signed with a paid Code Signing certificate, your operating system may display a security prompt on first launch:

#### Windows
1. Run `Personal-Server-Manager-Setup-win-x64.exe`.
2. If Windows SmartScreen displays *"Windows protected your PC"*, click **More info**.
3. Click **Run anyway** to proceed with installation.

#### macOS (Apple Silicon)
1. Open `Personal-Server-Manager-mac-arm64.dmg` and drag **Personal Server Manager** into your **Applications** folder.
2. If macOS warns that the app *"is damaged"* or *"cannot be verified"* on first launch, open Terminal and run:
   ```bash
   xattr -cr "/Applications/Personal Server Manager.app"
   ```
3. You can then launch the app normally.

---

## Türkçe

**Personal Server Manager**, Linux sunucularınızı (VPS / dedicated) tek bir masaüstü uygulamasından yönetmenizi sağlayan çapraz platform (Windows & macOS) masaüstü uygulamasıdır.

> Bu depo yalnızca uygulamanın derlenmiş son sürümlerini (**Releases**) dağıtmak için kullanılır.

### İndir (Son Sürüm)

| Platform | Mimari | İndirme Linki |
|---|---|---|
| **Windows** | x64 (`exe` kurulum) | [Personal-Server-Manager-Setup-win-x64.exe](https://github.com/StarrkF/PersonalServerManager-Releases/releases/latest/download/Personal-Server-Manager-Setup-win-x64.exe) |
| **macOS** | Apple Silicon (`arm64` `dmg`) | [Personal-Server-Manager-mac-arm64.dmg](https://github.com/StarrkF/PersonalServerManager-Releases/releases/latest/download/Personal-Server-Manager-mac-arm64.dmg) |

Tüm sürümleri ve sürüm notlarını görmek için [Releases](https://github.com/StarrkF/PersonalServerManager-Releases/releases) sayfasını ziyaret edin.

### Öne Çıkan Özellikler

- **SSH Bağlantı Yöneticisi:** Çoklu sunucu yönetimi, TOFU (Trust On First Use) host key doğrulama, işletim sistemi kasasında güvenli kimlik bilgisi saklama
- **Canlı Sunucu İzleme & Terminal:** Anlık CPU/RAM/disk metrikleri ve dahili interaktif SSH terminali
- **Nginx & Docker Yönetimi:** Site konfigürasyonu düzenleme, test/reload, container ve compose yönetimi
- **Veritabanı Yönetimi:** SSH tüneli üzerinden PostgreSQL ve MySQL sorgulama, dışa aktarma, yedekleme
- **Dosya Yöneticisi & Log Merkezi:** Uzak dosya düzenleme, arama, canlı log akışı ve operasyon araçları
- **Tema & Arayüz Özelleştirme:** Koyu, Aydınlık ve Sistem temaları, vurgu rengi seçenekleri ve yazı boyutu/yoğunluk ayarları

### Ekran Görüntüleri

#### Canlı Dashboard (Koyu & Aydınlık Tema)
![Dashboard — Koyu & Aydınlık Tema](./screenshots/01-dashboard-themes.png)

#### Çoklu Sunucu Genel Bakış (Multi-Server Overview)
![Multi-Server Overview](./screenshots/02-overview.png)

#### Docker Yöneticisi
![Docker Manager](./screenshots/03-docker.png)

#### İnteraktif SSH Terminali
![SSH Terminal](./screenshots/04-terminal.png)

#### Uzak Dosya Yöneticisi (File Manager)
![File Manager](./screenshots/05-file-manager.png)

#### Tema & Görünüm Ayarları
![Tema & Görünüm Ayarları](./screenshots/06-appearance.png)

### Kurulum Notları (İmzasız Sürümler İçin)

Uygulama henüz kod imzalama (Code Signing) sertifikası ile imzalanmadığı için ilk açılışta işletim sistemi güvenlik uyarısı gösterebilir:

#### Windows
1. `Personal-Server-Manager-Setup-win-x64.exe` dosyasını çalıştırın.
2. Windows SmartScreen *"Windows kişisel bilgisayarınızı korudu"* uyarısı gösterirse **Ek bilgi (More info)** bağlantısına tıklayın.
3. **Yine de çalıştır (Run anyway)** butonuna basarak kurulumu tamamlayın.

#### macOS (Apple Silicon)
1. `Personal-Server-Manager-mac-arm64.dmg` dosyasını açın ve **Personal Server Manager** uygulamasını **Applications** klasörüne sürükleyin.
2. İlk açılışta *"hasar görmüş / geliştirici doğrulanamıyor"* uyarısı alırsanız Terminal'i açıp şu komutu çalıştırın:
   ```bash
   xattr -cr "/Applications/Personal Server Manager.app"
   ```
3. Ardından uygulamayı normal şekilde açabilirsiniz.
