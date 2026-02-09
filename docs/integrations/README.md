# Integrations

> External system integrations for automatic issue creation, deduplication, and traceability.

## Overview

Dispatch integrates with external systems (Sentry, GitHub, Linear) to automatically create and link issues. When a production error occurs in Sentry or a relevant event fires in GitHub, Dispatch creates a tracked issue, deduplicates against existing records, and preserves traceability back to the source system.

The integration system is built on two layers:
1. **Webhook handlers** — Receive events from external systems (e.g., `/api/sentry/webhook`)
2. **External issue linking** — Database-backed deduplication and traceability via `dispatch_external_issue`

## Documentation Structure

```
/integrations/
├── README.md                                  # This file
├── ROADMAP.md                                 # Phased timeline
├── VISION.md                                  # Long-term strategy
├── ARCHITECTURE.md                            # Technical design
├── /requirements/
│   ├── 0_sentry_integration/README.md         # Sentry webhook setup and behavior
│   └── 1_external_issue_linking/README.md     # External linking API and dedup
└── /reference/                                # Technical reference (optional)
```

## Quick Links

| Document | Description |
|----------|-------------|
| [ROADMAP.md](./ROADMAP.md) | Phased timeline and milestones |
| [VISION.md](./VISION.md) | Long-term integration strategy |
| [ARCHITECTURE.md](./ARCHITECTURE.md) | Technical design, webhook flow, data model |
| [Phase 0: Sentry Integration](./requirements/0_sentry_integration/README.md) | Sentry webhook setup, events, dedup, GitHub correlation |
| [Phase 1: External Issue Linking](./requirements/1_external_issue_linking/README.md) | Linking API, supported sources, metadata |

## Implementation Status

| Phase | Name | Status | Notes |
|-------|------|--------|-------|
| **0** | Sentry Integration | ✅ Complete | Webhook handler, dedup, priority mapping, GitHub correlation |
| **1** | External Issue Linking | ✅ Complete | Generic linking API for Sentry, GitHub, Linear |
