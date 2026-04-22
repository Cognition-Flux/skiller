# CHANGELOG Archive

Older evolution entries moved here to keep the active CHANGELOG focused on recent history.

---

## 2026-03-20 — Batch mode detection refinement
- Extended parallel mode detection to cover main-session batch evolution (not just subagent invocations)
- Learned: `bypassPermissions` on Agent tool does not grant Edit/Write to subagents — main session must apply changes directly

---

## [SELF] 2026-03-18 — Parallel batch mode for multi-agent evolution

### Signals observed
- 23 agents running in parallel, each evolving one skill simultaneously
- No guidance existed for concurrent evolver isolation — risk of merge conflicts on shared files (MEMORY.md, CLAUDE.md)
- Subagents have no human to ask interactive questions — yet Step 2 defaults to asking
- Co-evolution sweep (Step 9) is dangerous in parallel mode (multiple writers to same files)

### Changes made
- **SKILL.md**: Added "Parallel Batch Mode" section (12 lines) after Important — own-directory-only writes, skip interactive, defer co-evolution, detect parallel mode
- **SKILL.md**: Updated "Evolve with all you learned" shortcut to be mandatory path for subagents, added summary step
- **SKILL.md**: Added skip-note to Step 9 for parallel mode
- **improvement-patterns.md**: Added 2 new patterns (merge conflict from parallel evolvers, redundant cross-cutting recommendations)

### Expected impact
- 20+ parallel evolvers can run without merge conflicts or lost writes
- Each evolver stays self-contained; orchestrator handles cross-cutting concerns
- Eliminates interactive prompts that block subagent execution

---

## 2026-03-13 — Batch evolution pass

### Changes made
- Added "Evolution target has no CHANGELOG.md" to Common Issues section with instruction to create one during evolution

### Expected impact
- Evolvers no longer skip CHANGELOG creation for skills that lack one, ensuring all evolutions are tracked

---

## [SELF] 2026-03-09 — Aligned with Anthropic's official "Complete Guide to Building Skills"

### Signals observed
- Size threshold was "500 lines" — official guide says "5,000 words" (different metric entirely)
- Step 7 verification only had manual tests — missing functional (Given/When/Then) and performance comparison tiers
- improvement-patterns.md missing 4 patterns from the official guide: model laziness, programmatic validation, skill packs (20-50 simultaneous skills), MCP connection failures
- evolution-log-template.md had no before/after performance measurement

### Changes made
- **SKILL.md**: Corrected "500 lines" → "5,000 words" (3 locations). Enhanced Step 7 with 3 testing tiers (manual, functional with Given/When/Then, performance comparison).
- **audit-checklist.md**: Corrected "Under 500 lines" → "Under 5,000 words"
- **improvement-patterns.md**: Added 4 new patterns (model laziness, programmatic validation, too many simultaneous skills / skill packs, MCP connection failure)
- **self-evolution-framework.md**: Corrected "500-line" → "5,000-word" in constraints table
- **evolution-log-template.md**: Added optional performance comparison section

### Expected impact
- Size threshold now matches official Anthropic guidance
- Evolutions can be verified with structured functional tests, not just manual checks
- 4 new diagnostic patterns cover gaps that were previously invisible to the audit

---

## [SELF] 2026-03-06 — Modal transition flash + branded loading patterns

### Signals observed
- Modal→navigation transition flash: closing a dialog before router.push() reveals content behind it
- All loading states were inconsistent bare text — jarring between transitions
- isRedirecting state must render BEFORE the `!open` guard or it gets killed by the parent

### Changes made
- **MEMORY.md**: Added 2 new Frontend UI Patterns (modal transition flash fix, branded loading screens)

### Expected impact
- Future modal→navigation transitions won't have the flash bug
- Consistent loading screen pattern documented for reuse

---

## [SELF] 2026-03-06 — Batch evolution from DoD Cyber Talent session

### Signals observed
- Full-session "evolve with all you learned" invocation covering 3 targets: memory, ai-sdk-skills, agent-teams
- Session produced 7 new pitfalls (CSS cascade, hooks ordering, hydration race, focus trap, profile upsert, turbo daemon, auth theming)
- New app architecture knowledge (DoD Cyber Talent stack)

### Changes made
- **MEMORY.md**: Added 7 new pitfalls to Common Pitfalls, 2 entries to Frontend UI Patterns, new "DoD Cyber Talent App" section (architecture overview)
- **ai-sdk-skills SKILL.md**: Expanded "This Project" with ToolLoopAgent, tool() inputSchema, @ai-sdk/react v3 useChat/sendMessage, createAgentUIStreamResponse
- **agent-teams CHANGELOG**: Logged successful 4-agent UX audit execution and learnings

### Expected impact
- Future sessions on DoD app have full architectural context in memory
- CSS cascade and React hooks pitfalls captured before they repeat
- AI SDK v6 patterns documented for consistency across sessions

---

## 2026-03-06 — Imported from celeste-claude-agentic-config

### Changes made
- Imported skill from BuildWithin/celeste-claude-agentic-config repo
- No modifications — skill is project-agnostic by design

---

## [SELF] 2026-03-05 — Recursive self-evolution: dog-fooding, CHANGELOG hygiene, new pattern

### Signals observed
- The skill prescribes a Common Issues section for every skill it evolves, but didn't have one itself (dog-fooding gap)
- CHANGELOG.md was growing unbounded — no guidance on when to archive old entries

### Changes made
- **SKILL.md**: Added Common Issues section with 4 real pitfalls
- **SKILL.md (Step 6)**: Added CHANGELOG hygiene guidance (archive at ~150 lines)
- **improvement-patterns.md**: Added "CHANGELOG bloat" pattern
- **references/changelog-archive.md**: Created — archived older CHANGELOG entries

### Expected impact
- Skill now dog-foods its own error handling prescription
- CHANGELOG stays focused on recent trajectory

---

## [SELF] 2026-03-03 - Simplified all files for LLM agent digestibility

### Signals observed
- Academic jargon made the skill harder for an LLM agent to parse
- Theory-speak wrapped simple concepts in unnecessary complexity

### Changes made
- **self-evolution-framework.md:** Complete rewrite for plain language
- **SKILL.md:** Simplified jargon to direct instructions throughout

### Expected impact
- Every instruction is now a direct verb or decision tree

---

## 2026-03-03 - Made skill project-agnostic and reusable

### Signals observed
- Skill contained project-specific references (agent names, dependency graphs, test counts)
- Could not be dropped into other projects without manual cleanup

### Changes made
- Replaced hardcoded agent dependency graphs with generic templates across all reference files
- Removed project-specific agent names, ticket references, and test counts

### Expected impact
- Skill can now be copied to any `.claude/skills/` directory and work immediately
