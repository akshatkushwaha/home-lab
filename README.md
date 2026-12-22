# Automated Homelab and Media Server

This repository holds a two-machine homelab setup built with Docker Compose and native Linux services. Infrastructure is split into two independent stacks so irreplaceable personal data and bulk media live on separate hosts:

- **`personal/` (`PERSONAL_IP=192.168.0.100`)**: Photos (Immich), password vault (Vaultwarden), personal drive (Samba & Syncthing), PDF tools (Stirling-PDF), the single **Nginx Proxy Manager** for both machines, and **Portainer CE Server**.
- **`media/` (`MEDIA_IP=192.168.0.101`)**: Movies and TV shows only (Jellyfin, Jellyseerr, Radarr, Sonarr, Bazarr, Prowlarr, qBittorrent, FlareSolverr) plus **Portainer Agent** managed from the personal server.

Both machines use ZFS snapshots, TRaSH Guides atomic hardlinks on the media host, and a standalone Raspberry Pi running Pi-hole and NetBird Cloud.

---

## Repository Structure

```text
home-lab/
├── personal/
│   ├── docker-compose.yml   # Personal stack + single NPM + Portainer Server
│   └── example.env          # Environment template for the personal machine
├── media/
│   ├── docker-compose.yml   # Media stack + Portainer Agent
│   └── example.env          # Environment template for the media machine
├── docs/
│   ├── media-stack-guide.md
│   ├── pihole-netbird-guide.md
│   └── zfs-backup-guide.md
├── index.md                 # Portal landing page (madcow.fyi)
└── README.md
```

---

## Architecture Overview

```mermaid
flowchart TD
    subgraph Internet ["External and Remote Access"]
        Owner["Owner Client (5G)"]
        Guest["Friends and Family Client"]
        DomainDNS["Custom Domain and DNS (madcow.fyi)"]
        NetBirdNet["NetBird Mesh Network (Cloud)"]
    end

    subgraph Hardware_Pi ["Standalone Hardware (Raspberry Pi - 192.168.0.50)"]
        PiHole["Pi-hole (Ad-Block and Local DNS)"]
        PiNetBird["NetBird Routing Peer (LAN Bridge)"]
    end

    subgraph PersonalServer ["Personal Machine (192.168.0.100 / personal_net)"]
        NPM["Nginx Proxy Manager (:80, :443, :81)\nSingle Proxy for Both Machines"]
        Portainer["Portainer CE Server (:8000, :9443)"]
        Vault["Vaultwarden"]
        Immich["Immich (Server :2283, ML, Redis, PGVector)"]
        Stirling["Stirling-PDF (:8085)"]
        Syncthing["Syncthing (:8384)"]
        SMB["Native Samba Server (:445)"]
    end

    subgraph MediaServer ["Media Machine (192.168.0.101 / media_net)"]
        PortainerAgent["Portainer Agent (:9001)"]
        Jellyfin["Jellyfin (:8096)"]
        Jellyseerr["Jellyseerr (:5055)"]
        ArrStack["Radarr, Sonarr, Bazarr, Prowlarr, FlareSolverr, qBittorrent"]
    end

    subgraph PersonalStorage ["Personal ZFS SSD Mirror (fast)"]
        P_Appdata["fast/appdata (personal/configs)\nHourly Snapshots + Offsite Backup"]
        P_Photos["fast/photos (~/photos)\nDaily Snapshots + Offsite Backup"]
        P_Storage["fast/storage (~/storage)\nDaily Snapshots + Offsite Backup"]
        P_Cache["fast/cache (~/cache/immich-ml)\nNo Backup Snapshots"]
    end

    subgraph MediaStorage ["Media ZFS Storage"]
        M_Appdata["fast/appdata (media/configs)\nLocal Snapshots Only"]
        M_Cache["fast/cache (~/cache/jellyfin)\nNo Backup Snapshots"]
        M_Media["tank/media (~/media - HDD)\nMovies, TV, Downloads\nNo Backup Snapshots"]
    end

    Owner -->|NetBird Full LAN| PiNetBird
    Guest -->|NetBird Restricted Ports| PiNetBird
    PiNetBird -->|192.168.0.100| PersonalServer
    PiNetBird -->|192.168.0.101| MediaServer
    Owner -->|Encrypted DNS| PiHole
    Guest -->|Encrypted DNS| PiHole
    DomainDNS -->|DNS-01 Challenge| NPM

    NPM -->|personal_net| Vault
    NPM -->|personal_net| Immich
    NPM -->|personal_net| Stirling
    NPM -->|LAN 192.168.0.101| Jellyfin
    NPM -->|LAN 192.168.0.101| Jellyseerr
    Portainer -->|TCP 9001| PortainerAgent

    SMB --> P_Storage
    Syncthing --> P_Storage
    Immich --> P_Photos
    Immich --> P_Appdata
    Immich --> P_Cache
    Vault --> P_Appdata
    NPM --> P_Appdata

    Jellyseerr -->|media_net| ArrStack
    ArrStack --> M_Appdata
    ArrStack --> M_Media
    Jellyfin --> M_Media
    Jellyfin --> M_Cache
```

