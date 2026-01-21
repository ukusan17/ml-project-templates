# ML Project Templates & Learning Resources

A comprehensive collection of machine learning project templates, guides, and lessons learned from building production ML systems with Claude Code.

## What's Inside

This repository contains battle-tested documentation from a real ML project (Instacart Market Basket Analysis) that went from **88.9% F1 (leaked)** to **39.6% F1 (legitimate, Kaggle benchmark)**.

### Quick Navigation

| Need | Go To |
|------|-------|
| Starting a new ML project | [`core-guides/PROJECT_KICKOFF_PROMPT.md`](core-guides/PROJECT_KICKOFF_PROMPT.md) |
| Avoiding data leakage | [`core-guides/LESSONS_LEARNED.md`](core-guides/LESSONS_LEARNED.md) |
| Claude Code ML prompts | [`core-guides/CLAUDE_CODE_ML_TEMPLATES.md`](core-guides/CLAUDE_CODE_ML_TEMPLATES.md) |
| Complete project blueprint | [`core-guides/ML_PROJECT_BLUEPRINT.md`](core-guides/ML_PROJECT_BLUEPRINT.md) |
| Quick reference card | [`workflow-templates/QUICK_START_CARD.md`](workflow-templates/QUICK_START_CARD.md) |

---

## Repository Structure

```
ml-project-templates/
├── core-guides/                    # Essential ML learning resources
│   ├── LESSONS_LEARNED.md          # Data leakage journey & mistakes
│   ├── ML_PROJECT_BLUEPRINT.md     # Complete project template
│   ├── CLAUDE_CODE_ML_TEMPLATES.md # Claude Code prompts for ML
│   ├── PROJECT_KICKOFF_PROMPT.md   # How to start ML projects
│   └── COMPREHENSIVE_PROJECT_COMPARISON.md  # Two-project analysis
│
├── workflow-templates/             # Workflow guides
│   ├── LEARNING_SUMMARY.md         # Consolidated learnings
│   ├── CLAUDE_CODE_ML_PROMPT_TEMPLATE.md
│   └── QUICK_START_CARD.md         # One-page reference
│
├── notion-ready/                   # Concise reference cards
│   ├── 00-INDEX.md
│   ├── 01-KICKOFF-PROMPT.md
│   ├── 02-LEAKAGE-CHECKLIST.md
│   ├── 03-SUBAGENT-REFERENCE.md
│   ├── 04-M3-OPTIMIZATION.md
│   └── 05-SUBAGENT-CONFIGS.md
│
├── notion-templates/               # Detailed workflow templates
│   ├── 1-setup-script.md
│   ├── 2-personal-agents.md
│   ├── 3-production-agents-core.md
│   ├── 4-production-agents-advanced.md
│   ├── 5-commands-and-claude-md.md
│   ├── 6-quick-reference.md
│   ├── 7-learning-reporter-templates.md
│   ├── ml-best-practices-guide.md
│   └── ml-development-journey.md
│
└── claude-md-context/              # CLAUDE.md context files
    ├── data-processing-CLAUDE.md
    ├── feature-engineering-CLAUDE.md
    └── modeling-CLAUDE.md
```

---

## Key Insights

### The Data Leakage Journey

```
F1 Score Progression:
88.9% → Had direct target encoding (LEAKED)
75.4% → Still had tautological features (LEAKED)
38.75% → Clean model - matches Kaggle benchmark
39.6%  → Final production ensemble
```

### Red Flags Checklist

| Signal | Action |
|--------|--------|
| F1 > 1.5x Kaggle benchmark | STOP - audit for leakage |
| Single feature > 50% importance | Investigate immediately |
| Validation > Training performance | Check data splits |
| Perfect or near-perfect metrics | Almost certainly leaked |

### Instacart F1 Benchmarks

| Score | Interpretation |
|-------|----------------|
| 23% | Predict-all baseline |
| 38-42% | Legitimate model (Kaggle range) |
| > 45% | CHECK FOR LEAKAGE |
| > 60% | ALMOST CERTAINLY LEAKED |
| > 85% | DIRECT TARGET ENCODING |

---

## How to Use These Templates

### Starting a New ML Project

1. **Read** `core-guides/PROJECT_KICKOFF_PROMPT.md`
2. **Copy** the kickoff prompt to Claude Code
3. **Follow** the checklist in `notion-ready/02-LEAKAGE-CHECKLIST.md`
4. **Reference** `core-guides/LESSONS_LEARNED.md` when metrics seem too good

### Setting Up CLAUDE.md Files

Copy the context files from `claude-md-context/` to your project:

```bash
mkdir -p data-processing feature-engineering modeling
cp claude-md-context/data-processing-CLAUDE.md data-processing/CLAUDE.md
cp claude-md-context/feature-engineering-CLAUDE.md feature-engineering/CLAUDE.md
cp claude-md-context/modeling-CLAUDE.md modeling/CLAUDE.md
```

### Quick Reference

Print or bookmark `workflow-templates/QUICK_START_CARD.md` for a one-page reference.

---

## Origin

These resources were developed during an Instacart Market Basket Analysis project using:
- **Claude Code** (Anthropic's CLI for Claude)
- **XGBoost / LightGBM** for modeling
- **Python / Pandas** for data processing

The project comparison (`COMPREHENSIVE_PROJECT_COMPARISON.md`) analyzes two independent implementations of the same ML challenge.

---

## License

MIT License - Feel free to use, modify, and share.

---

## Contributing

Found these helpful? Have improvements?
- Open an issue with suggestions
- Submit a PR with enhancements
- Star the repo if it saved you from data leakage!
