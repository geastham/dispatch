# Integrations Vision

## Current State

Dispatch integrates with Sentry for automatic issue creation from production errors, with GitHub correlation to identify suspected causes. A generic external issue linking system supports Sentry, GitHub, and Linear as sources, providing deduplication and traceability.

Current capabilities:
- Sentry webhook handler with signature verification
- Automatic issue creation for new, regressed, and escalating errors
- Deduplication via `dispatch_external_issue` table
- Priority mapping from Sentry to Dispatch
- GitHub commit/deployment correlation for root cause hints
- Generic linking API supporting multiple external sources

## Target State

A unified integration hub where Dispatch serves as the central nervous system for all engineering events — errors, incidents, deployments, and alerts. Bidirectional sync keeps all systems in alignment, and new integrations can be added through a standardized plugin pattern.

- All engineering observability tools feed into Dispatch
- Status changes propagate bidirectionally
- Rich context from multiple sources aggregated on each issue
- Self-service integration configuration via UI

## Strategic Goals

1. **Unified issue funnel** — All engineering events (errors, incidents, alerts) flow into Dispatch as issues
2. **Bidirectional traceability** — Changes in Dispatch reflect back to source systems and vice versa
3. **Zero-config onboarding** — New integrations follow a standardized pattern with minimal setup
4. **Rich context aggregation** — Issues enriched with data from multiple sources for faster resolution

## Success Metrics

| Metric | Current | Target |
|--------|---------|--------|
| Integrated sources | 3 (Sentry, GitHub, Linear) | 6+ |
| Deduplication rate | Active for Sentry | 100% across all sources |
| Bidirectional sync | Not implemented | All linked sources |
| Avg. setup time for new integration | Manual | <15 min via UI |
