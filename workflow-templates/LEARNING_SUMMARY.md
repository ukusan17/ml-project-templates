# ML Project Learning Summary: Instacart Reorder Prediction

**Project**: Instacart Market Basket Analysis
**Date**: 2026-01-19
**Final Status**: Clean model with F1 = 38.75% (matches Kaggle competitive range)

---

## Executive Summary

This document captures the critical lessons learned from a machine learning project that evolved through multiple iterations to fix severe data leakage issues. The project journey demonstrates how seemingly good performance (F1 = 88.9%) can be entirely artificial, and how proper ML practices lead to legitimate but more modest results (F1 = 38.75%).

### Performance Journey
| Stage | F1 Score | Status | Issue |
|-------|----------|--------|-------|
| Initial | 88.9% | LEAKED | Direct target encoding in features |
| First Fix | 75.4% | LEAKED | Fallback patterns + wrong task definition |
| Final Clean | 38.75% | LEGITIMATE | Matches Kaggle benchmark (38-42%) |

---

## 1. KEY LESSONS LEARNED

### Lesson 1: If It Seems Too Good To Be True, It Is
**The #1 Rule of ML**: When your model performance significantly exceeds established benchmarks, suspect data leakage before celebrating.

- **What happened**: Initial F1 of 88.9% was 2x better than Kaggle competition winners
- **Reality**: The "model" was simply memorizing leaked target information
- **Takeaway**: Always compare against published benchmarks for your domain

### Lesson 2: Understand Your Task Definition Precisely
**Problem**: We were solving the wrong problem entirely.

| Wrong Task | Correct Task |
|------------|--------------|
| "For products already in an order, predict if they're reorders" | "For each user, predict WHICH products they will order next" |
| Binary classification on existing items | Product set prediction from candidate pool |
| ~60% reorder rate makes high F1 trivial | ~10% positive rate is the real challenge |

**Takeaway**: Before writing any code, formally define:
1. What are you predicting?
2. What information is available at prediction time?
3. How will predictions be evaluated?

### Lesson 3: Features That Reference The Target Are Leakage
Any feature computed from or correlated with the target variable creates leakage:

```python
# LEAKAGE: Feature directly uses target column
user_product_reorder_rate = reordered.sum() / order_count  # BAD!

# SAFE: Feature uses only prior information
user_product_order_rate = orders_with_product / total_user_orders  # OK
```

### Lesson 4: Tautological Features Are Hidden Leakage
Some features encode the target by their very existence:

- `user_product_order_count > 0` means user bought before = reordered by definition
- `has_history = 1` is a perfect predictor of reorder status
- `days_since_last != NULL` indicates prior purchase = reordered

**Takeaway**: Ask "Does this feature's existence or value directly determine the target?"

### Lesson 5: Fallback Values Can Leak Information
Cold-start handling can inadvertently leak information:

```python
# LEAKAGE: Fallback value -1 perfectly separates classes
df['days_since_last'].fillna(-1)  # Cold-start = never bought = reordered=0

# SAFE: Use neutral fallback (median)
df['days_since_last'].fillna(df['days_since_last'].median())
```

### Lesson 6: Feature Importance Is Your Diagnostic Tool
Extreme feature importance values signal problems:

| Importance Pattern | What It Means |
|-------------------|---------------|
| One feature > 80% | Almost certainly leakage |
| One feature > 50% | Suspicious - investigate |
| Top 5 features ~10-20% each | Healthy distribution |

### Lesson 7: Use Pre-defined Splits for Temporal Data
Random train/test splits violate temporal ordering:

```python
# WRONG: Random split leaks future information
train, test = train_test_split(df, test_size=0.2)

# CORRECT: Use temporal/pre-defined splits
train = orders[orders['eval_set'] == 'train']
test = orders[orders['eval_set'] == 'test']
```

### Lesson 8: User-Level Splits Prevent Cross-Contamination
For user-behavior models, split by users, not by rows:

```python
# WRONG: Same user in train and validation
X_train, X_val = train_test_split(df, test_size=0.2)

# CORRECT: Users don't overlap between splits
train_users = users[:int(0.8 * len(users))]
val_users = users[int(0.8 * len(users)):]
```

