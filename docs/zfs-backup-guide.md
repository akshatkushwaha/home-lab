# ZFS Snapshot and Backup Guide

This guide explains the per-machine ZFS storage architecture, automatic snapshot schedule, remote replication, and disaster recovery procedures for the split `personal` and `media` homelab hosts.

---

## Storage Architecture

### Personal Machine (`PERSONAL_IP=192.168.0.100`)

All irreplaceable data lives on a mirrored SSD pool (`fast`) and replicates offsite:

```text
ZFS SSD Mirror Pool: fast (2x SSD mirror)
│
├── fast/appdata (Mounted to ~/home-lab/personal/configs)
│   ├── Contents: NPM data & SSL certs, Portainer DB, Vaultwarden, Immich Postgres, Syncthing, Stirling-PDF
│   ├── Tuning: compression=lz4, atime=off, xattr=sa
│   ├── Snapshot Policy: Hourly (keep 48), Daily (keep 30), Monthly (keep 12)
│   └── Backup: Replicated offsite via zfs send / Syncoid
│
├── fast/photos (Mounted to ~/photos)
│   ├── Contents: Irreplaceable Immich photo and video libraries
│   ├── Tuning: compression=lz4, atime=off
│   ├── Snapshot Policy: Daily (keep 30), Monthly (keep 12), Yearly (keep 2)
│   └── Backup: Replicated offsite via Syncoid (CRITICAL BACKUP)
│
├── fast/storage (Mounted to ~/storage)
│   ├── Contents: Native SMB Share & Syncthing Offline Drive
│   ├── Tuning: compression=lz4, atime=off
│   ├── Snapshot Policy: Daily (keep 30), Monthly (keep 12), Yearly (keep 2)
│   └── Backup: Replicated offsite via Syncoid (CRITICAL BACKUP)
│
└── fast/cache (Mounted to ~/cache)
    ├── Contents: immich-ml/ (Downloaded machine learning model weights)
    ├── Tuning: compression=lz4, atime=off
    └── Backup: EXCLUDED from snapshots and remote replication (disposable cache)
```

### Media Machine (`MEDIA_IP=192.168.0.101`)

App configs and transcode cache sit on SSD (`fast`), while bulk movies and TV shows sit on a single unmirrored HDD (`tank`):

```text
ZFS SSD Pool: fast (1x SSD or optional 2x mirror)
│
├── fast/appdata (Mounted to ~/home-lab/media/configs)
│   ├── Contents: Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent, Jellyfin, Jellyseerr configs
│   ├── Tuning: compression=lz4, atime=off, xattr=sa
│   ├── Snapshot Policy: Daily (keep 14), Monthly (keep 6)
│   └── Backup: Local snapshots (optional offsite replication to backup host)
│
└── fast/cache (Mounted to ~/cache)
    ├── Contents: jellyfin/ (Transcode chunks)
    ├── Tuning: compression=lz4, atime=off
    └── Backup: EXCLUDED from snapshots and remote replication (disposable cache)

ZFS HDD Pool: tank (1x HDD, unmirrored)
│
└── tank/media (Mounted to ~/media)
    ├── Subdirectories: downloads/, movies/, tv/
    ├── Tuning: compression=lz4, recordsize=1M
    ├── Snapshot Policy: None
    └── Backup: EXCLUDED from remote replication (Sonarr and Radarr DBs automate recovery)
```

---

## Step 1: Make the ZFS Pools and Datasets

> [!WARNING]
> Clone the `~/home-lab` git repository **before** you make dataset mountpoints. If the mountpoint directories exist first, `git clone` fails.

### A. Personal Machine (`192.168.0.100`)

```bash
# 1. Install ZFS utilities
sudo apt update && sudo apt install -y zfsutils-linux

# 2. List physical drives by ID (avoid /dev/sdX)
ls -l /dev/disk/by-id/

# 3. Create mirrored SSD pool 'fast'
sudo zpool create -o ashift=12 -O compression=lz4 fast mirror \
    /dev/disk/by-id/<ssd-1-id> \
    /dev/disk/by-id/<ssd-2-id>

# 4. Cap ZFS ARC at 4 GB on a 16 GB RAM host so Immich ML keeps free memory
echo "options zfs zfs_arc_max=4294967296" | sudo tee /etc/modprobe.d/zfs.conf
sudo update-initramfs -u

# 5. Clone the repository
git clone <your-repo-url> ~/home-lab

# 6. Create datasets
sudo zfs create -o compression=lz4 -o atime=off -o xattr=sa -o mountpoint=/home/$USER/home-lab/personal/configs fast/appdata
sudo zfs create -o compression=lz4 -o atime=off -o mountpoint=/home/$USER/photos fast/photos
sudo zfs create -o compression=lz4 -o atime=off -o mountpoint=/home/$USER/storage fast/storage
sudo zfs create -o compression=lz4 -o atime=off -o mountpoint=/home/$USER/cache fast/cache

# 7. Create cache subdirectory and set ownership
mkdir -p /home/$USER/cache/immich-ml
sudo chown -R $USER:$USER /home/$USER/home-lab/personal/configs /home/$USER/photos /home/$USER/storage /home/$USER/cache
```

