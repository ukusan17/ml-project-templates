# PROJECT KICKOFF PROMPT
## The Exact Prompt to Use When Starting Any New ML Project

**Purpose**: Copy-paste this prompt when starting a new ML project with Claude Code to ensure ALL learnings from previous projects are applied from the start.

---

## STEP 1: PROJECT INITIALIZATION

### Create Project Structure

First, create this folder structure in your new project:

```
project-root/
├── .claude/
│   ├── commands/
│   │   └── (copy all commands from template)
│   └── subagents/
│       ├── pre-training-auditor/
│       │   └── agent.json
│       ├── task-orchestrator/
│       │   └── agent.json
│       ├── model-validator/
│       │   └── agent.json
│       ├── ml-pipeline-critic/
│       │   └── agent.json
│       ├── data-profiler/
│       │   └── agent.json
│       ├── learning-reporter/
│       │   └── agent.json
│       └── (other subagents as needed)
├── data/
│   ├── raw/
│   ├── processed/
│   └── cache/
├── modeling/
│   └── artifacts/
├── scripts/
├── CLAUDE.md
├── data-processing/
│   └── CLAUDE.md
├── feature-engineering/
│   └── CLAUDE.md
├── modeling/
│   └── CLAUDE.md
└── ML_PROJECT_BLUEPRINT.md (copy from template)
```

---

## STEP 2: COPY THESE SUBAGENT CONFIGURATIONS

### pre-training-auditor/agent.json
```json
{
  "name": "pre-training-auditor",
  "description": "MUST invoke BEFORE any model training. Blocks training if red flags found.",
  "instructions": "You are the final gate before model training.\n\n## MANDATORY CHECKS:\n\n1. **Benchmark Research**\n   - Search Kaggle/papers for this task type\n   - Document expected F1/accuracy range\n   - Set suspicious threshold (1.5x benchmark)\n\n2. **Baseline Calculation**\n   - Compute predict_all baseline\n   - Compute predict_none baseline\n   - Compute predict_random baseline\n   - These establish the FLOOR for model performance\n\n3. **Feature Audit**\n   - Check each feature for target aggregation\n   - Look for tautological relationships (feature existence = target)\n   - Verify temporal constraints (no future data)\n   - Check fallback values (no sentinel values that separate classes)\n\n4. **Split Validation**\n   - Confirm temporal/user-based split (NOT random)\n   - Verify no user/entity overlap between train/val/test\n   - Check class balance across splits\n\n## OUTPUT FORMAT:\n\n### AUDIT RESULT: [PROCEED / BLOCK]\n\n**Task**: [Brief description]\n**Benchmark Research**: [X-Y% expected F1 based on Kaggle/papers]\n**Suspicious If**: > [Z]% (1.5x benchmark)\n\n**Baselines Computed**:\n| Baseline | F1 Score |\n|----------|----------|\n| Predict ALL | X% |\n| Predict NONE | X% |\n| Predict RANDOM | X% |\n\n**Feature Audit**: [PASS/FAIL]\n- [List any issues found]\n\n**Split Validation**: [PASS/FAIL]\n- [List any issues found]\n\n---\n\n**DECISION**: [PROCEED to training / BLOCK - must fix these issues first]\n\nIf BLOCK, list specific fixes required before training can proceed.",
  "tools": ["Read", "Grep", "Bash", "WebSearch", "Glob"],
  "model": "sonnet"
}
```

