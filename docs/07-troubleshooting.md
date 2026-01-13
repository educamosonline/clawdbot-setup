# Troubleshooting

## Common Issues and Solutions

### "I don't have access to bash/exec"

**Problem:** Agent cannot execute commands.

**Solution:** Set `tools.profile: "full"` at BOTH levels:

```json
{
  "agents": {
    "defaults": {
      "tools": {
        "profile": "full"
      }
    }
  },
  "tools": {
    "profile": "full"
  }
}
```

Then restart:
```bash
sudo systemctl restart clawdbot
```

---

### "Unknown model" error

**Problem:** Model not recognized.

**Solution:** Use correct model names:
- `anthropic/claude-sonnet-4-5` (NOT `claude-sonnet-4`)
- `anthropic/claude-haiku-4-5`
- `anthropic/claude-opus-4-5`

---

### Cron/reminders not working

**Problem:** Scheduled tasks don't execute.

**Solution:**
1. Use CLI via exec, not the cron tool directly
2. Verify job exists: `clawdbot cron list`
3. Check logs: `journalctl -u clawdbot -f`
4. Ensure `--deliver --provider telegram` is included

---

### Email (himalaya) authentication failed

**Problem:** Can't connect to email server.

**Solution:**
1. Verify server address (use autodiscover for Exchange)
2. Check password file exists and has correct permissions:
   ```bash
   ls -la /opt/clawdbot/.config/himalaya/.password
   # Should show: -rw------- clawdbot clawdbot
   ```
3. Test connection:
   ```bash
   sudo -u clawdbot himalaya folder list
   ```
4. For Exchange, find correct server via autodiscover

---

### Bot not responding

**Problem:** No response from Telegram/WhatsApp.

**Solution:**
1. Check service status:
   ```bash
   sudo systemctl status clawdbot
   ```
2. Check logs:
   ```bash
   sudo journalctl -u clawdbot -n 50
   ```
3. Run doctor:
   ```bash
   clawdbot doctor --non-interactive
   ```
4. Verify provider is enabled in config

---

### Memory not persisting

**Problem:** Agent doesn't remember previous sessions.

**Solution:**
1. Ensure memory files exist:
   ```bash
   ls -la /opt/clawdbot/.clawdbot/agents/main/agent/MEMORY.md
   ls -la /opt/clawdbot/.clawdbot/agents/main/agent/memory/
   ```
2. Check AGENTS.md has memory instructions
3. Verify workspace path in config matches actual location
4. Test by asking: "cat MEMORY.md"

---

### WhatsApp session expired

**Problem:** WhatsApp 401 Unauthorized.

**Solution:**
```bash
# Logout
clawdbot providers logout --provider whatsapp

# Login again (scan QR)
clawdbot providers login --provider whatsapp --verbose
```

---

### Pairing issues

**Problem:** New users can't connect.

**Solution:**
```bash
# List pending requests
clawdbot pairing list telegram

# Approve specific code
clawdbot pairing approve telegram <code>
```

---

### CLI "unauthorized" connecting to gateway

**Problem:** CLI commands fail with unauthorized.

**Solution:** Create local config with auth token:

```bash
mkdir -p ~/.clawdbot
cat > ~/.clawdbot/clawdbot.json << 'EOF'
{
  "gateway": {
    "mode": "local",
    "port": 18789,
    "auth": {
      "token": "your-gateway-token-here"
    }
  }
}
EOF
```

---

### High memory usage

**Problem:** Clawdbot using too much RAM.

**Solution:**
1. Session history accumulates in memory
2. Restart periodically:
   ```bash
   sudo systemctl restart clawdbot
   ```
3. Or configure session limits in config

---

### Bot acts "just born" / asks for name

**Problem:** Agent doesn't maintain personality.

**Solution:**
1. Delete BOOTSTRAP.md if it exists:
   ```bash
   rm -f /opt/clawdbot/.clawdbot/agents/main/agent/BOOTSTRAP.md
   ```
2. Ensure SOUL.md and IDENTITY.md are properly configured
3. Clear sessions:
   ```bash
   clawdbot sessions clear
   ```
4. Restart service

---

## Diagnostic Commands

```bash
# Service status
sudo systemctl status clawdbot

# Recent logs
sudo journalctl -u clawdbot -n 100

# Follow logs live
sudo journalctl -u clawdbot -f

# Health check
clawdbot health

# Full diagnostics
clawdbot doctor --non-interactive

# List sessions
clawdbot sessions

# List skills
clawdbot skills

# Check providers
clawdbot providers status
```

## Getting Help

- Documentation: https://docs.clawd.bot
- GitHub: https://github.com/clawdbot/clawdbot
