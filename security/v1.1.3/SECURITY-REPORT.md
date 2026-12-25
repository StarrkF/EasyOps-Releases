# EasyOps v1.1.3 — Security Report

Security and integrity checks performed automatically during this release build.

## Build Integrity

- **Build system:** GitHub Actions
- **Release tag:** `v1.1.3`
- **Release date:** 2026-12-25

## Antivirus Scanning

| Platform | File | Microsoft Defender | ClamAV | Manual VirusTotal Check |
| :--- | :--- | :--- | :--- | :--- |
| Windows (x64) | `EasyOps_1.1.3_x64-setup.exe` | PASSED | PASSED | [Check hash](https://www.virustotal.com/gui/file/7785c71a6c294e2df269eff96b583f3b709dc810d8f8b4e1ee0afd90fba7b260) |
| macOS (Apple Silicon) | `EasyOps_1.1.3_aarch64.dmg` | N/A | PASSED | [Check hash](https://www.virustotal.com/gui/file/07522f0cc28dc0d9aac4a33bccda4a5caafeb28c8237d853044b21087855c439) |

> VirusTotal links open the hash lookup page directly. You can also upload a file manually at [VirusTotal Upload](https://www.virustotal.com/gui/home/upload).

## File Integrity (SHA-256)

```text
07522f0cc28dc0d9aac4a33bccda4a5caafeb28c8237d853044b21087855c439  ./EasyOps_1.1.3_aarch64.dmg
7785c71a6c294e2df269eff96b583f3b709dc810d8f8b4e1ee0afd90fba7b260  ./EasyOps_1.1.3_x64-setup.exe
```

## Important

Antivirus scans and checksums provide additional verification but do not guarantee that software is malware-free.

---

## Microsoft Defender Log

```text
# Microsoft Defender Scan Report

- File: EasyOps_1.1.3_x64-setup.exe
- Scanner: Microsoft Defender Antivirus
- Scan date (UTC): 2026-12-25 15:27:06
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
