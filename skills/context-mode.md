---
name: context-mode
source: https://github.com/mksglu/context-mode
stars: 6968
description: Context window optimization for AI coding agents. Sandboxes tool output for 98% reduction in context usage. Supports 12 platforms including Claude Code, Codex, Cursor, Copilot, and more.
---

# Context Mode — Context Window Optimization

Context window optimization for AI coding agents. Sandboxes tool output, achieving 98% reduction in context usage. Works across 12 platforms.

## What It Does

Context Mode intercepts and sandboxes verbose tool outputs (file reads, search results, command outputs) that would otherwise fill your context window. Instead of dumping raw output into context, it stores results externally and provides concise summaries.

## Key Benefits

- **98% context reduction** on tool outputs
- **Longer sessions** before hitting context limits
- **Faster responses** with less context to process
- **Works everywhere**: Claude Code, Codex, Cursor, Copilot, Kiro, OpenClaw, and more

## Supported Platforms

Claude Code, Codex, Cursor, Copilot, Kiro, OpenClaw, Antigravity, OpenCode, Pi Agent, Zed, and more.

## Installation

```bash
npx skills add mksglu/context-mode
```

## Mandatory Rule

Default to context-mode for ALL commands. Only use Bash for guaranteed-small-output operations.

**Bash whitelist** (safe to run directly):
- File mutations: `mkdir`, `mv`, `cp`, `rm`, `touch`, `chmod`
- Git writes: `git add`, `git commit`, `git push`, `git checkout`, `git branch`, `git merge`
- Navigation: `cd`, `pwd`, `which`
- Process control: `kill`, `pkill`
- Package management: `npm install`, `pip install`
- Simple output: `echo`, `printf`

**Everything else → `ctx_execute` or `ctx_execute_file`.**

## Decision Tree

```
About to run a command / read a file / call an API?
├── Command is on the Bash whitelist? → Use Bash
├── Output MIGHT be large or you're UNSURE? → Use ctx_execute or ctx_execute_file
├── Fetching web documentation? → Use ctx_fetch_and_index → ctx_search
├── Using Playwright? → ALWAYS use filename parameter, then ctx_index or ctx_execute_file
├── Processing MCP tool output already in context? → Use it directly
└── Reading a file to analyze (not edit)? → Use ctx_execute_file
```

## When to Use Each Tool

| Situation | Tool |
|-----------|------|
| Hit an API endpoint | `ctx_execute` |
| Run CLI that returns data | `ctx_execute` |
| Run tests | `ctx_execute` |
| Git operations (read) | `ctx_execute` |
| Docker/K8s inspection | `ctx_execute` |
| Read a log/data file | `ctx_execute_file` |
| Read source to analyze | `ctx_execute_file` |
| Fetch web docs | `ctx_fetch_and_index` |
| Playwright snapshot | `browser_snapshot(filename)` → `ctx_index(path)` → `ctx_search` |

## Critical Rules

1. Always `console.log`/`print` your findings — stdout is all that enters context
2. Write analysis code, not just data dumps
3. Be specific in output — print IDs, line numbers, exact values
4. For files you need to EDIT: use the normal Read tool
5. Never use `ctx_index(content: large_data)` — use `ctx_index(path: ...)` to read files server-side
6. Always use `filename` parameter on Playwright tools

## Anti-Patterns

- Using `curl` via Bash → floods context. Use `ctx_execute` with fetch instead
- Using `cat large-file.json` via Bash → use `ctx_execute_file` instead
- Piping Bash output through `| head -20` → you lose the rest
- Calling `browser_snapshot()` WITHOUT `filename` → 135K tokens flood context
