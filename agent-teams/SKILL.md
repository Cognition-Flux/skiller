---
name: agent-teams
description: Spawn, orchestrate, and manage teams of Claude Code agents working in parallel. Each teammate is a full independent Claude Code session with its own context window, able to use project skills and communicate with other teammates. Use when user says "make team of agents", "run teams of agents", "agent team", "spawn a team", "create a team", "parallel agents", "team of agents", "launch agents", "coordinate agents", "multi-agent", "research team", "review team", "investigate with agents", "split this across agents", "divide and conquer", "parallelize this", "have multiple agents work on this", "work in parallel", or wants multiple Claude Code sessions collaborating on a task.
---

# Agent Teams — Orchestrate Parallel Claude Code Sessions

Spawn and coordinate teams of Claude Code instances working in parallel. One session acts as lead, the rest are teammates with their own context windows, shared task lists, and direct messaging.

**Docs**: https://code.claude.com/docs/en/agent-teams

## Step 0: Ensure Agent Teams Are Enabled

Agent teams are **experimental and disabled by default**, and require **Claude Code v2.1.32 or later** (check with `claude --version`). Enable by adding to project or user settings:

```json
// .claude/settings.json (project) or ~/.claude/settings.json (user)
{
  "env": {
    "CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS": "1"
  }
}
```

Or set in shell: `export CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`

If the setting is missing, add it before proceeding. The user must restart their Claude Code session after enabling.

## Step 1: Determine the Action

| Action | Go to |
|--------|-------|
| Spawn a new team for a task | Step 2 |
| Design team composition for a complex task | Step 3 |
| Monitor and steer an active team | Step 6 |
| Troubleshoot team issues | Step 8 |

## Step 2: Assess Whether a Team Is Appropriate

### How Teams Start

Teams start in two ways:
1. **You request a team**: Describe the task and explicitly ask for an agent team
2. **Claude proposes a team**: If Claude determines your task benefits from parallel work, it may suggest a team. You confirm before it proceeds

Claude won't create a team without your approval.

### Decision Tree

Teams add coordination overhead and use significantly more tokens. Use a team when:

**Good fit (use a team):**
- Research/review: multiple angles explored simultaneously
- New modules/features: teammates each own separate files
- Debugging with competing hypotheses: test theories in parallel
- Cross-layer coordination: frontend + backend + tests in parallel
- Code review from multiple perspectives: security + performance + tests

**Bad fit (use a single session or subagents instead):**
- Sequential tasks with dependencies between each step
- Same-file edits (teammates will overwrite each other — if unavoidable, serialize: one teammate completes before the next starts on that file)
- Simple tasks that don't benefit from parallelism
- Tasks with many interdependencies

**Token cost awareness:** A 4-teammate team on a 30-minute task can use 3-5x the tokens of a single session. Each teammate is a separate Claude instance with its own context window. Use targeted `message` over `broadcast` to minimize cost.

**Permissions:** For parallel work, teammates should use `mode: "bypassPermissions"` to avoid blocking on permission prompts per teammate. Alternatively, pre-approve common operations in `.claude/settings.json` before spawning the team. Follow your project's convention (see Project Conventions in Quick Reference).

### Teams vs Subagents

| | Subagents | Agent Teams |
|---|---|---|
| **Context** | Own window; results return to caller | Own window; fully independent |
| **Communication** | Report back to main agent only | Teammates message each other directly |
| **Coordination** | Main agent manages all work | Shared task list with self-coordination |
| **Best for** | Focused tasks where only the result matters | Complex work requiring discussion and collaboration |
| **Token cost** | Lower | Higher (each teammate = separate Claude instance) |

## Step 3: Design the Team

### Default Behavior: Claude Decides the Specialists

**When the user does NOT name specific agent types** (says "spawn a team", "run a team of agents", "parallelize this" — without naming roles like "code-reviewer" or "Explore"), Claude Code autonomously designs each teammate as a **specialist crafted on the fly**. Do NOT ask the user which subagent type to use, and do NOT fall back to generic "runner" prompts. Infer the roles from the task and pick `subagent_type` pragmatically.

This is the default contract of this skill: unspecified team → auto-decomposed specialists.

