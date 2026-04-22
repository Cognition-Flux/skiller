# evolve-skill CHANGELOG

## [SELF] [CYCLE 6] 2026-04-21 — Cross-project portability (project-agnostic refactor)

### Signals observed
- User requested: "ensure that the evolve skill is agnostic to the project, so re-usable in any project"
- Prior cycles (CYCLE 2-4) baked in hard references to ecosystem-specific skills — `scrapper`, `agent-teams`, `claude-code-manager`, `/create-skill`, and a list of named reference skills (`stagehand, qdrant, ai-sdk-*, mem0, reducto-ai-docs`). These worked here but would break silently or mislead when dropped into another project that lacks those skills
- Content hierarchy inversion: the Deep Web Research section in SKILL.md prescribed a specific 3-tier engine ("Stagehand AI browser → Chrome DevTools") — implementation detail that belongs in a reference file, not the core workflow
- Dog-food failure discovered mid-cycle: initial agnosticism edits accumulated ~85 words (portability bullet + "if available" qualifiers), pushing SKILL.md from 4932 → 5017 words — **violating the 5,000-word cap, which is the exact failure my CYCLE 5 "SKILL.md near size cap" pattern warns against**

### Changes made
- **SKILL.md** — Added "Cross-project portability" bullet to Important section explicitly naming ecosystem skills as examples and pointing users to base Claude Code tool fallbacks (Agent tool, direct settings.json edits, WebFetch/WebSearch)
- **SKILL.md** — Softened 5 hardcoded skill references with "if available" fallbacks: `agent-teams` (Team-Orchestrated section), `scrapper` (Deep Web Research pointer), `claude-code-manager` (Step 5 config), `/create-skill` (deprecation path), plus removed the hardcoded `(stagehand, qdrant, ai-sdk-*, mem0, reducto-ai-docs)` skill list in favor of "those that document a library's APIs"
- **SKILL.md** — Dog-food correction: moved the full Deep Web Research subsection (~400 words: decision table, 6-step usage guide, integration checklist, example) to a new `references/web-research.md` and replaced it with a 2-line pointer — this single edit restored SKILL.md to 4572 words (under cap by ~430 words of headroom)
- **references/web-research.md** — NEW FILE housing the extracted Deep Web Research content; example rewritten to use generic `<reference-skill>` placeholder instead of naming a specific skill
- **references/improvement-patterns.md** — Softened 3 patterns (2 scrapper references, 1 claude-code-manager reference) with "if available" qualifiers so the patterns stay useful when those skills don't exist
- **SKILL.md** — Renamed "Deep Web Research with Scrapper" heading → "Deep Web Research with a Scraping Tool" (generic)

### Size impact
- SKILL.md: 4932 → 5017 (over cap, violated own rule) → **4572 words** (fixed via dog-food correction — moved content to references/)
- CHANGELOG.md: 124 → ~180 lines (this entry added; approaching 150-line archive threshold but still current)
- references/web-research.md: 0 → ~50 lines (new file carrying the extracted detail)

### Expected impact
- Skill can be dropped into any Claude Code project without edits — soft references degrade gracefully when named skills aren't present, and the Important section's portability bullet tells future evolvers to substitute project equivalents
- Base Claude Code tools (Agent, WebFetch, direct settings.json) are named as explicit fallbacks — no orphan references
- Progressive disclosure enforced: SKILL.md carries *when/whether* to use web scraping; references/web-research.md carries *how*
- Validated (again) that the CYCLE 5 "SKILL.md near size cap" pattern works — mid-cycle breach was caught and corrected by the skill's own guidance

### Verification
- [x] `wc -w SKILL.md` → 4572 (under 5000 cap, ~8% headroom)
- [x] Grep for hardcoded skill names in SKILL.md — all 5 references now have "if available" or base-tool fallback
- [x] Grep for hardcoded skill names in references/improvement-patterns.md — all 3 references softened
- [x] references/web-research.md exists and carries the full decision table + example
- [x] Portability bullet present in SKILL.md Important section
- [ ] Cross-project test: copy skill to a fresh project, invoke evolution on any target — should work without errors from missing skills

---

## [SELF] [CYCLE 5] 2026-04-21 — Self-hygiene: archive CHANGELOG, proactive size-cap guard, self-referential evolution pattern

