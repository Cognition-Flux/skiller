# Agent Teams Configuration and Hooks

## Settings Configuration

### Enable Agent Teams

```json
// .claude/settings.json or ~/.claude/settings.json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

### Display Mode

```json
{
  "teammateMode": "auto"  // "auto" | "in-process" | "tmux"
}
```

| Mode | Behavior |
|------|----------|
| `auto` (default) | Split panes if already in tmux, in-process otherwise |
| `in-process` | All teammates in main terminal |
| `tmux` | Force split panes — auto-detects tmux vs iTerm2 |

Per-session override: `claude --teammate-mode in-process`

### Split Pane Setup

**tmux** (recommended for Linux):
```bash
sudo apt install tmux   # Debian/Ubuntu
brew install tmux        # macOS
```

> On a machine without tmux (e.g. one that uses Herdr as its terminal multiplexer), skip this step: use `"teammateMode": "in-process"` instead of installing tmux.

**iTerm2** (macOS — use `tmux -CC` for native integration):
1. Install `it2` CLI: https://github.com/mkusaka/it2
2. Enable Python API: iTerm2 → Settings → General → Magic → Enable Python API
3. Launch with: `tmux -CC` inside iTerm2

## Quality Gate Hooks

Hooks enforce rules when teammates finish work or tasks complete. Add to `.claude/settings.json`.

### TeammateIdle Hook

**When**: A teammate is about to go idle after finishing its turn.
**Use**: Enforce quality gates before a teammate stops working (lint, build artifacts, output files).
**Matchers**: Not supported — fires on every occurrence.

#### Input Schema (JSON on stdin)

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "TeammateIdle",
  "teammate_name": "researcher",
  "team_name": "my-project"
}
```

| Field | Type | Description |
|-------|------|-------------|
| `session_id` | string | Session identifier |
| `transcript_path` | string | Path to session transcript |
| `cwd` | string | Working directory |
| `permission_mode` | string | Current permission mode |
| `hook_event_name` | string | Always `"TeammateIdle"` |
| `teammate_name` | string | Name of the teammate about to go idle |
| `team_name` | string | Name of the team |

#### Decision Control

| Method | Effect |
|--------|--------|
| Exit code `0` | Allow teammate to go idle |
| Exit code `2` | Send stderr as feedback, **teammate continues working** |
| JSON `{"continue": false, "stopReason": "..."}` | **Stop the teammate entirely** (shown to user) |

#### Configuration

```json
{
  "hooks": {
    "TeammateIdle": [
      {
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/check-teammate-done.sh"
          }
        ]
      }
    ]
  }
}
```

#### Example: Require Build Artifact

```bash
#!/bin/bash
# .claude/hooks/check-teammate-done.sh

if [ ! -f "./dist/output.js" ]; then
  echo "Build artifact missing. Run the build before stopping." >&2
  exit 2
fi

exit 0
```

#### Example: Require Lint Pass

```bash
#!/bin/bash
# .claude/hooks/lint-before-idle.sh
INPUT=$(cat)
TEAMMATE=$(echo "$INPUT" | jq -r '.teammate_name')

if ! pnpm lint --quiet 2>/dev/null; then
  echo "Lint errors remain. $TEAMMATE must fix lint before going idle." >&2
  exit 2
fi

exit 0
```

#### Example: Force Stop After Max Time

```bash
#!/bin/bash
# .claude/hooks/time-limit.sh
# Stop teammates that have been running too long
INPUT=$(cat)
TEAMMATE=$(echo "$INPUT" | jq -r '.teammate_name')

# Check if a time marker exists (set at spawn)
MARKER="/tmp/teammate-start-${TEAMMATE}"
if [ -f "$MARKER" ]; then
  START=$(cat "$MARKER")
  NOW=$(date +%s)
  ELAPSED=$(( NOW - START ))
  if [ $ELAPSED -gt 1800 ]; then  # 30 minutes
    echo "{\"continue\": false, \"stopReason\": \"$TEAMMATE exceeded 30-minute time limit\"}"
    exit 0
  fi
fi

exit 0
```

### TaskCreated Hook

**When**: A task is being created (by the lead or a teammate claiming new work).
**Use**: Validate task scope, reject vague/duplicate tasks, enforce task naming.
**Matchers**: Not supported — fires on every occurrence.

#### Input Schema (JSON on stdin)

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "TaskCreated",
  "task_id": "task-001",
  "task_subject": "Audit auth module for vulnerabilities",
  "task_description": "Review src/auth/ for injection and token-handling issues",
  "teammate_name": "security-reviewer",
  "team_name": "my-project"
}
```

#### Decision Control

| Method | Effect |
|--------|--------|
| Exit code `0` | Allow task creation |
| Exit code `2` | **Block creation**, send stderr as feedback to the model |

#### Configuration

```json
{
  "hooks": {
    "TaskCreated": [
      {
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/validate-task-subject.sh"
          }
        ]
      }
    ]
  }
}
```

#### Example: Reject vague task subjects

```bash
#!/bin/bash
# .claude/hooks/validate-task-subject.sh
INPUT=$(cat)
TASK_SUBJECT=$(echo "$INPUT" | jq -r '.task_subject')

