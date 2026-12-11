# Install with Docker

Use this page if you don't use Compose, or if you install containers through a NAS's app screen. If you can use Compose, [Install with Docker Compose](Install-with-Docker-Compose) is easier.

## The image

```
ghcr.io/thelosmos/mailrise:latest
```

- Works on `amd64` (most PCs and servers) and `arm64` (Raspberry Pi 4/5 with a 64-bit OS, Apple silicon, many NAS units).
- `latest` follows the main branch. Releases also get their version number and `stable` as tags.
- Runs as a normal user, **uid 999 / gid 999**, not as root.

## One `docker run` command, with the web interface

```bash
docker run -d --name mailrise --restart unless-stopped \
  -e MAILRISE_WEB=1 -e MAILRISE_WEB_SMTP_HOST=127.0.0.1 \
  -p 8025:8025 -p 8443:8443 -p 8000:8000 \
  -v mailrise-config:/config -v mailrise-data:/data \
  ghcr.io/thelosmos/mailrise /config/mailrise.conf
```

Then read the setup token with `docker logs mailrise` and continue with [First-run setup](First-run-setup).

## Without the web interface

If you prefer to write the config file yourself, skip `MAILRISE_WEB` and port 8443:

```bash
mkdir -p /srv/mailrise
nano /srv/mailrise/mailrise.conf     # write your configuration, see below
docker run -d --name mailrise --restart unless-stopped \
  -p 8025:8025 \
  -v /srv/mailrise:/config \
  ghcr.io/thelosmos/mailrise /config/mailrise.conf
```

A minimal `mailrise.conf`:

```yaml
configs:
  alerts:
    urls:
      - ntfy://ntfy.sh/pick-a-long-random-topic-name
```

Mailrise reloads the file when you save it, so you don't need to restart the container after an edit (except for a few settings, see [Configuration reference](Configuration-reference#what-needs-a-restart)).

## Ports and folders

| Container port | What | Needed? |
|---|---|---|
| 8025 | SMTP input (email) | Yes, unless you only use the Apprise API |
| 8443 | Web interface (HTTPS) | Only with `MAILRISE_WEB=1` |
| 8000 | Apprise API input | Only if you turn it on |

| Container path | What | Notes |
|---|---|---|
| `/config` | `mailrise.conf` | Mount a **folder**, not a single file, so saves from the web interface or an editor are picked up. Must be writable by uid 999 when the web interface is on. |
| `/data` | Admin login, session key, self-signed certificate, backups | Only needed with the web interface. Writable by uid 999. |

The last argument (`/config/mailrise.conf`) is the config file path. Without it the image looks for `/etc/mailrise.conf`, which is how the original Mailrise worked.

## Notes for NAS users

NAS systems hide Docker behind their own screens. The fields have different names, but you always need the same five things: the **image**, the three **ports**, the two **folders**, the **environment variables** `MAILRISE_WEB=1` and `MAILRISE_WEB_SMTP_HOST=127.0.0.1`, and the **command / post arguments** `/config/mailrise.conf`.

### Unraid

- Add a container with repository `ghcr.io/thelosmos/mailrise`.
- Add two **Path** entries: container path `/config` → host path such as `/mnt/user/appdata/mailrise/config`, and `/data` → `/mnt/user/appdata/mailrise/data`.
- Add the ports 8025, 8443 and 8000, and the two variables.
- Under **Advanced view**, set **Post Arguments** to `/config/mailrise.conf`.
- Unraid can only pass through folders, not single files. **Never** map anything onto `/etc`; that replaces the container's whole `/etc` and breaks Python.
- Make the appdata folders writable by uid 999: in the Unraid terminal run `chown -R 999:999 /mnt/user/appdata/mailrise`.

### Synology (Container Manager)

- In **Registry**, add or search for `ghcr.io/thelosmos/mailrise`, or use **Project** and paste the Compose file from [Install with Docker Compose](Install-with-Docker-Compose). Project is the easiest route.
- If you use folders on your volumes instead of named volumes, give user 999 write access, for example over SSH: `sudo chown -R 999:999 /volume1/docker/mailrise`.
- DSM may already use port 8443 or 8000 for something else. If the container won't start because a port is taken, change the left-hand number, for example `"9443:8443"`, and use that port in your browser.

### TrueNAS SCALE

- TrueNAS runs containers as root by default. Mailrise is designed to run as a normal user, so set the container's **user and group to 999**.
- Give the host paths you mount for `/config` and `/data` to uid/gid 999.

### Portainer

Use **Stacks → Add stack** and paste the Compose file from [Install with Docker Compose](Install-with-Docker-Compose).