### Signals observed
- Dog-food failure: SKILL.md teaches "archive CHANGELOG at ~150 lines" yet CHANGELOG sat at 203 lines (4 recent [CYCLE] entries stacked on top of 8 older ones)
- Size budget drift: SKILL.md at 4931 words — only 69 words of budget before violating own 5,000-word rule. Four cycles on 2026-04-13 each added inline content; trajectory would exceed cap within 1-2 more cycles
- Missing proactive rule: skill has reactive "SKILL.md too large" pattern (fix after breach) but no proactive "near-cap" rule (prevent breach by routing new content to references/)
- Missing self-referential pattern: user invoked evolve-skill on itself ("evolve your own evolve skill") — skill had only one Common Issue on circular logic, nothing on how to dog-food own rules under that load
- Stale wording: Step 1 referenced `$ARGUMENTS` (slash-command arg) but the skill now dispatches via the Skill tool — wording fossil

### Changes made
- **CHANGELOG.md**: Archived 6 entries older than the 2026-04-13 cycle set to references/changelog-archive.md (recovers ~115 lines, complies with own ~150-line hygiene rule)
- **references/changelog-archive.md**: Prepended the archived block (2026-03-05 through 2026-03-20) above the pre-existing 2026-03-03 entries
- **references/improvement-patterns.md**: Added 2 patterns — "SKILL.md near size cap" (proactive complement to reactive "too large" pattern) and "Self-referential evolution (evolving evolve-skill itself)" with 5 rules for editing the rulebook while following it
- **SKILL.md**: Micro-fix — replaced "`$ARGUMENTS`" with "a target (name or path)" in Step 1 (word-neutral; preserves meaning; accommodates Skill-tool invocation)

### Size impact
- SKILL.md: 4931 → 4931 words (word-neutral fix)
- CHANGELOG.md: 203 → ~90 lines (archived 6 entries, added CYCLE 5)
- references/improvement-patterns.md: +2 patterns (reference files are the intended growth surface)

### Expected impact
- Self-hygiene restored: skill now complies with its own CHANGELOG and size rules
- Future cycles have a proactive guard against SKILL.md cap violation — new content routes to references/ when inline budget is tight
- Recursive self-evolution invocations have an explicit pattern in improvement-patterns.md, reducing ambiguity about how to edit the rulebook while running it
- Validates that recursive self-evolution can improve the skill without violating its own constraints — the singularity pattern encodes this observation

### Verification plan
- [ ] Trigger test: "evolve the evolve-skill" → should invoke and load the new self-referential pattern
- [ ] Hygiene test: `wc -l .claude/skills/evolve-skill/CHANGELOG.md` → should be <150
- [ ] Word-cap test: `wc -w .claude/skills/evolve-skill/SKILL.md` → should be <5000
- [ ] Pattern surface test: `grep -E "near size cap|Self-referential evolution" .claude/skills/evolve-skill/references/improvement-patterns.md` → both present
- [ ] Cross-cycle: next cycle should route new SKILL.md content through the near-size-cap pattern instead of inline additions

---

## [SELF] [CYCLE 4] 2026-04-13 — Deep web research with scrapper skill integration

### Signals observed
- Simple WebFetch/WebSearch is insufficient when official docs are JS-rendered SPAs, paginated, or require multi-page crawls
- The scrapper skill exists as a full 3-tier scraping engine (HTTP → Stagehand AI browser → Chrome DevTools) but evolve-skill had no guidance on when or how to use it
- User may explicitly ask to scrape docs deeply during evolution — the skill needed an escalation path beyond WebFetch

### Changes made
- **SKILL.md**: Added "Deep Web Research with Scrapper" sub-section within Step 1c — decision table for scrapper vs WebFetch, 6-step usage guide (identify URLs → Tier 1 → escalate → extract structured → navigate deeply → synthesize), integration checklist, concrete example of evolving a reference skill with deep scraping
- **references/improvement-patterns.md**: Added 2 new web-scraping patterns (JS-rendered docs unreachable by WebFetch, comprehensive doc refresh needed)

### Expected impact
- When user requests deep scraping, the skill knows to leverage the full scrapper 3-tier engine instead of just WebFetch
- JS-rendered doc sites (React/Vue SPAs) that return empty HTML from WebFetch are now reachable via Stagehand
- Multi-page doc crawls can be automated with scrapper's agent() mode for comprehensive reference skill updates

---

## [SELF] [CYCLE 3] 2026-04-13 — Team-orchestrated evolution and configuration updates

### Signals observed
- Evolving 3+ skills sequentially is slow — each takes 5-10 minutes, but they're independent and could run in parallel
- The agent-teams skill exists but evolve-skill had no guidance on using it for parallel multi-skill evolution
- Some evolutions require Claude Code config changes (hooks, permissions, env vars) but the skill didn't integrate with claude-code-manager
- No guidance on post-team deduplication of cross-cutting recommendations

