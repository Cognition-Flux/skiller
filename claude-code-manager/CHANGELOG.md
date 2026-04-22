# Claude Code Manager — Evolution Log

## 2026-04-21 — Cycle 1: Agnosticism Pass + Overview-Doc Anchoring

**Scope:** Ensure skill is fully portable to any project, and re-anchor content on the canonical https://code.claude.com/docs/en/overview source of truth.

### Signals

- User request: "ensure this skill is agnostic and fully portable to other projects. all should be based and reference to https://code.claude.com/docs/en/overview"
- Portability sweep (grep for `BuildTurbo|BuildWithin|apps/employer|/Users/|/home/...`) returned **zero matches** — the skill was already cross-project clean.
- Overview-doc cross-check surfaced gaps: no explicit mention of Claude Code's five surfaces (Terminal, VS Code, Desktop, Web, JetBrains), and missing coverage of the "Use Claude Code everywhere" surfaces (GitHub Actions, GitLab CI/CD, Slack, Chrome, Agent SDK, Routines).

### Changes

**SKILL.md** — three surgical additions (no deletions, no restructuring):

1. **New "Scope & Surfaces" section** immediately after the main heading:
   - Explicit statement that this skill is cross-project agnostic (substitute placeholders for project paths).
   - Enumeration of all five Claude Code surfaces with the overview doc named as the anchor source of truth.
   - Rationale: prior readers had to infer portability from the absence of project-specific content. Now it's stated up front.

2. **Domain #17 ("Scheduled Tasks, Loops & Routines") expanded:**
   - Renamed from "Scheduled Tasks & Loops" to include "Routines" in the heading.
   - Added Routines (durable cloud-scheduled tasks via `claude.ai/code`) and Desktop scheduled tasks as siblings to `/loop` and `CronCreate`.
   - Rationale: the overview doc distinguishes three scheduling mechanisms — in-session loops, persistent cron tools, and cloud-hosted routines — and the prior entry conflated them.

3. **Domain #18 ("Agent Teams") tightened:**
   - Added "Requires Claude Code v2.1.32 or later" as the first bullet (matches the version floor documented in the agent-teams doc).
   - Added cross-reference to the companion `agent-teams` skill (with the "if present" hedge for portability) and the agent-teams doc URL.
   - Rationale: agent teams only work on recent versions; prior entry silently assumed a modern Claude Code build.

4. **New domain #21 "External Integrations & Automation Surfaces":**
   - Table of 10 surfaces from the overview doc's "Use Claude Code everywhere" section: Remote Control, Channels, Web/iOS, Routines, GitHub Actions, GitLab CI/CD, Code Review, Slack, Chrome, Agent SDK.
   - Key framing: "integration surfaces are transport layers — the configuration brain is always the `.claude/` directory." This teaches the mental model that a permission rule or hook applies universally across surfaces.
   - Rationale: prior content covered the *local* configuration surface thoroughly but under-documented the *integration* surface. This closes the overview-doc gap.

**CHANGELOG.md** — created fresh (skill had no CHANGELOG prior to this cycle).

### Size impact

- SKILL.md: 2120 → ~2750 words (still well under the 5,000-word cap; 45% headroom remaining).
- Reference files: unchanged (no portability issues or doc drift found in the 8 reference files).
- CHANGELOG.md: new file.

### What was NOT changed (and why)

- **Documentation Sources section** (SKILL.md lines 28–45) — already lists 30+ official doc URLs including the overview. No edit needed; the overview anchor is now reinforced in the Scope section.
- **Reference files** — the 8 files in `references/` already cite their source URLs and contain no project-specific references. Portability audit was clean.
- **Examples with placeholders** (`@my/mcp-server`, `github.com/myorg`, `api.example.com`) — these are already generic stand-ins and signal portability correctly. No change needed.
- **Permission mode tables, hook tables, env var tables** — complete and current per the official docs. No drift detected.

### Verification plan

- ✅ Portability grep (`BuildTurbo|BuildWithin|apps/employer|/Users/|/home/`): zero matches across entire skill directory.
- ✅ Cross-reference against https://code.claude.com/docs/en/overview: all "What you can do" accordions and "Use Claude Code everywhere" surfaces are now represented.
- ✅ SKILL.md word count under 5,000.
- ✅ Trigger phrase list in frontmatter description unchanged (still includes all prior triggers — no regression for existing invocations).

### Expected impact

- Users who pick up this skill in a non-BuildTurbo repo immediately understand it applies to them.
- Questions about "Claude Code in GitHub Actions", "run Claude from Slack", or "set up a Routine" now have a concrete section to read instead of a doc URL.
- Multi-surface awareness: users configuring permissions or hooks now know the rules propagate to Remote Control, Slack, CI, etc. — avoiding the "it worked in my terminal but not in CI" trap.

### Deferred / follow-ups

- Consider (future cycle) expanding the Agent SDK entry with a minimal embed example if users report needing it.
- Reference files could eventually grow a dedicated `integrations-reference.md` if the new domain #21 grows beyond a single table; for now the table is self-contained.
