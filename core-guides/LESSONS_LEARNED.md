# LESSONS LEARNED: Instacart ML Project

**Project**: Instacart Market Basket Analysis - Reorder Prediction
**Final Outcome**: F1 = 39.6% (matches Kaggle benchmark 38-42%)
**Time Cost of Mistakes**: Estimated 3-5x longer than necessary
**Created**: 2026-01-19

---

## 1. QUICK REFERENCE CHECKLIST

**Run this checklist at the START of every ML project:**

### Before Writing Any Code
- [ ] **Define the exact prediction task in writing**
  - What am I predicting? (target variable)
  - What information is available at prediction time?
  - What is the evaluation metric?

- [ ] **Research published benchmarks**
  - Kaggle competitions for this domain?
  - Academic papers with baseline results?
  - What F1/accuracy do top solutions achieve?

- [ ] **Understand the data split strategy**
  - Is there temporal ordering? (use chronological splits)
  - Should users/entities not overlap? (split by user ID)
  - Does dataset come pre-split? (use existing splits!)

### During Feature Engineering
- [ ] **For EVERY feature, answer**: "Does this use the target variable?"
  - If yes: DELETE IT IMMEDIATELY

- [ ] **For EVERY feature, answer**: "Does this feature's existence encode the target?"
  - `has_history = 1` implies positive class? DELETE IT
  - `days_since_last != NULL` implies positive class? FIX IT

- [ ] **Check fallback/null handling**
  - Do sentinel values (-1, 0, 999) separate classes?
  - Use median/mean instead of sentinel values

### During Model Training
- [ ] **Compute naive baselines FIRST**
  - Predict ALL positive: F1 = ?
  - Predict ALL negative: F1 = ?
  - Predict RANDOM: F1 = ?

- [ ] **After first model, check**:
  - Is F1 > 1.5x published benchmark? STOP AND AUDIT
  - Is any feature importance > 50%? INVESTIGATE

### Before Deployment
- [ ] **Final validation**:
  - Results within expected range for domain?
  - Feature importance distribution reasonable (no single feature dominates)?
  - Banned features documented?

---

## 2. TIME SAVINGS GUIDE

**What would have made this project 20x faster:**

### Do First (Day 1)
| Order | Action | Time Saved |
|-------|--------|------------|
| 1 | Read Kaggle competition overview and winner interviews | 2 days |
| 2 | Write formal task definition in one paragraph | 1 day |
| 3 | Compute naive baselines before any feature work | 1 day |
| 4 | Identify pre-existing data splits | 0.5 days |

### The Correct Order of Operations

```
1. RESEARCH (2 hours)
   - Find Kaggle/benchmark results
   - Read winner solutions
   - Understand evaluation metric

2. TASK DEFINITION (1 hour)
   - Write ONE paragraph: "Given X, predict Y, evaluated by Z"
   - Define what information is available at prediction time
   - Identify positive rate and expected difficulty

3. DATA EXPLORATION (4 hours)
   - Understand data splits (eval_set, temporal order)
   - Check positive/negative class balance
   - Identify entity boundaries (user, session, etc.)

4. BASELINE MODELS (2 hours)
   - Predict all positive
   - Predict all negative
   - Predict random at class prior rate
   - Document baseline F1/accuracy

5. SIMPLE FEATURES (4 hours)
   - 5-10 obviously safe features
   - Train quick model
   - Compare to baselines - should be slightly better

6. VALIDATION CHECKPOINT
   - Is performance in expected range?
   - If F1 > 1.5x benchmark: STOP AND AUDIT

7. FEATURE ITERATION (ongoing)
   - Add features incrementally
   - Monitor feature importance after each batch
   - Alert on any feature > 30% importance
```

### What Wasted Time
| Mistake | Time Wasted | How to Avoid |
|---------|-------------|--------------|
| Building features before understanding task | 2 days | Write task definition FIRST |
| Not questioning 88.9% F1 | 1 day | Compare to benchmarks immediately |
| Investigating symptoms vs root cause | 1 day | When F1 is impossible, assume leakage |
| Fixing partial leakage (75% F1) | 1 day | Full audit on first suspicion |
| Row-level instead of user-level splits | 0.5 days | Understand entity structure first |

---

## 3. RED FLAGS TO CATCH IMMEDIATELY

### Performance Red Flags

| Red Flag | Threshold | Immediate Action |
|----------|-----------|------------------|
| F1 way above benchmark | > 1.5x Kaggle winners | STOP. Full leakage audit |
| Sudden F1 jump | > 20% improvement overnight | Review last change for leakage |
| Perfect or near-perfect metrics | Accuracy > 95% | Almost certainly leaked |
| Validation > Training | Val exceeds Train by > 5% | Check for data leakage |
| Single feature dominates | > 50% importance | Investigate that feature immediately |

### Feature Red Flags

