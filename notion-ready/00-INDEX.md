# Notion-Ready ML Resources
*Copy each page individually to Notion*

---

## Quick Start (Start Here)

| File | Purpose | Size |
|------|---------|------|
| **QUICK_START_CARD.md** | 1-page reference | ~50 lines |

---

## Modular Pages

| # | File | Purpose |
|---|------|---------|
| 01 | KICKOFF-PROMPT.md | Exact prompt to start projects |
| 02 | LEAKAGE-CHECKLIST.md | Prevent data leakage |
| 03 | SUBAGENT-REFERENCE.md | When to use each agent |
| 04 | M3-OPTIMIZATION.md | Speed up training |
| 05 | SUBAGENT-CONFIGS.md | Copy-paste JSON configs |

---

## How to Use

### For Notion
1. Create a new page in Notion
2. Open the .md file
3. Select all (Cmd+A)
4. Paste into Notion (Cmd+V)
5. Notion auto-formats markdown

### For New Projects
1. Copy `QUICK_START_CARD.md` to project root
2. Copy subagent JSONs to `.claude/subagents/`
3. Use `KICKOFF-PROMPT.md` to start

---

## The Essentials

If you only copy ONE thing:

```
BEFORE training → Run pre-training-auditor
IF F1 > 1.5x benchmark → STOP and audit
AFTER training → Run model-validator
```

---

## Full Documents (If Needed)

The complete references are in project root:
- `ML_PROJECT_BLUEPRINT.md` - Full 800+ line guide
- `PROJECT_KICKOFF_PROMPT.md` - Complete setup guide

These are too big for Notion but useful as local reference.
