# Dispatch Documentation

> Autonomous agent orchestration platform. Next.js + PostgreSQL + pgvector + GitHub Actions + Claude.

## Capabilities

| Capability | Description | Status |
|-----------|-------------|--------|
| [Agent Orchestration](./agent-orchestration/README.md) | Autonomous Claude Code agents — lifecycle, spawning, plan review, fleet management | ✅ Complete |
| [Integrations](./integrations/README.md) | External system integrations — Sentry, GitHub, Linear | ✅ Complete |

## Cross-Cutting

| Section | Description |
|---------|-------------|
| [API Reference](./api/README.md) | REST API endpoints, authentication, MCP server |
| [Architecture](./architecture/README.md) | System design, database, technology stack |
| [Archive](./_archive/README.md) | Historical/deprecated documentation |

## Documentation Structure

```
/docs/
├── README.md                          # This file — root navigation
├── CLAUDE.md                          # Agent instructions for maintaining docs
│
├── /agent-orchestration/              # Agent lifecycle and fleet management
│   ├── README.md                      # Overview and status table
│   ├── ROADMAP.md                     # Phased timeline
│   ├── VISION.md                      # Long-term strategy
│   ├── ARCHITECTURE.md                # Technical design
│   └── /requirements/
│       ├── 0_core_workflows/          # Agent spawning, plans, monitoring
│       └── 1_fleet_management/        # Budgets, concurrency, fleet panel
│
├── /integrations/                     # External system integrations
│   ├── README.md                      # Overview and status table
│   ├── ROADMAP.md                     # Phased timeline
│   ├── VISION.md                      # Long-term strategy
│   ├── ARCHITECTURE.md                # Technical design
│   └── /requirements/
│       ├── 0_sentry_integration/      # Sentry webhook setup and behavior
│       └── 1_external_issue_linking/  # Generic linking API
│
├── /api/                              # API reference
│   └── README.md                      # Endpoints, auth, MCP
│
├── /architecture/                     # System architecture
│   └── README.md                      # Tech stack, database, patterns
│
├── /_archive/                         # Historical docs
│   ├── README.md                      # Archive index
│   ├── agent-orchestration.md         # (superseded)
│   ├── sentry-integration.md         # (superseded)
│   └── external-issue-linking.md      # (superseded)
│
└── /screenshots/                      # UI screenshots
    ├── board.png
    ├── github-action.png
    ├── terminal-chat.png
    └── terminal.png
```

## Quick Start

1. **New to Dispatch?** Start with [Agent Orchestration](./agent-orchestration/README.md) to understand how agents work
2. **Setting up integrations?** See [Integrations](./integrations/README.md) for Sentry and external linking
3. **API reference?** Check [API Reference](./api/README.md) for endpoints and authentication
4. **System design?** Read [Architecture](./architecture/README.md) for the technical overview

## Status Indicators

| Symbol | Meaning |
|--------|---------|
| ⚪ | Planned — not yet started |
| 🔵 | In Design — spec work in progress |
| 🟡 | In Progress — implementation underway |
| ✅ | Complete — shipped and verified |
| 🔴 | Blocked — waiting on dependency |

## Environment Setup

See [.env.example](../.env.example) for required environment variables:

- `PG_DATABASE_URL` — PostgreSQL connection string
- `ANTHROPIC_API_KEY` — For orchestrator and agents
- `DISPATCH_PASSWORD` — Web UI authentication
- `DISPATCH_API_KEY` — API authentication
- `GITHUB_REPO` — Target repository (owner/repo)
- `GITHUB_TOKEN` — For dispatching agent workflows
- `SENTRY_CLIENT_SECRET` — Sentry webhook verification

## Contributing

When adding new documentation:

1. Read [CLAUDE.md](./CLAUDE.md) for documentation standards
2. Follow the capability folder structure (README, ROADMAP, VISION, ARCHITECTURE)
3. Use phase folders under `/requirements/` with `0_`, `1_`, `2_` prefixes
4. Update this README with navigation links
5. Use consistent status indicators
