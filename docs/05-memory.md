# Memory System

## Overview

Clawdbot agents start fresh each session. Memory files provide continuity between sessions.

## Memory Architecture

```
/opt/clawdbot/.clawdbot/agents/main/agent/
├── MEMORY.md              # Long-term facts (permanent)
└── memory/
    └── YYYY-MM-DD.md      # Daily notes (per day)
```

| File | Purpose | Retention |
|------|---------|-----------|
| `MEMORY.md` | Preferences, decisions, contacts | Permanent |
| `memory/YYYY-MM-DD.md` | Daily events, tasks, logs | Per day |

## Create Memory Structure

```bash
# Create directories
sudo -u clawdbot mkdir -p /opt/clawdbot/.clawdbot/agents/main/agent/memory

# Create MEMORY.md
sudo -u clawdbot cat > /opt/clawdbot/.clawdbot/agents/main/agent/MEMORY.md << 'EOF'
# Long-Term Memory

## Principal Information
- Name: [Your Name]
- Email: [your@email.com]
- Timezone: [Your/Timezone]
- Preferred language: [English/Portuguese/etc]

## Preferences
- Communication style: [Direct and concise / Detailed]
- Notification channel: [Telegram / WhatsApp]

## Important Decisions
<!-- Log important decisions with date and context -->

## Contacts
<!-- Important contacts and relationships -->

## Projects
<!-- Active projects and their status -->

## Notes
<!-- Permanent notes that should persist -->

---
*Last updated: [date]*
EOF
```

## Create Daily Note Template

```bash
# Create today's note
TODAY=$(date +%Y-%m-%d)
sudo -u clawdbot cat > /opt/clawdbot/.clawdbot/agents/main/agent/memory/${TODAY}.md << EOF
# Daily Notes - ${TODAY}

## Events
- Session started

## Tasks
- [ ] Pending tasks

## Completed
- [x] Completed items

## Notes
<!-- Notes for today -->
EOF
```

## Configure Agent to Use Memory

Update `/opt/clawdbot/.clawdbot/agents/main/agent/AGENTS.md`:

```markdown
# Agent Instructions

## Memory System

You wake up fresh each session. These files are your continuity:

### On session start:
1. Read MEMORY.md for context about the principal
2. Read today's daily note (memory/YYYY-MM-DD.md) if exists
3. Read yesterday's daily note if exists

### During conversation:
- Learn something important → update MEMORY.md
- Task completed → log in daily note
- Decision made → log with context and reasoning

### What to save in MEMORY.md:
- Preferences expressed by the principal
- Important decisions and their reasoning
- Recurring tasks or patterns
- Contact information and relationships
- Project statuses and milestones

### What to save in daily notes:
- Events and meetings
- Tasks completed
- Temporary notes
- Daily logs

### What NOT to save:
- Trivial small talk
- Temporary information
- Passwords or API tokens (use secure storage)
```

## Add Memory to System Prompt

Add to your system prompt in `clawdbot.json`:

```
## MEMORY SYSTEM

You have persistent memory! At session start, READ these files:
1. MEMORY.md - Long-term facts about the principal
2. memory/YYYY-MM-DD.md - Today's and yesterday's notes

During conversations:
- Learn something important? Update MEMORY.md
- Task completed? Log in daily note
- Decision made? Log with context

Memory location: /opt/clawdbot/.clawdbot/agents/main/agent/
```

## Session Behavior

| Event | Memory Action |
|-------|---------------|
| Session start | Read MEMORY.md + today/yesterday notes |
| Important fact learned | Update MEMORY.md |
| Task completed | Log in daily note |
| Decision made | Log in daily note with context |
| Session compacting | Write summary to memory before compaction |

## Verify Memory is Working

Ask the agent:
> "Read your memory file"

Or:
> "cat MEMORY.md"

The agent should be able to read and report the contents.

## Next Steps

- [Reminders & Cron](06-reminders.md) - Schedule tasks