### Lesson 9: Baseline Comparisons Reveal Leakage
Always compute naive baselines:

| Our Baselines | Mean F1 |
|---------------|---------|
| Predict ALL candidates | 23.05% |
| Predict NONE | 0.00% |
| Predict RANDOM | 9.30% |
| **Our Model** | **38.75%** |

If your model is 2x+ better than Kaggle winners, the baseline comparison would show impossibly high numbers.

### Lesson 10: Document Banned Features Permanently
Create a "banned features" section in your project documentation:

```markdown
## BANNED FEATURES (Data Leakage)
| Feature | Why Banned | How Detected |
|---------|------------|--------------|
| user_product_reorder_rate | Encodes target | F1 jumped to 88% |
| has_history | Perfect predictor | 84% feature importance |
```

---

## 2. DATA LEAKAGE PATTERNS

### Pattern A: Direct Target Encoding

**What It Is**: Feature is computed directly from the target variable.

**Example Found**:
```python
# user_product_reorder_rate was calculated as:
reorder_count = df[df['reordered'] == 1].groupby('user_product').size()
user_product_reorder_rate = reorder_count / total_count
# This DIRECTLY encodes how many times reordered=1!
```

**Detection**: Feature importance > 80%, or F1 doubles overnight.

**Fix**: Remove any feature that aggregates the target column.

---

### Pattern B: Tautological Features

**What It Is**: Feature existence or value logically implies the target.

**Examples Found**:
| Feature | Tautology |
|---------|-----------|
| `user_product_order_count` | If count > 0, user ordered before = reordered |
| `has_history` | If true, user has history = reordered |
| `days_since_last != NULL` | Non-null means prior order exists |

**Detection**: Check if any feature value perfectly separates classes.

```python
# Detection code
for feature in features:
    for value in df[feature].unique():
        subset = df[df[feature] == value]
        if subset['target'].mean() in [0.0, 1.0]:
            print(f"LEAK: {feature}={value} perfectly predicts target")
```

**Fix**: Remove features where existence encodes target information.

---

### Pattern C: Fallback Pattern Leakage

**What It Is**: Default/null values for missing data create separable classes.

**Example Found**:
```python
# Cold-start users got days_since_last = -1 (or other sentinel)
# Cold-start = no prior purchase = reordered = 0 ALWAYS
# Model learns: if days_since_last < 0, predict 0
```

**Detection**: Check reorder rate by feature null status:
```python
cold_start = df[df['feature'].isna()]
non_cold_start = df[df['feature'].notna()]
print(f"Cold-start reorder rate: {cold_start['target'].mean():.1%}")
print(f"Non-cold-start reorder rate: {non_cold_start['target'].mean():.1%}")
```

Our finding: 2.3% vs 84.2% - a dead giveaway.

**Fix**: Use neutral fallbacks (median, mean) not sentinel values (-1, 0, 999).

---

### Pattern D: Task Definition Errors

**What It Is**: Solving an easier problem than the actual task.

**Example Found**:
| We Were Solving | Actual Task |
|-----------------|-------------|
| Binary classification on items in order | Product set prediction |
| ~60% positive rate (easy) | ~10% positive rate (hard) |
| F1 = 75% baseline | F1 = 23% baseline |

**Detection**: Compare your positive rate and baseline against the competition.

**Fix**: Carefully read competition/task specifications before coding.

---

## 3. RED FLAGS TO WATCH FOR

### Performance Red Flags

| Red Flag | Threshold | Action |
|----------|-----------|--------|
| F1 significantly above benchmark | > 1.5x Kaggle winners | Audit immediately |
| Single feature dominates | > 50% importance | Investigate feature |
| Perfect or near-perfect metrics | Accuracy > 95% | Suspect leakage |
| Metrics jump suddenly | > 20% improvement | Review last change |
| Validation >> Training | Val > Train by 5%+ | Check for leakage |

### Feature Red Flags

| Red Flag | Example | Issue |
|----------|---------|-------|
| Feature name contains "reorder" | `user_reorder_rate` | May encode target |
| Feature aggregates target column | `sum(reordered)` | Direct leakage |
| Feature has extreme importance | 87% importance | Tautological |
| Feature separates classes perfectly | AUC = 1.0 for one feature | Leakage |
| Null values predict target | All nulls are class 0 | Fallback leakage |

