# Customization Reference — Claude Code Manager

Sources: https://code.claude.com/docs/en/statusline · https://code.claude.com/docs/en/keybindings · https://code.claude.com/docs/en/voice-dictation · https://code.claude.com/docs/en/terminal-config · https://code.claude.com/docs/en/model-config · https://code.claude.com/docs/en/fast-mode · https://code.claude.com/docs/en/checkpointing · https://code.claude.com/docs/en/context-window

## Statusline — Custom Status Bar

A shell script that receives JSON session data on stdin, outputting formatted status text.

### Configuration
```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 2
  }
}
```

### Available JSON Data
The script receives a JSON object on stdin with these fields:

| Field | Type | Description |
|-------|------|-------------|
| `model` | `string` | Current model name |
| `modelAlias` | `string` | Model alias (sonnet/opus/haiku) |
| `contextWindowPercent` | `number` | Context window usage (0-100) |
| `contextWindowTokens` | `number` | Tokens used |
| `contextWindowMaxTokens` | `number` | Max tokens available |
| `costUsd` | `number` | Session cost in USD |
| `durationMs` | `number` | Session duration in ms |
| `gitBranch` | `string` | Current git branch |
| `gitDirty` | `boolean` | Uncommitted changes present |
| `rateLimited` | `boolean` | Currently rate limited |
| `rateLimitResetMs` | `number` | Rate limit reset time |
| `sessionId` | `string` | Session identifier |
| `vimMode` | `string` | Vim mode (normal/insert/visual) |
| `agentName` | `string` | Agent name (if running as agent) |
| `worktreePath` | `string` | Worktree path (if in worktree) |
| `permissionMode` | `string` | Current permission mode |
| `thinkingEnabled` | `boolean` | Extended thinking active |
| `fastMode` | `boolean` | Fast mode active |

### Example Statusline Script
```bash
#!/bin/bash
# ~/.claude/statusline.sh
read -r JSON
MODEL=$(echo "$JSON" | jq -r '.modelAlias // .model')
CTX=$(echo "$JSON" | jq -r '.contextWindowPercent')
COST=$(echo "$JSON" | jq -r '.costUsd')
BRANCH=$(echo "$JSON" | jq -r '.gitBranch // "no-branch"')
DIRTY=$(echo "$JSON" | jq -r 'if .gitDirty then "●" else "" end')
MODE=$(echo "$JSON" | jq -r '.permissionMode')
echo "[$MODEL] ctx:${CTX}% \$${COST} ${BRANCH}${DIRTY} (${MODE})"
```

## Keybindings — Custom Keyboard Shortcuts

### Configuration File
`~/.claude/keybindings.json`

### Format
```json
{
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "ctrl+e": "chat:externalEditor",
        "meta+k": "voice:pushToTalk",
        "ctrl+u": null,
        "ctrl+shift+p": "chat:commandPalette"
      }
    },
    {
      "context": "Global",
      "bindings": {
        "ctrl+q": "app:quit",
        "ctrl+n": "session:new"
      }
    }
  ]
}
```

### 16 Available Contexts

| Context | Description |
|---------|-------------|
| `Global` | Available everywhere |
| `Chat` | Main chat input |
| `Autocomplete` | Autocomplete dropdown |
| `Settings` | Settings panel |
| `Confirmation` | Confirmation dialogs |
| `Tabs` | Tab navigation |
| `Help` | Help panel |
| `Transcript` | Conversation transcript |
| `HistorySearch` | History search |
| `Task` | Task list |
| `ThemePicker` | Theme selection |
| `Attachments` | File attachments |
| `Footer` | Footer area |
| `MessageSelector` | Message selection |
| `DiffDialog` | Diff viewer |
| `ModelPicker` | Model selection |
| `Select` | Selection dialogs |
| `Plugin` | Plugin interactions |

### Key Syntax
- Modifiers: `ctrl`, `meta` (Alt on Linux/Windows, Option on macOS), `shift`
- Combine with `+`: `ctrl+shift+p`, `meta+k`
- Special keys: `escape`, `return`, `space`, `tab`, `backspace`, `delete`, `up`, `down`, `left`, `right`, `home`, `end`, `pageup`, `pagedown`
- Set to `null` to disable a default binding
- Chord sequences not natively supported (use single key combinations)

