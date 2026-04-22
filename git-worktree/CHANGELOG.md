## 2026-04-21 — Cycle 2: Claude Code Parallel Sessions + Portability Pass

### Signals

- User request: "ensure this skill is agnostic and fully portable to other projects. Also now incorporate Run parallel Claude Code sessions with Git worktrees. fetch and read all from https://code.claude.com/docs/en/common-workflows#run-parallel-claude-code-sessions-with-git-worktrees"
- Portability grep (`BuildTurbo|BuildWithin|apps/employer|packages/db-b2b-test|apps/build-migrations|packages/tiptap|packages/blocks`) returned **three matches** in the Sparse Checkout + Worktree section — project-specific package paths.
- Mandatory `pnpm install` rule was Node/pnpm-specific; not every consumer uses Node.
- Skill entirely missing Claude Code's native `--worktree` flag, `.claude/worktrees/<name>/` auto-location, subagent `isolation: worktree`, `.worktreeinclude`, `WorktreeCreate` / `WorktreeRemove` hooks, and non-git VCS support.

### Changes

**SKILL.md** — four surgical additions/edits:

1. **Frontmatter description widened** — added trigger phrases for the Claude Code native path: `"claude --worktree"`, `"claude worktree"`, `"parallel Claude Code sessions"`, `"parallel claude sessions"`, `"subagent worktree"`. Also described the new sections up front so the skill surfaces on those queries.

2. **New "Scope & Portability" section** directly after the title — states the skill is cross-project agnostic; package paths in examples are placeholders; package manager / build tool is illustrative.

3. **Important Rules softened:**
   - The worktree-inside-repo rule now has an explicit exception for Claude Code's supported `.claude/worktrees/` path.
   - `ALWAYS pnpm install` → `ALWAYS reinstall project dependencies`, enumerating `pnpm install`, `npm install`, `yarn install`, `bun install`, `pip install`, `cargo build`, `go mod download`. The rule (dependencies aren't shared across worktrees) is universal; the command is not.

4. **Sparse Checkout + Worktree examples** — replaced `packages/api packages/repository packages/db-b2b-test` and `apps/employer packages/ui packages/blocks packages/tiptap` with `<backend-app> <backend-packages>...` / `<frontend-app> <ui-packages>...` placeholders. Example comment reframed as "substitute the paths for your project's actual layout."

5. **CI/CD runner example** — `pnpm install && pnpm test` → `<install-deps> && <run-tests>` with `pnpm` as illustrative inline comment.

6. **New top-level section "Run Parallel Claude Code Sessions with Git Worktrees"** (the major addition), covering:
   - When to use the native path vs manual commands (decision table)
   - `--worktree` / `-w` flag with default path `.claude/worktrees/<name>/` and branch `worktree-<name>`
   - `origin/HEAD` base behavior and how to refresh with `git remote set-head origin -a`
   - Subagent worktrees via `isolation: worktree` frontmatter + cross-reference to the `agent-teams` skill
   - `.worktreeinclude` for copying gitignored files (with the caveat that it's skipped when `WorktreeCreate` hook is present)
   - Cleanup behavior (auto-remove if clean, prompt if dirty; orphan sweep via `cleanupPeriodDays`)
   - `WorktreeCreate` / `WorktreeRemove` hook configuration with full example hook script
   - Non-git VCS support (SVN/Perforce/Mercurial) via hooks
   - Gitignore `.claude/worktrees/` tip
   - Native-vs-manual quick-reference table
   - Claude-Code-specific pitfalls table (stale `origin/HEAD`, missing `.env`, dirty `git status`, hook+`.worktreeinclude` interaction, orphan accumulation)

### Size impact

- SKILL.md: 2989 → 4377 words (~47% growth; under 5,000 cap with 12% headroom).
- New sections: Scope & Portability (~70 words), Claude Code parallel sessions (~1,100 words), portability softening (~200 words net).
- CHANGELOG.md: appended new entry above the initial creation entry.

### What was NOT changed (and why)

- **Core git worktree mechanics** (concepts, ref sharing, workflows 1-7, configuration, performance, pitfalls, common issues, command combinations, cross-worktree ref access) — these are git-native and already cross-project. No edits needed.
- **"Node.js / pnpm issues in new worktree" troubleshooting subsection** — kept as-is because it's already explicitly scoped as a Node-specific case in its header. The new Scope & Portability note at the top sets the expectation that such examples are illustrative.
- **Frontmatter `name`** — unchanged (`git-worktree`).

### Verification plan

- ✅ Portability grep (`BuildTurbo|BuildWithin|apps/employer|packages/db-b2b-test|apps/build-migrations|packages/tiptap|packages/blocks`): zero matches.
- ✅ SKILL.md word count under 5,000 (4377 / 5000).
- ✅ All content from https://code.claude.com/docs/en/common-workflows#run-parallel-claude-code-sessions-with-git-worktrees surfaced: `--worktree` flag, auto-generated names, base branch / `origin/HEAD` refresh, `WorktreeCreate` hook, subagent worktrees, `.worktreeinclude`, cleanup behavior, `cleanupPeriodDays` orphan sweep, non-git VCS, gitignore tip, manual-vs-native.
- ✅ Cross-reference to `agent-teams` skill added with the "if present" hedge for portability.
- ✅ Frontmatter triggers include both git-native phrasing and Claude Code phrasing.

### Expected impact

- Users asking "how do I run parallel Claude Code sessions?" now land on this skill and find the native `--worktree` path with full context.
- Users spinning up subagents for parallel work understand the `isolation: worktree` frontmatter option.
- Consumers in non-pnpm or non-Node projects no longer hit a contradiction between their stack and the "ALWAYS run `pnpm install`" rule.
- Non-git VCS users (SVN/Perforce/Hg) know the `WorktreeCreate` hook is the supported escape hatch.
- The skill works unchanged in any Claude Code project — no BuildTurbo-specific language remains.

### Deferred / follow-ups

- Consider adding a `references/hooks-examples.md` with fuller `WorktreeCreate` / `WorktreeRemove` hook scripts (seeding `.env`, running installers, warming caches, integrating with SVN/Perforce) if users report needing more than the inline example.
- Cross-link from the `agent-teams` skill's "Parallel Batch Mode" / "Team-Orchestrated Parallel Evolution" sections back to this skill's subagent worktree section for bidirectional discoverability.

---

## 2026-04-01 — Initial creation

### Changes made
- Created comprehensive git-worktree skill from official git-scm.com documentation and advanced web research
- Covers: core concepts, all 8 commands (add/list/lock/move/prune/remove/repair/unlock), ref sharing rules, per-worktree config, hook behavior
- 7 workflow patterns: emergency hotfix, PR review, bisect isolation, bare repo pattern, sparse checkout combo, agent/subagent isolation, CI/CD runner optimization
- Performance section: fsmonitor, preloadIndex, untrackedCache, sparse index, pnpm disk savings, filesystem limits, build cache sharing
- Pitfalls & dangers table: 7 critical mistakes with consequences and prevention
- Submodule limitations documented with workarounds
- 7 common issues with step-by-step fixes
- Useful command combinations for scripting and maintenance
- Cross-worktree ref access patterns

### Expected impact
- Full worktree lifecycle is documented from creation to cleanup
- Bare repo pattern enables clean multi-branch workspaces without a "main" worktree
- Sparse checkout + worktree combination unlocks monorepo efficiency for large codebases
- Agent isolation pattern supports safe parallel AI-driven development
- Pitfalls section prevents the most common data-loss and corruption scenarios
