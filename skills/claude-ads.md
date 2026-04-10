---
name: claude-ads
source: https://github.com/AgriciDaniel/claude-ads
stars: 1991
description: Comprehensive paid advertising audit and optimization skill. Covers Google Ads, Meta Ads, YouTube Ads, LinkedIn Ads, TikTok Ads, Microsoft Ads, and Apple Search Ads with 225+ audit checks, industry-specific templates, and parallel subagent delegation.
---

# Claude Ads — Paid Advertising Audit Skill

225+ audit checks across 7 ad platforms with weighted scoring, parallel agents, industry templates, and AI creative generation.

## Commands

| Command | Description |
|---------|-------------|
| `/ads audit` | Full multi-platform audit with parallel subagent delegation |
| `/ads google` | Google Ads deep analysis (Search, PMax, Display, YouTube, Demand Gen) |
| `/ads meta` | Meta Ads deep analysis (FB, IG, Advantage+ Shopping) |
| `/ads youtube` | YouTube Ads specific analysis |
| `/ads linkedin` | LinkedIn Ads deep analysis (B2B, Lead Gen, TLA) |
| `/ads tiktok` | TikTok Ads deep analysis (Creative, Shop, Smart+) |
| `/ads microsoft` | Microsoft/Bing Ads deep analysis |
| `/ads creative` | Cross-platform creative quality audit and fatigue detection |
| `/ads landing` | Landing page quality assessment |
| `/ads budget` | Budget allocation and bidding strategy review |
| `/ads apple` | Apple Search Ads deep analysis |
| `/ads plan <type>` | Strategic ad plan with industry templates |
| `/ads competitor` | Competitor ad intelligence across all platforms |

## Full Audit Subagents

Spawns 6 parallel subagents:
- **audit-google**: 74 checks (Search, PMax, Display, YouTube, Demand Gen)
- **audit-meta**: 46 checks (Pixel/CAPI, Creative, Structure, Audience)
- **audit-creative**: 21 cross-platform creative quality checks
- **audit-tracking**: 7 conversion tracking health checks
- **audit-budget**: 24 budget and bidding strategy checks
- **audit-compliance**: 18 compliance and regulatory checks

## Ads Health Score (0-100)

| Grade | Score | Action Required |
|-------|-------|-----------------|
| A | 90-100 | Minor optimizations only |
| B | 75-89 | Some improvement opportunities |
| C | 60-74 | Notable issues need attention |
| D | 40-59 | Significant problems present |
| F | <40 | Urgent intervention required |

## Industry Templates

Supported business types for `/ads plan`:
- `saas`: Trial/demo focus, Google + LinkedIn primary
- `ecommerce`: Shopping/PMax, ROAS-focused, seasonal
- `local-service`: Google Search + LSA, call tracking, geo radius
- `b2b-enterprise`: LinkedIn ABM, long sales cycle, pipeline metrics
- `info-products`: Meta + YouTube, webinar/VSL funnels
- `mobile-app`: Meta + Google UAC, MMP required, LTV:CPI
- `real-estate`: Special Ad Category (housing)
- `healthcare`: HIPAA compliance, LegitScript
- `finance`: Special Ad Category (credit), required disclosures
- `agency`: Multi-client management, reporting framework

## Quality Gates

- Never recommend Broad Match without Smart Bidding (Google)
- 3x Kill Rule: flag CPA >3x target for immediate pause
- Budget sufficiency: Meta >=5x CPA/ad set, TikTok >=50x CPA/ad group
- Learning phase protection: no edits during active learning
- Compliance: auto-check Special Ad Categories
