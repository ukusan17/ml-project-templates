# ML PROJECT BLUEPRINT
## The Definitive Guide to ML Projects with Claude Code

**Version**: 2.0
**Last Updated**: 2026-01-20
**Based On**: Instacart Reorder Prediction Project (88.9% leaked -> 39.6% legitimate)
**Time Saved If Followed**: 3-5x faster than learning the hard way

---

## TABLE OF CONTENTS

1. [Project Kickoff Checklist](#1-project-kickoff-checklist)
2. [The Golden Rules](#2-the-golden-rules)
3. [Data Leakage Prevention](#3-data-leakage-prevention)
4. [Feature Engineering Guide](#4-feature-engineering-guide)
5. [Model Training Protocol](#5-model-training-protocol)
6. [M3 Mac Performance Optimization](#6-m3-mac-performance-optimization)
7. [Claude Code Subagent System](#7-claude-code-subagent-system)
8. [Slash Commands Reference](#8-slash-commands-reference)
9. [Emergency Debugging](#9-emergency-debugging)
10. [Code Patterns: Safe vs Dangerous](#10-code-patterns-safe-vs-dangerous)
11. [Quick Reference Card](#11-quick-reference-card)

---

# 1. PROJECT KICKOFF CHECKLIST

## Before Writing ANY Code

### Research Phase (2 hours max)
- [ ] **Find benchmarks**: Search Kaggle, papers, industry reports
- [ ] **Document expected metrics**: "Good F1 for this task is X-Y%"
- [ ] **Identify existing solutions**: What did competition winners do?
- [ ] **Note red flag thresholds**: "If F1 > Z%, suspect leakage"

### Task Definition Phase (1 hour max)
- [ ] **Write ONE paragraph task definition**:
  ```
  "Given [AVAILABLE INFORMATION] at [PREDICTION TIME],
   predict [TARGET VARIABLE] for [ENTITIES],
   evaluated by [METRIC] averaged over [LEVEL]."
  ```
- [ ] **Define positive rate**: What % of samples are positive class?
- [ ] **Define information boundary**: What data exists at prediction time?

### Data Understanding Phase (2 hours max)
- [ ] **Identify entity levels**: user, order, product, session, etc.
- [ ] **Check for pre-existing splits**: Does data have eval_set/split column?
- [ ] **Map temporal ordering**: Is there order_number, timestamp, date?
- [ ] **Calculate class balance**: Positive vs negative rate

### Setup Phase (30 min)
- [ ] **Create CLAUDE.md files** for each module
- [ ] **Copy subagent configurations** to `.claude/subagents/`
- [ ] **Set up data caching** (Parquet conversion)
- [ ] **Create debug mode config** (10% sample for fast iteration)

---

# 2. THE GOLDEN RULES

## Rule 1: Benchmark Before Building
```
BEFORE training any model:
1. Research what F1/accuracy published solutions achieve
2. Calculate naive baselines (predict_all, predict_none, predict_random)
3. Document: "My model should achieve X-Y%, anything above Z% is suspicious"
```

## Rule 2: If It Seems Too Good, It Is
```
F1 Interpretation (for most classification tasks):

< Baseline:        Model is broken
Baseline - 1.5x:   Legitimate model
1.5x - 2.0x:       INVESTIGATE IMMEDIATELY
> 2.0x Benchmark:  ALMOST CERTAINLY LEAKAGE
```

## Rule 3: Never Aggregate Target Into Features
```python
# BANNED - Direct target encoding
df.groupby('user_id')['target'].mean()      # LEAKAGE
df.groupby('product_id')['reordered'].sum() # LEAKAGE
df[df['target'] == 1].groupby('x').size()   # LEAKAGE

# SAFE - Historical behavior (not target)
df.groupby('user_id')['order_id'].count()   # Order count - SAFE
df.groupby('user_id')['basket_size'].mean() # Avg basket - SAFE
```

## Rule 4: Respect Temporal Ordering
```python
# WRONG - Random split on temporal data
train, test = train_test_split(df, test_size=0.2)

# CORRECT - Use temporal or pre-defined splits
train = df[df['eval_set'] == 'train']
test = df[df['eval_set'] == 'test']

# CORRECT - Chronological split
train = df[df['date'] < cutoff_date]
test = df[df['date'] >= cutoff_date]
```

## Rule 5: Run Subagents BEFORE Training, Not After
```
WRONG workflow:
  Train model -> Get great results -> Celebrate -> Find leakage -> Cry

CORRECT workflow:
  Run pre-training-auditor -> Verify benchmarks -> Train model -> Validate
```

---

# 3. DATA LEAKAGE PREVENTION

## Types of Leakage

| Type | Description | Detection | Example |
|------|-------------|-----------|---------|
| **Direct Target** | Feature aggregates target column | F1 > 2x benchmark | `mean(reordered)` |
| **Temporal** | Using future data to predict past | Check order_number in features | Order N+1 info for predicting N |
| **Tautological** | Feature existence implies target | Perfect class separation | `has_history = 1` means reorder |
| **Train-Test** | Test info leaks into training | Check scaler fitting order | Fit scaler on full data |
| **Fallback** | Sentinel values separate classes | Check null patterns | `-1` only appears for negative class |

## Detection Code

```python
def audit_for_leakage(model, df, features, target, benchmark_f1):
    """Run this AFTER every training - catches common leakage patterns"""

    from sklearn.metrics import f1_score
    import numpy as np

    issues = []

    # 1. Check F1 vs benchmark
    y_pred = model.predict(df[features])
    actual_f1 = f1_score(df[target], y_pred)

    if actual_f1 > 1.5 * benchmark_f1:
        issues.append(f"CRITICAL: F1 {actual_f1:.2%} is {actual_f1/benchmark_f1:.1f}x benchmark")

    # 2. Check feature importance
    importance = model.feature_importances_
    max_imp = max(importance)
    max_feat = features[np.argmax(importance)]

    if max_imp > 0.5:
        issues.append(f"CRITICAL: Feature '{max_feat}' has {max_imp:.1%} importance - investigate!")

    # 3. Check null patterns
    for feature in features:
        null_mask = df[feature].isna()
        if null_mask.sum() > 0:
            null_rate = df.loc[null_mask, target].mean()
            non_null_rate = df.loc[~null_mask, target].mean()
            if abs(null_rate - non_null_rate) > 0.3:
                issues.append(f"WARNING: {feature} null={null_rate:.1%} vs non-null={non_null_rate:.1%}")

    return issues
```

## BANNED Feature Patterns

```python
# === NEVER CREATE THESE ===

# 1. Target aggregations
user_reorder_rate = df.groupby('user_id')['reordered'].mean()  # BANNED
product_buy_rate = df.groupby('product_id')['purchased'].sum() # BANNED

# 2. Existence indicators that encode target
has_history = (df['order_count'] > 0).astype(int)  # BANNED
is_repeat_customer = (df['prev_orders'] > 0)       # BANNED

# 3. Sentinel values for cold-start
df['days_since_last'].fillna(-1)  # BANNED - -1 only for non-reorders
df['order_count'].fillna(0)       # BANNED - 0 only for non-reorders

# 4. Future information
next_order_dow = df.groupby('user')['dow'].shift(-1)  # BANNED
```

## SAFE Feature Patterns

```python
# === THESE ARE SAFE ===

# 1. Historical counts (not involving target)
user_order_count = df.groupby('user_id')['order_id'].nunique()
product_popularity = df.groupby('product_id')['order_id'].count()

# 2. Behavioral patterns
avg_basket_size = df.groupby('user_id')['items_in_cart'].mean()
shopping_frequency = df.groupby('user_id')['days_since_prior'].mean()

# 3. Neutral fallbacks for cold-start
df['days_since_last'].fillna(df['days_since_last'].median())
df['avg_cart_position'].fillna(5.0)  # Global median

# 4. Temporal features from past only
df_prior = df[df['order_number'] < current_order]
user_features = df_prior.groupby('user_id').agg(...)
```

---

# 4. FEATURE ENGINEERING GUIDE

## Feature Categories by Safety

| Category | Safety Level | Examples |
|----------|-------------|----------|
| Global Product Stats | SAFE | popularity, avg_cart_position |
| User Behavior | SAFE | basket_size, shopping_frequency |
| User-Product (historical) | SAFE | times_ordered, days_since_last |
| Temporal | SAFE | day_of_week, hour_of_day |
| Target Aggregations | DANGER | reorder_rate, purchase_count |
| Existence Indicators | DANGER | has_history, is_returning |

## Feature Documentation Template

For EVERY feature, document:

```markdown
## Feature: [name]

**Description**: [What this measures]
**Type**: Float / Int / Category
**Range**: [min, max]
**Null Handling**: [How nulls are handled]
**Leakage Risk**: LOW / MEDIUM / HIGH
**Temporal Constraint**: Only uses data from orders < N
**Why Predictive**: [Business intuition]

### Calculation
```python
[Exact code to compute feature]
```
```

## Cold-Start Handling (CRITICAL)

```python
def apply_cold_start_fallbacks(df, feature_cols):
    """
    Handle cases where user-product history doesn't exist.

    RULE: Use NEUTRAL fallbacks, never indicators!
    """
    fallbacks = {
        'up_order_count': 0,
        'up_avg_cart_position': 5.0,     # Global median
        'up_days_since_last': 30,        # Global median
        'user_avg_basket_size': 10,      # Global median
        'prod_reorder_rate': 0.5,        # Global median
    }

    for col, fallback in fallbacks.items():
        if col in df.columns:
            df[col] = df[col].fillna(fallback)

    # NEVER DO THIS - creates leakage:
    # df['has_history'] = (df['up_order_count'] > 0).astype(int)

    return df
```

---

# 5. MODEL TRAINING PROTOCOL

## Pre-Training Checklist (MANDATORY)

Run BEFORE every training:

```
[ ] Benchmarks researched and documented
[ ] Naive baselines calculated:
    - Predict ALL: F1 = ___
    - Predict NONE: F1 = ___
    - Predict RANDOM: F1 = ___
[ ] Suspicious threshold documented: "If F1 > ___, investigate"
[ ] Features audited for target leakage
[ ] Temporal split verified (not random)
[ ] No user overlap between train/val/test
[ ] Fallback values are neutral (not indicators)
```

## Training Code Template

```python
from dataclasses import dataclass

@dataclass
class TrainingConfig:
    # Debug mode for fast iteration
    debug_mode: bool = True
    debug_sample_size: int = 100_000

    # Model params
    n_estimators: int = 300
    max_depth: int = 8
    learning_rate: float = 0.05
    early_stopping_rounds: int = 20

    # Validation
    val_split_ratio: float = 0.2
    random_seed: int = 42

def train_with_validation(X, y, config: TrainingConfig):
    """Training with proper validation and early stopping"""

    # Sample for debug mode
    if config.debug_mode:
        idx = np.random.choice(len(X), config.debug_sample_size, replace=False)
        X, y = X[idx], y[idx]
        print(f"DEBUG MODE: Training on {len(X):,} samples")

    # Split by user (not random!)
    # ... user-level split code ...

    model = xgb.XGBClassifier(
        n_estimators=config.n_estimators,
        max_depth=config.max_depth,
        learning_rate=config.learning_rate,
        early_stopping_rounds=config.early_stopping_rounds,
        n_jobs=-1,
        eval_metric='logloss'
    )

    model.fit(
        X_train, y_train,
        eval_set=[(X_train, y_train), (X_val, y_val)],
        verbose=50
    )

    return model
```

## Post-Training Validation (MANDATORY)

```python
def validate_training_results(model, X_val, y_val, benchmark_f1):
    """Run AFTER every training to catch issues"""

    from sklearn.metrics import f1_score, confusion_matrix

    y_pred = model.predict(X_val)
    y_proba = model.predict_proba(X_val)[:, 1]

    f1 = f1_score(y_val, y_pred)
    tn, fp, fn, tp = confusion_matrix(y_val, y_pred).ravel()

    issues = []

    # Check F1 vs benchmark
    if f1 > 1.5 * benchmark_f1:
        issues.append(f"CRITICAL: F1 {f1:.2%} exceeds 1.5x benchmark - LEAKAGE LIKELY")

    # Check for degenerate predictions
    if tn == 0 or tp == 0:
        issues.append(f"WARNING: Model predicting all one class")

    if fp == 0 and fn == 0:
        issues.append(f"CRITICAL: Perfect predictions - DEFINITELY LEAKAGE")

    # Check feature importance
    importance = model.feature_importances_
    if max(importance) > 0.5:
        issues.append(f"WARNING: Single feature dominates ({max(importance):.1%})")

    return {
        'f1': f1,
        'confusion_matrix': (tn, fp, fn, tp),
        'issues': issues
    }
```

---

# 6. M3 MAC PERFORMANCE OPTIMIZATION

## The Reality

| Library | GPU Acceleration on M3 | Alternative |
|---------|----------------------|-------------|
| XGBoost | NO (CUDA only) | Use all CPU cores |
| LightGBM | NO (CUDA only) | Use all CPU cores |
| CatBoost | NO (CUDA only) | Use all CPU cores |
| TensorFlow | YES (Metal) | Use tensorflow-metal |
| PyTorch | YES (MPS) | Use device='mps' |
| MLX | YES (Native) | Apple's framework |

## CPU Optimization (XGBoost/LightGBM)

```python
# XGBoost - maximize CPU usage
model = xgb.XGBClassifier(
    n_jobs=-1,              # Use ALL cores
    tree_method='hist',     # Faster histogram method
    # ... other params
)

# LightGBM - maximize CPU usage
model = lgb.LGBMClassifier(
    n_jobs=-1,
    num_threads=0,          # Auto-detect cores
    device='cpu',
    # ... other params
)
```

## Data Loading Optimization

```python
# SLOW: CSV loading (~30 seconds for 500MB)
df = pd.read_csv('large_file.csv')

# FAST: Parquet loading (~3 seconds for same data)
df = pd.read_parquet('large_file.parquet')

# One-time conversion script
def convert_to_parquet():
    for csv_file in Path('.').glob('*.csv'):
        parquet_file = csv_file.with_suffix('.parquet')
        if not parquet_file.exists():
            print(f"Converting {csv_file}...")
            pd.read_csv(csv_file).to_parquet(parquet_file)
```

## Memory Optimization

```python
def optimize_dtypes(df):
    """Reduce memory by 50-75% through dtype optimization"""

    # Convert IDs to int32
    for col in ['user_id', 'product_id', 'order_id']:
        if col in df.columns:
            df[col] = df[col].astype(np.int32)

    # Convert floats to float32
    for col in df.select_dtypes(include=['float64']).columns:
        df[col] = df[col].astype(np.float32)

    # Convert strings to category
    for col in df.select_dtypes(include=['object']).columns:
        if df[col].nunique() < 1000:
            df[col] = df[col].astype('category')

    return df

# Enable Apple Accelerate for NumPy
# In terminal: conda install numpy "libblas=*=*accelerate"
```

## Fast Iteration Strategy

```python
@dataclass
class PipelineConfig:
    # Toggle for fast iteration vs production
    debug_mode: bool = True
    debug_sample_frac: float = 0.1  # 10% for debugging

    # Caching
    use_cache: bool = True
    cache_dir: str = "data/cache"

def load_or_compute(key: str, compute_fn, config: PipelineConfig):
    """Cache expensive computations"""
    cache_path = Path(config.cache_dir) / f"{key}.parquet"

    if config.use_cache and cache_path.exists():
        return pd.read_parquet(cache_path)

    result = compute_fn()

    if config.use_cache:
        cache_path.parent.mkdir(parents=True, exist_ok=True)
        result.to_parquet(cache_path)

    return result
```

## Expected Training Times (M3 Pro)

| Dataset Size | Debug Mode (10%) | Full Training |
|--------------|------------------|---------------|
| 100K rows | ~30 seconds | ~5 minutes |
| 1M rows | ~2 minutes | ~20 minutes |
| 10M rows | ~10 minutes | ~2 hours |
| 30M+ rows | ~30 minutes | ~6 hours |

**Recommendation**: Always use debug mode until confident, then run full training.

---

# 7. CLAUDE CODE SUBAGENT SYSTEM

## The 13 Essential Subagents

### Personal Agents (Strategic)
| Agent | When to Use | Model |
|-------|-------------|-------|
| `research` | Before starting any new work | opus |
| `planner` | Complex multi-step tasks | opus |

### Core Production Agents
| Agent | When to Use | Model |
|-------|-------------|-------|
| `model-validator` | AFTER every training | sonnet |
| `data-profiler` | New data or after transforms | sonnet |
| `data-security-checker` | User/sensitive data | sonnet |
| `code-simplifier` | Code works but is messy | sonnet |
| `ui-agent` | Building dashboards | sonnet |

### Advanced Agents
| Agent | When to Use | Model |
|-------|-------------|-------|
| `pipeline-debugger` | Something fails | sonnet |
| `experiment-tracker` | Multiple experiments | sonnet |
| `inference-optimizer` | Production deployment | sonnet |
| `test-generator` | Need test coverage | sonnet |
| `drift-detector` | Model monitoring | sonnet |
| `doc-generator` | Formal documentation | sonnet |

## Critical: Pre-Training Auditor (ADD THIS)

```json
{
  "name": "pre-training-auditor",
  "description": "MUST invoke BEFORE any model training. Blocks training if red flags found.",
  "instructions": "You are the final gate before model training.\n\n## MANDATORY CHECKS:\n\n1. **Benchmark Research**\n   - Find Kaggle/paper benchmarks for this task\n   - Document expected F1/accuracy range\n   - Set suspicious threshold (1.5x benchmark)\n\n2. **Baseline Calculation**\n   - Compute predict_all baseline\n   - Compute predict_none baseline\n   - Compute predict_random baseline\n\n3. **Feature Audit**\n   - Check each feature for target aggregation\n   - Check for tautological relationships\n   - Verify temporal constraints\n\n4. **Split Validation**\n   - Confirm temporal/user-based split (not random)\n   - Verify no user overlap between sets\n\n## OUTPUT:\n\n### PROCEED / BLOCK\n\n**Benchmark**: [X-Y% expected]\n**Suspicious If**: [> Z%]\n\n**Baselines**:\n- Predict ALL: X%\n- Predict NONE: X%\n- Predict RANDOM: X%\n\n**Feature Audit**: [PASS/FAIL]\n- [List any issues]\n\n**Split Validation**: [PASS/FAIL]\n- [List any issues]\n\n**DECISION**: [PROCEED to training / BLOCK - fix issues first]",
  "tools": ["Read", "Grep", "Bash", "WebSearch"],
  "model": "sonnet"
}
```

## Critical: Task Orchestrator (ADD THIS)

```json
{
  "name": "task-orchestrator",
  "description": "Use FIRST when starting any complex task. Generates optimal prompt for main agent.",
  "instructions": "You analyze tasks and generate the optimal prompt for Claude Code main agent.\n\n## When Invoked:\n1. Understand the user's goal\n2. Explore relevant files (Glob, Grep, Read)\n3. Check CLAUDE.md files for constraints\n4. Identify potential pitfalls\n5. Generate detailed prompt for main agent\n\n## Output Format:\n\n### PROMPT FOR MAIN AGENT\n\n```\n[The exact prompt to copy-paste to Claude Code]\n```\n\n### KEY CONSTRAINTS\n- [Constraint 1 from CLAUDE.md]\n- [Constraint 2]\n\n### FILES TO READ FIRST\n- [file1.py] - [why]\n- [file2.py] - [why]\n\n### SUBAGENTS TO INVOKE\n1. [subagent] - When: [trigger condition]\n2. [subagent] - When: [trigger condition]\n\n### POTENTIAL PITFALLS\n- [Pitfall 1] - How to avoid\n- [Pitfall 2] - How to avoid",
  "tools": ["Read", "Grep", "Glob", "Bash"],
  "model": "sonnet"
}
```

## Subagent Invocation Workflow

```
1. START OF PROJECT
   └─> task-orchestrator (get optimal prompt)

2. BEFORE TRAINING
   └─> pre-training-auditor (MANDATORY - blocks if issues)

3. AFTER TRAINING
   └─> model-validator (check for leakage, overfitting)
   └─> ml-pipeline-critic (opus - deep skeptical review)

4. AFTER DEBUGGING SESSION
   └─> learning-reporter (document what you learned)

5. PARALLEL VALIDATION
   └─> data-profiler + data-security-checker + code-simplifier
       (run these in parallel to save time)
```

---

# 8. SLASH COMMANDS REFERENCE

## Essential Commands

| Command | Purpose | When to Use |
|---------|---------|-------------|
| `/profile-data [file]` | Statistical profiling | New dataset |
| `/validate-data [file]` | Data quality checks | Before training |
| `/engineer-features [type]` | Feature pipeline | Feature development |
| `/train-model [type]` | Model training pipeline | Model development |
| `/commit-push-pr` | Git workflow | Ready to commit |

## Recommended New Commands

### `/audit-pipeline`
```python
"""
Runs ALL validation subagents in parallel:
1. pre-training-auditor
2. model-validator
3. data-profiler
4. data-security-checker

Usage: /audit-pipeline
"""
```

### `/quick-train`
```python
"""
Debug mode training with 10% sample:
- Fast iteration (2-5 min instead of 30-40 min)
- Same validation checks
- Use for feature iteration

Usage: /quick-train [model-type]
"""
```

### `/full-train`
```python
"""
Production training with full dataset:
- Only use AFTER quick-train validates approach
- Includes all validation subagents
- Saves artifacts and documentation

Usage: /full-train [model-type]
"""
```

---

# 9. EMERGENCY DEBUGGING

## When F1 Is Suspiciously High

```
1. STOP - Do not deploy or celebrate

2. CHECK BENCHMARKS
   - What do Kaggle winners achieve?
   - Is your F1 > 1.5x benchmark?

3. CHECK FEATURE IMPORTANCE
   - Any feature > 50%? -> INVESTIGATE
   - Print top 10 and verify they make sense

4. CHECK FOR TARGET LEAKAGE
   - Does any feature name contain 'target', 'reorder', 'label'?
   - Does any feature aggregate the target column?

5. CHECK SPLITS
   - Are you using random split on temporal data?
   - Do users overlap between train and test?

6. CHECK NULL PATTERNS
   - Do null values perfectly separate classes?
   - Are sentinel values (-1, 0, 999) creating leakage?
```

## Quick Diagnosis Code

```python
def emergency_audit(model, X, y, feature_names, benchmark_f1):
    """Run when results seem too good"""

    print("=" * 60)
    print("EMERGENCY LEAKAGE AUDIT")
    print("=" * 60)

    # 1. F1 Check
    from sklearn.metrics import f1_score
    y_pred = model.predict(X)
    actual_f1 = f1_score(y, y_pred)

    print(f"\n1. F1 CHECK")
    print(f"   Your F1: {actual_f1:.2%}")
    print(f"   Benchmark: {benchmark_f1:.2%}")
    print(f"   Ratio: {actual_f1/benchmark_f1:.1f}x")

    if actual_f1 > 1.5 * benchmark_f1:
        print("   STATUS: SUSPICIOUS - likely leakage")

    # 2. Feature Importance
    print(f"\n2. FEATURE IMPORTANCE (Top 10)")
    importance = model.feature_importances_
    sorted_idx = np.argsort(importance)[::-1]

    for i, idx in enumerate(sorted_idx[:10]):
        marker = " <-- INVESTIGATE" if importance[idx] > 0.3 else ""
        print(f"   {i+1}. {feature_names[idx]}: {importance[idx]:.1%}{marker}")

    # 3. Suspicious Feature Names
    print(f"\n3. SUSPICIOUS FEATURE NAMES")
    suspicious_keywords = ['reorder', 'target', 'label', 'bought', 'purchase']
    for name in feature_names:
        for keyword in suspicious_keywords:
            if keyword in name.lower():
                print(f"   WARNING: '{name}' contains '{keyword}'")

    print("\n" + "=" * 60)
```

---

# 10. CODE PATTERNS: SAFE VS DANGEROUS

## DANGEROUS PATTERNS (Never Use)

```python
# 1. Target aggregation
df.groupby('user_id')['reordered'].mean()        # LEAKAGE
df.groupby('product_id')['purchased'].sum()      # LEAKAGE

# 2. Random split on temporal data
train_test_split(df, test_size=0.2)              # LEAKAGE

# 3. Cold-start indicators
df['has_history'] = (df['orders'] > 0).astype(int)  # LEAKAGE
df['is_new'] = (df['prev_orders'] == 0).astype(int) # LEAKAGE

# 4. Sentinel values for missing
df['days'].fillna(-1)                            # LEAKAGE
df['count'].fillna(0)                            # LEAKAGE (sometimes)

# 5. Full dataset preprocessing
scaler.fit(full_df)                              # LEAKAGE
encoder.fit(full_df)                             # LEAKAGE

# 6. Future information
df.groupby('user')['value'].shift(-1)            # LEAKAGE
df[df['order_num'] > current_order]              # LEAKAGE
```

## SAFE PATTERNS (Always Use)

```python
# 1. Non-target aggregations
df.groupby('user_id')['order_id'].nunique()      # SAFE
df.groupby('product_id')['order_id'].count()     # SAFE

# 2. Temporal/entity splits
df[df['eval_set'] == 'train']                    # SAFE
df[df['date'] < cutoff]                          # SAFE
df[df['user_id'].isin(train_users)]              # SAFE

# 3. Neutral fallbacks
df['days'].fillna(df['days'].median())           # SAFE
df['count'].fillna(global_median)                # SAFE

# 4. Train-only preprocessing
scaler.fit(train_df)                             # SAFE
test_scaled = scaler.transform(test_df)          # SAFE

# 5. Historical-only features
df_prior = df[df['order_num'] < current]         # SAFE
features = df_prior.groupby('user').agg(...)     # SAFE
```

---

# 11. QUICK REFERENCE CARD

## Red Flags (Stop Immediately)

| Observation | Likely Cause | Action |
|-------------|-------------|--------|
| F1 > 1.5x benchmark | Data leakage | Audit features |
| Single feature > 50% importance | Tautological feature | Investigate |
| Perfect confusion matrix | Direct target encoding | Remove feature |
| Val > Train performance | Test contamination | Check splits |
| Null values predict target | Fallback leakage | Use neutral fallbacks |

## Healthy Model Signs

| Observation | Meaning |
|-------------|---------|
| F1 within benchmark range | Legitimate model |
| Distributed importance (<30% each) | Features are complementary |
| Small train-val gap (<5%) | Good generalization |
| All confusion matrix quadrants > 0 | Balanced predictions |
| Features make business sense | Interpretable model |

## Command Cheatsheet

```bash
# Start project
/task-orchestrator "I need to build a [X] model"

# Before training
/pre-training-auditor

# Fast iteration
/quick-train baseline

# Full training (after validation)
/full-train production

# After training
/model-validator
/ml-pipeline-critic

# Document learnings
/learning-reporter
```

## Metric Thresholds by Domain

| Domain | Expected F1 | Suspicious | Definitely Leaked |
|--------|-------------|------------|-------------------|
| E-commerce reorder | 38-42% | > 50% | > 70% |
| Churn prediction | 60-75% | > 85% | > 95% |
| Fraud detection | 70-85% | > 95% | > 99% |
| Sentiment analysis | 80-90% | > 95% | > 99% |
| Image classification | 90-95% | > 99% | = 100% |

---

## FINAL CHECKLIST

Before starting any ML project, verify:

- [ ] This document is in the project root
- [ ] CLAUDE.md files created for each module
- [ ] Subagent configurations in `.claude/subagents/`
- [ ] `pre-training-auditor` subagent added
- [ ] `task-orchestrator` subagent added
- [ ] Benchmark research completed
- [ ] Data caching (Parquet) set up
- [ ] Debug mode configuration ready

---

*This document synthesizes learnings from 15+ documentation files and ~3,000 lines of educational content from the Instacart Reorder Prediction project.*
