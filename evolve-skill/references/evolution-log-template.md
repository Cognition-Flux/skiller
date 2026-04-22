# Evolution Log Template

Append this template to `CHANGELOG.md` inside the skill directory after each evolution cycle.

## Template

```markdown
## [YYYY-MM-DD] - [One-line summary of what changed]

### Signals observed
- [Signal 1: what the user observed or what the audit found]
- [Signal 2: another observation]

### Audit score (before)
| Dimension | Score |
|-----------|-------|
| Frontmatter | N/10 |
| Instructions | N/10 |
| Structure | N/10 |
| Consistency | N/10 |
| Triggering | N/10 |
| **Total** | **N/50** |

### Changes made
- [File]: [Specific change description]
- [File]: [Specific change description]

### Expected impact
- [What should improve: triggering, execution quality, error handling, etc.]

### Performance comparison (optional, for significant evolutions)
```
Before: [messages, tool calls, errors, tokens]
After:  [messages, tool calls, errors, tokens]
```

### Verification plan
- [ ] Trigger test: "[phrase to test]"
- [ ] Negative test: "[phrase that should NOT trigger]"
- [ ] Execution test: run `/skill-name` and verify output
- [ ] Edge case: "[specific scenario that was failing]"
```

## Guidelines

- **One entry per evolution cycle.** Don't batch multiple sessions into one entry.
- **Be specific.** "Improved description" is not useful. "Added 4 trigger phrases based on user's actual phrasing" is.
- **Include the audit score** so you can track improvement over time.
- **Always include verification plan** so the next session knows what to test.
- **Keep it concise.** The log is a reference, not a narrative. Use bullets, not paragraphs.
