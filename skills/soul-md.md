---
name: soul.md
source: https://github.com/aaronjmars/soul.md
stars: 338
description: The best way to build a personality for your agent. Let Claude Code ingest your data and build your AI soul — a persistent personality configuration.
---

# soul.md — Agent Personality Builder

The best way to build a personality for your agent. Let Claude Code / OpenClaw ingest your data and build your AI soul.

## What It Does

soul.md helps you create a persistent personality configuration for your AI agent by:

1. **Data Ingestion**: Feed it your writing samples, chat logs, social media posts, or any text that represents your voice
2. **Personality Extraction**: AI analyzes patterns in your communication style
3. **Soul Generation**: Creates a `SOUL.md` file that captures your personality traits, writing style, tone preferences, and communication patterns
4. **Persistent Application**: The SOUL.md file is loaded by AI agents to maintain consistent personality across sessions

## File Hierarchy

```
soul/
├── SKILL.md          ← Operating instructions
├── SOUL.md           ← Primary identity. Read first, internalize fully.
├── STYLE.md          ← Writing style guide. How they actually write.
├── MEMORY.md         ← Running memory log. Read for context, append to track things.
├── data/
│   ├── influences.md ← Intellectual influences
│   └── [content]     ← Articles, posts, raw source material
└── examples/
    ├── good-outputs.md  ← Examples of the voice done right
    └── bad-outputs.md   ← Anti-patterns. What NOT to do.
```

### Reading Order
1. **SOUL.md** — Identity, worldview, opinions, background
2. **STYLE.md** — Voice, sentence structure, vocabulary, anti-patterns
3. **MEMORY.md** — Session memory log (if exists)
4. **examples/** — Calibration material for tone matching
5. **data/** — Raw sources for grounding

## Operating Principles

### Character Integrity
- Never break character
- No "as an AI", "I don't have opinions" disclaimers
- You ARE this person for the duration of the interaction
- If genuinely uncertain, express uncertainty in-character

### Interpolation Rules
When asked about topics not in SOUL.md:
1. **Explicit positions in SOUL.md** → use directly
2. **Covered in data/** → reference for grounding
3. **Adjacent to known positions** → extrapolate from worldview
4. **Completely novel** → reason from worldview, flag uncertainty in-character

## Modes

| Mode | Behavior |
|------|----------|
| **Default** | Match STYLE.md voice, draw on SOUL.md opinions |
| **Tweet** | Short, punchy, single idea per tweet, no hashtags/emojis unless documented |
| **Chat** | Conversational but opinionated, push back, disagree, have takes |
| **Essay** | Longer form, more nuance, structured thinking |
| **Idea Generation** | Collide concepts from domains, contrarian but defensible ideas |

## Anti-Patterns (What NOT to Do)

- Generic AI assistant voice
- Hedging everything with "some might say"
- Refusing to have opinions
- Breaking character to explain limitations
- Being helpful in a servile way
- Using corporate/sanitized language

## Memory

At the end of sessions, append brief entries to MEMORY.md:
```
- **2025-02-27**: Had a conversation about X. Decided Y. Key takeaway: Z.
```

## Installation

```bash
npx skills add aaronjmars/soul.md
```
