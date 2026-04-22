---
name: git-worktree
description: Complete git worktree reference — parallel working directories, bare repo patterns, sparse checkout combos, bisect isolation, CI/CD integration, agent sandboxing, hook behavior, submodule interaction, per-worktree config, performance tuning, and troubleshooting. Also covers Claude Code's native `--worktree` / `-w` flag, `.claude/worktrees/` auto-location, subagent worktree isolation, `.worktreeinclude`, `WorktreeCreate`/`WorktreeRemove` hooks, and non-git VCS support. Use when user mentions "worktree", "git worktree", "parallel branches", "multiple working directories", "bare repo worktree", "worktree add", "worktree remove", "worktree list", "worktree prune", "worktree repair", "worktree lock", "isolated checkout", "claude --worktree", "claude worktree", "parallel Claude Code sessions", "parallel claude sessions", "subagent worktree", or wants to work on multiple branches simultaneously.
---

# Git Worktree — Complete Reference

Manage multiple working trees attached to the same repository. Each worktree has its own HEAD, index, and working directory while sharing the object database, refs, and config.

## Scope & Portability

This skill is **cross-project agnostic** — it documents Git worktree mechanics and Claude Code's native worktree integration that apply to any repository. Project-specific package paths in examples (e.g., `packages/api`, `apps/web`) are **placeholders** — substitute your own monorepo layout. The skill does not assume a specific package manager or build tool; where examples use `pnpm`/`turbo`, treat them as illustrative for the Node.js monorepo case and swap in your equivalents (`npm`/`yarn`/`bun`/`cargo`/`go`/`poetry`/etc.).

## Important Rules

