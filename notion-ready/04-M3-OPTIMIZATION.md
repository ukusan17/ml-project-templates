# M3 Mac ML Optimization
*Speed up training 5-10x*

---

## The Reality

| Library | GPU on M3? | Solution |
|---------|-----------|----------|
| XGBoost | NO | CPU: `n_jobs=-1` |
| LightGBM | NO | CPU: `n_jobs=-1` |
| CatBoost | NO | CPU: `n_jobs=-1` |
| PyTorch | YES | `device='mps'` |
| TensorFlow | YES | tensorflow-metal |
| MLX | YES | Apple native |

---

## CPU Optimization

```python
# XGBoost - use all cores
model = xgb.XGBClassifier(
    n_jobs=-1,           # All cores
    tree_method='hist',  # Faster algorithm
    early_stopping_rounds=20
)

# LightGBM - use all cores
model = lgb.LGBMClassifier(
    n_jobs=-1,
    num_threads=0  # Auto-detect
)
```

---

## Data Loading (10x Faster)

```python
# SLOW: CSV (~30 sec for 500MB)
df = pd.read_csv('data.csv')

# FAST: Parquet (~3 sec for 500MB)
df = pd.read_parquet('data.parquet')

# One-time conversion
pd.read_csv('file.csv').to_parquet('file.parquet')
```

---

## Debug Mode (Essential)

```python
# Fast iteration: 10% sample
DEBUG_MODE = True
SAMPLE_FRAC = 0.1

if DEBUG_MODE:
    df = df.sample(frac=SAMPLE_FRAC, random_state=42)
    print(f"Debug: {len(df):,} samples")
```

---

## Memory Optimization

```python
# Reduce memory 50-75%
df['user_id'] = df['user_id'].astype('int32')
df['float_col'] = df['float_col'].astype('float32')
df['category'] = df['category'].astype('category')
```

---

## Expected Training Times (M3 Pro)

| Rows | Debug (10%) | Full |
|------|-------------|------|
| 100K | 30 sec | 5 min |
| 1M | 2 min | 20 min |
| 10M | 10 min | 2 hours |

**Rule**: Always use debug mode until confident.
