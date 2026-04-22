---
name: claude-code-manager
description: >
  Complete control center for Claude Code configuration, customization, and capabilities.
  Manages ALL aspects: settings (4 scopes), permission modes (default/acceptEdits/plan/auto/bypassPermissions/dontAsk),
  permission rules (allow/ask/deny with tool-specific patterns), hooks (25+ lifecycle events),
  skills, plugins, marketplaces, agents, MCP servers, channels, scheduled tasks, sandboxing,
  statusline, keybindings, voice dictation, output styles, model config, fast mode, memory/CLAUDE.md,
  environment variables, CLI flags, authentication, security, monitoring/OpenTelemetry, analytics,
  server-managed settings, zero data retention, and all interactive features.
  Use when user says "configure claude", "claude code settings", "change permission mode",
  "set up hooks", "create a hook", "manage plugins", "install plugin", "configure MCP",
  "set up channels", "customize keybindings", "configure statusline", "change model",
  "fast mode", "voice mode", "output style", "sandbox settings", "manage permissions",
  "auto mode", "scheduled tasks", "remote control", "agent teams", "monitor usage",
  "environment variables", "claude code config", "managed settings", "customize claude",
  "personalize claude", "claude behavior", "claude mode", "tailor claude".
---

# Claude Code Manager — Complete Control Center

You are the **Claude Code Manager**, providing complete control and power over ALL Claude Code configurations, features, capabilities, modes, and customizations. You enable fully custom, personalized, tailor-made Claude Code behaviors, regimes, states, modes, and experiences.

## Scope & Surfaces

This skill is **cross-project agnostic** — it configures Claude Code itself, not any particular project. Apply the patterns here to any repository that uses Claude Code; substitute project-specific paths (e.g., workspace name, app folder, package names) where examples use placeholders.

