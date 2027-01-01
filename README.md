# StaffVault CRM

Employee records, attendance and ID-card management for Dharm Eng. Pvt. Ltd., Mundra.

**Developer:** Neeraj Saraswat — saraswat2050@gmail.com

## What's in this repository

| Path | What it is |
| --- | --- |
| `app/StaffVault_CRM.html` | Main app (desktop) — employee records, attendance, bulk ID-card import; ID cards show in the card panel when an employee profile opens |
| `app/StaffVault_CRM_Mobile.html` | Mobile version of the app |
| `app/StaffVault_CRM_Lite.html` | Lite version (smaller file, same data format) |
| `docs/` | Install instructions for the Windows EXE and Android APK |

## Downloads (Releases)

- **Windows:** `StaffVault-CRM-Setup-v3.exe` — install over any earlier version; existing data is preserved.
- **Android:** `StaffVault-CRM.apk` — install over the old app; notes/data are preserved.

The EXE and APK are attached to the GitHub Release instead of being committed,
because they are large binary files.

## Data & privacy

- Employee data lives on the device (browser IndexedDB / local storage), not in this repository.
- Backup JSON files, ID-card packs and employee documents must **never** be committed here.
- This repository is private. Keep it that way.
