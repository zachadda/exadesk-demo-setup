# EXADesk

An Exasol 2025.2.1 database running on a Minisforum mini PC — lovingly named **EXADesk**. Built for price-performance demos, proving you don't need a rack of servers or an expensive cloud compute database to run a high-performance analytical database.

## What is this?

EXADesk is a single-node Exasol deployment running on consumer desktop hardware. It's designed to show what Exasol can do on modest hardware — perfect for demos, benchmarks, and proof-of-concept work.

## Hardware Specs

| Component | Spec |
|-----------|------|
| **Machine** | Minisforum EliteMini Series |
| **CPU** | AMD Ryzen 9 8945HS — 8 cores / 16 threads @ up to 5.26 GHz |
| **RAM** | 64 GB DDR5 |
| **Storage** | 1 TB Kingston NVMe SSD (215 GB to Exasol, see Disk Layout) |
| **GPU** | AMD Radeon 780M (integrated) |
| **Form Factor** | Mini PC (~5" x 5" x 2") |

## Software

| Component | Version |
|-----------|---------|
| **Exasol** | 2025.2.1 |
| **c4** | 4.29.0 |
| **OS** | Ubuntu 22.04.5 LTS |

## Disk Layout

| Partition | Size | Purpose |
|-----------|------|---------|
| nvme0n1p2 | 93 GB | OS (Ubuntu, xfs `/`) |
| nvme0n1p3 | 215 GB | Exasol data (raw) |
| nvme0n1p4 | 215 GB | `/data` (xfs, fstab by UUID, `nofail`), symlinked as `~/data` |
| nvme0n1p5 | 215 GB | Spare (blank) |
| nvme0n1p6 | 215 GB | Spare (blank) |

Exasol was shrunk from 4 partitions to 1 in October 2026 to free space for non-Exasol work. Put large media in `~/data`, not under `~` (root).

- **Grow Exasol later:** add `p5` to the storage pool (`st_device_add` / `st_volume_enlarge` via `confd_client`), or reinstall with `DISK_PATHS="/dev/nvme0n1p3 /dev/nvme0n1p5"`. Keep `p5` empty if you may need it.
- **DB memory:** 32 GiB (of 60). `CCC_PLAY_DB_MEM_SIZE` in the c4 config is ignored by this c4 version, so a fresh install comes up with 2 GiB. Set it after install:
  `confd_client db_stop db_name: Exasol` → `confd_client db_configure db_name: Exasol mem_size: 32768MiB` → `confd_client db_start db_name: Exasol`
- **License:** a bare `c4 host play` comes up on the BYOL default license (10 GB raw-data cap). `install.sh` copies the license in after deploy; if you bypass it, upload `~/v8_unlimited_lic_2407000925.exasol_license` (expires 2030-12-31) with `confd_client license_upload` (param `license` = full file contents) and check with `confd_client license_info`.
- **Admin UI:** a new deployment replaces `exasol-admin-ui.service` with c4's stock unit, which works on c4 4.29 (it finds `dist/apps/admin` on its own) but isn't started until c4 restarts. After a reinstall run `sudo systemctl start exasol-admin-ui` and check `https://192.168.5.58:8443`.

## Backups

- Nightly full backup `daily_2am` (level 0, 02:00, expires 1 week) to remote volume `v_s3_backup` (id 10001), S3 bucket `zaad-exadesk-backups` (us-east-2).
- Bucket lifecycle rule `expire-old-backups-7d` deletes objects after 7 days.
- Connection details: `_scratch/exasol-backup.env` (local, gitignored); secret in macOS Keychain `exadesk_s3_backup_secret`; full copy on the box at `~/exasol-backup.env`.
- Restore was tested 2026-10-24 (~24 min for 31 GiB): `remote_volume_add` with `remote_volume_id` as an integer, `db_backup_list show_foreign: true` to find backups from the previous DB instance, then `db_restore restore_type: blocking` (returns immediately; watch `db_info` → `operation: N % (Restore)`).

## Maintenance

- Check `df -h /` every few months. Root filled to 100% in October 2026 from old VS Code extension versions (`~/.vscode/extensions`), which crashed Exasol on restart. Prune old `anthropic.claude-code-*` versions there.

## Network Architecture

EXADesk sits on a home network behind CGNAT. Remote access is provided through a Tailscale VPN mesh and an EC2 HAProxy relay:

```
Internet / Work Laptop
        |
        | Public internet
        |
EC2 (HAProxy relay) ── Frankfurt
        |
        | Tailscale (WireGuard encrypted)
        |
EXADesk (Minisforum) ── Home network
        |
Exasol 2025.2.1
```

See [NETWORK_SETUP.md](NETWORK_SETUP.md) for full details.

## Access

| Service | Local | Remote (via EC2) |
|---------|-------|-----------------|
| Database (JDBC) | `192.168.5.58:8563` | `52.28.97.243:8563` |
| Admin UI | `https://192.168.5.58:8443` | `https://52.28.97.243:8443` |
| Admin API | `192.168.5.58:4444` | `52.28.97.243:4444` |
| BucketFS | `192.168.5.58:2580-2581` | `52.28.97.243:2580-2581` |

JDBC connection string:
```
jdbc:exa:52.28.97.243:8563
```

## What's in this repo?

| File | Description |
|------|-------------|
| `install.sh` | Automated Exasol install script — handles disk prep, deployment, c4 upgrade, and Admin UI setup |
| `config` | c4 deployment configuration |
| `haproxy.cfg` | HAProxy config running on EC2 for remote access relay |
| `NETWORK_SETUP.md` | Detailed network architecture and troubleshooting guide |
| `HEALTH_CHECK.md` | Auto-recovery system: verifies TPC-H schemas hourly and on boot, restores from S3 if data is missing |
| `check-and-restore-db.sh` | Health check + auto-restore script (paired with the systemd units in `systemd/`) |
| `systemd/` | Service + timer units that run the health check on boot and hourly |
| `setup.sh` | Original setup script |
| `ubuntu-c4.sh` | EC2 SSH reference |

## Quick Start

### Fresh install
```bash
# Place exasol-2025.2.1.tar.gz in ~/
sudo bash install.sh
```

### Connect from anywhere
```bash
# JDBC
jdbc:exa:52.28.97.243:8563

# Admin UI
https://52.28.97.243:8443
```

## Why EXADesk?

- **Price**: A Minisforum with these specs costs ~$600-800. Compare that to cloud compute costs for 8 cores and 64 GB RAM running 24/7.
- **Performance**: NVMe SSD + 8-core Zen 4 + 64 GB RAM is more than enough to crunch through analytical workloads and TPC-H benchmarks.
- **Simplicity**: One box, one script, fully automated install. No cluster management overhead.
- **Portability**: Small enough to carry to a demo. Runs anywhere with a power outlet and WiFi.
