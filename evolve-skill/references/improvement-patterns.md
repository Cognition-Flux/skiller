# Improvement Patterns

Signal-to-fix mapping for common skill issues. Each pattern describes the signal, root cause, and concrete fix.

## Triggering Improvements

### Pattern: Under-triggering
**Signal:** Skill doesn't load when it should. User has to manually type `/skill-name`.

| Root Cause | Fix |
|------------|-----|
| Description too vague | Add specific trigger phrases users actually say |
| Description missing keywords | Add domain-specific terms and synonyms |
| Description too technical | Rewrite in user-facing language |
| Similar skill steals the trigger | Add negative triggers to both skills' descriptions |

### Pattern: Over-triggering
**Signal:** Skill loads for unrelated queries.

| Root Cause | Fix |
|------------|-----|
| Description too broad | Narrow scope with specific context |
| Missing negative triggers | Add "Do NOT use for..." clauses |
| Generic keywords | Replace with domain-specific terms |

### Pattern: Trigger phrasing mismatch
**Signal:** User describes the task using words the description doesn't contain.
**Fix:** Add the user's actual phrasing to the description. Collect 3-5 real phrasings from usage.

## Instruction Improvements

### Pattern: Steps skipped
**Signal:** Claude ignores certain instructions.

| Root Cause | Fix |
|------------|-----|
| Instructions buried in paragraphs | Convert to numbered steps with headers |
| Too verbose (Claude skims) | Shorten to bullet points |
| Conflicting instructions | Remove contradictions, pick one approach |
| No emphasis on critical steps | Add `## Important` or `## Critical` headers |

### Pattern: Inconsistent results
**Signal:** Same request gives different quality outputs.

| Root Cause | Fix |
|------------|-----|
| Ambiguous instructions | Replace "good" / "appropriate" with exact criteria |
| Missing templates | Add output templates or structural requirements |
| No quality checklist | Add a verification checklist at the end |

### Pattern: Missing error handling
**Signal:** Skill fails silently or gives unhelpful errors on edge cases.
**Fix:** Add a `## Common Issues` section with observed failure cases.

### Pattern: Ambiguous instructions
**Signal:** Claude interprets instructions differently than intended.
**Fix:** Replace qualitative language with quantitative or structural requirements.

### Pattern: Model laziness
**Signal:** Claude skips validation steps or takes shortcuts despite clear instructions.
**Fix:** Add explicit encouragement in the skill. Note: adding this to user prompts is more effective than in SKILL.md.
```markdown
## Performance Notes
- Take your time to do this thoroughly
- Quality is more important than speed
- Do not skip validation steps
```

### Pattern: Missing programmatic validation
**Signal:** Critical validations fail inconsistently because they rely on language interpretation.
**Fix:** Bundle a script (`scripts/validate.sh` or `scripts/check.py`) that performs the checks deterministically. Code is deterministic; language interpretation isn't.

## Structural Improvements

### Pattern: SKILL.md too large
**Signal:** Over 5,000 words. Slow loading, degraded responses.
**Fix:** Move reference material to `references/` and link from SKILL.md.

### Pattern: SKILL.md near size cap (proactive guard)
**Signal:** SKILL.md is within ~500 words of the 5,000-word limit, and the current evolution would add new inline content. Running `wc -w SKILL.md` before editing reveals 4500+ words.
**Fix:** Do NOT add to SKILL.md. Route new content into `references/` — either a new reference file or a new section in an existing one (especially `improvement-patterns.md` for new patterns). SKILL.md gains at most a 1-3 line link with a clear "when to load this" description. If inline SKILL.md changes are unavoidable, first trim by moving a ≥200-word section out to references/, freeing headroom before adding. This is a proactive complement to the reactive "SKILL.md too large" pattern above — catch the drift before breach, not after.

### Pattern: Missing progressive disclosure
**Signal:** All content loads at once.
**Fix:** Three-level structure: frontmatter (always) -> SKILL.md body (on invoke) -> references/ (on demand).

### Pattern: Too many simultaneous skills
**Signal:** More than 20-50 skills enabled simultaneously. Context loading degrades.
**Fix:** Group related skills into "packs" — a single skill that coordinates related capabilities. Recommend selective enablement over having everything always on.

### Pattern: MCP connection failure
**Signal:** Skill loads but MCP tool calls fail.
**Fix:** Diagnose in order: (1) verify MCP server connected (Settings > Extensions), (2) check auth (keys valid, scopes correct, OAuth refreshed), (3) test MCP independently without the skill, (4) verify tool names match MCP documentation (case-sensitive).

### Pattern: Stale references
**Signal:** Instructions mention files, APIs, or tools that have changed.
**Fix:** Verify each referenced path exists and content matches.

## Content Improvements

### Pattern: Missing examples
**Signal:** User hits scenarios the skill doesn't demonstrate.
**Fix:** Add the real scenario as a new example.

