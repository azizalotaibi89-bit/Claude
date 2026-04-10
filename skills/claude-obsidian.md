---
name: claude-obsidian
source: https://github.com/AgriciDaniel/claude-obsidian
stars: 369
description: Claude + Obsidian knowledge companion. Persistent, compounding wiki vault based on Karpathy's LLM Wiki pattern. A running notetaker that builds and maintains a persistent wiki vault with 10 skills and zero manual filing.
---

# Claude Obsidian — AI Knowledge Companion

Claude + Obsidian knowledge companion. A running notetaker that builds and maintains a persistent, compounding wiki vault. Based on Andrej Karpathy's LLM Wiki pattern. 10 skills. Zero manual filing. Multi-agent support.

## What It Does

- You drop sources → Claude reads them, extracts entities/concepts, updates cross-references, files everything into a structured Obsidian vault
- You ask questions → Claude reads the hot cache, scans the index, drills into relevant pages, synthesizes with citations
- You lint → Claude finds orphans, dead links, stale claims, missing cross-references
- End of session → Claude updates hot cache for seamless continuation

## Commands

| You say | Claude does |
|---------|------------|
| `/wiki` | Setup check, scaffold, or continue where you left off |
| `ingest [file]` | Read source, create 8-15 wiki pages, update index and log |
| `ingest all of these` | Batch process multiple sources with cross-referencing |
| `what do you know about X?` | Read index → relevant pages → synthesize answer |
| `/save` | File the current conversation as a wiki note |
| `/save [name]` | Save with a specific title |
| `/autoresearch [topic]` | Autonomous research loop: search, fetch, synthesize, file |
| `/canvas` | Open or create the visual canvas |
| `/canvas add image [path]` | Add an image to the canvas |
| `/canvas add text [content]` | Add a markdown text card |
| `/canvas add pdf [path]` | Add a PDF as a preview node |
| `/canvas add note [page]` | Pin a wiki page as a linked card |
| `/canvas zone [name]` | Add a labeled zone to organize content |
| `lint the wiki` | Health check: orphans, dead links, gaps, suggestions |
| `update hot cache` | Refresh hot.md with latest context summary |

## Six Wiki Modes

| Mode | Use when |
|------|---------|
| A: Website | Sitemap, content audit, SEO wiki |
| B: GitHub | Codebase map, architecture wiki |
| C: Business | Project wiki, competitive intelligence |
| D: Personal | Second brain, goals, journal synthesis |
| E: Research | Papers, concepts, thesis |
| F: Book/Course | Chapter tracker, course notes |

Modes can be combined.

## What Gets Created

- `wiki/index.md`: master catalog
- `wiki/log.md`: append-only operation log
- `wiki/hot.md`: recent context cache (session memory)
- `wiki/overview.md`: executive summary
- `wiki/meta/dashboard.base`: Bases dashboard
- `_templates/`: Obsidian Templater templates
- `.obsidian/snippets/vault-colors.css`: color-coded file explorer

## Cross-Project Integration

Point any Claude Code project at the vault by adding to `CLAUDE.md`:

```markdown
## Wiki Knowledge Base
Path: ~/path/to/vault

When you need context not already in this project:
1. Read wiki/hot.md first (recent context cache)
2. If not enough, read wiki/index.md
3. If you need domain details, read the relevant domain sub-index
4. Only then drill into specific wiki pages
```

## Key Features

- **Auto-organize**: Creates entities, concepts, cross-references automatically
- **Contradiction flagging**: `[!contradiction]` callouts with sources
- **Session memory**: Hot cache persists between conversations
- **Vault maintenance**: 8-category lint (orphans, dead links, gaps)
- **Autonomous research**: 3-round web research with gap-filling
- **Visual canvas**: Via claude-canvas companion
