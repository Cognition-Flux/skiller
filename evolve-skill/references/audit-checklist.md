# Comprehensive Skill Audit Checklist

Use this checklist for a thorough evaluation. The quick audit in SKILL.md covers the essentials; this reference covers every dimension.

## 1. Frontmatter Quality (10 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Name format | 1 | kebab-case, no spaces/capitals/underscores, matches folder name |
| Description: WHAT | 2 | Clearly states what the skill does |
| Description: WHEN | 2 | Includes trigger conditions and user phrases |
| Description: length | 1 | Under 1024 characters |
| Description: negative triggers | 1 | Includes "Do NOT use for..." if skill could over-trigger |
| Security | 1 | No XML angle brackets in frontmatter |
| Invocation control | 1 | Correct `disable-model-invocation` / `user-invocable` for the use case |
| Optional fields | 1 | `allowed-tools`, `context`, `agent` set correctly if needed |

## 2. Instruction Quality (10 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Actionability | 2 | Every instruction is concrete |
| Step ordering | 1 | Steps follow a logical sequence with clear dependencies |
| Critical first | 1 | Most important instructions at the top |
| Formatting | 1 | Uses bullets, numbered lists, headers |
| Error handling | 2 | Common Issues section with cause/solution pairs |
| Examples | 2 | At least one concrete example with expected output |
| Completeness | 1 | Covers the full workflow from start to finish |

## 3. Structure Quality (10 points)

| Check | Points | Criteria |
|-------|--------|----------|
| SKILL.md size | 2 | Under 5,000 words |
| Progressive disclosure | 2 | Core in SKILL.md, detail in references/ |
| Reference links | 2 | Supporting files referenced with clear descriptions |
| File organization | 1 | Clean directory: references/, scripts/, assets/ |
| No dead links | 1 | All referenced file paths exist |
| No README.md | 1 | All docs in SKILL.md or references/ |
| No duplicate content | 1 | Same information not repeated across files |

## 4. Consistency Quality (10 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Internal consistency | 2 | Instructions don't contradict each other |
| External consistency | 2 | References to APIs, paths, tools are current |
| Style consistency | 2 | Consistent voice, formatting, terminology |
| CLAUDE.md alignment | 2 | Skill entry in CLAUDE.md matches current description |
| Version alignment | 2 | Version references match current state |
| External doc freshness | 2 | URLs resolve, referenced APIs match current official docs (WebFetch to verify for reference-type skills) |

## 5. Triggering Quality (10 points)

| Check | Points | Criteria |
|-------|--------|----------|
| Obvious triggers | 3 | Skill loads when user asks exactly what it does |
| Paraphrased triggers | 3 | Skill loads on rephrased requests |
| Negative triggers | 2 | Skill does NOT load on unrelated requests |
| Scope boundaries | 2 | Clear delineation from similar skills |

## Overall Score Interpretation

| Total Score | Assessment | Action |
|-------------|------------|--------|
| 40-50 | Excellent | Minor polish only |
| 30-39 | Good | Targeted improvements on weak dimensions |
| 20-29 | Needs work | Multiple dimensions need attention |
| Below 20 | Consider rewrite | May be better to rebuild from scratch (via a skill-creation tool if available) |