### Pattern: Scope creep
**Signal:** Skill tries to do too much.
**Fix:** Define core purpose in one sentence, add "Do NOT use for..." to description.

### Pattern: Scope gaps
**Signal:** Skill doesn't cover enough of the workflow.
**Fix:** Extend instructions or add handoff: "For the next step, use `/other-skill`"

### Pattern: Session-learned workflow gap
**Signal:** During a work session, you discovered a workflow the skill doesn't cover.
**Fix:** Add a concise new section (10-25 lines) covering the pattern.

## Agent Evolution Improvements

### Pattern: Agent routing miss
**Signal:** Wrong agent dispatched for a task.
**Fix:** Add specific trigger terms and negative scope boundaries to descriptions.

### Pattern: Agent turn exhaustion
**Signal:** Agent hits maxTurns limit without completing.
**Fix:** Increase maxTurns OR add workflow guardrails that keep the agent focused.

### Pattern: Cross-agent state loss
**Signal:** Agent B doesn't know what Agent A decided.
**Fix:** Add handoff protocol to Agent A's instructions.

## Memory Evolution Improvements

### Pattern: Memory staleness
**Signal:** MEMORY.md contains outdated counts, deprecated patterns, or incorrect file paths.
**Fix:** Scan entries against current codebase state, update or remove stale entries.

### Pattern: Memory bloat
**Signal:** MEMORY.md exceeds 200 lines.
**Fix:** Extract detailed topic knowledge into separate `memory/*.md` files.

### Pattern: CHANGELOG bloat
**Signal:** CHANGELOG.md exceeds ~150 lines.
**Fix:** Keep 3-5 most recent entries, archive older ones to `references/changelog-archive.md`.

## Parallel Evolution Patterns

### Pattern: Merge conflict from parallel evolvers
**Signal:** Multiple agents edit the same file (MEMORY.md, CLAUDE.md) simultaneously, causing git conflicts or lost writes.
**Fix:** Enforce own-directory-only writes in parallel mode. Cross-cutting changes are deferred and batched by the orchestrator.

### Pattern: Redundant cross-cutting recommendations
**Signal:** Multiple evolvers each recommend the same MEMORY.md or CLAUDE.md update.
**Fix:** The orchestrator deduplicates deferred recommendations after all evolvers complete. Individual evolvers should still log their recommendation — deduplication is not their concern.

## Team-Orchestrated Evolution Patterns

### Pattern: Sequential bottleneck on multi-skill evolution
**Signal:** User wants to evolve 3+ skills but doing them one-by-one is slow — each evolution takes 5-10 minutes.
**Fix:** Spawn an evolver team (via an `agent-teams` skill if available, or the built-in Agent tool directly). Each teammate owns one skill directory. Follow the "Team-Orchestrated Parallel Evolution" section in SKILL.md. Lead handles deduplication and cross-cutting changes after all teammates complete.

### Pattern: Team evolver scope creep
**Signal:** A teammate starts editing files outside its assigned skill directory — MEMORY.md, CLAUDE.md, another skill's SKILL.md.
**Fix:** Spawn prompts MUST explicitly state "Write ONLY to .claude/skills/<name>/". Cross-cutting changes go in `## Deferred Co-Evolution` in the teammate's CHANGELOG.md for the lead to apply.

## Configuration Evolution Patterns

### Pattern: Evolution requires a new hook
**Signal:** A skill evolution introduces a validation step or quality gate that should run automatically (e.g., auto-format on edit, test before commit).
**Fix:** Use a config management skill (e.g., `claude-code-manager` or `update-config` if available) to add the hook to `.claude/settings.json`, or edit the file directly. Log with `[CONFIG]` prefix. Ensure the hook is additive — don't modify existing hooks.

### Pattern: Evolution requires new permissions
**Signal:** A skill now needs access to tools it didn't use before (e.g., WebFetch for doc checking, Bash for validation scripts).
**Fix:** Add permission rules to `.claude/settings.json` under `permissions.allow`. Scope narrowly — `"WebFetch(domain:docs.example.com)"` not `"WebFetch(*)"`.

### Pattern: Config drift after multiple evolutions
**Signal:** After several evolution sessions, `.claude/settings.json` has accumulated hooks, permissions, or env vars that are no longer needed.
**Fix:** During ecosystem-level sweeps, audit settings.json for entries that reference skills/patterns that no longer exist. Remove stale entries.

## Web-Enriched Evolution Patterns

### Pattern: API drift from upstream docs
**Signal:** Skill documents a library/framework pattern that no longer matches the official docs (WebFetch reveals different function signatures, new required params, or deprecation notices).
**Fix:** Update the skill's code examples and API references to match the current official docs. Note the version change in CHANGELOG. If the skill has a `url-index.md`, verify all mapped URLs still resolve.

### Pattern: Stale or broken documentation URLs
**Signal:** URLs in the skill's SKILL.md, reference files, or `url-index.md` return 404, redirect, or show "page moved" content when fetched.
**Fix:** WebSearch for the new URL. Update all occurrences in the skill. If the page was removed entirely, remove the reference or replace with the closest equivalent.

