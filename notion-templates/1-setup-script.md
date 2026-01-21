# Part 1: Setup Script

Save as `~/setup-claude-ml.sh` and run `chmod +x ~/setup-claude-ml.sh`

```bash
#!/bin/bash
# Usage: ~/setup-claude-ml.sh /path/to/new-project

TARGET="${1:-.}"
echo "Setting up Claude ML environment in: $TARGET"

# Create subagent directories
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

echo "Done! Now copy agent.json files to each subagent folder."
```

---

## Project Structure

```
your-ml-project/
├── .claude/
│   ├── subagents/
│   │   ├── research/agent.json
│   │   ├── planner/agent.json
│   │   ├── model-validator/agent.json
│   │   ├── data-profiler/agent.json
│   │   ├── data-security-checker/agent.json
│   │   ├── code-simplifier/agent.json
│   │   ├── ui-agent/agent.json
│   │   ├── pipeline-debugger/agent.json
│   │   ├── experiment-tracker/agent.json
│   │   ├── inference-optimizer/agent.json
│   │   ├── test-generator/agent.json
│   │   ├── drift-detector/agent.json
│   │   └── doc-generator/agent.json
│   └── commands/
├── data/raw/processed/features/
├── models/trained/exported/
├── src/data/features/models/utils/
├── tests/
├── docs/profiles/model-cards/
└── CLAUDE.md
```
