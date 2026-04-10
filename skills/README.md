# Skills from skills.sh

A curated collection of the top skills from the [skills.sh](https://skills.sh) marketplace — an ecosystem of AI agent skills for Claude Code, Cursor, Codex, and other coding agents.

## Skills Index

### Development & Engineering

| Skill | Stars | Description |
|-------|-------|-------------|
| [context-mode](context-mode.md) | 6968 | Context window optimization — 98% reduction in context usage |
| [claude-skills-collection](claude-skills-collection.md) | 10333 | 220+ skills for engineering, marketing, product, compliance |
| [oh-my-mermaid](oh-my-mermaid.md) | 873 | Codebase → architecture diagrams with Mermaid |
| [solana-dev](solana-dev.md) | 455 | End-to-end Solana development playbook |
| [temporal-developer](temporal-developer.md) | 120 | Temporal workflow development (Python, TS, Go, Java) |
| [rails-upgrade](rails-upgrade.md) | 205 | Rails upgrade assistant (2.3 → 8.1) |
| [ai-agent-team](ai-agent-team.md) | 322 | 6 professional dev agents + Thread Manager memory |

### Content & Marketing

| Skill | Stars | Description |
|-------|-------|-------------|
| [seo](seo.md) | 4461 | Universal SEO analysis — 16 sub-skills, 11 subagents |
| [claude-blog](claude-blog.md) | 442 | Blog creation ecosystem — 22 sub-skills |
| [claude-ads](claude-ads.md) | 1991 | Paid advertising audit — 225+ checks, 7 platforms |
| [marketing-skills](marketing-skills.md) | 321 | 160+ marketing/SEO markdown skills |

### Creative & Media

| Skill | Stars | Description |
|-------|-------|-------------|
| [app-store-screenshots](app-store-screenshots.md) | 3642 | App Store & Google Play screenshot generator |
| [banana-claude](banana-claude.md) | 187 | AI image generation with Creative Director pipeline |

### Knowledge & Research

| Skill | Stars | Description |
|-------|-------|-------------|
| [claude-obsidian](claude-obsidian.md) | 369 | Obsidian wiki companion — Karpathy's LLM Wiki pattern |
| [notebooklm-skill](notebooklm-skill.md) | 166 | NotebookLM research → Claude content → publishing |
| [soul-md](soul-md.md) | 338 | Agent personality builder |

### Productivity & Orchestration

| Skill | Stars | Description |
|-------|-------|-------------|
| [nelson](nelson.md) | 241 | Multi-agent orchestration (Royal Navy metaphor) |
| [token-optimizer](token-optimizer.md) | 242 | Find ghost tokens, optimize context usage |
| [shaping-skills](shaping-skills.md) | 946 | Shape Up methodology for product development |

### Deployment

| Skill | Stars | Description |
|-------|-------|-------------|
| [pinme](pinme.md) | 3171 | Zero-config IPFS frontend deployment |

## How to Install Skills

Most skills can be installed via:

```bash
# Using npx skills CLI
npx skills add <owner>/<repo>

# Or manually
git clone https://github.com/<owner>/<repo>.git
cp -r <repo>/skills/* ~/.claude/skills/
```

## What Are Skills?

Skills are **markdown files** that give AI agents focused knowledge and workflows. Add them to your project directory (`.claude/skills/`, `.cursor/skills/`, etc.) and the agent automatically picks the right skill based on your prompt.

Skills are pure markdown — no executable code, no security risks. They encode domain expertise, best practices, and structured workflows that make AI agents dramatically more effective at specific tasks.

## Source

All skills sourced from [skills.sh](https://skills.sh) and their respective GitHub repositories. See individual skill files for source links and attribution.
