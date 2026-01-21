# Feature Engineering Guidelines

## Consolidated Modules

Use the consolidated validation and security modules:

```bash
# Validate all features
python -m features.validators all

# Run security checks
python -m features.security all

# Or validate specific feature type
python -m features.validators product
python -m features.security user_product
```

## BANNED FEATURES (Data Leakage)

**NEVER USE THESE FEATURES** - they encode the target variable:

| Feature | Why It's Banned | Detection Sign |
|---------|-----------------|----------------|
| `user_product_reorder_rate` | Directly encodes `reordered` count | F1 > 0.75 |
| `user_reorder_ratio` | Aggregates `reordered` across products | Unrealistic metrics |
| Any aggregation of `reordered` | Target leakage | Model too good to be true |

**Expected F1 without leakage: 0.38-0.42** (Kaggle competitive benchmark)
**If your F1 > 0.75, SUSPECT DATA LEAKAGE**

These features were removed after detection:
- `user_product_reorder_rate` - removed from `generate_user_product_features.py`
- `user_reorder_ratio` - removed from `generate_user_features.py`

## Critical Constraint: Temporal Data Leakage Prevention

**RULE: For predicting order N, only use data from orders 1 to N-1**

When engineering features, ensure strict temporal ordering:
- Use `order_number` to track sequence
- Filter historical data: `df[df['order_number'] < current_order_number]`
- Never peek into future orders when creating features

Example:
```python
# CORRECT: Only use prior orders
user_history = df[(df['user_id'] == current_user) &
                  (df['order_number'] < current_order_number)]

# WRONG: Using all orders (includes future data)
user_history = df[df['user_id'] == current_user]
```

## Feature Development

This section will be populated as we discover useful features.

### Placeholder Notes
- Document each feature with clear description
- Include feature calculation logic
- Note any temporal dependencies
- Track feature importance from models
- Record computational cost for expensive features

---

**Status**: Initial setup. Add feature rules as we discover them during EDA and modeling.


## Temporal Features

Generated: 2026-01-17

### Feature Descriptions

1. **days_since_last_order**
   - Description: Days between current order and previous order for the user
   - Type: Float
   - Null handling: NULL for first orders (user's order_number = 1)
   - Expected nulls: 206,209 (one per user)
   - Range: [0, ∞)
   - Use case: Measures user engagement frequency and recency

2. **order_frequency**
   - Description: Average days between orders for each user (historical mean)
   - Type: Float
   - Null handling: No nulls (calculated from all prior orders)
   - Range: [0, ∞)
   - Calculation: Mean of days_since_prior_order (excluding first order)
   - Use case: User ordering cadence pattern - identifies regular vs irregular shoppers

3. **day_of_week_preference**
   - Description: Most common day of week for user's orders
   - Type: Integer
   - Null handling: No nulls
   - Range: [0, 6] (day of week)
   - Calculation: Mode of order_dow
   - Use case: Predict preferred ordering day - target marketing and delivery optimization

4. **hour_of_day_preference**
   - Description: Most common hour of day for user's orders
   - Type: Integer
   - Null handling: No nulls
   - Range: [0, 23]
   - Calculation: Mode of order_hour_of_day
   - Use case: Predict preferred ordering time - optimize delivery windows and promotions

### Temporal Constraint Compliance

All features respect temporal ordering:
- For order N, only data from orders 1 to N-1 is used
- Features are calculated per-user based on historical behavior
- No future data leakage
- Consistent with `feature-engineering/CLAUDE.md` temporal constraints

### Data Security

- No PII in features ✓
- user_id is anonymized (integer hash) ✓
- Features are aggregated and non-identifiable ✓
- Passed security validation: 2026-01-17

### Validation Results

- Total rows: 3,421,083
- Null counts:
  - days_since_last_order: 206,209 (expected for first orders) ✓
  - order_frequency: 0 ✓
  - day_of_week_preference: 0 ✓
  - hour_of_day_preference: 0 ✓
- All range checks passed ✓
- All distribution checks passed ✓

### Output

- File: `data/processed/temporal_features.csv`
- Format: CSV with 7 columns (order_id, user_id, order_number + 4 features)
- Size: 3.4M orders × 7 columns

### Usage Example

```python
import pandas as pd

# Load temporal features
features = pd.read_csv('data/processed/temporal_features.csv')

# Join with order_products for model training
order_products = pd.read_csv('order_products__train.csv')
train_data = order_products.merge(features, on='order_id', how='left')

# Use features for predicting reorders
# Model: reordered ~ days_since_last_order + order_frequency + ...
```
