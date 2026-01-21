# ML Best Practices Prevention Guide

A practical guide for preventing common ML pipeline issues, derived from real-world debugging experience on the Instacart reorder prediction project.

---

## Table of Contents
1. [Data Leakage Prevention](#1-data-leakage-prevention)
2. [Overfitting Prevention](#2-overfitting-prevention)
3. [Train/Validation/Test Split Integrity](#3-trainvalidationtest-split-integrity)
4. [Feature Engineering Best Practices](#4-feature-engineering-best-practices)
5. [Memory Efficiency](#5-memory-efficiency)
6. [Metric Validation](#6-metric-validation)
7. [Pre-Training Checklist](#7-pre-training-checklist)
8. [Post-Training Validation Checklist](#8-post-training-validation-checklist)
9. [Code Patterns to Use/Avoid](#9-code-patterns-to-useavoid)

---

## 1. Data Leakage Prevention

### What is Data Leakage?
Data leakage occurs when information from outside the training dataset is used to create the model, leading to artificially inflated performance metrics.

### Types of Data Leakage

| Type | Description | Example |
|------|-------------|---------|
| **Target Leakage** | Features derived from the target variable | Using `sum(reordered)` to predict `reordered` |
| **Temporal Leakage** | Using future information to predict past events | Using order N+1 data to predict order N |
| **Train-Test Leakage** | Information from test set leaking into training | Fitting scalers on full dataset before split |

### Data Leakage Detection Checklist

- [ ] **Feature Importance Check**
  - If any single feature has >50% importance, INVESTIGATE
  - Normally distributed importance is healthy
  ```python
  importance = model.feature_importances_
  if max(importance) > 0.5:
      print("WARNING: Potential data leakage - dominant feature detected")
  ```

- [ ] **Benchmark Comparison**
  - Compare your metrics to published benchmarks
  - If significantly better than competition winners, suspect leakage
  - Rule of thumb: If F1 is 2x better than Kaggle winners, something is wrong

- [ ] **Feature Definition Audit**
  - For each feature, ask: "Does this use the target variable in any way?"
  - Aggregations like `mean(target)`, `count(target > 0)` are leakage

- [ ] **Temporal Consistency Check**
  - For each feature, ask: "Would this be available at prediction time?"
  - Features using future data are leakage

### BANNED Feature Patterns

```python
# NEVER DO THIS - Direct target aggregation
user_reorder_rate = df.groupby('user_id')['reordered'].mean()  # LEAKAGE!

# NEVER DO THIS - Tautological relationship
order_count = df.groupby(['user_id', 'product_id']).size()  # If count > 0, reordered=1 by definition

# NEVER DO THIS - Future information
next_order_size = df.groupby('user_id')['order_number'].shift(-1)  # TEMPORAL LEAKAGE!
```

### Safe Feature Engineering Patterns

```python
# SAFE - Product-level statistics (not user-specific)
product_popularity = df.groupby('product_id')['order_id'].count()  # Global metric

# SAFE - User behavior patterns (not target-derived)
avg_basket_size = df.groupby(['user_id', 'order_id']).size().groupby('user_id').mean()

# SAFE - Temporal features (historical only)
days_since_last = df['days_since_prior_order']  # From past data only
```

---

## 2. Overfitting Prevention

### Warning Signs of Overfitting

| Sign | Threshold | Action |
|------|-----------|--------|
| Train-Val F1 gap > 0.05 | 5% | Increase regularization |
| Train-Val AUC gap > 0.05 | 5% | Reduce model complexity |
| Val loss increasing while train loss decreasing | N/A | Use early stopping |

### Prevention Strategies

#### Strategy 1: Early Stopping
```python
model = xgb.XGBClassifier(
    early_stopping_rounds=20,  # Stop if no improvement for 20 rounds
    eval_metric=['logloss', 'auc']
)

model.fit(
    X_train, y_train,
    eval_set=[(X_train, y_train), (X_val, y_val)],
    verbose=10
)
```

#### Strategy 2: Regularization
```python
params = {
    'max_depth': 6,           # Limit tree depth
    'min_child_weight': 3,    # Minimum samples in leaf
    'subsample': 0.8,         # Train on 80% of data per round
    'colsample_bytree': 0.8,  # Use 80% of features per tree
    'reg_alpha': 0.1,         # L1 regularization
    'reg_lambda': 1.0,        # L2 regularization
}
```

#### Strategy 3: Cross-Validation
```python
from sklearn.model_selection import StratifiedKFold

cv = StratifiedKFold(n_splits=5, shuffle=True, random_state=42)

for train_idx, val_idx in cv.split(X, y):
    # Train and validate on each fold
    # Average metrics across folds
```

#### Strategy 4: Overfitting Detection Code
```python
def check_overfitting(train_metrics, val_metrics, threshold=0.05):
    """Check for overfitting between train and validation metrics"""
    issues = []

    f1_gap = train_metrics['f1'] - val_metrics['f1']
    auc_gap = train_metrics['auc'] - val_metrics['auc']

    if f1_gap > threshold:
        issues.append(f"F1 overfitting: gap = {f1_gap:.4f}")

    if auc_gap > threshold:
        issues.append(f"AUC overfitting: gap = {auc_gap:.4f}")

    return issues
```

---

## 3. Train/Validation/Test Split Integrity

### Rules for Temporal Data

1. **NEVER use random splits on temporal data**
2. **ALWAYS respect temporal ordering**
3. **Use pre-defined splits when available**

### Correct Splitting Pattern

```python
# CORRECT: Use temporal split
orders = orders.sort_values(['user_id', 'order_number'])

# Use pre-defined eval_set if available
train_orders = orders[orders['eval_set'] == 'prior']
val_orders = orders[orders['eval_set'] == 'train']
test_orders = orders[orders['eval_set'] == 'test']

# WRONG: Random split (causes temporal leakage)
from sklearn.model_selection import train_test_split
train, test = train_test_split(df, test_size=0.2)  # DON'T DO THIS
```

### Validation Code

```python
def validate_no_data_leakage(train_order_ids, val_order_ids):
    """Validate no overlap between train and validation sets"""
    train_set = set(train_order_ids)
    val_set = set(val_order_ids)
    overlap = train_set.intersection(val_set)

    if overlap:
        raise ValueError(f"CRITICAL: {len(overlap)} overlapping IDs between train/val")

    return True
```

### Temporal Feature Engineering Rule

```python
# RULE: For predicting order N, only use data from orders 1 to N-1

# CORRECT: Only use prior orders
user_history = df[(df['user_id'] == current_user) &
                  (df['order_number'] < current_order_number)]

# WRONG: Using all orders (includes future data)
user_history = df[df['user_id'] == current_user]  # LEAKAGE!
```

---

## 4. Feature Engineering Best Practices

### Feature Categories and Safety

| Category | Safety | Example |
|----------|--------|---------|
| **Global Product Stats** | SAFE | Product popularity, reorder probability |
| **User Behavior** | SAFE | Basket size, shopping frequency |
| **Target Aggregations** | DANGER | Any `mean(target)`, `sum(target)` |
| **Tautological** | DANGER | Features perfectly correlated with target |

### Feature Documentation Template

```python
"""
Feature: [feature_name]
Description: [What this feature measures]
Type: [Float/Int/Category]
Range: [Expected value range]
Null Handling: [How nulls are handled]
Leakage Risk: [LOW/MEDIUM/HIGH]
Temporal Constraint: [Only uses data from orders < N]
Use Case: [Why this feature is predictive]
"""
```

### Cold-Start Handling

```python
def apply_cold_start_fallbacks(df, product_stats):
    """
    Handle cases where user-product history doesn't exist

    Strategy:
    - Use neutral fallbacks (median, global average)
    - NEVER use -1 or indicator flags (leaks cold-start status)
    """
    cold_start_mask = df['user_product_feature'].isna()

    # GOOD: Use median (neutral)
    df.loc[cold_start_mask, 'user_product_days_since_last'] = \
        df.loc[~cold_start_mask, 'user_product_days_since_last'].median()

    # GOOD: Use product-level fallback
    df.loc[cold_start_mask, 'user_product_avg_cart_position'] = \
        df.loc[cold_start_mask, 'product_avg_cart_position']

    # BAD: Don't add indicator flag
    # df['has_history'] = (~cold_start_mask).astype(int)  # LEAKAGE!

    return df
```

---

## 5. Memory Efficiency

### Large File Handling Rules

| File Size | Strategy |
|-----------|----------|
| < 100MB | Direct load |
| 100MB - 1GB | Chunked loading |
| > 1GB | Chunked + selective columns |

### Chunked Processing Pattern

```python
def process_large_file_chunked(filepath, chunk_size=100000):
    """Process large CSV files without memory overflow"""

    chunk_results = []

    for chunk in pd.read_csv(filepath, chunksize=chunk_size):
        # Process each chunk
        chunk_agg = chunk.groupby(['user_id', 'product_id']).agg({
            'order_id': 'count',
            'add_to_cart_order': 'mean'
        })
        chunk_results.append(chunk_agg)

    # Combine results
    combined = pd.concat(chunk_results)
    final = combined.groupby(['user_id', 'product_id']).agg({
        'order_id': 'sum',
        'add_to_cart_order': 'mean'
    })

    return final
```

### Memory Optimization Tips

```python
# 1. Optimize dtypes
def optimize_dtypes(df):
    # Convert IDs to int32 (sufficient for most datasets)
    for col in ['user_id', 'product_id', 'order_id']:
        df[col] = df[col].astype(np.int32)

    # Convert floats to float32 (half the memory)
    for col in df.select_dtypes(include=['float64']).columns:
        df[col] = df[col].astype(np.float32)

    # Convert strings to category (huge savings)
    for col in df.select_dtypes(include=['object']).columns:
        df[col] = df[col].astype('category')

    return df

# 2. Load only needed columns
cols_needed = ['user_id', 'product_id', 'reordered']
df = pd.read_csv('large_file.csv', usecols=cols_needed)

# 3. Delete intermediate DataFrames
del intermediate_df
import gc
gc.collect()
```

---

## 6. Metric Validation

### Expected Metric Ranges

Before training, establish baseline expectations:

| Metric | Typical Range | Red Flag |
|--------|--------------|----------|
| F1 Score | 0.30 - 0.60 | > 0.80 (leakage) |
| AUC-ROC | 0.65 - 0.85 | > 0.95 (leakage) |
| Precision | 0.30 - 0.70 | > 0.95 (leakage) |
| Recall | 0.30 - 0.80 | = 1.00 (threshold issue) |

### Threshold Optimization

```python
def find_optimal_threshold(y_true, y_pred_proba):
    """Find threshold that maximizes F1 score"""
    from sklearn.metrics import precision_recall_curve, f1_score

    precision, recall, thresholds = precision_recall_curve(y_true, y_pred_proba)

    # Calculate F1 for each threshold
    f1_scores = 2 * (precision * recall) / (precision + recall + 1e-10)

    # Find optimal
    optimal_idx = np.argmax(f1_scores)
    optimal_threshold = thresholds[optimal_idx] if optimal_idx < len(thresholds) else 0.5
    optimal_f1 = f1_scores[optimal_idx]

    return optimal_threshold, optimal_f1
```

### Confusion Matrix Sanity Check

```python
def validate_confusion_matrix(y_true, y_pred):
    """Check for suspicious confusion matrix patterns"""
    from sklearn.metrics import confusion_matrix

    tn, fp, fn, tp = confusion_matrix(y_true, y_pred).ravel()

    issues = []

    # All positive predictions
    if tn == 0 and fn == 0:
        issues.append("WARNING: Model predicting ALL positive - check threshold")

    # All negative predictions
    if fp == 0 and tp == 0:
        issues.append("WARNING: Model predicting ALL negative - check threshold")

    # Perfect predictions
    if fp == 0 and fn == 0:
        issues.append("CRITICAL: Perfect predictions - likely data leakage")

    return issues
```

---

## 7. Pre-Training Checklist

Run this checklist BEFORE training any model:

### Data Preparation
- [ ] Loaded correct data files
- [ ] Applied appropriate dtype optimizations
- [ ] Handled missing values consistently
- [ ] Verified no duplicate rows

### Feature Engineering
- [ ] No features derived from target variable
- [ ] No future information used
- [ ] All features documented with leakage risk assessment
- [ ] Cold-start cases handled with neutral fallbacks

### Train/Val/Test Split
- [ ] Used temporal split (not random)
- [ ] Verified no overlap between splits
- [ ] Class balance similar across splits
- [ ] Feature distributions similar across splits

### Memory Management
- [ ] Large files processed in chunks
- [ ] Intermediate DataFrames deleted
- [ ] Dtypes optimized

---

## 8. Post-Training Validation Checklist

Run this checklist AFTER training:

### Performance Sanity
- [ ] Metrics within expected ranges
- [ ] Compare to published benchmarks
- [ ] Train-val gap < 5%
- [ ] No single feature dominates importance

### Confusion Matrix
- [ ] All quadrants have non-zero values
- [ ] Predictions not all same class
- [ ] No perfect predictions (suspect leakage)

### Threshold Analysis
- [ ] Default threshold (0.5) evaluated
- [ ] Optimal threshold calculated
- [ ] Business constraints considered

### Documentation
- [ ] Model performance recorded
- [ ] Hyperparameters documented
- [ ] Feature importance logged
- [ ] Training time noted

---

## 9. Code Patterns to Use/Avoid

### Patterns to AVOID

```python
# 1. Target-derived features
user_reorder_rate = df.groupby('user_id')['reordered'].mean()  # LEAKAGE

# 2. Random splitting temporal data
train, test = train_test_split(df, test_size=0.2)  # TEMPORAL LEAKAGE

# 3. Full loading of large files
df = pd.read_csv('huge_file.csv')  # MEMORY CRASH

# 4. Cold-start indicator flags
df['has_history'] = (df['order_count'] > 0).astype(int)  # LEAKAGE

# 5. Fitting on full data before split
scaler = StandardScaler()
scaler.fit(df[features])  # Should only fit on train
train_scaled = scaler.transform(train)
test_scaled = scaler.transform(test)
```

### Patterns to USE

```python
# 1. Safe feature aggregations
product_popularity = df.groupby('product_id')['order_id'].count()  # SAFE

# 2. Temporal splitting
train = df[df['order_number'] < cutoff_order]  # SAFE

# 3. Chunked loading
for chunk in pd.read_csv('huge_file.csv', chunksize=100000):
    process(chunk)  # SAFE

# 4. Neutral fallbacks for cold-start
df.loc[cold_start, 'feature'] = df['feature'].median()  # SAFE

# 5. Fitting only on train
scaler = StandardScaler()
scaler.fit(train[features])  # SAFE
train_scaled = scaler.transform(train)
test_scaled = scaler.transform(test)  # Transform only
```

---

## Quick Reference Card

### Red Flags That Indicate Data Leakage
1. F1 > 0.75 on competitive datasets
2. Single feature > 50% importance
3. Perfect predictions (all TP or TN)
4. AUC > 0.95 on real-world data
5. Features using target aggregations

### Healthy Model Signs
1. Metrics match published benchmarks
2. Distributed feature importance
3. Small train-val gap (< 5%)
4. All confusion matrix quadrants non-zero
5. Clear feature interpretability

### Emergency Debugging Steps
1. Check feature importance distribution
2. Compare metrics to competition benchmarks
3. Audit each feature for target leakage
4. Verify temporal split integrity
5. Review confusion matrix pattern

---

*Guide Version: 1.0*
*Based on: Instacart Reorder Prediction Project*
*Created: 2026-01-19*