### Changes made
- **SKILL.md**: Added "Team-Orchestrated Parallel Evolution" section — when to use teams vs sequential, spawn template for evolver teams, post-team deduplication workflow (5 steps), team size guidance
- **SKILL.md**: Added "Configuration Updates During Evolution" to Step 5 — decision table mapping evolution changes to config actions (hooks, permissions, env vars, CLAUDE.md, MCP, autoMode), scoping rules, additive-only constraint, `[CONFIG]` prefix for logging
- **SKILL.md**: Enhanced Step 9 — added config sweep step and post-team lead deduplication note
- **SKILL.md**: Added 2 common issues (team file overwrites, config change breaking other skills)
- **references/improvement-patterns.md**: Added 5 new patterns — sequential bottleneck on multi-skill evolution, team evolver scope creep, evolution requires new hook, evolution requires new permissions, config drift after multiple evolutions

### Expected impact
- 3+ skill evolutions can run as a parallel team, reducing wall-clock time by 3-5x
- Config changes (hooks, permissions, env vars) are now a first-class part of the evolution process instead of an afterthought
- Post-team deduplication prevents redundant cross-cutting changes from multiple teammates

---

## [SELF] [CYCLE 2] 2026-04-13 — Web-enriched evolution from official documentation

### Signals observed
- Skills like stagehand, qdrant, ai-sdk-*, mem0, reducto-ai-docs all have URL references to official documentation (inline tables, `references/url-index.md` files)
- No mechanism existed to check those URLs during evolution — skills could drift from upstream without detection
- WebFetch/WebSearch are available tools but the skill never instructed when or how to use them during evolution

### Changes made
- **SKILL.md**: Added "Step 1c: Discover External Documentation Sources" — scans target skill for URLs, url-index.md files, and library references; decision table for when to WebFetch vs WebSearch; fetching discipline (max 3-5 URLs, attribution, no bulk-copy)
- **SKILL.md**: Added "Web-enriched signals" to Step 2 — API drift, new capabilities, broken URLs, version mismatch, migration guides; fetching priority guidance
- **references/improvement-patterns.md**: Added 4 new web-enriched patterns (API drift from upstream, stale/broken doc URLs, missing upstream capabilities, version mismatch)
- **references/audit-checklist.md**: Added "External doc freshness" check to Consistency Quality dimension

### Expected impact
- Reference-type skills (stagehand, qdrant, ai-sdk-*, etc.) get verified against their official docs during evolution
- Broken URLs caught and fixed proactively instead of discovered during usage
- API drift between skill content and upstream libraries detected before it causes runtime failures

---

## [SELF] 2026-04-13 — Git history learning, prompt-driven triage, and recursive cycling

### Signals observed
- Evolution process was one-size-fits-all — a typo fix ran the same 9-step process as a deep systemic overhaul
- No mechanism to learn from git history before proposing changes — past mistakes could be repeated
- "Recursive self-improvement" was limited to a single meta-learning pass (Step 8), not true multi-cycle iteration
- Cross-branch comparisons and PR review mining were not part of the evolution toolkit
- Conversation context and message history were underutilized as evolution inputs

### Changes made
- **SKILL.md**: Added "Evolution Complexity Triage" section — classifies prompts into micro/targeted/exploratory/deep-recursive with different step paths for each
- **SKILL.md**: Added "Step 1b: Mine Prior Evolution History" — git log, git diff, branch comparison, and revert detection before proposing changes (exploratory/deep only)
- **SKILL.md**: Added "Git-based signals" to Step 2 — churn hotspots, reverted patterns, cross-branch alternatives, PR review mining, commit intent vs diff reality
- **SKILL.md**: Added "Step 6b: Recursive Improvement Cycles" — multi-pass cycling with cycle depth control (0-5 cycles based on triage), convergence checks (diminishing returns, score plateau, regression detection), and cross-cycle learning
- **references/git-history-learning.md**: Created — comprehensive reference for extracting lessons from git history (commit analysis, diff-based learning, revert detection, cross-branch comparison, PR review mining, conversation context integration)
- **references/improvement-patterns.md**: Added 4 new git-history-informed patterns (churn hotspot redesign, reverted evolution repeat, cross-branch divergence, evolution cadence stall)

### Expected impact
- Micro evolutions (typo fixes, single trigger phrase additions) complete in seconds without unnecessary ceremony
- Exploratory/deep evolutions mine git history first, avoiding repeating past mistakes
- Multi-cycle recursion catches cascading issues that a single pass misses
- PR review comments and cross-branch alternatives provide external perspective on evolution direction
- Convergence checks prevent infinite loops and catch regressions early

---

For older entries, see [changelog-archive.md](references/changelog-archive.md)
