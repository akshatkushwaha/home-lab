---
layout: default
title: "Madcow Homelab"
description: "Self-Hosted Infrastructure, Services, and Private Cloud Portal"
---

# Madcow Homelab

Welcome to **madcow.fyi**, the central portal for the Madcow private homelab and cloud infrastructure.

Bare-metal hardware hosts all services across two dedicated machines (`personal` and `media`). Docker Compose runs each stack independently, ZFS pools store the data, and NetBird gives private network access.

---

> [!NOTE]
> All services require an active **NetBird** connection or local network access. Only the **5 shared apps** below are exposed through Nginx Proxy Manager (`*.madcow.fyi`). Admin tools stay off the reverse proxy and are reachable only on LAN or via the `Admin` NetBird group.

---

## Shared Services (`*.madcow.fyi` via NPM)

<div style="display: grid; grid-template-columns: repeat(auto-fill, minmax(280px, 1fr)); gap: 1.25rem; margin-top: 1.5rem; margin-bottom: 2rem;">

  <!-- Vaultwarden -->
  <div style="border: 1px solid #e1e4e8; border-radius: 8px; padding: 1.25rem; background: rgba(0, 0, 0, 0.02); display: flex; flex-direction: column; justify-content: space-between;">
    <div>
      <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 0.5rem;">
        <h3 style="margin: 0; font-size: 1.2rem;">Vaultwarden</h3>
        <span style="font-size: 0.75rem; background: #e3f2fd; color: #0d47a1; padding: 2px 8px; border-radius: 12px; font-weight: 600;">Security</span>
      </div>
      <p style="font-size: 0.9rem; color: #586069; margin: 0.5rem 0 1rem 0;">
        Bitwarden-compatible encrypted password and secrets manager with Web Crypto API protection.
      </p>
    </div>
    <a href="https://vault.madcow.fyi" target="_blank" style="display: inline-block; text-align: center; background: #0366d6; color: #ffffff; padding: 8px 14px; border-radius: 6px; text-decoration: none; font-weight: 600; font-size: 0.85rem;">
      Open Vault &rarr;
    </a>
  </div>

  <!-- Immich -->
  <div style="border: 1px solid #e1e4e8; border-radius: 8px; padding: 1.25rem; background: rgba(0, 0, 0, 0.02); display: flex; flex-direction: column; justify-content: space-between;">
    <div>
      <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 0.5rem;">
        <h3 style="margin: 0; font-size: 1.2rem;">Immich</h3>
        <span style="font-size: 0.75rem; background: #f3e5f5; color: #4a148c; padding: 2px 8px; border-radius: 12px; font-weight: 600;">Photos</span>
      </div>
      <p style="font-size: 0.9rem; color: #586069; margin: 0.5rem 0 1rem 0;">
        Photo and video backup server with face recognition and mobile synchronization.
      </p>
    </div>
    <a href="https://photos.madcow.fyi" target="_blank" style="display: inline-block; text-align: center; background: #0366d6; color: #ffffff; padding: 8px 14px; border-radius: 6px; text-decoration: none; font-weight: 600; font-size: 0.85rem;">
      Open Immich &rarr;
    </a>
  </div>

  <!-- Stirling PDF -->
  <div style="border: 1px solid #e1e4e8; border-radius: 8px; padding: 1.25rem; background: rgba(0, 0, 0, 0.02); display: flex; flex-direction: column; justify-content: space-between;">
    <div>
      <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 0.5rem;">
        <h3 style="margin: 0; font-size: 1.2rem;">Stirling-PDF</h3>
        <span style="font-size: 0.75rem; background: #e8f5e9; color: #1b5e20; padding: 2px 8px; border-radius: 12px; font-weight: 600;">Utilities</span>
      </div>
      <p style="font-size: 0.9rem; color: #586069; margin: 0.5rem 0 1rem 0;">
        Local PDF tool suite to split, merge, convert, OCR, and edit PDF files.
      </p>
    </div>
    <a href="https://pdf.madcow.fyi" target="_blank" style="display: inline-block; text-align: center; background: #0366d6; color: #ffffff; padding: 8px 14px; border-radius: 6px; text-decoration: none; font-weight: 600; font-size: 0.85rem;">
      Open PDF Tools &rarr;
    </a>
  </div>

  <!-- Jellyfin -->
  <div style="border: 1px solid #e1e4e8; border-radius: 8px; padding: 1.25rem; background: rgba(0, 0, 0, 0.02); display: flex; flex-direction: column; justify-content: space-between;">
    <div>
      <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 0.5rem;">
        <h3 style="margin: 0; font-size: 1.2rem;">Jellyfin</h3>
        <span style="font-size: 0.75rem; background: #fff3e0; color: #e65100; padding: 2px 8px; border-radius: 12px; font-weight: 600;">Media</span>
      </div>
      <p style="font-size: 0.9rem; color: #586069; margin: 0.5rem 0 1rem 0;">
        Open-source media server for movie, television, and audio libraries on all devices.
      </p>
    </div>
    <a href="https://jellyfin.madcow.fyi" target="_blank" style="display: inline-block; text-align: center; background: #0366d6; color: #ffffff; padding: 8px 14px; border-radius: 6px; text-decoration: none; font-weight: 600; font-size: 0.85rem;">
      Open Jellyfin &rarr;
    </a>
  </div>

  <!-- Jellyseerr -->
  <div style="border: 1px solid #e1e4e8; border-radius: 8px; padding: 1.25rem; background: rgba(0, 0, 0, 0.02); display: flex; flex-direction: column; justify-content: space-between;">
    <div>
      <div style="display: flex; align-items: center; justify-content: space-between; margin-bottom: 0.5rem;">
        <h3 style="margin: 0; font-size: 1.2rem;">Jellyseerr</h3>
        <span style="font-size: 0.75rem; background: #fff3e0; color: #e65100; padding: 2px 8px; border-radius: 12px; font-weight: 600;">Requests</span>
      </div>
      <p style="font-size: 0.9rem; color: #586069; margin: 0.5rem 0 1rem 0;">
        Media search and automatic request portal connected to Radarr and Sonarr.
      </p>
    </div>
    <a href="https://requests.madcow.fyi" target="_blank" style="display: inline-block; text-align: center; background: #0366d6; color: #ffffff; padding: 8px 14px; border-radius: 6px; text-decoration: none; font-weight: 600; font-size: 0.85rem;">
      Request Media &rarr;
    </a>
  </div>