### Data Red Flags

| Red Flag | Example | Issue |
|----------|---------|-------|
| Random train/test split | `train_test_split()` on temporal data | Future leakage |
| Same users in train and test | Not splitting by user | Data leakage |
| Features computed on full dataset | Including test in feature calculation | Leakage |
| Target in feature computation | Using `reordered` column | Direct leakage |

---

## 4. BEST PRACTICES ESTABLISHED

### Before Starting Any ML Project

1. **Define the task formally in writing**
   - What exactly are you predicting?
   - What information exists at prediction time?
   - What is the evaluation metric?
   - What are published benchmarks?

2. **Understand the data split strategy**
   - Is there temporal ordering?
   - Should users/entities not overlap?
   - Use pre-defined splits when available

3. **Research competition/benchmark results**
   - What F1/accuracy do winners achieve?
   - What features did they use?
   - What mistakes did they report?

### During Feature Engineering

4. **Never aggregate the target variable**
   ```python
   # BANNED: Any operation on target column
   df.groupby('user')['reordered'].mean()  # NO!
   df.groupby('product')['reordered'].sum()  # NO!
   ```

5. **Use only prior data for features**
   ```python
   # Features for order N use only orders 1 to N-1
   prior_data = df[df['order_number'] < current_order]
   ```

6. **Use neutral fallbacks for missing values**
   ```python
   # Use median, not sentinel values
   df['feature'].fillna(df['feature'].median())
   ```

7. **Document every feature's data source**
   ```python
   # Feature: up_order_rate
   # Source: prior orders only
   # Calculation: orders with product / total user orders
   # Leakage risk: NONE
   ```

### During Model Training

8. **Calculate baselines first**
   ```python
   # Before training any model:
   baseline_all = calculate_f1(predict_all_candidates)
   baseline_none = calculate_f1(predict_none)
   baseline_random = calculate_f1(predict_random)
   ```

9. **Split by user/entity, not by row**
   ```python
   users = df['user_id'].unique()
   train_users = users[:int(0.8 * len(users))]
   ```

10. **Monitor feature importance distribution**
    ```python
    # If any feature > 50%, investigate
    importance = model.feature_importances_
    if max(importance) > 0.5:
        print("WARNING: Single feature dominates - check for leakage")
    ```

### After Model Training

11. **Compare against published benchmarks**
    ```python
    if model_f1 > 1.5 * kaggle_benchmark:
        raise Warning("Performance too good - audit for leakage")
    ```

12. **Document banned features permanently**
    - Create BANNED_FEATURES.md or add section to CLAUDE.md
    - Include: feature name, why banned, how detected

---

## 5. SKILLS DEVELOPED

### Technical Skills

| Skill | Description | Application |
|-------|-------------|-------------|
| Data Leakage Detection | Identifying target leakage in features | Feature auditing |
| Feature Importance Analysis | Using importance to diagnose issues | Model debugging |
| Proper Train/Test Splitting | User-level and temporal splits | Evaluation design |
| Baseline Computation | Naive model comparisons | Performance validation |
| Kaggle-Style Evaluation | Mean F1 per order calculation | Correct metric implementation |
| Memory-Efficient Processing | Chunked loading for large files | Production code |

### ML Engineering Skills

| Skill | Description | Application |
|-------|-------------|-------------|
| Task Definition | Precisely specifying prediction problems | Project scoping |
| Benchmark Research | Finding and using published results | Reality checking |
| Feature Documentation | Recording feature sources and risks | Team knowledge |
| Audit Trail Creation | Documenting issues and fixes | Future reference |

### Debugging Skills

| Skill | Description | Application |
|-------|-------------|-------------|
| "Too Good" Detection | Recognizing unrealistic results | Early warning |
| Root Cause Analysis | Tracing leakage to source | Problem solving |
| Tautology Recognition | Spotting logical circularity | Feature review |

---

## 6. MISTAKES TO NEVER REPEAT

### Critical Mistakes (Project-Ending)

