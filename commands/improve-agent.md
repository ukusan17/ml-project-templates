# Improve Agent

Run the agent improvement loop to enhance an agent until it reaches production quality.

## Arguments

- `$ARGUMENTS`: Agent name, or full path to agent file (`.json` or `.md`)

## Instructions

You are running the agent improvement loop. Follow these steps:

### Step 1: Locate and Detect Format

Determine the agent location and format based on `$ARGUMENTS`:

**If path ends with `.json`**:
- Format: JSON (project subagent)
- Path: use as-is
- Target score: 45/50

**If path ends with `.md`**:
- Format: Markdown (global user agent)
- Path: use as-is
- Target score: 36/40

**If `$ARGUMENTS` is just a name** (no path separators, no extension):
1. First check: `~/.claude/agents/<name>.md` (global user agent)
2. Then check: `.claude/registry.json` lookup (project subagent)
3. Then check: `.claude/subagents/<name>/agent.json` (project subagent)

Use the first match found.

### Step 1b: Determine Format Type

- **JSON format** (`.json` files): Project subagents with structured schema
  - Required fields: name, version, description, category, criticality, instructions, tools, model
  - Uses 50-check rubric
  - Pass threshold: 45/50 (90%)

- **Markdown format** (`.md` files): Global user agents with YAML frontmatter
  - Required fields: name, description, model, color (in frontmatter)
  - Body contains instructions in Markdown
  - Uses 40-check rubric (adapted for markdown)
  - Pass threshold: 36/40 (90%)

Read the agent file at the resolved path.

### Step 2: Run Review Loop

For each iteration (max 5):

1. **Review Phase**: Use the Task tool to launch the `agent-reviewer` subagent:
   - Provide the agent path
   - Specify the format type: `"format": "json"` or `"format": "markdown"`
   - For JSON: Request full 50-check binary evaluation
   - For Markdown: Request adapted 40-check evaluation
   - Get the score and verdict (APPROVE/REVISE/REJECT)

2. **Check Exit Conditions**:
   - If APPROVE: Stop and report success
     - JSON: score >= 45/50 (90%)
     - Markdown: score >= 36/40 (90%)
   - If iteration >= 5: Stop and escalate to human
   - If score decreased from previous: Stop and escalate
   - If same check failed twice: Stop and escalate

3. **Improve Phase** (if REVISE):
   - Use the Task tool to launch the `agent-architect` subagent
   - Provide the failed checks and specific fix instructions from reviewer
   - Specify the format type so architect knows how to edit
   - For JSON: Have architect modify the agent.json
   - For Markdown: Have architect modify the agent.md (frontmatter + body)

4. Continue to next iteration

### Step 3: Report Results

Output a summary:

```
### IMPROVEMENT LOOP COMPLETE

**Agent**: [name]
**Format**: [JSON/Markdown]
**Final Score**: [X/Y] (Y=50 for JSON, Y=40 for Markdown)
**Iterations**: [N]
**Status**: [APPROVED/ESCALATED]

## Score History
| Iteration | Score | Verdict |
|-----------|-------|---------|
| ... | ... | ... |

## Actions Taken
[List of improvements made]
```

### Step 4: Update Registry (JSON only)

If approved AND format is JSON, update `.claude/registry.json`:
- Set status to "active"
- Update version number
- Update last_updated date

Note: Markdown global agents do not use a registry (by design they are simpler).
