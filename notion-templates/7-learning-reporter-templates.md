# Part 7: Learning Reporter Templates

## When to Use the Learning Reporter

| Situation | Template Type |
|-----------|---------------|
| Just finished a feature | Quick Summary |
| Fixed a tricky bug | Detailed Report |
| Discovered a useful prompt | Prompt Library Entry |
| End of coding session | Session Recap |
| Made architectural decision | Decision Log |

---

## Invoking the Agent

```
Use the learning-reporter agent to summarize what I just did
```

Or be more specific:
```
Use learning-reporter to create a detailed report about the feature I just built
```

---

## Quick Summary Template

Copy this structure for rapid documentation:

```markdown
# Iteration: [Title]
**Date**: YYYY-MM-DD
**Status**: Completed | In Progress | Blocked

## What Changed
-

## Key Learning
>

## Effective Prompt
```
[paste prompt here]
```

## Next
- [ ]

---
Tags: #project #tech #concept
```

---

## Session Recap Template

Use at the end of a coding session:

```markdown
# Session Recap: [Date]

## Accomplished
- [ ] Task 1
- [ ] Task 2

## Struggled With
-

## Breakthrough Moment
>

## Tomorrow's Starting Point
-

## Prompts to Remember
1.

---
Tags: #session #[project]
```

---

## Decision Log Template

For architectural or design decisions:

```markdown
# Decision: [What was decided]
**Date**: YYYY-MM-DD
**Status**: Decided | Revisiting | Reversed

## Context
[Why this decision was needed]

## Options Considered
| Option | Pros | Cons |
|--------|------|------|
| A | | |
| B | | |

## Decision
[What was chosen and why]

## Consequences
-

## Revisit If
- [Conditions that would change this decision]

---
Tags: #decision #[area]
```

---

## Prompt Library Structure

Organize your prompts in Notion:

```
Prompts/
├── Code Generation/
│   ├── Python/
│   ├── JavaScript/
│   └── SQL/
├── Debugging/
├── Refactoring/
├── Explanation/
├── Review/
└── ML-Specific/
    ├── Feature Engineering/
    ├── Model Training/
    └── Evaluation/
```

---

## Suggested Notion Database Properties

For your learning entries:

| Property | Type | Purpose |
|----------|------|---------|
| Title | Title | Entry name |
| Date | Date | When it happened |
| Type | Select | Summary / Report / Prompt / Decision |
| Project | Select | Which project |
| Tech Stack | Multi-select | Technologies involved |
| Complexity | Select | Low / Medium / High |
| Tags | Multi-select | Searchable keywords |
| Status | Status | Draft / Complete / Archived |

---

## Tips for Building Your Knowledge Base

1. **Be consistent** - Use the same tags across entries
2. **Review weekly** - Skim recent entries to reinforce learning
3. **Link related** - Connect entries that reference each other
4. **Archive, don't delete** - Old learnings can become relevant again
5. **Search before creating** - You might have solved this before

---

## Example Tags

```
#python #javascript #react #sql #ml #debugging
#performance #architecture #api #testing #deployment
#prompt #snippet #gotcha #bestpractice #antipattern
#[project-name] #[client-name]
```
