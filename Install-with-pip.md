# Install with pip (without Docker)

Use this if you want to run Mailrise directly on a Linux machine (or macOS/Windows for testing). You need **Python 3.10 or newer** and **git**.

> **Important:** `pip install mailrise` installs the original upstream release from PyPI, which has **no** web interface, Apprise API input or filters. Install this fork from GitHub as shown below.

## Step 1: install

It's best to use a virtual environment so Mailrise's packages don't mix with your system's:

```bash
sudo python3 -m venv /opt/mailrise
sudo /opt/mailrise/bin/pip install "mailrise[web] @ git+https://github.com/thelosmos/mailrise"
```

The `[web]` part adds the web interface and the Apprise API input. Leave it out if you need neither:

```bash
sudo /opt/mailrise/bin/pip install "mailrise @ git+https://github.com/thelosmos/mailrise"
```

Check that it worked:

```bash
/opt/mailrise/bin/mailrise --version
```

## Step 2: try it

```bash
mkdir -p ~/mailrise-test
MAILRISE_WEB_DATA=~/mailrise-test/data /opt/mailrise/bin/mailrise --web ~/mailrise-test/mailrise.conf
```

The log shows the setup token. Open `https://<this-machine>:8443` and continue with [First-run setup](First-run-setup). Press Ctrl+C to stop.

Without `--web`, write the config file yourself first (see [Configuration reference](Configuration-reference)) and run `mailrise /path/to/mailrise.conf`.

## Step 3: run it as a service (systemd)

Create a user and the folders:

```bash
sudo useradd --system --home /var/lib/mailrise --create-home mailrise
sudo mkdir -p /etc/mailrise
sudo chown mailrise:mailrise /etc/mailrise
```

Create `/etc/systemd/system/mailrise.service`:

```ini
[Unit]
Description=Mailrise SMTP notification relay
After=network-online.target
Wants=network-online.target

[Service]
User=mailrise
Group=mailrise
Environment=MAILRISE_WEB_DATA=/var/lib/mailrise
Environment=MAILRISE_WEB_SMTP_HOST=127.0.0.1
ExecStart=/opt/mailrise/bin/mailrise --web /etc/mailrise/mailrise.conf
ExecReload=/bin/kill -HUP $MAINPID
Restart=on-failure

[Install]
WantedBy=multi-user.target
```

Leave out `--web` and the two `Environment=` lines if you don't want the web interface. The config file's folder must be writable by the `mailrise` user when the web interface is on.

Start it and read the setup token:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now mailrise
journalctl -u mailrise -n 30
```

`systemctl reload mailrise` sends `SIGHUP`, which reloads the config file. Mailrise also notices file changes on its own every 2 seconds.

## Updating

```bash
sudo /opt/mailrise/bin/pip install --upgrade "mailrise[web] @ git+https://github.com/thelosmos/mailrise"
sudo systemctl restart mailrise
```

## Command-line options

```
mailrise [--web] [--no-reload] [--reload-interval SECONDS] [-v | -vv] CONFIG
```

| Option | Meaning |
|---|---|
| `CONFIG` | Path to the config file. Use `-` to read it from standard input. |
| `--web` | Also serve the web interface (same as `MAILRISE_WEB=1`). |
| `--no-reload` | Don't reload the config file when it changes. |
| `--reload-interval` | Seconds between checks for changes (default 2). |
| `-v`, `-vv` | More detailed logs (info, debug). |
| `--version` | Print the version. |