</div>

---

## Admin-Only Services (Direct IP:Port — Not in NPM)

These services are excluded from Nginx Proxy Manager and blocked from the `Friends and Family` NetBird group. Access them directly over home LAN or the `Admin` NetBird group:

### Personal Machine (`192.168.0.100`)

| Service | Direct Address | Purpose |
| :--- | :--- | :--- |
| **Portainer CE** | `https://192.168.0.100:9443` | Unified Docker management for both machines |
| **Nginx Proxy Manager** | `http://192.168.0.100:81` | Reverse proxy console (5 shared apps only) |
| **Syncthing** | `http://192.168.0.100:8384` | Continuous file synchronization to ZFS storage |
| **Samba (`HomeDrive`)** | `smb://192.168.0.100/HomeDrive` | Local network drive |

### Media Machine (`192.168.0.101`)

The media pipeline uses TRaSH Guides atomic hardlinks for instant file organization with zero extra disk space:

| Service | Direct Address | Purpose |
| :--- | :--- | :--- |
| **Sonarr** | `http://192.168.0.101:8989` | TV series tracker and file organizer |
| **Radarr** | `http://192.168.0.101:7878` | Movie collection manager |
| **Prowlarr** | `http://192.168.0.101:9696` | Central indexer and tracker proxy |
| **Bazarr** | `http://192.168.0.101:6767` | Automatic subtitle manager |
| **qBittorrent** | `http://192.168.0.101:8080` | BitTorrent download client |
| **FlareSolverr** | `http://192.168.0.101:8191` | Cloudflare solver for indexers |

---

## Infrastructure Highlights

- **Two-Machine Isolation**: Irreplaceable personal services (`personal/`) and bulk media streaming (`media/`) run on separate hosts, managed together via Portainer Server + Agent.
- **Hard Access Separation**: Only the 5 shared apps are added to Nginx Proxy Manager; all admin tools stay off the reverse proxy and are reachable only via LAN or the `Admin` NetBird group.
- **ZFS Dataset Isolation**: Mirrored SSD datasets on the personal host (`fast/appdata`, `fast/photos`, `fast/storage`) replicate offsite via Sanoid and Syncoid, while the media host keeps bulk video (`tank/media`) off backup snapshots.
- **Zero-Trust Remote Access**: The router keeps all inbound ports closed, and a standalone Raspberry Pi runs NetBird and Pi-hole DNS for remote access.

For full infrastructure documentation, setup instructions, and recovery procedures, see the [Homelab Repository Documentation](https://github.com/akshatkushwaha/home-lab).
