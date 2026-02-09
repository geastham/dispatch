# Integrations Roadmap

## Phase Overview

| Phase | Name | Status | Description |
|-------|------|--------|-------------|
| **0** | Sentry Integration | ✅ Complete | Webhook handler, dedup, priority mapping, GitHub correlation |
| **1** | External Issue Linking | ✅ Complete | Generic linking API for Sentry, GitHub, Linear |
| **2** | Bidirectional Sync | ⚪ Planned | Two-way status and comment sync with external systems |
| **3** | Additional Sources | ⚪ Planned | PagerDuty, Datadog, Jira, Slack integrations |

---

## Phase 0: Sentry Integration

### Goals
- Automatically create Dispatch issues from Sentry error events
- Deduplicate to prevent duplicate issues for the same error
- Map Sentry priority to Dispatch priority
- Correlate errors with recent GitHub commits and deployments

### Key Deliverables
- Webhook handler at `/api/sentry/webhook`
- HMAC-SHA256 signature verification
- Issue creation with rich descriptions (error details, location, impact)
- Deduplication via `dispatch_external_issue` table
- GitHub commit/deployment correlation

### Success Criteria
- [x] New Sentry errors create Dispatch issues
- [x] Regressed and escalating errors handled
- [x] Duplicate events deduplicated
- [x] Priority mapping applied correctly
- [x] GitHub correlation enriches issue descriptions

---

## Phase 1: External Issue Linking

### Goals
- Provide a generic API for linking Dispatch issues to any external system
- Support multiple sources (Sentry, GitHub, Linear) with consistent interface
- Store rich metadata from external systems

### Key Deliverables
- `externalIssueService.ts` with CRUD operations
- Database schema with unique constraint on (source, external_id)
- Metadata storage in JSONB column

### Success Criteria
- [x] Links can be created, queried, and checked for existence
- [x] Unique constraint prevents duplicate links
- [x] Cascade delete maintains referential integrity

---

## Phase 2: Bidirectional Sync

### Goals
- Update external issue status when Dispatch issue is resolved
- Add comments to external issues with Dispatch activity
- Sync assignees between systems

### Key Deliverables
- Outbound webhook/API calls to external systems
- Status mapping configuration
- Comment sync engine

### Success Criteria
- [ ] Resolving a Dispatch issue updates the linked external issue
- [ ] Agent activity synced as comments to external systems

---

## Phase 3: Additional Sources

### Goals
- Expand integration support to PagerDuty, Datadog, Jira, Slack
- Standardized webhook handler pattern for new sources
- Project/channel filtering

### Key Deliverables
- Webhook handlers for each new source
- Source-specific priority and metadata mapping
- Configuration UI for integration management

### Success Criteria
- [ ] At least 2 additional sources integrated
- [ ] Consistent dedup and linking behavior across all sources
