# Subagent Quick Reference
*When to invoke each agent*

---

## Critical Subagents (Always Use)

| Agent | When | Purpose |
|-------|------|---------|
| **task-orchestrator** | Starting any complex task | Gets optimal prompt |
| **pre-training-auditor** | BEFORE training (MANDATORY) | Blocks if issues |
| **model-validator** | AFTER training | Catches leakage |
| **ml-pipeline-critic** | Results too good | Deep skeptical review |
| **learning-reporter** | After debugging | Documents learnings |

---

## Supporting Subagents

| Agent | When | Purpose |
|-------|------|---------|
| data-profiler | New dataset | Statistical validation |
| data-security-checker | User data | PII detection |
| code-simplifier | Messy code | Refactoring |
| pipeline-debugger | Failures | Root cause analysis |
| experiment-tracker | Multiple runs | Reproducibility |

---

## Invocation Workflow

```
1. TASK START
   └─> task-orchestrator

2. BEFORE TRAINING (MANDATORY)
   └─> pre-training-auditor

3. AFTER TRAINING
   └─> model-validator
   └─> ml-pipeline-critic (if suspicious)

4. AFTER DEBUGGING
   └─> learning-reporter
```

---

## Model Selection

| Agent | Model | Why |
|-------|-------|-----|
| task-orchestrator | sonnet | Fast analysis |
| pre-training-auditor | sonnet | Thorough checks |
| ml-pipeline-critic | **opus** | Deep reasoning |
| All others | sonnet | Speed |
