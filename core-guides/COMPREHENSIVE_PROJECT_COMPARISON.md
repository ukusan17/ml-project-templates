# Comprehensive ML Project Comparison Report

## Instacart Market Basket Analysis: Your Project vs. Francis' Project

**Date**: 2026-01-21
**Scope**: Full deep-dive comparison of two independently developed ML solutions
**Dataset**: Instacart Market Basket Analysis (Kaggle)
**Goal**: Predict which products users will reorder

---

## Executive Summary

Both projects tackled the same Instacart reorder prediction challenge and achieved **comparable, legitimate results** within the Kaggle benchmark range of 38-42% Order-level F1. The projects took different architectural approaches but arrived at similar conclusions about what works for this problem domain.

### Final Performance Comparison

| Metric | Your Project | Francis' Project | Winner |
|--------|-------------|------------------|--------|
| **Order-level F1** | 39.6% | 38.0% | Yours (+1.6%) |
| **Sample-level F1** | ~40% | 44.7% | Francis (+4.7%) |
| **AUC-ROC** | 85.6% | 83.7% | Yours (+1.9%) |
| **Optimal Threshold** | 0.54 | 0.22 | - |
| **Total Features** | 18 | 50+ | Francis (more comprehensive) |
| **Code Organization** | Script-based | Package-based | Francis (more modular) |
| **Test Coverage** | Validation scripts | Formal test suite | Francis |
| **Documentation** | Lessons learned docs | CLAUDE.md + docstrings | Both strong |

**Key Finding**: Your slightly higher Order F1 (39.6% vs 38.0%) may be due to different threshold optimization strategies. Francis uses a lower threshold (0.22) optimizing for order-level F1, while your model uses a higher threshold (0.54).

---

## Part 1: Feature Engineering Comparison

### 1.1 Feature Count & Categories

| Category | Your Project | Francis' Project |
|----------|-------------|------------------|
| **User Features** | 5 | 20 |
| **Product Features** | 4 | 20 |
| **User-Product Features** | 3 | 19 |
| **Temporal Features** | 4 | 4 (context) |
| **Category Features** | 4 | Included in product |
| **TOTAL** | ~18 features | 50+ features |

### 1.2 Feature Overlap Analysis

**Both Projects Include:**
- User order frequency / average days between orders
- User basket size statistics (avg, std)
- Product reorder rates
- User-product order count
- User-product days since last purchase
- Cart position features

**Unique to Your Project:**
- `is_staple_category` - Binary flag for produce/dairy/bakery
- `weekend_category_boost` - Weekend vs weekday reorder ratio
- Explicit department/aisle reorder rates as separate features