### How to Craft Specialists On the Fly

Follow this decomposition procedure:

1. **Decompose the task into distinct, non-overlapping responsibilities** (e.g., implementation, tests, docs, verification, review).
2. **For each responsibility, invent a specialist role** with a descriptive name ("frontend-engineer", "test-engineer", "db-migration-engineer", "security-reviewer", "accessibility-auditor", etc.) — even if no matching `subagent_type` exists in the environment.
3. **Pick the subagent_type pragmatically:**
   - If a known type is a clear fit (`Explore`, `Plan`, `code-reviewer`, `statusline-setup`, `claude-code-guide`), use it.
   - If a project/user-defined subagent definition fits the role, reference it by name — its `tools` allowlist and `model` are honored, and its body is appended to the teammate's system prompt. **Note:** `skills` and `mcpServers` frontmatter fields in subagent definitions are NOT applied when used as a teammate; teammates load these from project/user settings.
   - Otherwise default to `subagent_type: general-purpose` — it has the full toolset and can be shaped by the prompt.
4. **Open the Agent prompt with the specialist framing**, not generic instructions:
   - `You are a frontend-engineer. Scope: …`
   - `You are a test-engineer. Scope: …`
   - `You are a db-migration-engineer. Scope: …`
5. **Include in every teammate prompt:** role, narrow scope (file paths / directories / layers), explicit "do not" boundaries, concrete deliverable shape, and any project-wide conventions (model, permission mode — see Project Conventions in Quick Reference).

**Why:** Generic prompts produce shallow work. Specialist framing drives high-fidelity, focused output per teammate.

**Anti-pattern:** "Spawn 4 general-purpose agents to work on this feature." → teammates do overlapping, shallow work.
**Correct:** "Spawn a frontend-engineer for `_components/`, a test-engineer for the `*.test.tsx` suite, a backend-engineer for the tRPC procedure, and a reviewer to verify type-check + tests after each commit."

### Gather Requirements

Ask the user (skip if obvious from context — and **never ask which subagent type to use**; pick one per the rule above):

1. **What's the overall goal?** (one sentence)
2. **How many perspectives/roles are needed?** (default: 3-5 teammates)
3. **What should each teammate focus on?** (distinct, non-overlapping domains)
4. **Should teammates require plan approval?** (for risky changes)
5. **Which model for teammates?** (use the project's default model convention — see Project Conventions in Quick Reference; teammates inherit the lead's model unless overridden)
6. **Which skills should teammates have access to?** (they load project skills automatically via CLAUDE.md)

### Scope Isolation (Critical)

Each teammate MUST own a complementary, non-overlapping scope. Never repeat setup work (auth, environment, shared config) across all agents — do it once in the lead or a dedicated setup agent, then share the result.

**Good scoping:**
- Agent A: backend routes + DB queries | Agent B: frontend components + hooks | Agent C: tests for both
- Agent A: security review of auth files | Agent B: performance review of data layer | Agent C: test coverage gaps

**Bad scoping (causes wasted work and conflicts):**
- All agents independently read the same config, trace the same dependencies, set up the same environment
- Two agents both reviewing "the whole codebase" for different concerns but reading the same files

### Team Size Guidelines

| Task Complexity | Teammates | Tasks per Teammate |
|----------------|-----------|-------------------|
| Focused review (2-3 angles) | 2-3 | 3-4 |
| Feature implementation | 3-4 | 5-6 |
| Large investigation | 4-5 | 5-6 |
| Full architecture review | 5-6 | 4-5 |

Start with 3-5 teammates. Three focused teammates often outperform five scattered ones.

### Role Templates

Pick from these or combine:

| Role | Focus | Best For |
|------|-------|----------|
| **Researcher** | Read code, trace dependencies, document findings | Understanding unfamiliar code |
| **Security Reviewer** | OWASP, secrets, auth flows, injection | Security-sensitive changes |
| **Performance Reviewer** | N+1 queries, memory leaks, bundle size | Performance-critical code |
| **Test Writer** | Coverage gaps, edge cases, integration tests | Ensuring test quality |
| **Implementer** | Write code for a specific module/feature | Parallel feature work |
| **Architect** | Design decisions, API contracts, data flow | System design |
| **Devil's Advocate** | Challenge assumptions, find edge cases | Decision validation |
| **Debugger** | Reproduce, isolate, fix specific bugs | Parallel hypothesis testing |

