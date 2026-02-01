# Documentation Standards - Agent Instructions

> Use when creating, extending, or modifying product specifications, requirements, and technical documentation within this folder.

## Overview

This folder follows an opinionated structure for product documentation. All capabilities are organized into **capability folders** with consistent internal structure. Agents MUST follow these patterns when working with documentation.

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
│   │   ├── README.md            # Scope, user stories, acceptance criteria
│   │   ├── TECHNICAL_SPECIFICATION.md  # Schemas, APIs, contracts
│   │   └── API_REFERENCE.md     # Endpoint documentation (if applicable)
│   │
│   ├── 1_<phase-name>/          # Phase 1
│   └── ...
│
└── /reference/                   # Technical reference docs (optional)
    └── *.md                      # Implementation details, guides
```

---

## REQUIRED: Before Any Documentation Work

1. **Read the capability README first** — understand current structure and status
2. **Check existing phases** — never duplicate content across phases
3. **Follow numbering convention** — phases use `0_`, `1_`, `2_` prefixes
4. **Update navigation** — add new content to parent README.md tables

---

## Creating New Capability Folders

When creating a new capability section:

### Step 1: Create folder structure
```bash
mkdir -p docs/<capability>/requirements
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
[Timeline diagram or table]

## Phase 0: <Name>
### Goals
### Key Deliverables
### Success Criteria

## Phase 1: <Name>
...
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

---

## Creating New Requirement Phases

When adding a new phase to an existing capability:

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
[What this phase delivers]

## User Stories
- As a <role>, I want <goal> so that <benefit>

## Scope

### In Scope
- [ ] Feature 1
- [ ] Feature 2

### Out of Scope
- Deferred item 1

## Acceptance Criteria
- [ ] Criterion 1
- [ ] Criterion 2

## Dependencies
- Requires Phase <N-1> completion
- External dependency X

## Technical Approach
[High-level implementation strategy]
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
| Capability folders | kebab-case | `client-sdk`, `frontend-admin` |
| Phase folders | `<N>_snake_case` | `0_entity_api`, `1_enrichment_pipeline` |
| Document files | SCREAMING_SNAKE.md | `TECHNICAL_SPECIFICATION.md` |
| Reference files | kebab-case.md | `caching-strategy.md` |

---

## Cross-Referencing

Use relative paths for internal links:
```markdown
# Good
See [Knowledge Graph](../knowledge/README.md)
See [Phase 0 Spec](./requirements/0_core/TECHNICAL_SPECIFICATION.md)

# Bad - absolute paths break portability
See [Knowledge Graph](/docs/knowledge/README.md)
```

---

## Superpowers Integration

This structure is compatible with [superpowers](https://github.com/obra/superpowers) workflows:

### Plans Location
Implementation plans go in: `docs/plans/YYYY-MM-DD-<feature-name>.md`

### Skill Triggers
- **Use writing-plans skill** when spec exists and you're ready to implement
- **Use brainstorming skill** when requirements are unclear
- **Use verification-before-completion skill** when marking phases complete

### Task Granularity
When planning documentation work, each task should be 2-5 minutes:
- ✅ "Create README.md for Phase 2 with user stories"
- ✅ "Add API_REFERENCE.md with endpoint table"
- ❌ "Document entire capability" (too broad)

---

## Anti-Patterns to Avoid

| ❌ Don't | ✅ Do Instead |
|----------|---------------|
| Create docs in root `/docs/` | Use capability subfolders |
| Duplicate content across phases | Reference previous phases |
| Skip README.md | Always create navigation README |
| Use inconsistent status indicators | Use the standard symbols above |
| Create orphan documents | Update parent README links |
| Mix implementation details in specs | Separate to `/reference/` folder |

---

## Existing Capability Folders

| Folder | Purpose | Status |
|--------|---------|--------|
| `/cognitive-graph/` | Core Cognitive Decision Graph technology | 🔵 In Design |
| `/cognitive-reasoning/` | Per-client ML/RL training (Shop-R1) | 🔵 In Design |
| `/cognitive-signal/` | Signal processing & experimentation | 🔵 In Design |
| `/research-agents/` | Intelligent workflow orchestration | ⚪ Planned |
| `/customer-mcp/` | External agent integration (MCP) | ⚪ Planned |
| `/persona-optimization/` | Graph-PRefLexOR optimization | 🔵 In Design |
| `/insights-engine/` | Analytics & insights API | ⚪ Planned |
| `/api/` | API reference documentation | - |
| `/architecture/` | System-level architecture docs | - |
| `/guides/` | Getting started, development, deployment guides | - |
| `/_archive/` | Historical/deprecated docs | - |

---

## Quick Commands

```bash
# Create new capability
mkdir -p docs/<name>/requirements && \
touch docs/<name>/{README,ROADMAP,VISION,ARCHITECTURE}.md

# Create new phase
mkdir docs/<capability>/requirements/<N>_<name> && \
touch docs/<capability>/requirements/<N>_<name>/README.md

# Find all incomplete phases
grep -r "🔵\|🟡\|⚪" docs/*/README.md
```

---

## Validation Checklist

Before committing documentation changes, verify:

- [ ] New capability has all 4 required files (README, ROADMAP, VISION, ARCHITECTURE)
- [ ] New phases have README.md with status, scope, and acceptance criteria
- [ ] Parent README.md updated with links to new content
- [ ] Status indicators are consistent
- [ ] Cross-references use relative paths
- [ ] No orphan documents without navigation links
