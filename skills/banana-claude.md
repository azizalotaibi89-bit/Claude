---
name: banana-claude
source: https://github.com/AgriciDaniel/banana-claude
stars: 187
description: AI image generation skill for Claude Code where Claude acts as Creative Director using Google's Gemini Nano Banana models. Interprets intent, selects domain expertise, constructs optimized prompts using Google's 5-component formula.
---

# Banana Claude — AI Image Generation

Claude acts as Creative Director for AI image generation using Google's Gemini models.

## Commands

| Command | Description |
|---------|-------------|
| `/banana` | Interactive — Claude detects intent and guides you |
| `/banana generate <idea>` | Full Creative Director pipeline |
| `/banana edit <path> <instructions>` | Intelligent image editing |
| `/banana chat` | Multi-turn visual session (maintains consistency) |
| `/banana inspire [category]` | Browse 2,500+ prompt database |
| `/banana batch <idea> [N]` | Generate N variations (default: 3) |
| `/banana setup` | Configure MCP and API key |
| `/banana preset [list|create|show|delete]` | Manage brand/style presets |
| `/banana cost [summary|today|estimate]` | View cost tracking |

## The 5-Component Prompt Formula

Instead of "a cat in space", Claude constructs:

> A medium shot of a tabby cat floating weightlessly inside the cupola module of the International Space Station, paws outstretched toward a floating droplet of water, Earth visible through the circular windows behind. Soft directional light from the windows illuminates the cat's fur with a blue-white rim light...

**Components**: Subject (physical detail) → Action (gesture) → Location/Context (setting) → Composition (shot, framing) → Style (camera, reference, lighting)

## Domain Modes

| Mode | Best For |
|------|----------|
| **Cinema** | Dramatic, storytelling scenes |
| **Product** | E-commerce, packshots |
| **Portrait** | People, characters |
| **Editorial** | Fashion, lifestyle |
| **UI/Web** | Icons, illustrations |
| **Logo** | Branding, identity |
| **Landscape** | Backgrounds, wallpapers |
| **Infographic** | Data, diagrams |
| **Abstract** | Generative art, textures |

## What Makes This Different

- **Intent Analysis**: Understands what you actually need (blog header? app icon?)
- **Domain Expertise**: Selects the right creative lens automatically
- **Prompt Adaptation**: Translates from 2,500+ curated prompt database
- **Post-Processing**: Crops, removes backgrounds, converts formats, resizes
- **Batch Variations**: Generates N variations rotating different components
- **Session Consistency**: Maintains character/style across multi-turn conversations
- **4K Resolution**: Up to 4096×4096
- **14 Aspect Ratios**: Including ultra-wide 21:9 for cinematic

## Requirements

- Claude Code
- Google AI API key (free tier available)
- ImageMagick (optional, for post-processing)
