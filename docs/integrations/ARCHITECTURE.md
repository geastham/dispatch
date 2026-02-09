# Integrations Architecture

## System Overview

```
┌─────────────┐     ┌─────────────┐     ┌─────────────┐
│   Sentry    │     │   GitHub    │     │   Linear    │
│   (errors)  │     │   (PRs)     │     │   (issues)  │
└──────┬──────┘     └──────┬──────┘     └──────┬──────┘
       │ webhook           │ webhook           │ (planned)
       ▼                   ▼                   ▼
┌──────────────────────────────────────────────────────┐
│                 Dispatch API Layer                     │
│           /api/sentry/webhook                         │
│           /api/github/webhook                         │
│           /api/mcp/webhook                            │
└──────────────────────┬───────────────────────────────┘
                       │
            ┌──────────┼──────────┐
            ▼                     ▼
┌──────────────────┐   ┌──────────────────┐
│  Issue Service   │   │  External Issue   │
│  (create/update) │   │  Service (dedup)  │
└────────┬─────────┘   └────────┬─────────┘
         │                      │
         ▼                      ▼
┌──────────────────────────────────────────┐
│              PostgreSQL                   │
│  dispatch_issue  │  dispatch_external_issue│
└──────────────────────────────────────────┘
```

## Data Model

### dispatch_external_issue

```sql
CREATE TABLE dispatch_external_issue (
    id TEXT PRIMARY KEY DEFAULT gen_random_uuid()::text,
    issue_id TEXT NOT NULL REFERENCES dispatch_issue(id) ON DELETE CASCADE,
    source TEXT NOT NULL,           -- 'sentry', 'github', 'linear'
    external_id TEXT NOT NULL,      -- ID in the external system
    external_url TEXT,              -- Direct link to the external issue
    metadata JSONB,                 -- Additional data from external system
    created_at TIMESTAMP(6) WITH TIME ZONE NOT NULL DEFAULT CURRENT_TIMESTAMP,
    UNIQUE(source, external_id)     -- Ensures one link per external issue
);
```

### Indexes

```sql
CREATE INDEX dispatch_external_issue_issue_id_idx ON dispatch_external_issue(issue_id);
CREATE INDEX dispatch_external_issue_source_idx ON dispatch_external_issue(source);
CREATE INDEX dispatch_external_issue_external_id_idx ON dispatch_external_issue(external_id);
```

## Webhook Processing Flow

```
1. Receive webhook POST
2. Verify signature (HMAC-SHA256 for Sentry)
3. Parse event type and action
4. Check if event should create an issue (filter by action/substatus)
5. Check deduplication via findByExternalId()
6. If new: create issue → link external issue → return created
7. If duplicate: return deduplicated response
```

## Integration Points

### Sentry → Dispatch
- **Endpoint:** `POST /api/sentry/webhook`
- **Auth:** HMAC-SHA256 signature via `Sentry-Hook-Signature` header
- **Events:** `issue.created` (new), `issue.unresolved` (regressed/escalating)
- **Output:** New `dispatch_issue` + `dispatch_external_issue` link

### GitHub → Dispatch
- **Endpoint:** `POST /api/github/webhook`
- **Correlation:** Stack trace files matched against recent commits
- **Output:** Enriched issue descriptions with suspected cause

### External Issue Service API

| Function | Purpose |
|----------|---------|
| `findByExternalId(source, externalId)` | Check if external issue already linked |
| `linkExternalIssue(params)` | Create new link between Dispatch and external issue |
| `getExternalLinksForIssue(issueId)` | Get all external links for a Dispatch issue |
| `isExternalIssueLinked(source, externalId)` | Quick existence check |

## Technical Decisions

| Decision | Rationale |
|----------|-----------|
| JSONB for metadata | Flexible schema per source without migrations |
| UNIQUE(source, external_id) | Database-enforced deduplication |
| ON DELETE CASCADE | Automatic cleanup when issues are deleted |
| HMAC-SHA256 with timingSafeEqual | Timing-attack-resistant signature verification |
| Separate service layer | Clean separation between webhook handling and business logic |

## Supported Sources

| Source | External ID Format | Status |
|--------|-------------------|--------|
| `sentry` | Sentry issue ID (e.g., `12345`) | ✅ Complete |
| `github` | `owner/repo#number` (e.g., `yourorg/yourrepo#123`) | ✅ Complete |
| `linear` | Linear issue ID (e.g., `ENG-123`) | ✅ Complete |