| Mistake | What Happened | Prevention |
|---------|---------------|------------|
| **Aggregating target variable** | `user_reorder_rate` directly encoded target | Never use target column in features |
| **Wrong task definition** | Predicted on existing items, not candidate pool | Define task formally before coding |
| **Ignoring benchmarks** | Didn't question F1 = 88.9% | Research Kaggle/published results first |

### Serious Mistakes (Major Rework)

| Mistake | What Happened | Prevention |
|---------|---------------|------------|
| **Sentinel fallback values** | -1 for missing created perfect separation | Use median/mean for fallbacks |
| **Row-level splits** | Same users in train and val | Split by user/entity ID |
| **Tautological features** | `order_count > 0` = reordered | Check if feature existence encodes target |

### Moderate Mistakes (Days of Debugging)

| Mistake | What Happened | Prevention |
|---------|---------------|------------|
| **Single feature dominance** | Didn't investigate 87% importance | Alert on importance > 50% |
| **No baseline comparison** | Didn't compute naive baselines | Always start with baselines |
| **Poor documentation** | Had to re-discover leakage sources | Document features and their sources |

### Avoidance Checklist

Before submitting/deploying any model:

- [ ] F1/accuracy within 1.5x of published benchmarks?
- [ ] No single feature has > 50% importance?
- [ ] All features computed from prior data only?
- [ ] No features aggregate the target variable?
- [ ] Train/test split by user, not by row?
- [ ] Fallback values don't create class separation?
- [ ] Baselines computed and model significantly better?
- [ ] Banned features documented?

---

## 7. QUICK REFERENCE CARD

### Data Leakage Detection Checklist

```
[ ] F1 > 1.5x benchmark? --> AUDIT
[ ] Feature importance > 50%? --> INVESTIGATE
[ ] Feature uses target column? --> REMOVE
[ ] Null values predict target? --> FIX FALLBACK
[ ] Same user in train & test? --> RE-SPLIT
```

### Banned Feature Patterns

```
NEVER CREATE THESE:
- sum/mean/count of target variable
- Features where NULL = negative class
- Features where EXISTS = positive class
- Any feature containing "reorder" in name (audit heavily)
```

### Safe Feature Patterns

```
SAFE TO USE:
- Counts from prior orders only
- Rates from prior orders only (not including target)
- Time-based features (days since, frequency)
- Product/user statistics from historical data
```

### Performance Benchmarks (Instacart)

```
Kaggle Competitive Range: F1 = 38-42%

If F1 > 45%: Check for leakage
If F1 > 60%: Almost certainly leaked
If F1 > 75%: Definitely leaked
If F1 > 85%: Direct target encoding
```

### Emergency Audit Steps

```
1. Check feature importance - any > 50%?
2. Check feature definitions - any use target?
3. Check null handling - do nulls predict class?
4. Check data splits - users overlap?
5. Compare to Kaggle benchmark - within range?
```

### One-Line Summaries

| Topic | One-Liner |
|-------|-----------|
| Leakage | If your model is 2x better than Kaggle winners, it's leaking |
| Features | Never aggregate the target variable into a feature |
| Tautology | If feature existence implies target, it's leakage |
| Fallbacks | Use median not sentinel values for missing data |
| Splits | Split by user, not by row, for behavior models |
| Baseline | Always compute predict-all and predict-none baselines first |
| Importance | If one feature is > 50%, investigate immediately |
| Documentation | Write down banned features so nobody reintroduces them |

---

## Appendix: Project Files Reference

| File | Purpose | Key Content |
|------|---------|-------------|
| `/modeling/artifacts/FINAL_AUDIT_REPORT.md` | Complete audit | Root cause analysis, clean design |
| `/notion-templates/ml-development-journey.md` | Timeline | All problems discovered and fixed |
| `/scripts/kaggle_clean_pipeline.py` | Clean implementation | Proper task definition, no leakage |
| `/feature-engineering/CLAUDE.md` | Feature rules | Banned features, temporal constraints |
| `/modeling/CLAUDE.md` | Model guidelines | Split strategy, baseline model |
| `/web/public/data/metrics.json` | Final metrics | F1 = 38.75%, baselines |

---

**Document Author**: Learning Reporter
**Created**: 2026-01-19
**Purpose**: Educational reference for future ML projects
**Key Message**: Legitimate ML results are often more modest than leaked results - and that's okay.
