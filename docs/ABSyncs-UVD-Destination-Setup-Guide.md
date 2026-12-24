# ABSyncs UVD Destination Setup Guide (v1.0.5)

Use this guide to connect storage locations to a virtual disk. In the dashboard, select a disk, choose **Add Destination**, pick a protocol, fill in the fields that appear, and select **Test Connection** before saving. Give each destination a unique ID and a clear name. Keep credentials private; use an account or bucket dedicated to this application where possible.

For CLI setups, the same values are stored on each `VirtualDisks[].Backends[]` entry in the UVD configuration file. Use `Kind` values exactly as shown below. The UI is usually easier for OAuth destinations because its **Sign in with Browser** button completes authorization and stores the refresh token.

## Local folder

Use a directory on the computer running ABSyncs UVD.

- **Kind:** `Local`
- **Path:** Absolute folder path, such as `D:\\UVD-Storage` or `/srv/uvd-storage`.
- Create the folder first and make sure the ABSyncs UVD process account can read and write it.
- Set **Read only** if ABSyncs should list and read content without changing the folder.

## SMB / Windows file share

Use a Windows share or NAS that exposes SMB.

- **Kind:** `Smb`
- **Path:** UNC share path, such as `\\\\nas01\\backups` or `\\\\192.168.1.20\\shared`.
- Leave username and password empty when the share is available to the Windows account running ABSyncs; otherwise enter an account allowed to access the share.
- Ensure the network share is reachable and the account has the intended permissions. A mapped drive letter may not be visible to a service, so prefer the UNC path.

## NFS v3

Use an NFSv3 export from a NAS or Unix-like server. The NFS client connects directly; the export does not need to be mounted by Windows first.

- **Kind:** `Nfs`
- **Host:** Server DNS name or IP address.
- **Port:** `111` by default (RPC portmapper). Keep this unless your NFS server is configured differently.
- **NFS Export Path:** Export path exactly as listed by the server, for example `/exports/backups`.
- **SubPath:** Optional directory inside the export, for example `archive`.
- **UID / GID:** Optional numeric user and group IDs entered in their separate fields. Leave both blank to match Windows Client for NFS anonymous access. ABSyncs reads `AnonymousUID` / `AnonymousGID` from the Windows NFS client settings and uses `65534` for either value if no override is set. Enter IDs only when you want to override this mapping.
- Configure the NFS server to export the directory to the ABSyncs host and allow its firewall/network rules for NFSv3 RPC and mount traffic. NFSv3 may use additional server-assigned ports, so allowing only TCP 111 may not be enough.
- NFS access is controlled by the server's export rules and UID/GID mapping; it does not use the username/password boxes.

For a Windows mount such as `mount -o anon \\192.168.127.96\srv\nfs\share Z:`, enter `192.168.127.96` as **Host**, `/srv/nfs/share` as **NFS Export Path**, leave **SubPath** blank, and leave **UID/GID** blank unless you have configured custom `AnonymousUID` / `AnonymousGID` values. If your Windows-mounted `Z:` drive works but a native NFS destination still fails, the direct NFS client may be incompatible with the RPC response from the server. Add `Z:\` as a **Local** destination to use the Windows NFS client mount and identity mapping.
**If the app reports `RPC corrupted`:** Windows `mount -o anon` uses the Windows NFS client, while the app connects through its own NFSv3 RPC client. The error therefore points to a protocol/client interoperability issue and changing UID/GID alone will not resolve it. As a workaround, mount the export with Windows first, then add the mounted drive (for example `Z:\`) as a **Local** destination. For diagnosis of the direct NFS connector, record the full error, NFS server software/version, export options, and whether the export uses TCP or UDP; server logs or a packet capture may be needed to identify the incompatible RPC response.

## FTP

Use only when the server offers FTP and the network is trusted.

- **Kind:** `Ftp`
- **Host:** FTP server DNS name or IP address.
- **Port:** `21` by default.
- **FTP Remote Path:** Starting directory, such as `/backups/uvd` (use `/` for the account root).
- **Username / Password:** FTP account credentials.
- Plain FTP does not encrypt credentials or file data. Do not use it over public Wi-Fi or an untrusted network. Choose SFTP when the server supports it.

## SFTP

Use an SSH file-transfer service. SFTP is a different protocol from FTP.

- **Kind:** `Sftp`
- **Host:** SSH server DNS name or IP address.
- **Port:** `22` by default.
- **SFTP Remote Path:** Directory writable by the account, such as `/home/backup/uvd`.
- **Username:** SSH account name.
- Authenticate with the account password, or select a private-key file. If the key is encrypted, enter its passphrase. The account must be allowed to use SFTP and access the chosen directory.
- The first connection uses the configured SSH client. Make sure the server host key is trusted through your normal SSH administration process.

## WebDAV

Use a WebDAV endpoint, preferably HTTPS. For services such as Nextcloud, generate an app password if the provider supports it.

- **Kind:** `WebDav`
- **WebDAV Server URL:** Full base URL, for example `https://cloud.example.com/remote.php/dav/files/alex/` or the provider's documented WebDAV URL.
- **Remote Path:** Optional folder beneath that endpoint, such as `/ABSyncs`.
- **Username / Password:** WebDAV account or app-password credentials.
- Confirm the server permits WebDAV methods such as `PROPFIND`, `MKCOL`, and `MOVE`; the connection test checks that the configured root can be accessed.
- Use HTTPS so credentials and content are encrypted in transit.

