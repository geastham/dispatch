# Phase 0: Core Workflows

> **Status:** ✅ Complete

## Overview

Core agent workflows that power the Dispatch agent lifecycle — from spawning an investigation to reviewing a plan and approving implementation. This phase establishes the foundational interaction model between humans and AI agents.

## User Stories

- As an operator, I want to spawn an investigation agent on any issue so that the agent can analyze the problem and propose a fix
- As an operator, I want to review an agent's implementation plan before code changes are made so that I maintain quality control
- As an operator, I want to see the agent's terminal output in real-time so that I can monitor what it's doing
- As an operator, I want to retry an agent with additional context so that I can guide it toward a better outcome
- As an operator, I want to cancel a running agent so that I can stop wasted work

## Scope

### In Scope

- [x] Agent lifecycle state machine (Idle → Investigating → Awaiting Review → Implementing → Outcome)
- [x] Spawning agents from issue detail page (Investigate / Start Implementation)
- [x] Three workflow types: `auto-investigate`, `prd-investigate`, `prd-implement`
- [x] Plan submission by agents and human review (approve / request changes)
- [x] Auto-implement toggle on plan approval
- [x] Real-time terminal output streaming via SSE
- [x] Agent activity event logging (actions, observations, completions)
- [x] Retry-with-context dialog (additional instructions, workflow selection, force option)
- [x] Cancel running agent via GitHub Actions API
- [x] Structured run outcomes (Completed, No Changes Needed, Investigation Done, Blocked, Needs Decision, Failed)

### Out of Scope

- Multi-agent coordination (Phase 2+)
- Automatic retry strategies (Phase 3)
- Agent-to-agent handoff without human review

## Acceptance Criteria

- [x] Agent can be spawned from issue detail page
- [x] Investigation produces a structured plan visible in the UI
- [x] Plan can be approved or rejected with feedback
- [x] Approved plan with auto-implement spawns implementation agent
- [x] Terminal output streams in real-time to the browser
- [x] Agent activity events are recorded and displayed
- [x] Agents report structured outcomes in `.scratch/run-result.json`
- [x] Running agents can be cancelled from the UI

## Dependencies

- GitHub Actions infrastructure
- Claude API access with tool calling
- PostgreSQL database with `dispatch_*` tables

## Technical Approach

Agents run as GitHub Actions workflows triggered via `workflow_dispatch`. Each workflow type has a corresponding YAML definition in `.github/workflows/`. Agents use Claude API with tool calling, communicating results back to Dispatch via authenticated REST API calls. Terminal output is streamed to the UI via Server-Sent Events.

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| `C` | Create new issue |
| `/` | Open search |

## Troubleshooting

### Agent spawn fails with "Budget limit reached"
The daily budget for that workflow type is exhausted. Wait until tomorrow, or use **Force** in the Retry dialog to bypass.

### Agent spawn fails with "Concurrency limit"
Another agent is already running on this issue. Cancel the existing run first, or wait for it to complete.

### Terminal Output shows "Connecting..."
The agent may not have started writing output yet, or the SSE connection dropped. Refresh the page.

### Agent completed but no PR
Check the run outcome — it may be "No Changes Needed" or "Blocked". Read the outcome summary for details.

### Plan says "Awaiting Review" but I don't see it
Scroll down on the issue detail page. The Implementation Plan section appears between the description and Activity sections.