### B. Media Machine (`192.168.0.101`)

```bash
# 1. Install ZFS utilities
sudo apt update && sudo apt install -y zfsutils-linux

# 2. List physical drives by ID
ls -l /dev/disk/by-id/

# 3. Create SSD pool 'fast' and single-HDD pool 'tank'
sudo zpool create -o ashift=12 -O compression=lz4 fast /dev/disk/by-id/<media-ssd-id>
sudo zpool create -o ashift=12 -O compression=lz4 tank /dev/disk/by-id/<media-hdd-id>

# 4. Clone the repository
git clone <your-repo-url> ~/home-lab

# 5. Create datasets
sudo zfs create -o compression=lz4 -o atime=off -o xattr=sa -o mountpoint=/home/$USER/home-lab/media/configs fast/appdata
sudo zfs create -o compression=lz4 -o atime=off -o mountpoint=/home/$USER/cache fast/cache
sudo zfs create -o compression=lz4 -o recordsize=1M -o mountpoint=/home/$USER/media tank/media

# 6. Create subdirectories and set ownership
mkdir -p /home/$USER/cache/jellyfin /home/$USER/media/{downloads,movies,tv}
sudo chown -R $USER:$USER /home/$USER/home-lab/media/configs /home/$USER/cache /home/$USER/media
```

> [!NOTE]
> Keep `fast` below 80% used capacity on both machines so ZFS copy-on-write stays fast. Keep `downloads`, `movies`, and `tv` inside `tank/media` so atomic hardlinks work.

---

## Step 2: Set Up Automatic Snapshots (Sanoid)

Install Sanoid on both machines:

```bash
sudo apt update && sudo apt install -y sanoid
```

### Personal Machine `/etc/sanoid/sanoid.conf`

```ini
[fast/appdata]
    use_template = production
    recursive = yes

[fast/photos]
    use_template = personal_files
    recursive = yes

[fast/storage]
    use_template = personal_files
    recursive = yes

[fast/cache]
    use_template = ignore
    recursive = yes

[template_production]
    frequently = 0
    hourly = 48
    daily = 30
    monthly = 12
    yearly = 1
    autosnap = yes
    autoprune = yes

[template_personal_files]
    frequently = 0
    hourly = 12
    daily = 30
    monthly = 12
    yearly = 2
    autosnap = yes
    autoprune = yes

[template_ignore]
    autosnap = no
    autoprune = no
```

### Media Machine `/etc/sanoid/sanoid.conf`

```ini
[fast/appdata]
    use_template = media_appdata
    recursive = yes

[fast/cache]
    use_template = ignore
    recursive = yes

[tank/media]
    use_template = ignore
    recursive = yes

[template_media_appdata]
    frequently = 0
    hourly = 0
    daily = 14
    monthly = 6
    yearly = 0
    autosnap = yes
    autoprune = yes

[template_ignore]
    autosnap = no
    autoprune = no
```

Enable the timer on both machines:

```bash
sudo systemctl enable --now sanoid.timer
sudo zfs list -t snapshot -r fast/appdata
```

---

## Step 3: Remote Offsite Replication (Syncoid - Personal Machine)

Syncoid sends ZFS snapshots over SSH to a remote machine (a NAS, a second PC, or a cloud VPS).

> [!NOTE]
> A ZFS mirror protects against one drive failure, not theft, fire, or accidental removal. If you do not run a remote ZFS host, back up `~/home-lab/personal/configs`, `~/photos`, and `~/storage` with an encrypted cloud tool such as `restic` or `rclone`.

1. Generate an SSH key on the personal machine and copy it to your backup host:
   ```bash
   ssh-keygen -t ed25519 -N "" -f ~/.ssh/id_ed25519
   ssh-copy-id backupuser@remote-nas.lan
   ```
2. Create `/usr/local/bin/backup-personal.sh`:

```bash
#!/bin/bash
set -e

sanoid --take-snapshots

syncoid --no-privilege-elevation -r fast/appdata backupuser@remote-nas.lan:backup-tank/personal-configs
syncoid --no-privilege-elevation -r fast/photos  backupuser@remote-nas.lan:backup-tank/personal-photos
syncoid --no-privilege-elevation -r fast/storage backupuser@remote-nas.lan:backup-tank/personal-storage

echo "Personal homelab backup completed on $(date)"
```

