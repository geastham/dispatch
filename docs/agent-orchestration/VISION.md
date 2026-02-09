# Agent Orchestration Vision

## Current State

Dispatch manages autonomous Claude Code agents through GitHub Actions workflows. The system supports a complete agent lifecycle — from issue creation through investigation, plan review, implementation, and outcome reporting. Human operators maintain control through plan review gates, budget limits, and the ability to cancel or retry agents with additional context.

Current capabilities:
- Three workflow types: `auto-investigate`, `prd-investigate`, `prd-implement`
- Real-time terminal output streaming via SSE
- Fleet status panel with budget tracking
- Structured run outcomes for agent accountability

## Target State

A fully autonomous issue resolution pipeline where agents self-coordinate, learn from past runs, and handle increasingly complex tasks with minimal human oversight. Humans shift from reviewing every plan to setting policies and handling escalations.

- Agents chain workflows automatically based on outcomes
- Error patterns inform future investigation strategies
- Fleet management scales across multiple repositories and teams
- Quality improves continuously through feedback loops

## Strategic Goals

1. **Reduce time-to-resolution** — From issue creation to merged PR with minimal human steps
2. **Increase agent reliability** — Higher completion rates, fewer blocked/failed outcomes
3. **Scale horizontally** — Support multiple repositories, teams, and concurrent agent fleets
4. **Build trust** — Transparent agent actions, clear outcomes, auditable decision trails

## Success Metrics

| Metric | Current | Target |
|--------|---------|--------|
| Agent completion rate | Baseline | >80% |
| Avg. time from issue to PR | Baseline | <30 min for P3/P4 |
| Human interventions per issue | ~2 (review + merge) | <1 for routine fixes |
| Fleet utilization | Manual tracking | Automated dashboard |
