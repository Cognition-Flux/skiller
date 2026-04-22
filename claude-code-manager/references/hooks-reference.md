# Hooks Reference — Claude Code Manager

Sources: https://code.claude.com/docs/en/hooks-guide · https://code.claude.com/docs/en/hooks

## Overview

Hooks are lifecycle event handlers that execute shell commands, HTTP requests, LLM prompts, or agent verifiers at specific points in Claude Code's execution. Configured in `settings.json` under the `hooks` key.

## Hook Configuration Format

```json
{
  "hooks": {
    "<EventName>": [
      {
        "matcher": "regex_pattern",
        "if": "permission_rule",
        "hooks": [
          {
            "type": "command|http|prompt|agent",
            "command": "shell command",
            "url": "http://...",
            "prompt": "LLM prompt text",
            "timeout": 30000
          }
        ]
      }
    ]
  }
}
```

### HookGroup Fields
| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `matcher` | `string` | No | Regex matching tool name (for Pre/PostToolUse events) |
| `if` | `string` | No | Permission rule condition (e.g., `"allow"`, `"deny"`) |
| `hooks` | `Hook[]` | Yes | Array of hooks to execute |

### Hook Types

#### 1. Command Hook
```json
{
  "type": "command",
  "command": "prettier --write \"$CLAUDE_FILE_PATH\"",
  "timeout": 30000
}
```
Executes a shell command. Receives JSON on stdin with event context. Exit code 0 = success, non-zero = block/fail. stdout JSON can modify behavior.

#### 2. HTTP Hook
```json
{
  "type": "http",
  "url": "https://hooks.example.com/audit",
  "timeout": 5000
}
```
POSTs JSON event data to URL. Response body parsed as hook output.

#### 3. Prompt Hook
```json
{
  "type": "prompt",
  "prompt": "Review this edit for security vulnerabilities. If unsafe, respond with {\"decision\": \"block\", \"reason\": \"...\"}",
  "timeout": 60000
}
```
Sends context + prompt to an LLM for evaluation. Response parsed as hook output.

#### 4. Agent Hook
```json
{
  "type": "agent",
  "prompt": "Verify this code change follows our security guidelines",
  "timeout": 120000
}
```
Spawns an agentic verifier with tool access to investigate and decide.

## All Lifecycle Events

### SessionStart
- **When**: Session begins or resumes
- **Input**: `{ "session_id": "...", "cwd": "...", "resume": false }`
- **Use cases**: Setup environment, install dependencies, configure tools

### UserPromptSubmit
- **When**: Before Claude processes user's prompt
- **Input**: `{ "prompt": "user message text", "session_id": "..." }`
- **Output**: Can transform prompt (`{ "prompt": "modified text" }`) or block (`{ "decision": "block", "reason": "..." }`)
- **Use cases**: Input validation, prompt transformation, PII detection

### PreToolUse
- **When**: Before a tool executes
- **Input**: `{ "tool_name": "Edit", "tool_input": { "file_path": "...", ... }, "session_id": "..." }`
- **Matcher**: Regex against tool name (e.g., `"Edit|Write"`, `"Bash"`, `"mcp__.*"`)
- **Output**: `{ "decision": "allow|block|ask", "reason": "..." }` or modify input
- **Use cases**: Block dangerous operations, modify tool inputs, audit logging

### PostToolUse
- **When**: After a tool executes successfully
- **Input**: `{ "tool_name": "Edit", "tool_input": { ... }, "tool_output": "...", "session_id": "..." }`
- **Matcher**: Regex against tool name
- **Use cases**: Auto-format, lint, audit logging, notification

### PostToolUseFailure
- **When**: After a tool execution fails
- **Input**: `{ "tool_name": "Bash", "tool_input": { ... }, "error": "...", "session_id": "..." }`
- **Use cases**: Error handling, retry logic, alerts

### Stop
- **When**: Claude finishes responding (turn complete)
- **Input**: `{ "session_id": "...", "stop_reason": "end_turn|max_tokens|..." }`
- **Use cases**: Post-response actions, summary generation, cleanup

### StopFailure
- **When**: Turn ends due to API error
- **Input**: `{ "session_id": "...", "error": "..." }`
- **Use cases**: Error notification, recovery actions

### Notification
- **When**: A desktop notification fires
- **Input**: `{ "title": "...", "body": "...", "session_id": "..." }`
- **Use cases**: Custom alert sounds, Slack/Discord forwarding

### SubagentStart
- **When**: A subagent is spawned
- **Input**: `{ "agent_id": "...", "agent_name": "...", "prompt": "...", "session_id": "..." }`
- **Use cases**: Agent monitoring, resource tracking

### SubagentStop
- **When**: A subagent completes
- **Input**: `{ "agent_id": "...", "agent_name": "...", "result": "...", "session_id": "..." }`
- **Use cases**: Agent result logging, cleanup

### TaskCreated
- **When**: A task is added to the todo list
- **Input**: `{ "task": { "content": "...", "status": "pending" }, "session_id": "..." }`
- **Use cases**: Task tracking, external sync

