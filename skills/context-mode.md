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

## How It Works

1. Tool calls (file reads, searches, command outputs) are intercepted
2. Raw output is stored in a sandbox (not in context)
3. A concise summary is injected into context instead
4. Full output remains accessible when needed

## When to Use

- Long coding sessions that hit context limits
- Projects with large files or verbose tool outputs
- Multi-file operations that generate lots of context
- Any workflow where you notice context compression happening too early
