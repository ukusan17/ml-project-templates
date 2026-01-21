# Data Processing Guidelines

## Quick Start

Use the centralized utilities for all data loading:

```python
from scripts.utils.data_loader import (
    load_with_parquet_cache,
    load_csv_chunked,
    optimize_dtypes
)

# Automatic Parquet caching (5-10x faster on subsequent loads)
orders = load_with_parquet_cache('orders.csv')

# Chunked loading for large files (REQUIRED for order_products__prior.csv)
for chunk in load_csv_chunked('order_products__prior.csv'):
    process(chunk)
```

## File Specifications

| File | Size | Rows (approx) | Description |
|------|------|---------------|-------------|
| orders.csv | 104M | ~3.4M | Customer order metadata |
| products.csv | 2.1M | ~50K | Product catalog with aisle/department links |
| order_products__prior.csv | 551M | ~32M | Historical order-product relationships (MUST CHUNK) |
| order_products__train.csv | 24M | ~1.3M | Training set order-product relationships |
| aisles.csv | 2.5K | 134 | Aisle categories |
| departments.csv | 270B | 21 | Department categories |

## Loading Rules

### CRITICAL: Memory Management
- **NEVER load order_products__prior.csv fully into memory**
- **ALWAYS use pandas chunksize=100000 for order_products__prior.csv**
- Other files can be loaded normally

```python
# CORRECT: Chunked loading
for chunk in pd.read_csv('order_products__prior.csv', chunksize=100000):
    process(chunk)

# WRONG: Full loading (will cause memory issues)
df = pd.read_csv('order_products__prior.csv')  # DON'T DO THIS
```

## Key Columns

| Column | Description | Values/Range |
|--------|-------------|--------------|
| eval_set | Data split indicator | 'prior', 'train', 'test' |
| reordered | Target variable (binary) | 0 = first time, 1 = reordered |
| order_dow | Day of week | 0-6 (0=Sunday or Monday, verify) |
| order_hour_of_day | Hour of day | 0-23 |
| days_since_prior_order | Days between orders | Float, NaN for first orders |
| add_to_cart_order | Product sequence in cart | Integer (1, 2, 3, ...) |
| order_number | User's Nth order | Integer (1, 2, 3, ...) |

## Data Observations

- **days_since_prior_order**: Contains NaN values for users' first orders
- **Average order interval**: ~11 days between orders
- **Eval set distribution**: Most data is in 'prior', smaller portions in 'train' and 'test'

## Join Strategy

Relational structure for combining datasets:

```
orders.csv (order_id, user_id, eval_set, order_number, order_dow, order_hour_of_day, days_since_prior_order)
    ↓ [join on order_id]
order_products__*.csv (order_id, product_id, add_to_cart_order, reordered)
    ↓ [join on product_id]
products.csv (product_id, product_name, aisle_id, department_id)
    ↓ [join on aisle_id]        ↓ [join on department_id]
aisles.csv (aisle_id, aisle)    departments.csv (department_id, department)
```

### Join Order Recommendations
1. Start with orders.csv (smallest, contains eval_set for filtering)
2. Join with order_products (use appropriate split: prior/train/test)
3. Join with products, aisles, departments as needed
4. Always filter by eval_set early to reduce data volume


## Data Exploration Findings (2026-01-17)

### Validated Statistics
- Total users: 206,209
- Total orders: 3,421,083
- Total products: 49,688
- Avg orders per user: 16.59
- Reorder rate (train): 59.86%
- Reorder rate (prior): 58.97%
- Overall reorder rate: 59.01%
- Avg products per order (train): 10.55
- Avg products per order (prior): 10.09

### eval_set Distribution
- prior: 3,214,874 orders (93.97%)
- train: 131,209 orders (3.84%)
- test: 75,000 orders (2.19%)

### Referential Integrity
- ✓ All foreign keys validated
- ✓ products → aisles: 0 missing
- ✓ products → departments: 0 missing
- ✓ train → orders: 0 missing
- ✓ train → products: 0 missing
- ✓ prior → orders: 0 missing
- ✓ prior → products: 0 missing

### Quality Checks Passed
- ✓ days_since_prior_order NaNs match order_number=1 (206,209 nulls)
- ✓ order_number sequential per user (sampled 1000 users)
- ✓ Value ranges valid (order_dow: 0-6, order_hour_of_day: 0-23)
- ✓ No data quality issues found

### Temporal Patterns
- Peak ordering day: 0
- Peak ordering hour: 10
- Avg days between orders: 11.11

**Analysis completed:** 2026-01-17 13:48:31
**Runtime:** Part 1: 1.89s, Part 2: 7.76s, Part 3: 11.4s