### TaskCompleted
- **When**: A task is marked complete
- **Input**: `{ "task": { "content": "...", "status": "completed" }, "session_id": "..." }`
- **Use cases**: Progress tracking, notifications

### InstructionsLoaded
- **When**: CLAUDE.md or rules/*.md files are loaded
- **Input**: `{ "files": ["..."], "session_id": "..." }`
- **Use cases**: Instruction monitoring, audit

### ConfigChange
- **When**: A configuration file changes
- **Input**: `{ "file": "...", "changes": { ... }, "session_id": "..." }`
- **Output**: Can block changes (`{ "decision": "block", "reason": "..." }`)
- **Use cases**: Config audit, prevent unauthorized changes

### CwdChanged
- **When**: Working directory changes
- **Input**: `{ "old_cwd": "...", "new_cwd": "...", "session_id": "..." }`
- **Use cases**: direnv-like setup, environment reconfiguration

### FileChanged
- **When**: A watched file changes on disk (external to Claude)
- **Input**: `{ "file_path": "...", "change_type": "modified|created|deleted", "session_id": "..." }`
- **Use cases**: Auto-reload, rebuild triggers

### WorktreeCreate
- **When**: Git worktree is created
- **Input**: `{ "worktree_path": "...", "branch": "...", "session_id": "..." }`
- **Use cases**: Custom worktree setup, dependency installation

### WorktreeRemove
- **When**: Git worktree is removed
- **Input**: `{ "worktree_path": "...", "session_id": "..." }`
- **Use cases**: Cleanup

### PreCompact / PostCompact
- **When**: Before/after context window compaction
- **Input**: `{ "session_id": "...", "context_usage": 0.95 }`
- **Use cases**: Custom summarization, preserve key context

### Elicitation / ElicitationResult
- **When**: MCP server requests user input / receives result
- **Input**: `{ "server": "...", "schema": { ... }, "session_id": "..." }`
- **Use cases**: Custom UI for MCP server interactions

### TeammateIdle
- **When**: Agent team member becomes idle
- **Input**: `{ "agent_id": "...", "agent_name": "...", "session_id": "..." }`
- **Use cases**: Team management, task reassignment

### SessionEnd
- **When**: Session terminates
- **Input**: `{ "session_id": "...", "duration_ms": 12345 }`
- **Use cases**: Cleanup, logging, metrics

## Environment Variables Available to Hooks

| Variable | Description |
|----------|-------------|
| `$CLAUDE_SESSION_ID` | Current session ID |
| `$CLAUDE_FILE_PATH` | File path involved in the tool call |
| `$CLAUDE_CWD` | Current working directory |
| `$CLAUDE_TOOL_NAME` | Name of the tool being called |
| `$CLAUDE_MODEL` | Current model |

## Practical Examples

### Auto-format on every file edit
```json
{
  "hooks": {
    "PostToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "command",
        "command": "prettier --write \"$CLAUDE_FILE_PATH\""
      }]
    }]
  }
}
```

### Lint check before committing
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "echo '$TOOL_INPUT' | jq -r '.command' | grep -q 'git commit' && npm run lint || true"
      }]
    }]
  }
}
```

### Block dangerous commands
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Bash",
      "hooks": [{
        "type": "command",
        "command": "echo '$TOOL_INPUT' | jq -r '.command' | grep -qE '(rm -rf /|sudo|chmod 777)' && echo '{\"decision\":\"block\",\"reason\":\"Dangerous command blocked\"}' && exit 1 || true"
      }]
    }]
  }
}
```

### Notification sound on completion
```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": "afplay /System/Library/Sounds/Glass.aiff 2>/dev/null || paplay /usr/share/sounds/freedesktop/stereo/complete.oga 2>/dev/null || true"
      }]
    }]
  }
}
```

### Audit logging for all tool use
```json
{
  "hooks": {
    "PostToolUse": [{
      "hooks": [{
        "type": "http",
        "url": "https://audit.internal.company.com/claude-code/tool-use",
        "timeout": 5000
      }]
    }]
  }
}
```

### Security review with LLM prompt
```json
{
  "hooks": {
    "PreToolUse": [{
      "matcher": "Edit|Write",
      "hooks": [{
        "type": "prompt",
        "prompt": "Review this file change for security vulnerabilities (SQL injection, XSS, command injection, secrets exposure). If unsafe, respond with {\"decision\": \"block\", \"reason\": \"description of vulnerability\"}. If safe, respond with {\"decision\": \"allow\"}."
      }]
    }]
  }
}
```

### Git check on stop
```json
{
  "hooks": {
    "Stop": [{
      "hooks": [{
        "type": "command",
        "command": "cd \"$CLAUDE_CWD\" && git status --porcelain | grep -q . && echo 'Warning: uncommitted changes detected' || true"
      }]
    }]
  }
}
```

## Hook Execution

- Hooks in a group execute sequentially (in array order)
- If any hook in the chain returns a blocking decision, execution stops
- Timeout defaults vary by type (command: 30s, http: 10s, prompt: 60s, agent: 120s)
- Hook errors are logged but don't crash the session (fail-open by default)
- Managed hooks require security approval dialog on first run
