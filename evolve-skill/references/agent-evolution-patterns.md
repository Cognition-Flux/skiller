# Agent Evolution Patterns

Patterns for evolving `.claude/agents/*.md` files.

## Agent Evolution Signals

### Performance Signals
| Signal | Diagnosis | Fix |
|--------|-----------|-----|
| Agent produces wrong output | Instructions too vague | Add specific rules or examples |
| Agent runs out of turns | Task too complex for maxTurns | Increase maxTurns or add focus constraints |
| Agent reads wrong files | File paths outdated | Update file references |
| Agent ignores a skill it has | Skill not mentioned in workflow | Add explicit "use X skill for Y" |

### Routing Signals
| Signal | Diagnosis | Fix |
|--------|-----------|-----|
| Wrong agent dispatched | Description overlap | Add negative triggers to both |
| Agent not dispatched when it should be | Description missing key terms | Add domain-specific trigger phrases |

### Coordination Signals
| Signal | Diagnosis | Fix |
|--------|-----------|-----|
| Agent duplicates work | No handoff protocol | Add "Report what changed" step |
| Agent breaks another agent's domain | Scope boundary unclear | Add "Do NOT modify" rules |
| Agent doesn't know what previous agent decided | No state threading | Add "Read previous agent's output" step |

## Evolution Patterns

### Pattern: Sharpen Agent Description
Same as skill under-triggering, but for agent routing.

### Pattern: Add Workflow Guardrails
When an agent produces inconsistent results, add explicit verification steps.

### Pattern: Skill Assignment Optimization
Add skills the agent needs but doesn't have, or remove skills that add noise.

### Pattern: Cross-Agent Handoff Protocol
When agents work in sequence, each should report what the next agent needs.

### Pattern: File Path Refresh
Agent instructions reference specific files that drift over time. Audit checklist:
- [ ] Every file path in instructions actually exists
- [ ] No references to deleted or renamed files
- [ ] New important files added since last evolution are included

## Co-Evolution Dependency Graph

When evolving one agent, check if dependent agents need updates.

**Shared skill changes propagate automatically** — if a shared skill is updated, all agents that load it benefit without individual updates.

## Agent Evolution Checklist

- [ ] Read the agent's current `.md` file completely
- [ ] Identify the specific signal (performance, routing, or coordination)
- [ ] Map the signal to a pattern from this file
- [ ] Check the co-evolution dependency graph
- [ ] Apply surgical edit (prefer extending over rewriting)
- [ ] If description changed, update CLAUDE.md agent table if one exists
- [ ] Log the evolution with `[AGENT]` prefix
