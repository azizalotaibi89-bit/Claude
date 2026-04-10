---
name: nelson
source: https://github.com/harrymunro/nelson
stars: 241
description: Orchestrates multi-agent task execution using a Royal Navy squadron metaphor — from mission planning through parallel work coordination to stand-down. Use when work needs parallel agent orchestration, tight task coordination with quality gates, structured delegation with progress checkpoints, or a documented decision log.
argument-hint: "[mission description]"
---

# Nelson — Multi-Agent Orchestration

Enhance agent teams with military-standard organisation. Orchestrates multi-agent task execution using a Royal Navy squadron metaphor.

## When to Use

- Work needs parallel agent orchestration
- Tight task coordination with quality gates
- Structured delegation with progress checkpoints
- A documented decision log

## The 7 Steps

### Step 1: Issue Sailing Orders
- Receive the mission description from the user
- Clarify scope, constraints, and success criteria
- Define the theatre of operations

### Step 2: Draft Battle Plan
- Break mission into discrete tasks
- Identify dependencies between tasks
- Estimate complexity and assign priority
- Define quality gates for each task

### Step 3: Form the Squadron
- Assign agents to tasks based on capabilities
- Define roles: flagship (coordinator), ships of the line (workers), scouts (research)
- Establish communication protocols

### Step 4: Get Permission to Sail
- Present the battle plan to the user
- Get explicit approval before proceeding
- Allow modifications to the plan

### Step 5: Run Quarterdeck Rhythm
- Execute tasks in parallel where possible
- Monitor progress at regular intervals
- Coordinate handoffs between agents
- Track completed vs. remaining work

### Step 6: Set Action Stations
- Handle blockers and unexpected issues
- Escalate decisions that require user input
- Adapt the plan as needed
- Run quality gate checks

### Step 7: Stand Down and Log Action
- Compile results from all agents
- Generate mission report with outcomes
- Document decisions made and rationale
- Archive for future reference

## Standing Orders

| Order | Rule |
|-------|------|
| Chain of Command | All strategic decisions go through flagship |
| Signal Discipline | Agents report progress at checkpoints |
| Rules of Engagement | Stay within defined scope |
| Damage Control | If an agent fails, redistribute work |
| No Friendly Fire | Agents must not overwrite each other's work |

## Admiralty Doctrine

- **Parallel by default**: Independent tasks run simultaneously
- **Sequential when dependent**: Wait for prerequisites
- **Quality gates enforce standards**: No task is "done" until it passes
- **Decision log is sacred**: Every major choice is recorded with rationale
