---
name: evolve-skill
description: Recursive self-evolution engine for skills, agents, and memory. Evolves any component of the Claude Code system — skills (.claude/skills/), agents (.claude/agents/), and persistent memory (MEMORY.md) — through feedback loops, reflective critique, and cross-component co-evolution. Use when user says "improve a skill", "evolve skill", "evolve agent", "skill isn't working well", "refine skill", "iterate on skill", "skill review", "update skill based on feedback", "evolve with all you learned", "enhance the skill", "evolve your evolve skill", "self-evolution", "self-improvement", "improve agents", "recursive improvement", or "evolve the system".
---

# Evolve Skills, Agents, and Memory

Recursive self-evolution engine for the Claude Code system. Skills, agents, and memory are living artifacts — this skill refines them through feedback loops, reflective critique, and cross-component co-evolution.

The core loop: **what should happen** -> **what actually happened** -> **smallest fix that closes the gap** -> **repeat**.

For the design principles behind this process, see [self-evolution-framework.md](references/self-evolution-framework.md).

## Important

- NEVER delete a working skill/agent and recreate it. Always evolve in place.
- One improvement cycle at a time. Small, targeted additions beat large rewrites.
- Log every evolution in CHANGELOG.md so the skill's history is traceable.
- Track SKILL.md word count — stay under 5,000 words. Move detail to `references/`.
- Multiple evolutions per session are fine — each should be a small, validated change.
- **Evolution scope:** This skill evolves three artifact types — skills, agents, and memory. The same surgical discipline applies to all three.
- **Cross-project portability:** Named skills below (`agent-teams`, `claude-code-manager`, `scrapper`, `/create-skill`) are examples from one ecosystem. Substitute your project's equivalents, or fall back to base Claude Code tools (Agent tool for teams, direct `.claude/settings.json` edits for config, `WebFetch`/`WebSearch` for simple doc checks).

## Evolution Complexity Triage

Before starting, classify the user's prompt to scale the process. Not every evolution needs every step.

| Complexity | User Prompt Signals | Strategy | Steps to Run |
|------------|-------------------|----------|--------------|
| **Micro** | Names a specific fix: "add this trigger phrase", "fix this typo", "rename X" | Apply directly, log, done | 5 → 6 |
| **Targeted** | Clear scope, 1-3 changes: "improve error handling", "update the examples" | Standard audit-and-fix | 1 → 2 → 3 → 4 → 5 → 6 → 7 |
| **Exploratory** | Open-ended: "improve this skill", "evolve with all you learned", session-based | Full flow with git history mining | 1 (+1b) → 2 → 3 → 4 → 5 → 6 → 6b → 7 → 8 |
| **Deep recursive** | Systemic: "this skill isn't working", multiple failures, audit <25/50 | Multi-pass recursive cycles with convergence | 1 (+1b) → 2 → 3 → 4 → 5 → 6 → 6b (loop) → 7 → 8 |

**How to classify:**
- User names the exact change → **Micro**
- User describes a specific area → **Targeted**
- User says "evolve", "improve", "all you learned", or prompt is open-ended → **Exploratory**
- User reports systemic failures, or audit score is below 25/50 → **Deep recursive**

For **Exploratory** and **Deep recursive**, always run Step 1b (git history mining) and Step 6b (recursive cycling).

## Parallel Batch Mode

When this skill is invoked by multiple agents in parallel (e.g., 20+ subagents each evolving a different skill simultaneously), special rules apply to prevent merge conflicts and lost writes:

1. **Own-directory-only writes.** Each evolver MUST only write to files inside its target skill directory (`SKILL.md`, `CHANGELOG.md`, `references/*`). Do NOT edit MEMORY.md, CLAUDE.md, other skills, or agent files.
2. **Skip interactive questions.** You are a subagent — there is no human to ask. The invoking context IS the feedback. Use the "Evolve with all you learned" shortcut (Step 2) unconditionally.
3. **Defer co-evolution.** Do NOT run Step 9 (co-evolution sweep). Instead, note cross-cutting recommendations as a `## Deferred Co-Evolution` section in CHANGELOG.md so the orchestrator can batch them later.
4. **No audit table output.** Skip the scored table in Step 3 — the orchestrator doesn't read it. Focus on diagnosis and action.
5. **Self-contained commits.** Each parallel evolver produces changes in exactly one skill directory. The orchestrator handles cross-cutting concerns after all evolvers complete.

