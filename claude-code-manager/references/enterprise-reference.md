# Enterprise Reference — Claude Code Manager

Sources: https://code.claude.com/docs/en/server-managed-settings · https://code.claude.com/docs/en/monitoring-usage · https://code.claude.com/docs/en/analytics · https://code.claude.com/docs/en/zero-data-retention · https://code.claude.com/docs/en/security · https://code.claude.com/docs/en/authentication · https://code.claude.com/docs/en/data-usage · https://code.claude.com/docs/en/costs · https://code.claude.com/docs/en/setup

## Server-Managed Settings

Centrally configure Claude Code from the claude.ai admin console. Available for Teams and Enterprise plans.

### Setup
1. Navigate to claude.ai → Admin Settings → Claude Code → Managed settings
2. Define JSON configuration (same format as settings.json)
3. Save — clients receive on next startup or hourly poll

### Deployment Methods

| Method | Platform | Location |
|--------|----------|----------|
| Admin Console | All | claude.ai → Admin Settings → Claude Code |
| JSON file | Linux | `/etc/Claude Code/managed-settings.json` |
| Directory | Linux | `/etc/Claude Code/managed-settings.d/*.json` |
| Plist | macOS | `~/Library/Managed Preferences/com.anthropic.claudecode.plist` |
| Registry | Windows | `HKLM\Software\Policies\Anthropic\ClaudeCode` |
| MDM | macOS | Deploy via Jamf, Mosyle, etc. |

### What Can Be Configured
- All settings.json keys (permissions, hooks, sandbox, etc.)
- Hooks (with security approval dialog on first run)
- Environment variables
- Permission rules (allow/ask/deny)
- Auto mode classifier
- Managed-only settings

### Example: Org-Wide Security Config
```json
{
  "permissions": {
    "deny": [
      "Bash(curl *)", "Bash(wget *)", "Bash(sudo *)",
      "Read(./.env)", "Read(./.env.*)", "Read(./secrets/**)"
    ],
    "disableBypassPermissionsMode": "disable",
    "allowManagedPermissionRulesOnly": true
  },
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{ "type": "command", "command": "/usr/local/bin/audit-edit.sh" }]
    }]
  },
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "denyRead": ["~/.ssh", "~/.aws", "~/.gnupg"],
      "denyWrite": ["~/.ssh", "~/.aws"]
    }
  },
  "autoMode": {
    "environment": [
      "Source control: github.example.com/acme-corp",
      "Trusted domains: *.corp.example.com"
    ]
  }
}
```

### Precedence
Server-managed settings **always override** all other scopes (user, project, local). Managed-only settings (`allowManagedPermissionRulesOnly`, `disableBypassPermissionsMode`, `allowManagedDomainsOnly`) only work at the managed scope.

## Monitoring — OpenTelemetry

Export metrics and events for observability.

### Enable
```bash
CLAUDE_CODE_ENABLE_TELEMETRY=1
OTEL_METRICS_EXPORTER=otlp          # or "console"
OTEL_LOGS_EXPORTER=otlp             # or "console"
OTEL_EXPORTER_OTLP_ENDPOINT=http://localhost:4318
OTEL_EXPORTER_OTLP_HEADERS="Authorization=Bearer token"
```

### 8 Metrics

| Metric | Type | Description |
|--------|------|-------------|
| `claude_code.session.count` | Counter | Sessions started |
| `claude_code.session.duration_ms` | Histogram | Session duration |
| `claude_code.tokens.input` | Counter | Input tokens consumed |
| `claude_code.tokens.output` | Counter | Output tokens generated |
| `claude_code.tokens.cache_read` | Counter | Cache read tokens |
| `claude_code.tokens.cache_write` | Counter | Cache write tokens |
| `claude_code.tool.call_count` | Counter | Tool calls made |
| `claude_code.cost.usd` | Counter | Cost in USD |

### 5 Event Types

| Event | Description | Key Attributes |
|-------|-------------|---------------|
| `claude_code.session.start` | Session started | model, permission_mode |
| `claude_code.session.end` | Session ended | duration_ms, total_cost |
| `claude_code.tool.use` | Tool called | tool_name, success |
| `claude_code.conversation.turn` | User/assistant turn | role, token_count |
| `claude_code.error` | Error occurred | error_type, message |

### Metric Attributes
All metrics include: `session_id`, `model`, `organization_id`, `user_id`

## Analytics Dashboard

Available at `claude.ai/analytics/claude-code` for Teams and Enterprise.

### Features
- Usage trends over time (tokens, cost, sessions)
- Per-user and per-team breakdowns
- Model usage distribution
- Tool call frequency analysis
- GitHub integration for PR attribution
- Cost allocation by project/team

