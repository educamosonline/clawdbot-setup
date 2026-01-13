# Tools Setup

## CRITICAL: Enable Full Tools Access

By default, Clawdbot restricts which tools the agent can use. Without proper configuration, the agent cannot:
- Execute bash commands
- Create reminders
- Access many features

## The Problem

If your agent says things like:
- "I don't have access to bash"
- "I cannot execute commands"
- "The exec tool is not available"

Then you need to configure `tools.profile`.

## The Solution

Set `tools.profile: "full"` at **BOTH** levels in `clawdbot.json`:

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

## Why Both Levels?

- **Agent level** (`agents.defaults.tools.profile`): Controls what the agent can request
- **Global level** (`tools.profile`): Controls what the gateway allows

Both must be set to `"full"` for complete access.

## Verify Tools Are Working

After updating the config and restarting:

```bash
sudo systemctl restart clawdbot
```

Test by asking the agent:
> "Execute: echo hello"

- If it works → Tools are configured correctly
- If it fails → Check the config above

## Tool Profiles

| Profile | Description |
|---------|-------------|
| `full` | All tools enabled |
| `safe` | Limited tools (default) |
| `minimal` | Very restricted |

## Custom Tool Configuration

For fine-grained control:

```json
{
  "tools": {
    "allow": ["exec", "read", "write", "edit", "cron"],
    "deny": ["browser"]
  }
}
```

## Available Tools

| Tool | Description |
|------|-------------|
| `exec` | Execute shell commands |
| `read` | Read files |
| `write` | Write files |
| `edit` | Edit files |
| `cron` | Schedule tasks |
| `browser` | Web automation |
| `message` | Send messages |

## Next Steps

- [Email Integration](04-email.md) - Setup email access
- [Memory System](05-memory.md) - Enable persistent memory