**How to detect parallel mode:** You are in parallel mode if (a) you are a subagent (invoked via Agent tool), AND (b) the task specifies a single skill target. When in doubt, assume parallel mode if you are a subagent. Also applies when the main session lists multiple skills to evolve in one message — batch evolution from the main thread follows the same own-directory-only rules.

## Team-Orchestrated Parallel Evolution

When evolving **3+ skills simultaneously**, spawn an evolver team (via an `agent-teams` skill if available, or the built-in Agent tool directly). Each teammate is a full Claude Code session that owns one skill's evolution. This is faster and more thorough than sequential evolution.

### When to Use a Team vs Sequential

| Scenario | Approach |
|----------|----------|
| 1-2 skills to evolve | Sequential — team overhead not worth it |
| 3-5 skills, independent scopes | **Agent team** — each teammate owns one skill |
| 6+ skills (ecosystem sweep) | **Agent team** with 5 teammates, batched in rounds |
| Skills with interdependencies | Sequential or team with explicit messaging between teammates |
| Single skill, deep recursive | Sequential — recursive cycles don't parallelize well |

### Spawn Template

Use this to spawn an evolver team. Each teammate follows Parallel Batch Mode rules automatically.

```
Create an agent team to evolve [N] skills in parallel. Spawn [N] teammates:

- Evolver-[skill-1]: Evolve .claude/skills/[skill-1]/. Context: [specific feedback or "evolve with all you learned"]. Read SKILL.md, CHANGELOG.md, and all references/. Apply improvements following evolve-skill Steps 1-6. Write ONLY to .claude/skills/[skill-1]/.
- Evolver-[skill-2]: Evolve .claude/skills/[skill-2]/. Context: [feedback]. Same rules — own directory only.
- Evolver-[skill-N]: ...

All teammates use model: opus, mode: bypassPermissions.
Each teammate writes ONLY to its own skill directory — no MEMORY.md, no CLAUDE.md, no other skills.
Log cross-cutting recommendations in CHANGELOG.md under "## Deferred Co-Evolution".
When all teammates finish, I (lead) will deduplicate and apply cross-cutting changes.
```

### Post-Team Deduplication

After all teammates complete:

1. **Read each teammate's CHANGELOG.md** for `## Deferred Co-Evolution` sections
2. **Deduplicate** — multiple teammates often recommend the same cross-cutting change
3. **Apply cross-cutting changes** from the lead session (MEMORY.md, CLAUDE.md, shared config)
4. **Run co-evolution sweep** (Step 9) from the lead — teammates deferred this
5. **Apply any configuration updates** needed (see "Configuration Updates During Evolution" in Step 5)

## Step 1: Identify the Evolution Target

Determine what to evolve. The target can be a **skill**, an **agent**, or **memory**. If the user passed a target (name or path), use it. Otherwise:

### Target: Skill (default)
1. List all available skills by scanning `.claude/skills/` and `~/.claude/skills/`
2. Ask the user which skill to evolve
3. Read the skill's `SKILL.md` and all files in its directory (references/, scripts/, etc.)

### Target: Agent
1. List all agents by scanning `.claude/agents/*.md`
2. Ask the user which agent to evolve
3. Read the agent's `.md` file completely

### Target: Memory
1. Read `~/.claude/projects/*/memory/MEMORY.md` and any topic files
2. Identify stale, incorrect, or missing entries based on conversation context

### Target: Ecosystem (batch evolution)
When user says "evolve the system" or "self-improvement", run a **sweep** across all three:
1. Scan all skills and agents for staleness signals (outdated counts, dead references)
2. Review MEMORY.md for accuracy
3. Propose a prioritized batch of improvements

