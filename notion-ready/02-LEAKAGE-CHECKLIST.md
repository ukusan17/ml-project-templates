# Data Leakage Prevention Checklist
*Run before every training*

---

## Red Flags That Mean STOP

| Observation | Cause | Action |
|-------------|-------|--------|
| F1 > 1.5x benchmark | Leakage | Audit features |
| Feature > 50% importance | Tautological | Investigate |
| Perfect confusion matrix | Target encoding | Remove feature |
| Null = one class only | Fallback leakage | Use median |

---

## Feature Audit Questions

For EACH feature, answer:

1. **Does it aggregate target?**
   - `mean(target)`, `sum(target)` → DELETE

2. **Does existence imply target?**
   - `has_history = 1` means reorder → DELETE

3. **Does it use future data?**
   - Order N+1 info for predicting N → DELETE

4. **Do nulls separate classes?**
   - All nulls are negative class → FIX

---

## Banned Patterns

```python
# NEVER:
df.groupby('x')['target'].mean()     # Target agg
df['has_history'] = (count > 0)      # Existence indicator
df['days'].fillna(-1)                # Sentinel value
train_test_split(df)                 # Random on temporal
```

## Safe Patterns

```python
# ALWAYS:
df.groupby('x')['order_id'].count()  # Non-target agg
df['days'].fillna(median)            # Neutral fallback
df[df['eval_set'] == 'train']        # Pre-defined split
df[df['order_num'] < current]        # Historical only
```

---

## Quick Audit Code

```python
# Check feature importance
if max(model.feature_importances_) > 0.5:
    print("WARNING: Investigate dominant feature")

# Check F1 vs benchmark
if actual_f1 > 1.5 * benchmark_f1:
    print("STOP: Likely data leakage")
```
