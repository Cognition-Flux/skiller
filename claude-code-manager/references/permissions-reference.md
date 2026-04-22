# Permissions Reference — Claude Code Manager

Sources: https://code.claude.com/docs/en/permissions · https://code.claude.com/docs/en/permission-modes · https://code.claude.com/docs/en/sandboxing

## Permission Modes

Six modes controlling how Claude asks for approval. Cycle with `Shift+Tab` or set via `--permission-mode <mode>`.

### Mode Details

| Mode | File Edits | Shell Commands | File Create/Delete | Use Case |
|------|-----------|---------------|-------------------|----------|
| `default` | Ask | Ask | Ask | Normal interactive work |
| `acceptEdits` | Auto-approve | Ask | Auto-approve | Trusting code changes |
| `plan` | Denied | Denied | Denied | Safe read-only analysis |
| `auto` | AI classifier decides | AI classifier decides | AI classifier decides | Full autonomy with guardrails |
| `bypassPermissions` | Auto-approve | Auto-approve | Auto-approve | Full trust (requires `allowBypassPermissionsMode: true`) |
| `dontAsk` | Auto-approve | Auto-approve | Ask | Automation (requires `allowDontAskMode: true`) |

### Enabling Restricted Modes

```json
// In settings.json (user or project scope)
{
  "allowBypassPermissionsMode": true,
  "allowDontAskMode": true
}
```

### Setting via CLI
```bash
claude --permission-mode auto
claude --permission-mode plan
claude --permission-mode bypassPermissions
```

## Permission Rules

Three levels in order of precedence: `deny` > `ask` > `allow`.

### Rule Format
```json
{
  "permissions": {
    "allow": ["<ToolPattern>", ...],
    "ask": ["<ToolPattern>", ...],
    "deny": ["<ToolPattern>", ...]
  }
}
```

### Tool-Specific Patterns

| Pattern | Matches | Example |
|---------|---------|---------|
| `Bash(pattern)` | Shell commands matching glob | `Bash(npm run *)`, `Bash(git *)` |
| `Edit(glob)` | File edits matching path glob | `Edit(/src/**/*.ts)` |
| `Read(glob)` | File reads matching path glob | `Read(/docs/**)`, `Read(.env)` |
| `Write(glob)` | File writes matching path glob | `Write(/tmp/**)` |
| `WebFetch(domain:host)` | Web fetches to specific domain | `WebFetch(domain:api.example.com)` |
| `mcp__server__tool` | MCP tool calls | `mcp__github__*` |
| `mcp__server__*` | All tools from an MCP server | `mcp__dangerous__*` |
| `Agent` | Subagent spawning | `Agent` |
| `TodoWrite` | Todo list updates | `TodoWrite` |
| `Glob` | File search | `Glob` |
| `Grep` | Content search | `Grep` |

### Glob Pattern Rules
- `*` matches anything except `/`
- `**` matches anything including `/`
- Paths are relative to project root unless absolute
- Negation not supported — use `deny` instead

### Complete Example
```json
{
  "permissions": {
    "allow": [
      "Bash(npm run *)",
      "Bash(npm test *)",
      "Bash(git status)",
      "Bash(git diff *)",
      "Bash(git log *)",
      "Bash(git add *)",
      "Bash(git commit *)",
      "Bash(uv run pytest *)",
      "Edit(/src/**/*.ts)",
      "Edit(/src/**/*.tsx)",
      "Read(**)",
      "Glob",
      "Grep",
      "WebFetch(domain:api.github.com)",
      "mcp__github__*"
    ],
    "deny": [
      "Bash(curl *)",
      "Bash(wget *)",
      "Bash(rm -rf *)",
      "Bash(sudo *)",
      "Bash(chmod *)",
      "Read(.env)",
      "Read(.env.*)",
      "Read(./secrets/**)",
      "Read(**/*.pem)",
      "Read(**/*.key)"
    ]
  }
}
```

## Auto Mode Classifier

When permission mode is `auto`, an AI classifier decides whether to allow or deny each tool call. Configure trusted context:

```json
{
  "autoMode": {
    "environment": [
      "Source control: github.com/myorg and all repos under it",
      "Trusted domains: *.internal.company.com",
      "CI/CD: GitHub Actions",
      "Package registry: npm.pkg.github.com"
    ],
    "allow": [
      "Running tests is always safe",
      "Reading any file in the project is safe",
      "Git operations that don't push are safe"
    ],
    "soft_deny": [
      "Network requests to unknown domains should ask",
      "Deleting files should ask for confirmation",
      "Git push should ask first"
    ]
  }
}
```

### How the Classifier Works
1. Receives tool call context + environment/allow/soft_deny hints
2. Classifies as: allow (proceed), ask (prompt user), or deny (block)
3. Falls back to `ask` when uncertain
4. `soft_deny` patterns trigger an ask instead of a hard deny

## Sandboxing — OS-Level Isolation

### Configuration
```json
{
  "sandbox": {
    "enabled": true,
    "filesystem": {
      "allowWrite": ["~/.kube", "/tmp/build", "./dist"],
      "denyWrite": ["~/.ssh", "~/.aws", "~/.gnupg"],
      "denyRead": ["~/secrets", "~/.ssh/id_*"],
      "allowRead": ["."]
    },
    "network": {
      "httpProxyPort": 8080
    }
  }
}
```

### Platform Implementation
| Platform | Technology | Notes |
|----------|-----------|-------|
| macOS | Seatbelt (sandbox-exec) | Native OS sandbox |
| Linux/WSL2 | bubblewrap (bwrap) | Requires bubblewrap installed |

### Sandbox Modes
1. **Auto-allow mode**: Sandboxed commands are auto-approved (safe within sandbox boundaries)
2. **Regular permissions**: Sandbox applies on top of normal permission checks

### Enable via Command
```bash
# In session:
/sandbox

# Via CLI:
claude --sandbox
```

### Filesystem Rules Precedence
1. `denyRead` / `denyWrite` — always block (highest priority)
2. `allowRead` / `allowWrite` — explicitly allow
3. Default: project directory is readable, nothing else writable

### Network Sandbox
- `httpProxyPort` routes all HTTP traffic through a filtering proxy
- Managed domains can be enforced via `allowManagedDomainsOnly`
- Non-HTTP traffic is blocked when sandbox is enabled

## Managed-Only Settings

These settings only work at the managed scope (IT/admin deployed):

| Setting | Effect |
|---------|--------|
| `permissions.allowManagedPermissionRulesOnly` | Only managed permission rules apply; user/project rules ignored |
| `permissions.disableBypassPermissionsMode` | Set to `"disable"` to prevent bypass mode |
| `permissions.allowManagedDomainsOnly` | Sandbox only allows domains specified in managed settings |

### Deploying Managed Settings
- **Linux**: `/etc/Claude Code/managed-settings.json` or `/etc/Claude Code/managed-settings.d/*.json`
- **macOS**: Property list at `~/Library/Managed Preferences/com.anthropic.claudecode.plist` or `/etc/Claude Code/managed-settings.json`
- **Windows**: Registry under `HKLM\Software\Policies\Anthropic\ClaudeCode` or `HKCU\...`
- **Admin Console**: claude.ai → Admin Settings → Claude Code → Managed settings

### Precedence
Managed settings always override all other scopes (user, project, local).
