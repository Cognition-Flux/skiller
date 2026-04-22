# Settings Reference — Claude Code Manager

Sources: https://code.claude.com/docs/en/settings · https://code.claude.com/docs/en/claude-directory · https://code.claude.com/docs/en/memory

## Four-Tier Settings Hierarchy

Settings merge top-down — higher-priority scopes override lower ones:

| Priority | Scope | File Path | Who Controls | Git-tracked |
|----------|-------|-----------|-------------|-------------|
| 1 (highest) | **Managed** | `/etc/Claude Code/managed-settings.json`, macOS plist, Windows Registry, or `managed-settings.d/` | IT/Org admin | N/A |
| 2 | **User** | `~/.claude/settings.json` | Individual user | No |
| 3 | **Project** | `.claude/settings.json` | Team | Yes |
| 4 (lowest) | **Local** | `.claude/settings.local.json` | Individual | No (gitignored) |

### Merge Behavior
- Objects are deep-merged (nested keys combine across scopes)
- Arrays are concatenated (e.g., permission `allow` lists from all scopes combine)
- Scalar values use the highest-priority scope's value
- `null` values can be used to explicitly unset a key from a lower scope

## Global Config File

`~/.claude.json` stores global configuration (separate from settings.json):
- Model preferences
- Theme (light/dark)
- Editor mode (vim/emacs/normal)
- MCP server definitions (user-scope)
- Last used session info

## Complete Settings Keys

### Permissions
| Key | Type | Description | Example |
|-----|------|-------------|---------|
| `permissions.allow` | `string[]` | Tool patterns always allowed | `["Bash(npm run *)"]` |
| `permissions.ask` | `string[]` | Tool patterns that prompt (default) | `["Bash(*)"]` |
| `permissions.deny` | `string[]` | Tool patterns always denied | `["Bash(rm -rf *)"]` |
| `permissions.disableBypassPermissionsMode` | `"disable"` | Disable bypass mode (managed-only) | `"disable"` |
| `permissions.allowManagedPermissionRulesOnly` | `boolean` | Only managed rules apply (managed-only) | `true` |
| `permissions.allowManagedDomainsOnly` | `boolean` | Sandbox only allows managed domains (managed-only) | `true` |
| `allowDontAskMode` | `boolean` | Enable dontAsk permission mode | `true` |
| `allowBypassPermissionsMode` | `boolean` | Enable bypass permission mode | `true` |

### Auto Mode
| Key | Type | Description | Example |
|-----|------|-------------|---------|
| `autoMode.environment` | `string[]` | Trusted context for auto-mode classifier | `["Source control: github.com/myorg"]` |
| `autoMode.allow` | `string[]` | Patterns to always allow in auto mode | `["safe actions"]` |
| `autoMode.soft_deny` | `string[]` | Patterns to ask about (not auto-deny) | `["destructive patterns"]` |

### Hooks
| Key | Type | Description |
|-----|------|-------------|
| `hooks.SessionStart` | `HookGroup[]` | Hooks on session start |
| `hooks.UserPromptSubmit` | `HookGroup[]` | Hooks before processing prompt |
| `hooks.PreToolUse` | `HookGroup[]` | Hooks before tool execution |
| `hooks.PostToolUse` | `HookGroup[]` | Hooks after tool success |
| `hooks.PostToolUseFailure` | `HookGroup[]` | Hooks after tool failure |
| `hooks.Stop` | `HookGroup[]` | Hooks when Claude finishes |
| `hooks.StopFailure` | `HookGroup[]` | Hooks on API error |
| `hooks.Notification` | `HookGroup[]` | Hooks on notifications |
| `hooks.SubagentStart` | `HookGroup[]` | Hooks on subagent start |
| `hooks.SubagentStop` | `HookGroup[]` | Hooks on subagent stop |
| `hooks.TaskCreated` | `HookGroup[]` | Hooks on task creation |
| `hooks.TaskCompleted` | `HookGroup[]` | Hooks on task completion |
| `hooks.InstructionsLoaded` | `HookGroup[]` | Hooks when CLAUDE.md/rules load |
| `hooks.ConfigChange` | `HookGroup[]` | Hooks on config file changes |
| `hooks.CwdChanged` | `HookGroup[]` | Hooks when working directory changes |
| `hooks.FileChanged` | `HookGroup[]` | Hooks when watched files change |
| `hooks.WorktreeCreate` | `HookGroup[]` | Hooks on worktree creation |
| `hooks.WorktreeRemove` | `HookGroup[]` | Hooks on worktree removal |
| `hooks.PreCompact` | `HookGroup[]` | Hooks before context compaction |
| `hooks.PostCompact` | `HookGroup[]` | Hooks after context compaction |
| `hooks.Elicitation` | `HookGroup[]` | Hooks on MCP input requests |
| `hooks.ElicitationResult` | `HookGroup[]` | Hooks on MCP input results |
| `hooks.TeammateIdle` | `HookGroup[]` | Hooks when team member is idle |
| `hooks.SessionEnd` | `HookGroup[]` | Hooks on session termination |

