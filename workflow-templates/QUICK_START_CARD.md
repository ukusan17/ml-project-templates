# ML PROJECT QUICK START CARD
*Copy this to Notion - fits on one page*

---

## THE 5 GOLDEN RULES

1. **Benchmark BEFORE building** - Know what F1 to expect
2. **If F1 > 1.5x benchmark → STOP** - It's leakage
3. **Never aggregate target into features** - No `mean(reordered)`
4. **Respect temporal ordering** - No random splits on time data
5. **Run pre-training-auditor BEFORE training** - Not after

---

## KICKOFF CHECKLIST (30 min)

```
[ ] Research benchmarks (Kaggle, papers)
[ ] Write 1-paragraph task definition
[ ] Calculate baselines (predict_all, predict_none, predict_random)
[ ] Set suspicious threshold (1.5x benchmark)
[ ] Create CLAUDE.md with banned features
```

---

## RED FLAGS → STOP IMMEDIATELY

| Observation | Likely Cause |
|-------------|--------------|
| F1 > 1.5x benchmark | Data leakage |
| Single feature > 50% importance | Tautological feature |
| Perfect predictions | Direct target encoding |
| Null values separate classes | Fallback leakage |

---

## SUBAGENT CHEATSHEET

| When | Invoke |
|------|--------|
| Starting complex task | `task-orchestrator` |
| BEFORE training | `pre-training-auditor` (MANDATORY) |
| AFTER training | `model-validator` |
| Results too good | `ml-pipeline-critic` |
| After debugging | `learning-reporter` |

---

## M3 MAC SPEED TIPS

```python
# Use all CPU cores (no GPU for XGBoost/LightGBM)
model = xgb.XGBClassifier(n_jobs=-1, tree_method='hist')

# Use Parquet not CSV (10x faster)
df = pd.read_parquet('data.parquet')

# Debug mode: 10% sample for iteration
if DEBUG: df = df.sample(frac=0.1)
```

---

## BANNED PATTERNS

```python
# NEVER DO:
df.groupby('user')['target'].mean()  # Target aggregation
train_test_split(df)                  # Random split on temporal
df['feature'].fillna(-1)              # Sentinel fallback
df['has_history'] = (count > 0)       # Existence indicator
```

---

## SAFE PATTERNS

```python
# ALWAYS DO:
df.groupby('user')['order_id'].count()     # Non-target agg
df[df['eval_set'] == 'train']              # Pre-defined split
df['feature'].fillna(df['feature'].median()) # Neutral fallback
```

---

## MASTER PROMPT (Copy to start any project)

```
Starting ML project: [DESCRIPTION]

BEFORE any code:
1. Research benchmarks for this task
2. Calculate naive baselines
3. Set suspicious threshold (1.5x benchmark)
4. Create CLAUDE.md with constraints

RULES:
- Run pre-training-auditor BEFORE every training
- If F1 > threshold, STOP and audit
- Use debug mode (10%) for iteration
- Use n_jobs=-1 for M3 CPU optimization
```