---

## Services Directory

Only the **5 shared apps** (**Vaultwarden**, **Immich**, **Stirling-PDF**, **Jellyfin**, and **Jellyseerr**) are exposed through Nginx Proxy Manager (`*.madcow.fyi`). All admin tools stay off NPM and are accessed directly by IP:port over LAN or the `Admin` NetBird group.

### Personal Machine (`PERSONAL_IP=192.168.0.100`, `personal/`)

| Category | Service | Access | Host Port | Access URL | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Proxy and Admin** | [Nginx Proxy Manager](https://nginxproxymanager.com) | Admin only | `80`, `443`, `81` | `http://<personal-ip>:81` | Single reverse proxy (5 shared apps only) |
| | [Portainer CE](https://www.portainer.io) | Admin only | `8000`, `9443` | `https://<personal-ip>:9443` | Manages Docker on both machines |
| **Storage and Drive** | [Samba (Native SMB)](https://www.samba.org) | Admin only | `445`, `139` | `smb://<personal-ip>/HomeDrive` | Local network drive |
| | [Syncthing](https://syncthing.net) | Admin only | `8384`, `22000`, `21027/udp` | `http://<personal-ip>:8384` | File sync and offline drive |
| **Security** | [Vaultwarden](https://github.com/dani-garcia/vaultwarden) | Shared (NPM) | Via NPM | `https://vault.madcow.fyi` | Self-hosted Bitwarden password vault |
| **Photos** | [Immich](https://immich.app) | Shared (NPM) | `2283` | `https://photos.madcow.fyi` | Self-hosted photo and video backup |
| **Utilities** | [Stirling-PDF](https://github.com/Stirling-Tools/Stirling-PDF) | Shared (NPM) | `8085` | `https://pdf.madcow.fyi` | Local PDF tool suite |

### Media Machine (`MEDIA_IP=192.168.0.101`, `media/`)

| Category | Service | Access | Host Port | Access URL | Purpose |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Admin Agent** | [Portainer Agent](https://docs.portainer.io/admin/environments/add/docker/agent) | Admin only | `9001` | Connected from Portainer CE | Remote Docker management endpoint |
| **Streaming** | [Jellyfin](https://jellyfin.org) | Shared (NPM) | `8096` | `https://jellyfin.madcow.fyi` | Open-source media server (movies and TV) |
| | [Jellyseerr](https://github.com/Fallenbagel/jellyseerr) | Shared (NPM) | `5055` | `https://requests.madcow.fyi` | Media request interface |
| **Automation** | [Radarr](https://radarr.video) | Admin only | `7878` | `http://<media-ip>:7878` | Movie collection manager |
| | [Sonarr](https://sonarr.tv) | Admin only | `8989` | `http://<media-ip>:8989` | TV series collection manager |
| | [Bazarr](https://www.bazarr.media) | Admin only | `6767` | `http://<media-ip>:6767` | Subtitle manager for Sonarr and Radarr |
| | [Prowlarr](https://prowlarr.com) | Admin only | `9696` | `http://<media-ip>:9696` | Torrent and Usenet indexer proxy |
| | [qBittorrent](https://www.qbittorrent.org) | Admin only | `8080`, `6881` | `http://<media-ip>:8080` | Torrent download client |
| | [FlareSolverr](https://github.com/FlareSolverr/FlareSolverr) | Admin only | `8191` | `http://<media-ip>:8191` | Cloudflare solver for indexers |

---

## Storage Architecture and ZFS Dataset Layout

### Personal Machine (`fast` SSD Mirror Pool)

```text
ZFS SSD Mirror Pool (fast)
├── fast/appdata (Mounted to ~/home-lab/personal/configs)
│   ├── NPM data & Let's Encrypt certificates
│   ├── Portainer CE database, Vaultwarden vault, Syncthing & Stirling-PDF configs
│   ├── Immich PostgreSQL database & pgvector data
│   └──> SNAPSHOT & REPLICATE OFFSITE (Hourly snapshots)
│
├── fast/photos (Mounted to ~/photos)
│   ├── Immich photo and video libraries
│   └──> SNAPSHOT & REPLICATE OFFSITE (Daily snapshots)
│
├── fast/storage (Mounted to ~/storage)
│   ├── Native Samba SMB share (Live network drive)
│   ├── Syncthing storage folder (Offline laptop sync)
│   └──> SNAPSHOT & REPLICATE OFFSITE (Daily snapshots)
│
└── fast/cache (Mounted to ~/cache)
    └── immich-ml/ (Downloaded machine learning model cache)
    └──> EXCLUDED FROM SNAPSHOTS (Disposable cache)
```

### Media Machine (`fast` SSD + `tank` HDD)

```text
ZFS SSD Pool (fast)
├── fast/appdata (Mounted to ~/home-lab/media/configs)
│   ├── Sonarr, Radarr, Bazarr, Prowlarr, qBittorrent, Jellyfin, Jellyseerr configs
│   └──> LOCAL SNAPSHOTS (Lightweight rollback protection)
│
└── fast/cache (Mounted to ~/cache)
    └── jellyfin/ (Transcoding chunks & image cache)
    └──> EXCLUDED FROM SNAPSHOTS (Disposable cache)

ZFS HDD Pool (tank - Single Drive, No Mirror)
└── tank/media (Mounted to ~/media)
    ├── downloads/ (qBittorrent active & completed downloads)
    ├── movies/    (Curated movie library)
    └── tv/        (Curated TV show library)
    └──> EXCLUDED FROM BACKUPS (Multi-terabyte disposable media)
```

---

## Setup Procedure

### Step 1: Prepare Both Ubuntu Hosts

1. On **both** machines, update packages and install Docker and ZFS utilities. Install `samba` on the **personal** machine only:

```bash
sudo apt update && sudo apt upgrade -y
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
sudo apt install -y zfsutils-linux

# Personal machine only:
sudo apt install -y samba

newgrp docker
docker --version
docker compose version
zfs --version
```

2. Check your user UID and GID (`id -u` / `id -g`). If not `1000`, update `PUID` and `PGID` in each machine's `.env` file.

---

### Step 2: Assign One Static LAN IP Per Machine (Netplan)

Assign one static IP on each machine's Netplan config (and reserve both in your router DHCP settings):

- **Personal Machine (`PERSONAL_IP`)**: `192.168.0.100/24`
- **Media Machine (`MEDIA_IP`)**: `192.168.0.101/24`

Example `/etc/netplan/00-installer-config.yaml`:

```yaml
network:
  version: 2
  ethernets:
    <interface>:
      dhcp4: false
      addresses:
        - 192.168.0.100/24 # Use 192.168.0.101/24 on the media machine
      routes:
        - to: default
          via: 192.168.0.1
      nameservers:
        addresses:
          - 192.168.0.50
```

Apply and verify:

```bash
sudo netplan try
sudo netplan apply
ip -4 addr show <interface>
```

---

### Step 3: Clone Repo and Create ZFS Pools & Datasets

Clone the repository into `~/home-lab` **before** creating dataset mountpoints on each host. For full ZFS pool creation, ARC tuning, Sanoid, and Syncoid instructions, see [docs/zfs-backup-guide.md](docs/zfs-backup-guide.md).

#### Personal Machine (`192.168.0.100`)

```bash
git clone <your-repo-url> ~/home-lab

# Create mirrored SSD pool 'fast' (replace disk IDs)
sudo zpool create -o ashift=12 -O compression=lz4 fast mirror \
    /dev/disk/by-id/<ssd-1-id> \
    /dev/disk/by-id/<ssd-2-id>

# Create datasets
sudo zfs create -o compression=lz4 -o atime=off -o xattr=sa -o mountpoint=/home/$USER/home-lab/personal/configs fast/appdata
sudo zfs create -o compression=lz4 -o atime=off -o mountpoint=/home/$USER/photos fast/photos
sudo zfs create -o compression=lz4 -o atime=off -o mountpoint=/home/$USER/storage fast/storage
sudo zfs create -o compression=lz4 -o atime=off -o mountpoint=/home/$USER/cache fast/cache

mkdir -p ~/cache/immich-ml
sudo chown -R $USER:$USER ~/home-lab/personal/configs ~/photos ~/storage ~/cache
```

#### Media Machine (`192.168.0.101`)

```bash
git clone <your-repo-url> ~/home-lab

# Create SSD pool 'fast' (single or mirrored) and HDD pool 'tank' (replace disk IDs)
sudo zpool create -o ashift=12 -O compression=lz4 fast /dev/disk/by-id/<media-ssd-id>
sudo zpool create -o ashift=12 -O compression=lz4 tank /dev/disk/by-id/<media-hdd-id>

# Create datasets
sudo zfs create -o compression=lz4 -o atime=off -o xattr=sa -o mountpoint=/home/$USER/home-lab/media/configs fast/appdata
sudo zfs create -o compression=lz4 -o atime=off -o mountpoint=/home/$USER/cache fast/cache
sudo zfs create -o compression=lz4 -o recordsize=1M -o mountpoint=/home/$USER/media tank/media

mkdir -p ~/cache/jellyfin ~/media/{downloads,movies,tv}
sudo chown -R $USER:$USER ~/home-lab/media/configs ~/cache ~/media
```

---

### Step 4: Set Up Personal Cloud Storage (Personal Machine Only)

#### A. Samba (`HomeDrive`)

Edit `/etc/samba/smb.conf`:

```ini
[global]
    interfaces = 192.168.0.100
    bind interfaces only = yes

[HomeDrive]
    comment = Personal Cloud Storage (ZFS)
    path = /home/%u/storage
    read only = no
    browsable = yes
    valid users = %u
    create mask = 0664
    directory mask = 0775
```

> [!NOTE]
> The `%u` macro expects the client username to match your Linux username. Replace `%u` with your literal username if clients connect differently.

```bash
sudo smbpasswd -a $USER
sudo systemctl restart smbd
```

#### B. Syncthing

Open `http://<personal-ip>:8384`, pair your devices, and add these ignore patterns (`.stignore`):

```text
(?d).DS_Store
(?d)Thumbs.db
(?d)._*
(?d).sync
```

---

### Step 5: Configure Environment Files and Start Both Stacks

#### Personal Machine

```bash
cd ~/home-lab/personal
cp example.env .env
chmod 600 .env
nano .env   # Set PERSONAL_IP, IMMICH_DB_PASSWORD, VAULTWARDEN_DOMAIN

docker compose config
docker compose up -d
docker compose ps
```

#### Media Machine

```bash
cd ~/home-lab/media
cp example.env .env
chmod 600 .env
nano .env   # Set MEDIA_IP

# Restrict Portainer Agent port 9001 to the personal machine only
sudo ufw allow from 192.168.0.100 to any port 9001 proto tcp

docker compose config
docker compose up -d
docker compose ps
```

---

### Step 6: Connect Portainer Agent (Media -> Personal)

1. Open Portainer CE on the personal machine at `https://<personal-ip>:9443`.
2. Go to **Environments** -> **Add environment** -> **Docker Standalone** -> **Agent**.
3. Enter a name (for example, `media-server`) and **Environment address**: `192.168.0.101:9001`.
4. Click **Connect**. You can now manage containers on both machines from one Portainer UI.

---

### Step 7: Set Up the Single Nginx Proxy Manager (`http://<personal-ip>:81`)

> [!NOTE]
> The single NPM instance on the personal machine handles SSL (Cloudflare DNS-01 wildcard certificate for `*.madcow.fyi` and `madcow.fyi`) and reverse proxies **only the 5 shared apps** allowed for Friends and Family. Admin tools stay off NPM so Friends and Family have a hard network-level block.

1. Open `http://<personal-ip>:81`, sign in (`admin@example.com` / `changeme`), and update your email and password.
2. Create a wildcard Let's Encrypt certificate for `*.madcow.fyi` and `madcow.fyi` using **DNS Challenge** + **Cloudflare**.
3. Add proxy hosts for **shared personal** services (resolved on `personal_net`):
   - `vault.madcow.fyi` -> `http://vaultwarden:80`
   - `photos.madcow.fyi` -> `http://immich-server:2283`
   - `pdf.madcow.fyi` -> `http://stirling-pdf:8080`
4. Add proxy hosts for **shared media** services (reached over LAN via `MEDIA_IP`):
   - `jellyfin.madcow.fyi` -> `http://192.168.0.101:8096`
   - `requests.madcow.fyi` -> `http://192.168.0.101:5055`
5. Enable **Force SSL**, **HTTP/2 Support**, and **Websockets Support** on each host using the wildcard certificate.

> [!NOTE]
> Do **not** add `portainer`, `npm`, `syncthing`, `sonarr`, `radarr`, `prowlarr`, `bazarr`, `qbittorrent`, or `flaresolverr` to NPM. Access them directly by IP:port over LAN or your `Admin` NetBird group.

---

### Step 8: Configure Core Services

1. **Vaultwarden**: Open `https://vault.madcow.fyi`, create your admin account, set `VAULTWARDEN_SIGNUPS_ALLOWED=false` in `personal/.env`, and run `docker compose up -d vaultwarden` inside `~/home-lab/personal`.
2. **Immich**: Open `http://<personal-ip>:2283` (or `https://photos.madcow.fyi`) and create your admin account. Uploads are stored in `~/photos` (`fast/photos`).
3. **Stirling-PDF**: Optionally set `STIRLING_ENABLE_SECURITY=true` in `personal/.env` if you want login accounts enabled.
4. **Media Stack**: Follow [docs/media-stack-guide.md](docs/media-stack-guide.md) to configure qBittorrent, Prowlarr, FlareSolverr, Radarr, Sonarr, Bazarr, Jellyfin, and Jellyseerr on the media machine.

---

### Step 9: Standalone Raspberry Pi (Pi-hole and NetBird)

1. Point only the **5 shared subdomains** (`vault`, `photos`, `pdf`, `jellyfin`, `requests` under `madcow.fyi`) in Pi-hole Local DNS to `PERSONAL_IP` (`192.168.0.100`). Leave bare `madcow.fyi` out so GitHub Pages resolves normally.
2. In NetBird Cloud, define separate resources for `192.168.0.100/32` (`Personal Server`), `192.168.0.101/32` (`Media Server`), and `192.168.0.0/24` (`Complete LAN`).
3. Allow `Friends and Family` only `TCP 443` on `Personal Server` (plus `2283`/`8085` on `Personal Server` and `8096`/`5055` on `Media Server` only if they use raw IP:port in mobile apps).

For full step-by-step instructions, see [docs/pihole-netbird-guide.md](docs/pihole-netbird-guide.md).

---

### Step 10: ZFS Snapshots and Backups

Back up the **personal** machine offsite (`fast/appdata`, `fast/photos`, `fast/storage`). On the **media** machine, snapshot `fast/appdata` locally and exclude `tank/media` and `fast/cache`.

See [docs/zfs-backup-guide.md](docs/zfs-backup-guide.md) for Sanoid, Syncoid, and disaster recovery runbooks.
