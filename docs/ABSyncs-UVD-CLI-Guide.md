# ABSyncs UVD CLI Guide (v1.0.5)

This guide covers the cross-platform `absyncs-uvd` command line and service host included with ABSyncs UVD. It runs on Windows and Linux. The Windows tray dashboard is documented separately in the [ABSyncs User Guide](ABSyncs-User-Guide.md).

## Install and find the command

- Windows: install the ABSyncs UVD suite and open PowerShell in the `uvd` install folder. Run `.\abs_cli.exe --help`.
- Linux: install the `.deb` package or extract the `.tar.gz`, then run `absyncs-uvd --help`.
- The CLI resolves its configuration from `--config <path>` when supplied, otherwise from its normal config lookup locations. `init` creates a starter multi-disk config.

## Commands

| Command | Purpose |
| --- | --- |
| `init [--config <path>]` | Create a starter configuration with a sample virtual disk. |
| `doctor [--config <path>]` | Check the virtual drive engine, license, and destination connectivity. |
| `status [--config <path>]` | Show disks, backend health, capacity, and replication queues. |
| `mount [--config <path>] [--disk <id>] [--daemon] [--debug] [--web]` | Mount all enabled disks or one disk. Add `--web` to also serve the Web Dashboard. |
| `web [--config <path>] [--host 127.0.0.1] [--port 8765] [--no-mount]` | Launch the embedded Web Dashboard UI in your browser. |
| `sync [--config <path>] [--disk <id>]` | Probe destinations and flush due replication tasks. |
| `disk-add --id <id> --name <name> [--drive X:] [--linux-mount <path>] [--pool\|--mirror] [--backend <path>]` | Add a virtual disk to the config. |
| `disk-remove --id <id>` | Remove a virtual disk by ID. |
| `cloud-auth --config <path> --disk <id> --backend <id> [--device-code] [--client-id <id>]` | Authorize a Google Drive or Dropbox destination. |
| `encrypt-secrets [--config <path>]` | Encrypt plaintext config credentials using the platform credential protection. |
| `lang <en\|fr\|ar> [--config <path>]` | Set the configured language. |
| `license-status` | Print the current trial/license status and machine fingerprint. |
| `license-request <out.absreq> [--note <text>]` | Write a signed license request for the current machine. |
| `license-activate <file.abslic\|ABS1...>` | Activate from a signed license file or activation key. |

Run `absyncs-uvd --help` to print the complete command list. When running `mount` interactively (without `--daemon`), you can enter `status`, `mount <diskId>`, `unmount <diskId>`, `sync <diskId>`, `probe <diskId>`, `ls <diskId> [vpath]`, `help`, or `quit`.

## Linux service

The package includes a `systemd` unit. Review its config path and service account before enabling it:

```bash
sudo systemctl enable --now absyncs-uvd
sudo systemctl status absyncs-uvd
sudo journalctl -u absyncs-uvd -f
```

Set `ABSYNCS_UVD_CONFIG` or pass `--config <path>` to select a non-default config. The service unit installed by the package uses `/etc/absyncs-uvd/absyncs.uvd.json`.

## Configuration and backends

The config contains top-level engine settings and a `VirtualDisks` list. Each disk has its own mount point, sync/pool mode, metadata catalog, and backend list. Start with `absyncs-uvd init`, then edit the generated JSON or manage disks with `disk-add` and `disk-remove`.

Supported backend `Kind` values include `Local`, `Smb`, `Nfs`, `Sftp`, `Ftp`, `WebDav`, `S3`, `GoogleDrive`, and `Dropbox`. `S3` supports AWS S3 and S3-compatible providers such as Cloudflare R2, Backblaze B2, Wasabi, DigitalOcean Spaces, IDrive e2, Hetzner Object Storage, Storj, and MinIO. For field-by-field setup steps, see the [ABSyncs UVD Destination Setup Guide](ABSyncs-UVD-Destination-Setup-Guide.md). FTP defaults to port 21 and supports a remote root path, username, and password. FTP sends credentials and content without encryption; use it only on trusted networks. SFTP encrypts the connection.

Credentials can be encrypted with `encrypt-secrets`. Windows uses DPAPI. Linux uses the app's local encrypted-secret mechanism; keep the config file protected by filesystem permissions.

## Exit behavior

The command returns `0` when the requested operation succeeds. Invalid commands/usage or operation failures return a non-zero exit code and write diagnostics to stderr. `mount` is a long-running process; stop it with `Ctrl+C` in an interactive shell or with the service manager when running as a daemon.


