# Filters and templates

**Filters** decide *which* recipient handles an email. **Templates** decide *what* the notification says.

## Filters: route by sender and subject

Normally an address maps to one recipient. Filters let one address go different places depending on **who sent** the email or **what the subject says**. Typical use: all cameras send to `cameras@mailrise.xyz`, but the front door camera's motion alerts should go to your phone while everything else goes to a quiet Discord channel.

In the web interface, open a recipient and fill in **Only for some emails**:

- **Sender address is any of**: one pattern per line, for example `*@frontdoor.lan`.
- **Subject is any of**: one pattern per line, for example `*motion*`.

How matching works:

- `*` matches anything and `?` one character. `*motion*` means "contains motion".
- Case is ignored. `*Motion*` and `*motion*` are the same.
- The sender is matched on the bare address: `Front Door <cam@frontdoor.lan>` is checked as `cam@frontdoor.lan`.
- A list matches if **any** line matches.
- When both sender and subject are set, an email must match **both**.

### What happens when an email doesn't match

Mailrise moves on to the **next recipient in the list whose address also fits**. If none is left, that email isn't forwarded (and the log says `No configuration for … matches this sender and subject`).

Because every recipient's address must be unique, the fallback uses a wildcard. The pattern looks like this:

| Order | Address | Filters | Result |
|---|---|---|---|
| 1 | `cameras` | sender `*@frontdoor.lan`, subject `*motion*` | Front door motion → phone |
| 2 | `cameras*` | none | Every other email to cameras@ → Discord |

![A recipient with filters](images/recipient.png)

In YAML:

```yaml
configs:
  cameras:
    urls:
      - pover://USER_KEY@APP_TOKEN
    mailrise:
      match:
        from: "*@frontdoor.lan"
        subject:
          - "*motion*"
          - "*person*"

  "cameras*":
    urls:
      - discord://WEBHOOK_ID/WEBHOOK_TOKEN
```

Requests through the [Apprise API input](Apprise-API-input) are filtered the same way: the title counts as the subject, and the sender is always `apprise-api@mailrise.xyz`.

## Templates: what the notification says

Each recipient has three settings under **Notification content**:

| Setting | Default | Meaning |
|---|---|---|
| **Title template** | `$subject ($from)` | The notification title. |
| **Body template** | `$body` | The notification text. |
| **Body format** | Automatic | `text`, `html` or `markdown`. Automatic uses the email's own format (HTML emails stay HTML). |

### Variables

Write a variable with a `$`. Use `${name}` when letters follow directly, as in `${subject}!`.

| Variable | Contains | Example |
|---|---|---|
| `$subject` | The email subject | `Motion detected` |
| `$from` | The sender as written in the email | `Front Door <cam@frontdoor.lan>` |
| `$body` | The email body text | `Motion on channel 1 at 14:02` |
| `$to` | The recipient's full address | `cameras@mailrise.xyz` |
| `$config` | The name part of the address, or the full address if it isn't on `mailrise.xyz` | `cameras` |
| `$type` | The notification type | `info`, `success`, `warning` or `failure` |

Unknown variables are left as they are, and a literal dollar sign is written `$$`.

### Examples

Just the subject as the title, without the sender:

```
Title template:  $subject
```

Put everything in the title (handy for services that show only one line, like a smartwatch) and leave the body empty:

```
Title template:  Urgent: ${body}
Body template:   (empty)
Body format:     text
```

Label notifications by the device:

```
Title template:  [$config] $subject
```

If you change the body template away from `$body`, set **Body format** explicitly (usually `text`), since Mailrise can no longer tell what format your text is in.

In YAML:

```yaml
configs:
  telegram_and_discord:
    urls:
      - tgram://BOT_TOKEN
      - discord://WEBHOOK_ID/WEBHOOK_TOKEN
    mailrise:
      title_template: "Urgent: ${body}"
      body_template: ""
      body_format: text
```

### HTML emails

Many devices send HTML email. Mailrise passes HTML to Apprise as HTML, and Apprise converts it to plain text for services that can't show HTML.