## Step 4: Craft the Spawn Prompt

The spawn prompt is the ONLY context teammates receive (they don't inherit the lead's conversation history). Make it specific.

### Prompt Template

```
Create an agent team to [overall goal]. Spawn [N] teammates:

- [Role 1]: [specific focus, files/directories to work on, what to produce]
- [Role 2]: [specific focus, files/directories to work on, what to produce]
- [Role 3]: [specific focus, files/directories to work on, what to produce]

[Optional: Use Sonnet/Opus for each teammate.]
[Optional: Require plan approval before making changes.]
[Optional: Have teammates talk to each other to [share findings / challenge theories / coordinate].]

Each teammate should [expected deliverable]. When all tasks are done, synthesize findings into [final output].
```

### Critical Rules for Spawn Prompts

1. **Open with a specialist role**: First line of the prompt should be `You are a [specialist-role]. Scope: …` — never a generic "you are an agent" opener. See Step 3 "If the User Didn't Specify Agent Types" for the full rule.
2. **Give enough context**: Teammates don't get the lead's conversation history. Include file paths, module names, and specific details.
3. **Assign distinct domains**: Each teammate should own different files/directories to avoid file conflict overwrites. Never have two agents doing the same research or reading the same files.
4. **Specify deliverables**: "Report findings" is vague. "Create a markdown summary with severity-rated issues" is actionable.
5. **Set coordination expectations**: Should teammates talk to each other? Challenge each other? Work independently?
6. **Set the model explicitly**: Pass `model: "opus" | "sonnet" | "haiku"` per your project's convention (see Project Conventions in Quick Reference). Teammates otherwise inherit the lead's model.
7. **Permission mode**: For parallel work, use `mode: "bypassPermissions"` to avoid blocking on permission prompts per teammate. If your project has stricter policies, pre-approve common operations in `.claude/settings.json` instead.

### Messaging Strategy

The lead coordinates using two communication modes:

- **message** (targeted): Send to ONE specific teammate. Use for instructions, follow-ups, redirects.
- **broadcast** (all): Send to ALL teammates simultaneously. Use **sparingly** — tokens scale with team size. Reserve for findings that genuinely affect everyone.

Messages are delivered automatically. The lead does NOT need to poll — idle notifications arrive when teammates finish.

## Step 5: Launch the Team

Tell Claude to create the team using the prompt from Step 4. Claude will:

1. Create the team with a shared task list
2. Spawn each teammate with their role-specific prompt
3. Assign initial tasks
4. Begin coordination

### Display Modes

| Mode | How | Best For |
|------|-----|----------|
| **In-process** (default) | All teammates in main terminal. `Shift+Down` to cycle. | Any terminal |
| **Split panes** | Each teammate gets its own pane. Requires tmux or iTerm2. | Visual monitoring |
| **Auto** (default) | Uses split panes if in tmux, in-process otherwise | Automatic |

> **Machines without tmux** (e.g. where Herdr is the terminal multiplexer): split panes are unavailable, so teammates run in-process (`"auto"` falls back to it). Don't install tmux just for split panes; set `"teammateMode": "in-process"`.

Configure in settings:
```json
{ "teammateMode": "in-process" }
```

Or per-session: `claude --teammate-mode in-process`

### After Launch

- **In-process**: Press `Shift+Down` to cycle through teammates. Press `Enter` to view a session, `Escape` to interrupt. Press `Ctrl+T` to toggle task list.
- **Split panes**: Click into any pane to interact directly.

## Step 6: Monitor and Steer

### Check Progress

The lead's terminal shows all teammates and their current tasks. You can:
- Message the lead to ask for a status update
- Cycle through teammates (`Shift+Down`) to see individual progress
- Toggle the shared task list (`Ctrl+T`)

### Steer Individual Teammates

Message any teammate directly to:
- Give additional instructions
- Redirect their approach
- Ask follow-up questions
- Provide missing context

