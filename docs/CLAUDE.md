# Documentation Standards — Agent Instructions

> Use when creating, extending, or modifying documentation within this folder.

## Overview

This folder follows a standardized structure for product documentation. All capabilities are organized into **capability folders** with consistent internal structure. Agents MUST follow these patterns when working with documentation.

---

## Folder Structure Pattern

Every capability folder MUST contain:

```
/docs/<capability>/
├── README.md                     # Overview, navigation, status table
├── ROADMAP.md                    # Phased timeline with milestones
├── VISION.md                     # Long-term strategy and goals
├── ARCHITECTURE.md               # Technical design, data flows, diagrams
│
├── /requirements/                # Implementation phases
│   ├── 0_<phase-name>/          # Phase 0 (foundational)
│   │   └── README.md            # Scope, user stories, acceptance criteria
│   ├── 1_<phase-name>/          # Phase 1
│   │   └── README.md
│   └── ...
│
└── /reference/                   # Technical reference docs (optional)
    └── *.md
```

Cross-cutting folders:

```
/docs/
├── /api/                         # API reference documentation
├── /architecture/                # System-level architecture
└── /_archive/                    # Historical/deprecated docs
```

---

## REQUIRED: Before Any Documentation Work

1. **Read the capability README first** — understand current structure and status
2. **Check existing phases** — never duplicate content across phases
3. **Follow numbering convention** — phases use `0_`, `1_`, `2_` prefixes
4. **Update navigation** — add new content to parent README.md tables
5. **Update root README.md** — ensure new capabilities appear in the navigation table

---

## Creating New Capability Folders

### Step 1: Create folder structure
```bash
mkdir -p docs/<capability>/requirements
mkdir -p docs/<capability>/reference
```

### Step 2: Create required files

**README.md** — Must include:
```markdown
# <Capability Name>

> One-line description of what this capability provides.

## Overview
[2-3 paragraphs explaining the capability]

## Documentation Structure
[ASCII tree diagram of folder contents]

## Quick Links
[Markdown table with links to all major documents]

## Implementation Status
| Phase | Name | Status | Notes |
|-------|------|--------|-------|
| **0** | <phase> | ⚪ Planned | <notes> |
```

**ROADMAP.md** — Must include:
```markdown
# <Capability> Roadmap

## Phase Overview
[Timeline table with status]

## Phase 0: <Name>
### Goals
### Key Deliverables
### Success Criteria
```

**VISION.md** — Must include:
```markdown
# <Capability> Vision

## Current State
## Target State
## Strategic Goals
## Success Metrics
```

**ARCHITECTURE.md** — Must include:
```markdown
# <Capability> Architecture

## System Overview
[High-level diagram]

## Data Model
[Schema definitions or ERD]

## Integration Points
[How this connects to other systems]

## Technical Decisions
[Key architectural choices and rationale]
```

### Step 3: Update root README.md
Add the new capability to the Capabilities navigation table.

---

## Creating New Requirement Phases

### Step 1: Create phase folder
```bash
mkdir docs/<capability>/requirements/<N>_<phase-name>
```

### Step 2: Create phase README.md

**REQUIRED sections:**
```markdown
# Phase <N>: <Phase Name>

> **Status:** ⚪ Planned | 🔵 In Design | 🟡 In Progress | ✅ Complete

## Overview
## User Stories
## Scope
### In Scope
### Out of Scope
## Acceptance Criteria
## Dependencies
## Technical Approach
```

### Step 3: Update parent README.md
Add the new phase to the Implementation Status table and Quick Links section.

---

## Status Indicators

Use these consistently across all documentation:

| Symbol | Meaning |
|--------|---------|
| ⚪ | Planned — not yet started |
| 🔵 | In Design — spec work in progress |
| 🟡 | In Progress — implementation underway |
| ✅ | Complete — shipped and verified |
| 🔴 | Blocked — waiting on dependency |

---

## Naming Conventions

| Element | Convention | Example |
|---------|------------|---------|
| Capability folders | kebab-case | `client-sdk`, `agent-orchestration` |
| Phase folders | `<N>_snake_case` | `0_core_workflows`, `1_fleet_management` |
| Document files | SCREAMING_SNAKE.md | `TECHNICAL_SPECIFICATION.md` |
| Reference files | kebab-case.md | `caching-strategy.md` |

---

## Cross-Referencing

Use relative paths for internal links:
```markdown
# Good
See [Agent Orchestration](./agent-orchestration/README.md)
See [Phase 0 Spec](./requirements/0_core_workflows/README.md)

# Bad — absolute paths break portability
See [Agent Orchestration](/docs/agent-orchestration/README.md)
```

---

## Anti-Patterns to Avoid

| Don't | Do Instead |
|-------|------------|
| Create docs in root `/docs/` | Use capability subfolders |
| Duplicate content across phases | Reference previous phases |
| Skip README.md | Always create navigation README |
| Use inconsistent status indicators | Use the standard symbols above |
| Create orphan documents | Update parent README links |
| Mix implementation details in specs | Separate to `/reference/` folder |
| Link to archived files | Link to their successors |

---

## Existing Capability Folders

| Folder | Purpose | Status |
|--------|---------|--------|
| `/agent-orchestration/` | Agent lifecycle, spawning, plan review, fleet management | ✅ Complete |
| `/integrations/` | External system integrations (Sentry, GitHub, Linear) | ✅ Complete |
| `/api/` | API reference documentation | ✅ Complete |
| `/architecture/` | System-level architecture | ✅ Complete |
| `/_archive/` | Historical/deprecated docs | Reference only |

---

## Validation Checklist

Before committing documentation changes, verify:

- [ ] New capability has all 4 required files (README, ROADMAP, VISION, ARCHITECTURE)
- [ ] New phases have README.md with status, scope, and acceptance criteria
- [ ] Parent README.md updated with links to new content
- [ ] Root README.md updated with navigation to new capabilities
- [ ] Status indicators are consistent
- [ ] Cross-references use relative paths
- [ ] No orphan documents without navigation links
- [ ] Archived files not linked from active documentation

---

## Quick Commands

```bash
# Create new capability
mkdir -p docs/<name>/requirements docs/<name>/reference && \
touch docs/<name>/{README,ROADMAP,VISION,ARCHITECTURE}.md

# Create new phase
mkdir docs/<capability>/requirements/<N>_<name> && \
touch docs/<capability>/requirements/<N>_<name>/README.md

# Find all incomplete phases
grep -r "🔵\|🟡\|⚪" docs/*/README.md

# Validate structure
find docs -name "*.md" -not -path "docs/_archive/*" | sort
```
