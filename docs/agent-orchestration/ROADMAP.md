# Agent Orchestration Roadmap

## Phase Overview

| Phase | Name | Status | Description |
|-------|------|--------|-------------|
| **0** | Core Workflows | ✅ Complete | Agent lifecycle, spawning, plan review, monitoring |
| **1** | Fleet Management | ✅ Complete | Budget controls, concurrency, fleet status panel |
| **2** | Advanced Orchestration | ⚪ Planned | Multi-agent coordination, agent-to-agent handoff |
| **3** | Self-Healing Pipelines | ⚪ Planned | Automated retry strategies, error pattern learning |

---

## Phase 0: Core Workflows

### Goals
- Establish the full agent lifecycle (idle → investigating → awaiting review → implementing → completed)
- Enable spawning agents from the issue detail page
- Support plan review with approve/reject flow
- Provide real-time terminal output streaming via SSE

### Key Deliverables
- GitHub Actions workflow integration for `auto-investigate`, `prd-investigate`, `prd-implement`
- Plan submission and review UI
- Terminal output streaming
- Agent activity event logging
- Retry-with-context capability

### Success Criteria
- [x] Agents can be spawned from the UI
- [x] Plans are submitted and reviewable
- [x] Terminal output streams in real-time
- [x] Agents report structured outcomes (completed, blocked, failed, etc.)

---

## Phase 1: Fleet Management

### Goals
- Prevent runaway agent costs with daily spawn budgets
- Ensure safe concurrency with per-issue limits
- Provide fleet-wide visibility via the Fleet Status Panel

### Key Deliverables
- Daily spawn budget system by workflow type
- Concurrency limits (one agent per issue)
- Cooldown periods for auto-spawned error fixes
- Fleet Status Panel in sidebar

### Success Criteria
- [x] Budgets enforced per workflow type
- [x] Concurrency limits prevent duplicate runs
- [x] Fleet panel shows active agents, budget usage, and daily costs

---

## Phase 2: Advanced Orchestration

### Goals
- Enable multi-agent coordination on complex issues
- Support agent-to-agent handoff for investigation → implementation chains
- Improve plan quality through iterative refinement loops

### Key Deliverables
- Multi-step workflow orchestration
- Agent chain management
- Automatic context passing between agents

### Success Criteria
- [ ] Multi-agent workflows execute end-to-end
- [ ] Context preserved across agent handoffs

---

## Phase 3: Self-Healing Pipelines

### Goals
- Automatically retry failed agents with improved prompts
- Learn from error patterns to improve future runs
- Reduce human intervention for common failure modes

### Key Deliverables
- Intelligent retry strategies based on failure analysis
- Error pattern database
- Automated prompt refinement

### Success Criteria
- [ ] Common failures auto-retried with improved context
- [ ] Failure rate decreases over time