### Common Steering Commands to the Lead

```
Wait for your teammates to complete their tasks before proceeding.
```

```
Ask the [role] teammate to also check [specific thing].
```

```
Have the teammates share their findings with each other before finalizing.
```

```
Spawn an additional teammate to [new task that emerged].
```

### Require Plan Approval

For risky work, require teammates to plan before implementing:

```
Spawn an architect teammate to refactor the auth module.
Require plan approval before they make any changes.
Only approve plans that include test coverage.
```

The teammate works in read-only plan mode until the lead approves. If rejected, the teammate revises and resubmits.

## Step 7: Finish and Clean Up

### Shut Down Teammates

```
Ask the [role] teammate to shut down.
```

The teammate gets a shutdown request and can approve (exiting gracefully) or reject with an explanation. **Shutdown can be slow** — the teammate finishes its current request or tool call before stopping.

### Clean Up the Team

After ALL teammates have shut down:

```
Clean up the team.
```

**Important**: Only the lead should run cleanup. Teammates should NOT run cleanup. Shut down all teammates before cleaning up.

### Orphaned tmux Sessions

If a tmux session persists after cleanup:
```bash
tmux ls
tmux kill-session -t <session-name>
```

## Step 8: Troubleshoot

| Problem | Cause | Fix |
|---------|-------|-----|
| Teammates not appearing | Feature not enabled | Add `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` to settings, restart session |
| Teammates invisible in terminal | In-process mode hides them | Press `Shift+Down` to cycle through |
| Split panes not working | tmux not installed | Install tmux or use in-process mode |
| Too many permission prompts | Permissions not bypassed | Use `mode: "bypassPermissions"` on all teammates (project convention). Alternatively pre-approve common operations in settings |
| Teammates stop on errors | Error not recovered | Message teammate directly with instructions, or spawn replacement |
| Lead implements instead of delegating | Lead took over | Tell lead: "Wait for teammates to finish before proceeding" |
| Task appears stuck | Teammate forgot to mark complete (task status can lag) | Check if work is done, update task manually or nudge via lead. Blocks any dependent tasks until resolved |
| Teammate's subagent definition skills missing | `skills`/`mcpServers` frontmatter in subagent definitions is NOT applied to teammates | Teammates load skills/MCP from project & user settings, not subagent frontmatter. Document this in the subagent's body or spawn prompt |
| Teammates editing same file | Domain overlap | Assign distinct file ownership per teammate |
| Session can't be resumed | Known limitation | `/resume` doesn't restore teammates in ANY display mode (in-process, split panes, or auto). Tell lead to spawn new ones |
| Teammates spawn but do nothing | Spawn prompt too vague | Include specific file paths, expected output, and clear deliverables |
| Teammates overwriting each other's files | Overlapping file ownership | Assign distinct file/directory boundaries per teammate — never share mutable files |
| Token costs unexpectedly high | Too many broadcasts | Use targeted `message` instead of `broadcast` — each broadcast costs tokens per teammate |

See [troubleshooting.md](references/troubleshooting.md) for detailed patterns.

---

## Quick Reference

### Architecture

| Component | Role |
|-----------|------|
| **Team lead** | Main session that creates team, spawns teammates, coordinates work |
| **Teammates** | Separate Claude Code instances working on assigned tasks |
| **Task list** | Shared work items teammates claim and complete (pending → in progress → completed) |
| **Mailbox** | Inter-agent messaging system |

### Storage

