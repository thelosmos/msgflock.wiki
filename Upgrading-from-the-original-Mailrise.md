# Upgrading from the original Mailrise

If you run [YoRyan/mailrise](https://github.com/YoRyan/mailrise) today, switching to this fork is quick. Your `mailrise.conf` works as it is.

## What changes

| | Original | This fork |
|---|---|---|
| Image | `yoryan/mailrise` | `ghcr.io/thelosmos/mailrise` |
| Config file | edited by hand | by hand **or** with the web interface |
| Applying changes | restart the container | automatic reload |
| Inputs | SMTP | SMTP and, optionally, the Apprise API |
| Routing | by address | by address, sender and subject |
| Apprise | 1.4 era | 1.4 to 2.x (current) |
| Python | older versions | 3.10+ (tested 3.10 to 3.14) |

## Docker: keep everything as it is

The simplest switch: change only the image. Your existing mount of `/etc/mailrise.conf` keeps working.

```yaml
services:
  mailrise:
    image: ghcr.io/thelosmos/mailrise:latest   # was yoryan/mailrise
    volumes:
      - ./mailrise.conf:/etc/mailrise.conf:ro
    ports:
      - "8025:8025"
```

You now get Apprise 2.x and automatic reloads (note: with a single-file bind mount, some editors replace the file in a way Docker doesn't pass through; restart the container if a change isn't picked up).

## Docker: switch to the web interface

1. Make a folder for the config and move your file into it:

   ```bash
   mkdir -p config data
   mv mailrise.conf config/
   sudo chown -R 999:999 config data
   ```

2. Change your Compose file to:

   ```yaml
   services:
     mailrise:
       image: ghcr.io/thelosmos/mailrise:latest
       restart: unless-stopped
       command: ["/config/mailrise.conf"]
       environment:
         MAILRISE_WEB: "1"
         MAILRISE_WEB_SMTP_HOST: "127.0.0.1"
       ports:
         - "8025:8025"
         - "8443:8443"
       volumes:
         - ./config:/config
         - ./data:/data
   ```

3. `docker compose up -d`, then follow [First-run setup](First-run-setup) from Step 1. Your recipients are already there.

The first save from the forms rewrites the file **without comments**. If your file has comments you want to keep, edit it on the **YAML** page (which keeps them) or download a copy first. Every save also keeps a backup on the **Backups** page.

## pip

Uninstall the PyPI package and install the fork from GitHub, see [Install with pip](Install-with-pip):

```bash
pip uninstall mailrise
pip install "mailrise[web] @ git+https://github.com/thelosmos/mailrise"
```

## Things to check

- **Custom routers** (`import_code`): the router API is unchanged. If your router uses Apprise directly, check it against Apprise 2.x.
- **Python version**: 3.10 or newer is required.
