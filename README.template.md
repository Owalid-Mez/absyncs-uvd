---
title: ABSyncs UVD — Unified Virtual Drive for Windows
product: ABSyncs
author: ouadfeul walid
company: ABSyncs Software
website: https://absyncs.xyz
---

<p align="center">
  <img src="logo.png" alt="ABSyncs Logo" width="88" />
</p>

<h1 align="center">ABSyncs Unified Virtual Drive (UVD)</h1>

<p align="center">
  <b>Combine Local SSDs, SMB NAS, NFSv3, FTP, SFTP, WebDAV, S3, Google Drive, OneDrive &amp; Dropbox into One Native Windows Drive Letter</b><br/>
  Available in <b>English</b>, <b>Français</b> &amp; <b>العربية (RTL)</b>.
</p>

<p align="center">
  <a href="https://github.com/Owalid-Mez/absyncs-uvd-installer/releases/download/v1.0.2/ABSyncs-UVD-Setup-1.0.2.exe">
    <img src="https://img.shields.io/badge/Download-v1.0.2%20Setup%20(41.28%20MB)-0ea5e9?style=for-the-badge&logo=windows" alt="Download ABSyncs UVD v1.0.2" />
  </a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-1e293b?style=for-the-badge" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Languages-EN%20%7C%20FR%20%7C%20AR-6366f1?style=for-the-badge" alt="EN FR AR" />
  <img src="https://img.shields.io/badge/Trial-14%20Days%20Free-10b981?style=for-the-badge" alt="14 Days Free Trial" />
</p>

<p align="center">
  🌐 <b>English</b> •
  <a href="README.fr.md">Français</a> •
  <a href="README.ar.md">العربية</a>
</p>

<p align="center">
  <a href="https://absyncs.xyz/#uvd">Official Website (absyncs.xyz)</a> •
  <a href="https://github.com/Owalid-Mez/absyncs-uvd-installer/releases/tag/v1.0.2">Release v1.0.2</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="#pricing--licensing">Pricing &amp; Activation</a>
</p>

---

## Download (`v1.0.2`)

| File | Description | Size | SHA-256 Checksum |
| --- | --- | --- | --- |
| [**`ABSyncs-UVD-Setup-1.0.2.exe`**](https://github.com/Owalid-Mez/absyncs-uvd-installer/releases/download/v1.0.2/ABSyncs-UVD-Setup-1.0.2.exe) | Unified Windows 10/11 x64 suite installer for ABSyncs UVD | `41.28 MB` | `9A31EA94BAAFDF6852D81263DADA5D3D65A515F207E6D4803E38FC41CB5FEE1A` |

**Verify installer integrity in PowerShell:**
```powershell
Get-FileHash .\ABSyncs-UVD-Setup-1.0.2.exe -Algorithm SHA256
```

> **Windows SmartScreen Note:** As an independent v1.0.2 release, Windows Defender SmartScreen may display a prompt on first launch. Click **`More info` → `Run anyway`** after verifying the SHA-256 hash.

---

The Windows CLI executable is included at `uvd/ABSyncs-UVD-CLI.exe`. See the [CLI Guide](docs/ABSyncs-UVD-CLI-Guide.md).

## Key Features

- **Multilingual UI (EN / FR / AR):** Instant language switching between **English**, **Français**, and **العربية** (with native Right-to-Left RTL layout) from the Dashboard, Tray menu, or installer.
- **Unified Virtual Drive (10 Backends — `U:`, `G:`, `P:`, ...):** Merge Local folders, SMB NAS shares, NFSv3 exports, FTP and SFTP servers, **WebDAV** (Nextcloud, ownCloud, Synology), **S3** buckets (AWS S3, R2, MinIO, Wasabi, B2), **Google Drive**, **OneDrive**, and **Dropbox** (OAuth 2.0 browser sign-in) into one Explorer drive letter — FTP connections are unencrypted and should only be used on trusted networks; starts clean and empty on first launch so you add only the destinations you choose.
- **Custom Virtual Disk Label:** Rename your mounted virtual drive directly from the Dashboard toolbar or Settings dialog.
- **Mirror Sync vs. Pool Mode (`Sync ON` / `Sync OFF`):**
  - **`Sync: ON (Mirror)`:** Automatically syncs files, folders, renames, and deletes across every online destination in the background.
  - **`Sync: OFF (Pool Mode)`:** Single-copy unified pool displaying combined capacity and routing writes to the **Fastest + Biggest Free Space** target.
- **Turbo Copy & Parallel Chunks:** Buffered asynchronous write-behind transfers, multi-stream chunked LAN sync, real-time `%` progress bar, and prioritized queue (small files sync first).
- **Circular Usage Chart:** Visualizes exact bytes stored and synced per destination side.
- **DPAPI Credential Security & Offline Ready:** Destination usernames, passwords, and SSH key passphrases are encrypted locally via Windows DPAPI (`CurrentUser`); runs cleanly on local/air-gapped LANs.

---

## Screenshots

| Dark interface | Light interface | Windows Explorer |
| --- | --- | --- |
| ![ABSyncs dark interface](screenshots/interface-dark.png) | ![ABSyncs light interface](screenshots/interface-light.png) | ![ABSyncs virtual drive in Windows Explorer](screenshots/windows-explorer.png) |

---
## Pricing & Licensing

Start with a **full-featured 14-day free trial**. After it expires, Free mode allows 1 virtual disk and 2 destinations.

| Plan | Price (USD) | Price (DZD) | Scope & Destinations |
| --- | --- | --- | --- |
| **Starter (Free)** | **$0** | **0 DZD** | **14 days unlimited**, then **2 active destinations** free forever |
| **Personal** *(1 PC)* | **$19 / year** | **4,500 DZD / year** | 1 virtual disk · up to 8 destinations |
| **UVD** *(Windows + Linux CLI/service)* | **$39 / year** | **9,500 DZD / year** | Unlimited virtual disks and destinations · one PC |

### How to Activate a License (Offline Request Flow)
1. Install and launch **ABSyncs UVD**, then click **`Trial / License`**.
2. Click **`Generate Request File (.absreq)...`** on the PC you want to license.
3. Send your `.absreq` file via Email (**[Walid.ouadfeul@gmail.com](mailto:Walid.ouadfeul@gmail.com)**) or call **`+213 541 12 05 39` (`0541 12 05 39`)** mentioning your chosen plan (**Personal** or **UVD**).
4. Upload the returned `.abslic` license file inside **ABSyncs UVD** — all destinations unlock immediately!

### CLI documentation
Read the [ABSyncs UVD CLI Guide](docs/ABSyncs-UVD-CLI-Guide.md) for command line and Linux service instructions.

For setup steps for each storage type, see the [ABSyncs UVD Destination Setup Guide](docs/ABSyncs-UVD-Destination-Setup-Guide.md).



---

## Support & Contact

- **Website:** [https://absyncs.xyz/#uvd](https://absyncs.xyz/#uvd)
- **Email:** [Walid.ouadfeul@gmail.com](mailto:Walid.ouadfeul@gmail.com)
- **Phone:** `+213 541 12 05 39` (`0541 12 05 39`) — [Call](tel:+213541120539)
- **Issues / Feedback:** [GitHub Issues](https://github.com/Owalid-Mez/absyncs-uvd-installer/issues)
- **Author:** ouadfeul walid — **ABSyncs Software** — Copyright © 2026











