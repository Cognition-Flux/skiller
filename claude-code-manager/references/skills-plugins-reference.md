# Skills, Plugins & Agents Reference — Claude Code Manager

Sources: https://code.claude.com/docs/en/skills · https://code.claude.com/docs/en/plugins · https://code.claude.com/docs/en/plugins-reference · https://code.claude.com/docs/en/plugin-marketplaces · https://code.claude.com/docs/en/discover-plugins · https://code.claude.com/docs/en/output-styles

## Skills

Skills are specialized prompts in `.claude/skills/<name>/SKILL.md` that activate based on context or user invocation.

### SKILL.md Structure

```yaml
---
name: my-skill
description: >
  What this skill does and when to invoke it.
  Include trigger phrases: "when user says X", "activate on Y"
disable-model-invocation: false   # true = slash-command only
allowed-tools: Bash, Edit, Read   # restrict available tools
agent: sonnet                     # run as subagent (sonnet/opus/haiku)
effort: high                      # model effort level (low/medium/high/max)
paths:                            # only load for matching file patterns
  - "src/**/*.ts"
  - "*.config.js"
hooks:                            # skill-specific hooks
  PostToolUse:
    - matcher: "Edit"
      hooks:
        - type: command
          command: "eslint --fix $CLAUDE_FILE_PATH"
context:                          # additional context files to load
  - "./docs/api-spec.md"
  - "./ARCHITECTURE.md"
---

# Skill Instructions

Your detailed instructions go here in Markdown format.
Claude follows these instructions when the skill is activated.
```

### Frontmatter Fields

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | `string` | directory name | Skill identifier |
| `description` | `string` | **required** | What the skill does + trigger phrases |
| `disable-model-invocation` | `boolean` | `false` | If true, only activatable via `/skill-name` |
| `allowed-tools` | `string` | all tools | Comma-separated list of allowed tools |
| `agent` | `string` | none | Run as subagent with specified model |
| `effort` | `string` | default | Model effort level |
| `paths` | `string[]` | all files | Only activate for matching file patterns |
| `hooks` | `object` | none | Skill-specific hooks (same format as settings) |
| `context` | `string[]` | none | Additional files to load into context |

### Directory Structure
```
.claude/skills/my-skill/
├── SKILL.md           # Main skill file (required)
├── references/        # Supporting reference docs
│   └── *.md
├── scripts/           # Supporting scripts
│   └── *.sh
└── assets/            # Supporting assets
    └── *
```

### Skill Discovery
- Claude automatically discovers skills in `.claude/skills/*/SKILL.md`
- Model reads the `description` field to decide when to invoke
- User can force invocation with `/skill-name` slash command
- `disable-model-invocation: true` prevents auto-invocation

### Skill Invocation
- **Model-invoked**: Claude reads descriptions and decides which skill applies
- **User-invoked**: `/skill-name` or `/skill-name args`
- **Both**: Default behavior (model + user can invoke)

## Plugins

Plugins bundle skills, agents, hooks, MCP servers, LSP servers, and output styles into distributable packages.

### Plugin Manifest

Located at `.claude-plugin/plugin.json`:
```json
{
  "name": "my-plugin",
  "version": "1.0.0",
  "description": "What this plugin provides",
  "author": "Author Name",
  "license": "MIT",
  "commands": ["./commands/"],
  "agents": ["./agents/"],
  "skills": ["./skills/"],
  "hooks": "./hooks/hooks.json",
  "mcpServers": "./.mcp.json",
  "lspServers": "./.lsp.json",
  "outputStyles": ["./output-styles/"],
  "userConfig": {
    "api_token": {
      "description": "API token for service",
      "sensitive": true,
      "required": true
    },
    "base_url": {
      "description": "API base URL",
      "default": "https://api.example.com"
    }
  }
}
```

