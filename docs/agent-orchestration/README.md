# Agent Orchestration

> Autonomous Claude Code agents dispatched via GitHub Actions to investigate issues, write plans, and implement fixes.

## Overview

Agent Orchestration is the core capability of Dispatch. It manages the full lifecycle of AI agents — from spawning investigations on issues to reviewing implementation plans and monitoring live agent activity. Agents run as GitHub Actions workflows using Claude Code, communicating results back to Dispatch via REST API.

The system supports multiple workflow types (auto-investigate, PRD-investigate, PRD-implement), budget and concurrency controls, real-time terminal streaming, and iterative refinement through retry-with-context.

## Documentation Structure

```
/agent-orchestration/
├── README.md                          # This file
├── ROADMAP.md                         # Phased timeline
├── VISION.md                          # Long-term strategy
├── ARCHITECTURE.md                    # Technical design
├── /requirements/
│   ├── 0_core_workflows/README.md     # Agent lifecycle, spawning, plans
│   └── 1_fleet_management/README.md   # Budget controls, monitoring, fleet panel
└── /reference/                        # Technical reference (optional)
```

## Quick Links

| Document | Description |
|----------|-------------|
| [ROADMAP.md](./ROADMAP.md) | Phased timeline and milestones |
| [VISION.md](./VISION.md) | Long-term strategy for agent orchestration |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Technical design, data flows, lifecycle diagram |
| [Phase 0: Core Workflows](./requirements/0_core_workflows/README.md) | Agent lifecycle, spawning, plan review |
| [Phase 1: Fleet Management](./requirements/1_fleet_management/README.md) | Budget controls, monitoring, fleet panel |

## Implementation Status

| Phase | Name | Status | Notes |
|-------|------|--------|-------|
| **0** | Core Workflows | ✅ Complete | Agent lifecycle, spawning, plan review, live monitoring |
| **1** | Fleet Management | ✅ Complete | Budget controls, concurrency limits, fleet panel |