if [ ${#TASK_SUBJECT} -lt 10 ]; then
  echo "Task subject too short ('$TASK_SUBJECT'). Use a descriptive action phrase (e.g., 'Audit auth module for vulnerabilities')." >&2
  exit 2
fi

exit 0
```

### TaskCompleted Hook

**When**: A task is being marked as completed. Fires in TWO situations:
1. When any agent marks a task complete via the TaskUpdate tool
2. When an agent team teammate finishes its turn with in-progress tasks

**Use**: Enforce completion criteria (tests pass, output exists, code compiles).
**Matchers**: Not supported — fires on every occurrence.

#### Input Schema (JSON on stdin)

```json
{
  "session_id": "abc123",
  "transcript_path": "/Users/.../.claude/projects/.../00893aaf.jsonl",
  "cwd": "/Users/...",
  "permission_mode": "default",
  "hook_event_name": "TaskCompleted",
  "task_id": "task-001",
  "task_subject": "Implement user authentication",
  "task_description": "Add login and signup endpoints",
  "teammate_name": "implementer",
  "team_name": "my-project"
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `session_id` | string | Yes | Session identifier |
| `transcript_path` | string | Yes | Path to session transcript |
| `cwd` | string | Yes | Working directory |
| `permission_mode` | string | Yes | Current permission mode |
| `hook_event_name` | string | Yes | Always `"TaskCompleted"` |
| `task_id` | string | Yes | Identifier of the task being completed |
| `task_subject` | string | Yes | Title of the task |
| `task_description` | string | No | Detailed description (may be absent) |
| `teammate_name` | string | No | Name of the completing teammate (may be absent) |
| `team_name` | string | No | Name of the team (may be absent) |

#### Decision Control

| Method | Effect |
|--------|--------|
| Exit code `0` | Allow task to be marked complete |
| Exit code `2` | **Block completion**, send stderr as feedback to the model |
| JSON `{"continue": false, "stopReason": "..."}` | **Stop the teammate entirely** (shown to user) |

#### Configuration

```json
{
  "hooks": {
    "TaskCompleted": [
      {
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/validate-task.sh"
          }
        ]
      }
    ]
  }
}
```

#### Example: Require Tests Pass

```bash
#!/bin/bash
# .claude/hooks/validate-task.sh
INPUT=$(cat)
TASK_SUBJECT=$(echo "$INPUT" | jq -r '.task_subject')

# Run the test suite
if ! pnpm test --silent 2>&1; then
  echo "Tests not passing. Fix failing tests before completing: $TASK_SUBJECT" >&2
  exit 2
fi

exit 0
```

#### Example: Require Output File Exists

```bash
#!/bin/bash
# .claude/hooks/check-deliverable.sh
INPUT=$(cat)
TASK_ID=$(echo "$INPUT" | jq -r '.task_id')
TASK_SUBJECT=$(echo "$INPUT" | jq -r '.task_subject')

# Check for review tasks
if echo "$TASK_SUBJECT" | grep -qi "review"; then
  if [ ! -f "reports/${TASK_ID}-review.md" ]; then
    echo "Review task '$TASK_SUBJECT' has no report. Write reports/${TASK_ID}-review.md first." >&2
    exit 2
  fi
fi

exit 0
```

## Team Storage

| Resource | Location |
|----------|----------|
| Team config | `~/.claude/teams/{team-name}/config.json` |
| Task list | `~/.claude/tasks/{team-name}/` |

### Team Config Structure

```json
{
  "name": "team-name",
  "members": [
    {
      "name": "security-reviewer",
      "agentId": "agent_abc123",
      "agentType": "teammate"
    },
    {
      "name": "performance-reviewer",
      "agentId": "agent_def456",
      "agentType": "teammate"
    }
  ]
}
```

Teammates can read this file to discover other team members for direct messaging.

## Task States and Dependencies

```
pending ──→ in_progress ──→ completed
```

- Tasks can **depend on other tasks** — a pending task with unresolved dependencies cannot be claimed
- When a dependency completes, **blocked tasks automatically unblock**
- Task claiming uses **file locking** to prevent race conditions
- **Task status can lag**: teammates sometimes fail to mark tasks as completed, blocking dependents. If stuck, check if work is done and nudge via lead

## Messaging Mechanics

| Type | Target | Use |
|------|--------|-----|
| **message** | One specific teammate | Targeted instructions, follow-ups, coordination |
| **broadcast** | ALL teammates simultaneously | Findings that affect everyone. **Use sparingly** — tokens scale with team size |

- Messages are **delivered automatically** — lead doesn't need to poll
- **Idle notifications**: when a teammate finishes, it automatically notifies the lead
- All agents can see the **shared task list** and claim available work

## Permission Inheritance

- All teammates start with the **lead's permission settings**
- If lead uses `--dangerously-skip-permissions`, **all teammates do too**
- Individual teammate permissions can be changed **AFTER spawning**
- Per-teammate permissions at spawn time are **NOT supported**

**Tip**: Pre-approve common operations before spawning to reduce permission prompt friction:
```json
{
  "permissions": {
    "allow": [
      "Bash(pnpm test:*)",
      "Bash(pnpm lint:*)",
      "Bash(git diff:*)",
      "Bash(git status:*)"
    ]
  }
}
```

## Context Loading

Teammates load the **same project context** as a regular session:
- CLAUDE.md files (from working directory)
- MCP servers
- Skills (from `.claude/skills/`)
- Settings and rules

They do **NOT** inherit:
- The lead's conversation history
- The lead's in-memory state
- Tool results from the lead's session

The **spawn prompt** is the primary way to give teammates task-specific context. Make it detailed.
