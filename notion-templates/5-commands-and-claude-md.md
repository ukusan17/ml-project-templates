# Part 5: Slash Commands & CLAUDE.md Templates

## Profile Data Command

**File:** `.claude/commands/profile-data`

```python
#!/usr/bin/env python3
"""Usage: /profile-data <path-to-csv>"""

import sys
import pandas as pd
from pathlib import Path

def profile_csv(filepath):
    filepath = Path(filepath)
    if not filepath.exists():
        print(f"Error: File not found: {filepath}")
        return

    file_size_mb = filepath.stat().st_size / (1024 * 1024)
    print(f"Profiling: {filepath.name} ({file_size_mb:.2f} MB)")

    if file_size_mb > 50:
        print("Large file - using chunked reading...")
        chunks = pd.read_csv(filepath, chunksize=100000)
        df = pd.concat([chunk.head(10000) for i, chunk in enumerate(chunks) if i < 5])
    else:
        df = pd.read_csv(filepath)

    print(f"\n# Profile: {filepath.name}")
    print(f"- Rows: {len(df):,}")
    print(f"- Columns: {len(df.columns)}")
    print(f"- Size: {file_size_mb:.2f} MB\n")

    print("## Data Types")
    print("| Column | Type | Null % |")
    print("|--------|------|--------|")
    for col in df.columns:
        null_pct = (df[col].isnull().sum() / len(df)) * 100
        print(f"| {col} | {df[col].dtype} | {null_pct:.1f}% |")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: /profile-data <path-to-csv>")
        sys.exit(1)
    profile_csv(sys.argv[1])
```

---

## Validate Data Command

**File:** `.claude/commands/validate-data`

```python
#!/usr/bin/env python3
"""Usage: /validate-data <path-to-csv>"""

import sys
import pandas as pd
from pathlib import Path

def validate_csv(filepath):
    filepath = Path(filepath)
    if not filepath.exists():
        print(f"Error: File not found: {filepath}")
        return

    file_size_mb = filepath.stat().st_size / (1024 * 1024)
    df = pd.read_csv(filepath, nrows=100000) if file_size_mb > 50 else pd.read_csv(filepath)

    issues, warnings, passed = [], [], []

    # Duplicates
    dup_count = df.duplicated().sum()
    if dup_count > 0:
        issues.append(f"Found {dup_count:,} duplicate rows")
    else:
        passed.append("No duplicate rows")

    # Missing values
    for col in df.columns:
        null_pct = df[col].isnull().sum() / len(df) * 100
        if null_pct > 50:
            issues.append(f"'{col}' has {null_pct:.1f}% missing")
        elif null_pct > 10:
            warnings.append(f"'{col}' has {null_pct:.1f}% missing")

    # Constant columns
    for col in df.columns:
        if df[col].nunique() == 1:
            warnings.append(f"'{col}' has only one value")

    print(f"\n# Validation: {filepath.name}\n")
    if issues:
        print("## ISSUES")
        for i in issues: print(f"- {i}")
    if warnings:
        print("\n## WARNINGS")
        for w in warnings: print(f"- {w}")
    if passed:
        print("\n## PASSED")
        for p in passed: print(f"- {p}")

if __name__ == "__main__":
    if len(sys.argv) < 2:
        print("Usage: /validate-data <path-to-csv>")
        sys.exit(1)
    validate_csv(sys.argv[1])
```

---

## Commit Push PR Command

**File:** `.claude/commands/commit-push-pr`

```bash
#!/bin/bash
# Usage: /commit-push-pr "commit message" "PR title"

set -e
COMMIT_MSG="${1:-Auto-commit}"
PR_TITLE="${2:-$COMMIT_MSG}"

echo "=== Staging Changes ==="
git add -A
git status --short

echo "=== Creating Commit ==="
git commit -m "$COMMIT_MSG

Co-Authored-By: Claude <noreply@anthropic.com>"

echo "=== Pushing ==="
BRANCH=$(git branch --show-current)
git push -u origin "$BRANCH"

echo "=== Creating PR ==="
gh pr create --title "$PR_TITLE" --body "## Summary
$COMMIT_MSG

Generated with Claude Code"

echo "=== Done ==="
```

---

## Root CLAUDE.md Template

**File:** `CLAUDE.md` (project root)

```markdown
# Project Guidelines

## Overview
[Brief description of the project]

## Data Constraints
- Files > 50MB: Use chunked reading with chunksize=100000
- Never load raw data fully into memory without checking size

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

## Key Files
- data/raw/: Original data (DO NOT MODIFY)
- data/features/: Generated features
- models/trained/: Model artifacts
```

---

## Data Processing CLAUDE.md

**File:** `data-processing/CLAUDE.md`

```markdown
# Data Processing Guidelines

## File Inventory
| File | Size | Load Method |
|------|------|-------------|
| [filename] | [size] | [full/chunked] |

## Critical Rules
1. NEVER load [large_file] fully into memory
2. MUST use chunksize=100000 for files > 50MB
3. Always check df.shape after loading

## Key Columns
- [column]: [description]

## Join Strategy
[Describe how tables relate]
```

---

## Modeling CLAUDE.md

**File:** `modeling/CLAUDE.md`

```markdown
# Modeling Guidelines

## Target Variable
- Name: [column name]
- Type: [binary/multiclass/regression]
- Distribution: [class balance]

## Data Split Strategy
- [Describe split method]
- NEVER use random splits for time-series data

## Baseline Model
- Algorithm: [e.g., XGBoost]
- Metrics: [current best]

## Subagent Triggers
- After training → model-validator
- Before deployment → inference-optimizer
```
