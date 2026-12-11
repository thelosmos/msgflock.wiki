# What is Mailrise?

## The problem

Lots of equipment can only tell you something is wrong by **sending an email**: security cameras, NAS boxes, UPS units, routers, printers, backup software, `cron` jobs on Linux servers. To make that work you normally need a real email account, and you have to type its password into every device. Then the alerts land in an inbox you rarely check, or in the spam folder.

## What Mailrise does

Mailrise pretends to be an email server on your network. Devices send their emails to it, and instead of storing them in a mailbox, Mailrise immediately turns each one into a **notification** on the services you choose:

```
 camera ─┐                              ┌─► Discord
 NAS ────┼─ email ─►  Mailrise  ─────── ┼─► Telegram / ntfy / Pushover
 server ─┘   (SMTP)   (your network)    └─► Home Assistant, Slack, Matrix, …
```

- The email **subject** becomes the notification title (by default `Subject (sender)`).
- The email **body** becomes the notification text.
- **Attachments**, such as camera snapshots, are passed along to services that support them.

Nothing is stored and nothing is sent to a real mailbox, so there is no email account to create and no password to leak.

## How Mailrise knows where to send a notification

You create **recipients**. A recipient is an email address, plus the services it notifies. For example:

| Recipient address | Notifies |
|---|---|
| `alerts@mailrise.xyz` | your phone via ntfy |
| `cameras@mailrise.xyz` | a Discord channel |
| `family@mailrise.xyz` | Telegram and Pushover |

A device that should alert you about motion sends its email to `cameras@mailrise.xyz`. That's all.

> **About `mailrise.xyz`:** it's just a label. Mailrise never contacts that domain, and the email never leaves your network on its way to Mailrise. You can use your own domain if you like, see [Recipients and notification services](Recipients-and-notification-services).

You can also add `.success`, `.warning` or `.failure` to the name, for example `alerts.failure@mailrise.xyz`. Services that support it then show a different color or icon.

## Two ways in

- **Email (SMTP)**, port 8025: for anything that can send email. This is the classic Mailrise input.
- **Apprise API (HTTP)**, port 8000, off until you turn it on: for things that can talk to an [Apprise API](https://github.com/caronc/apprise-api) server, such as Home Assistant's Apprise integration, Apprise's own `apprise://` URLs, or a simple `curl` command. See [Apprise API input](Apprise-API-input).

Both reach the same recipients.

## The web interface

You don't have to write any configuration files. The web interface (on port 8443, over HTTPS) lets you add recipients, pick notification services from a searchable list with a form for each, send test notifications and restore old versions. Changes apply immediately, without restarting anything.

![Overview page](images/overview.png)

## What Mailrise is not

- It is **not** a mail server for reading or storing email. It has no inbox.
- It does **not** deliver mail to normal email addresses (unless you add an email service such as `mailto://` as a notification target).
- It is **not** meant to be exposed to the internet. Run it on your home or office network.

Ready? Go to [Install with Docker Compose](Install-with-Docker-Compose).
