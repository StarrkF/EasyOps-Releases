# EasyOps v1.1.2 — Security Report

Security and integrity checks performed automatically during this release build.

## Build Integrity

- **Build system:** GitHub Actions
- **Release tag:** `v1.1.2`
- **Release date:** 2026-12-24

## Antivirus Scanning

| Platform | File | Microsoft Defender | ClamAV | Manual VirusTotal Check |
| :--- | :--- | :--- | :--- | :--- |
| Windows (x64) | `EasyOps_1.1.2_x64-setup.exe` | PASSED | PASSED | [Check hash](https://www.virustotal.com/gui/file/1c1b194a02747e1520a794752fcad28111fb504262e194a0f62ba793265f5737) |
| macOS (Apple Silicon) | `EasyOps_1.1.2_aarch64.dmg` | N/A | PASSED | [Check hash](https://www.virustotal.com/gui/file/98b9d72084c3a7fb56497f66774407f360774decb75c703b2f1eef5552d6e55c) |

> VirusTotal links open the hash lookup page directly. You can also upload a file manually at [VirusTotal Upload](https://www.virustotal.com/gui/home/upload).

## File Integrity (SHA-256)

```text
98b9d72084c3a7fb56497f66774407f360774decb75c703b2f1eef5552d6e55c  ./EasyOps_1.1.2_aarch64.dmg
1c1b194a02747e1520a794752fcad28111fb504262e194a0f62ba793265f5737  ./EasyOps_1.1.2_x64-setup.exe
```

## Important

Antivirus scans and checksums provide additional verification but do not guarantee that software is malware-free.

---

## Microsoft Defender Log

```text
# Microsoft Defender Scan Report

- File: EasyOps_1.1.2_x64-setup.exe
- Scanner: Microsoft Defender Antivirus
- Scan date (UTC): 2026-12-24 19:54:17
- Result: PASSED
- Detections: 0
```

## ClamAV Log

```text
# ClamAV Scan Summary

- Scanner: ClamAV 1.5.5/28221/Thu Dec 24 06:26:25 2026
- Files scanned: Windows (.exe), macOS (.dmg)
- Result: PASSED
- Detections: 0
```
