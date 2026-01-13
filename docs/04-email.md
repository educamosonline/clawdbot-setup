# Email Integration

## Overview

Clawdbot supports two email integrations:

| Tool | Use Case |
|------|----------|
| `gog` | Google Workspace / Gmail accounts |
| `himalaya` | Exchange, Office 365, custom IMAP/SMTP |

## Google Accounts (gog)

The `gog` skill is built-in for Google accounts.

```bash
# Add Google account
gog auth add user@gmail.com --services gmail,calendar,drive

# Follow OAuth flow in browser
```

## Exchange/IMAP Accounts (himalaya)

For non-Google accounts, use the **himalaya** CLI.

### Install Himalaya

```bash
# Download latest release
curl -L https://github.com/pimalaya/himalaya/releases/download/v1.1.0/himalaya-linux-x86_64.tar.gz | tar xz
sudo mv himalaya /usr/local/bin/
chmod +x /usr/local/bin/himalaya
```

### Create Configuration

Create `/opt/clawdbot/.config/himalaya/config.toml`:

```toml
# Himalaya Configuration

[accounts.main]
default = true
email = "user@yourdomain.com"
display-name = "Your Name"

# Folder aliases (adjust to your server's names)
folder.aliases.inbox = "INBOX"
folder.aliases.sent = "Sent Items"
folder.aliases.drafts = "Drafts"
folder.aliases.trash = "Deleted Items"

# IMAP Backend
backend.type = "imap"
backend.host = "mail.yourdomain.com"
backend.port = 993
backend.encryption.type = "tls"
backend.login = "user@yourdomain.com"
backend.auth.type = "password"
backend.auth.cmd = "cat /opt/clawdbot/.config/himalaya/.password"

# SMTP Backend
message.send.backend.type = "smtp"
message.send.backend.host = "mail.yourdomain.com"
message.send.backend.port = 587
message.send.backend.encryption.type = "start-tls"
message.send.backend.login = "user@yourdomain.com"
message.send.backend.auth.type = "password"
message.send.backend.auth.cmd = "cat /opt/clawdbot/.config/himalaya/.password"
```

### Create Password File

```bash
# Create password file
echo -n "your-email-password" > /opt/clawdbot/.config/himalaya/.password

# Secure it
chmod 600 /opt/clawdbot/.config/himalaya/.password
chown clawdbot:clawdbot /opt/clawdbot/.config/himalaya/.password
```

### Test Connection

```bash
# Test as clawdbot user
sudo -u clawdbot himalaya folder list
sudo -u clawdbot himalaya envelope list --folder INBOX --page-size 5
```

## Hostway Exchange

For Hostway Exchange accounts, find the correct server via autodiscover:

```bash
curl -s -u "user@domain.com:password" -X POST \
  -H "Content-Type: text/xml" \
  -d '<?xml version="1.0"?>
<Autodiscover xmlns="http://schemas.microsoft.com/exchange/autodiscover/outlook/requestschema/2006">
  <Request>
    <EMailAddress>user@domain.com</EMailAddress>
    <AcceptableResponseSchema>http://schemas.microsoft.com/exchange/autodiscover/outlook/responseschema/2006a</AcceptableResponseSchema>
  </Request>
</Autodiscover>' \
  "https://autodiscover.yourdomain.com/autodiscover/autodiscover.xml"
```

Common Hostway servers:
- `east.exch129.serverdata.net`
- `west.exch129.serverdata.net`

## Himalaya Commands

```bash
# List recent emails
himalaya envelope list --folder INBOX --page-size 10

# Read email by ID
himalaya message read <ID>

# Send email
echo -e "Subject: Test\nTo: recipient@example.com\n\nBody here." | himalaya message send

# Reply to email
himalaya message reply <ID>

# List folders
himalaya folder list

# Move email
himalaya message move <ID> --folder "Archive"

# Delete email
himalaya message delete <ID>
```

## System Prompt for Email

Add to your system prompt:

```
## EMAIL ACCOUNTS

### Google Accounts (use gog CLI):
- user@gmail.com

### Exchange/IMAP Accounts (use himalaya CLI):
- user@company.com (NOT Google - use himalaya!)

## HIMALAYA COMMANDS

List emails: himalaya envelope list --folder INBOX --page-size 10
Read email: himalaya message read <ID>
Send email: echo -e "Subject: X\nTo: Y\n\nBody" | himalaya message send
```

## Next Steps

- [Memory System](05-memory.md) - Enable persistent memory
