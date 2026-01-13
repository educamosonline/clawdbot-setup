# Reminders & Scheduled Tasks

## Overview

Clawdbot supports scheduled tasks via the cron system. Tasks can be one-time or recurring.

## IMPORTANT: Use CLI, Not Tool Directly

The `cron` tool has a complex JSON schema that's error-prone. **Always use the CLI via exec command.**

## One-Time Reminders

### Relative Time

```bash
clawdbot cron add \
  --name "reminder-name" \
  --at "5m" \
  --session isolated \
  --message "Your reminder text" \
  --deliver \
  --provider telegram
```

Time formats:
- `5m` - 5 minutes
- `1h` - 1 hour
- `2d` - 2 days

### Specific DateTime

```bash
clawdbot cron add \
  --name "meeting-reminder" \
  --at "2026-01-14T14:00:00-03:00" \
  --session isolated \
  --message "Meeting in 30 minutes!" \
  --deliver \
  --provider telegram
```

Use ISO 8601 format with timezone.

## Recurring Reminders

### Daily

```bash
clawdbot cron add \
  --name "daily-standup" \
  --cron "0 9 * * *" \
  --tz "America/Sao_Paulo" \
  --session isolated \
  --message "Good morning! Time for standup." \
  --deliver \
  --provider telegram
```

### Weekly (Every Friday at 5 PM)

```bash
clawdbot cron add \
  --name "weekly-review" \
  --cron "0 17 * * 5" \
  --tz "America/Sao_Paulo" \
  --session isolated \
  --message "Time for weekly review!" \
  --deliver \
  --provider telegram
```

### Monthly (First day at 9 AM)

```bash
clawdbot cron add \
  --name "monthly-report" \
  --cron "0 9 1 * *" \
  --tz "America/Sao_Paulo" \
  --session isolated \
  --message "Monthly report time!" \
  --deliver \
  --provider telegram
```

## Cron Expression Format

```
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-6, 0=Sunday)
│ │ │ │ │
* * * * *
```

Examples:
- `0 9 * * *` - Every day at 9:00 AM
- `0 9 * * 1` - Every Monday at 9:00 AM
- `0 9 * * 1-5` - Weekdays at 9:00 AM
- `*/30 * * * *` - Every 30 minutes
- `0 9,18 * * *` - At 9:00 AM and 6:00 PM

## Manage Reminders

```bash
# List all reminders
clawdbot cron list

# Remove a reminder
clawdbot cron rm <job-id>

# Run immediately (for testing)
clawdbot cron run <job-id>
```

## Command Parameters

| Parameter | Description |
|-----------|-------------|
| `--name` | Unique name for the job |
| `--at` | One-time: relative (5m) or ISO datetime |
| `--cron` | Recurring: cron expression |
| `--tz` | Timezone (e.g., America/Sao_Paulo) |
| `--session` | `isolated` (recommended) or `main` |
| `--message` | The reminder message |
| `--deliver` | Send to provider (not just log) |
| `--provider` | `telegram` or `whatsapp` |

## System Prompt for Reminders

Add to your system prompt:

```
## CREATING REMINDERS

To create reminders, use the clawdbot cron CLI via exec tool:

### One-time reminder:
exec({ command: "clawdbot cron add --name 'reminder-name' --at '5m' --session isolated --message 'Your reminder text' --deliver --provider telegram" })

### Daily reminder:
exec({ command: "clawdbot cron add --name 'daily-reminder' --cron '0 9 * * *' --tz 'America/Sao_Paulo' --session isolated --message 'Daily reminder' --deliver --provider telegram" })

### List reminders:
exec({ command: "clawdbot cron list" })

### Remove reminder:
exec({ command: "clawdbot cron rm <job-id>" })
```

## Troubleshooting

### Reminder not triggering
- Check `clawdbot cron list` to verify job exists
- Verify timezone is correct
- Check gateway logs: `journalctl -u clawdbot -f`

### Wrong time
- Always specify `--tz` for recurring jobs
- Use ISO 8601 with timezone for one-time jobs

## Next Steps

- [Troubleshooting](07-troubleshooting.md) - Common issues and solutions
