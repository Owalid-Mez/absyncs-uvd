# Release Notes — ABSyncs UVD

## v1.0.5 (December 2026)

### What's New
- **Embedded Local Web Dashboard (`absyncs-uvd web` / `mount --web`):**
  - Manage virtual disks, mount/unmount, sync/probe, storage destinations, and offline `.absreq`/`.abslic` licensing from any browser on Linux (including headless servers via SSH port-forwarding) and Windows.
- **Expanded S3-Compatible Storage Support & Documentation:**
  - Updated destination setup documentation and website with endpoint guidance for **Amazon S3**, **Backblaze B2**, **Cloudflare R2**, **DigitalOcean Spaces**, **IDrive e2**, **Hetzner Object Storage**, **Storj**, **Wasabi**, and **MinIO**.
- **Google Drive Integration (`drive.file` Scope):**
  - Re-enabled Google Drive using the non-sensitive `drive.file` scope (accesses only files and folders created by or explicitly opened with ABSyncs UVD), aligned with Google Brand Verification requirements.
- **Binary Protection:**
  - Added Obfuscar symbol renaming, string hiding, method optimization, and `SuppressIldasm` to Windows release assemblies in the installer pipeline.
- **Documentation Updates:**
  - Updated [CLI Guide](docs/ABSyncs-UVD-CLI-Guide.md) and [Destination Setup Guide](docs/ABSyncs-UVD-Destination-Setup-Guide.md) to v1.0.5.
  - Added dedicated [Linux User Guide](docs/ABSyncs-UVD-Linux-Guide.md).

---

## v1.0.4
- Previous maintenance release for Windows & Linux UVD.
