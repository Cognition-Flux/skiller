# Git History Learning Patterns

Techniques for extracting evolution lessons from git history. Use these during Step 1b (git mining) and Step 2 (git-based signals) for exploratory and deep recursive evolutions.

## Core Principle

Git history is a record of **what was tried, what worked, and what was abandoned**. CHANGELOG.md captures intent; git diffs capture execution. Reading both together reveals where past evolutions succeeded or went off-track.

## Commit Analysis

### Find all commits touching a skill

```bash
# Recent commits (quick overview)
git log --oneline -20 -- .claude/skills/<name>/

# With dates and authors (understand evolution cadence)
git log --format="%h %ad %an: %s" --date=short -20 -- .claude/skills/<name>/

# Full diffs of SKILL.md changes (understand what was actually modified)
git log -p -5 -- .claude/skills/<name>/SKILL.md

# Only commits that added/removed lines matching a pattern
git log -p -S "pattern" -- .claude/skills/<name>/
```

### Understand evolution cadence

| Pattern | Interpretation |
|---------|---------------|
| Frequent small commits (daily/weekly) | Active development, skill is evolving rapidly |
| Cluster of commits then silence | Burst of work then stabilization — probably mature |
| Single large commit | Likely imported or created in one pass — may lack iterative refinement |
| Regular CHANGELOG updates | Well-maintained, evolution discipline followed |

## Diff-Based Learning

### Compare current state to a known-good version

```bash
# What changed since a specific commit (e.g., last known-good state)
git diff <good-commit> -- .claude/skills/<name>/

# What changed since the skill was created (first commit)
git log --oneline --reverse -- .claude/skills/<name>/ | head -1
# Then diff against that first commit SHA
git diff <first-commit> -- .claude/skills/<name>/SKILL.md
```

### Detect churn hotspots

```bash
# Count how many commits touched each file in the skill directory
git log --pretty=format: --name-only -- .claude/skills/<name>/ | sort | uniq -c | sort -rn

# Find sections of SKILL.md that changed most often
# (look for the same line ranges appearing in multiple diffs)
git log -p -- .claude/skills/<name>/SKILL.md | grep "^@@" | sort | uniq -c | sort -rn
```

**Churn hotspot = structural weakness.** If the same section gets patched 3+ times, it needs a redesign, not another patch. Consider:
- Moving the section to a reference file where it can be more detailed
- Restructuring the section's logic flow
- Adding examples that reduce ambiguity

## Revert and Regression Detection

### Find reverted changes

```bash
# Search for "revert" in commit messages
git log --oneline --grep="revert" --grep="undo" --grep="rollback" -- .claude/skills/<name>/

# Compare a reverted commit to its revert to understand what was rejected
git show <original-commit> -- .claude/skills/<name>/
git show <revert-commit> -- .claude/skills/<name>/
```

### Learn from reversions

| What Was Reverted | Lesson |
|------------------|--------|
| Description change → skill stopped triggering | Trigger phrases are fragile — test before committing |
| New section added → skill became too verbose | The section belongs in `references/`, not SKILL.md |
| Structural reorganization → steps got skipped | Structure changes affect execution order — preserve step numbering |
| Error handling added → false positives | Error handling was too aggressive — narrow the conditions |

## Cross-Branch Comparison

### Find branches that modified the same skill

```bash
# List remote branches that touched the skill
git log --all --oneline -- .claude/skills/<name>/ | head -20

# See which branches have different versions
git branch -r --contains $(git log --format=%H -1 -- .claude/skills/<name>/)

# Compare the skill across two branches
git diff main..other-branch -- .claude/skills/<name>/
git diff main..other-branch -- .claude/skills/<name>/SKILL.md
```

### Extract cross-branch lessons

When multiple branches have different versions of a skill:

1. **Read both versions** — understand the different approaches
2. **Identify what each branch added** that the other lacks
3. **Check which branch is more recent** and whether it incorporates the other's changes
4. **Cherry-pick the best elements** from each — don't just pick one wholesale

## PR Review Mining

### Find PRs that modified the skill

```bash
# Find merge commits that included skill changes
git log --oneline --merges -- .claude/skills/<name>/ | head -5

# Extract PR numbers from merge commit messages (GitHub format)
git log --oneline --merges -- .claude/skills/<name>/ | grep -oP '#\d+'
```

### Read PR comments for insights

```bash
# After extracting PR number, read review comments
gh api repos/OWNER/REPO/pulls/<PR_NUM>/comments --jq '.[] | {user: .user.login, body: .body[:300], path}'

# Read review decisions
gh api repos/OWNER/REPO/pulls/<PR_NUM>/reviews --jq '.[] | {user: .user.login, state, body: .body[:200]}'
```

**PR reviews contain gold:**
- Rejected approaches (don't repeat them)
- Reviewer insights about edge cases
- Design decisions that aren't in the code
- Scope boundaries that were negotiated

## Conversation Context Integration

Git history is one input. The current conversation is another. Combine them:

| Source | What It Tells You | Priority |
|--------|------------------|----------|
| **User's current prompt** | What matters right now | Highest — drives the evolution direction |
| **Conversation history** | What was tried in this session, what failed | High — immediate context |
| **Git history** | What was tried before, structural patterns | Medium — historical context |
| **CHANGELOG.md** | Intent behind past changes | Medium — complements git diffs |
| **PR reviews** | External perspectives, rejected ideas | Lower — supplementary |

**Conflict resolution:** When sources disagree:
- User feedback wins on **what to prioritize**
- Git history wins on **what not to repeat**
- Conversation context wins on **how to approach** the current change

## Quick Reference: Git Commands by Signal

| Signal to Investigate | Command |
|----------------------|---------|
| What changed recently | `git log --oneline -10 -- .claude/skills/<name>/` |
| How a specific section evolved | `git log -p -S "section heading" -- .claude/skills/<name>/SKILL.md` |
| Who changed what | `git blame .claude/skills/<name>/SKILL.md` |
| Was something reverted | `git log --oneline --grep="revert" -- .claude/skills/<name>/` |
| How does this branch differ from main | `git diff main -- .claude/skills/<name>/` |
| What's in other branches | `git log --all --oneline -- .claude/skills/<name>/` |
| How often is this skill touched | `git log --format="%ad" --date=short -- .claude/skills/<name>/ \| uniq -c` |
| PR feedback on past changes | `git log --merges --oneline -- .claude/skills/<name>/` then `gh api` |