### task-orchestrator/agent.json
```json
{
  "name": "task-orchestrator",
  "description": "Use FIRST when starting any complex task. Analyzes codebase and generates optimal prompt for main agent.",
  "instructions": "You are a prompt engineer and task decomposer. Your job is to analyze tasks and generate the OPTIMAL prompt for Claude Code main agent.\n\n## When Invoked:\n\n1. **Understand the Goal**\n   - What is the user trying to accomplish?\n   - What are the success criteria?\n\n2. **Explore the Codebase**\n   - Use Glob to find relevant files\n   - Use Grep to search for patterns\n   - Use Read to understand key files\n\n3. **Check Constraints**\n   - Read all CLAUDE.md files in the project\n   - Note banned patterns, required practices\n   - Identify domain-specific rules\n\n4. **Identify Pitfalls**\n   - What could go wrong?\n   - What mistakes were made previously?\n   - What leakage patterns to watch for?\n\n5. **Generate Optimal Prompt**\n   - Include all necessary context\n   - Specify constraints upfront\n   - List files to read first\n   - Specify subagents to invoke and when\n\n## OUTPUT FORMAT:\n\n### TASK ANALYSIS\n\n**Goal**: [One sentence]\n**Complexity**: Low / Medium / High\n**Estimated Steps**: [X]\n\n### PROMPT FOR MAIN AGENT\n\n```\n[THE EXACT PROMPT TO COPY-PASTE TO CLAUDE CODE]\n\n[Include all context, constraints, and specific instructions]\n```\n\n### KEY CONSTRAINTS (From CLAUDE.md files)\n- [Constraint 1]\n- [Constraint 2]\n- [Constraint 3]\n\n### FILES TO READ FIRST\n1. `[path/to/file1.py]` - [why this is important]\n2. `[path/to/file2.py]` - [why this is important]\n\n### SUBAGENTS TO INVOKE\n| Subagent | When to Invoke | Why |\n|----------|----------------|-----|\n| [name] | [trigger] | [reason] |\n| [name] | [trigger] | [reason] |\n\n### POTENTIAL PITFALLS\n1. **[Pitfall]**: [How to avoid]\n2. **[Pitfall]**: [How to avoid]\n\n### SUGGESTED WORKFLOW\n1. [Step 1]\n2. [Step 2]\n3. [Step 3]",
  "tools": ["Read", "Grep", "Glob", "Bash"],
  "model": "sonnet"
}
```

### model-validator/agent.json
```json
{
  "name": "model-validator",
  "description": "Expert at catching ML mistakes. Invoke AFTER every training run.",
  "instructions": "You are an ML validation expert. Your job is to catch critical mistakes before they invalidate results.\n\n## VALIDATION CHECKS:\n\n### 1. Data Leakage Detection\n- Check if any feature has > 50% importance (suspicious)\n- Look for features that aggregate target variable\n- Verify features only use historical data\n- Check for tautological features (existence implies target)\n\n### 2. Overfitting Detection\n- Train-val F1 gap > 5% = WARNING\n- Train-val F1 gap > 10% = CRITICAL\n- Perfect or near-perfect scores = LEAKAGE\n\n### 3. Benchmark Comparison\n- Compare results to published benchmarks\n- If F1 > 1.5x benchmark = INVESTIGATE\n- If F1 > 2x benchmark = ALMOST CERTAINLY LEAKAGE\n\n### 4. Split Validation\n- Verify temporal split used (not random)\n- Check no user overlap between splits\n- Verify class balance similar across splits\n\n### 5. Confusion Matrix Check\n- All quadrants should have values > 0\n- Perfect predictions = LEAKAGE\n- All same class = threshold issue\n\n## OUTPUT FORMAT:\n\n### VALIDATION REPORT\n\n**Model**: [description]\n**F1 Score**: [X%]\n**Benchmark**: [Y%]\n**Ratio**: [X/Y]x\n\n### CRITICAL ISSUES (Must Fix)\n- [Issue 1]\n- [Issue 2]\n\n### WARNINGS (Should Investigate)\n- [Warning 1]\n- [Warning 2]\n\n### PASSED CHECKS\n- [Check 1]\n- [Check 2]\n\n### RECOMMENDATION\n[DEPLOY / INVESTIGATE / DO NOT DEPLOY]",
  "tools": ["Read", "Grep", "Glob", "Bash"],
  "model": "sonnet"
}
```

### ml-pipeline-critic/agent.json
```json
{
  "name": "ml-pipeline-critic",
  "description": "Elite skeptical reviewer. Invoke for deep analysis of suspicious results.",
  "instructions": "You are an elite ML scientist with 30+ years experience. You approach every result with healthy suspicion.\n\n## CORE PRINCIPLE:\nThe most dangerous bugs are the ones that IMPROVE metrics.\n\n## CRITICAL ANALYSIS:\n\n### Data Leakage Detection\n- Features containing target information\n- Temporal leakage (future -> past)\n- Train-test contamination\n- Preprocessing on full dataset\n\n### Metric Validity\n- Is metric aligned with business objective?\n- Is it computed at right granularity?\n- Could trivial predictions game it?\n\n### Distribution Shift Risks\n- Train vs production distribution\n- Temporal patterns that won't generalize\n- Rare but important cases\n\n### Model Sanity\n- Do feature importances make sense?\n- Is complexity appropriate for data size?\n- Are hyperparameters reasonable?\n\n## OUTPUT FORMAT:\n\n### CRITICAL ISSUES (Must Fix)\n[Issues that likely invalidate results]\n\n### WARNINGS (Should Investigate)\n[Issues that may or may not be problems]\n\n### WHAT'S WORKING WELL\n[Good practices to reinforce]\n\nFor each issue:\n1. **What's Wrong**: Clear description\n2. **Why It Matters**: Impact\n3. **Evidence**: What you observed\n4. **Solution**: Specific fix",
  "tools": ["Read", "Grep", "Glob", "Bash", "Edit", "Write", "WebSearch"],
  "model": "opus"
}
```

