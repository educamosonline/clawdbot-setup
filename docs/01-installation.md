# Installation

## Prerequisites

- Ubuntu 22.04+ (or similar Linux distro)
- Node.js 18+
- npm or yarn

## Step 1: Install Clawdbot

```bash
# Install globally
npm install -g clawdbot

# Verify installation
clawdbot --version
```

## Step 2: Create System User

```bash
# Create dedicated user for production
sudo adduser --system --group --home /opt/clawdbot clawdbot

# Create directory structure
sudo mkdir -p /opt/clawdbot/.clawdbot
sudo chown -R clawdbot:clawdbot /opt/clawdbot
```

## Step 3: Create Environment File

```bash
sudo -u clawdbot cat > /opt/clawdbot/.env << 'EOF'
# Required
ANTHROPIC_API_KEY=sk-ant-api03-YOUR_KEY_HERE

# Telegram (required for Telegram bot)
TELEGRAM_BOT_TOKEN=YOUR_BOT_TOKEN_HERE

# Optional - Web Search
BRAVE_API_KEY=YOUR_BRAVE_KEY_HERE

# Optional - Voice Transcription
OPENAI_API_KEY=YOUR_OPENAI_KEY_HERE

# Optional - Voice Output
ELEVENLABS_API_KEY=YOUR_ELEVENLABS_KEY_HERE

NODE_ENV=production
EOF

# Secure the file
sudo chmod 600 /opt/clawdbot/.env
sudo chown clawdbot:clawdbot /opt/clawdbot/.env
```

## Step 4: Initialize Clawdbot

```bash
# As clawdbot user, run setup
sudo -u clawdbot clawdbot setup
```

## Step 5: Create Systemd Service

```bash
sudo cat > /etc/systemd/system/clawdbot.service << 'EOF'
[Unit]
Description=Clawdbot Personal AI Assistant Gateway
Documentation=https://docs.clawd.bot
After=network.target

[Service]
Type=simple
User=clawdbot
Group=clawdbot
WorkingDirectory=/opt/clawdbot
EnvironmentFile=/opt/clawdbot/.env
ExecStart=/usr/bin/clawdbot gateway --port 18789 --bind loopback --verbose
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
EOF

# Enable and start
sudo systemctl daemon-reload
sudo systemctl enable clawdbot
sudo systemctl start clawdbot
```

## Step 6: Verify Installation

```bash
# Check service status
sudo systemctl status clawdbot

# Check logs
sudo journalctl -u clawdbot -f

# Test health
curl http://127.0.0.1:18789/health
```

## Next Steps

- [Configuration](02-configuration.md) - Configure the bot
- [Tools Setup](03-tools.md) - Enable full tool access
