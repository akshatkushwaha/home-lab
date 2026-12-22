# Standalone Raspberry Pi Guide (Pi-hole and NetBird Cloud)

This guide gives step-by-step instructions to set up a Raspberry Pi with **Pi-hole** for network-wide ad block and **NetBird Cloud** as a routing peer. It routes traffic cleanly to both the **Personal** (`192.168.0.100`) and **Media** (`192.168.0.101`) machines without open router ports.

---

## Architecture Goals

1. **High-Availability DNS**: DNS stays online when either server reboots, runs ZFS scrubs, or updates containers.
2. **Whole-Home Ad Block**: Pi-hole blocks ads, trackers, and telemetry on smart TVs, phones, tablets, and computers with no client software.
3. **Split-Tunnel Mobile DNS**: When you use 5G away from home, your phone connects to NetBird for ad block and LAN access at full cellular speed.
4. **Subnet Route Bridge**: The Pi bridges your NetBird network to your home network (`192.168.0.0/24`) so you can reach both servers remotely.

---

## Step 1: Install Raspberry Pi OS

1. Download the [Raspberry Pi Imager](https://www.raspberrypi.com/software/).
2. Select **Raspberry Pi OS Lite (64-bit)** because a desktop interface is not necessary.
3. Click the gear icon (**Settings**) and set these options:
   * Set the hostname to `pihole`.
   * Turn on SSH with a password or an authorized public key.
   * Set your username and password.
   * Enter Wi-Fi credentials only if you cannot use an Ethernet cable (Ethernet gives better DNS reliability).
4. Write the image to the SD card and start your Raspberry Pi.
5. In your router admin panel, make a static DHCP reservation for the Pi (for example, `192.168.0.50`).

---

## Step 2: Install Pi-hole

1. Connect to the Raspberry Pi through SSH:

```bash
ssh <user>@192.168.0.50
```

2. Run the Pi-hole installation script:

```bash
curl -sSL https://install.pi-hole.net | bash
```

3. Select these options when the installer prompts you:
   * **Interface**: Select `eth0` (Ethernet) or `wlan0` (Wi-Fi).
   * **Upstream DNS Provider**: Select Cloudflare (`1.1.1.1`), Quad9 (`9.9.9.9`), or Google (`8.8.8.8`).
   * **Blocklist**: Accept the default StevenBlack unified hosts list.
   * **Web Admin Interface**: Select **Yes**.
   * **Web Server (lighttpd)**: Select **Yes**.

4. Set your web interface password after installation finishes:

```bash
sudo pihole -a -p
```

5. Open the Pi-hole dashboard at `http://192.168.0.50/admin`.
6. Go to **Settings** -> **DNS** -> **Interface settings**, select **Permit all origins**, and click **Save**.
   * This setting lets Pi-hole answer DNS queries from the NetBird tunnel interface (`wt0`).

---

## Step 3: Install NetBird and Set Up Linux IP Forward

1. Open the [NetBird Cloud Dashboard](https://app.netbird.io) and make a free account.
2. Run this command to install NetBird on the Raspberry Pi:

```bash
curl -fsSL https://pkgs.netbird.io/install.sh | sh
```

### Turn On Linux IP Forward

NetBird needs Linux IP forward settings to route traffic to your home LAN subnet.

3. Run these commands to turn on IPv4 and IPv6 packet forward settings:

```bash
echo 'net.ipv4.ip_forward = 1' | sudo tee -a /etc/sysctl.d/99-netbird.conf
echo 'net.ipv6.conf.all.forwarding = 1' | sudo tee -a /etc/sysctl.d/99-netbird.conf
sudo sysctl -p /etc/sysctl.d/99-netbird.conf
```

### Connect the Raspberry Pi to NetBird Cloud

4. Run this command on the Raspberry Pi to start NetBird:

```bash
sudo netbird up
```

5. Open the authentication link shown in the terminal and log in to your NetBird Cloud account.

> [!NOTE]
> For headless setup, make a setup key under **Setup Keys** in NetBird Cloud and run `sudo netbird up --setup-key <your-setup-key>`.

---

## Step 4: Set Up Groups, Network Routes, and Policies

Use separate network resources for the **Personal** (`192.168.0.100`) and **Media** (`192.168.0.101`) machines so `Friends and Family` only reaches approved ports.

### A. Find Your LAN Subnet

1. Run this command on the Raspberry Pi to find your LAN subnet:

```bash
ip route | grep default
# Example output: default via 192.168.0.1 dev eth0 -> Subnet is 192.168.0.0/24
```

### B. Make the Groups in NetBird Cloud

2. Open the [NetBird Cloud Dashboard](https://app.netbird.io) and go to **Peers**.
3. Find your `pihole` peer and note its **NetBird IP (`100.x.y.z`)**.
4. Go to **Access Control** -> **Groups** and make these six groups:
   * `Admin`: Your personal laptop, phone, and workstation.
   * `Raspberry`: Your Raspberry Pi (`pihole`) peer.
   * `Friends and Family`: Devices for friends and family.
   * `Personal Server`: Target group for `192.168.0.100/32` (`PERSONAL_IP`).
   * `Media Server`: Target group for `192.168.0.101/32` (`MEDIA_IP`).
   * `Complete LAN`: Target group for your full LAN resource (`192.168.0.0/24`).

> [!NOTE]
> Remove `Admin` from the `pihole` peer if your user account auto-assigns groups. Do not use the built-in `All` group in policies.

### C. Add Three Network Resources

5. Go to **Networks** and click **Add Network** (for example, `Homelab LAN`).
6. Add the **Personal** machine resource:
   * Click **Add Resource** and enter `192.168.0.100/32` (`PERSONAL_IP`).
   * Assign the resource to group `Personal Server`.
   * Select `Raspberry` as the **Routing Peer**.
7. Add the **Media** machine resource:
   * Click **Add Resource** and enter `192.168.0.101/32` (`MEDIA_IP`).
   * Assign the resource to group `Media Server`.
   * Select `Raspberry` as the **Routing Peer**.
8. Add the full LAN resource:
   * Click **Add Resource** and enter `192.168.0.0/24`.
   * Assign the resource to group `Complete LAN`.
   * Select `Raspberry` as the **Routing Peer**.

### D. Set Up Access Control Policies

9. Go to **Access Control** -> **Policies** and remove or turn off the default `All -> All` policy.
10. Add a policy for full `Admin` access:
    * **Source**: `Admin`
    * **Destination**: `Raspberry`, `Complete LAN`
    * **Protocol**: `All`
11. Add a policy for `Friends and Family` on the **Personal** machine (shared apps via NPM):
    * **Source**: `Friends and Family`
    * **Destination**: `Personal Server`
    * **Protocol and Ports**: `TCP` port `443` *(add `2283` and `8085` only if clients connect to Immich or Stirling-PDF by raw IP:port)*
12. *(Optional)* If Friends and Family connect to Jellyfin or Jellyseerr mobile apps using raw IP:port instead of `https://jellyfin.madcow.fyi` / `https://requests.madcow.fyi`, add a policy on the **Media** machine:
    * **Source**: `Friends and Family`
    * **Destination**: `Media Server`
    * **Protocol and Ports**: `TCP` ports `8096` and `5055`
13. Add a policy for Pi-hole DNS queries:
    * **Source**: `Admin`, `Friends and Family`
    * **Destination**: `Raspberry`
    * **Protocol and Ports**: `UDP` port `53` and `TCP` port `53`

> [!NOTE]
> Because **only the 5 shared apps** (`Vaultwarden`, `Immich`, `Stirling-PDF`, `Jellyfin`, and `Jellyseerr`) are added to Nginx Proxy Manager, `Friends and Family` have a hard network-level block from every admin tool (`Portainer`, `NPM`, `Syncthing`, `Samba`, `*arr`, `qBittorrent`, `FlareSolverr`).
>
> For the shared apps themselves, keep `VAULTWARDEN_SIGNUPS_ALLOWED=false` after account setup and create per-user accounts in Immich, Jellyfin, and Jellyseerr (optionally set `STIRLING_ENABLE_SECURITY=true` in `personal/.env`).

---

## Step 5: Set Up Split-Tunnel DNS for Mobile Devices

Set Pi-hole as the primary DNS nameserver across your NetBird network:

1. In the NetBird Cloud dashboard, go to **DNS** -> **Nameservers**.
2. Click **Add Nameserver**.
3. Enter the **NetBird `100.x.y.z` IP** of your Raspberry Pi (port `53`).
4. Leave **Match Domains** blank so all DNS queries use Pi-hole.
5. Assign the nameserver to `Admin` and `Friends and Family`, then click **Save**.
6. Install and turn on NetBird on your phone or laptop while on mobile data (5G), then check:
   * Open `https://canyoublockit.com/testing/` to confirm ads are blocked.
   * Open `http://<personal-ip>:2283` or `smb://<personal-ip>/HomeDrive` to verify personal server access.
   * Open `http://<media-ip>:8096` to verify media server access.

---

## Step 6: Set Up Router DHCP (Home-Wide Ad Block)

1. Log in to your home router admin panel (usually `http://192.168.0.1` or `http://192.168.1.1`).
2. Go to **DHCP Server** or **LAN** settings.
3. Set **DNS Server 1 (Primary)** to the static IP of your Raspberry Pi (for example, `192.168.0.50`).
4. Keep **DNS Server 2 (Secondary)** empty, or enter a second Pi-hole IP address.
   * Entering `8.8.8.8` as a secondary DNS server allows devices to bypass Pi-hole.
5. Save your settings and renew DHCP leases (or restart the router).

---

## Step 7: Set Up Local DNS and Domain Names

> [!WARNING]
> Route Vaultwarden through your custom domain (`https://vault.madcow.fyi`) with a valid SSL certificate in NPM. Modern browsers require HTTPS (Web Crypto API) to encrypt Bitwarden vaults, and Let's Encrypt cannot issue certificates for local `.home.arpa` domains.

Because **one Nginx Proxy Manager** runs on the **Personal** machine (`192.168.0.100`) and proxies **only the 5 shared apps**, add Local DNS records only for those 5 subdomains—all pointing to `192.168.0.100`:

1. In the Pi-hole Web UI, go to **Local DNS** -> **DNS Records**.
2. Add these 5 records pointing to `PERSONAL_IP` (`192.168.0.100`):
   * `vault.madcow.fyi` -> `192.168.0.100`
   * `photos.madcow.fyi` -> `192.168.0.100`
   * `pdf.madcow.fyi` -> `192.168.0.100`
   * `jellyfin.madcow.fyi` -> `192.168.0.100` *(forwarded by NPM to `192.168.0.101:8096`)*
   * `requests.madcow.fyi` -> `192.168.0.100` *(forwarded by NPM to `192.168.0.101:5055`)*
3. Leave the bare `madcow.fyi` apex domain out of Local DNS so your GitHub Pages portal continues to resolve normally.
4. Configure only these 5 proxy hosts in NPM at `http://192.168.0.100:81`. Admin services (`portainer`, `npm`, `syncthing`, `*arr`, `qbittorrent`, `flaresolverr`) are intentionally omitted from NPM and accessed directly by IP:port.
