---
name: claude-blog
source: https://github.com/AgriciDaniel/claude-blog
stars: 442
description: Claude Code skill ecosystem for blog content creation, optimization, and management. Generates complete articles, briefs, calendars, and schemas, dual-optimized for Google rankings and AI citation platforms (ChatGPT, Perplexity, AI Overviews).
---

# Claude Blog — AI Blog Creation Skill

22 sub-skills for creating, optimizing, and managing blog content at scale.

## Commands

| Command | Description |
|---------|-------------|
| `/blog write <topic>` | Write a new blog post from scratch |
| `/blog rewrite <file>` | Optimize an existing blog post |
| `/blog analyze <file>` | Quality audit with 0-100 score |
| `/blog brief <topic>` | Generate a detailed content brief |
| `/blog calendar` | Generate an editorial calendar |
| `/blog strategy <niche>` | Blog strategy and topic ideation |
| `/blog outline <topic>` | SERP-informed content outline |
| `/blog seo-check <file>` | Post-writing SEO validation |
| `/blog schema <file>` | Generate JSON-LD schema markup |
| `/blog repurpose <file>` | Repurpose for social, email, YouTube |
| `/blog geo <file>` | AI citation readiness audit |
| `/blog image [generate|edit|setup]` | AI image generation via Gemini |
| `/blog audit [directory]` | Full-site blog health assessment |
| `/blog cannibalization [directory]` | Detect keyword overlap across posts |
| `/blog factcheck <file>` | Verify statistics against cited sources |
| `/blog persona [create|list|apply]` | Manage writing personas and voice profiles |
| `/blog taxonomy [sync|audit|suggest]` | Tag/category CMS management |
| `/blog notebooklm <question>` | NotebookLM source-grounded research |
| `/blog audio [generate|voices|setup]` | Audio narration via Gemini TTS |
| `/blog google [command] [args]` | Google API data: PSI, CrUX, GSC, GA4 |

## 12 Content Templates

Auto-selected based on topic and intent: how-to guide, listicle, case study, comparison, pillar page, product review, thought leadership, roundup, tutorial, news analysis, data research, FAQ knowledge base.

## 5-Category Quality Scoring (100 Points)

| Category | Points | Focus |
|----------|--------|-------|
| Content Quality | 30 | Depth, readability, originality, engagement |
| SEO Optimization | 25 | Headings, title, keywords, links, meta |
| E-E-A-T Signals | 15 | Author, citations, trust, experience |
| Technical Elements | 15 | Schema, images, speed, mobile, OG tags |
| AI Citation Readiness | 15 | Citability, Q&A format, entity clarity |

Scoring bands: Exceptional (90-100), Strong (80-89), Acceptable (70-79), Below Standard (60-69), Rewrite (<60).

## Key Features

- **Dual Optimization**: Targets both Google rankings and AI citation platforms
- **AI Content Detection**: Burstiness scoring, known AI phrase detection, vocabulary diversity
- **Persona-Driven Writing**: Configurable voice profiles with NNGroup 4-dimension tone framework
- **Fact-Checking Pipeline**: Statistics verification with source URL fetching and confidence scoring
- **Keyword Cannibalization Detection**: Identifies overlap across posts with merge/differentiate recommendations
- **CMS Taxonomy Management**: WordPress, Shopify, Ghost, Strapi, Sanity support
- **Visual Media**: Pixabay/Unsplash/Pexels sourcing, AI image generation via Gemini, SVG chart generation
- **Audio Narration**: Gemini TTS with 30 voices, 80+ languages, 3 modes

## Platform Support

Next.js/MDX, Astro, Hugo, Jekyll, WordPress, Ghost, 11ty, Gatsby, static HTML.
