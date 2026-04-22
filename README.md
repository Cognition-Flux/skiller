# Skiller — Claude Code Skills

A curated collection of four **project-agnostic** Claude Code skills that can be dropped into any repository to level up how Claude Code plans, orchestrates, and evolves.

Each skill is self-contained, anchored to the official Claude Code documentation at [code.claude.com/docs/en](https://code.claude.com/docs/en), and designed to work in any project without modification.

## Install

Copy the skills you want into your project's `.claude/skills/` directory (or into `~/.claude/skills/` to make them available globally):

```bash
# Clone this repo
git clone https://github.com/Cognition-Flux/skiller.git
cd skiller

# Drop skills into a target project
cp -r agent-teams         /path/to/your/project/.claude/skills/
cp -r claude-code-manager /path/to/your/project/.claude/skills/
cp -r evolve-skill        /path/to/your/project/.claude/skills/
cp -r git-worktree        /path/to/your/project/.claude/skills/

# — or — install globally for every Claude Code session on this machine
cp -r agent-teams claude-code-manager evolve-skill git-worktree ~/.claude/skills/
```

Restart your Claude Code session after copying so it picks the new skills up.

## The Four Skills

### 1. `agent-teams` — Spawn & orchestrate parallel Claude Code teams

Turns Claude Code into a **lead agent** that can spawn, coordinate, and communicate with a team of specialist teammates — each one a full independent Claude Code session working in its own git worktree with a shared task list.

- **Default behavior:** when the user doesn't name specific agent types, Claude Code autonomously designs each teammate as a specialist crafted on the fly.
- **Covers:** spawning patterns, mailbox messaging, task dependencies with auto-unblock, file-locked task claims, `TaskCreated` / `TaskCompleted` / `TeammateIdle` hooks, subagent-definition reuse (and the skills/mcpServers frontmatter gotcha), cross-project portability rules.
- **Requires:** Claude Code v2.1.32 or later, `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1`.
- **Triggers on:** "spawn a team", "build a team of agents", "delegate this to a team", "orchestrate parallel agents", "run teammates in parallel".

Official reference: [code.claude.com/docs/en/agent-teams](https://code.claude.com/docs/en/agent-teams)

### 2. `claude-code-manager` — Complete control center for Claude Code

The definitive configuration and customization skill. Everything about how Claude Code runs — settings scopes, permission modes, permission rules, the 25+ lifecycle hook events, skills, plugins, MCP servers, channels, scheduled tasks, sandboxing, statusline, keybindings, voice dictation, output styles, model config, fast mode, memory/CLAUDE.md, environment variables, CLI flags, enterprise/server-managed settings.

- **Covers:** all four configuration scopes (managed/user/project/local), the five Claude Code surfaces (Terminal, VS Code, Desktop, Web, JetBrains), and 21 capability domains including External Integrations & Automation Surfaces (Remote Control, Channels, GitHub Actions, GitLab CI/CD, Slack, Chrome, Agent SDK, Routines).
- **Anchor source of truth:** [code.claude.com/docs/en/overview](https://code.claude.com/docs/en/overview)
- **Triggers on:** "configure claude", "claude code settings", "change permission mode", "set up hooks", "install plugin", "configure MCP", "customize keybindings", "change model", "fast mode", "voice mode", "output style", "sandbox settings", "claude code config", "managed settings", "personalize claude", and ~20 more phrases.

### 3. `evolve-skill` — Recursive self-evolution engine

A meta-skill that evolves any component of the Claude Code system — skills, agents, or memory files — through surgical, traceable improvement cycles. Uses the feedback loop of *what should happen* → *what actually happened* → *smallest fix that closes the gap*.

- **Covers:** four-tier evolution complexity triage (Micro / Targeted / Exploratory / Deep recursive), comprehensive audit checklist, improvement patterns catalog, git-history mining for prior evolution lessons, web-enriched signals for reference-type skills, parallel batch mode for agent-team orchestrated evolution, deep web research integration.
- **Design principles:** NEVER delete and recreate, evolve in place; one small cycle at a time; log every change in the skill's `CHANGELOG.md`; stay under the 5,000-word SKILL.md cap.
- **Triggers on:** "evolve skill", "improve this skill", "audit skill", "self-improvement", "evolve with all you learned".

### 4. `git-worktree` — Complete git worktree + Claude Code parallel-session reference

Everything about `git worktree` for parallel working directories **plus** Claude Code's native `--worktree` / `-w` integration for launching isolated parallel sessions.

- **Covers:** all 11+ worktree operations (add/list/lock/move/prune/remove/repair/unlock), ref-sharing rules, the one-branch-per-worktree rule, 7 workflow patterns (hotfix, PR review, bisect isolation, bare-repo pattern, sparse-checkout combos, agent sandboxing, CI/CD runner reuse), per-worktree config, hook behavior, submodule limitations, performance tuning, and a thorough pitfalls table.
- **Claude Code integration:** `--worktree` flag with `.claude/worktrees/<name>/` auto-location, `worktree-<name>` branch naming, `origin/HEAD` base behavior, subagent worktree isolation via `isolation: worktree` frontmatter, `.worktreeinclude` for copying gitignored files, cleanup behavior (auto-remove if clean, prompt if dirty), `WorktreeCreate` / `WorktreeRemove` hooks, non-git VCS support (SVN/Perforce/Mercurial).
- **Triggers on:** "worktree", "git worktree", "parallel branches", "claude --worktree", "parallel Claude Code sessions", "subagent worktree".

Official reference: [code.claude.com/docs/en/common-workflows#run-parallel-claude-code-sessions-with-git-worktrees](https://code.claude.com/docs/en/common-workflows#run-parallel-claude-code-sessions-with-git-worktrees)

## How the Skills Relate

These four skills compose naturally:

- **`claude-code-manager`** is the configuration substrate — everything about *how Claude Code runs*.
- **`git-worktree`** is the isolation substrate — how parallel Claude sessions and subagents avoid stepping on each other.
- **`agent-teams`** sits on top of both — it spawns teammates (which often run in worktrees) under a coordinated task graph.
- **`evolve-skill`** closes the loop — it evolves the three skills above (and any other skill in your `.claude/skills/`) based on usage feedback.

Together they give you: a fully configurable Claude Code environment (`claude-code-manager`), the primitive for running many Claude sessions in parallel without collisions (`git-worktree`), a team-orchestration layer (`agent-teams`), and a way to continuously refine every piece of it (`evolve-skill`).

## Design Principles

- **Project-agnostic.** Every skill works unchanged in any repository. Project-specific examples use placeholders.
- **Anchored to official docs.** Each skill cites the specific pages at [code.claude.com/docs/en](https://code.claude.com/docs/en) it derives from, and links back to them.
- **Progressive disclosure.** Core instructions live in `SKILL.md` (≤ 5,000 words); detail lives in `references/`.
- **Evolutionary.** Each skill has a `CHANGELOG.md` recording what changed and why. Use `evolve-skill` to keep them current.
- **Self-contained.** No cross-skill hard dependencies. Skills reference each other with soft "if available" fallbacks.

## Usage Examples

```text
# Let Claude Code design a team of specialists for you
"spawn a team of 4 teammates to refactor the auth module — you decide the roles"

# Configure a hook that blocks commits on lint failures
"set up a PostToolUse hook that runs pnpm lint after every Edit"

# Evolve a skill based on what you just observed
"evolve the git-worktree skill with all you learned in this session"

# Launch a parallel Claude Code session in a worktree
claude --worktree feature-auth

# Have subagents work in isolated worktrees
"use worktrees for your agents"
```

## Contributing

This is a mirror of skills actively maintained in a private monorepo. For fixes and improvements, open an issue or PR describing the specific behavior you observed and the change you propose. The `evolve-skill` flow is the recommended way to iterate.

## License

[MIT](LICENSE) © CognitionFlux
