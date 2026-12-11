# Frequently asked questions

### Do I need an email account or a domain?
No. Mailrise isn't connected to any real email system. Devices hand their emails straight to Mailrise on your network. `mailrise.xyz` in the addresses is just a label that's never contacted.

### Does Mailrise store my emails?
No. Each email is turned into notifications and then discarded. Only the log keeps a one-line summary (sender, recipient, subject, the start of the body).

### Can Mailrise forward to a normal email address?
Yes, by adding an email service (`mailto://` or `mailtos://`) as one of a recipient's URLs. You need an SMTP account (Gmail, Fastmail…) for that service. Mailrise does not deliver email itself.

### Which notification services are supported?
Everything [Apprise](https://github.com/caronc/apprise/wiki) supports, about 200 services: ntfy, Discord, Telegram, Pushover, Slack, Microsoft Teams, Matrix, Gotify, Signal, WhatsApp, Home Assistant, email, SMS providers, webhooks and many more. The **Add a service…** list in the web interface shows exactly what your installation supports.

### Do I have to use the web interface?
No. It's off unless you set `MAILRISE_WEB=1`. You can keep writing `mailrise.conf` by hand as with the original Mailrise; it's reloaded automatically when you save it.

### Can I use the web interface and still edit the file by hand?
Yes. Hand edits are picked up within 2 seconds and show up in the web interface. Note that saving from the forms (not the YAML page) removes comments from the file.

### Can several people have their own login?
Not yet. There is one admin account. Share it, or ask for multi-user support in an [issue](https://github.com/thelosmos/mailrise/issues).

### How secure is it?
- The web interface uses HTTPS, an Argon2-hashed admin password, signed cookies, CSRF protection and a lockout after five failed sign-ins.
- SMTP and API logins are stored in the config file as written. Use passwords made only for Mailrise, or `!env_var`.
- By default anyone on your network can send through the SMTP input. Add [SMTP logins](Send-email-to-Mailrise#require-a-login) if that matters to you.
- Keep Mailrise on your local network. See [Should I expose Mailrise to the internet?](HTTPS-and-reverse-proxies#should-i-expose-mailrise-to-the-internet)

### Does it work on a Raspberry Pi?
Yes, on a 64-bit OS (Raspberry Pi 3, 4, 5 or Zero 2 W with 64-bit Raspberry Pi OS). The image is built for `arm64`. 32-bit systems aren't supported by the image; use [pip](Install-with-pip) there.

### Does it work on Windows or macOS?
In Docker Desktop, yes, with the normal instructions. With pip, Mailrise runs on Windows and macOS too, which is handy for testing.

### What ports does it use?
8025 (SMTP), 8443 (web interface, HTTPS) and 8000 (Apprise API, only when turned on). You can map any of them to other host ports.

### Why does my device need port 25, 465 or 587?
Those are the standard email ports. Map the one your device needs to Mailrise's port, for example `"25:8025"`. For 465 and 587 the device usually expects encryption; see [TLS](Send-email-to-Mailrise#encryption-tls).

### How do I make some notifications urgent or colored?
Send to `name.failure@mailrise.xyz` (or `.warning`, `.success`). Over the API, set `"type": "failure"`. Services that support it change the color, icon or priority.

### Can one email go to several services?
Yes. Add several URLs to the recipient; each notification goes to all of them. You can also send one email to several recipient addresses.

### Can I send different devices' emails to different places without giving each its own address?
Yes, with [filters](Filters-and-templates) on the sender, the subject, the input (email or Apprise API) or the login or API token used.

### Why do I sometimes get a notification twice?
When one of a recipient's services fails, Mailrise tells the sending device to retry, so the services that worked receive it again. This makes sure nothing is lost. See [Troubleshooting](Troubleshooting#i-get-the-same-notification-twice).

### How do I back up my settings?
Back up the `/config` folder (or volume); `mailrise.conf` holds everything. The `/data` folder holds the admin login and the web interface's own backups. **Download YAML** on the Overview page saves a copy too.

### Where's the Docker Hub image?
The fork publishes to the GitHub Container Registry: `ghcr.io/thelosmos/mailrise`. Use that.

### Is this the same as mailrise on PyPI?
No. PyPI's `mailrise` is the original upstream release. To install this fork with pip, see [Install with pip](Install-with-pip).

### How is this fork different from the original Mailrise?
See [Upgrading from the original Mailrise](Upgrading-from-the-original-Mailrise). In short: web interface, automatic reload, Apprise API input, filters, Apprise 2.x and current Python.

### How do I update?
Docker Compose: `docker compose pull && docker compose up -d`. Your settings are kept in the volumes.

### Something's wrong, where do I start?
The log: `docker compose logs mailrise`. Then [Troubleshooting](Troubleshooting).