### Plugin Manifest Fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | `string` | Plugin identifier |
| `version` | `string` | Semver version |
| `description` | `string` | What the plugin does |
| `author` | `string` | Author name |
| `license` | `string` | License identifier |
| `commands` | `string[]` | Paths to command directories |
| `agents` | `string[]` | Paths to agent directories |
| `skills` | `string[]` | Paths to skill directories |
| `hooks` | `string` | Path to hooks JSON file |
| `mcpServers` | `string` | Path to .mcp.json |
| `lspServers` | `string` | Path to .lsp.json |
| `outputStyles` | `string[]` | Paths to output style directories |
| `userConfig` | `object` | User-configurable settings |

### Plugin Installation

```bash
# Install from marketplace
/plugin install @org/plugin-name

# Install from git URL
/plugin install https://github.com/org/plugin.git

# Install from local path
/plugin install ./path/to/plugin

# List installed plugins
/plugin list

# Remove plugin
/plugin remove plugin-name

# Update plugin
/plugin update plugin-name
```

### Plugin Marketplaces

Marketplaces host and distribute plugins. Registry format:
```json
{
  "name": "My Marketplace",
  "url": "https://marketplace.example.com",
  "plugins": [
    {
      "name": "@org/plugin-name",
      "version": "1.0.0",
      "description": "...",
      "repository": "https://github.com/org/plugin",
      "downloads": 1234
    }
  ]
}
```

Configure marketplace sources:
```json
// In settings.json
{
  "pluginMarketplaces": [
    "https://marketplace.example.com/registry.json"
  ]
}
```

### Discover Plugins
- Browse via `/plugin discover` or `/plugin search <query>`
- Official marketplace at marketplace.claude.ai (if available)
- Community registries

## Agents

Custom agents live in `.claude/agents/*.md` with YAML frontmatter:

```yaml
---
name: code-reviewer
description: Reviews code for quality, security, and best practices
model: sonnet
allowed-tools: Read, Glob, Grep
effort: high
---

# Code Reviewer Agent

You are a code review specialist. When reviewing code:
1. Check for security vulnerabilities
2. Verify error handling
3. Review naming conventions
...
```

### Agent Fields
| Field | Type | Description |
|-------|------|-------------|
| `name` | `string` | Agent identifier |
| `description` | `string` | What the agent does |
| `model` | `string` | Model to use (sonnet/opus/haiku) |
| `allowed-tools` | `string` | Available tools |
| `effort` | `string` | Effort level |

### Using Custom Agents
```bash
# Via CLI flag
claude --agent code-reviewer

# Via Agent tool in sessions
Agent(agent: "code-reviewer", prompt: "Review the changes in src/")
```

## Output Styles

Custom system prompt overrides in markdown format.

### Location
- User: `~/.claude/output-styles/*.md`
- Project: `.claude/output-styles/*.md`

### Format
```yaml
---
name: My Custom Style
description: Description shown in /config picker
keep-coding-instructions: false
---

# Your Custom System Prompt

Instructions that replace (or augment, if keep-coding-instructions: true)
the default Claude Code system prompt.
```

### Fields
| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `name` | `string` | filename | Display name |
| `description` | `string` | none | Description in picker |
| `keep-coding-instructions` | `boolean` | `false` | If true, appends to default prompt instead of replacing |

### Built-in Styles
- **Default**: Standard Claude Code behavior
- **Explanatory**: More detailed explanations of changes
- **Learning**: Educational mode with teaching-oriented responses

### Selecting a Style
```bash
# In session
/config → Output style

# Via settings
{ "outputStyle": "My Custom Style" }
```

## LSP Servers

Language Server Protocol servers for enhanced IDE-like features:

### Configuration (`.lsp.json`)
```json
{
  "lspServers": {
    "typescript": {
      "command": "typescript-language-server",
      "args": ["--stdio"],
      "languages": ["typescript", "javascript"]
    },
    "python": {
      "command": "pyright-langserver",
      "args": ["--stdio"],
      "languages": ["python"]
    }
  }
}
```

LSP servers provide:
- Diagnostics (errors/warnings)
- Go-to-definition
- Type information
- Completions
- Used by Claude for better code understanding
