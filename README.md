# Jellyfin ARR Stack

Complete Docker Compose media stack for Jellyfin with request management, media automation, indexer management, downloads, and subtitles.

## What Each Service Does

| Service | Role |
| --- | --- |
| **Jellyfin** | Your personal media server. Streams movies and TV shows to any device on your network. Think of it as your self-hosted Netflix. |
| **Seerr** | The request portal (the successor to Jellyseerr). This is where you search for and request movies or shows. It hands off approved requests to Radarr or Sonarr automatically. |
| **Radarr** | Handles movie automation. It receives a movie request, searches Prowlarr for a suitable torrent, sends it to qBittorrent, and moves the finished file into your media library. |
| **Sonarr** | Same as Radarr but for TV shows. Monitors for new episodes and downloads them automatically as they air. |
| **Prowlarr** | Manages your torrent indexers (search sites) in one place. Radarr and Sonarr query Prowlarr instead of connecting to indexers individually. |
| **qBittorrent** | The download client. Receives torrent jobs from Radarr and Sonarr and does the actual downloading. |
| **Bazarr** | Subtitle automation. Connects to Radarr and Sonarr, watches your library, and automatically downloads subtitles for your media. |
| **FlareSolverr** | A helper service for Prowlarr. Solves Cloudflare bot challenges so Prowlarr can access indexers that are protected by Cloudflare. |

## User Flow

```
You search in Seerr
        │
        ▼
Seerr sends request to Radarr (movies) or Sonarr (TV)
        │
        ▼
Radarr / Sonarr searches Prowlarr for a matching torrent
        │
        ▼
Prowlarr queries your configured indexers (via FlareSolverr if needed)
        │
        ▼
Radarr / Sonarr sends the best torrent to qBittorrent
        │
        ▼
qBittorrent downloads the file
        │
        ▼
Radarr / Sonarr moves the finished file to /movies or /tv
        │
        ▼
Jellyfin picks it up and it appears in your library
        │
        ▼
You watch it on any device running the Jellyfin app
```

## Watching on Your Devices

Jellyfin has official apps for almost every platform:

| Platform | Where to get it |
| --- | --- |
| **Android TV / Google TV** | Search "Jellyfin" on the Play Store |
| **Android phone / tablet** | Search "Jellyfin" on the Play Store |
| **iPhone / iPad** | Search "Jellyfin" on the App Store |
| **Web browser** | `http://<server-ip>:8096` directly |
| **Roku** | Jellyfin channel in the Roku Channel Store |
| **Kodi** | JellyCon add-on |

When the app asks for a server address, enter `http://<server-ip>:8096` using the local IP of the machine running this stack. Both devices need to be on the same network.

To find your server's local IP:

```bash
hostname -I | awk '{print $1}'
```

## How to Request Content

1. Open Jellyseerr at `http://<server-ip>:5055`
2. Search for a movie or TV show
3. Click **Request**
4. For TV shows, select only the seasons you want — deselect the rest
5. Submit — the request flows automatically through the stack

Radarr and Sonarr handle everything from here. Check qBittorrent at `http://<server-ip>:8080` to watch downloads in progress. Once complete, the media appears in Jellyfin within a few minutes.

## Services

| Service | URL | Shortcut | Purpose |
| --- | --- | --- | --- |
| Jellyfin | `http://<server-ip>:8096` | `http://jellyfin` | Media server and playback |
| Seerr | `http://<server-ip>:5055` | `http://seerr` | Movie and TV request portal |
| Radarr | `http://<server-ip>:7878` | `http://radarr` | Movie automation |
| Sonarr | `http://<server-ip>:8989` | `http://sonarr` | TV automation |
| Prowlarr | `http://<server-ip>:9696` | `http://prowlarr` | Indexer management for Radarr and Sonarr |
| qBittorrent | `http://<server-ip>:8080` | `http://qbittorrent` | Torrent download client |
| Bazarr | `http://<server-ip>:6767` | `http://bazarr` | Subtitle automation |
| Link page | `http://<server-ip>` | `http://media` | Links to all of the above |

Replace `<server-ip>` with the IP address or hostname of the Docker host. On the same machine, use `localhost`.

### Shortcut names (no ports)

Caddy listens on port 80 and routes by name using [caddy/Caddyfile](caddy/Caddyfile): `http://bazarr` goes to Bazarr on 6767, and so on. The names only work on devices that resolve them to the server:

