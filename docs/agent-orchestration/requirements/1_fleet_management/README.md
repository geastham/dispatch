# Phase 1: Fleet Management

> **Status:** ✅ Complete

## Overview

Budget controls, concurrency management, and fleet-wide visibility to prevent runaway costs and ensure safe agent operation at scale. This phase adds the guardrails needed for production deployment of autonomous agents.

## User Stories

- As an operator, I want daily spawn budgets per workflow type so that agent costs don't exceed expectations
- As an operator, I want to see fleet-wide status at a glance so that I know how many agents are running and what they cost
- As an operator, I want concurrency limits per issue so that two agents don't conflict on the same issue
- As an operator, I want cooldown periods on auto-spawned agents so that recurring errors don't trigger infinite loops

## Scope

### In Scope

- [x] Daily spawn budget system (`dispatch_spawn_budget` table)
- [x] Budget limits by workflow type (error_fix: 10/day, prd_investigate: 5/day, prd_implement: 5/day)
- [x] Fleet Status Panel in sidebar (active count, budget bars, daily cost)
- [x] Expanded fleet view (active spawns list, outcome distribution)
- [x] Concurrency limit: one agent per issue at a time
- [x] Cooldown periods for auto-spawned error fixes (per error fingerprint)
- [x] Force override option in Retry dialog to bypass budget/concurrency limits

### Out of Scope

- Cross-repository fleet management
- Automatic budget scaling based on usage patterns
- Cost attribution per team/user

## Acceptance Criteria

- [x] Budget enforced: spawns blocked when daily limit reached
- [x] Fleet panel shows active agents with pulsing green dot
- [x] Budget bars show usage per workflow type (EF, PRD)
- [x] Daily cost displayed in fleet panel
- [x] Expanded view shows active spawn details and outcome distribution
- [x] Concurrency check prevents duplicate agent runs per issue
- [x] Cooldown prevents repeated auto-spawns for same error fingerprint
- [x] Force option bypasses all limits when explicitly used

## Dependencies

- Requires Phase 0 (Core Workflows) completion
- `dispatch_spawn_budget` table in PostgreSQL

## Technical Approach

Budget tracking uses the `dispatch_spawn_budget` database table, checked before each spawn. The Fleet Status Panel queries active workflows and aggregates daily spend. Concurrency is enforced by checking for existing running GitHub Actions workflows before dispatching new ones. Cooldown periods are tracked per error fingerprint with configurable duration.

### Default Budget Limits

| Type | Default Limit | Purpose |
|------|--------------|---------|
| `error_fix` | 10/day | Prevent runaway auto-remediation |
| `prd_investigate` | 5/day | Limit investigation costs |
| `prd_implement` | 5/day | Limit implementation costs |
