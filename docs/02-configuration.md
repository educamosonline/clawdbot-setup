# Configuration

## Main Configuration File

Location: `/opt/clawdbot/.clawdbot/clawdbot.json`

## Complete Configuration Example

```json
{
  "gateway": {
    "mode": "local",
    "port": 18789,
    "bind": "loopback",
    "auth": {
      "token": "your-secure-random-token-here"
    }
  },
  "browser": {
    "enabled": true,
    "controlUrl": "http://127.0.0.1:18791",
    "defaultProfile": "clawd"
  },
  "agents": {
    "defaults": {
      "model": {
        "primary": "anthropic/claude-sonnet-4-5",
        "fallbacks": ["anthropic/claude-haiku-4-5"]
      },
      "systemPrompt": "Your custom system prompt here...",
      "tools": {
        "profile": "full"
      },
      "workspace": "/opt/clawdbot/.clawdbot/agents/main/agent"
    }
  },
  "providers": {
    "telegram": {
      "enabled": true,
      "botUsername": "your_bot_username"
    },
    "whatsapp": {
      "enabled": true,
      "selfChatMode": true,
      "dmPolicy": "allowlist",
      "allowFrom": ["+5511999999999"]
    }
  },
  "tools": {
    "profile": "full",
    "audio": {
      "transcription": {
        "enabled": true,
        "provider": "openai-whisper-api"
      }
    }
  },
  "talk": {
    "enabled": true,
    "voiceId": "your-elevenlabs-voice-id",
    "modelId": "eleven_v3",
    "outputFormat": "mp3_44100_128"
  }
}
```

## Configuration Sections

### Gateway

| Field | Description | Default |
|-------|-------------|---------|
| `mode` | Operating mode | `local` |
| `port` | WebSocket port | `18789` |
| `bind` | Network binding | `loopback` |
| `auth.token` | Authentication token | Required |

### Models

**IMPORTANT:** Use correct model names:
- `anthropic/claude-sonnet-4-5` (NOT `claude-sonnet-4`)
- `anthropic/claude-haiku-4-5`
- `anthropic/claude-opus-4-5`

### Providers

#### Telegram
```json
{
  "telegram": {
    "enabled": true,
    "botUsername": "your_bot"
  }
}
```

Create bot via [@BotFather](https://t.me/BotFather) on Telegram.

#### WhatsApp
```json
{
  "whatsapp": {
    "enabled": true,
    "selfChatMode": true,
    "dmPolicy": "allowlist",
    "allowFrom": ["+5511999999999"]
  }
}
```

Policies:
- `allowlist` - Only respond to numbers in `allowFrom`
- `open` - Respond to anyone (not recommended)

### Voice (Optional)

Requires ElevenLabs API key for text-to-speech.

```json
{
  "talk": {
    "enabled": true,
    "voiceId": "voice-id-from-elevenlabs",
    "modelId": "eleven_v3",
    "outputFormat": "mp3_44100_128"
  }
}
```

## Reverse Proxy (Caddy)

For web access with SSL:

```caddyfile
assistant.yourdomain.com {
    reverse_proxy 127.0.0.1:18789
    encode gzip
}
```

## Next Steps

- [Tools Setup](03-tools.md) - Critical for full functionality
