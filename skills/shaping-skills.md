---
name: shaping-skills
source: https://github.com/rjs/shaping-skills
stars: 946
description: Skills for shaping work with Claude. Focused on the Shape Up methodology — shaping pitches, betting tables, and scoping work before building.
---

# Shaping Skills

Skills for the Shape Up methodology — shaping pitches, betting tables, and scoping work before building. Based on Basecamp's Shape Up framework.

## Skills

### Document Skills — For Collaborative Work

Turn transcripts of real conversations into structured shaping documents. Extremely GIGO (garbage in, garbage out) — they format and distill, not evaluate.

**`/framing-doc`** — Turn conversation transcripts into a framing document that captures the problem worth solving and why it was chosen over alternatives.

**`/kickoff-doc`** — Turn a shaped project kickoff transcript into a reference document for the builder, capturing what was shaped and agreed.

### Solo Skills — More Experimental

For working with Claude directly on shaping and design.

**`/shaping`** — Iterate on both the problem (requirements) and solution (shapes) before committing to implementation. Separates what you need from how you might build it, with fit checks.

**`/breadboarding`** — Map a system into UI affordances, code affordances, and wiring. Shows what users can do and how it works underneath — in one view. Good for slicing into vertical scopes.

## Key Concepts

### Appetite
Not an estimate — it's how much time you're willing to spend. "Small batch" (1-2 weeks) or "big batch" (6 weeks).

### Pitches
Shaped solutions ready for the betting table:
- Problem statement + appetite
- Solution sketch (fat marker sketches, not wireframes)
- Rabbit holes identified + no-gos defined

### Scopes
Meaningful slices of functionality that can be completed independently.

### Hill Charts
Visual progress: uphill (figuring things out) → downhill (executing).

## Installation

```bash
git clone https://github.com/rjs/shaping-skills.git ~/.local/share/shaping-skills
ln -s ~/.local/share/shaping-skills/framing-doc ~/.claude/skills/framing-doc
ln -s ~/.local/share/shaping-skills/kickoff-doc ~/.claude/skills/kickoff-doc
ln -s ~/.local/share/shaping-skills/breadboarding ~/.claude/skills/breadboarding
ln -s ~/.local/share/shaping-skills/shaping ~/.claude/skills/shaping
```

## Hook: Ripple Check

Includes a hook that reminds Claude to check for ripple effects when editing shaping documents. When Claude edits a `.md` file with `shaping: true` frontmatter, it prompts a checklist — update affordance tables, fit checks, work streams, etc.