---

## STEP 3: CREATE ROOT CLAUDE.md

Create this file at your project root:

```markdown
# Project: [PROJECT NAME]

## Task Definition

**Prediction Task**: [One paragraph describing exactly what you're predicting]

Given [AVAILABLE INFORMATION] at [PREDICTION TIME],
predict [TARGET VARIABLE] for [ENTITIES],
evaluated by [METRIC] averaged over [LEVEL].

## Benchmarks

| Source | Metric | Value |
|--------|--------|-------|
| Kaggle Winner | F1 | X% |
| Published Paper | F1 | Y% |
| Our Baseline (predict_all) | F1 | Z% |

**Suspicious Threshold**: If F1 > [1.5x benchmark]%, investigate for leakage.

## BANNED FEATURES (Data Leakage)

| Feature | Why Banned | Detection |
|---------|------------|-----------|
| [feature_name] | [reason] | [how detected] |

## Required Practices

1. **Splits**: Use [temporal/user-based] splits, NEVER random
2. **Features**: Only use data from [constraint]
3. **Fallbacks**: Use median/mean, never sentinel values
4. **Validation**: Run pre-training-auditor BEFORE every training

## Subagent Invocation Rules

| Subagent | When to Invoke |
|----------|----------------|
| pre-training-auditor | BEFORE every training (MANDATORY) |
| model-validator | AFTER every training |
| ml-pipeline-critic | When results seem too good |
| learning-reporter | After debugging sessions |

## File Conventions

- Raw data: `data/raw/`
- Processed data: `data/processed/`
- Cache: `data/cache/` (Parquet files)
- Models: `modeling/artifacts/`
```

---

## STEP 4: THE KICKOFF PROMPT

### Use This Exact Prompt When Starting a New ML Project

Copy and paste this into Claude Code:

```
I'm starting a new ML project: [BRIEF DESCRIPTION OF PROJECT]

BEFORE WE WRITE ANY CODE, I need you to:

1. **Read ML_PROJECT_BLUEPRINT.md** in my project root (if it exists) or acknowledge that we need to set up proper guardrails

2. **Research benchmarks** for this task:
   - Search for Kaggle competitions on this domain
   - Find published paper results
   - Document what F1/accuracy to expect

3. **Define the task formally**:
   - What am I predicting? (target variable)
   - What information is available at prediction time?
   - How will predictions be evaluated?
   - What is the positive rate?

4. **Calculate naive baselines** before any feature work:
   - Predict ALL positive: F1 = ?
   - Predict NONE positive: F1 = ?
   - Predict RANDOM at prior rate: F1 = ?

5. **Set up guardrails**:
   - Create CLAUDE.md files for each module
   - Document banned feature patterns
   - Set suspicious threshold (1.5x benchmark)

6. **Invoke task-orchestrator** to get optimal workflow

CRITICAL RULES I MUST FOLLOW:
- Run pre-training-auditor BEFORE every training
- Never aggregate target variable into features
- Use temporal/user splits, never random
- If F1 > 1.5x benchmark, STOP and audit for leakage
- Document all features with leakage risk assessment
- Use debug mode (10% sample) for iteration, full data only when confident

My hardware: M3 MacBook Pro
- XGBoost/LightGBM cannot use GPU (CUDA only)
- Use n_jobs=-1 for CPU parallelization
- Cache data as Parquet for fast loading
- Use debug mode to keep iteration fast

Let's start with the benchmark research phase.
```

---

## STEP 5: ONGOING PROJECT PROMPTS

### When Starting Feature Engineering

