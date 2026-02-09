# Phase 0: Sentry Integration

> **Status:** ✅ Complete

## Overview

Automatic issue creation from Sentry production errors. Dispatch receives webhook events from Sentry, creates tracked issues with rich context, deduplicates against existing records, and correlates errors with recent GitHub activity.

## User Stories

- As an operator, I want production errors to automatically create Dispatch issues so that nothing falls through the cracks
- As an operator, I want regressed errors to be flagged so that I know a previously-fixed issue has returned
- As an operator, I want escalating errors tracked so that I can prioritize growing problems
- As an operator, I want duplicate Sentry events deduplicated so that I don't get flooded with tickets

## Scope

### In Scope

- [x] Webhook handler at `POST /api/sentry/webhook`
- [x] HMAC-SHA256 signature verification via `SENTRY_CLIENT_SECRET`
- [x] Issue creation for `created` (new), `unresolved` (regressed), `unresolved` (escalating)
- [x] Event filtering (ignore `ongoing`, `resolved`, `assigned`, `archived`)
- [x] Deduplication via `dispatch_external_issue` table
- [x] Priority mapping (Sentry high→P1, medium→P2, low→P4, default→P3)
- [x] Auto-labeling with "Sentry" label
- [x] Rich issue descriptions (error details, location, impact, project info, links)
- [x] GitHub correlation (recent commits, deployments, stack trace file matching)
- [x] Health check endpoint at `GET /api/sentry/webhook`

### Out of Scope

- Auto-resolve when Sentry issue is resolved (Phase 2)
- Comment sync between Sentry and Dispatch (Phase 2)
- Metric alerts support
- Project-level filtering

## Acceptance Criteria

- [x] Webhook receives and validates Sentry events
- [x] New/regressed/escalating events create issues
- [x] Duplicate events return deduplicated response
- [x] Priority correctly mapped from Sentry to Dispatch
- [x] Issues labeled with "Sentry"
- [x] Descriptions include error details, location, impact, and Sentry link
- [x] GitHub correlation enriches descriptions when available
- [x] Invalid signatures return 401

## Dependencies

- Sentry Internal Integration configured with webhook URL
- `SENTRY_CLIENT_SECRET` environment variable
- `GITHUB_TOKEN` and `GITHUB_REPO` for GitHub correlation (optional)

## Technical Approach

### Setup

1. Create a Sentry Internal Integration at **Settings > Developer Settings > Internal Integrations**
2. Set webhook URL to `https://your-domain.com/api/sentry/webhook`
3. Enable **issue** webhooks, set **Issue & Event**: Read and **Project**: Read permissions
4. Copy Client Secret to `SENTRY_CLIENT_SECRET` env var

### Webhook Events

#### Events That Create Issues

| Action | Substatus | Description |
|--------|-----------|-------------|
| `created` | `new` | A brand new error occurred for the first time |
| `unresolved` | `regressed` | A resolved error has occurred again |
| `unresolved` | `escalating` | An existing error is spiking in frequency |

#### Events That Are Ignored

| Action | Substatus | Reason |
|--------|-----------|--------|
| `created` | `ongoing` | Not a new unique error |
| `resolved` | - | Error was fixed, no action needed |
| `assigned` | - | Just an assignment change |
| `archived` | - | Issue was intentionally ignored |

### Issue Title Format

```
[project-slug] Error message
```

### Priority Mapping

| Sentry Priority | Dispatch Priority |
|-----------------|-------------------|
| high | P1 |
| medium | P2 |
| low | P4 |
| (default) | P3 |

### Security

Webhook signature verification using HMAC-SHA256:
1. Sentry signs the request body using Client Secret
2. Signature sent in `Sentry-Hook-Signature` header
3. Dispatch recomputes and compares using `crypto.timingSafeEqual()`
4. Invalid signatures return `401 Unauthorized`

> If `SENTRY_CLIENT_SECRET` is not set, signature verification is skipped (development only).

### GitHub Correlation

When enabled (`GITHUB_TOKEN` + `GITHUB_REPO`):
1. Extracts file paths from the error's stack trace
2. Searches for commits made within 48 hours before the error first appeared
3. Matches commit file changes against stack trace files
4. Fetches recent deployments to identify when code was released

### API Reference

**POST /api/sentry/webhook**

| Status | Description |
|--------|-------------|
| 200 | Success (created or deduplicated) |
| 401 | Invalid signature |
| 400 | Invalid JSON |
| 500 | Server error |

**GET /api/sentry/webhook** — Health check endpoint

## Troubleshooting

### Webhook not receiving events
1. Check that the webhook URL is correct and publicly accessible
2. Verify the integration is enabled in Sentry
3. Check that "issue" webhooks are enabled

### Issues not being created
1. Check server logs for `[Sentry Webhook]` messages
2. Verify the event type and substatus match the filters
3. Check if the issue was deduplicated (`deduplicated: true` in response)

### Signature verification failing
1. Ensure `SENTRY_CLIENT_SECRET` is set correctly
2. Check that you're using the Client Secret (not the Client ID)
3. Verify no proxy is modifying the request body
