# Channels, MCP, Remote Control, Scheduled Tasks & Agent Teams Reference — Claude Code Manager

Sources: https://code.claude.com/docs/en/channels · https://code.claude.com/docs/en/channels-reference · https://code.claude.com/docs/en/mcp · https://code.claude.com/docs/en/remote-control · https://code.claude.com/docs/en/agent-teams · https://code.claude.com/docs/en/scheduled-tasks

## MCP — Model Context Protocol

MCP connects Claude Code to external tools and services via stdio-based servers.

### Configuration Locations

| Scope | File | Notes |
|-------|------|-------|
| User | `~/.claude.json` under `mcpServers` | Available in all sessions |
| Project | `.mcp.json` in project root | Team-shared (git-tracked) |
| Managed | managed-settings.json | Org-wide deployment |

### Server Config Format
```json
{
  "mcpServers": {
    "server-name": {
      "command": "npx",
      "args": ["-y", "@org/mcp-server"],
      "env": { "API_KEY": "secret" },
      "cwd": "/working/directory"
    }
  }
}
```

### Tool Naming Convention
MCP tools appear as `mcp__<server>__<tool>` in permission rules:
```json
{
  "permissions": {
    "allow": ["mcp__github__*"],
    "deny": ["mcp__dangerous_server__*"]
  }
}
```

### Deferred Tool Loading
- MCP tool definitions are deferred by default (only names in context)
- Full schemas loaded on demand when Claude needs a specific tool
- Reduces context overhead for servers with many tools
- Use `ToolSearch` to find and load deferred tools

### Common MCP Servers
```json
{
  "mcpServers": {
    "github": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-github"],
      "env": { "GITHUB_TOKEN": "ghp_..." }
    },
    "filesystem": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-filesystem", "/path/to/dir"]
    },
    "postgres": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-postgres", "postgresql://..."]
    },
    "slack": {
      "command": "npx",
      "args": ["-y", "@anthropic-ai/mcp-server-slack"],
      "env": { "SLACK_BOT_TOKEN": "xoxb-..." }
    }
  }
}
```

## Channels — External Message Injection

Channels allow external sources (Telegram, Discord, iMessage, webhooks) to push messages into Claude Code sessions.

### Architecture
1. MCP server declares `claude/channel` capability
2. Server emits `notifications/claude/channel` events with message content
3. Claude Code receives and processes the message in current session context
4. Optional reply tools allow Claude to respond back through the channel

### Enable Channels
```bash
# Via CLI flag
claude --channels

# For development channels
claude --dangerously-load-development-channels
```

### Channel MCP Server Capability
An MCP server becomes a channel by declaring the capability:
```json
{
  "capabilities": {
    "claude/channel": {
      "name": "telegram",
      "description": "Receive messages from Telegram"
    }
  }
}
```

### Channel Event Format
```json
{
  "method": "notifications/claude/channel",
  "params": {
    "channel": "telegram",
    "message": {
      "from": "user@example.com",
      "text": "Can you check the build status?",
      "timestamp": "2025-01-15T10:30:00Z",
      "metadata": {}
    }
  }
}
```

### Reply Tools
Channel servers can provide reply tools:
```json
{
  "tools": [
    {
      "name": "send_reply",
      "description": "Reply to the channel message",
      "inputSchema": {
        "type": "object",
        "properties": {
          "text": { "type": "string" },
          "channel_id": { "type": "string" }
        }
      }
    }
  ]
}
```

### Permission Relay
- Channel messages respect the session's permission mode
- Actions triggered by channel messages still require approval (unless in auto/bypass mode)
- Configure per-channel permissions via MCP tool rules

### Channel Sources
| Source | Description |
|--------|-------------|
| Telegram | Bot-forwarded messages |
| Discord | Bot/webhook messages |
| iMessage | Apple Messages integration |
| Webhooks | Generic HTTP POST |
| Email | Email-to-channel bridges |
| Slack | Slack bot integration |

## Remote Control

Bridge local Claude Code sessions to the claude.ai/code web interface.

### Setup
```bash
# In session
/remote-control

# Via CLI
claude remote-control
```

### How It Works
1. Local Claude Code generates a connection URL
2. Open URL in browser at claude.ai/code
3. Web UI connects to local session
4. All execution stays on local machine
5. Permissions still handled locally

### Features
- Full web UI for Claude Code
- Share session view with team members (read-only)
- Mobile-friendly interface
- File browser and diff viewer
- Same permission model as local session

### Use Cases
- Work from tablet/phone
- Share progress with team
- Use web UI when terminal is inconvenient
- Demo Claude Code to others

## Agent Teams (Experimental)

Multi-session coordination with shared task lists. Multiple Claude instances work in parallel.

### Enable
```bash
CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1
```

### How It Works
1. Main session spawns teammates via `Agent` tool with `isolation: "worktree"`
2. Each teammate gets isolated git worktree
3. Teammates communicate via `SendMessage` tool
4. Shared task list coordinates work
5. TeammateIdle hook fires when a teammate finishes

### Spawning Teammates
```
Agent(
  description: "implement auth module",
  prompt: "Implement the authentication module...",
  isolation: "worktree",
  name: "auth-worker",
  mode: "auto"
)
```

### Communication
```
SendMessage(
  to: "auth-worker",
  message: "The API schema has changed, use v2 endpoints"
)
```

### Shared Task Lists
- Main session maintains a TodoWrite list
- Teammates can read and update tasks
- TaskCreated/TaskCompleted hooks track progress

### Resource Considerations
- ~7x token usage vs standard sessions
- Each teammate uses its own context window
- Git worktrees consume disk space
- Rate limits apply per-session

### Best Practices
- Use for genuinely parallel, independent tasks
- Keep teammate count reasonable (2-4)
- Define clear task boundaries
- Use SendMessage for coordination, not polling
- Clean up worktrees when done

## Scheduled Tasks

### In-Session Loops
```bash
# Recurring prompt every 5 minutes
/loop 5m check build status

# Recurring slash command
/loop 10m /status

# Default interval is 10 minutes
/loop check for new PRs
```

### Cron Tools (Persistent)

#### CronCreate
```
CronCreate(
  schedule: "0 */2 * * *",    # Every 2 hours (cron syntax)
  prompt: "Check CI status and report failures",
  name: "ci-monitor"
)
```

#### CronList
```
CronList()
# Returns all scheduled tasks with IDs, schedules, and prompts
```

#### CronDelete
```
CronDelete(id: "cron_abc123")
```

### Cloud Tasks
- Create via claude.ai/code web interface
- Run as remote agents on schedule
- Useful for monitoring, reporting, maintenance

### Disable Scheduling
```bash
CLAUDE_CODE_DISABLE_CRON=1
```

### Cron Schedule Syntax
Standard 5-field cron:
```
┌───────────── minute (0-59)
│ ┌───────────── hour (0-23)
│ │ ┌───────────── day of month (1-31)
│ │ │ ┌───────────── month (1-12)
│ │ │ │ ┌───────────── day of week (0-6, Sun=0)
│ │ │ │ │
* * * * *
```

Examples:
| Schedule | Meaning |
|----------|---------|
| `*/5 * * * *` | Every 5 minutes |
| `0 */2 * * *` | Every 2 hours |
| `0 9 * * 1-5` | 9 AM weekdays |
| `0 0 * * *` | Daily at midnight |
| `0 8 * * 1` | Monday at 8 AM |
