# saha-billing-updates

Update feed for the **Saha Billing** desktop app (Saha Silai Machine Works).
This repository holds only the app installer — no bills, customers or other business data.

- `latest.json` — the newest version, its pieces, size and SHA-256 checksum.
- `<version>/Saha-Billing-Setup-<version>.exe.part0, .part1 …` — the installer split into pieces under 100 MB
  (GitHub's file limit). The app downloads them, joins them and checks the checksum before installing.

To install by hand, download all parts of one version and join them (Windows: `copy /b a.part0 + a.part1 Saha-Billing-Setup.exe`).