- On your workstation: run `make aliases` from `ansible/` (see [Managing with Ansible](#managing-with-ansible)). It adds the names to `/etc/hosts`.
- For every device on the LAN (phones, TVs): add the same names as local DNS records on your router or Pi-hole, all pointing at the server IP.

If the browser searches instead of opening the site, type the scheme: `http://bazarr`. To add a service, add a site block to the Caddyfile and its name to `browser_aliases` in `ansible/group_vars/jellyfin.yml`.

This stack is intended for local network use only. Do not forward these ports on your router or expose them directly to the public internet.

## Stack Layout

This compose file stores application config in the project directory and media/download data outside the repo under `/mnt` by default.

```text
JellyFin/
|-- docker-compose.yaml
|-- Makefile
|-- ansible/             (manage the server from your workstation)
|-- caddy/Caddyfile      (shortcut names -> service ports)
|-- jellyfin/config/
|-- jellyfin/cache/
|-- jellyseerr/config/
|-- radarr/config/
|-- sonarr/config/
|-- prowlarr/config/
|-- qbittorrent/config/
`-- bazarr/config/

/mnt/media/
|-- movies/
`-- tv/

/mnt/downloads/
```

## Requirements

- Docker Engine
- Docker Compose plugin
- Linux host recommended for `/dev/dri` hardware transcoding passthrough
- Media mounted at `/mnt/media`, or set `MEDIA_ROOT`
- Downloads mounted at `/mnt/downloads`, or set `DOWNLOADS_ROOT`

The compose file defaults to `PUID=1000`, `PGID=1000`, `TZ=Africa/Johannesburg`, `MEDIA_ROOT=/mnt/media`, and `DOWNLOADS_ROOT=/mnt/downloads`. Make sure the user and group IDs match the host user that should own the config, media, and download files.

If the target host will not use hardware transcoding, remove the Jellyfin `devices` entry for `/dev/dri` before starting the stack.

You can override these values when starting the stack:

```bash
PUID=1001 PGID=1001 TZ=Etc/UTC MEDIA_ROOT=/mnt/storage/media DOWNLOADS_ROOT=/mnt/storage/downloads docker compose up -d
```

## Make Targets

If `make` is not installed on the host, install it first:

```bash
sudo apt-get install -y make
```

Install Docker Engine and the Docker Compose plugin on an Ubuntu-based host:

```bash
make deps
```

Create the default media and download folders:

```bash
make media-dirs
```

Prompt for the media and download folder locations:

```bash
make media-dirs-prompt
```

Create folders using explicit paths:

```bash
make media-dirs MEDIA_ROOT=/mnt/storage/media DOWNLOADS_ROOT=/mnt/storage/downloads
```

## Prepare Folders

Create the media and download folders before starting the stack:

```bash
sudo mkdir -p /mnt/media/movies /mnt/media/tv /mnt/downloads
sudo chown -R 1000:1000 /mnt/media /mnt/downloads
```

Docker will create the local config folders automatically, but creating them up front is also fine:

```bash
mkdir -p jellyfin/config jellyfin/cache
mkdir -p jellyseerr/config radarr/config sonarr/config prowlarr/config
mkdir -p qbittorrent/config bazarr/config
```

## Start the Stack

From this directory:

```bash
docker compose up -d
```

For an existing installation, use the backup-first update target instead. It archives every persistent application config directory before pulling images or recreating containers:

```bash
make update
```

Backups are written to `backups/config-<UTC timestamp>.tar.gz`. The update keeps all existing bind mounts unchanged and never deletes media or downloads. If any expected config directory is missing, it stops before changing containers. The stack is stopped briefly for a consistent config backup; if the pull or recreation fails, the previously available images are started again automatically.

Running `make backup` by itself also stops only the currently running stack services for the duration of the archive, then starts those same services again.

If you use non-default media paths, pass the same values to Compose:

```bash
MEDIA_ROOT=/mnt/storage/media DOWNLOADS_ROOT=/mnt/storage/downloads docker compose up -d
```

Check container status:

```bash
docker compose ps
```

View logs:

```bash
docker compose logs -f
```

View one service:

```bash
docker compose logs -f jellyfin
```

## First Run Setup

### Jellyfin

1. Open `http://<server-ip>:8096`.
2. Complete the setup wizard.
3. Add media libraries:
   - Movies: `/media/movies`
   - TV Shows: `/media/tv`
4. If the host supports Intel/AMD hardware acceleration through `/dev/dri`, enable hardware transcoding in the Jellyfin admin dashboard.

Jellyfin is configured with `network_mode: host`, so it uses the host network directly instead of a Docker port mapping.

### qBittorrent

1. Open `http://<server-ip>:8080`.
2. Sign in using the initial credentials shown by the container logs if prompted.
3. Set the default save path to `/downloads`.
4. Keep the Web UI port as `8080`.

Useful log command:

```bash
docker compose logs qbittorrent
```

### Prowlarr

1. Open `http://<server-ip>:9696`.
2. Add your indexers.
3. Connect Prowlarr to Radarr and Sonarr:
   - Radarr URL: `http://radarr:7878`
   - Sonarr URL: `http://sonarr:8989`
4. Use each app's API key from its settings page.

### Radarr

1. Open `http://<server-ip>:7878`.
2. Set the root folder to `/movies`.
3. Add qBittorrent as the download client:
   - Host: `qbittorrent`
   - Port: `8080`
   - Category: `movies`
4. Confirm completed downloads import from `/downloads`.

### Sonarr

1. Open `http://<server-ip>:8989`.
2. Set the root folder to `/tv`.
3. Add qBittorrent as the download client:
   - Host: `qbittorrent`
   - Port: `8080`
   - Category: `tv`
4. Confirm completed downloads import from `/downloads`.

### Bazarr

1. Open `http://<server-ip>:6767`.
2. Connect Bazarr to Radarr and Sonarr using their API keys.
3. Confirm paths match:
   - Movies: `/movies`
   - TV: `/tv`

### Seerr

1. Open `http://<server-ip>:5055`.
2. Connect Seerr to Jellyfin using `http://host.docker.internal:8096`.
3. Connect Seerr to Radarr and Sonarr using their API keys.
4. Send requests to the matching root folders and quality profiles.

## Networking Notes

Most services are on the default Docker Compose network and can reach each other by service name:

```text
radarr
sonarr
prowlarr
qbittorrent
bazarr
jellyseerr
```

Use those service names for app-to-app settings inside the stack. Use `<server-ip>` only when accessing the web interfaces from a browser.

Jellyfin is the exception because it runs in host network mode. Jellyseerr includes a `host.docker.internal` mapping so it can reach Jellyfin at `http://host.docker.internal:8096`.

Because Jellyfin is on the host network, Seerr's traffic to it passes through the host firewall and comes from the stack's Docker subnet, not your LAN. The Compose file pins that subnet to `172.18.0.0/16`. If you run ufw, allow it explicitly or Seerr will time out reaching Jellyfin (`connect ETIMEDOUT ...:8096`, and Jellyfin sign-in fails with `INVALID_URL`):

```bash
sudo ufw allow from 172.18.0.0/16 to any port 8096 proto tcp comment 'Seerr container -> Jellyfin'
```

For a LAN-only deployment:

- Keep router port forwarding disabled for all stack ports.
- Use the Linux host firewall to restrict access to the local subnet, especially for Jellyfin because it uses host networking and is not controlled by Docker port bindings.
- Use a VPN such as WireGuard or Tailscale if remote access is needed later.

## Volumes and Paths

| Host Path | Container Path | Used By |
| --- | --- | --- |
| `./jellyfin/config` | `/config` | Jellyfin |
| `./jellyfin/cache` | `/cache` | Jellyfin |
| `${MEDIA_ROOT:-/mnt/media}` | `/media:ro` | Jellyfin |
| `./jellyseerr/config` | `/app/config` | Jellyseerr |
| `./radarr/config` | `/config` | Radarr |
| `${MEDIA_ROOT:-/mnt/media}/movies` | `/movies` | Radarr, Bazarr |
| `./sonarr/config` | `/config` | Sonarr |
| `${MEDIA_ROOT:-/mnt/media}/tv` | `/tv` | Sonarr, Bazarr |
| `./prowlarr/config` | `/config` | Prowlarr |
| `./qbittorrent/config` | `/config` | qBittorrent |
| `${DOWNLOADS_ROOT:-/mnt/downloads}` | `/downloads` | Radarr, Sonarr, qBittorrent |
| `./bazarr/config` | `/config` | Bazarr |

Jellyfin mounts the media root read-only. Radarr, Sonarr, and Bazarr mount their specific media folders with write access.

## Maintenance

Back up config, pull current stable images, and recreate containers:

```bash
make update
```

The Seerr image automatically migrates an existing Jellyseerr database in `./jellyseerr/config`. Keep this directory owned by UID/GID `1000:1000`, which is the default user used by the Seerr container.

Restart one service:

```bash
docker compose restart jellyfin
```

Stop the stack without removing containers:

```bash
docker compose stop
```

Stop and remove containers without deleting config or media:

```bash
docker compose down
```

Remove unused Docker images:

```bash
docker image prune
```

## Managing with Ansible

The `ansible/` directory manages the server from another machine on your LAN, so you don't have to SSH in and run `make` by hand. It manages the existing checkout and Compose project in place.

One-time setup on your workstation:

```bash
cd ansible
ansible-galaxy collection install -r requirements.yml
cp inventory.example.yml inventory.yml   # then set your server IP, user, stack_dir, lan_subnet
```

`inventory.yml` is gitignored so your host details stay out of the public repo. You need SSH key access to the server, and the server needs to be able to `git pull` this repo non-interactively.

| Command | What it does | Downtime |
| --- | --- | --- |
| `ansible-playbook site.yml -K` | Everything below except backup/update: Docker (installed only if missing), media folders, ufw rules, deploy, health check | Only for containers whose config or image changed |
| `ansible-playbook site.yml --tags status` | Read-only health check: a container status table, every service running, every web UI answering, Seerr able to reach Jellyfin | None |
| `ansible-playbook site.yml --tags deploy` | `git pull` on the server, validate Compose, `up -d` to match, then health check | Only for changed containers |
| `ansible-playbook site.yml --tags backup` | Runs `make backup` and copies the archive to `ansible/backups/` | Stack stopped briefly during the archive |
| `ansible-playbook site.yml --tags update` | Backup, then pull newer images and recreate, then health check | Backup pause plus recreated containers |
| `ansible-playbook site.yml --tags firewall -K` | Add the ufw allow rules only | None |
| `ansible-playbook site.yml --tags aliases -K` | Add the shortcut names (`http://bazarr` etc.) to **this machine's** `/etc/hosts`, pointing at the server. `-K` is your local sudo password | None |

`ansible/Makefile` has shortcuts for these: `make status`, `make deploy`, `make backup`, `make update`, `make firewall`, `make aliases`, `make check` (dry run) and `make collections`. Pass extra flags with `ARGS`, for example `make status ARGS="-v"`.

```bash
cd ansible && make status
```

Notes:

- Run these commands from the `ansible/` directory so `ansible.cfg` and the inventory are picked up.
- Health checks retry for about a minute (`health_retries` × `health_delay`), so containers that were just recreated have time to start. The web endpoints checked are listed in `health_endpoints`.
- `-K` prompts for the server's sudo password. It's only needed for the `deps`, `dirs` and `firewall` tags. Nothing is stored.
- Add `--check --diff` to any command for a dry run. For `deploy`/`update` it shows which containers Compose would recreate.
- The firewall tasks only add the allow rules listed in `ufw_rules`. By default that's just Jellyfin from the Docker subnet `172.18.0.0/16`, which Seerr needs. Optional LAN rules for SSH and Jellyfin are commented out in `group_vars`. The tasks never enable, disable or reset ufw, or change its default policies.
- Folder setup only creates and owns the top-level media/download folders. It doesn't re-own the whole library like `make media-dirs` does.
- Defaults live in `ansible/group_vars/jellyfin.yml`. Override any of them per host in `inventory.yml`.

## Backups

Back up the local config folders regularly:

```text
jellyfin/
jellyseerr/
radarr/
sonarr/
prowlarr/
qbittorrent/
bazarr/
```

The media and download folders live outside this repo under `MEDIA_ROOT` and `DOWNLOADS_ROOT`.

## Troubleshooting

If a web UI does not load, check that the container is running:

```bash
docker compose ps
```

If imports fail, check permissions on `MEDIA_ROOT` and `DOWNLOADS_ROOT`, then confirm the same paths are configured inside Radarr, Sonarr, and qBittorrent.

If hardware transcoding does not work, confirm the host exposes `/dev/dri`:

```bash
ls -ld /dev/dri
```

If qBittorrent credentials are not known, inspect its logs:

```bash
docker compose logs qbittorrent
```

## Current Compose Defaults

- Timezone: `Africa/Johannesburg`
- User/group IDs: `1000:1000` for LinuxServer.io services
- qBittorrent Web UI port: `8080`
- Jellyfin host media path: `${MEDIA_ROOT:-/mnt/media}`
- Download path: `${DOWNLOADS_ROOT:-/mnt/downloads}`
- Jellyfin hardware device mount: `/dev/dri`
