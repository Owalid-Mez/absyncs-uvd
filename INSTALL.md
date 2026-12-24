# Installation Instructions — ABSyncs UVD (v1.0.5)

## Windows 10 / 11 (x64)

1. Download **`ABSyncs-UVD-Setup-1.0.5.exe`** from [DOWNLOADS.md](DOWNLOADS.md) and verify its SHA-256 checksum.
2. Run the installer as **Administrator**.
   - Installs **ABSyncs UVD** (`absyncsuvd_ui.exe`), the Windows CLI (`abs_cli.exe`), and the **ABSyncs Virtual Drive Kernel Driver**.
3. Launch **ABSyncs UVD** from the Desktop or Start Menu.
4. Click **`+ Add Destination`** to connect your first storage target (Local, SMB, NFS, FTP, SFTP, WebDAV, S3, Google Drive, or Dropbox).

> **Note on UAC / Elevation:** Run **ABSyncs UVD** as a normal user (not elevated as Administrator) so mounted virtual drives appear in standard Windows Explorer.

---

## Linux (x64)

### 1. Install ABSyncs UVD

The ABSyncs Linux Virtual Filesystem Driver dependency is handled automatically by the `.deb` package and `install.sh`.

**Via `.deb` package (Debian / Ubuntu):**
```bash
sudo apt install ./absyncs-uvd_1.0.5_amd64.deb
```

**Or via `.tar.gz`:**
```bash
tar -xzf absyncs-uvd-1.0.5-linux-amd64.tar.gz
cd absyncs-uvd-1.0.5-linux-amd64
sudo ./install.sh
```

### 2. Initialize, Diagnose & Start

```bash
sudo absyncs-uvd init --config /etc/absyncs-uvd/absyncs.uvd.json
sudo absyncs-uvd doctor --config /etc/absyncs-uvd/absyncs.uvd.json
sudo systemctl enable --now absyncs-uvd
```

### 4. Launch the Embedded Web Dashboard (Optional)

```bash
sudo absyncs-uvd web --config /etc/absyncs-uvd/absyncs.uvd.json --port 8765
```

Open `http://127.0.0.1:8765` in your browser to manage virtual disks, destinations, and licensing.

For full details, see the [Linux User Guide](docs/ABSyncs-UVD-Linux-Guide.md) and [CLI Guide](docs/ABSyncs-UVD-CLI-Guide.md).
