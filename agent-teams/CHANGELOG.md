## 2026-11-05 — Note for machines without tmux

### Signals observed
- On a machine where Herdr replaced tmux, the skill's split-pane prerequisites told the reader to install tmux, which the machine's owner does not want.

### Changes made
- A short note beside each tmux install instruction (SKILL.md display modes, references/hooks-and-config.md split-pane setup, references/troubleshooting.md): without tmux, teammates run in-process; do not install it for split panes; set `"teammateMode": "in-process"`.

## 2026-04-21 — Auto-decide specialists elevation, doc-sync with code.claude.com, cross-project portability

### Signals observed
- User request: "if the user doesn't specify the specialist agents, Claude Code should decide what specialist should be created"; also asked to "fetch and read https://code.claude.com/docs/en/agent-teams" and ensure the skill is "agnostic and fully portable to other projects"
- The specialist-on-the-fly rule (added 2026-04-20) existed but was buried mid-Step 3 after the decision tree and teams-vs-subagents comparison — easy to miss when scanning
- Doc-sync gaps vs official docs:
  - `TaskCreated` hook (third quality-gate hook) was not covered anywhere
  - Task dependency mechanic (blocked tasks auto-unblock) and file-locking for task claims were not mentioned
  - Subagent-definition reuse as a teammate type was not documented — including the subtle gotcha that `skills`/`mcpServers` frontmatter fields are NOT applied to teammates
  - Claude Code v2.1.32+ version floor was not stated
  - Team config `members` array structure was not shown
  - "No project-level team config" (i.e. `.claude/teams/teams.json` is ignored) was not stated
- Portability pollution (project-specific fossils that break in other projects):
  - Step 0 asserted "This project already has it enabled"
  - Quick Reference had a "Project Conventions (BuildTurbo)" section with Opus/bypassPermissions as *hard requirements* rather than *examples*
  - Step 3 `feedback_on_the_fly_specialists.md` pointed to a memory file that only exists in this project
  - `Skill-Powered Teams` power pattern named `mem0`, `Qdrant`, `ai-sdk-skills` skills that are project-specific
  - Step 3 / Step 4 language locked model to `opus` "per project convention"

