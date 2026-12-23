# Download Links — ABSyncs UVD (v1.0.5)

## Windows (x64 Installer)

| File | Description | Size | SHA-256 Checksum |
| --- | --- | --- | --- |
| [**`ABSyncs-UVD-Setup-1.0.5.exe`**](https://github.com/Owalid-Mez/absyncs-uvd/releases/download/V1.0.5/ABSyncs-UVD-Setup-1.0.5.exe) | Windows 10/11 x64 Installer (GUI + `abs_cli.exe` + Kernel Driver) | `41.68 MB` | `40CFF84BAAFE1700E69070282C470372C12A6A6EB49D63FFD08955CC4D2F21A0` |

### Verify Installer Integrity (PowerShell)

```powershell
Get-FileHash .\ABSyncs-UVD-Setup-1.0.5.exe -Algorithm SHA256
```

Expected hash:
```text
40CFF84BAAFE1700E69070282C470372C12A6A6EB49D63FFD08955CC4D2F21A0
```

> **Windows SmartScreen Note:** If Windows shows an unrecognized-app prompt, verify that you downloaded the installer from the official GitHub Release above and that the SHA-256 hash matches. Only if the hash matches, choose **More info → Run anyway**.

---

## Linux (x64 CLI, `systemd` Service & Web Dashboard)

| Package | Description |
| --- | --- |
| `absyncs-uvd_1.0.5_amd64.deb` | Debian / Ubuntu package with `systemd` service |
| `absyncs-uvd-1.0.5-linux-amd64.tar.gz` | Portable Linux archive with `install.sh` |

Check the [GitHub Releases](https://github.com/Owalid-Mez/absyncs-uvd/releases) page and [Linux User Guide](docs/ABSyncs-UVD-Linux-Guide.md) for Linux package downloads and setup.
