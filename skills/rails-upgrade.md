---
name: rails-upgrade
source: https://github.com/ombulabs/claude-code_rails-upgrade-skill
stars: 205
description: A Claude Code skill to upgrade Ruby on Rails applications from version 2.3 through 8.1. Based on 60,000+ developer hours of upgrade experience from FastRuby.io.
---

# Rails Upgrade Assistant

Helps you upgrade Ruby on Rails applications from version 2.3 through 8.1. Built on real-world experience from FastRuby.io — 60,000+ developer hours of Rails upgrade experience.

## What It Does

- **Detection Scripts**: Bash scripts that scan your codebase for breaking changes specific to your target Rails version
- **Comprehensive Upgrade Reports**: Detailed migration guides with OLD vs NEW code examples from your actual codebase
- **app:update Previews**: Shows exactly what configuration files will change

## Usage

```
"Upgrade my Rails app to 7.2"
"Help me upgrade from Rails 6.1 to 7.0"
"What breaking changes are in Rails 8.0?"
"Create a detection script for Rails 7.1"
```

## Commands

| Command | Description |
|---------|-------------|
| `/rails-upgrade` | Start the upgrade assistant |
| "Upgrade to Rails X.Y" | Generate detection script for target version |
| "Here's my findings.txt" | Generate reports from detection results |
| "Show app:update changes" | Preview configuration file changes |
| "Plan upgrade from X to Y" | Get multi-hop upgrade strategy |

## Workflow

1. **Ask for an upgrade** → Claude generates a detection script
2. **Run the script** → Script outputs `rails_{version}_upgrade_findings.txt`
3. **Share the findings** → Claude generates detailed reports
4. **Implement the changes** → Follow the step-by-step migration plan

## Key Methodology

### Sequential Upgrades Only
Never skip versions. Each version builds on previous changes.
```
✅ Correct: 6.0 → 6.1 → 7.0 → 7.1
❌ Wrong:   6.0 → 7.1 (skipping versions)
```

### Dual-Boot Strategy
Run your application with two Rails versions simultaneously using `next_rails` gem. Test both versions during transition.

### Deprecation-First Approach
1. Enable deprecation warnings in current version
2. Fix all deprecation warnings
3. Deploy fixes to production
4. Then bump Rails version

## Prerequisites

Depends on companion skills:
- **rails-load-defaults skill**: Incremental `load_defaults` verification
- **dual-boot skill**: Dual-boot setup with `next_rails`
