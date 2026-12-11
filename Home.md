# Mailrise documentation

Welcome! Mailrise turns **emails** into **push notifications**. Your camera, NAS, router, server or script sends an ordinary email to Mailrise, and Mailrise delivers it as a notification to Discord, Telegram, ntfy, Pushover, Slack, Home Assistant, Matrix or any of the roughly 200 services that [Apprise](https://github.com/caronc/apprise) supports.

This wiki covers [thelosmos/mailrise](https://github.com/thelosmos/mailrise), a maintained fork of [YoRyan/mailrise](https://github.com/YoRyan/mailrise) that adds a web interface, live configuration reloading, an Apprise API input and sender/subject filters. Configuration files written for the original Mailrise work unchanged.

## New here? Follow these pages in order

1. [What is Mailrise?](What-is-Mailrise) explains the idea in plain words, with no setup.
2. [Install with Docker Compose](Install-with-Docker-Compose) gets Mailrise running in about five minutes. This is the recommended way.
3. [First-run setup](First-run-setup) creates your admin account and your first notification, and sends a test.
4. [Send email to Mailrise](Send-email-to-Mailrise) shows how to point your devices at it.

After that, pick what you need from the list below.

## All pages

**Getting started**
- [What is Mailrise?](What-is-Mailrise)
- [Install with Docker Compose](Install-with-Docker-Compose) (recommended)
- [Install with Docker](Install-with-Docker), including Unraid, Synology and TrueNAS
- [Install with pip](Install-with-pip) (no Docker)
- [First-run setup](First-run-setup)
- [Upgrading from the original Mailrise](Upgrading-from-the-original-Mailrise)

**Using Mailrise**
- [Web interface tour](Web-interface-tour)
- [Recipients and notification services](Recipients-and-notification-services)
- [Filters and templates](Filters-and-templates)
- [Send email to Mailrise](Send-email-to-Mailrise) (the SMTP input)
- [Apprise API input](Apprise-API-input) (the HTTP input)
- [HTTPS and reverse proxies](HTTPS-and-reverse-proxies)

**Examples**
- [Security cameras](Example-Security-cameras)
- [NAS devices](Example-NAS-devices) (Synology, TrueNAS, Unraid, Proxmox)
- [Home Assistant](Example-Home-Assistant)
- [Linux servers and scripts](Example-Linux-servers-and-scripts)

**Reference**
- [Configuration reference](Configuration-reference) (every YAML key, environment variable and command-line option)
- [Troubleshooting](Troubleshooting)
- [FAQ](FAQ)

## Words used in this wiki

| Word | Meaning |
|---|---|
| **Recipient** | An email address that Mailrise knows, such as `alerts@mailrise.xyz`. Each recipient sends its notifications to one or more services. |
| **Apprise URL** | A one-line description of where a notification goes, such as `discord://webhook_id/webhook_token`. The web interface builds these for you. |
| **SMTP** | The protocol devices use to send email. Mailrise's SMTP input listens on port **8025**. |
| **Apprise API** | An HTTP way of sending notifications. Mailrise's Apprise API input listens on port **8000**. |
| **Web interface** | The admin pages, at `https://your-server:8443`. |
| **Config file** | `mailrise.conf`, a YAML file holding everything above. The web interface edits it for you. |