| Red Flag | Example | Why It's Bad |
|----------|---------|--------------|
| Feature name contains target | `user_reorder_rate` | Probably aggregates target |
| Feature aggregates target column | `df.groupby(x)['reordered'].mean()` | DIRECT LEAKAGE |
| Feature has extreme importance | 87% importance on one feature | Tautological predictor |
| Null values predict target perfectly | All nulls are class 0 | Fallback pattern leakage |

### Data Red Flags

| Red Flag | Symptom | Fix |
|----------|---------|-----|
| Wrong positive rate | Your rate differs significantly from competition | Re-read task definition |
| Random train/test split on temporal data | Using `train_test_split()` | Use chronological or pre-defined splits |
| Same users in train and test | Users overlap between splits | Split by user_id first |

### Instacart-Specific Thresholds

```
F1 Interpretation Guide:
- F1 = 23%  : Predict-all baseline (expected floor)
- F1 = 38%  : Legitimate model (Kaggle range start)
- F1 = 42%  : Top Kaggle solutions
- F1 > 45%  : CHECK FOR LEAKAGE
- F1 > 60%  : ALMOST CERTAINLY LEAKAGE
- F1 > 75%  : DEFINITELY LEAKAGE
- F1 > 85%  : DIRECT TARGET ENCODING
```

---

## 4. CORRECT WORKFLOW ORDER

### Phase 1: Understanding (Before Any Code)

```
Step 1: Research Domain
  - Find Kaggle competitions, papers, benchmarks
  - Note: Instacart Kaggle winner F1 = 40.3%
  - Time: 2 hours

Step 2: Define Task Formally
  Write this template:
  "Given [available information] at [prediction time],
   predict [target] for [entities],
   evaluated by [metric] averaged over [level]."

  Example (Instacart):
  "Given a user's prior order history,
   predict which products they will order next
   from their candidate pool (products they've bought before),
   evaluated by F1 score averaged per order."

  Time: 1 hour

Step 3: Understand Data Structure
  - What are the entity levels? (user, order, product)
  - What defines train/test? (eval_set column)
  - What is the positive rate? (~10% for Instacart)
  Time: 2 hours
```

### Phase 2: Baselines (Before Features)

```
Step 4: Compute Naive Baselines
  - Predict ALL candidates positive: F1 = 23.2%
  - Predict NONE positive: F1 = 0%
  - Predict RANDOM at prior rate: F1 = 9.2%
  Time: 2 hours

Step 5: Document Baseline Expectations
  Your model should be:
  - Significantly better than baselines
  - NOT suspiciously close to perfect
  - Within range of published benchmarks
```

### Phase 3: Feature Engineering (Carefully)

```
Step 6: Create ONLY Safe Features
  Safe features for Instacart:
  - up_order_rate: fraction of orders containing product
  - up_order_count: times user ordered product
  - up_days_since_last: days since last purchase
  - user_total_orders: user's total order count
  - prod_reorder_rate: product's global reorder rate

  COMPUTE ALL FROM PRIOR ORDERS ONLY
  Time: 4 hours

Step 7: First Model Checkpoint
  Train simple model, check:
  - F1 in expected range (30-45% for Instacart)?
  - No single feature > 50% importance?
  - Results make business sense?
```

### Phase 4: Iteration (With Guardrails)

```
Step 8: Add Features Incrementally
  - Add 3-5 features at a time
  - Check importance distribution after each batch
  - If any feature > 30% importance, investigate

Step 9: Threshold Optimization
  - Default threshold (0.5) is rarely optimal
  - Grid search: [0.1, 0.15, 0.2, 0.25, 0.3, ...]
  - Optimal for Instacart: ~0.18

Step 10: Final Validation
  - Compare to Kaggle benchmarks
  - Document all features and their sources
  - Create banned features list
```

---

## 5. TOOLS & COMMANDS

### Leakage Detection Commands

```python
# Check feature importance distribution
def check_feature_importance(model, feature_names, threshold=0.5):
    importance = model.feature_importances_
    for i, imp in enumerate(importance):
        if imp > threshold:
            print(f"WARNING: {feature_names[i]} has {imp:.1%} importance - INVESTIGATE")

# Check if null values predict target
def check_null_leakage(df, features, target):
    for feature in features:
        null_mask = df[feature].isna()
        if null_mask.sum() > 0:
            null_rate = df.loc[null_mask, target].mean()
            non_null_rate = df.loc[~null_mask, target].mean()
            if abs(null_rate - non_null_rate) > 0.3:
                print(f"LEAK: {feature} null={null_rate:.1%} vs non-null={non_null_rate:.1%}")

# Check for perfect class separation
def check_perfect_separation(df, features, target):
    for feature in features:
        for value in df[feature].unique()[:100]:  # Check first 100 unique values
            subset = df[df[feature] == value]
            if len(subset) > 100:  # Only check meaningful groups
                target_rate = subset[target].mean()
                if target_rate in [0.0, 1.0]:
                    print(f"LEAK: {feature}={value} perfectly predicts {target}")
```

### Baseline Computation