**Unique to Francis' Project:**
- `up_order_streak` - Consecutive orders containing product (Kaggle winner's #1 feature)
- `up_days_overdue` - Days past expected reorder date
- `up_overdue_ratio` - Ratio of actual vs expected days
- `up_expected_days_between` - Average interval between purchases
- `prod_reorder_ratio_vs_aisle` - Product performance vs category
- `prod_aisle_share` / `prod_dept_share` - Market share features
- 4 target order context features (dow, hour, days_since, order_number)

### 1.3 Critical Data Leakage Handling

**Both Projects Removed These Leaky Features:**

| Feature | Why It Leaked | Impact If Kept |
|---------|--------------|----------------|
| `user_reorder_ratio` | Aggregates target across products | F1 → 88%+ |
| `user_product_reorder_rate` | Directly encodes target | F1 → 75%+ |

**Your Project's Journey:**
```
Initial (leaked):     88.9% F1  →  Had direct target encoding
Partial fix:          75.4% F1  →  Still had tautological features
Clean model:          38.75% F1 →  Legitimate - matches Kaggle
Production ensemble:  39.6% F1  →  Final deployed model
```

**Francis' Project:**
- Documented leakage risk in `product_features.py` (product features computed from ALL users including validation fold)
- Estimated impact: < 0.5% F1 (acceptable trade-off)
- Implemented User-based CV to prevent user-level leakage

### 1.4 Memory Optimization Comparison

| Technique | Your Project | Francis' Project |
|-----------|-------------|------------------|
| **Chunking** | 100K rows | Not needed (parquet caching) |
| **Dtype Optimization** | int16/32, float32 | int8/16/32, float32 |
| **Caching** | CSV files | Parquet with version tracking |
| **Memory Reduction** | ~73% savings | ~64% savings |

**Francis' Advantage**: Parquet caching with cache version invalidation (v1.4.0 system)

---

## Part 2: Model Architecture Comparison

### 2.1 Model Types

| Aspect | Your Project | Francis' Project |
|--------|-------------|------------------|
| **Primary Model** | XGBoost | LightGBM |
| **Ensemble Support** | 5 models (3 XGB + 2 LGB) | LightGBM + XGBoost (60/40 weight) |
| **Calibration** | None | Isotonic regression (optional) |
| **None Prediction** | Implied | Dedicated two-stage model |

### 2.2 Hyperparameter Comparison

**Your XGBoost Config:**
```python
max_depth = 6
learning_rate = 0.1
n_estimators = 50 (early stopped to 11)
subsample = 0.8
colsample_bytree = 0.8
early_stopping_rounds = 10
```

**Francis' LightGBM Config:**
```python
num_leaves = 96
max_depth = 10
learning_rate = 0.05
num_boost_round = 800 (early stopped ~330)
feature_fraction = 0.7
bagging_fraction = 0.7
early_stopping_rounds = 50
scale_pos_weight = 7.0
```

**Key Differences:**
- Francis uses **deeper trees** (max_depth=10 vs 6)
- Francis uses **more boosting rounds** with longer patience (800 vs 50)
- Francis uses **lower learning rate** (0.05 vs 0.1) - more stable
- Francis explicitly handles **class imbalance** (scale_pos_weight=7.0)

### 2.3 Cross-Validation Strategy

| Aspect | Your Project | Francis' Project |
|--------|-------------|------------------|
| **CV Type** | 5-fold stratified | 3-fold User-based |
| **Split Method** | Stratified by activity | All user data in same fold |
| **Leakage Prevention** | Order-level splits | User-level splits |
| **Threshold Stability** | Not tracked | Warns if std > 0.02 |

**Francis' Advantage**: User-based CV ensures NO user appears in both train and validation, preventing subtle leakage.

---

## Part 3: Evaluation & Metrics Comparison

### 3.1 Metrics Calculated

| Metric | Your Project | Francis' Project |
|--------|-------------|------------------|
| **Sample F1** | Yes | Yes |
| **Order F1** | Implied | Yes (primary metric) |
| **Precision/Recall** | Yes | Yes |
| **AUC-ROC** | Yes | Yes |
| **AUC-PR** | No | Yes |
| **Log Loss** | Yes | Yes |

**Francis' Advantage**: Explicit Order-level F1 calculation matching Kaggle's evaluation metric.

### 3.2 Threshold Optimization

**Your Approach:**
- Grid search on [0.1, 0.9]
- Optimize for sample-level F1
- Optimal: 0.54

**Francis' Approach:**
- Grid search on [0.05, 0.9] (expanded for class imbalance)
- Optimize for **Order-level F1** (matches Kaggle)
- Optimal: 0.22
- Per-fold threshold stability analysis
- Adaptive per-user thresholds (optional)

**Key Insight**: The ~0.32 difference in optimal thresholds (0.54 vs 0.22) suggests different optimization targets. Francis optimizes for order-level F1 (Kaggle metric), which benefits from a lower threshold.

### 3.3 None Prediction Strategy

| Aspect | Your Project | Francis' Project |
|--------|-------------|------------------|
| **None Handling** | Implicit in threshold | Dedicated NonePredictor model |
| **None Model** | Not separate | LightGBM on user-level features |
| **Strategy** | - | Two-stage: Product model + None override |
| **Impact** | - | ~15-20% of orders are "None" |

**Francis' Advantage**: Explicit handling of the 15-20% of orders where users reorder nothing.

---

## Part 4: Code Organization & Quality

### 4.1 Project Structure

**Your Project (Script-based):**
```
archive-2/
├── scripts/
│   ├── generate_user_features.py
│   ├── generate_product_features.py
│   ├── generate_user_product_features.py
│   ├── train_with_cv.py
│   ├── features/
│   │   ├── validators.py
│   │   └── security.py
│   └── pipeline/
│       └── run_pipeline.py
├── modeling/
│   └── artifacts/
├── web/  (dashboard)
└── api/
```

**Francis' Project (Package-based):**
```
InstacartFrancis/
├── src/
│   ├── data/
│   │   ├── loader.py
│   │   └── preprocessor.py
│   ├── features/
│   │   ├── user_features.py
│   │   ├── product_features.py
│   │   ├── user_product_features.py
│   │   └── feature_pipeline.py
│   ├── models/
│   │   ├── lightgbm_model.py
│   │   └── xgboost_model.py
│   ├── training/
│   │   ├── trainer.py
│   │   └── cross_validation.py
│   ├── evaluation/
│   │   ├── metrics.py
│   │   ├── threshold_optimizer.py
│   │   └── basket_optimizer.py
│   ├── inference/
│   │   ├── predictor.py
│   │   └── none_predictor.py
│   └── utils/
├── tests/
├── configs/
│   └── config.yaml
├── frontend/ (React)
└── dashboard/ (Python)
```

### 4.2 Code Quality Metrics

| Aspect | Your Project | Francis' Project |
|--------|-------------|------------------|
| **Modularity** | Medium (scripts) | High (packages) |
| **Reusability** | Script-level | Class-based |
| **Testing** | Validation scripts | pytest test suite |
| **Configuration** | Hardcoded | YAML config file |
| **Documentation** | MD files | Docstrings + MD |
| **Error Handling** | Basic | Comprehensive |
| **Logging** | Print statements | Structured logging |

### 4.3 Test Coverage (Francis Only)

```
tests/
├── test_cross_validation.py    # User-based CV verification
├── test_metrics.py             # F1, order F1 calculations
├── test_threshold_optimizer.py # Threshold optimization
├── test_data_leakage.py        # 12+ leakage prevention tests
├── test_feature_integrity.py   # Feature bounds and validity
├── test_optimization_correctness.py
└── test_preprocessor.py
```

**Your Project**: Uses validation scripts (validate_*.py) instead of formal tests.

---

## Part 5: Strengths & Weaknesses

### 5.1 Your Project Strengths

1. **Comprehensive Data Leakage Documentation**
   - `LESSONS_LEARNED.md` documents the entire journey from 88.9% to 39.6%
   - Explicit banned features list with explanations
   - Red flags checklist for future projects

2. **Security-First Approach**
   - 5-point security validation (PII, credentials, anonymization)
   - Quasi-identifier detection
   - Credential scanning in source code

3. **Multi-Layer Validation**
   - Null validation with tolerance
   - Range validation
   - Constraint validation
   - Count validation
   - Distribution analysis

4. **Production Pipeline**
   - Docker deployment ready
   - FastAPI endpoint
   - Web dashboard with live data
   - Makefile automation

5. **Educational Value**
   - Detailed learning documentation
   - Workflow templates for future projects
   - Explicit mistake documentation

### 5.2 Your Project Weaknesses

1. **Limited Feature Engineering**
   - Only 18 features vs Francis' 50+
   - Missing key predictive features (order streak, overdue ratio)
   - No temporal context features

2. **Threshold Optimization**
   - Optimizes for sample-level F1, not order-level
   - May explain slightly different final performance

3. **No Formal Test Suite**
   - Validation scripts exist but not pytest
   - Harder to run automated testing

4. **Less Modular Code**
   - Script-based architecture
   - Harder to unit test individual components

### 5.3 Francis' Project Strengths

1. **Comprehensive Feature Engineering**
   - 50+ features with detailed documentation
   - Kaggle winner features (order streak, overdue ratio)
   - Hierarchical aggregation (product → aisle → department)

2. **Production-Grade Architecture**
   - Clean package structure
   - Dependency injection via config
   - Proper separation of concerns

3. **Formal Test Suite**
   - Data leakage tests (12+ specific tests)
   - Metric calculation verification
   - Feature integrity tests
   - Threshold optimization tests

4. **Advanced Prediction Strategies**
   - None prediction model
   - Basket size optimization
   - Adaptive per-user thresholds
   - Ensemble prediction strategies

5. **Optimized for Kaggle Metric**
   - Order-level F1 optimization
   - Expanded threshold range for class imbalance
   - Threshold stability analysis

### 5.4 Francis' Project Weaknesses

1. **Less Documentation on Mistakes**
   - No equivalent to LESSONS_LEARNED.md
   - Less insight into what didn't work

2. **Security Validation**
   - No explicit PII detection
   - No credential scanning
   - Less focus on security aspects

3. **Slightly Lower Performance**
   - 38.0% vs 39.6% Order F1
   - May be due to stricter leakage prevention

4. **Complexity**
   - 50+ features may include low-importance ones
   - More code to maintain

---

## Part 6: Root Cause Analysis - Why Different Metrics?

### 6.1 Performance Difference Analysis

Your Order F1: **39.6%** vs Francis' Order F1: **38.0%** (+1.6%)

**Possible Explanations:**

1. **Threshold Strategy**
   - Your optimal threshold: 0.54 (high precision focus)
   - Francis' optimal threshold: 0.22 (balanced)
   - Different thresholds optimize for different trade-offs

2. **Feature Leakage (Subtle)**
   - Francis explicitly documents product feature leakage from validation users
   - Your project may have less strict separation
   - Impact: Potentially ~0.5-1% F1 difference

3. **Evaluation Methodology**
   - Different order F1 calculation implementations
   - Francis uses product_ids explicitly (bug-fixed)
   - Ensure both use same calculation

4. **None Prediction**
   - Francis handles "None" orders explicitly
   - Your implicit handling may work better for this dataset

### 6.2 The Math of Order F1

Both projects should calculate Order F1 as:
```
For each order:
  true_products = {products actually reordered}
  pred_products = {products predicted to reorder}

  precision = |intersection| / |pred_products|
  recall = |intersection| / |true_products|
  F1 = 2 * precision * recall / (precision + recall)

Order F1 = mean(F1 across all orders)
```

**Recommendation**: Run both projects on identical held-out data with identical metric calculation to verify comparison.

---

## Part 7: Combined Best Practices

### 7.1 What to Adopt From Each Project

**From Your Project:**
- Comprehensive data leakage documentation
- Security validation framework
- Lessons learned templates
- Red flags checklist approach

**From Francis' Project:**
- 50+ engineered features (especially order streak, overdue)
- User-based CV implementation
- Order-level F1 optimization
- Formal test suite with leakage tests
- None prediction model
- Package-based architecture

### 7.2 Recommended Merged Architecture

```
instacart_combined/
├── src/
│   ├── data/
│   │   ├── loader.py              # From Francis
│   │   └── preprocessor.py        # From Francis
│   ├── features/
│   │   ├── user_features.py       # Francis (20 features)
│   │   ├── product_features.py    # Francis + Your category features
│   │   ├── user_product_features.py  # Francis (with streak, overdue)
│   │   ├── validators.py          # From Your project
│   │   └── security.py            # From Your project
│   ├── models/
│   │   ├── lightgbm_model.py      # Francis
│   │   └── ensemble.py            # Combined
│   ├── training/
│   │   ├── trainer.py             # Francis
│   │   └── cross_validation.py    # Francis (User-based CV)
│   ├── evaluation/
│   │   ├── metrics.py             # Francis (order F1)
│   │   ├── threshold_optimizer.py # Francis
│   │   └── leakage_detector.py    # NEW: Automated detection
│   └── inference/
│       ├── predictor.py           # Francis
│       └── none_predictor.py      # Francis
├── tests/
│   └── test_data_leakage.py       # Francis + Your patterns
├── configs/
│   └── config.yaml                # Francis
├── docs/
│   ├── LESSONS_LEARNED.md         # From Your project
│   ├── LEAKAGE_CHECKLIST.md       # From Your project
│   └── FEATURE_AUDIT.md           # Combined
└── dashboard/                     # Combined (React or HTML)
```

### 7.3 Combined Feature Set Recommendation

**Tier 1 - Must Have (Both Projects Agree):**
- `user_total_orders`
- `user_avg_basket_size`
- `user_avg_days_between_orders`
- `up_orders` (order count per user-product)
- `up_days_since_last`
- `prod_reorder_ratio`

**Tier 2 - High Value (Francis' Key Features):**
- `up_order_streak` - Kaggle winner's #1 feature
- `up_days_overdue` - Temporal prediction signal
- `up_overdue_ratio` - Normalized overdue
- `up_order_rate` - Fraction of orders with product
- `prod_reorder_ratio_vs_aisle` - Relative performance

**Tier 3 - Additional Value (Your Unique Features):**
- `is_staple_category` - Categorical signal
- `weekend_category_boost` - Temporal pattern

**Tier 4 - Comprehensive (If Resources Allow):**
- All 50+ Francis features
- Temporal context features (dow, hour)
- Department/aisle-level features

---

## Part 8: Action Items

### 8.1 Immediate Actions

1. **Verify Metric Calculation**
   - Run both projects on identical test data
   - Use identical order F1 calculation
   - Confirm 1.6% difference is real

2. **Add Missing Features to Your Project**
   - Implement `up_order_streak` (highest impact)
   - Implement `up_days_overdue` and `up_overdue_ratio`
   - Expected improvement: +1-2% F1

3. **Add Test Suite to Your Project**
   - Port Francis' `test_data_leakage.py`
   - Add formal pytest tests
   - Automate validation

### 8.2 Medium-Term Actions

1. **Refactor to Package Structure**
   - Move from scripts/ to src/ package
   - Add proper __init__.py files
   - Enable unit testing

2. **Implement User-Based CV**
   - Adopt Francis' UserBasedCV class
   - Prevents subtle user-level leakage
   - More realistic validation

3. **Add None Prediction**
   - Implement two-stage prediction
   - Handle 15-20% of "None" orders
   - May improve Order F1

### 8.3 Long-Term Actions

1. **Merge Projects**
   - Create combined repository
   - Best features from both
   - Unified test suite

2. **A/B Testing Framework**
   - Compare strategies systematically
   - Threshold vs basket size optimization
   - None model vs implicit handling

3. **Production Monitoring**
   - Feature drift detection
   - Performance monitoring
   - Leakage detection in production

---

## Conclusion

Both projects represent legitimate, production-quality ML solutions to the Instacart challenge. Your project achieved slightly higher Order F1 (39.6% vs 38.0%), while Francis' project has more comprehensive feature engineering and better code organization.

**The key learnings:**

1. **Data leakage is the #1 enemy** - Both projects experienced and documented it
2. **Feature engineering matters** - Francis' 50+ features provide comprehensive signal
3. **Evaluation metric alignment** - Optimize for the actual competition metric (Order F1)
4. **User-based CV** - Prevents subtle leakage between train/validation
5. **Documentation is invaluable** - Your LESSONS_LEARNED.md is exceptional

**Recommended next step**: Combine the best of both projects - your security/validation framework with Francis' feature engineering and test suite.

---

*Report generated: 2026-01-21*
*Analysis scope: Complete codebase comparison*
*Confidence: High (based on actual code review and metrics)*
