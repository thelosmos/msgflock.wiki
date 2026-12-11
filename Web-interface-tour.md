# Web interface tour

The web interface is at `https://<server>:8443` when `MAILRISE_WEB=1` is set. Every page is listed in the bar at the top.

Every page also has the **Auto / Light / Dark** theme switch at the top right (see [Light and dark mode](#light-and-dark-mode)). Two things are true on every page:

- **Every save is checked first.** Mailrise runs the new configuration through its own loader and through Apprise. If anything is wrong, you see why and nothing is saved, so a typo can't take Mailrise down.
- **Changes apply straight away.** Mailrise watches its config file and reloads it. A few listener settings need a restart, and the page tells you when (see [what needs a restart](Configuration-reference#what-needs-a-restart)).

## Overview

![Overview](images/overview.png)

- Whether the configuration is valid.
- Your recipients, the inputs that are on, and facts about the config file (path, last change, number of backups, Apprise version).
- **Download YAML** saves a copy of the config file.
- **Send a test email through Mailrise** sends a real email into the SMTP server, the way a device would. Use it to test the whole path.

## Recipients

![Recipients](images/recipients.png)

The list of addresses Mailrise accepts, with any conditions shown under each address. Order matters: Mailrise uses the **first** recipient whose address fits and whose conditions match, so put specific entries above wildcards. Use the ↑ and ↓ buttons to reorder.

Below the list, **Which recipient gets a message?** is a tester: enter an address, how it arrives (SMTP or Apprise API), the login or token name, the sender and the subject, and click **Test**. It shows which recipient would take the message and why the others were skipped. Nothing is sent.

![Routing tester](images/route-tester.png)

Click a recipient to edit it:

![Editing a recipient](images/recipient.png)

| Section | What it does |
|---|---|
| **Address** | The name (`alerts` means `alerts@mailrise.xyz`), a full address on your own domain, or a wildcard pattern. No dots in the name part. |
| **Only for some messages** | Optional conditions: which input it arrives through, which login or API token sent it, the sender and the subject. See [Filters and templates](Filters-and-templates). |
| **Apprise URLs** | Where notifications go. **Add a service…** opens a guided form; **Edit** reopens a URL in that form; you can also paste a URL. **Tags** are optional labels that the [Apprise API](Apprise-API-input) can use to pick some URLs. |
| **Notification content** | Title and body templates and the body format. See [Filters and templates](Filters-and-templates). |
| **Extra Apprise settings (YAML)** | Any other Apprise YAML keys for this recipient. Most people never need this. |

**Send test notification** sends a notification to this recipient's URLs right away, without going through email.

### The guided service form

![Choosing a service](images/service-picker.png)

Search by name or URL prefix. The list comes from your installed Apprise, so every service it supports is there (about 200). Each service has a **Setup guide** link to Apprise's page for it, which explains where to find tokens and IDs.

![Service form](images/service-form.png)

- Required fields have a **\***. Secret fields are hidden; click **Show** to see what you typed.
- **Options for this service** holds the service's optional settings.
- **General options** holds settings every service shares, such as retries and timeouts.
- The **Apprise URL** at the bottom is built by Apprise itself, and checked as you type.

Any field can hold `!env_var NAME` to read the value from an environment variable instead of storing it in the file.

## Inputs

![Inputs](images/inputs.png)

How notifications reach Mailrise:

- **SMTP (email)**: on/off, the listening address and port, the advertised hostname, and TLS. See [Send email to Mailrise](Send-email-to-Mailrise).
- **Apprise API (HTTP)**: on/off, address, port, an optional HTTPS certificate, and a ready-made `curl` example for your server. See [Apprise API input](Apprise-API-input).
- **Advanced**: `import_code`, for custom Python routing. Most people leave this empty.

These settings are read when Mailrise starts, so changing them needs a restart (`docker compose restart mailrise`).

## Logins

![Logins](images/logins.png)

- **SMTP**: user names and passwords devices must use to send email. With at least one login, Mailrise requires authentication. Turning authentication on or off needs a restart; adding or changing logins does not.
- **Apprise API**: user names and passwords for HTTP basic auth, and named **bearer tokens** (enter a name such as `homeassistant` and click **Generate a token**). The name is how recipients refer to the token under **Login is**, and how the log names it. With no logins and no tokens, the API is open to anyone who can reach port 8000.

Give each app its own login or token. Then you can route their messages separately and revoke one without touching the others.

These passwords are stored as written in the config file, so use passwords made only for this, or `!env_var NAME`.

## YAML

![YAML editor](images/yaml.png)

The whole config file in a text editor. **Check** validates it without saving. Saving here keeps your comments and formatting; saving from any other page rewrites the file without comments.

## Backups

![Backups](images/backups.png)

A copy of the previous file is kept every time the configuration is saved (the last 20, change with `MAILRISE_WEB_BACKUPS`). Click one to view it and **Restore** to go back to it.

## Light and dark mode

The **Auto / Light / Dark** switch at the top right of every page, including the sign-in page, sets the color theme. **Auto** (the default) follows your device's light or dark setting. Your choice is remembered in that browser with a cookie (`mailrise_theme`), so each browser or device can have its own.

![Dark mode](images/overview-dark.png)

## Your account

Click your user name in the top-right corner to change your password. Changing it signs out every other session. **Sign out** is next to it.

Forgot the password? Delete `admin.json` from the data folder and restart Mailrise:

```bash
docker compose exec mailrise rm /data/admin.json
docker compose restart mailrise
docker compose logs mailrise    # a new setup token is printed
```
