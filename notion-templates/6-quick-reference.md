# Part 6: Quick Reference

## When to Invoke Each Agent

| Agent | Trigger |
|-------|---------|
| `research` | Need deep understanding before starting |
| `planner` | Complex multi-step work ahead |
| `model-validator` | After training ANY model |
| `data-profiler` | New dataset or after transformations |
| `data-security-checker` | Working with user/sensitive data |
| `code-simplifier` | Code works but is messy |
| `ui-agent` | Building dashboards/visualizations |
| `pipeline-debugger` | Something fails unexpectedly |
| `experiment-tracker` | Running multiple experiments |
| `inference-optimizer` | Preparing for production |
| `test-generator` | Need test coverage |
| `drift-detector` | Model in production needs monitoring |
| `doc-generator` | Need formal documentation |

---

## Agent Tool Access

| Agent | Tools |
|-------|-------|
| research | Read, Grep, Glob, WebSearch, WebFetch |
| planner | Read, Grep, Glob |
| model-validator | Read, Grep, Glob, Bash |
| data-profiler | Read, Bash, Glob, Grep, Write |
| data-security-checker | Read, Grep, Glob, Bash |
| code-simplifier | Read, Edit, Write, Bash, Glob, Grep |
| ui-agent | Read, Edit, Write, Bash, Glob, Grep |
| pipeline-debugger | Read, Grep, Glob, Bash |
| experiment-tracker | Read, Write, Glob, Grep, Bash |
| inference-optimizer | Read, Edit, Write, Bash, Glob |
| test-generator | Read, Write, Glob, Grep, Bash |
| drift-detector | Read, Bash, Glob, Grep, Write |
| doc-generator | Read, Write, Glob, Grep |

---

## Model Selection

| Agent | Model | Reason |
|-------|-------|--------|
| research | opus | Deep analysis needs best reasoning |
| planner | opus | Strategic planning needs best reasoning |
| All others | sonnet | Fast, capable for focused tasks |

---

## Setup Checklist

- [ ] Run `setup-claude-ml.sh` in new project
- [ ] Copy agent.json files to `.claude/subagents/[agent]/`
- [ ] Copy command files to `.claude/commands/`
- [ ] Customize root `CLAUDE.md` for project
- [ ] Add data-specific `CLAUDE.md` files as needed
- [ ] Test with `/profile-data` on sample file

---

## All 13 Subagents Summary

### Personal (2)
1. **research** - Deep exploration, web search, codebase analysis
2. **planner** - Strategic planning, task breakdown

### Production - Core (5)
3. **model-validator** - Catches leakage, overfitting, split issues
4. **data-profiler** - Statistical analysis, quality assessment
5. **data-security-checker** - PII detection, credential scanning
6. **code-simplifier** - Refactoring, DRY, Pythonic code
7. **ui-agent** - Dashboards, visualizations, accessibility

### Production - Advanced (6)
8. **pipeline-debugger** - Diagnoses failures, traces data flow
9. **experiment-tracker** - Records experiments, ensures reproducibility
10. **inference-optimizer** - Speed/memory optimization for production
11. **test-generator** - Creates ML-specific tests
12. **drift-detector** - Monitors data/concept drift
13. **doc-generator** - Model cards, data dictionaries, pipeline docs
