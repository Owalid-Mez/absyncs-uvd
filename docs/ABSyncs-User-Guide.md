---
title: ABSyncs — Complete User & Administrator Guide
product: ABSyncs
author: ouadfeul walid
company: ABSyncs Software
website: https://absyncs.xyz
copyright: Copyright © 2026 ABSyncs Software
---

# ABSyncs — Complete User & Administrator Guide

> **Languages:** 🌐 **English** | [Français (`ABSyncs-User-Guide.fr.md`)](ABSyncs-User-Guide.fr.md) | [العربية (`ABSyncs-User-Guide.ar.md`)](ABSyncs-User-Guide.ar.md)
>
> **Editable Documentation:** This Markdown file (`docs/ABSyncs-User-Guide.md`) is your master manual for **ABSyncs**. Edit any heading, table, description, or customization note directly in any text or Markdown editor (VS Code, Notepad++, Notepad, Obsidian, etc.). Run `.\build-release.ps1` afterward (or copy this file) to update the copy inside `release/`.
>
> **Author:** ouadfeul walid — **ABSyncs Software** ([https://absyncs.xyz](https://absyncs.xyz)) — Phone: **+213 541 12 05 39** (`0541 12 05 39`) — Email: `Walid.ouadfeul@gmail.com` — Copyright © 2026

---

## Table of Contents

1. [What Is ABSyncs?](#1-what-is-absyncs)
2. [Requirements & Launching Correctly](#2-requirements--launching-correctly)
3. [Operating Modes: Sync ON (Mirror) vs. Sync OFF (Pool Mode)](#3-operating-modes-sync-on-mirror-vs-sync-off-pool-mode)
4. [System Tray Icon & Context Menu (Every Item)](#4-system-tray-icon--context-menu-every-item)
5. [Dashboard Window — Every Section, Button & Graph](#5-dashboard-window--every-section-button--graph)
   - [5.1 Header & Status Badge](#51-header--status-badge)
   - [5.2 Alert Banner](#52-alert-banner)
   - [5.3 Toolbar Buttons & Controls (Full Reference)](#53-toolbar-buttons--controls-full-reference)
   - [5.4 Storage Destinations Table](#54-storage-destinations-table)
   - [5.5 Files Copied Per Side — Circle / Donut Graph](#55-files-copied-per-side--circle--donut-graph)
   - [5.6 Unified Namespace Summary & Live Percentage Progress Bar](#56-unified-namespace-summary--live-percentage-progress-bar)
   - [5.7 Background Sync Queue Table](#57-background-sync-queue-table)
   - [5.8 Activity Log Panel](#58-activity-log-panel)
6. [Add / Edit Storage Destination Dialog (Every Field)](#6-add--edit-storage-destination-dialog-every-field)
7. [Virtual Disk Label, Sync Mode & Turbo Copy Settings Dialog (Every Field)](#7-virtual-disk-label-sync-mode--turbo-copy-settings-dialog-every-field)
8. [About Dialog & Application Metadata](#8-about-dialog--application-metadata)
9. [Command-Line Interface (`uvs.exe`) & Tray Startup Flags](#9-command-line-interface-uvsexe--tray-startup-flags)
10. [Configuration File (`uvs.json`) Complete Reference](#10-configuration-file-uvsjson-complete-reference)
11. [Security & DPAPI Credential Encryption](#11-security--dpapi-credential-encryption)
12. [Under the Hood: Smart Placement, Turbo Copy, Parallel Chunks & Recovery](#12-under-the-hood-smart-placement-turbo-copy-parallel-chunks--recovery)
13. [Licensing, 14-Day Free Trial & Activation](#13-licensing-14-day-free-trial--activation)
14. [Troubleshooting Guide](#14-troubleshooting-guide)

---

## 1. What Is ABSyncs?

**ABSyncs UVD** combines multiple local, network, and cloud storage locations (**Local folders**, **Windows SMB/UNC shares**, **Linux NFSv3 exports**, **FTP and SFTP servers**, **WebDAV**, **S3-compatible object storage**, **Google Drive**, and **Dropbox**) into **one unified Windows virtual drive letter** (such as `G:`, `P:`, `U:`, or any free letter `D:`–`Z:`) using the native **ABSyncs Virtual Drive Engine**. On first launch, ABSyncs UVD opens with an empty destinations list — click **`+ Add Destination`** to add your first storage target.

Use the **Light mode / Dark mode** button in the dashboard header to switch themes. ABSyncs UVD saves your selection for the next launch.

Core capabilities:
- **Unified Namespace:** Files across all enabled destinations appear together inside one drive letter (`X:\`). Opening a file automatically reads from the fastest online copy with transparent failover.
- **Smart Placement:** New files are written once immediately to the best-scoring online destination instead of blocking writes across slow remote links.
- **Two Flexible Storage Modes:**
  - **Sync ON (Mirror Mode):** Automatically copies files across destinations in the background; pauses safely if a destination goes offline and catches up when it returns.
  - **Sync OFF (Pool Mode — Do Not Sync):** Stores each file once on the best **Fastest + Biggest Free Space** destination and presents the **combined space** across all online destinations.
- **Turbo Copy & Parallel Chunks:** Buffered async write-behind with file pre-allocation for Explorer copies, plus multi-stream parallel byte-range chunking over LAN/SMB & local drives and double-buffered pipelining over FTP/SFTP/NFS.
- **Zero-Plaintext Secret Storage:** Usernames, passwords, and SSH key passphrases are protected inside `uvs.json` using **Windows DPAPI (`CurrentUser`)**.

---

## 2. Requirements & Launching Correctly

### System Prerequisites
1. **Windows 10 / 11 (x64)** with **.NET 10 Desktop Runtime** (included in the self-contained installer).
2. **ABSyncs Virtual Drive Kernel Driver** (automatically bundled and installed silently by `ABSyncs-Setup.exe`).

### Important Windows UAC Rule (Non-Elevated Launch)
- **Always launch `ABSyncs.exe` normally (not "Run as Administrator").**
- On Windows, the virtual drive engine mounts a drive letter inside the caller's logon session. Launching `ABSyncs.exe` elevated (Admin) hides the virtual drive letter from standard (non-elevated) Windows Explorer, even though elevated shells see it.
- If launched elevated by mistake, ABSyncs displays a warning banner in the Dashboard and a tray balloon notification.

---

## 3. Operating Modes: Sync ON (Mirror) vs. Sync OFF (Pool Mode)

You can switch modes anytime without unmounting your virtual drive:

| Feature | **Sync: ON (Mirror Mode)** | **Sync: OFF (Pool Mode / Do Not Sync)** |
| --- | --- | --- |
| **Behavior on File Write** | Writes once to the fastest writable destination, then queues `UpsertFile` to copy to all other online/offline writable destinations in background. | Writes **single copy** only; **no background replication** tasks are created. |
| **Pre-Existing Files** | When `SyncDiscoveredExistingFiles = true`, missing files on other destinations are queued to mirror across all writable sides. | All destinations remain unified in the virtual drive while each file stays where it lives. |
| **Smart Placement Target** | Picks lowest-latency / fastest-throughput / closest online destination (`Local > SMB > NFS > WebDAV > FTP > SFTP > S3 > Google Drive / Dropbox`). | Combines **Speed + Largest Free Space**: small files (`< 32 MB`) go to the fastest destination; large copies (`>= 32 MB`) and low-headroom writes automatically shift to the destination with the most free space. |
| **Windows Explorer Size** | Bounded by the **smallest** online writable destination (`Min`), since every file must fit on all mirrors. | Reports the **combined pool size** (`Sum`) of all online writable destinations. |
| **Switching Mode Effect** | Immediately scans local fast backends and begins background reconciliation across remote shares. | Cancels active replication transfers, clears pending `UpsertFile` / `EnsureDirectory` sync queue tasks, and cleans leftover `.uvs.tmp.*` staging files. |

---

## 4. System Tray Icon & Context Menu (Every Item)

When running, **ABSyncs** sits in the Windows system tray (notification area) like WampServer:

### Tray Icon Color Badges
- **Green dot:** Virtual drive is mounted, at least one writable destination is online, all enabled destinations are online, and the sync queue is empty.
- **Orange / Amber dot:** Virtual drive is mounted, and destinations are either actively synchronizing, have queued tasks waiting offline, have errors, or at least one enabled destination is offline.
- **Red dot:** Virtual drive is unmounted (stopped) or zero writable destinations are currently online.

### Mouse Actions on the Tray Icon
- **Left-Click:** Opens the WampServer-style ABSyncs context menu.
- **Right-Click:** Opens the same context menu.
- **Double-Click:** Opens (or brings to front) the full **ABSyncs Dashboard** window.
- **Hover Tooltip:** Displays live status, e.g. `ABSyncs • G: Mounted • 2/2 online • 42% (18 left)` or `• Pool`.

### Tray Menu Items (Top to Bottom)

| Menu Item | What It Does |
| --- | --- |
| **`ABSyncs — <Drive> (<Label>) [<State>]`** *(Header)* | Read-only status header showing current drive letter, configured virtual disk label, tray logo, and overall state (`All Online`, `Syncing / Partial Offline`, `Stopped`). |
| **`Smart Target: <id>`** | Read-only indicator of which destination currently wins smart placement writes. |
| **`Open Drive (X:\)`** | Opens `X:\` directly in Windows Explorer (disabled while unmounted). |
| **`ABSyncs Dashboard...`** *(Bold)* | Opens the main Dashboard window (or activates it if minimized/hidden). |
| **`Unmount X:`** *(when mounted)* | Cleanly unmounts the native virtual drive letter. Engine/health monitoring stays loaded until Exit. |
| **`Remount / Reload Config`** *(when mounted)* | Reloads `uvs.json` from disk, stops/restarts the core engine cleanly, and remounts the drive. |
| **`Mount X:`** *(when stopped)* | Mounts the configured virtual drive letter immediately. |
| **`Drive Letter (X:)` ▸ `<D:> .. <Z:>`** | Lists every currently free Windows drive letter (`D:`–`Z:`) plus the active letter (`Checked`). Clicking another letter immediately saves `uvs.json` and remounts onto the new letter. |
| **`Sync Now (...)` / `Sync Now (Enable Sync & Mirror)`** | Probes destinations, scans fast local drives immediately, queues background sync, and displays a status balloon. If Sync is currently `OFF`, clicking enables Sync Mode and starts syncing. |
| **`Probe Destinations`** | Runs an immediate health, latency, throughput, and free-space probe across all enabled destinations. |
| **`Rebuild / Reset Catalog`** | Clears `uvs_state.db` catalog/replicas/queue (without deleting any files on disk or NAS) and performs a fresh scan across active destinations. |
| **`Destinations (online/total)` ▸ `<backend>`** | Submenu for each configured destination (`[ONLINE]`, `[OFFLINE]`, `[DISABLED]`, latency):<br>• **Open Destination Folder** *(Local/SMB)*: opens the underlying folder/UNC path in Explorer.<br>• **Edit Path / Credentials...**: opens [Add / Edit Storage Destination](#6-add--edit-storage-destination-dialog-every-field) for that backend.<br>• **Disable / Enable Destination**: toggles `Enabled`, saves `uvs.json`, and reloads. |
| **`Destinations` ▸ `+ Add Destination...`** | Opens the dialog to add a new Local, SMB, NFS, FTP, SFTP, WebDAV, S3, Google Drive, or Dropbox storage destination. |
| **`Edit Configuration (uvs.json)`** | Opens the active `uvs.json` file in your default Windows editor. |
| **`Switch Configuration File...`** | Opens a file picker to switch ABSyncs to a different `.json` configuration file. |
| **`Background Sync: ON / OFF`** *(Checkable)* | Toggles between **Mirror Mode (`ON`)** and **Pool Mode (`OFF — Fastest + Biggest`)** without unmounting the drive, and shows a balloon confirmation. |
| **`Disk Label, Sync & Turbo Settings (Nx)...`** | Opens the [Virtual Disk Label, Sync Mode & Turbo Copy Settings Dialog](#7-virtual-disk-label-sync-mode--turbo-copy-settings-dialog-every-field) to edit the Explorer disk label (`1–32` chars), Sync Mode, and Turbo Copy / Parallel Chunks options. |
| **`Start ABSyncs with Windows`** *(Checkable)* | Adds/removes `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\ABSyncs` so ABSyncs auto-starts at logon with the current `--config` path. |
| **`License / Activate (...)...`** | Opens [Licensing & Activation](#13-licensing-14-day-free-trial--activation) to check remaining 14-day trial days, export `.absreq`, or upload a signed `.abslic` license / key. Disabled once activated. |
| **`About ABSyncs (absyncs.xyz)...`** | Opens the [About Dialog](#8-about-dialog--application-metadata). |
| **`Exit ABSyncs`** | Unmounts the virtual drive cleanly, stops workers, closes SQLite, removes the tray icon, and exits. |

---

## 5. Dashboard Window — Every Section, Button & Graph

Closing the Dashboard (`X` button) hides it back to the system tray instead of quitting ABSyncs. While open, the UI refreshes automatically every **1,000 ms (1 second)**.

![ABSyncs Live Dashboard — Active Mirror Sync & Percentage Progress](capture/interface-dark.png)

*Live Dashboard during active mirror replication: toolbar controls, Storage Destinations status, circular `Files Copied Per Side` graph, real-time percentage bar, prioritized Background Sync Queue, and Activity Log.*

### 5.1 Header & Status Badge
- **Left (`PictureBox`):** Displays the ABSyncs emblem (`icon/absyncs.png`).
- **`ABSyncs` Title & Target Line:**
  - `Smart Write Target: <id> (<score details>)` when Sync is ON, or
  - `Smart Write Target (Pool: Fastest+Biggest): <id> (<score details>)` when Sync is OFF.
  - Shows measured latency (`lat`), write throughput (`write`), free space (`free` in Pool mode) or locality rank (`rank`), and composite score.
- **`Label: <VolumeLabel> | Config: <path>` Subtitle:** Displays the active virtual disk label alongside the full file path to the active `uvs.json` currently loaded.
- **Language:** Change between **English**, **Français**, and **العربية (RTL)** from the system tray menu. ABSyncs asks for confirmation, disconnects mounted virtual disks, then restarts in the selected language. Enabled disks mount again when automatic mounting is enabled.
- **Top-Right Drive Badge:**
  - Green **`● X: MOUNTED`** when the virtual drive is live.
  - Red **`● X: STOPPED`** when unmounted.

### 5.2 Alert Banner
Appears automatically between the header and toolbar when attention is needed:
- **Red banner:** Virtual drive engine missing, drive letter already occupied, or mount/engine error.
- **Amber banner:** `ABSyncs` is running elevated (`Administrator`), warning that Windows Explorer will not display the drive until relaunched non-elevated.

### 5.3 Toolbar Buttons & Controls (Full Reference)

Every button and control in the toolbar from left to right:

| Control / Button | Exact Text / State | Action & Details |
| --- | --- | --- |
| **Mount / Unmount Button** | `Mount X:` / `Unmount Drive` | Blue primary button. Mounts the virtual drive on the configured drive letter if stopped, or cleanly unmounts it if mounted. |
| **Drive Letter Selector** | Dropdown (`D:`–`Z:`) | Shows available drive letters (excluding occupied Windows drives like `C:`, `D:`). Selecting a letter immediately switches the mount to the new letter and saves `uvs.json`. The refresh timer pauses while you interact with the dropdown so it never resets under your cursor. |
| **Set Drive Button** | `Set Drive` | Explicitly applies the drive letter selected in the dropdown (useful if navigated by keyboard or re-applying). Displays an error dialog if the letter is already taken. |
| **Virtual Disk Label Box** | Text box (`<= 32` chars) | Lets you enter the custom volume name displayed in Windows Explorer (e.g. `ABSyncs Unified Drive`, `Media Vault`). Press **`Enter`** to apply or **`Esc`** to revert unsaved edits; the 1-second refresh pauses while editing so your typing is never overwritten. |
| **Set Label Button** | `Set Label` | Validates (`1–32` chars), saves `VolumeLabel` to `uvs.json` (preserving encrypted DPAPI secrets), and cleanly remounts if active so Windows Explorer shows the new name immediately. |
| **Open Drive Button** | `Open X:\` | Opens the mounted virtual drive root in Windows Explorer (enabled only when mounted). |
| **Sync Now Button** | `Sync Now` | Triggers an immediate online probe, fast local discovery (`Local` backends scan immediately in `< 0.1s` so changes replicate right away), full background reconciliation, and wakes the sync queue. If **Background Sync is OFF (Pool Mode)**, prompts whether you want to turn Sync **ON** and replicate files now. |
| **Probe Speeds Button** | `Probe Speeds` | Immediately probes all enabled destinations (checking reachability, latency ms, free/total bytes, and 64 KB write/read speed) and updates Smart Write Target scoring. |
| **Sync Mode Toggle** | `Sync: ON (Mirror)` *(Green)* / `Sync: OFF (Pool)` *(Amber)* | Instant one-click toggle between Mirror Sync and Do Not Sync (Pool Mode). Does not unmount your drive. Switching to `OFF` immediately cancels active replication transfers, clears pending replication queue items, cleans `.uvs.tmp.*`, and switches Explorer capacity to combined pool size. |
| **Turbo Settings Button** | `Turbo: ON (4x)` / `Turbo: ON` / `Turbo: OFF` | Opens [Virtual Disk Label, Sync Mode & Turbo Copy Settings Dialog](#7-virtual-disk-label-sync-mode--turbo-copy-settings-dialog-every-field) to configure virtual disk label, write-behind buffers, parallel stream count, chunk size, threshold, and mirror-existing behavior. |
| **Add Destination Button** | `+ Add Destination` | Opens [Add Storage Destination Dialog](#6-add--edit-storage-destination-dialog-every-field) to configure a new Local, SMB, NFS, FTP, SFTP, WebDAV, S3, Google Drive, or Dropbox backend. |
| **Edit / Credentials Button** | `Edit / Credentials` | Opens the selected destination row for editing paths, host, options, or DPAPI-encrypted username/password/passphrase. *(Shortcut: double-click any row in the Destinations grid.)* |
| **Remove Button** | `Remove` | Prompts for confirmation and removes the selected destination from `uvs.json` (never deletes files on disk/NAS), then reloads cleanly. |
| **Encrypt Secrets Button** | `Encrypt Secrets` | Scans `uvs.json` and encrypts any plaintext `Username`, `Password`, or `PrivateKeyPassphrase` values in place using Windows DPAPI, showing whether any plaintext secrets were encrypted. |
| **Reset Catalog Button** | `Reset Catalog` | Prompts for confirmation, clears `uvs_state.db` (`sync_queue`, `replicas`, `entries`, `backend_state`) **without touching any real files on disk or NAS**, and rebuilds the unified catalog fresh from active destinations. Essential if you manually moved files or want a clean slate. |
| **Edit Config Button** | `Edit uvs.json` | Opens the active `uvs.json` file in your system text editor. |
| **Reload Config Button** | `Reload Config` | Unmounts (if mounted), reloads `uvs.json` from disk, restarts engine services, and remounts. Use this after editing `uvs.json` externally. |
| **License / Trial Button** | `Trial: 14d left` / `Activate License` / `License: <Edition>` | Color-coded status button opening the License Activation window (shows 14-day trial countdown, exports `.absreq`, and uploads `.abslic` license files or keys). Automatically locks once licensed. |
| **About Button** | `About` | Opens the [About Dialog](#8-about-dialog--application-metadata) with copyright and `https://absyncs.xyz` link. |

### 5.4 Storage Destinations Table

Displays every configured backend on the left (`63%` width):

| Column | Description |
| --- | --- |
| **ID** | Unique backend identifier from `uvs.json` (auto-generated like `local-1`, `smb-1`, `gdrive-1`, or custom). |
| **Name** | Human-readable display name. |
| **Kind** | Protocol: `Local`, `Smb`, `Nfs`, `Ftp`, `Sftp`, `WebDav`, `S3`, `GoogleDrive`, or `Dropbox`. |
| **State** | Color-coded status: **`ONLINE`** (green), **`OFFLINE`** (red), or **`DISABLED`** (gray). |
| **Latency** | Smoothed round-trip metadata latency in milliseconds (`ms`), or `-` when offline. |
| **Write Speed** | Measured / observed write throughput (`MB/s` or `KB/s`). |
| **Free Space** | Available free storage reported by that destination (`GB` / `MB` / `KB`). |
| **Location / Details** | Target path/URI plus `[Writable]` or `[ReadOnly]` when online, or the last error/offline reason when offline. |

### 5.5 Files Copied Per Side — Circle / Donut Graph

Displayed on the right (`37%` width) beside the Destinations table:
- **Title:** `Files Copied Per Side (Mirror Copy Per Side)` or `Files Copied Per Side (Single-Copy Pool Per Side)`.
- **Center Ring Total:** Shows exact combined bytes stored across enabled destinations (including active bytes currently in flight).
- **Colored Donut Slices:** Each enabled destination receives a distinct color (`Emerald`, `Blue`, `Amber`, `Purple`, `Cyan`, `Rose`), proportional to the bytes copied on that side.
- **Legend (Right of Ring):** Shows per-destination `BackendId`, total bytes stored on that side (`GB`/`MB`), percentage share (`%`), synced file count, and any queued bytes (`+ ... queued`) remaining to replicate to that side.

![ABSyncs Synchronized State — Balanced 50/50 Circle Chart & 100% Status](capture/interface-light.png)

*Completed mirror state: balanced `50,0%` / `50,0%` distribution per destination in the circular chart and the green **`100% — All Online Destinations Synchronized`** progress indicator.*

### 5.6 Unified Namespace Summary & Live Percentage Progress Bar

Directly under **Unified Namespace & Background Sync Queue**:
1. **Summary Text Line:**
   - `Unified Namespace: <files> file(s), <dirs> dir(s), <size> logical`
   - `Mirrored Drive: <free> free / <total> total` *(in Sync ON)* or `Combined Pool: <free> free / <total> total` *(in Sync OFF)*
   - `Sync Queue: <N> pending, <N> waiting offline, <N> error`
2. **Live Percentage Progress Bar (`DarkPercentageBar`):**
   - **Actively Syncing:** Blue-to-emerald gradient bar showing `<XX.X%> | Copying <file> (<file %> @ <speed>) | <N> left • <bytes> left`.
   - **Fully Synced:** Solid green bar showing **`100% — All Online Destinations Synchronized`**.
   - **Pool Mode (Sync OFF):** Subtle amber bar showing **`Background Sync OFF (Pool Mode — Single Copy Only)`**.

### 5.7 Background Sync Queue Table

Tasks are ordered identically to execution priority (**Directories / Deletes / Renames first**, then **small/normal files `<= 64 MB` smallest-first**, then **large multi-GB archives**), with actively copying files highlighted right at the top:

| Column | Description |
| --- | --- |
| **Virtual Path** | Normalized path in the unified drive (e.g. `/project/archive/backup-bundle.zip`). |
| **Target** | Destination `BackendId` receiving this change. |
| **Action** | Operation kind: `UpsertFile`, `EnsureDirectory`, `DeleteEntry`, or `RenameEntry`. |
| **Status** | `Copying` (blue, active now), `Pending` (queued), `WaitingOffline` (amber, waiting for offline target), or `DeadLetter` (red, failed max retries). |
| **Progress** | Live byte progress for active transfers (`64.2% (10.7 MB/16.7 MB)`), `0% (Queued)`, `Waiting (Offline)`, or `Error`. |
| **Attempts** | Retry counter (`0` on active/fresh tasks; non-offline errors enter `DeadLetter` after `20` failed attempts). |
| **Next Retry** | `active` (in progress), `ready` (eligible now), or remaining backoff countdown (`s`). |
| **Details** | Source -> Target live transfer speed & strategy (e.g. `local-fast -> nas-smb @ 7.1 MB/s (chunked-4x)`), or the failure reason. |

### 5.8 Activity Log Panel

Bottom card displaying live timestamped engine logs (`[HH:mm:ss] [Level] Category: Message`) with automatic rolling retention (`32 KB` display trim).

---

## 6. Add / Edit Storage Destination Dialog (Every Field)

Opened via **`+ Add Destination`**, **`Edit / Credentials`**, double-clicking a destination row, or the tray **Destinations** submenu:

**Add Storage Destination**

![Add Storage Destination Dialog](capture/add-destination.png)

| Field / Control | Applies To | Description |
| --- | --- | --- |
| **Destination ID** | All *(Editable only on Add)* | Unique ID used internally in `uvs.json` and SQLite (auto-generated non-colliding ID such as `local-1`, `smb-1`, `gdrive-1`, or custom). |
| **Display Name** | All | Friendly label shown in the dashboard and donut chart. Defaults to ID if left blank. |
| **Protocol / Kind** | All | Dropdown: `Local`, `Smb`, `Nfs`, `Ftp`, `Sftp`, `WebDav`, `S3`, `GoogleDrive`, `Dropbox`. Dynamically shows/hides protocol-specific inputs below. |
| **Options (`Enabled` / `Read-Only` / `Priority`)** | All | • `Enabled`: include this backend in namespace, probes, and sync.<br>• `Read-Only`: files can be discovered & read, never written or synced to.<br>• `Priority` (`-100` to `100`): tie-breaker bonus in placement scoring (default `0`). |
| **Local Folder Path / SMB UNC Path** + **`Browse...`** | `Local`, `Smb` | Windows folder path (`D:\Drivetest`) or SMB UNC share (`\\192.168.1.50\share\folder`). Single-leading-backslash (`\server\share`) or forward-slash (`//server/share`) SMB paths are normalized automatically to `\\server\share`. |
| **WebDAV URL / S3 Endpoint URL** | `WebDav`, `S3` | Full WebDAV URL (e.g. `https://cloud.example.com/remote.php/dav/files/user`) or S3 endpoint URL (e.g. `https://<account>.r2.cloudflarestorage.com`, `https://s3.amazonaws.com`, or `http://localhost:9000` for MinIO). |
| **S3 Bucket / Region / Path-Style** | `S3` | Target S3 bucket name, optional region (`us-east-1` default), and **Force Path-Style (`s3/bucket`)** checkbox (recommended for MinIO, Cloudflare R2, and self-hosted gateways). |
| **OAuth Client / App ID** + **`Sign in with Browser`** | `GoogleDrive`, `Dropbox` | Optional override (`ABSYNCS_GDRIVE_CLIENT_ID` or `ABSYNCS_DROPBOX_CLIENT_ID`; redirect URI `http://localhost:53682/callback`). Leave empty to use built-in ABSyncs credentials. Clicking **Sign in with Browser** opens PKCE browser consent and automatically populates & encrypts your refresh token. |
| **Client Secret (opt.)** / **OAuth Refresh Token** + **`Show`** | `GoogleDrive`, `Dropbox` | Optional OAuth client secret override and long-lived OAuth Refresh Token (populated automatically by **Sign in with Browser** or pasted manually). |
| **Server Host / IP** & **Port** | `Nfs`, `Ftp`, `Sftp` | Server hostname or IP (`Port` defaults to `111` for NFS, `21` for FTP, and `22` for SFTP when blank). |
| **NFS Export / FTP / SFTP / Cloud Prefix Path** | `Nfs`, `Ftp`, `Sftp`, `WebDav`, `S3`, `GoogleDrive`, `Dropbox` | Remote root path, cloud subfolder (e.g. `/ABSyncs`), or S3 key prefix (`/` for whole bucket, or `/backups`). |
| **NFS SubPath / UID / GID** | `Nfs` | Optional subfolder inside the export. Leave UID/GID blank to use Windows Client for NFS anonymous IDs (`AnonymousUID` / `AnonymousGID`; defaults to `65534` each), or enter explicit POSIX IDs to override them. |
| **Private Key File** + **`Browse...`** | `Sftp` | Optional path to SSH private key (`id_ed25519` / RSA). |
| **Username / Access Key ID** | `Smb`, `Ftp`, `Sftp`, `WebDav`, `S3` | Authentication username (`DOMAIN\user` for SMB, WebDAV username, or S3 Access Key ID). |
| **Password / Secret Key** + **`Show`** | All remote | Authentication password or S3 Secret Access Key (masked by default; `Show` toggles visibility). |
| **Key Passphrase** + **`Show`** | `Sftp` | Passphrase protecting an encrypted SSH private key. |
| **Encrypt identification in uvs.json (Windows DPAPI)** | All | Checked by default. Saves credentials prefixed with `dpapi:` encrypted for your Windows user account. Note shown below confirms when existing secrets were loaded securely from `uvs.json`. |
| **`Test Connection`** | Footer | Creates a temporary backend instance, runs an 8-second live probe (`4096 B`), and prints `ONLINE (X.X ms, XXX.X GB free)` in green or `OFFLINE: <error>` in red without saving. |
| **`Save & Apply`** / **`Cancel`** | Footer | Validates required fields (`ID`, `Path`, `Host`/`Export`/`RemotePath`), saves encrypted secrets to `uvs.json`, and reloads/remounts automatically. |

---

## 7. Virtual Disk Label, Sync Mode & Turbo Copy Settings Dialog (Every Field)

Opened via **`Turbo: ON (...)`** toolbar button or tray menu **`Disk Label, Sync & Turbo Settings (...)...`** *(the Virtual Disk Label is also directly editable in the Dashboard toolbar text box + **`Set Label`** button)*:

| Setting | Default | Description |
| --- | --- | --- |
| **Virtual Disk Label (Explorer Name)** | `"ABSyncs Unified Drive"` | Custom disk label (`1–32` characters, leading/trailing whitespace trimmed, no control characters) displayed for the mounted virtual drive in Windows Explorer / This PC. Persisted in `VolumeLabel` of `uvs.json` (preserving DPAPI credentials) and triggers an automatic quick remount when active so Explorer refreshes immediately. |
| **Enable Turbo Copy (Buffered Write-Behind & Pipelining)** | `Checked` (`true`) | Enables buffered asynchronous write-behind pipeline + file pre-allocation on virtual drive writes, reducing syscall overhead during Explorer copies. |
| **Write-Behind Block Size (MB)** | `2` (`1–8`) | Memory staging block size per buffered write (`1 MB` to `8 MB`) before flushing asynchronously to the target stream. |
| **Enable Parallel Chunks LAN Copy (SMB / Local)** | `Checked` (`true`) | Splits large files during background sync across multiple concurrent byte-range worker streams when the target supports concurrent streams (`Local` & `Smb`). (`Nfs`, `Ftp`, `Sftp`, `WebDav`, `S3`, `GoogleDrive`, and `Dropbox` stream cleanly.) |
| **Parallel Streams per Large File (1-8)** | `4` (`1–8`) | Number of concurrent read/write stream workers per large file copy. |
| **Chunk Size per Segment (MB)** | `2` (`1–8`) | Byte-range chunk size assigned to each parallel worker stream. |
| **Parallel Chunk Threshold (MB)** | `4` (`1–512`) | Minimum file size before switching from single-stream pipelining to multi-stream Parallel Chunks. |
| **Enable Background Sync (uncheck = Do Not Sync: Pool Mode, Fastest + Biggest Free Space)** | `Checked` (`true`) | Controls Mirror Sync mode vs. Single-Copy Pool mode. Unchecking automatically disables the nested pre-existing mirror option. |
| **Mirror pre-existing files discovered on destinations** | `Checked` (`true`) | Active when Background Sync is checked. When checked, existing files discovered on any destination during scan are automatically queued to replicate to other writable destinations. |
| **`Save & Apply`** / **`Cancel`** | — | Persists settings to `uvs.json` and reloads the engine cleanly. |

---

## 8. About Dialog & Application Metadata

Opened via **`About`** in the Dashboard toolbar or **`About ABSyncs (absyncs.xyz)...`** in the tray menu:
- Displays the **ABSyncs** logo, version **`Version 1.0.0 — Unified Virtual Storage`**, author credit (**`Created by ouadfeul walid`**), company (**`ABSyncs Software`**), copyright (**`Copyright © 2026 ABSyncs Software`**), clickable links for website (**`https://absyncs.xyz`**), support email (**`Walid.ouadfeul@gmail.com`**), phone (**`0541 12 05 39` / `+213 541 12 05 39`**), and **`Close`** button.
- Embedded Win32 assembly metadata (`Product`, `Company`, `Copyright`, `ProjectUrl`) matches across all compiled binaries (`ABSyncs.exe`, `uvs.exe`, `Uvs.*.dll`).

---

## 9. Command-Line Interface (`uvs.exe`) & Tray Startup Flags

### Tray Application (`ABSyncs.exe`)
- Double-clicking **`ABSyncs.exe`** directly auto-loads `uvs.json` next to the executable (creating an empty starter `uvs.json` if missing) and opens the Dashboard ready to add destinations.
- Optional flags:
  ```powershell
  ABSyncs.exe [--config path\to\uvs.json] [--init-lang en|fr|ar] [--no-mount]
  ```
  - `--config <path>`: Use a specific configuration file instead of default `uvs.json`.
  - `--init-lang <en|fr|ar>`: Used automatically by the Windows installer on first launch to initialize a fresh `uvs.json` in the chosen installer language.
  - `--no-mount`: Starts the tray app and probes destinations without immediately mounting the drive letter.
- Running a second copy of `ABSyncs.exe` detects the single-instance mutex and signals the existing tray instance to display its Dashboard window.

### Console / CLI Host
ABSyncs UVD includes a separate cross-platform CLI and service host. See the [ABSyncs UVD CLI Guide](ABSyncs-UVD-CLI-Guide.md) for its commands and Linux service instructions, and the [Destination Setup Guide](ABSyncs-UVD-Destination-Setup-Guide.md) for step-by-step setup of every supported storage type.

---

## 10. Configuration File (`uvs.json`) Complete Reference

`uvs.json` lookup order when `--config` is omitted: `uvs.json` next to executable -> current working directory -> parent directories.

### Top-Level Settings

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `DriveLetter` | `string` | `"U:"` | Windows mount drive letter (`D:`–`Z:`). |
| `VolumeLabel` | `string` | `"ABSyncs Unified Drive"` | Volume name (`1–32` chars) displayed in Windows Explorer (editable via Dashboard toolbar or Settings dialog). |
| `Language` | `string` | `"en"` | UI display language (`"en"`, `"fr"`, or `"ar"` for Arabic with RTL mirroring). |
| `MetadataDatabasePath` | `string` | `"uvs_state.db"` | Path to SQLite WAL state catalog (relative paths resolve next to `uvs.json`). |
| `HealthCheckIntervalSeconds` | `int` | `10` | Interval between background reachability/health checks. |
| `ProbeWriteBytes` | `int` | `65536` | Probe test payload bytes (`64 KB`) for initial/idle/manual throughput measurement. |
| `SyncConcurrency` | `int` | `2` | Maximum concurrent background file copy tasks. |
| `SyncInitialRetryDelaySeconds` | `int` | `5` | Starting exponential backoff delay (seconds) after non-offline errors. |
| `SyncMaxRetryDelaySeconds` | `int` | `300` | Maximum retry delay cap (seconds) and offline wait interval. |
| `ReconcileIntervalSeconds` | `int` | `60` | Background periodic scan interval across destinations (`0` disables periodic re-scan). |
| `EnableBackgroundSync` | `bool` | `true` | `true` = Mirror Sync ON; `false` = Do Not Sync (Combined Pool + Fastest/Biggest placement). |
| `SyncDiscoveredExistingFiles` | `bool` | `true` | When `EnableBackgroundSync` is `true`, queues pre-existing files discovered on one side to replicate to others. |

### `TurboCopy` Object

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `Enabled` | `bool` | `true` | Enables buffered async write-behind pipeline + pre-allocation. |
| `WriteBufferSizeBytes` | `int` | `2097152` | Staging buffer block size (`2 MB`). |
| `MaxQueuedWriteBlocks` | `int` | `4` | Max queued write blocks in flight per open file handle. |
| `ParallelChunkedTransfer` | `bool` | `true` | Enables multi-stream byte-range Parallel Chunks for `Local`/`Smb`. |
| `ParallelThresholdBytes` | `long` | `4194304` | File size threshold (`4 MB`) to trigger Parallel Chunks. |
| `ChunkSizeBytes` | `int` | `2097152` | Chunk size per segment (`2 MB`). |
| `ParallelStreams` | `int` | `4` | Concurrent chunk workers per file (`1–8`). |

### `Placement` Object

| Property | Type | Default | Description |
| --- | --- | --- | --- |
| `LatencyWeight` | `double` | `0.45` | Latency weight in standard placement scoring. |
| `ThroughputWeight` | `double` | `0.35` | Write speed weight in standard placement scoring. |
| `LocalityWeight` | `double` | `0.20` | Locality tier weight (`Local=0`, `Smb=10`, `Nfs=15`, `WebDav=25`, `Ftp=32`, `Sftp=30`, `S3=35`, `GoogleDrive=40`, `Dropbox=44`). |
| `FreeSpaceWeight` | `double` | `0.0` | Explicit free-space weight (automatically boosted in Pool Mode when `BalanceSpeedAndFreeSpaceWhenNoSync` is `true`). |
| `BalanceSpeedAndFreeSpaceWhenNoSync` | `bool` | `true` | Automatically enables Fastest + Biggest Free Space logic when `EnableBackgroundSync = false`. |
| `LargeWriteSizeBiasThresholdBytes` | `long` | `33554432` | Threshold (`32 MB`) in Pool Mode above which free-space weight rises (`0.65`) so large copies target the biggest destination. |
| `MinFreeSpaceBytes` | `long` | `104857600` | Minimum free headroom (`100 MB`) required to accept new writes. |
| `LargeWriteThresholdBytes` | `long` | `1048576` | Size (`1 MB`) above which throughput is prioritized over small-IO latency. |

### `Backends` Array Entry

Fields: `Id`, `Name`, `Kind` (`Local` | `Smb` | `Nfs` | `Sftp` | `WebDav` | `S3` | `GoogleDrive` | `Dropbox`), `Enabled`, `ReadOnly`, `LocalityRank`, `Priority`, `MinFreeSpaceBytes`, `ConnectionTimeoutMs` (default `4000`), `Path`, `Host`, `Port`, `Username`, `Password`, `PrivateKeyPath`, `PrivateKeyPassphrase`, `RemotePath`, `Export`, `SubPath`, `Uid`, `Gid`, `EndpointUrl`, `Bucket`, `Region`, `ForcePathStyle`, `OAuthClientId`, `OAuthClientSecret`, `OAuthRefreshToken`.

---

## 11. Security & DPAPI Credential Encryption

- `Username`, `Password`, and `PrivateKeyPassphrase` can be entered directly in the GUI or encrypted in place via **`Encrypt Secrets`** / `uvs encrypt-secrets`.
- Protected strings start with `dpapi:` followed by base64 encrypted via `ProtectedData.Protect(..., DataProtectionScope.CurrentUser)`.
- Because encryption is scoped to `CurrentUser`, secrets in `uvs.json` can only be decrypted by the same Windows user account on that machine (never committed or stored in plaintext when DPAPI encryption is enabled).
- **SMB Error `1219` Handling:** If Windows already holds an active authenticated SMB session to the same host/IPC$ (`ERROR_SESSION_CREDENTIAL_CONFLICT = 1219`), ABSyncs verifies share reachability gracefully without failing backend initialization.

---

## 12. Under the Hood: Smart Placement, Turbo Copy, Parallel Chunks & Recovery

- **Explorer Allocation Re-Placement:** Windows Explorer often calls `Create` with `AllocationSize = 0` and sends the real file size milliseconds later via `SetFileSize` before writing bytes. The virtual drive host forwards that size hint to `UvsOpenHandle.EnsureAllocationSizeAsync` — if no bytes have been written yet and a different backend (such as the larger NAS in Pool mode) scores better for that file size, ABSyncs transparently deletes the `0`-byte placeholder and re-binds the handle to the winning destination before writing data.
- **Sync Queue Priority Order:**
  1. Metadata ops first (`DeleteEntry`, `RenameEntry`, `EnsureDirectory`).
  2. Small & normal files (`<= 64 MB`) smallest-first — user documents/zips sync immediately without waiting behind multi-GB archives.
  3. Large files (`> 64 MB`) smallest-first.
- **Atomic Staging & Orphan Cleanup:** Every background copy writes to `<VirtualParent>/.uvs.tmp.<guid>` and atomically renames (`MoveAsync`) on completion. Interrupted `.uvs.tmp.*` files are cleaned up on cancellation, when toggling Sync `OFF`, and automatically during startup (`CleanupOrphanedStagingFilesAsync`).
- **Stale Catalog Invalidation & Missing-Source Pruning:** Root signatures (`backend_state` table) detect if a backend's configured folder/UNC path changed (`ReconcileBackendRootsAsync`) and purge outdated entries automatically. If an online source file was deleted externally, `BackgroundSyncService` verifies via `StatAsync` and prunes the orphaned queue item cleanly instead of looping errors.
- **Transient SMB Timeout Tolerance:** Periodic probes skip heavy `64 KB` disk write/read benchmarks while active file I/O is flowing, use root `StatAsync("/")` instead of full root enumeration, and tolerate up to `3` consecutive probe timeouts (`10s–15s` window) before marking a busy SMB backend offline.

---

## 13. Licensing, 14-Day Free Trial, Pricing (USD / DZD) & Activation

ABSyncs includes an offline licensing & 14-day trial workflow that works even in air-gapped local networks:

- **14-Day Full-Featured Trial:** For the first `14` days after initial setup on a Windows machine, you can add and run **unlimited (2+)** storage destinations across Local, SMB, NFS, FTP, SFTP, WebDAV, S3, Google Drive, OneDrive, and Dropbox.
- **After 14 Days (Free Mode Cap):** Without an activated license, ABSyncs continues protecting your existing data on up to **2 active destinations**. Any 3rd+ enabled destination is paused cleanly (`TRIAL LIMIT` in Dashboard — never deleting files), and adding a 3rd destination prompts for a license.
- **Standard Editions & Pricing (USD & Algerian Dinar):**
  - **Starter (Free):** **`$0` / `0 DZD`** (14 days unlimited, then **2 destinations** free).
  - **Personal (1 PC):** **`$19 / year` / `4,500 DZD / year`** for **1 virtual disk and up to 8 destinations**.
  - **UVD (1 PC · Windows + Linux CLI/service):** **`$39 / year` / `9,500 DZD / year`** for **unlimited virtual disks and destinations**.
- **Offline Request & Activation Workflow:**
  1. **Step 1 — Generate Request (`.absreq`):** Open **`Trial / Activate License`** in the Dashboard (or Tray menu) -> enter optional name/email -> click **`Generate Request File (.absreq)...`** and send that `.absreq` file to **`Walid.ouadfeul@gmail.com`** or call **`+213 541 12 05 39` (`0541 12 05 39`)**.
  2. **Step 2 — Upload License (`.abslic` or Key):** Once you receive your `.abslic` file (or activation key), click **`Upload License File (.abslic)...`** (or paste the key and click **`Activate Key`**, or run `uvs license-activate`). ABSyncs verifies the signed license offline, binds it to your PC, unlocks all destinations immediately, and locks the license button so activation cannot be accidentally removed.

---

## 14. Troubleshooting Guide

| Symptom | Likely Cause & Resolution |
| --- | --- |
| **Virtual drive letter (`G:` / `U:`) not visible in Windows Explorer** | Check the yellow banner in Dashboard: `ABSyncs.exe` was started **As Administrator**. Exit and relaunch `ABSyncs.exe` normally (non-elevated). If the driver alert banner appears, re-run `ABSyncs-Setup` to repair the ABSyncs Virtual Drive Kernel Driver. |
| **Clicked `Sync Now` but nothing queued / transferred** | Verify **Sync Mode** is **`Sync: ON (Mirror)`**. If you added files directly inside a physical local folder (e.g. `D:\Drivetest`) rather than through the virtual drive, click **`Sync Now`** to run immediate fast local discovery. |
| **Copied folder/file missing after renaming destination path in `uvs.json`** | ABSyncs automatically detects path changes at startup via `backend_state`; you can also click **`Reset Catalog`** in the toolbar (or tray menu) to rebuild `uvs_state.db` cleanly without deleting files. |
| **Disk free space feels unexpectedly low on `Local`** | Check if interrupted copies from previous force-kills left `.uvs.tmp.*` files; restart `ABSyncs.exe` normally so startup cleanup removes orphaned staging files automatically. |
| **SMB destination flaps `OFFLINE` during heavy transfers** | Check physical LAN/Wi-Fi stability and increase per-backend `ConnectionTimeoutMs` in `uvs.json` if needed (default `4000`, adaptive remote timeout scales up to `10–15s`). |
| **Cannot move DPAPI-encrypted `uvs.json` to another Windows PC/user** | DPAPI `CurrentUser` secrets are tied to the Windows account on the originating PC. Re-enter credentials via **Edit / Credentials** on the new PC and click **Save & Apply**. |
| **Virtual disk label still shows old name in Windows Explorer** | Enter the new label in the Dashboard toolbar **Virtual Disk Label** box and press **`Enter`** / click **`Set Label`** (or save it inside **Disk Label, Sync & Turbo Settings**). ABSyncs saves `VolumeLabel` (`1–32` chars) to `uvs.json` and remounts cleanly so Explorer updates immediately. |

## Screenshot gallery

| Dark mode | Light mode |
| --- | --- |
| ![ABSyncs UVD dark interface](capture/interface-dark.png) | ![ABSyncs UVD light interface](capture/interface-light.png) |

| Add destination | Dropbox destination settings |
| --- | --- |
| ![Add a destination](capture/add-destination.png) | ![Dropbox destination settings](capture/google-drive-dropbox-onedrive.png) |

| New virtual disk | System tray |
| --- | --- |
| ![Create a virtual disk](capture/new-virtual-disk.png) | ![System tray actions](capture/system-tray.png) |

![Storage destinations and synchronization controls](capture/virtual-disk-sync-turbo.png)




![ABSyncs virtual drive in Windows Explorer](capture/windows-explorer.png)