Present a quick summary:
- **Name:** skill/agent name from frontmatter
- **Type:** skill | agent | memory
- **Description:** current description
- **Files:** list of all files in the skill/agent directory
- **Size:** approximate line count
- **Dependencies:** what other skills/agents this interacts with (for co-evolution)

### Step 1b: Mine Prior Evolution History (Exploratory/Deep only)

For **exploratory** and **deep recursive** evolutions, mine the target's git history before proposing changes. Past commits reveal what was tried, what worked, what was reverted, and what areas are fragile.

**Run these git commands** (parallel where possible):

```bash
# Commits touching this target's files (last 20)
git log --oneline -20 -- .claude/skills/<name>/

# Actual diffs of past SKILL.md changes — understand what was tried before
git log -p -5 -- .claude/skills/<name>/SKILL.md

# Commits mentioning this target anywhere (cross-repo references)
git log --all --oneline --grep="<name>" -10

# Compare current branch vs main — see in-flight or unreleased changes
git diff main -- .claude/skills/<name>/

# Check if other branches have alternative implementations
git branch -r --list "*<name>*"
```

**Extract lessons from what you find:**

| Pattern in History | Lesson to Apply |
|-------------------|-----------------|
| Same section edited 3+ times | Structural weakness — needs redesign, not another patch |
| Change was made then reverted | Learn what NOT to do — understand why it failed |
| Large diff followed by many small fixes | Original change was too aggressive — be more surgical |
| Skill untouched for weeks despite active use | Either stable (good) or abandoned (verify relevance) |
| Multiple branches have different versions | Compare approaches — cherry-pick the best elements |

Read CHANGELOG.md alongside git diffs — the CHANGELOG captures *intent* while diffs capture *execution*. Mismatches reveal where execution diverged from intent.

For detailed git mining patterns, see [git-history-learning.md](references/git-history-learning.md).

### Step 1c: Discover External Documentation Sources (when applicable)

Many skills reference official documentation — inline URL tables, `references/url-index.md` files, or links to library/framework/package docs. These are **live sources of truth** that may have been updated since the skill was last evolved.

**Scan the target skill for external references:**

1. Check for `references/url-index.md` — a structured table mapping URLs to topics
2. Grep the skill directory for URLs: `grep -rh "https\?://" .claude/skills/<name>/`
3. Look for "Official References", "Quick Reference", "Source", "Docs" sections in SKILL.md
4. Identify the underlying library/framework/package name from the skill's content

**When to fetch from the web:**

| Signal | Action |
|--------|--------|
| Skill references a library with a version number | WebSearch for the latest version — check for breaking changes or new APIs |
| Skill has a `url-index.md` | WebFetch key URLs to check for new sections, deprecations, or API changes |
| User reports "this pattern doesn't work anymore" | WebSearch the official docs for the updated pattern |
| Skill covers a framework with active development | WebFetch the changelog/releases page for recent changes |
| Evolution is exploratory/deep and skill is reference-type | WebFetch 2-3 core doc URLs to refresh understanding |

**How to use web information:**
- Use `WebFetch` for known URLs already in the skill (fastest, most targeted)
- Use `WebSearch` when looking for new documentation pages or when URLs are stale/broken
- **Always attribute**: when adding content learned from a URL, note the source in the CHANGELOG entry
- **Don't bulk-copy**: extract the relevant pattern or API change, adapt it to the skill's voice and structure
- **Verify URL freshness**: if a fetched page returns 404 or redirects, update the URL in the skill

