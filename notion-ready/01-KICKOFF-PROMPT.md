# ML Project Kickoff Prompt
*Copy this prompt when starting ANY new ML project*

---

```
I'm starting a new ML project: [BRIEF DESCRIPTION]

BEFORE we write any code:

1. **Research benchmarks** for this task type
   - Search Kaggle competitions
   - Find published paper results
   - Document: "Expected F1 is X-Y%"

2. **Calculate naive baselines**
   - Predict ALL positive: F1 = ?
   - Predict NONE positive: F1 = ?
   - Predict RANDOM: F1 = ?

3. **Set suspicious threshold**
   - If F1 > 1.5x benchmark → investigate leakage

4. **Create CLAUDE.md** with:
   - Task definition (1 paragraph)
   - Banned feature patterns
   - Required split strategy

RULES I MUST FOLLOW:
- Run pre-training-auditor BEFORE every training
- Never aggregate target variable into features
- Use temporal/user splits, NOT random
- If F1 > threshold, STOP and audit
- Use debug mode (10% sample) for fast iteration

Hardware: M3 Mac
- n_jobs=-1 for CPU parallelization
- Parquet for fast data loading
- No GPU acceleration for XGBoost/LightGBM

Start with benchmark research.
```

---

## After Benchmarks, Use This

```
Benchmarks found:
- Kaggle winner: [X]%
- Paper baseline: [Y]%
- My suspicious threshold: > [1.5 * X]%

Baselines calculated:
- Predict ALL: [X]%
- Predict NONE: [Y]%
- Predict RANDOM: [Z]%

Now create CLAUDE.md and begin feature engineering.
Invoke pre-training-auditor before ANY model training.
```
