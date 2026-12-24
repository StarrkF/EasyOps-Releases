# EasyOps Security & Verification

[English](#english) | [Türkçe](#türkçe)

---

## English

Automated security, malware, and integrity checks performed on every **EasyOps** release, alongside the application's built-in security controls.

### Automated Release Pipeline Checks

- **Microsoft Defender Antivirus (Windows Runner):** Scans the compiled Windows installer (`.exe`) with updated signatures before publishing.
- **ClamAV (Linux Runner):** Scans all release installers (`.exe`, `.dmg`) after artifact collection.
- **SHA-256 Checksums:** Generates `SHA256SUMS.txt` for every installer so downloads can be verified locally.
- **Public Security Archive:** Stores per-release scan logs and checksums under [security/README.md](./security/README.md).

### Application Security Architecture

- **OS-Native Credential Storage:** Passwords and SSH private keys are stored in Windows Credential Manager / macOS Keychain — never as plain text on disk.
- **TOFU Host Key Verification:** Verifies SSH server fingerprints on first connection and blocks unexpected key changes (MITM protection).
- **Sandboxed Desktop Runtime:** Built on **Tauri v2 + Rust** with strict CSP and an authenticated loopback-only WebSocket bridge.
- **Least-Privilege Operations:** Database connections run over SSH tunnels without exposing public DB ports, and privileged actions use scoped `psm-helper` sudo commands.

### Latest Release Scan Results (v1.1.2)

- **Release Date (UTC):** 2026-12-24
- **Detailed Report:** [security/v1.1.2/SECURITY-REPORT.md](./security/v1.1.2/SECURITY-REPORT.md) · [Latest Report](./security/LATEST.md) · [Full Archive](./security/README.md)

| Platform | File | Microsoft Defender | ClamAV | VirusTotal |
| :--- | :--- | :--- | :--- | :--- |
| Windows (x64) | `EasyOps_1.1.2_x64-setup.exe` | PASSED | PASSED | [Check hash](https://www.virustotal.com/gui/file/1c1b194a02747e1520a794752fcad28111fb504262e194a0f62ba793265f5737) |
| macOS (Apple Silicon) | `EasyOps_1.1.2_aarch64.dmg` | N/A | PASSED | [Check hash](https://www.virustotal.com/gui/file/98b9d72084c3a7fb56497f66774407f360774decb75c703b2f1eef5552d6e55c) |

#### SHA-256 Checksums

```text
98b9d72084c3a7fb56497f66774407f360774decb75c703b2f1eef5552d6e55c  ./EasyOps_1.1.2_aarch64.dmg
1c1b194a02747e1520a794752fcad28111fb504262e194a0f62ba793265f5737  ./EasyOps_1.1.2_x64-setup.exe
```

#### Verify Your Download

**Windows (PowerShell):**
```powershell
Get-FileHash .\EasyOps_1.1.2_x64-setup.exe -Algorithm SHA256
```

**macOS:**
```bash
shasum -a 256 EasyOps_1.1.2_aarch64.dmg
```

---

## Türkçe

Her **EasyOps** sürümünde otomatik çalıştırılan güvenlik, zararlı yazılım ve bütünlük kontrolleri ile uygulamanın temel güvenlik mimarisi aşağıda özetlenmiştir.

### Otomatik Sürüm Kontrolleri

- **Microsoft Defender Antivirus (Windows Runner):** Derlenen Windows kurulum dosyasını (`.exe`) güncel imzalarla yayımlama öncesinde tarar.
- **ClamAV (Linux Runner):** Tüm kurulum dosyalarını (`.exe`, `.dmg`) derleme sonrası tarar.
- **SHA-256 Özetleri:** İndirilen dosyaların bütünlüğünü doğrulamak için `SHA256SUMS.txt` dosyasını üretir.
- **Genel Güvenlik Arşivi:** Her sürümün tarama logları ve özetleri [security/README.md](./security/README.md) altında arşivlenir.

### Uygulama Güvenlik Mimarisi

- **İşletim Sistemi Kasası:** Parolalar ve SSH private key'ler diske düz metin yazılmaz; Windows Credential Manager / macOS Keychain üzerinde saklanır.
- **TOFU Host Key Doğrulaması:** İlk bağlantıda SSH parmak izini kaydeder, beklenmedik değişikliklerde bağlantıyı engeller (MITM koruması).
- **İzole Masaüstü Çalışma Zamanı:** **Tauri v2 + Rust** altyapısı, sıkı CSP politikası ve yalnızca loopback üzerinde kimlik doğrulamalı WebSocket köprüsü kullanır.
- **Minimum Yetki Prensibi:** Veritabanı erişimleri port açmadan SSH tüneli üzerinden yapılır; yetkili işlemler sınırlı `psm-helper` sudo kurallarıyla yürütülür.

### Son Sürüm Tarama Sonuçları (v1.1.2)

- **Sürüm Tarihi (UTC):** 2026-12-24
- **Detaylı Rapor:** [security/v1.1.2/SECURITY-REPORT.md](./security/v1.1.2/SECURITY-REPORT.md) · [Son Rapor](./security/LATEST.md) · [Tüm Arşiv](./security/README.md)

| Platform | Dosya | Microsoft Defender | ClamAV | VirusTotal |
| :--- | :--- | :--- | :--- | :--- |
| Windows (x64) | `EasyOps_1.1.2_x64-setup.exe` | PASSED | PASSED | [Hash kontrol](https://www.virustotal.com/gui/file/1c1b194a02747e1520a794752fcad28111fb504262e194a0f62ba793265f5737) |
| macOS (Apple Silicon) | `EasyOps_1.1.2_aarch64.dmg` | N/A | PASSED | [Hash kontrol](https://www.virustotal.com/gui/file/98b9d72084c3a7fb56497f66774407f360774decb75c703b2f1eef5552d6e55c) |

#### SHA-256 Özetleri

```text
98b9d72084c3a7fb56497f66774407f360774decb75c703b2f1eef5552d6e55c  ./EasyOps_1.1.2_aarch64.dmg
1c1b194a02747e1520a794752fcad28111fb504262e194a0f62ba793265f5737  ./EasyOps_1.1.2_x64-setup.exe
```

#### İndirmeyi Doğrulayın

**Windows (PowerShell):**
```powershell
Get-FileHash .\EasyOps_1.1.2_x64-setup.exe -Algorithm SHA256
```

**macOS:**
```bash
shasum -a 256 EasyOps_1.1.2_aarch64.dmg
```