```python
# Mean F1 baseline calculation (Kaggle style)
from sklearn.metrics import f1_score
import numpy as np

def compute_mean_f1_baselines(df, user_col, target_col):
    """Compute baselines for product prediction task."""

    # Group by user/order
    results = {'predict_all': [], 'predict_none': [], 'predict_random': []}

    for user, group in df.groupby(user_col):
        y_true = group[target_col].values

        # Predict all
        y_pred_all = np.ones_like(y_true)
        results['predict_all'].append(f1_score(y_true, y_pred_all, zero_division=0))

        # Predict none
        y_pred_none = np.zeros_like(y_true)
        results['predict_none'].append(f1_score(y_true, y_pred_none, zero_division=0))

        # Predict random
        prior_rate = y_true.mean()
        y_pred_random = (np.random.random(len(y_true)) < prior_rate).astype(int)
        results['predict_random'].append(f1_score(y_true, y_pred_random, zero_division=0))

    print(f"Baseline - Predict ALL: {np.mean(results['predict_all']):.4f}")
    print(f"Baseline - Predict NONE: {np.mean(results['predict_none']):.4f}")
    print(f"Baseline - Predict RANDOM: {np.mean(results['predict_random']):.4f}")
```

### User-Level Split

```python
# Correct user-level train/validation split
def user_level_split(df, user_col, val_fraction=0.2, random_state=42):
    """Split by user, not by row."""
    np.random.seed(random_state)

    users = df[user_col].unique()
    np.random.shuffle(users)

    split_idx = int(len(users) * (1 - val_fraction))
    train_users = set(users[:split_idx])
    val_users = set(users[split_idx:])

    train_df = df[df[user_col].isin(train_users)]
    val_df = df[df[user_col].isin(val_users)]

    print(f"Train users: {len(train_users)}, Val users: {len(val_users)}")
    print(f"Train rows: {len(train_df)}, Val rows: {len(val_df)}")

    return train_df, val_df
```

### Quick Audit Script

```python
# Emergency audit for suspected leakage
def audit_for_leakage(model, df, features, target, benchmark_f1):
    """Run when F1 seems too high."""

    print("=" * 50)
    print("DATA LEAKAGE AUDIT")
    print("=" * 50)

    # 1. Check F1 vs benchmark
    from sklearn.metrics import f1_score
    y_pred = model.predict(df[features])
    actual_f1 = f1_score(df[target], y_pred)

    print(f"\n1. F1 CHECK")
    print(f"   Your F1: {actual_f1:.2%}")
    print(f"   Benchmark: {benchmark_f1:.2%}")
    print(f"   Ratio: {actual_f1/benchmark_f1:.1f}x")
    if actual_f1 > 1.5 * benchmark_f1:
        print("   STATUS: SUSPICIOUS - likely leakage")

    # 2. Check feature importance
    print(f"\n2. FEATURE IMPORTANCE")
    importance = model.feature_importances_
    for i in np.argsort(importance)[::-1][:5]:
        print(f"   {features[i]}: {importance[i]:.1%}")
        if importance[i] > 0.5:
            print(f"   WARNING: {features[i]} dominates - investigate!")

    # 3. Check null patterns
    print(f"\n3. NULL PATTERN CHECK")
    for feature in features:
        null_mask = df[feature].isna()
        if null_mask.sum() > 0:
            null_target = df.loc[null_mask, target].mean()
            non_null_target = df.loc[~null_mask, target].mean()
            if abs(null_target - non_null_target) > 0.3:
                print(f"   LEAK: {feature} separates by null status")
                print(f"         null={null_target:.1%}, non-null={non_null_target:.1%}")
```

### Terminal Commands

```bash
# Check for features containing target-related words
grep -r "reorder" scripts/*.py --include="*.py" | grep -v "reorder_prediction"

# Find where target variable is used in feature computation
grep -rn "groupby.*reordered" scripts/

# Check git history for when F1 changed dramatically
git log --oneline | head -20
# Then diff specific commits to find the problematic change
```

---

## Summary: The One-Page Version

### If You Remember Nothing Else:

1. **Research benchmarks BEFORE coding** - Know what F1 to expect
2. **Write task definition in one paragraph** - Prevent wrong problem
3. **Compute baselines FIRST** - Establish performance floor
4. **Never aggregate target into features** - Most common leakage
5. **If F1 > 1.5x benchmark: STOP AND AUDIT** - It's almost certainly leakage

### The Instacart Numbers to Remember:

| Metric | Value |
|--------|-------|
| Baseline (predict all) | 23% F1 |
| Legitimate model | 38-42% F1 |
| Suspicious | > 45% F1 |
| Definitely leaked | > 60% F1 |
| Direct target encoding | > 85% F1 |

### The Journey That Proves It:

| Stage | F1 | Status |
|-------|-----|--------|
| Initial (leaked) | 88.9% | Had direct target encoding |
| Partial fix | 75.4% | Still had tautological features |
| Clean model | 38.75% | Legitimate - matches Kaggle |
| Production ensemble | 39.6% | Final deployed model |

**The 38.75% clean model is the REAL result. The 88.9% was a lie.**

---

*Document created from actual project experience. Every mistake listed was made and fixed.*
