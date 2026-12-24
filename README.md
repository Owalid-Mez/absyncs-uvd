<p align="center">
  <img src="logo.png" alt="ABSyncs Logo" width="88" />
</p>

<h1 align="center">ABSyncs Unified Virtual Drive (UVD)</h1>

<p align="center">
  <b>Unify Local SSDs, SMB NAS, NFSv3, FTP, SFTP, WebDAV, S3-Compatible Storage, Google Drive &amp; Dropbox into Native Virtual Drives</b><br/>
  Windows 10/11 (GUI + CLI) &amp; Linux (FUSE3 + CLI + Web Dashboard) · <b>English</b>, <b>Français</b> &amp; <b>العربية (RTL)</b>
</p>

<p align="center">
  <a href="https://github.com/Owalid-Mez/absyncs-uvd/releases/download/V1.0.5/ABSyncs-UVD-Setup-1.0.5.exe">
    <img src="https://img.shields.io/badge/Download-v1.0.5%20Setup%20(41.67%20MB)-0ea5e9?style=for-the-badge&logo=windows" alt="Download ABSyncs UVD v1.0.5" />
  </a>
  <img src="https://img.shields.io/badge/Platform-Windows%2010%2F11%20%7C%20Linux-1e293b?style=for-the-badge" alt="Windows and Linux" />
  <img src="https://img.shields.io/badge/Languages-EN%20%7C%20FR%20%7C%20AR-6366f1?style=for-the-badge" alt="EN FR AR" />
  <img src="https://img.shields.io/badge/Trial-14%20Days%20Free-10b981?style=for-the-badge" alt="14 Days Free Trial" />
</p>

<p align="center">
  <a href="https://absyncs.xyz/product">Official Website</a> •
  <a href="DOWNLOADS.md">Download Links</a> •
  <a href="INSTALL.md">Installation</a> •
  <a href="RELEASE_NOTES.md">Release Notes</a> •
  <a href="#screenshots">Screenshots</a> •
  <a href="EULA.md">EULA</a>
</p>

---

## Overview

**ABSyncs UVD** delivers a multi-virtual-disk engine for **Windows** and **Linux** (including the embedded **ABSyncs Virtual Drive Kernel Driver**). Mount multiple isolated virtual drives simultaneously (for example `U:` / `/mnt/absyncs-work` in **Mirror Sync** mode alongside `V:` / `/mnt/absyncs-media` in **Combined Pool** mode) backed by:

- **Local Folders** (SSD / HDD / USB)
- **SMB / Windows Shares**
- **NFS v3 Exports**
- **SFTP (SSH)** & **FTP**
- **WebDAV / WebDAVS** (Nextcloud, ownCloud, Synology, Hetzner)
- **S3-Compatible Object Storage** (Amazon S3, Backblaze B2, Cloudflare R2, DigitalOcean Spaces, IDrive e2, Hetzner Object Storage, Storj, Wasabi, MinIO)
- **Google Drive** (`drive.file` scope) & **Dropbox** (OAuth 2.0 PKCE browser sign-in & headless CLI `cloud-auth`)

---

## Quick Links

| Document | Description |
| --- | --- |
| [**Download Links**](DOWNLOADS.md) | Official installer links, file sizes, and SHA-256 checksums |
| [**Installation Instructions**](INSTALL.md) | Windows Setup, Linux `.deb` / `.tar.gz`, `systemd`, and Web Dashboard |
| [**Release Notes (v1.0.5)**](RELEASE_NOTES.md) | What's new in v1.0.5 |
| [**Windows User Guide**](docs/ABSyncs-User-Guide.md) | Complete Windows Tray & Dashboard manual |
| [**Linux User Guide**](docs/ABSyncs-UVD-Linux-Guide.md) | Linux virtual drive setup, licensing, `systemd`, and Web Dashboard |
| [**CLI Guide**](docs/ABSyncs-UVD-CLI-Guide.md) | Cross-platform `absyncs-uvd` / `abs_cli.exe` command reference |
| [**Destination Setup Guide**](docs/ABSyncs-UVD-Destination-Setup-Guide.md) | Field-by-field setup for Local, SMB, NFS, FTP, SFTP, WebDAV, S3, Google Drive & Dropbox |
| [**End-User License Agreement**](EULA.md) | License terms, trial rules, and legal notices |