### Pattern: Missing upstream capabilities
**Signal:** WebFetch of the library's changelog/releases page reveals new features, APIs, or patterns that the skill doesn't cover yet.
**Fix:** Add a concise new section or reference entry covering the new capability. Prioritize features that are relevant to how this project uses the library (check actual usage with `grep` first).

### Pattern: Version mismatch between skill and project
**Signal:** Skill references version N patterns but the project's `package.json` uses version M. WebFetch of the migration guide reveals breaking changes.
**Fix:** Update skill patterns to match the version actually in use. If the project is behind, note the gap but document the *current* version's patterns, not the latest.

### Pattern: JS-rendered docs unreachable by WebFetch
**Signal:** Official documentation is a JS-rendered SPA (React, Vue, Next.js). WebFetch returns empty/incomplete HTML without the actual content.
**Fix:** Escalate to a scraping tool's AI-browser tier (e.g., `scrapper` skill if available). Use structured extraction with a schema to pull API data from the rendered page. For multi-page doc sections, use agent-mode navigation to autonomously traverse and extract across pages.

### Pattern: Comprehensive doc refresh needed
**Signal:** Skill is significantly out of date — multiple pages of upstream docs have changed. Simple WebFetch of 3-5 URLs isn't enough to catch all drift.
**Fix:** Use a scraping tool (e.g., `scrapper` skill if available) for a deep crawl of the docs site. Navigate the sidebar/navigation structure, extract from each relevant page, then compare against the skill's current content systematically. This is expensive — only do it when the user explicitly requests deep scraping or when the skill's audit reveals widespread staleness.

## Git-History-Informed Patterns

### Pattern: Churn hotspot redesign
**Signal:** Git history shows the same section of SKILL.md edited 3+ times across separate evolutions.
**Fix:** The section has a structural weakness. Don't patch it again — redesign it. Consider: moving to a reference file, restructuring the logic flow, or adding examples that reduce ambiguity.

### Pattern: Reverted evolution repeat
**Signal:** Git history shows a previous change that was reverted. Current evolution is heading in the same direction.
**Fix:** Stop and investigate why the previous change was reverted (read the revert commit message, check CHANGELOG, check PR comments). Either avoid that direction entirely or address the root cause that made it fail before.

### Pattern: Cross-branch divergence
**Signal:** Another branch has a different version of the same skill, with different approaches to the same problem.
**Fix:** Compare both versions. Cherry-pick the best elements from each. Don't just pick one wholesale — the divergence usually means each branch solved a different aspect well.

### Pattern: Evolution cadence stall
**Signal:** Skill hasn't been touched in weeks/months despite active use. CHANGELOG shows no recent entries.
**Fix:** Run a full audit (Step 3). The skill may be stable (good) or may have accumulated silent drift from ecosystem changes around it. Check all external references and dependencies for staleness.

## Self-Referential Evolution Patterns

### Pattern: Self-referential evolution (evolving evolve-skill itself)
**Signal:** User asks to evolve evolve-skill on itself ("evolve the evolve-skill", "evolve your own evolve skill", "self-improvement on evolve-skill"). You are editing the rulebook while following it — a singularity condition.
**Fix:** Apply extra discipline on top of the standard process:
- **Re-read everything first.** Read SKILL.md + CHANGELOG.md + every file in `references/` before proposing changes. You cannot rely on prior-session familiarity — the rulebook may have shifted since you last touched it.
- **Prefer references/ over SKILL.md.** SKILL.md is the largest file and most prone to cap violations. New patterns almost always belong in `references/improvement-patterns.md`, not inline.
- **Dog-food own rules first.** Before adding new rules, check whether evolve-skill is currently violating any rule it prescribes (CHANGELOG >150 lines, SKILL.md >5000 words, dead reference links, missing Common Issues, etc.). Fix the violation first — that IS the evolution.
- **Never edit Step 8 while executing Step 8.** That's direct circular logic. Treat Step 8 (self-evolution) edits as a separate evolution cycle, ideally in a new session.
- **Verify internal consistency after edits.** If you add a rule in Step 5, ensure Step 3 (audit checklist) can detect violations of it. A rule that cannot be audited is a rule that will decay.

## Balance & Structure Patterns

### Pattern: Too specific or too vague
**Signal:** Skill breaks on slight input variation (too specific) or handles everything poorly (too vague).

**Fix for too-specific:** Add more trigger phrase variants, replace exact-match with pattern-based conditions.
**Fix for too-vague:** Add concrete examples, replace vague language with specific checklists.

### Pattern: Narrow reach
**Signal:** Skill handles the immediate task but fails on consequences.

| Dimension | Symptom | Fix |
|-----------|---------|-----|
| Foresight | No error handling | Add `## Common Issues` |
| Breadth | Doesn't mention related skills | Add handoff section |
| Depth | Only guides step 1 | Extend to cover full workflow |