### Sandbox
| Key | Type | Description |
|-----|------|-------------|
| `sandbox.enabled` | `boolean` | Enable OS-level sandboxing |
| `sandbox.filesystem.allowWrite` | `string[]` | Paths allowed for write |
| `sandbox.filesystem.denyWrite` | `string[]` | Paths denied for write |
| `sandbox.filesystem.allowRead` | `string[]` | Paths allowed for read |
| `sandbox.filesystem.denyRead` | `string[]` | Paths denied for read |
| `sandbox.network.httpProxyPort` | `number` | HTTP proxy port for network filtering |

### Model & Performance
| Key | Type | Description | Example |
|-----|------|-------------|---------|
| `model` | `string` | Default model | `"claude-opus-4-6"` |
| `smallModelOverride` | `string` | Model for background/small tasks | `"claude-haiku-4-5"` |
| `alwaysThinkingEnabled` | `boolean` | Enable extended thinking by default | `true` |
| `plansDirectory` | `string` | Where plan files are stored | `"~/.claude/plans"` |
| `contextCompression` | `boolean` | Enable automatic context compaction | `true` |

### UI & Display
| Key | Type | Description | Example |
|-----|------|-------------|---------|
| `statusLine` | `object` | Custom status bar config | `{"type":"command","command":"~/.claude/statusline.sh"}` |
| `theme` | `string` | Color theme | `"dark"` |
| `verbose` | `boolean` | Verbose output | `true` |
| `notifications.enabled` | `boolean` | Enable desktop notifications | `true` |

### Authentication & Providers
| Key | Type | Description | Example |
|-----|------|-------------|---------|
| `apiKeyHelper` | `string` | Script that outputs API key | `"./get-api-key.sh"` |
| `awsAuthRefresh` | `string` | Script to refresh AWS credentials | `"aws sso login --profile myprofile"` |
| `awsCredentialExport` | `string` | Script that outputs AWS credential JSON | `"/bin/generate_aws_grant.sh"` |
| `primaryProvider` | `string` | Preferred API provider | `"anthropic"` |
| `projects` | `object` | Per-project overrides | `{"model":"haiku"}` |

### MCP
| Key | Type | Description |
|-----|------|-------------|
| `mcpServers` | `object` | MCP server definitions |
| `mcpServers.<name>.command` | `string` | Server command |
| `mcpServers.<name>.args` | `string[]` | Command arguments |
| `mcpServers.<name>.env` | `object` | Environment variables |
| `mcpServers.<name>.cwd` | `string` | Working directory |

### Memory & Auto-Memory
| Key | Type | Description | Example |
|-----|------|-------------|---------|
| `autoMemoryDirectory` | `string` | Custom auto-memory location | `".claude/memory"` |

## Memory System (CLAUDE.md)

### File Locations
| File | Scope | Purpose |
|------|-------|---------|
| `~/.claude/CLAUDE.md` | Global | Instructions for every session |
| `.claude/CLAUDE.md` | Project | Project-specific instructions (git-tracked) |
| `.claude/rules/*.md` | Project | Additional project rules (git-tracked) |
| `~/.claude/projects/<hash>/memory/` | Auto | Claude auto-saves useful context |

### Auto-Memory
- Claude automatically saves useful context from conversations
- Stored in `~/.claude/projects/<project-hash>/memory/`
- Override location with `autoMemoryDirectory` setting
- Used by Claude to recall project-specific patterns and preferences

### CLAUDE.md Best Practices
- Keep instructions concise and actionable
- Use for coding conventions, architecture decisions, common commands
- Project CLAUDE.md should be checked into git for team sharing
- Rules in `.claude/rules/*.md` for topic-specific guidelines
- Global CLAUDE.md for personal preferences that apply everywhere

## The .claude/ Directory Structure

```
.claude/
├── CLAUDE.md              # Project instructions
├── settings.json          # Project settings (git-tracked)
├── settings.local.json    # Local settings (gitignored)
├── rules/                 # Additional project rules
│   └── *.md
├── agents/                # Custom agents
│   └── *.md
├── skills/                # Skills
│   └── <name>/
│       ├── SKILL.md
│       └── references/
├── output-styles/         # Custom output styles
│   └── *.md
└── .mcp.json              # MCP servers (project)

~/.claude/
├── CLAUDE.md              # Global instructions
├── settings.json          # User settings
├── keybindings.json       # Custom keybindings
├── output-styles/         # User output styles
│   └── *.md
├── projects/              # Auto-memory per project
│   └── <hash>/
│       └── memory/
└── plans/                 # Plan files
```