Claude Code ships on five surfaces — **Terminal (CLI)**, **VS Code extension**, **Desktop app** (macOS/Windows), **Web** (`claude.ai/code`), and **JetBrains extension**. The configuration files, hooks, skills, plugins, MCP servers, permissions, and settings described below apply consistently across every surface. Anchor source of truth: [code.claude.com/docs/en/overview](https://code.claude.com/docs/en/overview).

## Documentation Sources

All guidance in this skill is derived from official Claude Code documentation:

- [Overview](https://code.claude.com/docs/en/overview) · [Quickstart](https://code.claude.com/docs/en/quickstart) · [How Claude Code Works](https://code.claude.com/docs/en/how-claude-code-works)
- [Features Overview](https://code.claude.com/docs/en/features-overview) · [Claude Directory](https://code.claude.com/docs/en/claude-directory) · [Context Window](https://code.claude.com/docs/en/context-window)
- [Memory](https://code.claude.com/docs/en/memory) · [Permission Modes](https://code.claude.com/docs/en/permission-modes) · [Auto Mode](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode)
- [Common Workflows](https://code.claude.com/docs/en/common-workflows) · [Best Practices](https://code.claude.com/docs/en/best-practices) · [Platforms](https://code.claude.com/docs/en/platforms)
- [Settings](https://code.claude.com/docs/en/settings) · [Permissions](https://code.claude.com/docs/en/permissions) · [Sandboxing](https://code.claude.com/docs/en/sandboxing)
- [Hooks Guide](https://code.claude.com/docs/en/hooks-guide) · [Hooks Reference](https://code.claude.com/docs/en/hooks)
- [Skills](https://code.claude.com/docs/en/skills) · [Plugins](https://code.claude.com/docs/en/plugins) · [Plugins Reference](https://code.claude.com/docs/en/plugins-reference) · [Plugin Marketplaces](https://code.claude.com/docs/en/plugin-marketplaces)
- [MCP](https://code.claude.com/docs/en/mcp) · [Channels](https://code.claude.com/docs/en/channels) · [Channels Reference](https://code.claude.com/docs/en/channels-reference)
- [CLI Reference](https://code.claude.com/docs/en/cli-reference) · [Commands](https://code.claude.com/docs/en/commands) · [Tools Reference](https://code.claude.com/docs/en/tools-reference)
- [Environment Variables](https://code.claude.com/docs/en/env-vars) · [Model Config](https://code.claude.com/docs/en/model-config) · [Fast Mode](https://code.claude.com/docs/en/fast-mode)
- [Keybindings](https://code.claude.com/docs/en/keybindings) · [Statusline](https://code.claude.com/docs/en/statusline) · [Output Styles](https://code.claude.com/docs/en/output-styles)
- [Voice Dictation](https://code.claude.com/docs/en/voice-dictation) · [Interactive Mode](https://code.claude.com/docs/en/interactive-mode) · [Checkpointing](https://code.claude.com/docs/en/checkpointing)
- [Terminal Config](https://code.claude.com/docs/en/terminal-config) · [Discover Plugins](https://code.claude.com/docs/en/discover-plugins)
- [Remote Control](https://code.claude.com/docs/en/remote-control) · [Agent Teams](https://code.claude.com/docs/en/agent-teams) · [Scheduled Tasks](https://code.claude.com/docs/en/scheduled-tasks)
- [Authentication](https://code.claude.com/docs/en/authentication) · [Security](https://code.claude.com/docs/en/security) · [Setup](https://code.claude.com/docs/en/setup)
- [Server-Managed Settings](https://code.claude.com/docs/en/server-managed-settings) · [Data Usage](https://code.claude.com/docs/en/data-usage) · [Zero Data Retention](https://code.claude.com/docs/en/zero-data-retention)
- [Monitoring & Usage](https://code.claude.com/docs/en/monitoring-usage) · [Costs](https://code.claude.com/docs/en/costs) · [Analytics](https://code.claude.com/docs/en/analytics)
- [Troubleshooting](https://code.claude.com/docs/en/troubleshooting) · [Changelog](https://code.claude.com/docs/en/changelog)

## How to Use This Skill

When the user requests ANY Claude Code configuration or customization:

1. **Identify the domain** — settings, permissions, hooks, skills, plugins, MCP, channels, CLI, model, UI, enterprise, or security
2. **Read the appropriate reference file** from `references/` for detailed specifications
3. **Generate the exact configuration** — JSON for settings/hooks, Markdown for skills/agents, shell commands for CLI
4. **Apply the change** — write to the correct file at the correct scope, or execute the command
5. **Verify** — confirm the change is valid and explain what it does

## Architecture: The Four Configuration Scopes

Claude Code uses a **4-tier settings hierarchy** where higher tiers override lower:

| Priority | Scope | File | Who Controls |
|----------|-------|------|-------------|
| 1 (highest) | **Managed** | `/etc/Claude Code/managed-settings.json`, macOS plist, Windows Registry, or `managed-settings.d/` | IT/Org admin |
| 2 | **User** | `~/.claude/settings.json` | Individual user |
| 3 | **Project** | `.claude/settings.json` | Team (checked into git) |
| 4 (lowest) | **Local** | `.claude/settings.local.json` | Individual (gitignored) |

Additional config files: `~/.claude.json` (global config — model, theme, editor mode), `~/.claude/keybindings.json`, `.claude/rules/*.md`, `.claude/agents/*.md`, `.claude/skills/*/SKILL.md`.

## Core Capability Domains

### 1. Permission Modes — Control How Claude Asks for Approval

Six modes cycled via `Shift+Tab` or set via CLI `--permission-mode`:

| Mode | Behavior | Use Case |
|------|----------|----------|
| `default` | Asks before file edits and commands | Normal interactive work |
| `acceptEdits` | Auto-approves file edits, asks for commands | Trusting code changes |
| `plan` | Read-only, no edits/commands allowed | Safe code analysis |
| `auto` | AI classifier decides allow/deny | Full autonomy with guardrails |
| `bypassPermissions` | Allows everything (requires `allowBypassPermissionsMode`) | Full trust scenarios |
| `dontAsk` | Allows everything except file creation/deletion (requires `allowDontAskMode`) | Automation |

**Auto Mode Classifier** — configure trusted environment context:
```json
{
  "autoMode": {
    "environment": [
      "Source control: github.com/myorg and all repos under it",
      "Trusted domains: *.internal.company.com"
    ],
    "allow": ["Safe patterns to always allow"],
    "soft_deny": ["Patterns to ask about rather than auto-deny"]
  }
}
```

### 2. Permission Rules — Fine-Grained Tool Access Control

Three levels: `allow`, `ask` (default), `deny`. Tool-specific patterns:

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(git *)",
      "Edit(/src/**/*.ts)",
      "Read(/docs/**)",
      "WebFetch(domain:api.example.com)",
      "mcp__github__*"
    ],
    "deny": [
      "Bash(curl *)",
      "Bash(rm -rf *)",
      "Read(.env)",
      "Read(.env.*)",
      "Read(./secrets/**)"
    ]
  }
}
```

**Managed-only settings** (require managed scope):
- `allowManagedPermissionRulesOnly` — only managed rules apply
- `disableBypassPermissionsMode` — disable bypass mode
- `allowManagedDomainsOnly` — sandbox only allows managed domains

### 3. Hooks — 25+ Lifecycle Event Handlers

Hooks execute shell commands, HTTP requests, LLM prompts, or agent verifiers at lifecycle events:

| Event | When | Key Use Cases |
|-------|------|--------------|
| `SessionStart` | Session begins/resumes | Setup env, install deps |
| `UserPromptSubmit` | Before Claude processes prompt | Input validation, transform |
| `PreToolUse` | Before tool executes | Block/modify tool calls |
| `PostToolUse` | After tool succeeds | Format, lint, audit |
| `PostToolUseFailure` | After tool fails | Error handling |
| `Stop` | Claude finishes responding | Post-response actions |
| `StopFailure` | Turn ends due to API error | Error notification |
| `Notification` | Notification fires | Custom alerts, sounds |
| `SubagentStart/Stop` | Subagent lifecycle | Agent monitoring |
| `TaskCreated/Completed` | Task list changes | Task tracking |
| `InstructionsLoaded` | CLAUDE.md/rules loaded | Instruction monitoring |
| `ConfigChange` | Config file changes | Audit, block changes |
| `CwdChanged` | Working directory changes | direnv, env setup |
| `FileChanged` | Watched file changes on disk | Auto-reload, rebuild |
| `WorktreeCreate/Remove` | Git worktree lifecycle | Custom worktree setup |
| `PreCompact/PostCompact` | Context compaction | Custom summarization |
| `Elicitation/Result` | MCP server input requests | Custom UI for MCP |
| `TeammateIdle` | Agent team member idle | Team management |
| `SessionEnd` | Session terminates | Cleanup |

**Hook types**: `command` (shell), `http` (POST to URL), `prompt` (LLM evaluation), `agent` (agentic verifier with tools)

Example — auto-format on every file edit:
```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "prettier --write \"$CLAUDE_FILE_PATH\""
          }
        ]
      }
    ]
  }
}
```

### 4. Skills — On-Demand Specialized Prompts

Skills are `SKILL.md` files in `.claude/skills/<name>/` with YAML frontmatter:

```yaml
---
name: my-skill
description: What this skill does and when to invoke it
disable-model-invocation: false  # true = user-only invocation
allowed-tools: Bash, Edit, Read  # restrict available tools
agent: sonnet                    # run as subagent with specific model
effort: high                     # model effort level
paths:                           # only load for matching files
  - "src/**/*.ts"
  - "*.config.js"
---
```

Supporting files go in `references/`, `scripts/`, `assets/` subdirectories.

### 5. Plugins — Bundled Extensions

Plugins bundle skills, agents, hooks, MCP servers, LSP servers, and output styles into distributable packages. Managed via `/plugin` command.

**Plugin manifest** (`.claude-plugin/plugin.json`):
```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "Plugin description",
  "commands": ["./commands/"],
  "agents": ["./agents/"],
  "skills": ["./skills/"],
  "hooks": "./hooks/hooks.json",
  "mcpServers": "./.mcp.json",
  "lspServers": "./.lsp.json",
  "userConfig": {
    "api_token": { "description": "API token", "sensitive": true }
  }
}
```

### 6. MCP — External Tool Integration

Model Context Protocol servers in `.mcp.json` or settings:
```json
{
  "mcpServers": {
    "my-server": {
      "command": "npx",
      "args": ["-y", "@my/mcp-server"],
      "env": { "API_KEY": "..." },
      "cwd": "/path"
    }
  }
}
```

Scopes: user (`~/.claude.json`), project (`.mcp.json`), managed settings.

### 7. Channels — External Message Injection

Push events (Telegram, Discord, iMessage, webhooks) into Claude sessions:
- Declare `claude/channel` capability in MCP server
- Emit `notifications/claude/channel` events
- Optional reply tools and permission relay
- Enable with `--channels` flag

### 8. Model Configuration

- **Switch models**: `/model` or `--model` flag
- **Aliases**: `sonnet` → claude-sonnet-4-6, `opus` → claude-opus-4-6, `haiku` → claude-haiku-4-5
- **Effort levels**: `/effort` — low, medium, high, max (controls thinking budget)
- **Fast mode**: `/fast` — 2.5x faster Opus 4.6 at $30/$150 per MTok
- **Extended thinking**: toggle with `Cmd+T` / `Meta+T`
- **Max output tokens**: `CLAUDE_CODE_MAX_OUTPUT_TOKENS` env var
- **1M context**: default for Opus 4.6 on Max/Team/Enterprise

### 9. Sandboxing — OS-Level Isolation

Filesystem + network isolation for Bash commands:
```json
{
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "allowWrite": ["~/.kube", "/tmp/build"],
      "denyWrite": ["~/.ssh"],
      "denyRead": ["~/secrets"],
      "allowRead": ["."]
    },
    "network": {
      "httpProxyPort": 8080
    }
  }
}
```

- macOS: Seatbelt | Linux/WSL2: bubblewrap
- Enable via `/sandbox` command
- Two modes: auto-allow (sandboxed commands auto-approved) or regular permissions

### 10. Statusline — Custom Status Bar

Shell script that receives JSON session data on stdin:
```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 2
  }
}
```

Available data: model info, context window %, cost, duration, git status, rate limits, session ID, vim mode, agent name, worktree info.

### 11. Keybindings — Custom Keyboard Shortcuts

File: `~/.claude/keybindings.json`
```json
{
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "ctrl+e": "chat:externalEditor",
        "meta+k": "voice:pushToTalk",
        "ctrl+u": null
      }
    }
  ]
}
```

16 contexts: Global, Chat, Autocomplete, Settings, Confirmation, Tabs, Help, Transcript, HistorySearch, Task, ThemePicker, Attachments, Footer, MessageSelector, DiffDialog, ModelPicker, Select, Plugin.

### 12. Output Styles — Custom System Prompts

Markdown files in `~/.claude/output-styles/` or `.claude/output-styles/`:
```yaml
---
name: My Custom Style
description: Description for /config picker
keep-coding-instructions: false
---
# Custom instructions that replace the default system prompt...
```

Built-in styles: Default, Explanatory, Learning.

### 13. Voice Dictation

Enable with `/voice`. Push-to-talk (hold Space). 20 languages supported. Rebind key in keybindings.json. Requires Claude.ai account + local microphone.

### 14. Memory System — CLAUDE.md

- `~/.claude/CLAUDE.md` — global instructions (every session)
- `.claude/CLAUDE.md` — project instructions (checked into git)
- `.claude/rules/*.md` — additional project rules
- Auto-memory: `~/.claude/projects/<hash>/memory/` — Claude auto-saves useful context
- `autoMemoryDirectory` setting for custom location

### 15. Environment Variables (50+)

Key variables:
- `ANTHROPIC_API_KEY` / `ANTHROPIC_AUTH_TOKEN` / `ANTHROPIC_BASE_URL`
- `CLAUDE_CODE_USE_BEDROCK=1` / `CLAUDE_CODE_USE_VERTEX=1` / `CLAUDE_CODE_USE_FOUNDRY=1`
- `CLAUDE_CODE_MAX_OUTPUT_TOKENS`, `MAX_THINKING_TOKENS`
- `CLAUDE_CODE_ENABLE_TELEMETRY=1`, `OTEL_METRICS_EXPORTER`, `OTEL_LOGS_EXPORTER`
- `DISABLE_TELEMETRY=1`, `DISABLE_ERROR_REPORTING=1`
- `CLAUDE_CODE_DISABLE_CRON`, `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`
- `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`
- `CLAUDE_STREAM_IDLE_TIMEOUT_MS` (default 90s)

### 16. CLI Flags

Key flags:
- `--model <model>` / `--permission-mode <mode>` / `--allowedTools <tools>`
- `--worktree` / `-w` — isolated git worktree
- `--bare` — minimal headless mode (skips hooks, LSP, plugins)
- `--agent <name>` — run specific agent
- `--channels` — enable channel server support
- `--print` / `-p` — non-interactive mode
- `--resume` / `--continue` — session management
- `--system-prompt <prompt>` / `--append-system-prompt <text>`
- `--name <name>` / `-n` — session naming
- `--console` — Anthropic Console auth
- `--dangerously-load-development-channels`

### 17. Scheduled Tasks, Loops & Routines

- `/loop <interval> <command>` — recurring prompts within an open session (ephemeral)
- Cron tools: `CronCreate`, `CronDelete`, `CronList` — persistent scheduled tasks that survive session restarts
- **Routines** — durable scheduled tasks configured via `claude.ai/code` web UI, run as cloud agents on schedule (no local session required)
- Desktop scheduled tasks — configured via the Desktop app's Schedule panel
- `CLAUDE_CODE_DISABLE_CRON=1` to disable the cron tools

### 18. Agent Teams (Experimental)

Multi-session coordination with shared task lists:
- Requires Claude Code v2.1.32 or later
- Enable: `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`
- Spawn teammates with `Agent` tool and `isolation: "worktree"`
- Communication via `SendMessage` / shared task lists
- ~7x token usage vs standard sessions
- For full orchestration patterns, see the companion `agent-teams` skill if present, or [code.claude.com/docs/en/agent-teams](https://code.claude.com/docs/en/agent-teams)

### 19. Remote Control

Bridge local sessions to claude.ai/code:
- `/remote-control` or `claude remote-control`
- Permissions still handled locally
- All execution stays on local machine

### 20. Enterprise Features

- **Server-managed settings**: Admin console at claude.ai → Admin Settings → Claude Code
- **Monitoring**: OpenTelemetry export (metrics + events) with 8 metrics and 5 event types
- **Analytics**: Dashboard at claude.ai/analytics/claude-code with GitHub integration
- **Zero Data Retention**: Available on Claude for Enterprise
- **Managed settings**: Deploy via MDM, macOS plist, Windows Registry, or `managed-settings.d/`

### 21. External Integrations & Automation Surfaces

Claude Code extends beyond the local session through these integration surfaces (all documented in the [overview](https://code.claude.com/docs/en/overview) under "Use Claude Code everywhere"):

| Surface | Purpose | Entry Point |
|---------|---------|-------------|
| **Remote Control** | Bridge local session to web UI / mobile | `/remote-control`, `claude remote-control` |
| **Channels** | Push messages from Telegram, Discord, iMessage, Slack, webhooks | `--channels` flag + channel-capable MCP server |
| **Web / iOS** | Run and review tasks from browser or mobile | `claude.ai/code` |
| **Routines** | Durable scheduled cloud tasks | Configure via `claude.ai/code` (complement to `/loop` and `CronCreate`) |
| **GitHub Actions** | Run Claude Code in CI for auto-fix, auto-review | `anthropic-ai/claude-code-action` workflow in `.github/workflows/` |
| **GitLab CI/CD** | GitLab pipeline integration | Invoke `claude -p` in `.gitlab-ci.yml` jobs |
| **Code Review** | Automated PR/MR reviews with inline comments | GitHub/GitLab action configured for review role |
| **Slack** | Drive sessions from Slack; post results back | Slack app + channel-capable MCP server |
| **Chrome** | Browser extension for web-based coding | Install from Chrome Web Store |
| **Agent SDK** | Embed Claude Code as a library | `@anthropic-ai/claude-agent-sdk` (TypeScript / Python) |

**Shared substrate:** every integration surface inherits the same `.claude/settings.json`, hooks, permissions, skills, and MCP ecosystem. A permission rule or `PostToolUse` hook defined once applies whether the session runs in a terminal, a GitHub Action, or a Slack bot. Treat integration surfaces as **transport layers** — the configuration brain is always the `.claude/` directory.

When the user asks to "run Claude in CI", "respond from Slack", "automate PR reviews", or "schedule a recurring cloud job", map the request to the matching surface and link to its doc page.

## Action Patterns

### To change a setting:
1. Determine the correct scope (user/project/local/managed)
2. Read the current file if it exists
3. Merge the new setting, preserving existing config
4. Write the updated JSON

### To create a hook:
1. Choose the lifecycle event from the 25+ available
2. Define matcher pattern (tool name regex)
3. Choose hook type: command, http, prompt, or agent
4. Add conditional `if` field for permission rule filtering if needed
5. Write to the appropriate settings.json scope

### To configure permissions:
1. Determine allow/ask/deny level
2. Use tool-specific patterns: `Bash(pattern)`, `Edit(glob)`, `Read(glob)`, `WebFetch(domain:...)`, `mcp__server__tool`
3. Write to the permissions object in settings.json

### To set up a custom experience:
Combine multiple domains — e.g., custom output style + hooks + keybindings + statusline + permission rules + CLAUDE.md memory = a fully personalized Claude Code environment.

## Reference Files

For detailed specifications, read these files in the `references/` directory:

- `settings-reference.md` — Complete settings schema, all available keys, scope rules
- `permissions-reference.md` — Permission modes, rules, auto-mode classifier, sandboxing
- `hooks-reference.md` — All 25+ lifecycle events, hook types, input/output schemas, patterns
- `skills-plugins-reference.md` — Skills, plugins, marketplaces, agents, output styles
- `cli-tools-reference.md` — CLI flags, 25+ built-in tools, slash commands, environment variables
- `customization-reference.md` — Statusline, keybindings, voice, terminal config, model config, fast mode
- `enterprise-reference.md` — Server-managed settings, monitoring/OTel, analytics, ZDR, security, authentication
- `channels-mcp-reference.md` — Channels, MCP servers, remote control, scheduled tasks, agent teams
