# Running n8n on a Raspberry Pi

How to get [n8n](https://n8n.io) running in Docker on a Raspberry Pi 4 or 5.
It uses Raspberry Pi OS Lite (Trixie) and runs headless, so you manage it
over SSH and use n8n from a browser on another machine.

This goes with the *Jeff's PI In The Sky* video on building an AI support
engineer for my home network.

## What you need

* A Raspberry Pi 4 or Raspberry Pi 5. 4 GB of RAM or more is best.
* A microSD card, 32 GB or bigger. An SSD/NVMe on a Pi 5 is better if you
  have one.
* A good power supply (the official one is safest).
* A network connection. Wired Ethernet is best.
* Another computer to write the SD card and to SSH in from.

---

## Step 1: Install Raspberry Pi OS Lite (Trixie)

1. Download and install **Raspberry Pi Imager** from
   <https://www.raspberrypi.com/software/>.
2. Put the microSD card into your computer and open Imager.
3. **Device:** choose *Raspberry Pi 4* or *Raspberry Pi 5*.
4. **Operating system:** choose *Raspberry Pi OS (other)* →
   **Raspberry Pi OS Lite (64-bit)**. This is the Trixie (Debian 13) release.
   > Use the **64-bit** version. The n8n Docker image is built for
   > `arm64`, so it won't run on 32-bit Raspberry Pi OS.
5. **Storage:** choose your SD card.
6. **Customisation:** when Imager asks, set:
   * a **hostname**, e.g. `n8n`, so you can reach it as `n8n.local`
   * your **username and password**
   * **Wi-Fi** details, if you aren't using Ethernet
   * your **locale / time zone**
   * **SSH enabled** (password or public key)
7. Write the card. Then put it in the Pi and power it on. The first boot
   takes a minute or two.
8. SSH in from your computer:

   ```bash
   ssh <your-username>@n8n.local
   ```

   If `.local` names don't work on your network, find the Pi's IP address
   on your router's DHCP page and SSH to that.

### Give the Pi a fixed IP address

The compose file sets `WEBHOOK_URL` to the Pi's IP address
(`192.168.0.244` in my case), so that address must not change. The easiest
way is a **DHCP reservation** on your router for the Pi's MAC address.

You can also set a static address on the Pi itself. Trixie uses
NetworkManager:

```bash
nmcli con show                       # find your connection name
sudo nmcli con mod "Wired connection 1" \
  ipv4.method manual \
  ipv4.addresses 192.168.0.244/24 \
  ipv4.gateway 192.168.0.1 \
  ipv4.dns 192.168.0.1
sudo nmcli con up "Wired connection 1"
```

Change the addresses to suit your network. (`sudo nmtui` does the same
thing from a menu.)

---

## Step 2: Bring all the packages up to date

```bash
sudo apt update && sudo apt upgrade -y
```

* `apt update` downloads the latest package lists.
* `apt upgrade -y` installs every available update. The `-y` answers
  "yes" for you.

If a new kernel or firmware was installed, reboot:

```bash
sudo reboot
```

---

## Step 3: Install Docker

Docker's convenience script installs Docker Engine and the
`docker compose` plugin:

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
```

Let your user run Docker without `sudo`:

```bash
sudo usermod -aG docker $USER
```

**Log out and SSH back in** for the group change to take effect. Then
check it works:

```bash
docker run --rm hello-world
docker compose version
```

---

## Step 4: Create the n8n directory and compose file

```bash
mkdir ~/n8n
cd ~/n8n
nano docker-compose.yml
```

Paste in the following. It's also in this repo as
[`docker-compose.yml`](docker-compose.yml).

```yaml
services:
  n8n:
    image: docker.n8n.io/n8nio/n8n:2.48.7
    container_name: n8n
    restart: unless-stopped
    ports:
      - "5678:5678"          # the host firewall drops anything arriving via wlan0 (Sky)
    environment:
      - GENERIC_TIMEZONE=Europe/London
      - TZ=Europe/London
      - N8N_SECURE_COOKIE=false          # plain HTTP on the home LAN only
      - WEBHOOK_URL=http://192.168.0.244:5678/
      - N8N_DIAGNOSTICS_ENABLED=false
    extra_hosts:
      - "host.docker.internal:host-gateway"   # reach router-mcp on the Pi (172.17.0.1)
    volumes:
      - n8n_data:/home/node/.n8n
volumes:
  n8n_data:
```

Save with `Ctrl+O`, `Enter`, then quit with `Ctrl+X`.

### What each setting does

| Setting | Why it's there |
|---|---|
| `image: ...n8n:2.48.7` | Pins one n8n version, so an update only happens when you choose it. |
| `restart: unless-stopped` | Starts n8n again after a reboot or a crash. |
| `ports: "5678:5678"` | Serves the n8n web UI on port 5678 of the Pi. In my setup a host firewall blocks this port on `wlan0` (the Sky side), so it's only reachable from the wired LAN. You don't need that firewall to follow this guide. |
| `GENERIC_TIMEZONE` / `TZ` | Time zone for schedule triggers and logs. **Change it to yours.** |
| `N8N_SECURE_COOKIE=false` | n8n expects HTTPS by default and won't let you log in over plain `http://`. This allows HTTP. **Only do this on a trusted home LAN.** Don't expose it to the internet like this. |
| `WEBHOOK_URL` | The address n8n puts in webhook URLs. **Change it to your Pi's IP address.** |
| `N8N_DIAGNOSTICS_ENABLED=false` | Turns off n8n's anonymous telemetry. |
| `extra_hosts: host.docker.internal` | Lets workflows reach services running on the Pi itself (outside Docker) at `http://host.docker.internal:<port>`. I use it to reach my router MCP server. You can remove it if you don't need it. |
| `volumes: n8n_data` | Keeps your workflows, credentials and settings in a Docker volume, so they survive container updates and rebuilds. |

---

## Step 5: Start n8n

From the `~/n8n` directory:

```bash
docker compose up -d
```

The first run downloads the image, which takes a few minutes on a Pi. To
watch it start:

```bash
docker compose logs -f
```

When you see `Editor is now accessible via: ...`, press `Ctrl+C` to stop
watching the logs. n8n keeps running.

Then open this in a browser on another machine:

```
http://<pi-ip-address>:5678
```

The first time, n8n asks you to create the owner account.

---

## Everyday commands

Run these from `~/n8n`:

| Task | Command |
|---|---|
| Show status | `docker compose ps` |
| Show logs | `docker compose logs -f` |
| Stop | `docker compose down` |
| Start | `docker compose up -d` |
| Restart | `docker compose restart` |

### Updating n8n

1. Change the version tag in `docker-compose.yml`, e.g. `n8n:2.48.7` → a
   newer version. Check n8n's release notes for breaking changes first.
2. Pull the new image and recreate the container:

   ```bash
   docker compose pull
   docker compose up -d
   ```

Your data is in the `n8n_data` volume, so it carries over.

### Backing up your data

```bash
docker run --rm \
  -v n8n_n8n_data:/data \
  -v "$PWD":/backup \
  alpine tar czf /backup/n8n_data-$(date +%F).tar.gz -C /data .
```

(Compose names the volume after the directory, so it's `n8n_n8n_data`.
Check with `docker volume ls`.)
