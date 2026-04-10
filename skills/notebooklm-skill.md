---
name: notebooklm-skill
source: https://github.com/claude-world/notebooklm-skill
stars: 166
description: NotebookLM does the research, Claude writes the content. Research → Synthesis → Content Creation → Publishing. Connects trending topic discovery → NotebookLM deep research → AI content creation → multi-platform publishing.
---

# NotebookLM Skill

NotebookLM does the research, Claude writes the content. The only tool that connects trending topic discovery → NotebookLM deep research → AI content creation → multi-platform publishing.

## Pipeline

```
Sources (URLs, PDFs) → NotebookLM (research) → Claude (content) → Platforms (publish)
```

## Quick Start

```bash
# Zero install
uvx notebooklm-skill --help
uvx --from notebooklm-skill notebooklm-mcp   # Start MCP server

# Authenticate (one-time, opens browser)
uvx notebooklm login
```

## CLI Commands

| Command | Description |
|---------|-------------|
| `create` | Create notebook with URL/text sources |
| `list` | List all notebooks |
| `delete` | Delete a notebook |
| `add-source` | Add source (URL, text, file) to notebook |
| `ask` | Ask research question (returns answer + citations) |
| `summarize` | Get notebook summary |
| `generate` | Generate artifact (audio, video, slides, etc.) |
| `download` | Download generated artifact |
| `research` | Run deep web research |
| `podcast` | Generate podcast (auto-downloads) |
| `qa` | Generate quiz |

## Artifact Generation (9 types)

| Artifact | Format |
|----------|--------|
| Audio | M4A (podcast) |
| Video | MP4 |
| Slides | PDF / PPTX |
| Report | Markdown |
| Quiz | JSON / Markdown / HTML |
| Flashcards | JSON / Markdown / HTML |
| Mind map | JSON |
| Infographic | PNG |
| Data table | CSV |

## Pipeline Workflows

| Workflow | Input → Output |
|---------|----------------|
| `research-to-article` | URLs → Article draft JSON |
| `research-to-social` | URLs → Platform-specific social post |
| `trend-to-content` | Geo + count → Content per trend |
| `batch-digest` | RSS URL → Newsletter digest |
| `generate-all` | URLs → Audio, video, PDF, etc. |

## MCP Server Setup

```json
{
  "mcpServers": {
    "notebooklm": {
      "command": "uvx",
      "args": ["--from", "notebooklm-skill", "notebooklm-mcp"]
    }
  }
}
```

## Integrations

- **trend-pulse**: Real-time trending topic discovery from 7 sources
- **threads-viral-agent**: Auto-publish research-backed social posts
