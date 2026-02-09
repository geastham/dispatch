# API Reference

> REST API endpoints for Dispatch issue management, search, integrations, and real-time updates.

## Overview

Dispatch exposes a REST API via Next.js App Router at `app/api/`. All endpoints require authentication via session cookie or Bearer token (using `requireAuth()` from `lib/utils/auth.ts`).

## Core APIs

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/issues` | GET | List issues with filtering and pagination |
| `/api/issues` | POST | Create a new issue |
| `/api/issues/[id]` | GET | Get a single issue by ID |
| `/api/issues/[id]` | PATCH | Update an issue |
| `/api/issues/[id]` | DELETE | Delete an issue |
| `/api/search` | GET | Semantic search using vector embeddings |
| `/api/board/stream` | GET | SSE stream for real-time board updates |

## Integration Webhooks

| Endpoint | Method | Description | Auth |
|----------|--------|-------------|------|
| `/api/sentry/webhook` | POST | Receive Sentry error webhooks | HMAC-SHA256 signature |
| `/api/sentry/webhook` | GET | Sentry webhook health check | None |
| `/api/github/webhook` | POST | Receive GitHub PR/event webhooks | Webhook secret |
| `/api/mcp/webhook` | POST | Receive MCP agent events | Bearer token |

## MCP Server

Dispatch also provides an MCP (Model Context Protocol) server for agent tool access:

| Endpoint | Transport | Description |
|----------|-----------|-------------|
| `/api/mcp` | Streamable HTTP | MCP server with 18+ tools for issue CRUD, agent dispatch, plan management |

See [MCP Server definition](../../lib/mcp/server.ts) for the full tool list.

## Authentication

All user-facing API endpoints use `requireAuth()` which checks:
1. Session cookie (browser requests)
2. `Authorization: Bearer <DISPATCH_API_KEY>` header (API/agent requests)

Integration webhooks use source-specific verification (e.g., HMAC-SHA256 for Sentry).

## Environment Variables

See [.env.example](../../.env.example) for the full list. Key API-related variables:

| Variable | Purpose |
|----------|---------|
| `DISPATCH_API_KEY` | Bearer token for API authentication |
| `DISPATCH_PASSWORD` | Web UI login password |
| `SENTRY_CLIENT_SECRET` | Sentry webhook signature verification |
| `GITHUB_TOKEN` | GitHub API access for correlation |

## Related Documentation

- [Integrations](../integrations/README.md) — Webhook setup and external issue linking
- [Architecture](../architecture/README.md) — System-level technical design