### GitHub Integration
- Link GitHub org to Anthropic workspace
- Attribute Claude Code PRs to teams
- Track code review metrics
- Measure time-to-merge impact

## Zero Data Retention (ZDR)

Enterprise feature ensuring no conversation data is retained by Anthropic.

### How It Works
- Conversations are processed in real-time
- No conversation data stored on Anthropic servers after response
- No data used for model training
- Audit logs available (metadata only)

### Enable
- Contact Anthropic sales for Enterprise plan
- Enable via admin console
- Applies to all users in the organization

## Security Model

### Defense in Depth
1. **Permission system**: allow/ask/deny rules control tool access
2. **Sandboxing**: OS-level filesystem and network isolation
3. **Code execution**: All code runs locally on user's machine
4. **No remote execution**: Claude never runs code on Anthropic servers
5. **Hooks**: Pre/post-execution validation and audit

### Security Features
- Tool-level access control with glob patterns
- Managed-only settings for org-wide enforcement
- Sandbox prevents filesystem/network escape
- Audit logging via hooks
- Config change detection via ConfigChange hook
- Secret detection in permission deny rules

### Best Practices
- Use `deny` rules for sensitive paths (.env, credentials, keys)
- Enable sandboxing for untrusted codebases
- Use managed settings for org-wide security policies
- Set up audit hooks for compliance
- Disable bypass mode in managed settings

## Authentication

### Methods

| Method | Use Case | Setup |
|--------|----------|-------|
| **Anthropic API Key** | Direct API access | `ANTHROPIC_API_KEY` env var |
| **OAuth** | Claude.ai account | `claude --login` (browser flow) |
| **Console Auth** | Anthropic Console | `claude --console` |
| **Bedrock** | AWS deployment | `CLAUDE_CODE_USE_BEDROCK=1` + AWS creds |
| **Vertex AI** | GCP deployment | `CLAUDE_CODE_USE_VERTEX=1` + GCP creds |
| **Foundry** | Anthropic Foundry | `CLAUDE_CODE_USE_FOUNDRY=1` |

### API Key Helper
Script that dynamically provides API key:
```json
{
  "apiKeyHelper": "./scripts/get-api-key.sh"
}
```

### AWS Credential Helpers
```json
{
  "awsAuthRefresh": "aws sso login --profile myprofile",
  "awsCredentialExport": "/bin/generate_aws_grant.sh"
}
```

## Data Usage

### What Data Is Sent
- Conversation messages (user prompts + Claude responses)
- Tool call inputs and outputs
- File contents when read or edited
- System prompt and CLAUDE.md contents
- Session metadata (model, timestamps)

### What Data Is NOT Sent
- Files not actively read/edited
- Other running processes
- System credentials (unless in read files)

### Privacy Controls
- Zero Data Retention (Enterprise)
- `DISABLE_TELEMETRY=1` to disable analytics
- `DISABLE_ERROR_REPORTING=1` to disable error reports
- Permission deny rules prevent reading sensitive files
- Sandbox prevents access to restricted paths

## Costs

### Pricing Tiers

| Plan | Price | Included | Context |
|------|-------|----------|---------|
| **Pro** | $20/month | Limited usage | 200K tokens |
| **Max 5x** | $100/month | 5x Pro usage | 1M tokens |
| **Max 20x** | $200/month | 20x Pro usage | 1M tokens |
| **Team** | Per seat | Team features | 1M tokens |
| **Enterprise** | Custom | Full features + ZDR | 1M tokens |

### Token Rates (Standard)
| Model | Input | Output |
|-------|-------|--------|
| Opus 4.6 | $15/MTok | $75/MTok |
| Sonnet 4.6 | $3/MTok | $15/MTok |
| Haiku 4.5 | $0.80/MTok | $4/MTok |

### Fast Mode Rates
| Model | Input | Output |
|-------|-------|--------|
| Opus 4.6 Fast | $30/MTok | $150/MTok |

### Cost Monitoring
- `/cost` command in session
- Statusline cost display
- OpenTelemetry `claude_code.cost.usd` metric
- Analytics dashboard

## Setup & Installation

### System Requirements
- Node.js 18+ (bundled in some installations)
- macOS 12+, Linux (glibc 2.17+), Windows 10+ (via WSL2)
- Terminal with 80+ column support

### Installation
```bash
# npm (global)
npm install -g @anthropic-ai/claude-code

# Homebrew (macOS)
brew install claude-code

# Direct download
# Visit claude.ai/code for platform-specific installers
```

### First Run
```bash
claude
# Follow authentication flow (browser opens for OAuth)
# Or set ANTHROPIC_API_KEY in environment
```

### Verify Installation
```bash
claude --version
claude /doctor    # Diagnose configuration issues
```
