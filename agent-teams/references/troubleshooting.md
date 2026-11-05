# Agent Teams Troubleshooting

Detailed diagnosis and fixes for agent team issues.

## Setup Issues

### Feature Not Enabled

**Symptom**: Claude doesn't recognize team commands or says teams aren't available.

**Fix**: Add to settings.json (project or global):
```json
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

Or export in shell before launching: `export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`

**Must restart Claude Code session after enabling.**

### Split Panes Not Working

**Symptom**: Requested split panes but teammates appear in-process.

| Cause | Fix |
|-------|-----|
| tmux not installed | `sudo apt install tmux` (Linux) or `brew install tmux` (macOS) |
| tmux not in PATH | `which tmux` — ensure it's accessible |
| iTerm2 Python API not enabled | iTerm2 → Settings → General → Magic → Enable Python API |
| it2 CLI not installed | Install from https://github.com/mkusaka/it2 |
| VS Code integrated terminal | Not supported — use external terminal |
| Windows Terminal / Ghostty | Not supported — use tmux in a regular terminal |

> Where tmux is absent on purpose (e.g. machines that use Herdr), in-process teammates are the expected behaviour: do not install tmux; set `"teammateMode": "in-process"`.

**Workaround**: Use in-process mode (`--teammate-mode in-process`).

## Teammate Behavior Issues

### Lead Implements Instead of Delegating

**Symptom**: The lead starts doing tasks itself instead of waiting for teammates.

**Fix**: Tell the lead explicitly:
```
Wait for your teammates to complete their tasks before proceeding.
Do not implement anything yourself — delegate everything.
```

### Teammates Do Nothing After Spawn

**Symptom**: Teammates are spawned but don't start working.

| Cause | Fix |
|-------|-----|
| Spawn prompt too vague | Include specific file paths, deliverables, and clear instructions |
| No tasks assigned | Tell lead to create and assign tasks |
| Teammates waiting for plan approval | Check if plan mode is enabled — approve or reject plans |

### Teammates Stop on Errors

**Symptom**: A teammate encounters an error and stops instead of recovering.

**Fix**:
1. Cycle to the teammate (`Shift+Down`)
2. Read their error output
3. Give them instructions to recover: "Try a different approach — instead of X, do Y"
4. Or spawn a replacement: "Spawn a new teammate to continue [role]'s work"

### Teammates Overwriting Each Other

**Symptom**: Two teammates edit the same file, causing lost work.

**Prevention**:
- Assign distinct file/directory ownership in the spawn prompt
- Use phrases like "Do NOT touch files in [path]"
- For shared files, have one teammate own it and others provide suggestions via messages

**Recovery**:
- Check git status for conflicts
- Have the lead coordinate who owns which files going forward

### Task Appears Stuck

**Symptom**: A task shows "in progress" but nothing is happening.

| Cause | Fix |
|-------|-----|
| Teammate forgot to mark complete | Check if work is actually done, tell lead to update status |
| Teammate hit an error | Cycle to teammate, check output, give recovery instructions |
| Task depends on another stuck task | Resolve the dependency first |
| Teammate ran out of context | Spawn replacement with fresh context |

### Too Many Permission Prompts

**Symptom**: Teammates constantly asking for permission, blocking progress.

**Fix**: Pre-approve common operations in `.claude/settings.local.json` before spawning:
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

Or if appropriate, tell the lead: "Run teammates with relaxed permissions."

## Communication Issues

### Messages Not Delivered

**Symptom**: Teammate messages don't reach the intended recipient.

- Messages are delivered automatically but may take a moment
- Check that the recipient teammate is still active (not shut down)
- In in-process mode, messages queue until the recipient's turn

### Broadcast Overload

**Symptom**: Frequent broadcasts consuming excessive tokens.

- Broadcasts go to ALL teammates — each one uses tokens to process
- Use targeted messages instead: "Tell the security reviewer to check X"
- Reserve broadcasts for findings that genuinely affect everyone

## Cleanup Issues

### Cleanup Fails — Active Teammates

**Symptom**: "Cannot clean up — active teammates still running."

**Fix**: Shut down all teammates first, then clean up:
```
Ask the [role] teammate to shut down.
[Repeat for each teammate]
Clean up the team.
```

### Orphaned tmux Sessions

**Symptom**: tmux sessions persist after team cleanup.

**Fix**:
```bash
tmux ls                          # List sessions
tmux kill-session -t <name>      # Kill specific session
tmux kill-server                 # Nuclear option: kill all tmux
```

### Inconsistent State After Teammate Cleanup

**Symptom**: Resources in weird state after a teammate ran cleanup (instead of lead).

**Fix**: Always have the LEAD run cleanup, not teammates. If state is inconsistent:
1. Check `~/.claude/teams/` and `~/.claude/tasks/` for leftover files
2. Remove the team directory manually if needed
3. Start a fresh session

## Session Issues

### Can't Resume With Teammates

**Known limitation**: `/resume` and `/rewind` do not restore in-process teammates.

**Workaround**: After resuming, tell the lead to spawn new teammates to continue the work. The shared task list persists, so new teammates can pick up where the old ones left off.

### One Team Per Session

**Known limitation**: A lead can only manage one team at a time.

**Workaround**: Clean up the current team before starting a new one. Or run multiple Claude Code sessions in separate terminals, each leading its own team.

## Token and Cost Issues

### Excessive Token Usage

Agent teams use significantly more tokens than single sessions. Each teammate is a separate Claude instance.

**Mitigation**:
- Use Sonnet (not Opus) for straightforward tasks
- Limit team size to 3-5 teammates
- Use subagents instead for simple, focused tasks
- Set clear deliverables so teammates finish faster
- Monitor and shut down teammates who have finished their work

### Diminishing Returns

**Symptom**: Adding more teammates doesn't speed things up.

- 3-5 teammates is the sweet spot for most tasks
- Beyond 5, coordination overhead often exceeds the parallelism benefit
- More teammates = more inter-agent communication = more tokens
- If tasks are interdependent, fewer teammates with clear sequencing is better
