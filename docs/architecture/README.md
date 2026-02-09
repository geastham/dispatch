# System Architecture

> Technical architecture of Dispatch — an autonomous agent orchestration platform.

## Overview

Dispatch is built on Next.js 14 (App Router) with PostgreSQL + pgvector for storage and semantic search. Agents run as GitHub Actions workflows using Claude Code, communicating back via REST API. Real-time updates are delivered via Server-Sent Events (SSE).

## Technology Stack

| Layer | Technology |
|-------|-----------|
| **Frontend** | Next.js 14, React, TypeScript |
| **Backend** | Next.js API Routes (App Router) |
| **Database** | PostgreSQL with pgvector extension |
| **Search** | Vector embeddings for semantic similarity |
| **Agent Runtime** | GitHub Actions + Claude Code |
| **Real-time** | Server-Sent Events (SSE) |
| **AI** | Claude API with tool calling |
| **MCP** | Streamable HTTP transport |

## Application Structure

```
app/              -- Next.js pages and API routes
components/       -- React components (terminal, board, issue detail)
lib/
  services/       -- Business logic layer (raw SQL queries via pg)
  mcp/            -- MCP server (tools for issue management)
  utils/          -- Auth, embeddings, helpers
  terminal/       -- WebSocket server for terminal streaming
scripts/
  migrations/     -- Database migrations (run sequentially)
.github/workflows/ -- Agent workflow definitions (Claude Code in GH Actions)
charts/           -- Kubernetes deployment examples
```

## Database Tables

| Table | Purpose |
|-------|---------|
| `dispatch_workspace` | Multi-tenant workspace configuration |
| `dispatch_issue` | Core issue data |
| `dispatch_status` | Workflow statuses (columns) |
| `dispatch_label` | Issue labels/tags |
| `dispatch_agent` | AI agents that can be assigned |
| `dispatch_external_issue` | Links to external systems (Sentry, GitHub) |
| `dispatch_agent_activity` | Agent investigation logs |

## Key Patterns

### Database Access
- Raw SQL via `pg` — no ORM
- All queries live in `lib/services/`
- Tables use `dispatch_` prefix
- Parameterized queries only (`$1, $2`, never string interpolation)

### Authentication
- `requireAuth()` from `lib/utils/auth.ts`
- Checks session cookie OR Bearer token
- All user-facing inputs sanitized, env vars for sensitive config

### Agent Communication
- Agents communicate back via REST API (`DISPATCH_API_URL` + `DISPATCH_API_KEY`)
- Terminal output streamed via SSE to the issue detail page
- Run results declared in `.scratch/run-result.json` with structured outcomes

### MCP Server
- Streamable HTTP transport at `/api/mcp`
- Server definition in `lib/mcp/server.ts`
- 18+ tools for issue CRUD, agent dispatch, plan management

## System Diagram

```
┌──────────────┐     ┌───────────────┐     ┌──────────────┐
│  Browser     │────▶│  Next.js App  │────▶│  PostgreSQL  │
│  (React UI)  │◀────│  (API Routes) │◀────│  (pgvector)  │
└──────────────┘     └───────┬───────┘     └──────────────┘
       │                     │
       │ SSE                 │ workflow_dispatch
       │                     ▼
       │              ┌──────────────┐     ┌──────────────┐
       │              │  GitHub      │────▶│  Claude API  │
       │              │  Actions     │◀────│  (Tools)     │
       │              └──────┬───────┘     └──────────────┘
       │                     │
       │                     │ REST callback
       │                     ▼
       └────────────── SSE stream
```

## Related Documentation

- [Agent Orchestration](../agent-orchestration/README.md) — Agent lifecycle and workflow architecture
- [Integrations](../integrations/README.md) — External system integration architecture
- [API Reference](../api/README.md) — Endpoint documentation
