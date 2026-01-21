# Claude Code ML Project Prompt Template

Use this prompt at the START of any new ML project to maximize efficiency and avoid common pitfalls.

---

## THE PROMPT

Copy and paste this into Claude Code at project start:

```
I'm starting a new ML project: [PROJECT_NAME]

**Dataset**: [Brief description of data source, size, key files]
**Target**: [What we're predicting]
**Success Metric**: [F1, AUC, RMSE, etc.]

## EFFICIENCY REQUIREMENTS

Before writing ANY code, apply these rules:

### 1. ARCHITECTURE FIRST
- Create CLAUDE.md files for each domain (data-processing/, feature-engineering/, modeling/)
- Document data file sizes, chunking requirements, and join strategies
- Define expected feature count and types BEFORE implementation

### 2. CONSOLIDATE, DON'T PROLIFERATE
- ONE module per concern (not one script per feature type)
- Use configuration dicts, not copy-paste scripts
- Pattern: `validators.py` with VALIDATION_CONFIGS dict, not `validate_*.py` x 5

### 3. USE SUBAGENTS PROPERLY
- data-profiler: For dataset analysis (invoke via Task tool)
- code-simplifier: For refactoring (invoke via Task tool)
- data-security-checker: For PII/leakage checks (invoke via Task tool)
- DO NOT write scripts that duplicate subagent functionality

### 4. PARALLEL EXECUTION
- Launch independent tasks in parallel via Task tool
- Feature generation scripts are typically independent - run them together
- Don't sequentially execute what can run concurrently

### 5. UTILITIES FIRST
Create scripts/utils/ with:
- data_loader.py (Parquet caching, chunking, dtype optimization)
- metadata.py (standardized metadata saving)
- common.py (progress printing, timing, file checks)

Then import from utils in all scripts. Never duplicate loading/saving logic.

### 6. DATA LEAKAGE PREVENTION
- NEVER aggregate the target variable into features
- Temporal ordering: For predicting order N, only use data from orders 1 to N-1
- If F1 seems too good (>0.75 for most problems), SUSPECT LEAKAGE

### 7. SINGLE ENTRY POINT
Create pipeline/run_pipeline.py that orchestrates everything:
```bash
python -m pipeline.run_pipeline           # Full pipeline
python -m pipeline.run_pipeline --step X  # Single step
python -m pipeline.run_pipeline --dry-run # Preview
```

### 8. DOCUMENTATION HYGIENE
- Update CLAUDE.md after EVERY major learning
- Document banned features with reasons
- Include competitive benchmarks to detect leakage

## PROJECT STRUCTURE

Create this structure:
```
project/
├── CLAUDE.md                    # Root project context
├── data-processing/CLAUDE.md    # Data loading rules
├── feature-engineering/CLAUDE.md # Feature rules, banned features
├── modeling/CLAUDE.md           # Model training, splits, metrics
├── scripts/
│   ├── utils/                   # Shared utilities
│   │   ├── __init__.py
│   │   ├── data_loader.py
│   │   ├── metadata.py
│   │   └── common.py
│   ├── features/                # Consolidated feature modules
│   │   ├── __init__.py
│   │   ├── generators.py        # All feature generation
│   │   └── validators.py        # All validation
│   └── pipeline/                # Orchestration
│       ├── __init__.py
│       └── run_pipeline.py
├── data/processed/              # Generated features
├── modeling/artifacts/          # Models, predictions, metrics
└── web/                         # Dashboard (if needed)
```

## EXECUTION PLAN

1. **Phase 1: Setup** (do this BEFORE any ML code)
   - Create directory structure
   - Create CLAUDE.md files with data specs
   - Create utils/ module
   - Define feature plan in feature-engineering/CLAUDE.md

2. **Phase 2: Features** (use Task tool for parallel execution)
   - Generate features using consolidated generators.py
   - Validate with validators.py
   - Run security checks

3. **Phase 3: Model**
   - Prepare data with configurable script (flags, not variants)
   - Train with hyperparameter search
   - Evaluate and analyze

4. **Phase 4: Iterate**
   - Document learnings in CLAUDE.md
   - Update banned features list
   - Refine based on feature importance

## START NOW

Please acknowledge these rules and:
1. Create the directory structure
2. Set up the initial CLAUDE.md files
3. Create the utils/ module
4. Present me with a feature engineering plan for approval BEFORE implementation
```

---

## QUICK VERSION (for simpler projects)

```
ML Project: [NAME]
Target: [VARIABLE]
Data: [FILES AND SIZES]

Rules:
1. Create CLAUDE.md files first
2. Use scripts/utils/ for shared code (data loading, metadata)
3. Consolidate: ONE validators.py with config dict, not multiple validate_*.py
4. Parallel: Use Task tool to run independent feature generation concurrently
5. If F1 > 0.75, check for data leakage (target in features)
6. Create run_pipeline.py for single entry point

Start with directory structure and CLAUDE.md setup.
```

---

## ANTI-PATTERNS TO AVOID

| Anti-Pattern | What Happens | Better Approach |
|--------------|--------------|-----------------|
| One script per feature type | 5x code duplication | Config dict + one module |
| Writing security check scripts | Duplicates subagent | Use data-security-checker subagent |
| Sequential feature generation | 3x slower | Parallel Task tool calls |
| Loading CSV without caching | 10x slower on reruns | Parquet cache in utils |
| Aggregating target variable | Data leakage, fake metrics | Check banned features list |
| Multiple prepare_data variants | Confusion, drift | One script with flags |
| No single entry point | Manual multi-step runs | run_pipeline.py |

---

## EFFICIENCY CHECKLIST

Before starting implementation, verify:

- [ ] CLAUDE.md files created for each domain
- [ ] Data file sizes documented, chunking rules defined
- [ ] utils/ module created with data_loader.py
- [ ] Feature plan approved before implementation
- [ ] Consolidated modules planned (not one-script-per-thing)
- [ ] Banned features list created (empty is fine)
- [ ] Competitive benchmark documented (to detect leakage)
- [ ] Pipeline orchestration script planned

---

## EXAMPLE: Instacart Project Structure

What we built:
```
scripts/
├── utils/
│   ├── __init__.py
│   ├── data_loader.py      # Parquet caching, chunking
│   ├── metadata.py         # Standardized metadata
│   └── common.py           # Timers, printing
├── features/
│   ├── __init__.py
│   ├── validators.py       # Replaces 4 validate_*.py files
│   └── security.py         # Replaces 4 check_*_security.py files
├── pipeline/
│   ├── __init__.py
│   └── run_pipeline.py     # Single entry point
└── [individual feature generators - could consolidate further]
```

Key learnings documented:
- Banned features: user_product_reorder_rate, user_reorder_ratio
- Expected F1 without leakage: 0.38-0.42
- Parquet caching: 5-10x faster loads
- Chunking required for files >50MB

---

## USAGE

1. Copy the main prompt at project start
2. Let Claude set up the structure
3. Review and approve the feature plan
4. Execute with parallel Task tool calls
5. Document learnings in CLAUDE.md as you go
6. Use the checklist before each major phase
