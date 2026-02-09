# Agent Orchestration Architecture

## System Overview

```
┌──────────────────┐     ┌───────────────────┐     ┌──────────────────┐
│   Dispatch UI    │     │   GitHub Actions   │     │   Claude API     │
│   (Next.js)      │────▶│   (Workflows)      │────▶│   (Tool Calling) │
│                  │◀────│                    │◀────│                  │
└──────────────────┘     └───────────────────┘     └──────────────────┘
        │                         │                         │
        │ SSE stream              │ REST callback           │ Tool results
        ▼                         ▼                         ▼
┌──────────────────┐     ┌───────────────────┐     ┌──────────────────┐
│   Browser        │     │   Dispatch API     │     │   Repository     │
│   (Terminal UI)  │     │   (/api/*)         │     │   (Code + PRs)   │
└──────────────────┘     └───────────────────┘     └──────────────────┘
                                  │
                                  ▼
                         ┌───────────────────┐
                         │   PostgreSQL       │
                         │   (dispatch_*)     │
                         └───────────────────┘
```

## Agent Lifecycle

```
                   Investigate
Issue Created ──────────────────► Agent Investigating
                                        │
                              Plan submitted
                                        │
                                        ▼
                               Awaiting Review ◄──── Reject (with feedback)
                                        │
                                  Approve Plan
                                  (auto-implement ✓)
                                        │
                                        ▼
                               Agent Implementing
                                        │
                              ┌─────────┼──────────┐
                              ▼         ▼          ▼
                          Completed   Blocked    Failed
                          (PR open)   (needs     (retry
                                      input)     available)
```

## Data Model

### Key Tables

| Table | Purpose |
|-------|---------|
| `dispatch_issue` | Core issue data, links to agent status |
| `dispatch_agent` | AI agent records |
| `dispatch_agent_activity` | Agent investigation logs and structured events |
| `dispatch_spawn_budget` | Daily spawn limits by workflow type |

### Agent Status Flow

```
Idle → Investigating → Awaiting Review → Implementing → (Completed | Blocked | Failed)
```

### Run Outcomes

| Outcome | Description |
|---------|-------------|
| Completed | Changes made, PR opened |
| No Changes Needed | Already implemented or not applicable |
| Investigation Done | Findings posted, ready for plan review |
| Blocked | Hit a stop condition, needs human input |
| Needs Decision | Multiple valid approaches, human should choose |
| Failed | Crashed or couldn't determine outcome |

## Integration Points

### GitHub Actions
- Workflows defined in `.github/workflows/`
- Dispatched via GitHub API (`workflow_dispatch` event)
- Agent communicates back via `DISPATCH_API_URL` + `DISPATCH_API_KEY`

### SSE Streaming
- Terminal output streamed via Server-Sent Events
- WebSocket server at `lib/terminal/websocket-server.ts`
- Issue detail page subscribes to agent's output stream

### REST API Callbacks
- Agents post plans, outcomes, and activity events back to Dispatch
- Authenticated via `DISPATCH_API_KEY` Bearer token

### Claude API
- Orchestrator uses Claude with tool calling
- Tools defined in `lib/services/orchestratorTools.ts`
- MCP server provides 18+ tools for issue CRUD and agent dispatch

## Technical Decisions

| Decision | Rationale |
|----------|-----------|
| GitHub Actions for agent execution | Leverages existing CI/CD, no custom compute needed |
| SSE for terminal streaming | Simpler than WebSocket for one-way data, auto-reconnect |
| Plan review gate | Keeps human in the loop for quality control |
| Budget system per workflow type | Prevents cost overruns from auto-spawned agents |
| Structured outcomes in `.scratch/run-result.json` | Enables programmatic handling of agent results |

## Workflow Types

| Workflow | Trigger | Purpose |
|----------|---------|---------|
| `auto-investigate` | Automatic (error alerts) | Quick investigation and fix attempt |
| `prd-investigate` | Manual (UI click) | Deep investigation, produces implementation plan |
| `prd-implement` | Manual or auto-chain | Implements approved plan, opens PR |
| `qa-test` | Manual | Quality assurance testing |
| `deep-research` | Manual | In-depth research and analysis |