---

## Key Features

- **Unlimited Simultaneous Virtual Disks:** Configure independent virtual drives, each with its own Windows drive letter (`D:`–`Z:`) or Linux mount path (`/mnt/absyncs-*`), custom volume label, SQLite catalog, sync/pool mode, and destination list.
- **Mirror Sync vs. Pool Mode (`Sync ON` / `Sync OFF`):**
  - **`Sync: ON (Mirror)`:** Automatically replicates files, folders, renames, and deletes across every online destination in the background.
  - **`Sync: OFF (Pool Mode)`:** Single-copy unified pool displaying combined capacity and routing writes to the **Fastest + Biggest Free Space** target.
- **Turbo Copy & Parallel Chunks:** Buffered asynchronous write-behind transfers, multi-stream chunked LAN sync, real-time `%` progress bar, and circular usage analytics.
- **Linux Web Dashboard (`absyncs-uvd web`):** Built-in browser UI (`http://127.0.0.1:8765`) for managing disks, destinations, sync status, and offline `.absreq`/`.abslic` licensing on desktop or headless Linux servers.
- **Credential Security:** Secrets encrypted locally using **Windows DPAPI (`CurrentUser`)** or **AES-256-GCM** on Linux.

---

## System Requirements

| Component | Minimum | Recommended |
| --- | --- | --- |
| **OS (Windows)** | Windows 10 (64-bit) | Windows 10 / 11 (64-bit) |
| **OS (Linux)** | Debian / Ubuntu / x64 Linux (64-bit) | Debian 12+ / Ubuntu 22.04+ (64-bit) |
| **CPU** | 64-bit Dual-Core 1.6 GHz | 4+ Cores (for Turbo Copy & Parallel Chunks) |
| **RAM** | 2 GB | 4 GB+ (for large multi-disk sync queues) |
| **Disk Space** | 150 MB free + local catalog/cache | 1 GB+ free SSD space |
| **Network** | LAN / Internet for remote & cloud backends | Gigabit LAN / broadband |

---

## Screenshots

| Dashboard (Dark) | Dashboard (Light) | Windows Explorer |
| --- | --- | --- |
| ![Dashboard Dark](screenshots/dashboard-dark.png) | ![Dashboard Light](screenshots/dashboard-light.png) | ![Windows Explorer](screenshots/windows-explorer-drives.png) |

| Multiple Virtual Disks | Multiple Destinations | Storage View (Dark) |
| --- | --- | --- |
| ![Multiple Disks](screenshots/overview-multiple-disks.png) | ![Multiple Destinations](screenshots/storage-multiple-destinations.png) | ![Storage Dark](screenshots/storage-dark.png) |

---

## Pricing & Offline Licensing

Start with a **full-featured 14-day free trial**. After it expires, Free mode allows **1 virtual disk** and **2 destinations**.

| Plan | Price (USD) | Price (DZD) | Scope & Destinations |
| --- | --- | --- | --- |
| **Starter (Free)** | **$0** | **0 DZD** | **14 days unlimited**, then **2 active destinations** free forever (1 virtual disk) |
| **Personal** *(1 PC)* | **$19 / year** | **4,500 DZD / year** | 1 virtual disk · up to 8 destinations |
| **UVD** *(Windows + Linux)* | **$39 / year** | **9,500 DZD / year** | Unlimited virtual disks and destinations · per machine |

1. Open **ABSyncs UVD** → **Trial / License** → **Generate Request File (.absreq)...** (or run `absyncs-uvd license-request out.absreq` on Linux).
2. Send your `.absreq` file to **[Walid.ouadfeul@gmail.com](mailto:Walid.ouadfeul@gmail.com)** or call **`+213 541 12 05 39` (`0541 12 05 39`)**.
3. Activate with the returned `.abslic` file or `ABS1.` key.

---

## Support & Contact

- **Website:** [https://absyncs.xyz](https://absyncs.xyz)
- **Email:** [Walid.ouadfeul@gmail.com](mailto:Walid.ouadfeul@gmail.com)
- **Phone (Algeria):** `0541 12 05 39` (`+213 541 12 05 39`)
- **Author:** ouadfeul walid — Copyright © 2026 ABSyncs Software
