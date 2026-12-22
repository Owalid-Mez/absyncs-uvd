# ABSyncs UVD Linux Guide (v1.0.5)

This guide covers installing, licensing, configuring, and running **ABSyncs UVD** on Linux (Debian, Ubuntu, and other distributions with FUSE3).

---

## 1. Prerequisites

ABSyncs UVD mounts virtual drives on Linux using **FUSE3** (`libfuse3`).

On Debian / Ubuntu:

```bash
sudo apt update
sudo apt install -y fuse3 libfuse3-4
```

*(On older Debian/Ubuntu releases where `libfuse3-4` is unavailable, install `libfuse3-3`.)*

Verify `/dev/fuse` exists:

```bash
ls -l /dev/fuse
```

If you plan to mount FUSE drives as a non-root user with `allow_other`, ensure `user_allow_other` is enabled in `/etc/fuse.conf`.

---

## 2. Installation

### Option A: Debian / Ubuntu (`.deb` package)

```bash
sudo dpkg -i absyncs-uvd_1.0.5_amd64.deb
sudo apt-get install -f -y
```

The `.deb` package installs:
- Binary: `/opt/absyncs-uvd/absyncs-uvd` (symlinked to `/usr/local/bin/absyncs-uvd`)
- Default config path: `/etc/absyncs-uvd/absyncs.uvd.json`
- State/catalog directory: `/var/lib/absyncs-uvd`
- Systemd unit: `/lib/systemd/system/absyncs-uvd.service`

### Option B: Portable `.tar.gz` archive

```bash
tar -xzf absyncs-uvd-1.0.5-linux-amd64.tar.gz
cd absyncs-uvd-1.0.5-linux-amd64
sudo ./install.sh
```

---

## 3. Licensing on Linux (Same RSA-2048 System as Windows)

ABSyncs UVD on Linux uses the exact same **14-day free trial** and **RSA-2048 offline licensing** (`.absreq` → `.abslic` / `ABS1.`) as Windows:

- **14-Day Trial:** Unlimited virtual disks and destinations.
- **Free Mode (after trial):** Up to **1 virtual disk** and **2 destinations**.
- **Machine Fingerprint:** Generated from `/etc/machine-id` (or `/var/lib/dbus/machine-id` / `/sys/class/dmi/id/product_uuid`) and hostname.
- **Encrypted Storage:** License and backend credentials are encrypted locally using **AES-256-GCM**.

### Check license & machine code

```bash
absyncs-uvd license-status
```

### Generate a license request (`.absreq`)

```bash
absyncs-uvd license-request ./my-server.absreq --note "Ubuntu Server 1"
```

Send `my-server.absreq` to `Walid.ouadfeul@gmail.com` (or `+213 541 12 05 39`).

### Activate from `.abslic` file or `ABS1.` key

```bash
absyncs-uvd license-activate ./my-server.abslic
# or
absyncs-uvd license-activate "ABS1...."
```

> **Note:** If you run `absyncs-uvd` as `root` (via `systemd`), run `license-request` and `license-activate` with `sudo` so the license state directory matches the service user.

---

## 4. Initial Setup & Diagnostics

1. **Create a starter configuration:**

   ```bash
   sudo absyncs-uvd init --config /etc/absyncs-uvd/absyncs.uvd.json
   ```

2. **Add a virtual disk via CLI:**

   ```bash
   sudo absyncs-uvd disk-add \
     --config /etc/absyncs-uvd/absyncs.uvd.json \
     --id media \
     --name "Media Pool" \
     --linux-mount /mnt/absyncs-media \
     --pool \
     --backend /srv/storage/local1
   ```

   *(Use `--mirror` instead of `--pool` for multi-destination Mirror Sync.)*

3. **Add remote destinations (SMB, NFS, SFTP, FTP, WebDAV, S3, Dropbox):**
   Edit `/etc/absyncs-uvd/absyncs.uvd.json` using the fields in the [Destination Setup Guide](ABSyncs-UVD-Destination-Setup-Guide.md), then encrypt plaintext secrets:

   ```bash
   sudo absyncs-uvd encrypt-secrets --config /etc/absyncs-uvd/absyncs.uvd.json
   ```

4. **Authorize Dropbox (if using Dropbox):**

   ```bash
   sudo absyncs-uvd cloud-auth --config /etc/absyncs-uvd/absyncs.uvd.json --disk media --backend dropbox-1
   ```

5. **Run diagnostics (`doctor`):**

   ```bash
   sudo absyncs-uvd doctor --config /etc/absyncs-uvd/absyncs.uvd.json
   ```

   This checks `/dev/fuse`, FUSE3 availability, machine ID, license tier, and probes every configured destination.

---

## 5. Mounting & Running as a `systemd` Service

### Interactive mount (for testing)

```bash
sudo absyncs-uvd mount --config /etc/absyncs-uvd/absyncs.uvd.json
```

While running interactively, you can type:
- `status` — Show mount status per disk
- `sync <diskId>` — Flush replication queue
- `probe <diskId>` — Probe destination speeds/health
- `ls <diskId> [vpath]` — List virtual directory contents
- `mount <diskId>` / `unmount <diskId>` — Mount or unmount a disk
- `quit` — Unmount cleanly and exit

### Background daemon (`systemd`)

```bash
sudo systemctl enable --now absyncs-uvd
sudo systemctl status absyncs-uvd
sudo journalctl -u absyncs-uvd -f
```

The default service unit uses `/etc/absyncs-uvd/absyncs.uvd.json` (`Environment=ABSYNCS_UVD_CONFIG=/etc/absyncs-uvd/absyncs.uvd.json`).

---

## 6. Web Dashboard UI (Linux & Headless Servers)

ABSyncs UVD includes a built-in **Web Dashboard** for managing virtual disks, storage destinations, sync queues, and `.absreq`/`.abslic` licensing from any browser:

```bash
sudo absyncs-uvd web --config /etc/absyncs-uvd/absyncs.uvd.json --port 8765
```

Then open `http://127.0.0.1:8765` in your browser (or forward port `8765` over SSH if managing a headless server: `ssh -L 8765:127.0.0.1:8765 user@server`).

You can also run the Web Dashboard alongside the daemon by adding `--web` to `mount`:

```bash
sudo absyncs-uvd mount --daemon --web --config /etc/absyncs-uvd/absyncs.uvd.json
```

---

## 7. Related Guides

- [ABSyncs UVD CLI Guide](ABSyncs-UVD-CLI-Guide.md)
- [ABSyncs UVD Destination Setup Guide](ABSyncs-UVD-Destination-Setup-Guide.md)