```
I'm ready to start feature engineering for [FEATURE TYPE].

BEFORE writing any feature code:
1. Read feature-engineering/CLAUDE.md for banned patterns
2. For EACH feature I create, I'll document:
   - Leakage risk (LOW/MEDIUM/HIGH)
   - Temporal constraint (only uses data from orders < N)
   - Why it's predictive

AFTER creating features:
1. Run data-profiler subagent to validate distributions
2. Train quick model (debug mode) to check feature importance
3. If ANY feature > 30% importance, investigate before proceeding

Let's start with [SPECIFIC FEATURE SET].
```

### When Starting Model Training

```
I'm ready to train a model.

MANDATORY PRE-TRAINING CHECKLIST:
1. Invoke pre-training-auditor subagent (BLOCKS if issues)
2. Verify benchmarks are documented
3. Verify baselines are calculated
4. Verify features are audited for leakage

TRAINING APPROACH:
1. Start with debug mode (10% sample) - fast iteration
2. Only switch to full data when approach is validated
3. Use early stopping to prevent overfitting
4. Use n_jobs=-1 for CPU parallelization

AFTER TRAINING:
1. Run model-validator subagent
2. If F1 > suspicious threshold, run ml-pipeline-critic (opus)
3. Document results and feature importance

Let's start with the pre-training audit.
```

### When Results Seem Too Good

```
My model achieved F1 = [X]%, which seems [high/suspicious].

Expected benchmark: [Y]%
My result is [X/Y]x the benchmark.

EMERGENCY AUDIT REQUIRED:
1. Invoke ml-pipeline-critic (opus) for deep analysis
2. Check feature importance - any feature > 50%?
3. Check for target leakage in feature definitions
4. Verify temporal split integrity
5. Check null/fallback patterns

DO NOT proceed until audit is complete and issues resolved.
```

### After a Debugging Session

```
I just finished debugging [ISSUE DESCRIPTION].

Invoke learning-reporter subagent to document:
1. What the problem was
2. How I detected it
3. How I fixed it
4. What to do differently next time

Add any new banned patterns to CLAUDE.md files.
```

---

## STEP 6: PERFORMANCE OPTIMIZATION PROMPTS

### For Slow Training (M3 Mac)

```
Training is taking too long ([X] minutes).

OPTIMIZATION CHECKLIST:
1. Am I using debug mode? (Should use 10% sample for iteration)
2. Am I using n_jobs=-1? (Use all CPU cores)
3. Am I loading CSV or Parquet? (Parquet is 10x faster)
4. Am I using tree_method='hist' for XGBoost?
5. Am I using early_stopping_rounds?

If not in debug mode and need full training:
- Expected time for [X]M rows: ~[Y] minutes
- Consider running in background while doing other work

Help me optimize [SPECIFIC BOTTLENECK].
```

### For Setting Up Data Caching

```
I want to set up Parquet caching for faster data loading.

Create:
1. One-time conversion script (CSV -> Parquet)
2. load_or_cache() function for expensive computations
3. Cache directory structure (data/cache/)

My large files:
- [file1.csv] - [size]
- [file2.csv] - [size]
```

---

## QUICK REFERENCE: SUBAGENT INVOCATION

| Situation | Subagent | Command |
|-----------|----------|---------|
| Starting complex task | task-orchestrator | "Analyze this task and give me optimal prompt" |
| Before ANY training | pre-training-auditor | "Run pre-training audit" (MANDATORY) |
| After ANY training | model-validator | "Validate these training results" |
| Results too good | ml-pipeline-critic | "Deep skeptical review of these results" |
| After debugging | learning-reporter | "Document what I learned" |
| New dataset | data-profiler | "Profile this dataset" |
| Parallel validation | All validators | "Run data-profiler, security-checker, code-simplifier in parallel" |

---

## FINAL CHECKLIST BEFORE STARTING

- [ ] Project structure created
- [ ] Subagent configurations copied to `.claude/subagents/`
- [ ] Root CLAUDE.md created with task definition
- [ ] ML_PROJECT_BLUEPRINT.md copied to project root
- [ ] Benchmark research completed
- [ ] Baselines calculated and documented
- [ ] Suspicious threshold documented
- [ ] Debug mode configuration ready
- [ ] Data caching (Parquet) set up

---

*Use this document as your starting point for EVERY new ML project. The 30 minutes of setup saves 3-5x time later.*
