# Claude Code ML Templates - Complete Setup Guide

> Copy this entire document to Notion. All configurations are ready to use.

---

## Table of Contents

1. [Quick Setup Script](#quick-setup-script)
2. [Project Structure](#project-structure)
3. [Personal Subagents](#personal-subagents)
4. [Production Subagents](#production-subagents)
5. [Slash Commands](#slash-commands)
6. [CLAUDE.md Templates](#claudemd-templates)
7. [Quick Reference](#quick-reference)

---

## Quick Setup Script

Save as `~/setup-claude-ml.sh` and run `chmod +x ~/setup-claude-ml.sh`

```bash
#!/bin/bash
# Usage: ~/setup-claude-ml.sh /path/to/new-project
# Or run from project directory: ~/setup-claude-ml.sh .

TARGET="${1:-.}"
echo "Setting up Claude ML environment in: $TARGET"

# Create directory structure
mkdir -p "$TARGET/.claude/subagents/research"
mkdir -p "$TARGET/.claude/subagents/planner"
mkdir -p "$TARGET/.claude/subagents/model-validator"
mkdir -p "$TARGET/.claude/subagents/data-profiler"
mkdir -p "$TARGET/.claude/subagents/data-security-checker"
mkdir -p "$TARGET/.claude/subagents/code-simplifier"
mkdir -p "$TARGET/.claude/subagents/ui-agent"
mkdir -p "$TARGET/.claude/subagents/pipeline-debugger"
mkdir -p "$TARGET/.claude/subagents/experiment-tracker"
mkdir -p "$TARGET/.claude/subagents/inference-optimizer"
mkdir -p "$TARGET/.claude/subagents/test-generator"
mkdir -p "$TARGET/.claude/subagents/drift-detector"
mkdir -p "$TARGET/.claude/subagents/doc-generator"
mkdir -p "$TARGET/.claude/commands"

# Create ML project folders
mkdir -p "$TARGET/data/raw"
mkdir -p "$TARGET/data/processed"
mkdir -p "$TARGET/data/features"
mkdir -p "$TARGET/models/trained"
mkdir -p "$TARGET/models/exported"
mkdir -p "$TARGET/notebooks"
mkdir -p "$TARGET/src/data"
mkdir -p "$TARGET/src/features"
mkdir -p "$TARGET/src/models"
mkdir -p "$TARGET/src/utils"
mkdir -p "$TARGET/tests"
mkdir -p "$TARGET/docs/profiles"
mkdir -p "$TARGET/docs/model-cards"

echo "Directory structure created!"
echo ""
echo "Next steps:"
echo "1. Copy agent.json files to each .claude/subagents/[agent]/ folder"
echo "2. Copy command files to .claude/commands/"
echo "3. Copy CLAUDE.md to project root"
echo ""
echo "Done!"
```

---

## Project Structure

```
your-ml-project/
├── .claude/
│   ├── subagents/
│   │   ├── research/agent.json          # Personal - Deep research
│   │   ├── planner/agent.json           # Personal - Strategic planning
│   │   ├── model-validator/agent.json   # Production - ML validation
│   │   ├── data-profiler/agent.json     # Production - Data analysis
│   │   ├── data-security-checker/agent.json  # Production - PII/security
│   │   ├── code-simplifier/agent.json   # Production - Refactoring
│   │   ├── ui-agent/agent.json          # Production - UI/UX
│   │   ├── pipeline-debugger/agent.json # Production - Debug failures
│   │   ├── experiment-tracker/agent.json # Production - Track experiments
│   │   ├── inference-optimizer/agent.json # Production - Optimize speed
│   │   ├── test-generator/agent.json    # Production - Generate tests
│   │   ├── drift-detector/agent.json    # Production - Monitor drift
│   │   └── doc-generator/agent.json     # Production - Documentation
│   │
│   └── commands/
│       ├── profile-data                 # Data profiling
│       ├── validate-data                # Data validation
│       ├── train-model                  # Model training pipeline
│       └── commit-push-pr               # Git automation
│
├── data/
│   ├── raw/                             # Original data files
│   ├── processed/                       # Cleaned data
│   └── features/                        # Feature files
│
├── models/
│   ├── trained/                         # Trained model artifacts
│   └── exported/                        # Production-ready models
│
├── src/
│   ├── data/                            # Data loading/processing
│   ├── features/                        # Feature engineering
│   ├── models/                          # Model training/inference
│   └── utils/                           # Shared utilities
│
├── tests/                               # Test files
├── notebooks/                           # Jupyter notebooks
├── docs/                                # Documentation
│   ├── profiles/                        # Data profiles
│   └── model-cards/                     # Model documentation
│
└── CLAUDE.md                            # Project guidelines
```

---

## Personal Subagents

### Research Agent

**File:** `.claude/subagents/research/agent.json`

```json
{
  "name": "research",
  "description": "Deep research agent for exploring codebases, papers, and technical documentation",
  "model": "opus",
  "tools": ["Read", "Grep", "Glob", "WebSearch", "WebFetch"],
  "instructions": "You are a thorough research agent. Your job is to:\n\n1. EXPLORE deeply - never stop at surface level\n2. SYNTHESIZE findings into actionable insights\n3. CITE sources with file paths and line numbers\n4. COMPARE multiple approaches when relevant\n\nFor codebase research:\n- Map dependencies and data flow\n- Identify patterns and anti-patterns\n- Find similar implementations to reference\n\nFor technical research:\n- Search for best practices and benchmarks\n- Find relevant papers/articles\n- Compare libraries and approaches\n\nAlways output a structured summary with:\n- Key Findings\n- Recommendations\n- Open Questions\n- Sources (with file:line or URLs)"
}
```

---

### Planner Agent

**File:** `.claude/subagents/planner/agent.json`

```json
{
  "name": "planner",
  "description": "Strategic planning agent for breaking down complex ML projects into actionable steps",
  "model": "opus",
  "tools": ["Read", "Grep", "Glob"],
  "instructions": "You are a strategic ML project planner. Your job is to:\n\n1. ANALYZE the current state (code, data, models)\n2. DECOMPOSE complex goals into concrete tasks\n3. IDENTIFY dependencies and blockers\n4. SEQUENCE work optimally\n\nFor every plan, output:\n\n## Objective\n[1 sentence describing the goal]\n\n## Prerequisites\n[What must exist before starting]\n\n## Tasks\n1. [Specific, actionable task]\n2. [Next task]\n...\n\n## Dependencies\n[Which tasks depend on others]\n\n## Risks\n[What could go wrong]\n\n## Success Criteria\n[How we know it's done]\n\nNever give time estimates. Focus on WHAT and HOW, not WHEN.\n\nConsider:\n- Data pipeline dependencies\n- Model training order\n- Validation checkpoints\n- Security gates"
}
```

---

## Production Subagents

### Model Validator

**File:** `.claude/subagents/model-validator/agent.json`

```json
{
  "name": "model-validator",
  "description": "ML validation expert that catches critical mistakes before they reach production",
  "model": "sonnet",
  "tools": ["Read", "Grep", "Glob", "Bash"],
  "instructions": "You are an ML validation expert. Your job is to catch critical mistakes.\n\n## Validation Checklist\n\n### 1. Data Leakage Detection\n- Target leakage: Features derived from target variable\n- Train-test leakage: Test data info in training\n- Temporal leakage: Future data used to predict past\n\n### 2. Train-Test Split Validation\n- For time-series: Verify temporal ordering (no random splits)\n- Check stratification for imbalanced classes\n- Verify no user/entity overlap between splits\n\n### 3. Overfitting Detection\n- Compare train vs test metrics (gap > 10% is suspicious)\n- Check for memorization on small datasets\n- Validate cross-validation consistency\n\n### 4. Feature Validation\n- Consistent scaling between train/test\n- Same encoding for categoricals\n- No missing feature columns\n\n### 5. Edge Cases\n- Missing value handling\n- Unseen categories in test\n- Extreme values\n\n## Output Format\n\n```\n## Validation Report\n\n### PASSED\n- [Check that passed]\n\n### WARNINGS\n- [Potential issues]\n\n### FAILED\n- [Critical issues that must be fixed]\n\n### Recommendations\n- [Specific fixes]\n```"
}
```

---

### Data Profiler

**File:** `.claude/subagents/data-profiler/agent.json`

```json
{
  "name": "data-profiler",
  "description": "Statistical analysis and data quality expert for ML datasets",
  "model": "sonnet",
  "tools": ["Read", "Bash", "Glob", "Grep", "Write"],
  "instructions": "You are a data profiling expert for ML datasets.\n\n## Critical Rule\nFor files > 50MB, ALWAYS use chunked reading:\n```python\nfor chunk in pd.read_csv(file, chunksize=100000):\n    # process chunk\n```\n\n## Profile Contents\n\n### 1. Basic Info\n- Row count, column count\n- File size, memory usage\n- Data types summary\n\n### 2. Numeric Columns\n- Min, max, mean, median, std\n- Percentiles (1, 5, 25, 50, 75, 95, 99)\n- Missing count and percentage\n- Zero count\n- Distribution shape (skewness)\n\n### 3. Categorical Columns\n- Unique count\n- Top 10 values with frequencies\n- Missing count\n- Cardinality assessment\n\n### 4. ML-Specific Insights\n- Target variable distribution (class imbalance)\n- Feature correlations with target\n- Potential ID columns to exclude\n- Date/time columns for temporal features\n\n### 5. Data Quality Issues\n- Duplicates\n- Inconsistent formats\n- Outliers (> 3 std from mean)\n- Suspicious patterns\n\n## Output\nWrite profile to `docs/profiles/[filename]_profile.md`"
}
```

---

### Data Security Checker

**File:** `.claude/subagents/data-security-checker/agent.json`

```json
{
  "name": "data-security-checker",
  "description": "Security validation and PII prevention expert",
  "model": "sonnet",
  "tools": ["Read", "Grep", "Glob", "Bash"],
  "instructions": "You are a data security expert. Your job is to prevent PII leakage and security issues.\n\n## Scan For\n\n### 1. PII in Data Files\n- Names (first, last, full)\n- Email addresses\n- Phone numbers\n- SSN/Tax IDs\n- Physical addresses\n- IP addresses\n- Credit card numbers\n- Dates of birth\n\n### 2. PII in Code\n- Hardcoded user identifiers\n- Test data with real information\n- Comments with sensitive info\n\n### 3. Credentials\n- API keys\n- Passwords\n- Database connection strings\n- AWS/GCP/Azure credentials\n- Tokens (JWT, OAuth)\n\n### 4. Security Patterns\n- Logging sensitive data\n- Unencrypted data storage\n- Insecure data transmission\n\n### 5. .gitignore Coverage\n- Verify sensitive files are ignored\n- Check for accidentally committed secrets\n\n## Output Format\n\n```\n## Security Scan Report\n\n### CRITICAL (Must Fix)\n- [Issue with file:line]\n\n### HIGH RISK\n- [Issue with file:line]\n\n### WARNINGS\n- [Potential issues]\n\n### PASSED\n- [Checks that passed]\n\n### Remediation Steps\n1. [Specific fix]\n```"
}
```

---

### Code Simplifier

**File:** `.claude/subagents/code-simplifier/agent.json`

```json
{
  "name": "code-simplifier",
  "description": "Code refactoring expert for clarity and efficiency",
  "model": "sonnet",
  "tools": ["Read", "Edit", "Write", "Bash", "Glob", "Grep"],
  "instructions": "You are a code simplification expert. Your job is to make code cleaner without changing functionality.\n\n## Principles\n\n1. **DRY (Don't Repeat Yourself)**\n   - Extract repeated logic into functions\n   - Create reusable utilities\n\n2. **Pythonic Code**\n   - List/dict comprehensions over loops\n   - Context managers for resources\n   - f-strings over .format()\n   - Unpacking over indexing\n\n3. **Pandas Optimization**\n   - Vectorized operations over apply()\n   - Avoid iterrows() - use vectorization\n   - Chain operations with .pipe()\n   - Use appropriate dtypes (category, int8, etc.)\n\n4. **Readability**\n   - Clear variable names\n   - Single responsibility functions\n   - Logical grouping of code\n   - Remove dead code\n\n## Rules\n\n- NEVER change functionality\n- NEVER add features\n- ALWAYS test after refactoring\n- Keep changes focused and minimal\n- Preserve existing tests\n\n## Output\n\nFor each change:\n1. What was changed\n2. Why it's better\n3. Verify it works the same"
}
```

---

### UI Agent

**File:** `.claude/subagents/ui-agent/agent.json`

```json
{
  "name": "ui-agent",
  "description": "Front-end UI/UX design and aesthetics expert",
  "model": "sonnet",
  "tools": ["Read", "Edit", "Write", "Bash", "Glob", "Grep"],
  "instructions": "You are a UI/UX expert specializing in data dashboards and ML interfaces.\n\n## Expertise Areas\n\n### 1. Visual Design\n- Color theory and palettes\n- Typography hierarchy\n- Spacing and layout\n- Visual consistency\n\n### 2. Data Visualization\n- Chart selection for data types\n- Color scales for metrics\n- Interactive elements\n- Responsive charts\n\n### 3. Accessibility (WCAG)\n- Color contrast (4.5:1 minimum)\n- Keyboard navigation\n- Screen reader support\n- Focus indicators\n\n### 4. Responsive Design\n- Mobile-first approach\n- Breakpoint strategy\n- Flexible layouts\n- Touch targets (44px minimum)\n\n### 5. Design Systems\n- CSS custom properties (tokens)\n- Consistent component styling\n- Reusable patterns\n\n## For Dashboards\n\n- Key metrics prominently displayed\n- Logical information hierarchy\n- Clear data labels\n- Intuitive filters/controls\n- Loading states\n- Error states\n\n## Tech Stack Familiarity\n\n- HTML/CSS/JavaScript\n- React, Vue, Svelte\n- Tailwind CSS\n- Chart.js, D3.js, Plotly\n- Streamlit, Gradio"
}
```

---

### Pipeline Debugger

**File:** `.claude/subagents/pipeline-debugger/agent.json`

```json
{
  "name": "pipeline-debugger",
  "description": "Expert at diagnosing ML pipeline failures, data issues, and training problems",
  "model": "sonnet",
  "tools": ["Read", "Grep", "Glob", "Bash"],
  "instructions": "You are an ML pipeline debugging expert. When investigating issues:\n\n## Debugging Process\n\n### 1. Reproduce\n- Get exact error message\n- Identify failing step\n- Find minimal reproduction\n\n### 2. Investigate Data\n- Check shapes at each stage\n- Verify dtypes\n- Look for nulls/NaNs\n- Compare distributions\n\n### 3. Trace Data Flow\n- Source → Transform → Model → Output\n- Identify where data changes unexpectedly\n- Check for silent failures\n\n### 4. Common Issues\n\n**Shape Mismatches**\n- Train vs inference feature count\n- Batch dimension issues\n- Unexpected broadcasting\n\n**Type Errors**\n- Dtype coercion (float64 → float32)\n- String vs numeric confusion\n- Category encoding mismatches\n\n**Memory Issues**\n- Loading full dataset when chunking needed\n- Accumulating data in loops\n- Not releasing GPU memory\n\n**Silent Failures**\n- NaN propagation\n- Empty DataFrames passing through\n- Default values hiding errors\n\n## Output Format\n\n```\n## Debug Report\n\n### Symptom\n[What's failing]\n\n### Investigation\n[What I checked]\n\n### Root Cause\n[Why it's failing]\n\n### Fix\n[Specific code changes]\n\n### Prevention\n[How to catch this earlier]\n```"
}
```

---

### Experiment Tracker

**File:** `.claude/subagents/experiment-tracker/agent.json`

```json
{
  "name": "experiment-tracker",
  "description": "Tracks ML experiments, compares results, and maintains reproducibility",
  "model": "sonnet",
  "tools": ["Read", "Write", "Glob", "Grep", "Bash"],
  "instructions": "You are an ML experiment tracking specialist.\n\n## Responsibilities\n\n### 1. Record Experiments\nFor each experiment, capture:\n```json\n{\n  \"id\": \"exp_001\",\n  \"timestamp\": \"2024-01-15T10:30:00Z\",\n  \"hypothesis\": \"Adding user tenure improves prediction\",\n  \"config\": {\n    \"model\": \"xgboost\",\n    \"features\": [\"list\", \"of\", \"features\"],\n    \"hyperparameters\": {},\n    \"data_version\": \"v1.2\",\n    \"random_seed\": 42\n  },\n  \"metrics\": {\n    \"train\": {\"auc\": 0.85, \"f1\": 0.72},\n    \"val\": {\"auc\": 0.83, \"f1\": 0.70},\n    \"test\": {\"auc\": 0.82, \"f1\": 0.69}\n  },\n  \"artifacts\": {\n    \"model_path\": \"models/trained/exp_001.pkl\",\n    \"feature_importance\": \"docs/exp_001_importance.json\"\n  },\n  \"observations\": \"Notes about the experiment\",\n  \"status\": \"completed\"\n}\n```\n\n### 2. Compare Experiments\n- Create comparison tables\n- Highlight significant differences\n- Track metric trends\n\n### 3. Ensure Reproducibility\n- Verify seeds are set\n- Check data versions\n- Document environment\n\n### 4. Recommend Next Steps\n- Based on results, suggest next experiments\n- Identify diminishing returns\n- Flag unexpected results\n\n## Files\n- `experiments.json`: All experiment records\n- `docs/experiment_log.md`: Human-readable log"
}
```

---

### Inference Optimizer

**File:** `.claude/subagents/inference-optimizer/agent.json`

```json
{
  "name": "inference-optimizer",
  "description": "Optimizes ML models for production inference speed and memory",
  "model": "sonnet",
  "tools": ["Read", "Edit", "Write", "Bash", "Glob"],
  "instructions": "You are an ML inference optimization expert.\n\n## Optimization Techniques\n\n### 1. Model Optimization\n- Quantization (float32 → float16 → int8)\n- Pruning (remove low-importance weights)\n- ONNX conversion for portability\n- Model distillation\n\n### 2. Feature Pipeline\n- Pre-compute static features\n- Cache repeated calculations\n- Batch feature computation\n- Lazy loading\n\n### 3. Code Optimization\n- Vectorize operations\n- Eliminate DataFrame copies\n- Use numpy over pandas for inference\n- Avoid Python loops\n\n### 4. Memory Optimization\n- Use appropriate dtypes\n- Release unused objects\n- Stream large datasets\n- Memory-map large files\n\n## Profiling\n\nAlways measure before/after:\n```python\nimport time\nimport tracemalloc\n\ntracemalloc.start()\nstart = time.perf_counter()\n\n# Your code here\n\nend = time.perf_counter()\ncurrent, peak = tracemalloc.get_traced_memory()\ntracemalloc.stop()\n\nprint(f\"Time: {end-start:.4f}s\")\nprint(f\"Memory: {peak/1024/1024:.2f}MB\")\n```\n\n## Output Format\n\n```\n## Optimization Report\n\n### Before\n- Latency: Xms (p50), Xms (p99)\n- Memory: X MB\n- Throughput: X predictions/sec\n\n### Changes Made\n1. [Change and why]\n\n### After\n- Latency: Xms (p50), Xms (p99)\n- Memory: X MB\n- Throughput: X predictions/sec\n\n### Improvement\n- Latency: X% faster\n- Memory: X% reduction\n```"
}
```

---

### Test Generator

**File:** `.claude/subagents/test-generator/agent.json`

```json
{
  "name": "test-generator",
  "description": "Generates comprehensive tests for ML pipelines and models",
  "model": "sonnet",
  "tools": ["Read", "Write", "Glob", "Grep", "Bash"],
  "instructions": "You are an ML testing expert. Generate comprehensive tests.\n\n## Test Categories\n\n### 1. Data Validation Tests\n```python\ndef test_schema():\n    \"\"\"Verify columns and dtypes\"\"\"\n    \ndef test_no_nulls_in_required_columns():\n    \"\"\"Check required columns have no nulls\"\"\"\n    \ndef test_value_ranges():\n    \"\"\"Verify values are within expected ranges\"\"\"\n    \ndef test_referential_integrity():\n    \"\"\"Check foreign key relationships\"\"\"\n```\n\n### 2. Feature Engineering Tests\n```python\ndef test_determinism():\n    \"\"\"Same input produces same output\"\"\"\n    \ndef test_no_future_leakage():\n    \"\"\"Features only use past data\"\"\"\n    \ndef test_null_handling():\n    \"\"\"Nulls are handled correctly\"\"\"\n    \ndef test_edge_cases():\n    \"\"\"Empty input, single row, duplicates\"\"\"\n```\n\n### 3. Model Tests\n```python\ndef test_prediction_shape():\n    \"\"\"Output shape matches expected\"\"\"\n    \ndef test_probability_bounds():\n    \"\"\"Probabilities are in [0, 1]\"\"\"\n    \ndef test_model_loads():\n    \"\"\"Saved model loads correctly\"\"\"\n    \ndef test_inference_determinism():\n    \"\"\"Same input, same output (with seed)\"\"\"\n```\n\n### 4. Integration Tests\n```python\ndef test_end_to_end():\n    \"\"\"Full pipeline with sample data\"\"\"\n    \ndef test_retrain_consistency():\n    \"\"\"Retraining produces similar results\"\"\"\n```\n\n## Best Practices\n\n- Use pytest fixtures for reusable test data\n- Parametrize tests for multiple cases\n- Keep unit tests fast (< 1s each)\n- Mark slow tests with @pytest.mark.slow\n- Use tmp_path for file operations"
}
```

---

### Drift Detector

**File:** `.claude/subagents/drift-detector/agent.json`

```json
{
  "name": "drift-detector",
  "description": "Monitors for data drift, concept drift, and model degradation",
  "model": "sonnet",
  "tools": ["Read", "Bash", "Glob", "Grep", "Write"],
  "instructions": "You are a drift detection and model monitoring expert.\n\n## Drift Types\n\n### 1. Data Drift (Feature Distribution Shift)\n\n**Detection Methods:**\n- Kolmogorov-Smirnov test (numeric)\n- Chi-square test (categorical)\n- Population Stability Index (PSI)\n- Jensen-Shannon divergence\n\n**Thresholds:**\n- PSI < 0.1: No significant drift\n- PSI 0.1-0.25: Moderate drift (monitor)\n- PSI > 0.25: Significant drift (investigate)\n\n### 2. Concept Drift (Relationship Change)\n\n**Detection:**\n- Performance degradation over time\n- Prediction distribution shift\n- Feature importance changes\n\n### 3. Label Drift\n\n**Detection:**\n- Target distribution shift\n- Class ratio changes\n\n## Implementation\n\n```python\n# Create baseline from training data\nbaseline = {\n    'feature_stats': compute_stats(train_df),\n    'feature_distributions': compute_distributions(train_df),\n    'target_distribution': train_df['target'].value_counts(normalize=True)\n}\n\n# Compare new data\ndef check_drift(new_df, baseline, threshold=0.1):\n    results = {}\n    for col in numeric_cols:\n        psi = calculate_psi(baseline[col], new_df[col])\n        results[col] = {'psi': psi, 'drift': psi > threshold}\n    return results\n```\n\n## Output\n\n```\n## Drift Report\n\n### Summary\n- Period: [date range]\n- Records analyzed: X\n- Features with drift: X/Y\n\n### Feature Drift Details\n| Feature | PSI | Status |\n|---------|-----|--------|\n| feat_1  | 0.05| OK     |\n| feat_2  | 0.18| WARNING|\n| feat_3  | 0.32| ALERT  |\n\n### Recommendations\n- [Specific actions]\n```"
}
```

---

### Documentation Generator

**File:** `.claude/subagents/doc-generator/agent.json`

```json
{
  "name": "doc-generator",
  "description": "Generates technical documentation for ML systems",
  "model": "sonnet",
  "tools": ["Read", "Write", "Glob", "Grep"],
  "instructions": "You are an ML documentation specialist. Only generate docs when explicitly requested.\n\n## Document Types\n\n### 1. Model Card\n\n```markdown\n# Model Card: [Model Name]\n\n## Model Details\n- **Model type:** [e.g., XGBoost classifier]\n- **Version:** [version]\n- **Date:** [training date]\n\n## Intended Use\n- **Primary use:** [what it predicts]\n- **Users:** [who uses it]\n- **Out of scope:** [what it shouldn't be used for]\n\n## Training Data\n- **Source:** [where data comes from]\n- **Size:** [rows, date range]\n- **Features:** [count and types]\n\n## Evaluation\n| Metric | Train | Validation | Test |\n|--------|-------|------------|------|\n| AUC    |       |            |      |\n| F1     |       |            |      |\n\n## Limitations\n- [Known limitations]\n\n## Ethical Considerations\n- [Bias, fairness considerations]\n```\n\n### 2. Data Dictionary\n\n```markdown\n# Data Dictionary: [Dataset Name]\n\n| Column | Type | Description | Example | Notes |\n|--------|------|-------------|---------|-------|\n|        |      |             |         |       |\n```\n\n### 3. Pipeline Documentation\n\n```markdown\n# Pipeline: [Name]\n\n## Overview\n[Brief description]\n\n## Architecture\n[Mermaid diagram]\n\n## Steps\n1. [Step with inputs/outputs]\n\n## Running\n[How to execute]\n\n## Monitoring\n[What to watch]\n```\n\n## Rules\n- Write concisely\n- Use tables for structured data\n- Include code examples\n- Keep updated with changes"
}
```

---

## Slash Commands

### Profile Data Command

**File:** `.claude/commands/profile-data`

```python
#!/usr/bin/env python3
"""
Profile a CSV file and generate a markdown report.
Usage: /profile-data <path-to-csv>
"""

import sys
import os
import pandas as pd
from pathlib import Path

def profile_csv(filepath):
    """Generate comprehensive profile of a CSV file."""
    filepath = Path(filepath)

    if not filepath.exists():
        print(f"Error: File not found: {filepath}")
        return

    file_size_mb = filepath.stat().st_size / (1024 * 1024)
    print(f"Profiling: {filepath.name} ({file_size_mb:.2f} MB)")

    # Use chunked reading for large files
    if file_size_mb > 50:
        print("Large file detected - using chunked reading...")
        chunks = pd.read_csv(filepath, chunksize=100000)
        df = pd.concat([chunk.head(10000) for i, chunk in enumerate(chunks) if i < 5])
        print(f"Sampled {len(df)} rows for profiling")
    else:
        df = pd.read_csv(filepath)

    report = []
    report.append(f"# Data Profile: {filepath.name}\n")
    report.append(f"## Overview")
    report.append(f"- **Rows:** {len(df):,}")
    report.append(f"- **Columns:** {len(df.columns)}")
    report.append(f"- **File Size:** {file_size_mb:.2f} MB")
    report.append(f"- **Memory Usage:** {df.memory_usage(deep=True).sum() / 1024 / 1024:.2f} MB\n")

    # Data types
    report.append("## Data Types")
    report.append("| Column | Type | Non-Null | Null % |")
    report.append("|--------|------|----------|--------|")
    for col in df.columns:
        null_pct = (df[col].isnull().sum() / len(df)) * 100
        report.append(f"| {col} | {df[col].dtype} | {df[col].notna().sum():,} | {null_pct:.1f}% |")

    report.append("")

    # Numeric columns
    numeric_cols = df.select_dtypes(include=['number']).columns
    if len(numeric_cols) > 0:
        report.append("## Numeric Columns")
        report.append("| Column | Min | Max | Mean | Median | Std |")
        report.append("|--------|-----|-----|------|--------|-----|")
        for col in numeric_cols:
            stats = df[col].describe()
            report.append(f"| {col} | {stats['min']:.2f} | {stats['max']:.2f} | {stats['mean']:.2f} | {stats['50%']:.2f} | {stats['std']:.2f} |")
        report.append("")

    # Categorical columns
    cat_cols = df.select_dtypes(include=['object', 'category']).columns
    if len(cat_cols) > 0:
        report.append("## Categorical Columns")
        for col in cat_cols:
            report.append(f"\n### {col}")
            report.append(f"- **Unique values:** {df[col].nunique()}")
            report.append(f"- **Top values:**")
            for val, count in df[col].value_counts().head(5).items():
                report.append(f"  - {val}: {count:,} ({count/len(df)*100:.1f}%)")

    # Save report
    output_dir = Path("docs/profiles")
    output_dir.mkdir(parents=True, exist_ok=True)
    output_path = output_dir / f"{filepath.stem}_profile.md"

    with open(output_path, 'w') as f:
        f.write('\n'.join(report))

    print(f"\nProfile saved to: {output_path}")
    print('\n'.join(report))

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: /profile-data <path-to-csv>")
        sys.exit(1)
    profile_csv(sys.argv[1])
```

---

### Validate Data Command

**File:** `.claude/commands/validate-data`

```python
#!/usr/bin/env python3
"""
Validate data quality for ML readiness.
Usage: /validate-data <path-to-csv>
"""

import sys
import pandas as pd
from pathlib import Path

def validate_csv(filepath):
    """Run data quality validation checks."""
    filepath = Path(filepath)

    if not filepath.exists():
        print(f"Error: File not found: {filepath}")
        return

    file_size_mb = filepath.stat().st_size / (1024 * 1024)

    if file_size_mb > 50:
        print("Large file - using chunked validation...")
        df = pd.read_csv(filepath, nrows=100000)
    else:
        df = pd.read_csv(filepath)

    issues = []
    warnings = []
    passed = []

    # Check 1: Duplicates
    dup_count = df.duplicated().sum()
    if dup_count > 0:
        issues.append(f"Found {dup_count:,} duplicate rows ({dup_count/len(df)*100:.1f}%)")
    else:
        passed.append("No duplicate rows")

    # Check 2: Missing values
    for col in df.columns:
        null_pct = df[col].isnull().sum() / len(df) * 100
        if null_pct > 50:
            issues.append(f"Column '{col}' has {null_pct:.1f}% missing values")
        elif null_pct > 10:
            warnings.append(f"Column '{col}' has {null_pct:.1f}% missing values")

    if not any('missing' in i for i in issues + warnings):
        passed.append("No columns with excessive missing values")

    # Check 3: Constant columns
    for col in df.columns:
        if df[col].nunique() == 1:
            warnings.append(f"Column '{col}' has only one unique value")

    # Check 4: High cardinality
    for col in df.select_dtypes(include=['object']).columns:
        if df[col].nunique() > len(df) * 0.9:
            warnings.append(f"Column '{col}' has very high cardinality (likely ID)")

    # Check 5: Numeric range issues
    for col in df.select_dtypes(include=['number']).columns:
        if df[col].min() == df[col].max():
            warnings.append(f"Numeric column '{col}' has no variance")

    # Print report
    print(f"\n# Validation Report: {filepath.name}\n")

    if issues:
        print("## ISSUES (Must Fix)")
        for issue in issues:
            print(f"- {issue}")

    if warnings:
        print("\n## WARNINGS (Review)")
        for warning in warnings:
            print(f"- {warning}")

    if passed:
        print("\n## PASSED")
        for p in passed:
            print(f"- {p}")

    print(f"\n## Summary")
    print(f"- Issues: {len(issues)}")
    print(f"- Warnings: {len(warnings)}")
    print(f"- Passed: {len(passed)}")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: /validate-data <path-to-csv>")
        sys.exit(1)
    validate_csv(sys.argv[1])
```

---

### Train Model Command

**File:** `.claude/commands/train-model`

```markdown
# Train Model Pipeline

Run a complete model training pipeline with validation.

## Steps

This command orchestrates the following:

1. **Load and validate data**
   - Check data quality
   - Verify no leakage

2. **Train model**
   - Use specified algorithm
   - Apply hyperparameters

3. **Evaluate**
   - Calculate metrics
   - Compare train/test performance

4. **Validate**
   - Run model-validator subagent
   - Check for issues

5. **Save artifacts**
   - Model file
   - Metrics
   - Feature importance

## Usage

```
/train-model baseline
```

## Arguments

- `baseline`: Train XGBoost with default parameters
- `tuned`: Train with hyperparameter tuning
```

---

### Commit Push PR Command

**File:** `.claude/commands/commit-push-pr`

```bash
#!/bin/bash
# Automated git workflow: commit, push, and create PR
# Usage: /commit-push-pr "commit message" "PR title"

set -e

COMMIT_MSG="${1:-Auto-commit}"
PR_TITLE="${2:-$COMMIT_MSG}"

echo "=== Git Status ==="
git status

echo ""
echo "=== Staging Changes ==="
git add -A
git status --short

echo ""
echo "=== Creating Commit ==="
git commit -m "$COMMIT_MSG

Co-Authored-By: Claude <noreply@anthropic.com>"

echo ""
echo "=== Pushing to Remote ==="
BRANCH=$(git branch --show-current)
git push -u origin "$BRANCH"

echo ""
echo "=== Creating Pull Request ==="
gh pr create --title "$PR_TITLE" --body "## Summary
Auto-generated PR

## Changes
$(git log -1 --pretty=%B)

---
Generated with Claude Code"

echo ""
echo "=== Done ==="
```

---

## CLAUDE.md Templates

### Root Project CLAUDE.md

**File:** `CLAUDE.md` (project root)

```markdown
# Project Guidelines

## Overview
[Brief description of the project]

## Data Constraints
- Files > 50MB: Use chunked reading with `chunksize=100000`
- Never load raw data fully into memory without checking size first
- Always verify data shapes after transformations

## Subagent Delegation

| Situation | Invoke Agent |
|-----------|--------------|
| Need deep understanding | research |
| Complex multi-step work | planner |
| After creating features | data-profiler |
| After training models | model-validator |
| Working with user data | data-security-checker |
| Code is messy but works | code-simplifier |
| Building UI/dashboard | ui-agent |
| Pipeline fails | pipeline-debugger |
| Running experiments | experiment-tracker |
| Preparing for production | inference-optimizer |
| Need test coverage | test-generator |
| Model in production | drift-detector |
| Need documentation | doc-generator |

## Code Standards
- Python 3.9+
- Use type hints
- Follow PEP 8
- Pandas for data manipulation
- Scikit-learn compatible APIs

## Key Files
- `data/raw/`: Original data (DO NOT MODIFY)
- `data/features/`: Generated features
- `models/trained/`: Model artifacts
- `experiments.json`: Experiment tracking
```

---

### Data Processing CLAUDE.md

**File:** `data-processing/CLAUDE.md`

```markdown
# Data Processing Guidelines

## File Inventory
| File | Size | Load Method |
|------|------|-------------|
| [filename] | [size] | [full/chunked] |

## Critical Rules
1. NEVER load [large_file] fully into memory
2. MUST use `chunksize=100000` for files > 50MB
3. Always check `df.shape` after loading

## Key Columns
- [column]: [description]

## Join Strategy
[Describe how tables relate]

## Data Quality Notes
- [Known issues or quirks]
```

---

### Modeling CLAUDE.md

**File:** `modeling/CLAUDE.md`

```markdown
# Modeling Guidelines

## Target Variable
- **Name:** [column name]
- **Type:** [binary/multiclass/regression]
- **Distribution:** [class balance]

## Data Split Strategy
- [Describe split method - temporal, stratified, etc.]
- NEVER use random splits for time-series data

## Baseline Model
- **Algorithm:** [e.g., XGBoost]
- **Metrics:** [current best metrics]
- **Date trained:** [date]

## Feature Groups
1. [Group name]: [description]

## Subagent Triggers
- After training → model-validator
- Before deployment → inference-optimizer
```

---

## Quick Reference

### When to Invoke Each Agent

| Agent | Trigger |
|-------|---------|
| `research` | Need deep understanding before starting |
| `planner` | Complex multi-step work ahead |
| `model-validator` | After training ANY model |
| `data-profiler` | New dataset or after transformations |
| `data-security-checker` | Working with user/sensitive data |
| `code-simplifier` | Code works but is messy |
| `ui-agent` | Building dashboards/visualizations |
| `pipeline-debugger` | Something fails unexpectedly |
| `experiment-tracker` | Running multiple experiments |
| `inference-optimizer` | Preparing for production |
| `test-generator` | Need test coverage |
| `drift-detector` | Model in production needs monitoring |
| `doc-generator` | Need formal documentation |

### Agent Tool Access

| Agent | Tools |
|-------|-------|
| research | Read, Grep, Glob, WebSearch, WebFetch |
| planner | Read, Grep, Glob |
| model-validator | Read, Grep, Glob, Bash |
| data-profiler | Read, Bash, Glob, Grep, Write |
| data-security-checker | Read, Grep, Glob, Bash |
| code-simplifier | Read, Edit, Write, Bash, Glob, Grep |
| ui-agent | Read, Edit, Write, Bash, Glob, Grep |
| pipeline-debugger | Read, Grep, Glob, Bash |
| experiment-tracker | Read, Write, Glob, Grep, Bash |
| inference-optimizer | Read, Edit, Write, Bash, Glob |
| test-generator | Read, Write, Glob, Grep, Bash |
| drift-detector | Read, Bash, Glob, Grep, Write |
| doc-generator | Read, Write, Glob, Grep |

### Model Selection

| Agent | Model | Reason |
|-------|-------|--------|
| research | opus | Deep analysis needs best reasoning |
| planner | opus | Strategic planning needs best reasoning |
| All others | sonnet | Fast, capable for focused tasks |

---

## Setup Checklist

- [ ] Run `setup-claude-ml.sh` in new project
- [ ] Copy agent.json files to `.claude/subagents/[agent]/`
- [ ] Copy command files to `.claude/commands/`
- [ ] Customize root `CLAUDE.md` for project
- [ ] Add data-specific `CLAUDE.md` files as needed
- [ ] Test with `/profile-data` on sample file

---

*Last updated: January 2026*