### Common Rebindings
```json
{
  "bindings": [
    {
      "context": "Chat",
      "bindings": {
        "ctrl+enter": "chat:submit",
        "meta+enter": "chat:newline",
        "ctrl+l": "chat:clear",
        "ctrl+e": "chat:externalEditor"
      }
    }
  ]
}
```

## Voice Dictation

### Setup
- Enable with `/voice` in session
- Requires Claude.ai account and local microphone
- Push-to-talk: hold Space (rebindable in keybindings.json)

### Configuration
```json
// In keybindings.json
{
  "bindings": [{
    "context": "Chat",
    "bindings": {
      "meta+k": "voice:pushToTalk"
    }
  }]
}
```

### Supported Languages (20)
English, Spanish, French, German, Italian, Portuguese, Dutch, Russian, Chinese (Simplified/Traditional), Japanese, Korean, Arabic, Hindi, Turkish, Polish, Swedish, Danish, Norwegian, Finnish

### Requirements
- Claude.ai account (for speech-to-text)
- Microphone access
- Supported terminal with audio input

## Terminal Configuration

### Recommended Terminals
- **macOS**: iTerm2, Warp, Alacritty, Terminal.app
- **Linux**: Alacritty, Kitty, GNOME Terminal, Konsole
- **Windows**: Windows Terminal, Alacritty

### Font Settings
- Monospace fonts recommended
- Nerd Fonts for icon support in statusline
- Recommended: JetBrains Mono, Fira Code, Cascadia Code

### Color Schemes
- Claude Code respects terminal's color scheme
- `/config` → Theme to set light/dark
- Works with 256-color and truecolor terminals

### Terminal Capabilities
- Minimum 80 columns width recommended
- Mouse support optional
- Clipboard integration via terminal
- Image display (iTerm2 inline images for diagram rendering)

## Model Configuration

### Model Aliases
| Alias | Model |
|-------|-------|
| `sonnet` | `claude-sonnet-4-6` |
| `opus` | `claude-opus-4-6` |
| `haiku` | `claude-haiku-4-5` |

### Switching Models
```bash
# CLI flag
claude --model opus

# In session
/model
# Then select from list

# Via settings
{ "model": "claude-opus-4-6" }

# Via environment
CLAUDE_CODE_MODEL=claude-opus-4-6
```

### Effort Levels
Control thinking budget:
| Level | Behavior |
|-------|----------|
| `low` | Minimal thinking, fast responses |
| `medium` | Balanced (default) |
| `high` | More thorough analysis |
| `max` | Maximum thinking budget |

```bash
# In session
/effort high

# Via settings
{ "effort": "high" }
```

### Extended Thinking
- Toggle: `Cmd+T` (macOS) / `Meta+T` (Linux/Windows)
- Control max tokens: `MAX_THINKING_TOKENS` env var
- Enable by default: `{ "alwaysThinkingEnabled": true }`

## Fast Mode

2.5x faster Opus 4.6 output at different pricing:
- **Standard**: $15/$75 per million tokens (input/output)
- **Fast**: $30/$150 per million tokens (input/output)

### Toggle
```bash
# In session
/fast

# Via settings
{ "fastMode": true }
```

### Notes
- Same model (Opus 4.6), just faster inference
- Higher cost per token
- Available on Max, Team, Enterprise plans
- Does NOT switch to a different model

## Checkpointing

Auto-tracking of all edits with ability to rewind.

### Features
- Every file edit creates a checkpoint
- Rewind to any previous state
- Summarize changes between checkpoints
- Works per-session

### Usage
- Checkpoints are automatic — no configuration needed
- Access via conversation history
- Claude can reference previous states when troubleshooting

## Context Window

### Default Sizes
| Plan | Context |
|------|---------|
| Pro | 200K tokens |
| Max/Team/Enterprise (Opus 4.6) | 1M tokens |

### Compaction
- Automatic when context approaches limit
- `/compact` to manually trigger
- Summarizes earlier conversation, preserving recent context
- `PreCompact`/`PostCompact` hooks for custom behavior
- `contextCompression` setting to enable/disable

### Strategies for Large Tasks
1. Use subagents (Agent tool) to offload research
2. Compact regularly on long sessions
3. Break work into focused sessions
4. Use `/compact` before switching topics
5. Reference files by path rather than reading entire contents
