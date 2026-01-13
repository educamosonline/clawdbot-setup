# Clawdbot Setup Guide

Complete guide for deploying Clawdbot as a personal AI assistant.

## Overview

Clawdbot is a personal AI assistant gateway that connects to multiple chat providers (Telegram, WhatsApp) and uses Claude models from Anthropic.

## Features

- Multi-provider support (Telegram, WhatsApp, Web)
- Persistent memory system
- Email integration (Google via gog, Exchange/IMAP via himalaya)
- Scheduled reminders and tasks (cron)
- Voice input/output (Whisper + ElevenLabs)
- Web browsing capabilities

## Quick Start

1. [Installation](docs/01-installation.md)
2. [Configuration](docs/02-configuration.md)
3. [Tools Setup](docs/03-tools.md)
4. [Email Integration](docs/04-email.md)
5. [Memory System](docs/05-memory.md)
6. [Reminders & Cron](docs/06-reminders.md)
7. [Troubleshooting](docs/07-troubleshooting.md)

## Requirements

- Ubuntu 22.04+ or similar Linux
- Node.js 18+
- API Keys:
  - Anthropic (Claude models)
  - Telegram Bot Token
  - Optional: Brave Search, OpenAI (Whisper), ElevenLabs

## Directory Structure

```
/opt/clawdbot/
├── .clawdbot/
│   ├── clawdbot.json              # Main configuration
│   └── agents/main/
│       ├── agent/
│       │   ├── SOUL.md            # Core personality
│       │   ├── IDENTITY.md        # Quick identity
│       │   ├── AGENTS.md          # Agent instructions
│       │   ├── MEMORY.md          # Long-term memory
│       │   └── memory/            # Daily notes
│       └── sessions/              # Conversation history
├── .config/
│   └── himalaya/                  # Email config (if using)
├── .env                           # API keys (chmod 600)
└── clawd/                         # Workspace
```

## License

MIT

## Contributing

Contributions welcome! Please read the documentation first.
