# Phase 1: External Issue Linking

> **Status:** ✅ Complete

## Overview

A generic system for linking Dispatch issues to external tracking systems (Sentry, GitHub, Linear). Provides deduplication, traceability, and metadata storage through the `dispatch_external_issue` table and `externalIssueService.ts` API.

## User Stories

- As an integration developer, I want a consistent API to link external issues to Dispatch so that I can build new integrations quickly
- As an operator, I want to see which external system an issue came from so that I can trace it back to the source
- As an integration developer, I want deduplication built-in so that duplicate webhooks don't create duplicate issues

## Scope

### In Scope

- [x] `dispatch_external_issue` table with unique constraint on (source, external_id)
- [x] Service API: `findByExternalId`, `linkExternalIssue`, `getExternalLinksForIssue`, `isExternalIssueLinked`
- [x] Supported sources: Sentry, GitHub, Linear
- [x] JSONB metadata storage for source-specific context
- [x] Cascade delete when parent issue is removed
- [x] Indexed lookups on issue_id, source, and external_id

### Out of Scope

- Bidirectional sync (updating external system when Dispatch changes)
- Link status tracking (active, stale, broken)
- UI for managing external links

## Acceptance Criteria

- [x] External issues can be linked via `linkExternalIssue()`
- [x] Duplicate links prevented by unique constraint
- [x] `findByExternalId()` returns existing link or null
- [x] `getExternalLinksForIssue()` returns all links for an issue
- [x] `isExternalIssueLinked()` provides quick boolean check
- [x] Deleting a Dispatch issue cascades to external links

## Dependencies

- PostgreSQL with `dispatch_external_issue` table
- `dispatch_issue` table (foreign key target)

## Technical Approach

### Service API

```typescript
import { findByExternalId, linkExternalIssue, getExternalLinksForIssue, isExternalIssueLinked } from "@/lib/services/externalIssueService";
```

| Function | Purpose |
|----------|---------|
| `findByExternalId(source, externalId)` | Find existing Dispatch issue linked to an external issue |
| `linkExternalIssue(params)` | Create a new link between Dispatch and external issue |
| `getExternalLinksForIssue(issueId)` | Get all external links for a Dispatch issue |
| `isExternalIssueLinked(source, externalId)` | Quick existence check |

### Supported Sources

| Source | External ID Format | Example |
|--------|-------------------|---------|
| `sentry` | Sentry issue ID | `12345` |
| `github` | `owner/repo#number` | `yourorg/yourrepo#123` |
| `linear` | Linear issue ID | `ENG-123` |

### Typical Integration Pattern

```typescript
async function handleExternalWebhook(externalId: string, data: ExternalData) {
  // 1. Check for existing link (deduplication)
  const existingLink = await findByExternalId("source", externalId);
  if (existingLink) {
    return { deduplicated: true, issueId: existingLink.issue_id };
  }

  // 2. Create the Dispatch issue
  const issue = await createIssue(workspaceId, { ... });

  // 3. Link to external issue
  await linkExternalIssue({
    issueId: issue.id,
    source: "source",
    externalId: externalId,
    externalUrl: data.url,
    metadata: { /* source-specific data */ },
  });

  return { created: true, issueId: issue.id };
}
```

### Database Constraints

- **UNIQUE(source, external_id):** Each external issue can only be linked once
- **ON DELETE CASCADE:** Deleting a Dispatch issue removes all external links
- **Indexes:** On `issue_id`, `source`, and `external_id` for efficient lookups

## Future Considerations

- **Bidirectional sync:** Update external issue status when Dispatch issue is resolved
- **Multiple links:** A single Dispatch issue linking to multiple external issues (already supported by schema)
- **Link status:** Track active, stale, or broken links
