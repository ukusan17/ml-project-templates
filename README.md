# ML Project Templates & Learning Resources

A comprehensive collection of machine learning project templates, guides, **specialized AI agents**, and lessons learned from building production ML systems with Claude Code.

## What's Inside

This repository contains:
- **Battle-tested documentation** from a real ML project (88.9% F1 leaked → 39.6% F1 legitimate)
- **15 specialized Claude Code agents** for ML pipelines, code review, and governance
- **Reusable templates** for starting new ML projects

### Quick Navigation

| Need | Go To |
|------|-------|
| Starting a new ML project | [`core-guides/PROJECT_KICKOFF_PROMPT.md`](core-guides/PROJECT_KICKOFF_PROMPT.md) |
| Avoiding data leakage | [`core-guides/LESSONS_LEARNED.md`](core-guides/LESSONS_LEARNED.md) |
| Claude Code ML prompts | [`core-guides/CLAUDE_CODE_ML_TEMPLATES.md`](core-guides/CLAUDE_CODE_ML_TEMPLATES.md) |
| Complete project blueprint | [`core-guides/ML_PROJECT_BLUEPRINT.md`](core-guides/ML_PROJECT_BLUEPRINT.md) |
| Quick reference card | [`workflow-templates/QUICK_START_CARD.md`](workflow-templates/QUICK_START_CARD.md) |
| **ML Agents** | [`agents/`](agents/) - 15 specialized agents |
| **Agent Registry** | [`agent-registry.md`](agent-registry.md) - Quality scores |

---

## Repository Structure

```
ml-project-templates/
├── agents/                         # 15 Specialized Claude Code Agents
│   ├── ml-pipeline-architect.md    # Orchestrates complete ML pipelines
│   ├── ml-pipeline-validator.md    # Data leakage detection, quality gates
│   ├── ml-data-engineer.md         # ETL, feature engineering
│   ├── ml-experiment-tracker.md    # MLflow tracking, reproducibility
│   ├── ml-algorithm-selector.md    # Algorithm selection & benchmarking
│   ├── ml-hyperparameter-optimizer.md  # Bayesian tuning with Optuna
│   ├── mlops-deployer.md           # CI/CD, containerization
│   ├── ml-model-monitor.md         # Drift detection, alerting
│   ├── ml-fairness-auditor.md      # Bias detection, SHAP, model cards
│   ├── ml-security-auditor.md      # PII detection, compliance
│   ├── senior-code-reviewer.md     # Production code review
│   ├── agent-architect.md          # Improves other agents
│   ├── agent-reviewer.md           # Quality scoring (50-point rubric)
│   ├── blueprint-ui-designer.md    # Blueprint.js UI design
│   └── ui-ux-design-reviewer.md    # Accessibility, responsive design
│
├── commands/                       # Slash commands for Claude Code
│   └── improve-agent.md            # Auto-improve agents to 90% quality
│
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
├── notion-templates/               # Detailed workflow templates
├── claude-md-context/              # CLAUDE.md context files
└── agent-registry.md               # Agent quality scores & tracking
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

## Using the Agents

### Quick Install

Copy agents to your Claude Code config:

```bash
# Copy agents to Claude Code
cp -r agents/ ~/.claude/agents/
cp -r commands/ ~/.claude/commands/

# Restart Claude Code - agents are now available
```

### Agent Catalog

| Category | Agent | Purpose | Score |
|----------|-------|---------|-------|
| **ML Pipeline** | ml-pipeline-architect | Orchestrates complete ML pipelines | 8.7 |
| | ml-pipeline-validator | Data leakage detection, quality gates | 8.7 |
| | ml-data-engineer | ETL, feature engineering, profiling | 8.5 |
| | ml-experiment-tracker | MLflow tracking, reproducibility | 8.0 |
| | ml-algorithm-selector | Algorithm selection & benchmarking | - |
| | ml-hyperparameter-optimizer | Bayesian tuning with Optuna | - |
| **MLOps** | mlops-deployer | CI/CD, containerization, deployment | 8.5 |
| | ml-model-monitor | Drift detection, alerting, retraining | 8.5 |
| **Governance** | ml-fairness-auditor | Bias detection, SHAP, model cards | 8.3 |
| | ml-security-auditor | PII detection, compliance | 8.7 |
| **Code Quality** | senior-code-reviewer | Production code review & fixes | 8.8 |
| **Meta** | agent-architect | Critiques & improves other agents | 8.3 |
| | agent-reviewer | Quality scoring (50-point rubric) | - |
| **UI/UX** | blueprint-ui-designer | Blueprint.js interface design | 7.8 |
| | ui-ux-design-reviewer | Accessibility, responsive design | 8.0 |

### Usage Examples

```
User: "Build a model to predict customer churn"
→ Claude uses ml-pipeline-architect to design the pipeline

User: "Check this code for production readiness"
→ Claude uses senior-code-reviewer to analyze and fix

User: "Create features for user purchase behavior"
→ Claude uses ml-data-engineer with validation
```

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
