---
name: token-optimizer
source: https://github.com/alexgreensh/token-optimizer
stars: 242
description: Find the ghost tokens. Audit Claude Code setup, see where 25-38% of your context goes, fix it. Use when context feels tight.
---

# Token Optimizer

Find the ghost tokens. Audit Claude Code setup, see where 25-38% of your context goes, fix it.

## When to Use

Use when context feels tight, conversations get compressed too early, or you want to maximize effective context window usage.

## Phases

### Phase 0: Initialize
- Detect project structure and Claude Code configuration
- Identify all sources of token consumption

### Phase 1: Quick Audit (Parallel Agents)
Run parallel agents to scan:
- CLAUDE.md files (project + nested)
- Skills directory size and content
- MCP server configurations
- Hooks and their overhead
- Agent definitions
- Rules and settings files

### Phase 2: Analysis/Synthesis
- Calculate token counts for each source
- Identify "ghost tokens" — tokens consumed by config that provide little value
- Rank optimization opportunities by impact

### Phase 3: Present Findings
- Show breakdown: what percentage of context goes to what
- Highlight top optimization targets
- Provide specific, actionable recommendations

### Phase 4: Implementation
Guided optimization steps:
- 4A: Consolidate redundant CLAUDE.md instructions
- 4B: Trim verbose skill descriptions
- 4C: Optimize MCP server configs
- 4D: Remove unused skills/agents
- 4E: Compress reference files
- 4F: Deduplicate rules
- 4G-4P: Additional targeted optimizations

### Phase 5: Verification
- Re-run audit to confirm improvements
- Show before/after token counts
- Calculate percentage savings

## Core Rules

- Never delete user content without confirmation
- Always create backups before modifications
- Show diffs before applying changes
- Measure twice, cut once
