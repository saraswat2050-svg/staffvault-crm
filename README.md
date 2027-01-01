# StaffVault CRM

An offline-first employee management app for small businesses and contractors
who manage staff attendance and payroll — built for the way site and office
teams in India actually work, with Excel sheets, weekly advances and
month-end settlements.

StaffVault CRM runs entirely on your own device. There is no server, no
account and no subscription: employee data stays on the computer or phone
where you enter it.

**Maintainer:** Neeraj Saraswat ([@saraswat2050-svg](https://github.com/saraswat2050-svg)) — saraswat2050@gmail.com

## Who it is for

- Contractors and small companies managing workers across one or more sites
- Supervisors who mark daily attendance and need month-end totals without
  spreadsheet errors
- Anyone currently tracking staff in Excel who wants attendance, advances
  and balances in one place

## Features

- **Employee records** — name, father's name, designation, site/division,
  contact and bank details, with search and profile view
- **Daily attendance** — mark Present / Absent / Half-day / Leave (P/A/H/L),
  including day and night shifts
- **Excel import** — one Excel/CSV import brings in employees together with
  their attendance; the month is auto-detected and re-importing does not
  create duplicates
- **Kharchi & Advance** — record weekly kharchi (expenses) and salary
  advances against each employee
- **Mandays** — automatic manday calculation from attendance (8 hours = 1
  manday), with overtime tracked separately
- **Summary / Balance** — per-employee summary with rate, earnings, advances
  and final balance, plus a bank payment list
- **ID cards** — generate employee ID cards from the same records
- **Passcode & View Only mode** — only the passcode holder can edit; View
  Only users can search and view but cannot mark, export, back up or print
- **Backup & restore** — export a backup file and restore it on another
  device; upgrades install over the old version and keep existing data
- **Fully offline** — works without internet once installed

## How to run

| Path | What it is |
| --- | --- |
| `app/StaffVault_CRM.html` | Main app (desktop) — open it in a browser, no install needed |
| `app/StaffVault_CRM_Mobile.html` | Mobile version of the app |
| `app/StaffVault_CRM_Lite.html` | Lite version (smaller file, same data format) |
| `docs/` | Install instructions for the Windows EXE and Android APK |

The quickest way to try it: download `app/StaffVault_CRM.html` and open it in
any modern browser. To import your existing staff list, use the
**Import Excel/CSV** option inside the app.

Windows (EXE) and Android (APK) installers are distributed as GitHub Release
assets rather than committed to this repository, because they are large
binary files. Installers upgrade in place — install over any earlier
version and your existing data and passcode are preserved.

## Data & privacy

- Employee data lives on the device (browser local storage / app storage),
  never in this repository and never on a server.
- Backup files, ID-card packs and employee documents must **never** be
  committed here. The `.gitignore` in this repository blocks common data
  file types, but please double-check before contributing.

## Contributing

Issues and pull requests are welcome. If you use StaffVault CRM for your
team and hit a problem, open an issue describing what happened and which
version you are running.

## License

MIT — see [LICENSE](LICENSE).