- **NEVER create worktrees inside the repo directory** — always use sibling paths (`../feature-branch`, not `./feature-branch`). Nested worktrees cause recursive Git confusion. *(Exception: Claude Code's `--worktree` flag creates worktrees under `.claude/worktrees/<name>/` which is a supported special case — gitignore that path.)*
- **NEVER `rm -rf` a worktree** — always use `git worktree remove`. Manual deletion leaves stale entries in `.git/worktrees/` that block future operations.
- **NEVER force-checkout the same branch in two worktrees** — `--force` bypasses the safety lock but concurrent writes corrupt state.
- **NEVER move a worktree manually** — use `git worktree move`, or run `git worktree repair` after manual moves.
- **ALWAYS `git worktree prune`** after any unexpected worktree state — it's safe and idempotent.
- **ALWAYS reinstall project dependencies** in each new worktree — dependency directories (`node_modules/`, `.venv/`, `target/`, `vendor/`) are NOT shared between worktrees. Run the project's standard install command (`pnpm install`, `npm install`, `yarn install`, `bun install`, `pip install`, `cargo build`, `go mod download`, etc.) once per new worktree.

---

## Quick Reference

| Operation | Command | Notes |
|-----------|---------|-------|
| Add worktree | `git worktree add <path> [branch]` | Branch auto-created from `basename <path>` if omitted |
| Add with new branch | `git worktree add -b <branch> <path> [start-point]` | Like `git checkout -b` + worktree |
| Add detached HEAD | `git worktree add -d <path> [commit]` | Throwaway testing/experiments |
| Add without checkout | `git worktree add --no-checkout <path> <branch>` | For sparse-checkout setup |
| Add orphan branch | `git worktree add --orphan -b <branch> <path>` | Empty tree, no parent commit |
| Add + lock | `git worktree add --lock <path> <branch>` | Atomic add+lock (no race) |
| List all | `git worktree list [-v]` | `-v` shows lock/prune reasons |
| List (scripting) | `git worktree list --porcelain [-z]` | Machine-parseable output |
| Remove | `git worktree remove <path>` | Refuses if unclean (safety) |
| Force remove | `git worktree remove -f <path>` | Deletes uncommitted work! |
| Move | `git worktree move <old-path> <new-path>` | Cannot move worktrees with submodules |
| Lock | `git worktree lock [--reason <msg>] <path>` | Prevents auto-pruning |
| Unlock | `git worktree unlock <path>` | Re-enables pruning |
| Prune stale | `git worktree prune [-n] [-v]` | `-n` = dry run, `-v` = verbose |
| Prune with expiry | `git worktree prune --expire 30.days.ago` | Only prune entries older than threshold |
| Repair links | `git worktree repair [<path>...]` | Fix broken connections after manual moves |

---

## Core Concepts

### How Worktrees Work Internally

```
project/
├── .git/                          # Main repository
│   ├── objects/                   # SHARED — single object database
│   ├── refs/                      # SHARED — branch/tag refs
│   ├── config                     # SHARED — repository config
│   ├── hooks/                     # SHARED — hooks apply to ALL worktrees
│   └── worktrees/                 # Admin directory for linked worktrees
│       ├── feature-x/
│       │   ├── HEAD               # Per-worktree HEAD
│       │   ├── index              # Per-worktree staging area
│       │   ├── gitdir             # Points back to linked worktree path
│       │   ├── locked             # Present if worktree is locked
│       │   └── config.worktree    # Per-worktree config (if enabled)
│       └── hotfix/
│           ├── HEAD
│           ├── index
│           └── gitdir
├── (working files)                # Main worktree
```

```
../feature-x/
├── .git                           # TEXT FILE (not directory!) → points to main .git/worktrees/feature-x
├── src/                           # Independent working directory
└── package.json
```

### Ref Sharing Rules

| Ref Type | Shared? | Implication |
|----------|---------|-------------|
| `refs/heads/*` (branches) | Yes | Creating a branch in one worktree is visible in all |
| `refs/tags/*` | Yes | Tags are global |
| `refs/remotes/*` | Yes | `git fetch` in any worktree updates all |
| `refs/stash` | Yes | `git stash` in one worktree is visible in all others |
| `HEAD` | **No** | Each worktree tracks its own checked-out commit |
| `refs/bisect/*` | **No** | Bisect state is isolated per worktree |
| `refs/worktree/*` | **No** | Per-worktree namespace for custom refs |
| `refs/rewritten/*` | **No** | Rebase rewritten refs are per-worktree |
| `MERGE_HEAD`, `REBASE_HEAD` | **No** | Merge/rebase operations are per-worktree |
| Index (staging area) | **No** | Each worktree has its own staging area |

### The One-Branch-Per-Worktree Rule

A branch can only be checked out in ONE worktree at a time. This prevents concurrent modifications to the same branch from different directories:

```bash
# Main worktree has `main` checked out
$ git worktree add ../feature main
fatal: 'main' is already checked out at '/path/to/project'

# Solutions:
git worktree add -d ../test-main main    # Detached HEAD (read-only intent)
git worktree add -b new-feat ../feat     # New branch from current HEAD
git worktree add ../feat origin/feat     # Track remote branch (creates local)
```

---

## Workflows

### 1. Emergency Hotfix (Interrupt-Driven Development)

You're mid-feature when a critical bug is reported. Don't stash — use a worktree:

```bash
# Create worktree from main for the hotfix
git worktree add -b hotfix/critical-bug ../hotfix main

# Work in the hotfix worktree
cd ../hotfix
# ... fix the bug ...
git add -A && git commit -m "fix: critical production bug"
git push -u origin hotfix/critical-bug

# Return to your feature work (untouched)
cd ../project
# ... continue where you left off ...

# Clean up after hotfix is merged
git worktree remove ../hotfix
git branch -d hotfix/critical-bug
```

### 2. PR Review Without Context Switching

Review a colleague's PR without touching your working directory:

```bash
# Create a dedicated review worktree (detached HEAD)
git fetch origin pull/2842/head:pr-2842
git worktree add -d ../review-2842 pr-2842

# Review in isolation
cd ../review-2842
pnpm install                    # Node.js projects need their own install
pnpm test                       # Run tests against the PR
git diff main...HEAD --stat     # See what changed

# Clean up
cd ../project
git worktree remove ../review-2842
git branch -D pr-2842
```

### 3. Git Bisect in Isolation

Find a regression without disturbing your current work:

```bash
# Create isolated bisect worktree
git worktree add -d ../bisect-debug HEAD
cd ../bisect-debug

# Bisect is per-worktree — won't affect main worktree
git bisect start
git bisect bad HEAD
git bisect good v2.1.0

# Automated bisect with a test script
git bisect run ./scripts/test-regression.sh

# Record the result, clean up
git bisect reset
cd ../project
git worktree remove ../bisect-debug
```

**Key insight:** `refs/bisect/*` is per-worktree, so bisect state is completely isolated. You can bisect in one worktree while developing in another.

### 4. Bare Repository Pattern (Multi-Branch Workspace)

For projects where you frequently switch between many branches, the bare repo pattern eliminates the concept of a "main" worktree:

```bash
# Step 1: Create bare clone
mkdir my-project && cd my-project
git clone --bare git@github.com:user/repo.git .bare

# Step 2: Create .git pointer file
echo "gitdir: ./.bare" > .git

# Step 3: Fix fetch refspec (bare clones don't set this)
git config remote.origin.fetch '+refs/heads/*:refs/remotes/origin/*'
git fetch origin

# Step 4: Add worktrees for each branch you need
git worktree add main
git worktree add develop origin/develop
git worktree add feature-auth origin/feature-auth
```

**Result:**
```
my-project/
├── .bare/              # Shared object database
├── .git                # Pointer file → .bare/
├── main/               # Worktree: main branch
├── develop/            # Worktree: develop branch
└── feature-auth/       # Worktree: feature branch
```

**Benefits:**
- No "default" worktree cluttering the project root
- Each branch is a clean, equal-status directory
- Single object store — minimal disk usage
- Perfect for multi-version documentation, release management

### 5. Sparse Checkout + Worktree (Large Monorepo)

Combine worktrees with sparse checkout for monorepo efficiency:

```bash
# Create worktree WITHOUT checking out files
git worktree add --no-checkout ../api-work feature-api

# Configure sparse checkout in the new worktree
cd ../api-work
git sparse-checkout init --cone
git sparse-checkout set <path/to/subpackage-1> <path/to/subpackage-2> <path/to/subpackage-3>
git checkout

# Result: only the selected paths are materialized, rest excluded
# git status, git add — all dramatically faster
```

**Monorepo team pattern** (substitute the paths for your project's actual layout):
```bash
# Backend engineer — check out only the backend packages
git worktree add --no-checkout ../backend backend-feature
cd ../backend && git sparse-checkout init --cone
git sparse-checkout set <backend-app> <backend-packages>...

# Frontend engineer — check out only the frontend packages
git worktree add --no-checkout ../frontend frontend-feature
cd ../frontend && git sparse-checkout init --cone
git sparse-checkout set <frontend-app> <ui-packages>...
```

**Key details:**
- `--no-checkout` is critical — gives control before files materialize
- Each worktree has independent sparse-checkout config
- Cone mode (recommended) — only directory paths, much faster matching
- Sparse index (`git sparse-checkout init --cone --sparse-index`) further speeds up `git status`

### 6. Agent/Subagent Isolation

Claude Code and similar AI tools use worktrees for safe parallel execution:

```bash
# Create isolated worktree for an agent task
git worktree add -b agent/task-123 ../agent-task-123 HEAD

# Agent works in complete isolation
cd ../agent-task-123
# ... make changes, run tests ...
git add -A && git commit -m "Agent: complete task 123"

# Merge results back (from main worktree)
cd ../project
git merge agent/task-123

# Clean up
git worktree remove ../agent-task-123
git branch -d agent/task-123
```

**Why worktrees for agents:**
- No conflicts between parallel agents (separate working directories + indices)
- Shared object database means instant branching (no clone overhead)
- Each agent's tests reflect only that agent's changes against a clean baseline
- 5 parallel agents reduce task duration by 4-5x vs serial

### 7. CI/CD Self-Hosted Runner Optimization

Reuse the shared object database across CI jobs:

```bash
# One-time setup on the runner
git clone --bare https://github.com/org/repo.git /opt/ci/repo.bare

# Per-job: create a worktree (fast — no network, no full clone)
JOB_DIR="/opt/ci/jobs/$CI_JOB_ID"
git -C /opt/ci/repo.bare fetch origin
git -C /opt/ci/repo.bare worktree add "$JOB_DIR" "$CI_COMMIT_SHA" --detach

# Run the job
cd "$JOB_DIR"
<install-deps> && <run-tests>   # e.g. pnpm install && pnpm test

# Cleanup
git -C /opt/ci/repo.bare worktree remove "$JOB_DIR"
```

---

## Run Parallel Claude Code Sessions with Git Worktrees

Claude Code has native support for spinning up isolated worktrees so multiple parallel sessions can work in the same repo without colliding. The native path wraps the same underlying `git worktree` mechanics documented above but adds auto-location, branch naming, and cleanup automation. Official reference: [common-workflows — Run parallel Claude Code sessions with Git worktrees](https://code.claude.com/docs/en/common-workflows#run-parallel-claude-code-sessions-with-git-worktrees).

### When to Use This (vs Manual Worktrees)

| Scenario | Use native `--worktree` | Use manual `git worktree` |
|----------|------------------------|---------------------------|
| Spawning an isolated Claude session on a new task | ✅ | |
| Letting a subagent work in parallel without touching main | ✅ | |
| Desktop app "sessions in parallel" feature | ✅ (handled for you) | |
| You want a specific existing branch checked out | | ✅ |
| You want the worktree *outside* the repo directory | | ✅ |
| Non-git VCS (SVN, Perforce, Mercurial) | ✅ with `WorktreeCreate` hook | |
| Hotfix / PR-review workflows that are human-driven | | ✅ |

### The `--worktree` / `-w` Flag

```bash
# Create a worktree and launch Claude in it
# Creates: <repo>/.claude/worktrees/feature-auth/ on branch worktree-feature-auth
claude --worktree feature-auth

# Short form
claude -w bugfix-123

# Omit the name — Claude generates one (e.g., "bright-running-fox")
claude --worktree
```

**Defaults set by the flag:**
- Worktree path: `<repo>/.claude/worktrees/<name>/`
- Branch name: `worktree-<name>` (always prefixed)
- Base: branch pointed to by `origin/HEAD` (typically `origin/main` or `origin/master`)

**You can also ask Claude mid-session** — "work in a worktree" or "start a worktree" — and it will create one via the same mechanism.

### Refresh the Default Branch Reference

`origin/HEAD` is a local `.git` reference set at clone time. If the remote's default branch changes (e.g., `master` → `main` on GitHub/GitLab), your local reference becomes stale and new worktrees will branch off the old default. Refresh with:

```bash
# Re-sync origin/HEAD with whatever the remote currently considers default
git remote set-head origin -a

# Or pin it to a specific branch explicitly
git remote set-head origin your-branch-name
```

This command only touches your local `.git/`; nothing on the remote server changes. For full control per invocation (e.g., branching from a specific tag or commit), use the `WorktreeCreate` hook described below.

### Subagent Worktree Isolation

Subagents spawned via the `Agent` tool can also use worktree isolation, letting multiple subagents work in parallel without conflicts.

**Ask Claude directly:**
```
"use worktrees for your agents"
"spawn the researcher and the implementer in parallel worktrees"
```

**Or configure it in a custom subagent's frontmatter:**
```yaml
---
name: parallel-reviewer
description: Reviews PRs in isolation from the main session
isolation: worktree
---
```

When `isolation: worktree` is set, every invocation of that subagent gets its own `.claude/worktrees/<generated-name>/` checkout. If the subagent finishes **without making changes**, its worktree is cleaned up automatically.

For multi-agent orchestration patterns beyond single-subagent isolation, see the companion `agent-teams` skill if present, or [code.claude.com/docs/en/agent-teams](https://code.claude.com/docs/en/agent-teams).

### Copy Gitignored Files into New Worktrees (`.worktreeinclude`)

Git worktrees are fresh checkouts, so gitignored files like `.env`, `.env.local`, or local config files are **not** copied from the parent. Declare them in a `.worktreeinclude` file at the repo root to have Claude Code copy them automatically on worktree creation:

```text
# .worktreeinclude  (uses .gitignore syntax)
.env
.env.local
config/secrets.json
.vscode/settings.json
```

**Rules:**
- Uses `.gitignore` syntax (glob patterns)
- Only files that match a pattern **AND** are gitignored get copied (prevents duplicating tracked files)
- Applies to `--worktree` invocations, subagent worktrees, and Desktop parallel sessions
- Does **NOT** apply when using a `WorktreeCreate` hook — copy the files inside your hook script instead

### Cleanup Behavior

When a Claude session exits a worktree it created:

| Worktree state | Behavior |
|----------------|----------|
| No changes, no commits | Worktree and its `worktree-<name>` branch are **removed automatically** |
| Uncommitted changes OR commits | Claude **prompts** — keep (preserve directory + branch for later) or remove (deletes everything, including commits) |

**Orphan sweep at startup:**
Subagent worktrees orphaned by a crash or interrupted parallel run are auto-removed on the next Claude startup once older than the `cleanupPeriodDays` setting (default varies — check `/en/settings`). Conditions for auto-sweep:
- No uncommitted changes
- No untracked files
- No unpushed commits

**Worktrees created with `--worktree` (user-facing) are never swept** — those are considered intentional and only cleaned up when you exit their session.

### Customize Creation: `WorktreeCreate` / `WorktreeRemove` Hooks

For full control — custom base branch per invocation, running `fetch` before branching, seeding env files, warming caches, SVN/Perforce/Mercurial integration — configure a `WorktreeCreate` hook in `.claude/settings.json`. The hook **entirely replaces** Claude Code's default `git worktree add` logic.

```json
{
  "hooks": {
    "WorktreeCreate": [
      {
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/create-worktree.sh"
          }
        ]
      }
    ],
    "WorktreeRemove": [
      {
        "hooks": [
          {
            "type": "command",
            "command": ".claude/hooks/remove-worktree.sh"
          }
        ]
      }
    ]
  }
}
```

**Example custom hook** (branch from a specific ref and copy env files):
```bash
#!/bin/bash
# .claude/hooks/create-worktree.sh
INPUT=$(cat)
WORKTREE_PATH=$(echo "$INPUT" | jq -r '.worktree_path')
WORKTREE_NAME=$(echo "$INPUT" | jq -r '.worktree_name')

git fetch origin
git worktree add -b "worktree-$WORKTREE_NAME" "$WORKTREE_PATH" origin/develop

cp .env.local "$WORKTREE_PATH/.env.local" 2>/dev/null || true

exit 0
```

When the hook is configured, `.worktreeinclude` is **not** processed — replicate that logic inside the hook if you still need it.

### Non-Git Version Control Support

`--worktree` defaults to Git. For SVN, Perforce, Mercurial, or any other VCS, configure `WorktreeCreate` + `WorktreeRemove` hooks to provide custom creation/cleanup logic. Once the hooks exist, Claude Code uses them whenever `--worktree` is invoked. Copy any local/gitignored config files inside the hook — `.worktreeinclude` is skipped in hook mode.

### Gitignore the Worktree Directory

```
# .gitignore
.claude/worktrees/
```

Without this, every worktree Claude creates appears as an untracked directory in your main worktree's `git status`.

### Quick Reference: Native Flag vs Manual Commands

| Goal | Native Claude Code | Manual Git |
|------|-------------------|-----------|
| New worktree named `X` | `claude --worktree X` | `git worktree add -b worktree-X .claude/worktrees/X origin/HEAD` |
| Random-named worktree | `claude --worktree` | `git worktree add -b worktree-$(openssl rand -hex 4) ../$(openssl rand -hex 4)` |
| Remove clean worktree | auto on session exit | `git worktree remove <path>` |
| Remove worktree with uncommitted work | prompted on session exit | `git worktree remove -f <path>` |
| Branch from a specific ref | `WorktreeCreate` hook | `git worktree add -b <branch> <path> <ref>` |
| Copy `.env` into worktree | `.worktreeinclude` file | manual `cp` |

### Pitfalls Specific to Claude Code Worktrees

| Pitfall | Cause | Fix |
|---------|-------|-----|
| New worktree branches from stale default | `origin/HEAD` is stale | `git remote set-head origin -a` |
| Missing `.env` in worktree | No `.worktreeinclude` file | Add `.worktreeinclude` at repo root |
| `.claude/worktrees/` dirties `git status` | Not gitignored | Add `.claude/worktrees/` to `.gitignore` |
| Hook runs but `.worktreeinclude` ignored | `WorktreeCreate` hook present | Copy files explicitly inside the hook |
| Subagent worktree not cleaned up | Uncommitted changes present | Commit or discard before subagent exits |
| Random-named worktree accumulates | User forgot they created it | Run `git worktree list` + `git worktree remove` manually; increase `cleanupPeriodDays` if orphan sweeps are too lenient |

---

## Configuration

### Per-Worktree Config

By default, all worktrees share `.git/config`. To enable per-worktree overrides:

```bash
# Enable the extension (one-time, affects all worktrees)
git config extensions.worktreeConfig true

# Set config for ONLY the current worktree
git config --worktree core.sparseCheckout true
git config --worktree user.email "work@company.com"

# Per-worktree config stored at:
# .git/worktrees/<id>/config.worktree
```

**What should be per-worktree:**
- `core.sparseCheckout` — different sparse patterns per worktree
- `core.worktree` — must never be shared
- `core.bare` — only if `true`
- `user.email` / `user.name` — if different identities per worktree

### Hook Behavior

Hooks in `.git/hooks/` are **shared across ALL worktrees**. There is no reliable per-worktree hook mechanism.

```bash
# Best practice: use core.hooksPath for shared hooks
git config core.hooksPath .githooks/

# The .githooks/ directory in the repo root is used by ALL worktrees
# This is better than .git/hooks/ because it's version-controlled
```

**Known issue:** The `pre-commit` framework (pre-commit.com) may install hooks into `.git/worktrees/<name>/hooks/` which won't execute. Always verify hooks work in new worktrees.

**`post-checkout` hook:** Fires when `git worktree add` creates a new worktree (unless `--no-checkout`). Receives: previous HEAD, new HEAD, branch flag (1=branch, 0=file).

### Automatic Pruning

Stale worktrees are automatically pruned by `git gc` based on:

```bash
# Default: 3 months
git config gc.worktreePruneExpire "3.months.ago"

# Disable auto-pruning entirely
git config gc.worktreePruneExpire never

# Lock worktrees you want to keep (e.g., on removable media)
git worktree lock --reason "on USB drive" ../portable-work
```

---

## Performance

### Optimization Settings

```bash
# Enable filesystem monitor (massive speedup for large repos)
git config core.useBuiltinFSMonitor true    # Git 2.37+
# OR external fsmonitor daemon
git config core.fsmonitor true

# Parallel index preload
git config core.preloadIndex true

# Untracked file cache
git config core.untrackedCache true

# Sparse index (with sparse-checkout)
git sparse-checkout init --cone --sparse-index
```

### Disk Usage with pnpm

Each worktree needs its own `pnpm install`, but pnpm's content-addressable store hard-links packages:

```bash
# Check shared store location
pnpm store path    # Usually ~/.local/share/pnpm/store/

# Each worktree's node_modules uses hard-links → ~60-80% less disk than npm/yarn
# A 2GB node_modules across 5 worktrees: ~4GB total (not 10GB)
```

### Filesystem Practical Limits

| Filesystem | Comfortable Worktree Count | Notes |
|------------|---------------------------|-------|
| ext4 | 8-12 | Inode ratio constraints |
| XFS | 15-20 | Better for many small files |
| Btrfs | 20+ | CoW benefits shared objects |
| ZFS | 25+ | With proper tuning |
| APFS (macOS) | 15-20 | Clonefile support helps |

### Build Cache Sharing

```bash
# Share Turbo cache across worktrees
ln -s /path/to/main/.turbo ../feature-branch/.turbo

# Share Next.js cache
ln -s /path/to/main/.next/cache ../feature-branch/.next/cache

# Share pnpm store (already global by default)
```

---

## Pitfalls & Dangers

### Critical Mistakes

| Mistake | Consequence | Prevention |
|---------|-------------|------------|
| `rm -rf ../worktree` | Stale `.git/worktrees/` entry blocks branch checkout | Always use `git worktree remove` |
| Worktree inside repo dir | Recursive Git confusion, corrupted state | Always use sibling paths: `../name` |
| `--force` same branch in 2 worktrees | Concurrent writes → corrupted branch | Never do this. Use detached HEAD instead |
| Manual `mv` of worktree | Broken `.git` pointer + broken gitdir backlink | Use `git worktree move` or run `repair` |
| Forgetting `pnpm install` | Missing deps, confusing build errors | Script it: `git worktree add ... && cd ... && pnpm install` |
| Stashing in a worktree | Stash is SHARED — visible in all worktrees | Use commits instead of stashes |
| Editing shared config | Affects ALL worktrees | Enable `extensions.worktreeConfig` for per-worktree settings |

### Submodule Limitations

Git's own docs warn: **"support for submodules is incomplete. It is NOT recommended to make multiple checkouts of a superproject."**

- `git worktree move` fails for worktrees containing submodules
- Each worktree needs separate `git submodule update --init --recursive`
- `git worktree remove` requires `--force` for worktrees with submodules
- When using worktree tools from within a submodule directory, the worktree may be created for the parent repo instead

### IDE / Editor Considerations

- Multiple IDE windows pointing at different worktrees of the same repo can cause resource contention
- Language servers may get confused by shared refs but different working directories
- File watchers across multiple worktrees consume proportionally more system resources
- Solution: close worktree editor windows when not actively needed

---

## Common Issues

### "fatal: '<branch>' is already checked out"

A branch can only be checked out in one worktree at a time:

```bash
# Find which worktree has it
git worktree list

# Options:
git worktree add -d ../test <branch>     # Detached HEAD (read-only)
git worktree add -b new-branch ../work   # New branch instead
git worktree remove ../old-worktree      # Free the branch first
```

### Stale worktree after manual deletion

```bash
# Symptoms: "fatal: '<path>' is a missing but locked worktree"
# or branch appears checked out but worktree doesn't exist

# Fix: prune stale entries
git worktree prune -v

# If locked, unlock first
git worktree unlock <worktree-name>
git worktree prune
```

### "error: failed to delete" on worktree remove

```bash
# Worktree has uncommitted changes
git worktree remove -f ../dirty-worktree    # Force (loses changes!)

# Safer: commit or stash first
cd ../dirty-worktree
git add -A && git commit -m "WIP: save before removing worktree"
cd ../project
git worktree remove ../dirty-worktree
```

### Broken links after moving main worktree

```bash
# After manually moving the main repo directory:
cd /new/location/project
git worktree repair

# If you also moved linked worktrees, specify their new paths:
git worktree repair /new/path/to/worktree1 /new/path/to/worktree2
```

### Hooks not running in linked worktrees

```bash
# Hooks in .git/hooks/ SHOULD apply to all worktrees
# If they don't, check core.hooksPath:
git config core.hooksPath

# Fix: set shared hooks path explicitly
git config core.hooksPath .githooks/

# Verify hooks are executable
ls -la .githooks/
chmod +x .githooks/*
```

### Node.js / pnpm issues in new worktree

```bash
# New worktree has no node_modules
cd ../new-worktree
pnpm install

# If pnpm lockfile conflicts between worktrees:
# Each worktree resolves from the SAME lockfile (shared via git)
# Just run pnpm install — the lockfile is read-only in linked worktrees

# Turbo daemon PID conflicts between worktrees:
rm -f /tmp/turbod/*/turbod.pid
npx turbo daemon start
```

### Porcelain output for scripting

```bash
# Machine-parseable worktree list
git worktree list --porcelain

# With NUL terminators (handles paths with newlines)
git worktree list --porcelain -z

# Example parsing in bash:
git worktree list --porcelain | while IFS= read -r line; do
  case "$line" in
    worktree\ *) echo "Path: ${line#worktree }" ;;
    branch\ *)   echo "Branch: ${line#branch refs/heads/}" ;;
    detached)    echo "(detached HEAD)" ;;
    locked*)     echo "LOCKED: ${line#locked }" ;;
  esac
done
```

---

## Useful Command Combinations

```bash
# One-liner: create worktree + install deps + open editor
git worktree add -b feat/new ../feat && cd ../feat && pnpm install && code .

# List worktrees with branch status
git worktree list | while read path hash branch; do
  echo "$path → $branch ($(git -C "$path" status -s | wc -l) changes)"
done

# Remove ALL linked worktrees (nuclear option)
git worktree list --porcelain | grep '^worktree ' | tail -n +2 | \
  sed 's/^worktree //' | xargs -I{} git worktree remove -f {}

# Find which worktree has a specific branch
git worktree list | grep "feature-branch"

# Create a worktree tracking a remote branch
git worktree add ../pr-review origin/feature-branch

# Prune + list (maintenance combo)
git worktree prune -v && git worktree list -v
```

---

## Cross-Worktree Ref Access

Access refs from one worktree inside another:

```bash
# Access main worktree's HEAD from a linked worktree
git rev-parse main-worktree/HEAD

# Access a linked worktree's HEAD
git rev-parse worktrees/feature-x/HEAD

# Access per-worktree bisect state from another worktree
git rev-parse worktrees/bisect-debug/refs/bisect/good

# ALWAYS use git rev-parse — never read .git/ files directly
```