## S3-compatible object storage

Use AWS S3 or an S3-compatible provider such as **Backblaze B2**, **Cloudflare R2**, **DigitalOcean Spaces**, **IDrive e2**, **Hetzner Object Storage**, **Storj**, **Wasabi**, or **MinIO**.

- **Kind:** `S3`
- **Endpoint URL:** Leave empty for AWS S3. For another provider, enter its S3 endpoint, for example:
  - **Cloudflare R2:** `https://<account-id>.r2.cloudflarestorage.com`
  - **Backblaze B2:** `https://s3.<region>.backblazeb2.com`
  - **DigitalOcean Spaces:** `https://<region>.digitaloceanspaces.com`
  - **IDrive e2:** `https://<endpoint>.idrivee2.com`
  - **Hetzner Object Storage:** `https://<region>.your-objectstorage.com`
  - **Storj:** `https://gateway.storjshare.io`
  - **Wasabi:** `https://s3.<region>.wasabisys.com`
  - **MinIO:** `http://minio:9000` or `https://s3.example.com`
- **Bucket:** Existing bucket name.
- **Region:** Provider's exact region; use the provider's documented value (some S3-compatible services such as Cloudflare R2 use `auto`).
- **Prefix / Path:** Optional key prefix, such as `/backups/uvd`.
- **Access Key ID / Secret Key:** Create a dedicated key with access only to this bucket or prefix and the operations ABSyncs needs. Do not use a root/account-wide key.
- **Path-Style:** Keep the default (`true`) unless your S3-compatible provider requires virtual-host-style addressing.
- Start with an empty or dedicated prefix. Object storage may charge for storage, requests, and data transfer according to the provider's plan.

## Google Drive

- **Kind:** `GoogleDrive`
- **Sign in with Browser:** Use the button in the destination dialog, complete Google consent, then return to ABSyncs and test the connection.
- **OAuth Client / App ID:** Leave blank to use the built-in ABSyncs OAuth client, or enter your own Google Cloud Desktop app client ID.
- **Client Secret:** Usually leave blank for the built-in flow, or provide the secret associated with your own OAuth client if required.
- **Remote Path:** Optional ABSyncs folder label/path, for example `/ABSyncs`.
- ABSyncs requests Google's non-sensitive `https://www.googleapis.com/auth/drive.file` scope, which is limited to files and folders created by ABSyncs UVD or explicitly opened/shared with it.

## Dropbox

- **Kind:** `Dropbox`
- **Sign in with Browser:** Use the built-in ABSyncs client or supply your own Dropbox app's client ID.
- **OAuth Client / App ID:** Optional override when using your own Dropbox developer app.
- **Client Secret:** Optional override for the custom app, if required.
- **Remote Path:** Optional folder inside the app's Dropbox area, such as `/ABSyncs`.
- Authorize the Dropbox account and test the connection before saving.

## After saving

1. Select **Test Connection** and resolve any permission, path, DNS, or firewall error it reports.
2. Save the destination and confirm it appears as online on the dashboard.
3. Start with non-critical files and check the sync queue before adding important data.
4. Set **Read only** for sources that ABSyncs must never modify. For mirrored or pooled disks, understand the selected mode before relying on it as a backup.

The UVD CLI supports the same `Kind` values. Its commands and service installation are in the [ABSyncs UVD CLI Guide](ABSyncs-UVD-CLI-Guide.md).
