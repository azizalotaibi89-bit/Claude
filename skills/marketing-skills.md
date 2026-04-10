---
name: marketing-skills
source: https://github.com/kostja94/marketing-skills
stars: 321
description: "160+ markdown skills for AI agents — SEO, content, 40+ page types, paid ads, channels, and strategies. Add project context; get tailored, production-ready output. Works with Cursor, Claude Code, OpenClaw."
---

# Marketing & SEO Skills for AI Agents

160+ skills in 9 categories. Pure markdown — no executable code.

## Quick Start

```bash
# Install specific skills (recommended - 2-3 per task)
npx skills add kostja94/marketing-skills --skill robots-txt title-tag meta-description

# Install all skills
npx skills add kostja94/marketing-skills
```

**Context** (required for tailored output): Copy `project-context.md` to `.cursor/` or `.claude/` and fill in product, audience, brand, keywords.

## Skill Categories

| Category | Scope |
|----------|-------|
| **SEO** | Technical (robots, sitemap, canonical, crawlability), On-Page (title, meta, schema, heading), Content (keyword, content, competitor), Off-Page, Local, Tactics |
| **Content** | Copywriting, video, visual, translation |
| **Paid Ads** | Strategy + 12 platforms (Google, Meta, LinkedIn, TikTok, etc.) |
| **Pages** | 40+ types — brand, content, marketing, legal, utility |
| **Components** | Nav, breadcrumb, footer, hero, CTA, logo, testimonials |
| **Channels** | Affiliate, email, influencer, referral, directories, PR |
| **Platforms** | X, Reddit, LinkedIn, TikTok, YouTube, Medium, GitHub |
| **Strategies** | SEO, cold-start, GEO, branding, GTM, PMF, pricing, domain |
| **Analytics** | Traffic, tracking, Search Console, AI traffic |

## Usage Examples

| You say | Skill triggered |
|---------|----------------|
| "SEO strategy" | seo-strategy |
| "Configure robots.txt" | robots-txt |
| "Optimize title tag" | title-tag |
| "Keyword research" | keyword-research |
| "Create pricing page" | pricing-page-generator |
| "Cold start strategy" | cold-start-strategy |
| "GA4 tracking" | analytics-tracking |

## Workflow

Technical SEO → On-Page → Content → Off-Page. The `seo-strategy` skill orchestrates. Each skill has **Related Skills** for dependencies. Say "skip intro" or "just do it" for repeat tasks.

## Project Context

Without context, outputs stay generic. Add `project-context.md`:
- Overview, product, audience, brand, keywords
- Task status and priority via `project-task-tracker.md`
- Update regularly — stale context degrades quality