3. Make it executable and schedule nightly at 3:00 AM (`sudo crontab -e`):
   ```bash
   sudo chmod +x /usr/local/bin/backup-personal.sh
   # 0 3 * * * /usr/local/bin/backup-personal.sh >> /var/log/homelab-backup.log 2>&1
   ```

*(Optional)* You can also replicate the media host's tiny `fast/appdata` dataset to `backup-tank/media-configs` on your backup host or personal machine.

---

## Disaster Recovery Runbook

### Scenario A: Restore One Corrupted Service or Database

> [!CAUTION]
> Remove active journal files (`-wal` and `-shm`) before restoring a `.db` file so newer WAL logs do not corrupt the restored database.

Example on the **media** machine (Radarr):

```bash
cd ~/home-lab/media
docker compose stop radarr

cd configs/.zfs/snapshot/
ls -la

rm -f ~/home-lab/media/configs/radarr/radarr.db*
cp -a <snapshot_name>/radarr/radarr.db* ~/home-lab/media/configs/radarr/

docker compose start radarr
```

---

### Scenario B: Media HDD Failure (`tank/media` on Media Machine)

1. Replace the failed HDD and recreate `tank/media`:

   ```bash
   sudo zpool create -f -o ashift=12 -O compression=lz4 tank /dev/disk/by-id/<new-hdd-id>
   sudo zfs create -o compression=lz4 -o recordsize=1M -o mountpoint=/home/$USER/media tank/media
   mkdir -p /home/$USER/media/{downloads,movies,tv}
   sudo chown -R $USER:$USER /home/$USER/media
   ```

2. Restart the media containers:

   ```bash
   cd ~/home-lab/media
   docker compose up -d qbittorrent sonarr radarr bazarr jellyfin
   ```

3. In **Radarr** and **Sonarr**, open **Wanted** -> **Missing** and trigger a search to re-download your library.

---

### Scenario C: Total Hardware Loss (Personal Machine)

1. Install ZFS utilities, Samba, and Docker:

   ```bash
   sudo apt update && sudo apt install -y zfsutils-linux samba
   curl -fsSL https://get.docker.com | sh
   sudo usermod -aG docker $USER
   ```

2. Clone the git repository first:

   ```bash
   git clone <repo-url> ~/home-lab
   ```

3. Restore critical ZFS datasets from your remote backup host into `fast`:

   ```bash
   LATEST_CONFIGS=$(ssh backupuser@remote-nas.lan "zfs list -t snapshot -o name -s creation -r backup-tank/personal-configs | tail -n 1")
   LATEST_PHOTOS=$(ssh backupuser@remote-nas.lan "zfs list -t snapshot -o name -s creation -r backup-tank/personal-photos | tail -n 1")
   LATEST_STORAGE=$(ssh backupuser@remote-nas.lan "zfs list -t snapshot -o name -s creation -r backup-tank/personal-storage | tail -n 1")

   ssh backupuser@remote-nas.lan "zfs send -R ${LATEST_CONFIGS}" | sudo zfs receive fast/appdata
   ssh backupuser@remote-nas.lan "zfs send -R ${LATEST_PHOTOS}" | sudo zfs receive fast/photos
   ssh backupuser@remote-nas.lan "zfs send -R ${LATEST_STORAGE}" | sudo zfs receive fast/storage
   ```

4. Set mountpoints, create the disposable `fast/cache` dataset, and fix ownership:

   ```bash
   sudo zfs set mountpoint=/home/$USER/home-lab/personal/configs fast/appdata
   sudo zfs set mountpoint=/home/$USER/photos fast/photos
   sudo zfs set mountpoint=/home/$USER/storage fast/storage
   sudo zfs create -o compression=lz4 -o atime=off -o mountpoint=/home/$USER/cache fast/cache
   mkdir -p /home/$USER/cache/immich-ml
   sudo chown -R $USER:$USER /home/$USER/home-lab/personal/configs /home/$USER/photos /home/$USER/storage /home/$USER/cache
   ```

5. Restore `~/home-lab/personal/.env` (or copy from `example.env`), reconfigure `/etc/samba/smb.conf`, and start the stack:

   ```bash
   cd ~/home-lab/personal
   docker compose up -d
   ```

Your personal data, Vaultwarden vault, Immich photos, NPM certificates, and Portainer setup return intact. Because the media machine is separate, movies and TV streaming stay completely unaffected during recovery.
