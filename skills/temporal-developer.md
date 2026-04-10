---
name: temporal-developer
source: https://github.com/temporalio/skill-temporal-developer
stars: 120
description: Comprehensive skill for developing with Temporal. Covers workflows, activities, workers, testing, and deployment across Python, TypeScript, Go, and Java SDKs.
---

# Temporal Development Skill

Comprehensive skill for building Temporal applications. End-to-end development playbook for durable workflow orchestration.

## Supported SDKs

- Python ✅
- TypeScript ✅
- Go ✅
- Java ✅
- .NET 🚧
- Ruby 🚧
- PHP 🚧

## Installation

```bash
# Via npx skills
npx skills add temporalio/skill-temporal-developer

# Via manual clone
mkdir -p ~/.claude/skills && git clone https://github.com/temporalio/skill-temporal-developer ~/.claude/skills/temporal-developer
```

## What It Covers

- **Workflow design**: Defining workflows with proper patterns (saga, state machine, pipeline)
- **Activity implementation**: Writing activities with retries, timeouts, heartbeats
- **Worker configuration**: Setting up workers with proper task queue management
- **Testing**: Unit testing workflows and activities with test environments
- **Signal & Query**: Inter-workflow communication patterns
- **Child workflows**: Composing complex workflows from simpler ones
- **Error handling**: Retry policies, compensation logic, failure propagation
- **Deployment**: Running workers in production with proper observability

## Key Temporal Concepts

### Workflows
- Deterministic code that orchestrates activities
- Must be replay-safe (no random, no time, no network calls)
- State is automatically persisted

### Activities
- Non-deterministic code (API calls, DB queries, file I/O)
- Automatically retried on failure
- Heartbeats for long-running activities

### Workers
- Processes that poll task queues and execute workflows/activities
- Scale horizontally by adding more workers
- Configure max concurrent activities/workflows

### Signals & Queries
- Signals: send data to running workflows
- Queries: read workflow state without side effects