**Priority:** Fetching official docs is most valuable for **reference-type skills** (those that document a library's APIs) and less critical for **workflow skills** (those that automate a specific task). Triage accordingly — don't WebFetch for a typo fix.

### Deep Web Research with a Scraping Tool (user-requested)

When simple WebFetch/WebSearch is insufficient (JS-rendered SPAs, paginated docs, authenticated content, multi-page crawls), or the user explicitly asks to **scrape** / **deeply navigate** documentation, escalate to a dedicated scraping skill (e.g., a `scrapper` skill if available). See [web-research.md](references/web-research.md) for the full decision table, usage steps, integration checklist, and example.

## Step 2: Collect Feedback Signals

### Shortcut: "Evolve with all you learned"

When the user says "evolve [skill] with all you learned" (or similar), OR when you are a subagent in parallel batch mode, the **current conversation IS the feedback**. Don't ask for signals — extract them from what happened:

1. **Skip the feedback questions** — scan the conversation/context for usage patterns, failures, and new workflows
2. **Run a quick audit** focused on what's missing based on session usage or skill staleness
3. **Apply changes directly** — the user (or orchestrator) already authorized the evolution
4. **Be surgical** — add 1 new section or pattern, not a rewrite. Each evolution should touch <=30 lines in SKILL.md.
5. **Always log** in CHANGELOG.md
6. **End with a summary** — list what changed, what was deferred, and any cross-cutting recommendations (especially in parallel mode)

This is the most common invocation pattern — the user has been using a skill, observed gaps, and wants improvements captured immediately. It is also the **mandatory** path for subagent evolvers.

### Standard: Ask for signals

If the user didn't just use the skill extensively, ask which signals they've observed. Skip any the user already described:

### Triggering signals
- **Under-triggering:** Skill doesn't load when it should. User has to manually invoke with `/name`.
- **Over-triggering:** Skill loads for unrelated queries. User sees it activate unexpectedly.
- **Trigger phrasing mismatch:** User says things the description doesn't anticipate.

### Execution signals
- **Inconsistent results:** Same request produces different quality outputs across sessions.
- **Steps skipped:** Claude ignores certain instructions in the skill.
- **Wrong tool usage:** Claude uses the wrong tools or calls them in the wrong order.
- **Missing error handling:** Skill fails silently or unhelpfully on edge cases.

### Content signals
- **Stale information:** Instructions reference outdated APIs, paths, or patterns.
- **Missing examples:** User encounters scenarios not covered by the skill's examples.
- **Ambiguous instructions:** Claude interprets instructions differently than intended.
- **Scope creep or gaps:** Skill tries to do too much, or doesn't cover enough.

### Structural signals
- **SKILL.md too large:** Over 5,000 words, slow context loading, degraded responses.
- **Missing supporting files:** Detail that should be in `references/` is inline.
- **No progressive disclosure:** All content loaded at once instead of on-demand.

If the user provides a specific conversation or example where the skill failed, ask them to share it. Concrete failure cases are the most valuable input.

### Git-based signals (Exploratory/Deep only)

Extract these from the git history mined in Step 1b. See [git-history-learning.md](references/git-history-learning.md) for detailed techniques.

- **Churn hotspots:** Same lines/sections edited across multiple commits — the area is fragile or poorly designed, needs structural fix not another patch.
- **Reverted patterns:** Changes made then undone in later commits — concrete evidence of what NOT to repeat. Understand *why* it was reverted before proposing the same direction.
- **Cross-branch alternatives:** Other branches implemented the same capability differently — compare approaches and cherry-pick the best elements.
- **PR review feedback:** If the skill was modified in a reviewed PR, reviewer comments contain insights about rejected approaches. Mine with `gh api repos/OWNER/REPO/pulls/NUM/comments`.
- **Commit message intent vs diff reality:** Compare what the commit message *says* changed versus what the diff *actually* changed — mismatches reveal where past evolutions went off-track.

**Weight git signals alongside user feedback.** Git history shows what was *tried*; user feedback shows what *matters now*. When they conflict, user feedback wins on priority but git history wins on "what not to repeat."

### Web-enriched signals (when external docs exist)

If Step 1c found external documentation URLs, check for these signals:

- **API drift:** The skill documents an API pattern but the official docs now show a different signature, new required parameters, or a deprecation notice.
- **New capabilities:** The library added features since the skill was last updated — new functions, new configuration options, new best practices.
- **Broken URLs:** A referenced documentation URL returns 404 or redirects — the docs were reorganized.
- **Version mismatch:** The skill references version N but the project uses version M — patterns may differ.
- **Migration guides:** Official docs publish migration guides between versions — these are the highest-value pages to fetch when updating a reference skill.

**Fetching discipline:**
- Fetch at most 3-5 URLs per evolution — enough to catch drift, not enough to bloat the process
- Prioritize: changelog/releases page first, then core API pages, then guides
- For `url-index.md` skills, focus on URLs whose corresponding reference files have the oldest git modification dates

## Step 3: Audit the Skill

Read the skill thoroughly and evaluate against each dimension. For the full audit checklist, see [audit-checklist.md](references/audit-checklist.md).

### Quick audit (always run)

**Frontmatter:**
- [ ] `name` is kebab-case, matches folder name
- [ ] `description` includes WHAT + WHEN + trigger phrases
- [ ] `description` is under 1024 characters
- [ ] No XML angle brackets in frontmatter
- [ ] Invocation control (`disable-model-invocation` / `user-invocable`) is correct for the use case

**Instructions:**
- [ ] Steps are specific and actionable (not vague like "validate properly")
- [ ] Critical instructions are at the top, not buried
- [ ] Error handling / common issues section exists
- [ ] At least one concrete example with expected outcome
- [ ] Instructions use bullet points and numbered lists (not wall of text)

**Structure:**
- [ ] SKILL.md is under 5,000 words
- [ ] Detail moved to `references/` with clear links
- [ ] Supporting files referenced from SKILL.md so Claude knows when to load them

**Consistency:**
- [ ] All referenced file paths actually exist
- [ ] No stale references to renamed/removed features
- [ ] Examples match the current version of the workflow

Report findings as a scored table:

```
| Dimension     | Score | Issues Found                         |
|---------------|-------|--------------------------------------|
| Frontmatter   | 8/10  | Description missing trigger phrases  |
| Instructions  | 6/10  | Steps 3-4 are vague, no error handling|
| Structure     | 9/10  | Good progressive disclosure          |
| Consistency   | 7/10  | One dead reference link              |
```

## Step 4: Diagnose and Prioritize

Based on user feedback (Step 2) + audit results (Step 3), identify the root causes and prioritize fixes.

**Priority order (fix highest-impact first):**

1. **Description/triggering issues** -- If the skill doesn't load, nothing else matters
2. **Incorrect or missing instructions** -- Wrong guidance is worse than no guidance
3. **Missing error handling** -- Predicting failures before they happen
4. **Missing examples** -- Examples are the strongest signal for Claude's behavior
5. **Structural improvements** -- Size, organization, progressive disclosure
6. **Polish** -- Wording tweaks, formatting, minor clarifications

For each issue, map it to a specific improvement pattern. See [improvement-patterns.md](references/improvement-patterns.md) for the full pattern catalog.

Present a numbered improvement plan and ask the user to approve, modify, or reject each item before proceeding.

## Step 5: Apply Improvements

For each approved improvement, apply the change and show the diff.

**Rules:**
- Edit one file at a time
- Show before/after for each change
- Do NOT rewrite the entire SKILL.md -- make the smallest edit that fixes the problem
- Preserve the skill's existing voice and style
- If creating new reference files, add links from SKILL.md
- **Fix at the smallest scope:** memory entry before skill change, skill change before agent restructure, agent restructure before ecosystem overhaul

### Configuration Updates During Evolution

Some evolutions require changes beyond the skill's own files — Claude Code configuration may need updating. Use a config management skill (e.g., `claude-code-manager` or `update-config` if available) when an evolution touches any of these:

| Evolution Change | Config Action | Config File |
|-----------------|---------------|-------------|
| Skill adds a new hook requirement (e.g., auto-format, quality gate) | Add hook to settings | `.claude/settings.json` or `.claude/settings.local.json` |
| Skill needs new permissions (e.g., WebFetch for doc checking) | Add permission rule | `.claude/settings.json` |
| Skill requires an environment variable | Add to `env` block | `.claude/settings.json` |
| Skill's description changed significantly | Verify CLAUDE.md tables | `.claude/CLAUDE.md` |
| New MCP server needed for the skill | Add MCP config | `.claude/settings.json` |
| Skill should trigger in a new permission mode | Update `autoMode` settings | `.claude/settings.json` |

**Rules for config changes during evolution:**
- **Scope appropriately:** Project-wide config goes in `.claude/settings.json`. Personal preferences go in `~/.claude/settings.json`. Gitignored secrets go in `.claude/settings.local.json`.
- **Additive only:** Add new entries, don't modify existing hooks/permissions that other skills depend on.
- **Log config changes** in the skill's CHANGELOG.md with a `[CONFIG]` prefix so the change is traceable to this evolution.
- **In parallel batch mode, defer config changes** — log them in `## Deferred Co-Evolution` for the lead to apply.

## Step 6: Log the Evolution

Append an entry to `CHANGELOG.md` inside the skill directory. Create the file if it doesn't exist.

Use the template from [evolution-log-template.md](references/evolution-log-template.md).

**CHANGELOG hygiene:** When CHANGELOG.md exceeds ~150 lines, archive older entries. Keep the most recent 3-5 entries in CHANGELOG.md and move the rest to `references/changelog-archive.md`.

## Step 6b: Recursive Improvement Cycles (Exploratory/Deep only)

For **exploratory** and **deep recursive** evolutions (see Triage), one pass may not be enough. After applying and logging the first improvement, check if the evolution is complete or if another cycle is needed.

### Cycle Depth Control

| Triage Level | Max Cycles | When to Stop |
|--------------|------------|--------------|
| Micro | 0 (no recursion) | Single edit is the full evolution |
| Targeted | 1 | Stop after first pass |
| Exploratory | 2-3 | Stop when last cycle changes <=10 lines |
| Deep recursive | 3-5 | Stop when audit score stabilizes or all signals resolved |

### The Recursive Loop

For each cycle after the first:

1. **Re-read** the target as modified by the previous cycle
2. **Re-audit** (quick audit from Step 3) on the updated state
3. **Diff check** — `git diff HEAD -- .claude/skills/<name>/` to see cumulative changes
4. **Identify remaining gaps** — what did the previous cycle miss or introduce?
5. **Apply next fix** — highest-priority remaining gap, following Step 5 rules
6. **Log** with `[CYCLE N]` prefix in CHANGELOG.md

### Convergence Check

Stop the loop when ANY of these fire:
- **Diminishing returns:** Last cycle changed <=5 lines
- **Score plateau:** Audit score didn't improve between cycles
- **Scope satisfied:** All signals from Step 2 have been addressed
- **Max cycles reached:** Hit the limit from the triage table
- **Regression detected:** A cycle introduced a new problem — stop, log, flag to user

### Learning Across Cycles

Each cycle builds on the previous. Track what you learn:
- If cycle 2 reveals that cycle 1's fix was in the wrong place, that's a **structural signal** — the skill's organization may need adjustment
- If the same area keeps getting patched, consider a **redesign** of that section rather than another patch
- Use `git diff` between cycles to verify each cycle's changes are additive, not contradictory

## Step 7: Suggest Next Iteration

After applying changes, give the user concrete next steps to validate the evolution:

### Tier 1: Manual (always do this)
1. **Triggering test:** "Try asking: '[phrase that should trigger the skill]' -- does it load?"
2. **Negative test:** "Try asking: '[unrelated phrase]' -- does it stay quiet?"
3. **Execution test:** "Run `/skill-name` and verify the output matches expectations"
4. **Edge case test:** "Try the specific scenario that was failing before"

### Tier 2: Functional (recommended for significant changes)
Use Given/When/Then to verify specific outcomes:
```
Test: [Scenario that was broken]
Given: [State before the evolution]
When: [Skill executes the improved path]
Then:
    - [Expected improved behavior]
    - [No regression on existing behavior]
```

### Tier 3: Performance comparison (optional, for major evolutions)
Measure before/after to prove the evolution helped:
```
Before evolution: X messages, Y tool calls, Z errors
After evolution:  A messages, B tool calls, C errors
```

Remind the user: "After testing, run `/evolve-skill skill-name` again with what you learned. Each cycle makes the skill sharper."

## Step 8: Recursive Self-Evolution

After evolving any target, run the **meta-learning loop** — did this evolution teach you something that should persist?

### 8a. Self-Evolution Signals (check all three)

**Evolve-skill itself** (procedural self-improvement):
- Did the standard steps work well, or did you skip/modify them?
- Did you discover a new improvement pattern not in `references/improvement-patterns.md`?

**Memory** (verbal self-improvement):
- Did you learn a reusable pattern that belongs in MEMORY.md?
- Is there an existing memory entry that's now wrong or outdated?

**Agent ecosystem** (structural self-improvement):
- Did the evolution reveal a cross-agent coordination gap?
- Should another agent's instructions be updated based on what changed?

### 8b. Apply Meta-Updates

If any signal fires, apply the corresponding update:
- Self-evolve this skill: log in CHANGELOG.md with prefix `[SELF]`
- Evolve memory: add/edit/remove the relevant entry
- Propagate to agents: log each agent change with prefix `[AGENT]`

### 8c. Self-Evolution Rules
- Same surgical discipline — <=30 lines per self-edit
- Never rewrite the core 8-step workflow — only extend, clarify, or add patterns
- `references/improvement-patterns.md` is the primary growth point for new patterns

## Step 9: Co-Evolution Sweep (optional, for ecosystem-level changes)

**Skip this step in parallel batch mode.** Log cross-cutting needs in CHANGELOG.md under `## Deferred Co-Evolution` instead.

When the evolution affects shared components:

1. **Map the blast radius:** Which other skills/agents depend on what changed?
2. **Check for inconsistencies:** Read each dependent artifact and verify alignment
3. **Propagate updates:** Apply surgical edits to any artifact that's now stale
4. **Verify CLAUDE.md:** If a skill/agent description changed, check if CLAUDE.md tables need updating
5. **Sweep configuration:** Check if `.claude/settings.json` needs updates — new hooks, permissions, env vars, or MCP configs that the evolution introduced. Use a config management skill for these changes (or edit `.claude/settings.json` directly).
6. **Log all changes:** Each co-evolved artifact gets its own CHANGELOG entry or `[CO-EVOLVE]` prefix. Config changes get `[CONFIG]` prefix.

**After a team-orchestrated evolution** (see "Team-Orchestrated Parallel Evolution"), the lead session runs this sweep using the deferred recommendations from all teammates' CHANGELOGs. Deduplicate before applying.

For the full dependency graph and co-evolution rules, see [agent-evolution-patterns.md](references/agent-evolution-patterns.md).

## Common Issues

### Evolution exceeds 30-line surgical limit
**Cause:** The improvement scope grew during editing — "while I'm here" creep.
**Solution:** Stop. Split the change into two evolution cycles.

### CHANGELOG.md has no context on previous evolutions
**Cause:** Jumped straight to editing without reading CHANGELOG.md first.
**Solution:** Always read CHANGELOG.md in Step 1 alongside the skill files.

### Evolved skill now conflicts with another skill or agent
**Cause:** Changed a description or scope boundary without checking dependents.
**Solution:** Run the co-evolution sweep (Step 9) retroactively.

### Self-evolution introduces circular logic
**Cause:** Editing Step 8 (self-evolution) while executing Step 8.
**Solution:** Treat self-evolution as a normal evolution — follow Steps 1-7 with the evolve-skill as target.

### Team evolvers overwrite each other's files
**Cause:** Two teammates were assigned overlapping skill directories, or a teammate edited a shared file (MEMORY.md, settings.json).
**Solution:** Each teammate MUST own exactly one skill directory. All shared file changes are deferred to the lead's post-team deduplication step.

### Config change breaks another skill
**Cause:** Modified a hook, permission rule, or env var that another skill depends on.
**Solution:** Config changes during evolution must be additive. Read `.claude/settings.json` before modifying — search for existing entries that reference the same hooks or tools. Use a config management skill for safe config operations when available.

## When NOT to Evolve (Create Instead)

If the audit reveals that the skill needs:
- A completely different scope or purpose
- A new name (scope changed so much the name is misleading)
- More than 70% of the content rewritten

Then recommend building a new skill from scratch (e.g., via a `/create-skill` skill if available) and deprecating the old one.

### Evolution target has no CHANGELOG.md
**Cause:** Skill was imported or created before CHANGELOG was standard practice.
**Solution:** Create it during this evolution. The first entry IS this evolution.