- Team config: `~/.claude/teams/{team-name}/config.json` (runtime state — do NOT edit by hand; Claude Code overwrites on next state update. Contains a `members` array with each teammate's name, agent ID, and agent type — teammates can read this to discover each other)
- Task list: `~/.claude/tasks/{team-name}/` — shared work items with `pending` / `in progress` / `completed` states. Tasks can declare dependencies on other tasks; blocked tasks auto-unblock when dependencies complete. Task claiming uses file locking to prevent race conditions
- **No project-level team config.** A file like `.claude/teams/teams.json` in your project is NOT recognized — team config lives only under `~/.claude/teams/`

### Key Constraints

- **One team per session** — clean up before starting a new team
- **No nested teams** — teammates cannot spawn their own teams
- **Lead is fixed** — can't promote a teammate or transfer leadership
- **Permissions at spawn** — all teammates start with lead's permission mode
- **No session resumption** — `/resume` and `/rewind` don't restore in-process teammates
- **CLAUDE.md works normally** — teammates read project CLAUDE.md and load skills automatically
- **`bypassPermissions` does not fully propagate to subagents** — even with `mode: "bypassPermissions"`, subagents spawned via the `Agent` tool may still be denied Edit, Write, and Bash operations by the sandbox. Workaround: have the lead or teammates perform file writes directly instead of delegating writes to sub-agents within a team

### Project Conventions (Customize for Your Project)

Record your project's standing team rules here so the lead applies them consistently. Examples of what to capture:

- **Model**: Default model for all teammates (e.g. `model: "opus"` for the whole team, or `"sonnet"` for most work with `"opus"` for the architect — record whichever is your project's norm).
- **Permissions**: Default permission mode for teammates (`"bypassPermissions"` is typical for parallel workflows; stricter projects pre-approve operations in settings instead).
- **Scoping**: Each teammate owns a distinct, non-overlapping scope — no duplicated research or setup work across agents. (This one is universal, not project-specific — keep it.)
- **Specialist-on-the-fly** (universal): If the user asks for a "team of agents" without specifying a subagent type, the lead autonomously designs each teammate as a specialist (role + scope + deliverable) and picks `subagent_type` pragmatically (`general-purpose` by default). Do NOT ask the user which type to use. See Step 3.

### Keyboard Shortcuts (In-Process Mode)

| Key | Action |
|-----|--------|
| `Shift+Down` | Cycle through teammates (wraps after last) |
| `Enter` | View teammate's session |
| `Escape` | Interrupt teammate's current turn |
| `Ctrl+T` | Toggle shared task list |

### Quality Gates (Hooks)

| Hook | When | Decision |
|------|------|----------|
| `TeammateIdle` | Teammate about to go idle | Exit `2` → feedback + keep working. JSON `{"continue": false, "stopReason": "..."}` → stop teammate entirely |
| `TaskCreated` | Task being created | Exit `2` → prevent creation + feedback |
| `TaskCompleted` | Task being marked complete | Exit `2` → block completion + feedback. JSON `{"continue": false, "stopReason": "..."}` → stop teammate entirely |

See [hooks-and-config.md](references/hooks-and-config.md) for exact JSON input schemas and example scripts.

## Power Patterns

### Pattern: Plan-Approve-Implement Pipeline

Combine plan approval with quality hooks for maximum safety on risky changes:

```
Create an agent team to refactor the database layer. Spawn 3 teammates:

- Architect: Design the new schema. Require plan approval. Only approve plans
  that don't drop any existing columns.
- Implementer: After architect's plan is approved, implement the migration.
  Require plan approval. Only approve plans that include rollback steps.
- Test Engineer: Write tests for both old and new schemas. Run them after
  each migration step. Report any failures immediately to the implementer.

Wait for all teammates to finish. Do NOT implement anything yourself.
```

Add a TaskCompleted hook that runs tests before any task can close:

```json
{
  "hooks": {
    "TaskCompleted": [{
      "hooks": [{ "type": "command", "command": ".claude/hooks/run-tests.sh" }]
    }]
  }
}
```

### Pattern: Adversarial Research

Force better decisions by making teammates argue against each other:

```
Create an agent team for a technical decision: [decision].
Spawn 4 teammates:

- Advocate A: Build the strongest possible case FOR [option A]. Research
  examples, estimate effort, identify wins.
- Advocate B: Build the strongest possible case FOR [option B]. Same analysis.
- Devil's Advocate: Actively try to BREAK both proposals. Find edge cases,
  scaling limits, maintenance nightmares, team expertise gaps.
- Synthesizer: Listen to all three, ask clarifying questions, produce a final
  recommendation with a comparison table.

Have them debate with each other. The devil's advocate should challenge
BOTH sides. The synthesizer should ask each side to address the devil's
advocate's concerns before finalizing.
```

### Pattern: Parallel Feature Sprint

Ship a multi-layer feature fast by parallelizing across the stack:

```
Create an agent team to implement [feature]. Spawn 4 teammates:

- Backend: Own apps/[app]/src/server/. Create tRPC procedures, DB queries,
  validation. Do NOT touch frontend files.
- Frontend: Own apps/[app]/src/app/. Create React components, hooks, forms.
  Use backend types but don't modify backend.
- Tests: Own **/*.test.ts. Write unit + integration tests for both layers.
  Run tests after each commit.
- Reviewer: After each teammate finishes a task, review their code for
  security, performance, and consistency. Report issues directly to the
  responsible teammate.

Break into 5-6 tasks per teammate. Wait for all to finish before synthesizing.
```

### Pattern: Hooks-Enforced Quality

Set up automatic quality gates that prevent sloppy completions:

```bash
# .claude/hooks/enforce-quality.sh
#!/bin/bash
INPUT=$(cat)
TASK_SUBJECT=$(echo "$INPUT" | jq -r '.task_subject')
TEAMMATE=$(echo "$INPUT" | jq -r '.teammate_name // "unknown"')

# 1. TypeScript must compile
if ! pnpm tsc --noEmit 2>/dev/null; then
  echo "TypeScript errors. $TEAMMATE must fix type errors before completing: $TASK_SUBJECT" >&2
  exit 2
fi

# 2. Tests must pass
if ! pnpm test --silent 2>/dev/null; then
  echo "Tests failing. $TEAMMATE must fix tests before completing: $TASK_SUBJECT" >&2
  exit 2
fi

# 3. Lint must pass
if ! pnpm lint --quiet 2>/dev/null; then
  echo "Lint errors. $TEAMMATE must fix lint before completing: $TASK_SUBJECT" >&2
  exit 2
fi

exit 0
```

### Pattern: Parallel UX/UI Audit (Proven)

Divide UI files across auditors with distinct file ownership. This pattern was validated on a 4-agent audit that produced 60 raw findings (34 unique) with zero file conflicts.

```
Create an agent team to audit the UI of [app]. Spawn 4 teammates:

- Onboarding Auditor: Own src/app/onboarding/**. Audit all onboarding
  step pages for accessibility, visual consistency, responsive behavior,
  and Figma design fidelity.
- Chat Auditor: Own src/app/chat/**. Audit chat interface, message
  rendering, loading states, and generative UI cards.
- Auth/Landing Auditor: Own src/app/(auth)/** and src/app/page.tsx.
  Audit login, signup, password reset flows for UX issues.
- Design System Auditor: Own src/components/** and globals.css. Audit
  shared components, theme variables, and CSS consistency.

Each should rate findings as Critical/High/Medium/Low and produce a
focused report. When all finish, deduplicate across reports.
```

### Pattern: Parallel E2E Test Execution (Proven)

Split test execution across agents with a dedicated monitor. All agents MUST use `mode: "bypassPermissions"`.

```
Create an agent team to run E2E tests. Spawn 3 teammates:

- Test Runner: Execute the Stagehand test suite. Capture results to
  /tmp/e2e-test-results.json with per-test status, duration, errors.
- Server Monitor: Watch /tmp/dev-server.log for crashes, unhandled
  rejections, and memory warnings during test execution. Report issues
  immediately to the Test Runner.
- Results Analyzer: After Test Runner finishes, parse results, identify
  flaky tests vs real failures, and produce an actionable summary.
```

### Pattern: Skill-Powered Teams

Teammates automatically load all project skills via CLAUDE.md. Use this to give teams specialized capabilities — each teammate's prompt can direct it to a specific skill for its domain:

```
Create an agent team to implement [feature X]. Spawn 3 teammates:

- Domain Engineer: Use the [project-domain-skill] skill to implement the core logic.
  Own src/[domain]/.
- API Engineer: Build the API endpoints exposing the feature. Own src/server/routers/[feature].ts.
- Integration Tester: Use the [project-test-skill] skill to create a test harness that
  verifies end-to-end behavior.

Each teammate has access to all project skills automatically.
```

**Caveat:** Skills are loaded from project/user settings at teammate startup — NOT from any `skills` frontmatter in a subagent definition (that field is silently ignored for teammates).
