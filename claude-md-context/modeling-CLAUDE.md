# Modeling Guidelines

## Pipeline Orchestration

**Single entry point for all ML operations:**

```bash
# Full pipeline
python -m pipeline.run_pipeline

# Just feature generation
python -m pipeline.run_pipeline --step features

# Just model training
python -m pipeline.run_pipeline --step train

# Minimal pipeline (skip optional steps)
python -m pipeline.run_pipeline --minimal

# Preview what would run
python -m pipeline.run_pipeline --dry-run

# List available steps
python -m pipeline.run_pipeline --list-steps
```

## Subagent Delegation Rules

ALWAYS use these subagents for their specialized tasks:

1. **data-profiler**:
   - Invoke AFTER creating any features
   - Validate distributions, nulls, ranges
   - Command: Use Task tool with agent_type="data-profiler"

2. **code-simplifier**:
   - Invoke AFTER implementing complex feature engineering
   - Refactor for readability and efficiency
   - Command: Use Task tool with agent_type="code-simplifier"

3. **model-validator**:
   - Invoke AFTER training any model
   - Check for overfitting, data leakage, proper splits
   - Command: Use Task tool with agent_type="model-validator"

4. **data-security-checker**:
   - Invoke when working with user data
   - Verify no PII leakage, proper anonymization
   - Command: Use Task tool with agent_type="data-security-checker"

## Automatic Context Loading

When starting ANY modeling task, first read:
1. `data-processing/CLAUDE.md` - Data constraints and specifications
2. `feature-engineering/CLAUDE.md` - Feature rules and lessons learned
3. `modeling/CLAUDE.md` (this file) - Model training requirements
4. `docs/feature-importance-hypothesis.md` - Which features matter most

This prevents repeated mistakes and maintains consistency.

---

## Target Variable

**Target**: `reordered` (binary classification)
- **1**: Product was reordered (customer bought this product before)
- **0**: First time purchase (customer never bought this product before)

## Data Split Strategy

**CRITICAL: Use the existing eval_set column - DO NOT create random splits**

The dataset comes pre-split using `eval_set` column in orders.csv:
- **'prior'**: Historical data for feature engineering (largest set, ~3.2M orders)
- **'train'**: Training set for model fitting
- **'test'**: Test set for final evaluation

### Why No Random Splitting?
- Data has temporal ordering (order_number)
- Random splits would cause data leakage
- Pre-defined splits respect temporal structure
- Ensures realistic evaluation

```python
# CORRECT: Use eval_set
train_orders = orders[orders['eval_set'] == 'train']
test_orders = orders[orders['eval_set'] == 'test']

# WRONG: Random split (violates temporal ordering)
train, test = train_test_split(df, test_size=0.2)  # DON'T DO THIS
```

## Model Training Rules

This section will be populated as we develop models.

### Placeholder Notes
- Document model architectures and hyperparameters
- Record cross-validation strategies (if used within train set)
- Track performance metrics (F1, precision, recall, AUC)
- Note training time and resource requirements
- Document model serving considerations



## Baseline XGBoost Model

**Trained**: 2026-01-19
**Model File**: `modeling/artifacts/xgboost_baseline.json`

### Performance Metrics (Validation Set)

| Metric | Value |
|--------|-------|
| F1 Score | 0.7489 |
| Precision | 0.5986 |
| Recall | 1.0000 |
| AUC-ROC | 0.8557 |
| Accuracy | 0.5986 |
| Log Loss | 0.6254 |

### Confusion Matrix

```
              Predicted
              0      1
Actual  0   0   555,793
        1   0   828,824
```

### Hyperparameters

| Parameter | Value |
|-----------|-------|
| max_depth | 6 |
| learning_rate | 0.1 |
| n_estimators | 50 |
| subsample | 0.8 |
| colsample_bytree | 0.8 |

### Feature Importance

**Top 3 Features:**
1. `user_product_order_count` (0.0% of importance)
2. `days_since_last_order` (0.0% of importance)
3. `product_reorder_probability` (0.0% of importance)

**Importance by Category:**
- user_product: 87.3%
- temporal: 10.1%
- product: 2.6%

### Threshold Optimization

| Threshold | F1 Score | Precision | Recall |
|-----------|----------|-----------|--------|
| 0.50 (default) | 0.7489 | 0.5986 | 1.0000 |
| 0.538 (optimal) | 0.8313 | 1.0000 | 0.7114 |

### Training Details

- Training samples: 32,434,489
- Validation samples: 1,384,617
- Training time: 53.7 seconds
- Features used: 13

### Model Usage

```python
import xgboost as xgb

# Load model
model = xgb.XGBClassifier()
model.load_model('modeling/artifacts/xgboost_baseline.json')

# Predict
predictions = model.predict(X_new)
probabilities = model.predict_proba(X_new)[:, 1]
```

---

**Status**: Baseline model trained. F1=0.7489, AUC=0.8557
