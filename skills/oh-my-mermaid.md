---
name: oh-my-mermaid
source: https://github.com/oh-my-mermaid/oh-my-mermaid
stars: 873
description: Turn complex codebases into clear, navigable architecture diagrams with Claude Code. AI analyzes your codebase and generates Mermaid diagrams and documentation organized as architectural perspectives.
---

# Oh My Mermaid — Codebase Architecture Diagrams

AI writes code in seconds. Humans understand it in hours. Oh My Mermaid bridges that gap by generating architecture diagrams from your codebase.

## What It Does

AI analyzes your codebase and generates "perspectives" — different architectural views containing Mermaid diagrams and documentation organized in a nested filesystem structure under `.omm/`.

## Installation

```bash
npm install -g oh-my-mermaid
omm setup
```

Then use `/omm-scan` within supported AI tools to analyze a project.

## Commands

| Command | Description |
|---------|-------------|
| `omm setup` | Register skills with your AI tool |
| `omm view` | Open the diagram viewer |
| `omm config language` | Set content language |
| `/omm-scan` | Analyze project and generate diagrams |

## Supported Platforms

- Claude Code
- Codex
- Cursor
- OpenClaw
- Antigravity

## Key Features

- **Multiple perspectives**: Different architectural views (data flow, component hierarchy, dependency graph)
- **Mermaid diagrams**: Industry-standard diagram format
- **Organized output**: Nested filesystem structure under `.omm/`
- **Cloud storage**: Optionally store privately via ohmymermaid.com
- **Public sharing**: Share diagrams publicly

## Cloud Features

| Command | Description |
|---------|-------------|
| `omm login` | Authenticate |
| `omm link` | Link project to cloud |
| `omm push` | Push diagrams to cloud |