### Changes made
**Auto-decide specialists (user's primary ask):**
- **Step 3**: Added "Default Behavior: Claude Decides the Specialists" callout at the very top of Step 3 (before decision tree / teams vs subagents subsections) — states the skill's default contract in one paragraph: "unspecified team → auto-decomposed specialists"
- **Step 3**: Renamed "If the User Didn't Specify Agent Types — Craft Specialists On the Fly" to "How to Craft Specialists On the Fly" (now a procedural follow-up, not a conditional)

**Doc-sync with https://code.claude.com/docs/en/agent-teams:**
- **Step 0**: Added Claude Code v2.1.32+ version requirement
- **Step 3 (how-to list item 3)**: Added bullet about using project/user subagent definitions as teammate types — notes `tools` allowlist and `model` are honored, body is appended to system prompt; `skills`/`mcpServers` frontmatter fields are silently ignored for teammates
- **Step 5/Quality Gates**: Added `TaskCreated` hook row (third hook, fires when a task is being created; exit 2 blocks creation)
- **Step 8 Troubleshoot**: Added 2 rows — task-status-can-lag clarification, and subagent-definition `skills`/`mcpServers` gotcha
- **Quick Reference Storage**: Expanded with task-dependency + file-locking + members-array + no-project-level-config details
- **references/hooks-and-config.md**: Added full `TaskCreated` hook section — input schema, decision control, configuration, and an example script (validate task subject length)

**Cross-project portability:**
- **Step 0**: Replaced "This project already has it enabled" with generic enable instructions (project or user settings)
- **Step 2 Permissions paragraph**: Softened "All teammates MUST use `bypassPermissions`" (hard rule) to "For parallel work, teammates should use `bypassPermissions`; alternatively pre-approve operations. Follow your project's convention"
- **Step 3 Gather Requirements item 5**: Replaced "Opus for all teammates in this project" with "use the project's default model convention"
- **Step 3 (how-to list item 5)**: Removed hardcoded `(model: opus, mode: "bypassPermissions")` requirement; points to Project Conventions instead
- **Step 3 (why paragraph)**: Removed `feedback_on_the_fly_specialists.md` memory-file reference (project-specific artifact)
- **Step 4 Critical Rules 6-7**: Softened model and permissions rules into generic, project-customizable guidance
- **Quick Reference**: Renamed "Project Conventions (BuildTurbo)" → "Project Conventions (Customize for Your Project)"; each bullet now frames the convention as an example to fill in, except the universal rules (Scoping, Specialist-on-the-fly) which are explicitly marked universal
- **Power Patterns → Skill-Powered Teams**: Replaced the mem0/Qdrant/ai-sdk-skills concrete example with generic placeholder `[project-domain-skill]` / `[project-test-skill]` pattern. Added a caveat about `skills` frontmatter not being applied to teammates

### Size impact
- SKILL.md: 3608 → 3954 words (+346 words, ~21% of remaining budget; well under 5000-word cap)
- CHANGELOG.md: 131 → ~195 lines after this entry (above 150-line hygiene threshold — flagged for next cycle to archive oldest entries)
- references/hooks-and-config.md: +~60 lines (TaskCreated section); well-scoped reference growth

### Expected impact
- When the user says "spawn a team of agents" without naming types, the skill's default behavior is now visible at the top of Step 3 — the lead will not ask and will not fall back to generic runners
- Teammates using project/user subagent definitions will have the `skills`/`mcpServers` gotcha surfaced in Step 3 before it causes silent tool/MCP absence
- The `TaskCreated` hook is now available as a quality gate option (reject vague tasks, enforce naming, prevent duplicates)
- The skill can be dropped into a different Claude Code project without edits — all project-specific rules are either softened to examples or explicitly marked universal. Only historical CHANGELOG entries still name BuildTurbo (correctly preserved as history)
- Users in other projects can fill in their own Project Conventions without fighting hardcoded defaults

### Verification plan
- [ ] Trigger test: "spawn a team to investigate X" (no role names) → lead should decompose into specialists without asking
- [ ] Doc-parity test: grep SKILL.md + hooks-and-config.md for `TaskCreated`, `TaskCompleted`, `TeammateIdle` → all three present
- [ ] Portability test: `grep -i "BuildTurbo\|this project\|feedback_on_the_fly" SKILL.md references/` → 0 matches (historical CHANGELOG entries excluded)
- [ ] Size test: `wc -w SKILL.md` → under 5000 (currently 3954)
- [ ] Subagent-gotcha test: ask Claude "can teammates inherit skills from a subagent definition's frontmatter?" → should answer NO and cite the skill

---

## 2026-04-20 — Specialist-on-the-fly rule when subagent type is unspecified

### Signals observed
- User feedback during ENG-7353 session: "if i do not specify which kind of agent i want you should create the specialist agent on-the-flight"
- Pre-existing feedback memory `feedback_on_the_fly_specialists.md` already encodes this rule; the skill did not
- Lead was repeatedly defaulting to generic "general-purpose runner" prompts when the user said "team of agents" without naming a subagent type, producing shallow output

### Changes made
- **Step 3**: Added a new subsection "If the User Didn't Specify Agent Types — Craft Specialists On the Fly" at the top of Design the Team. Includes a 5-step decomposition procedure, `subagent_type` selection guidance (prefer known types, fall back to `general-purpose`), and an anti-pattern / correct-pattern pair.
- **Step 3 Gather Requirements**: Annotated the ask list with "never ask which subagent type to use; pick one per the rule above".
- **Step 4 Critical Rules**: Added rule #1 "Open with a specialist role" (re-numbered existing rules 1-6 → 2-7).
- **Quick Reference → Project Conventions**: Added fourth bullet "Specialist-on-the-fly" cross-referencing Step 3.

### Expected impact
- Lead crafts specialist roles inline instead of asking the user or falling back to generic framing.
- Teammate prompts consistently open with `You are a [specialist-role]. Scope: …`.
- Parity between SKILL.md and `feedback_on_the_fly_specialists.md` — the rule is now discoverable inside the skill itself.

---

## 2026-03-20 — Document bypassPermissions subagent limitation

### Signals observed
- During ENG-6721 session, subagents spawned via the Agent tool were denied Edit/Write/Bash operations despite `mode: "bypassPermissions"` being set on the parent
- The sandbox does not fully propagate bypass permissions to nested sub-agents within teams

### Changes made
- **Key Constraints**: Added limitation about `bypassPermissions` not fully propagating to subagents, with workaround (have lead/teammates write directly instead of delegating to sub-agents)

### Expected impact
- Teams that delegate file-modification work to sub-agents within teammates will know to restructure so the teammate itself performs the writes

---

## 2026-03-18 — Project convention alignment and proven patterns

### Signals observed
- MEMORY.md records two hard requirements: (1) `mode: "bypassPermissions"` on every Agent tool call, (2) all 12 agents hardcoded to `model: opus`
- MEMORY.md records "agent team scoping" feedback: each parallel agent must cover a different complementary scope, never repeat auth/setup across all agents
- Agent teams already enabled in `.claude/settings.json` — Step 0 was redundant for this project
- 4-agent UX audit and 3-agent E2E test execution are proven patterns from real usage (logged in previous CHANGELOG entries)
- e2e-test skill shows concrete bypassPermissions usage in team context

### Changes made
- **Step 0**: Noted that this project already has agent teams enabled; kept the general instructions as fallback
- **Step 2**: Added bypassPermissions requirement after token cost paragraph
- **Step 3**: Replaced generic model recommendation ("Sonnet for most work") with project convention ("Opus for all teammates"). Added "Scope Isolation (Critical)" subsection with good/bad scoping examples derived from MEMORY.md feedback
- **Step 4 Critical Rules**: Added rule 6 (bypass permissions) and updated rule 5 (Opus model). Strengthened rule 2 with anti-duplication language
- **Troubleshooting**: Updated permission prompts row to recommend bypassPermissions as primary fix
- **Quick Reference**: Added "Project Conventions (BuildTurbo)" subsection documenting the three hard requirements (opus model, bypassPermissions, scope isolation)
- **Power Patterns**: Added two proven patterns from real executions — "Parallel UX/UI Audit" (4-agent, 60 findings) and "Parallel E2E Test Execution" (3-agent with bypassPermissions)

### Expected impact
- Skill now matches actual project conventions instead of generic defaults
- New teammates will automatically get Opus model and bypassPermissions
- Scope isolation guidance prevents the most common team anti-pattern (duplicated work)
- Proven patterns provide copy-paste templates based on real successful executions

---

## 2026-03-13 — Batch evolution pass

### Changes made
- Added "work in parallel" trigger phrase to description
- Added token cost awareness paragraph in Step 2 decision tree
- Strengthened same-file editing warning with serialization advice
- Clarified `/resume` limitation applies to ALL display modes (not just in-process)
- Added 2 troubleshooting rows for common team issues

### Expected impact
- Better triggering on natural "work in parallel" phrasing
- Users aware of token cost multiplier before launching teams
- Clearer guidance on file conflict avoidance

---

## 2026-03-06 — Initial creation

### Signals observed
- User needs to spawn and orchestrate parallel teams of Claude Code agents
- Agent teams are experimental but powerful for parallel research, review, and implementation
- No existing skill covered team composition, spawn prompts, monitoring, and cleanup

### Changes made
- **SKILL.md**: 8-step workflow covering setup, assessment, team design, spawn prompts, launch, monitoring, cleanup, troubleshooting
- **references/team-patterns.md**: 7 complete team patterns (code review, debugging, cross-layer feature, research, exploration, migration, documentation) with copy-paste spawn prompts and anti-patterns
- **references/troubleshooting.md**: Comprehensive diagnosis for setup, behavior, communication, cleanup, session, and token issues
- **references/hooks-and-config.md**: Settings configuration, quality gate hooks (TeammateIdle, TaskCompleted), storage layout, task states, permission inheritance, context loading

### Expected impact
- Structured workflow for designing and launching effective agent teams
- Ready-to-use spawn prompts for common team patterns
- Quick diagnosis of team issues via troubleshooting reference

## 2026-03-06 — UX audit team execution learnings

### Signals observed
- Successfully ran 4-agent parallel UX audit on DoD Cyber Talent app (8 UI files)
- Used Explore-type subagents with distinct file ownership (onboarding-auditor, chat-auditor, auth-landing-auditor, design-system-auditor)
- Produced 60 raw findings, deduplicated to 34 unique issues across 4 severity levels
- Key success factor: each agent owned distinct files — zero file conflicts

### Changes made
- No SKILL.md changes needed — existing patterns cover this well
- Validated that "distinct file ownership" guidance in Step 3 is critical and correct

### Expected impact
- Confidence that UX/UI audit is a strong use case for parallel agent teams

---

## 2026-03-06 — Audit & evolution pass

### Signals observed
- Compared SKILL.md against official docs at code.claude.com/docs/en/agent-teams
- Identified 7 gaps between skill content and official documentation

### Changes made
- **SKILL.md**: Added "How Teams Start" section (user requests OR Claude proposes, always with confirmation)
- **SKILL.md**: Added "Messaging Strategy" section (targeted `message` vs `broadcast`, token cost awareness)
- **SKILL.md**: Added model specification rule to spawn prompt critical rules
- **SKILL.md**: Expanded shutdown detail (can be slow, teammate can approve/reject)
- **SKILL.md**: Added 5 "Power Patterns" (Plan-Approve-Implement Pipeline, Adversarial Research, Parallel Feature Sprint, Hooks-Enforced Quality, Skill-Powered Teams)
- **SKILL.md**: Updated Quality Gates table with both decision control methods (exit code 2 + JSON `{"continue": false}`)
- **references/hooks-and-config.md**: Complete rewrite with exact JSON input schemas from official hooks reference (TeammateIdle and TaskCompleted), 5 concrete example hook scripts, messaging mechanics, task dependency details, permission pre-approval tip, tmux/iTerm2 setup

### Expected impact
- Skill now matches official documentation with no known gaps
- Power patterns provide advanced recipes for real-world team orchestration
- Hooks reference has exact schemas enabling copy-paste hook scripts
