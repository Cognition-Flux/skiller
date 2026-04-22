# Self-Evolution Framework

Design principles for evolving skills, agents, and memory.

## The Core Loop

1. **What should happen** — the skill's expected behavior (from audit)
2. **What actually happened** — observed behavior (from feedback)
3. **The gap** — difference between expected and actual (diagnosis)
4. **Smallest fix** — surgical edit that closes the gap (apply)
5. **Verify** — did the fix actually work? (test)

**Key rule:** Make the **minimum edit** that closes the gap. The <=30-line surgical discipline enforces this balance.

## Five Design Principles

### 1. Self-Contained Units
Each skill, agent, and memory file has a clear boundary. When evolving one unit, prefer changes inside its boundary. Changes that cross boundaries require a co-evolution sweep.

### 2. Fix at the Smallest Scale

| Scale | Component | Speed |
|-------|-----------|-------|
| 1. Micro | Memory entries | Fastest — every session |
| 2. Meso | Individual skills | Medium — per evolution cycle |
| 3. Macro | Agents | Slower — affects multiple skills |
| 4. Meta | Ecosystem (CLAUDE.md) | Slowest — affects everything |

A memory entry is better than a skill change. A skill change is better than an agent restructure.

### 3. Failures Make the System Stronger
Each failure case captured makes the system more robust. Add error handling and edge cases greedily — each one strengthens the skill. But keep the core workflow steps narrow and stable.

### 4. Constraints Are Features

| Constraint | What It Forces |
|-----------|---------------|
| Context window limit | Progressive disclosure |
| 5,000-word SKILL.md limit | Separation of concerns |
| <=30-line surgical edits | Stability |
| MEMORY.md 200-line truncation | Distillation |
| Agent maxTurns limit | Focus |

### 5. Every Evolution Emits a Signal
Feedback must propagate: CHANGELOG.md (within-skill), MEMORY.md (cross-session), co-evolution sweeps (cross-component), CLAUDE.md (system-wide).

## Measuring Evolution Progress

| Dimension | What It Measures | How to Expand |
|-----------|-----------------|---------------|
| **Breadth** | How many user phrasings recognized | Add trigger phrases, handoff sections |
| **Depth** | How many steps guided reliably | Add workflow steps, concrete examples |
| **Foresight** | How many failure modes predicted | Add error handling, Common Issues |

## Three Evolution Types

1. **Memory Evolution** (fastest, lowest risk) — facts, preferences, pitfalls in MEMORY.md
2. **Skill Evolution** (medium) — workflows, triggers, error handling, examples
3. **Agent Evolution** (slower, higher risk) — descriptions, skill assignments, handoff protocols

## Prioritize by Impact

1. Description (determines if skill loads) — **highest impact**
2. Incorrect instructions — **high impact**
3. Missing error handling — **medium impact**
4. Missing examples — **medium impact**
5. Structural issues — **lower impact**
6. Formatting polish — **lowest impact**
