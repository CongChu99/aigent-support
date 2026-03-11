# AI Development Framework v2 — Human Governance & Large Codebase Management
# Design Specification

**Date:** 2026-03-11
**Status:** Approved
**Owner:** team
**Extends:** docs/specs/2026-03-11-ai-framework-design.md (v1)

---

## 1. Purpose

This document defines the v2 extension of the AI Development Framework. v2 adds
Human Governance and Large Codebase Management capabilities, enabling developer
teams to manage 100k+ line repositories effectively while working with AI agents.

All v1 components remain intact. v2 adds new directories, files, and one new agent
without modifying any existing v1 file.

---

## 2. Design Goals

- **Tiered enforcement** — advisory rules guide, hard gates block; humans decide escalations
- **Dual audience** — every governance document serves both human developers and AI agents
- **ADR-linked memory** — architectural decisions are human-readable AND agent-accessible
- **Domain-first organization** — code organized by business domain, not technical layer
- **Language-agnostic** — health monitoring references tools without mandating them
- **Non-breaking** — v1 architecture unchanged; v2 is additive only

---

## 3. v2 Directory Structure

New additions marked ★. All v1 components unchanged.

```
aigent-support/
├── .ai/
│   ├── agents/
│   │   ├── ...all v1 agents unchanged...
│   │   └── ★ governance-agent.md
│   ├── governance/                        ★ NEW
│   │   ├── README.md
│   │   ├── hard-gates.md
│   │   ├── advisory-rules.md
│   │   ├── ai-safety-rules.md
│   │   ├── dependency-rules.md
│   │   ├── large-codebase-rules.md
│   │   └── refactor-policy.md
│   ├── context/
│   │   ├── ...all v1 context files unchanged...
│   │   └── ★ ownership.md
│   ├── policies/        (unchanged — operational code quality rules)
│   ├── templates/
│   │   ├── ...all v1 templates unchanged...
│   │   └── ★ adr-template.md (replaces stub)
│   └── ...all other v1 dirs unchanged...
│
├── docs/
│   ├── architecture/
│   │   ├── ★ adr/
│   │   │   ├── README.md
│   │   │   ├── ADR-000-template.md
│   │   │   └── ADR-001-domain-driven-organization.md
│   │   └── ★ system-diagram.md
│   ├── ★ health/
│   │   ├── README.md
│   │   ├── metrics.md
│   │   └── health-report-template.md
│   ├── guides/
│   │   ├── ...v1 guides unchanged...
│   │   ├── ★ codebase-map.md
│   │   └── ★ repository-architecture.md
│   ├── specs/
│   └── plans/
│
├── ★ CODEOWNERS
└── ...all v1 root files unchanged...
```

---

## 4. Governance Layer (`.ai/governance/`)

### 4.1 Enforcement Tiers

**Tier 1 — Hard Gates** (blocking, require human sign-off):

| ID | Rule | Trigger |
|----|------|---------|
| HG-001 | Large-scale refactoring | Refactor >3 files or >100 lines |
| HG-002 | Cross-domain changes | Agent edits across domain boundaries |
| HG-003 | Architectural decision without ADR | New pattern/boundary detected in spec |
| HG-004 | Release without health report | Release step reached, no health report |
| HG-005 | Reverse dependency | Import violates apps→services→libs flow |

**Tier 2 — Advisory Rules** (flagged, non-blocking):

| ID | Rule | Threshold |
|----|------|-----------|
| AR-001 | Module size | File >300 lines; module >1000 lines |
| AR-002 | Cyclomatic complexity | Function complexity >10 |
| AR-003 | Test coverage drift | Coverage <80% |
| AR-004 | Dead code | Any unused exports detected |
| AR-005 | Naming drift | Files not following domain-naming convention |

### 4.2 File Contents Summary

**`hard-gates.md`** — Full definition of HG-001 to HG-005, including trigger conditions and resolution paths.

**`advisory-rules.md`** — Full definition of AR-001 to AR-005, including thresholds and recommended actions.

**`ai-safety-rules.md`** — AI behaviour guardrails:
- AS-001: No full-file rewrites (diff only, except files <50 lines)
- AS-002: No module moves/renames without ADR
- AS-003: One domain per workflow step
- AS-004: Declare all dependency changes explicitly
- AS-005: Never delete files without human confirmation

**`dependency-rules.md`** — Allowed flow: `apps → services → libs`. Reverse dependencies trigger HG-005.

**`large-codebase-rules.md`** — Module size limits, domain split criteria, naming conventions at scale, AI agent constraints at scale.

**`refactor-policy.md`** — 20% effort reservation per cycle, what qualifies as a refactor window, process, and AI agent rules during refactor windows.

---

## 5. Governance Agent

### Role
Read-only enforcer. Invoked by the orchestrator at three checkpoints. Does not write code, produce specs, or implement features.

### Agent Definition

```yaml
name: governance-agent
role: Governance Enforcer
skills: [governance-check, dependency-audit]
tools: [read]
memory:
  - context/system.md
  - context/project.md
  - context/ownership.md
  - governance/hard-gates.md
  - governance/advisory-rules.md
  - governance/ai-safety-rules.md
  - governance/dependency-rules.md
  - governance/large-codebase-rules.md
  - memory/architecture-decisions.md
```

### Invocation Points

| Checkpoint | When | Rules Checked |
|------------|------|---------------|
| pre-implementation | Before coder-agent starts | HG-001, HG-002, HG-003, AS-001–AS-005 |
| pre-review | Before reviewer-agent starts | All advisory rules (AR-001–AR-005) |
| pre-release | Before release step | HG-004 (health report), ownership check |

### Report Format

```
GOVERNANCE CHECK: <checkpoint>
════════════════════════════════════
✓ HG-001  No large-scale refactor detected
⚠ AR-001  inventory_service.py at 480 lines (limit 500)
✗ HG-003  New module boundary — ADR required
════════════════════════════════════
RESULT: BLOCKED — resolve HG-003 before proceeding
```

### Workflow Integration

`pre_check` field added to implementation, review, and release steps in all core workflows:

```yaml
- id: implementation
  agent: coder-agent
  pre_check:
    agent: governance-agent
    checkpoint: pre-implementation
  success_criteria: Code written to src/, builds without errors
```

---

## 6. ADR System

### Location
`docs/architecture/adr/` — canonical human-readable ADRs
`.ai/memory/architecture-decisions.md` — agent-readable summaries (one line per ADR)

### Numbering
ADR-000 is the template. Increment from ADR-001. Format: `ADR-NNN-short-title.md`

### Lifecycle
`proposed → accepted | rejected | superseded by ADR-NNN`

### Template Fields
- **Context** — situation and constraints that forced the decision
- **Decision** — what was decided, one or two sentences
- **Alternatives Considered** — options evaluated and why they were not chosen
- **Consequences** — positive, negative, and neutral outcomes
- **Governance Impact** — which hard gates are triggered; which teams are affected

### Memory Sync Protocol
After every ADR is accepted:
1. Add one-line summary to `.ai/memory/architecture-decisions.md`
2. Format: `## ADR-NNN: [title] — [status] [date]`
3. Include: decision summary + link to full ADR

### First ADR
ADR-001 documents the domain-driven organization decision made during v1 design.
It is included as a working example in `docs/architecture/adr/`.

---

## 7. Repository Architecture + Domain-Driven Organization

### Recommended Structure

```
repo/
├── apps/          # User-facing applications
├── services/      # Business domain services (organized by domain)
├── libs/          # Shared utilities (no business logic)
├── tests/         # Integration and end-to-end tests
├── docs/          # All documentation
└── .ai/           # AI Development Framework
```

### Domain-First Principle

Organize by business domain, not technical layer.

**Correct (domain-first):**
```
services/inventory/
  inventory_service.py
  inventory_controller.py
  inventory_model.py
  inventory_tests.py
```

**Incorrect (layer-first):**
```
models/inventory_model.py
controllers/inventory_controller.py
services/inventory_service.py
```

### Dependency Direction (enforced by HG-005)
`apps → services → libs`

- `libs`: zero knowledge of services or apps
- `services`: depend on libs only; no cross-service imports
- `apps`: orchestrate services; no business logic

### Module Size Limits

| Unit | Advisory (AR-001) | Hard Split |
|------|-------------------|------------|
| Single file | 300 lines | 500 lines |
| Domain module | 1000 lines | 2000 lines |
| Service | 5000 lines | Extract sub-service |

### When to Split a Domain
All of these must be true:
- Owns its own team
- Different deployment cadence
- Zero runtime coupling with siblings
- Exceeds hard split threshold

---

## 8. Code Ownership

### Dual-File Strategy

**`CODEOWNERS`** (project root) — VCS-enforced. GitHub, GitLab, and Bitbucket read this natively. Maps path patterns to team handles.

**`.ai/context/ownership.md`** — Agent-readable. Governance-agent reads this during pre-review and pre-release checks. Mirrors CODEOWNERS in markdown table format.

### Ownership Rules
- Changes crossing ownership boundaries require sign-off from both teams
- Changes to `/.ai/governance/` and `/CODEOWNERS` are always HARD GATE (HG-002)
- Governance-agent flags cross-ownership changes as advisory during review
- Both files must be kept in sync — stale ownership maps cause false governance passes

---

## 9. Code Health Monitoring

### Health Report Requirement
A health report is required before every release (HG-004, enforced by governance-agent at pre-release checkpoint).

### Reports Location
`docs/health/YYYY-MM-DD-<release-name>-health.md`

### Five Metrics

| Metric | Advisory Threshold | Hard Gate |
|--------|-------------------|-----------|
| Test coverage | <85% | <80% blocks release |
| Cyclomatic complexity | >10 per function | — |
| Dead code | Any found | — |
| Module size | File >300, module >1000 | — |
| Dependency vulnerabilities | Any non-critical | Critical blocks release |

### Tool References
`docs/health/metrics.md` documents which tools to run for each metric. Language-agnostic — teams fill in their specific tool commands during project initialization.

### Workflow Integration
The `project-development.yml` release step includes a `pre_check` that invokes the governance-agent at the `pre-release` checkpoint, which validates that a health report exists for the current release cycle.

---

## 10. Architecture Visualization

### `docs/architecture/system-diagram.md`
Living document showing domain boundaries, dependency directions, and team ownership. Updated whenever domains are added, removed, or restructured.

**Agent use:** governance-agent reads this to enforce AS-003 (one domain per step) and HG-002 (no cross-domain changes).

**Update protocol:**
1. Adding a domain: update diagram + table, create ADR, update CODEOWNERS
2. Removing a domain: update diagram, mark ADR superseded
3. Restructuring: create ADR first, then update diagram

---

## 11. Documentation Navigation

### `docs/guides/codebase-map.md`
Entry-point navigation guide for developers and AI agents. Covers:
- Where things live (domain index)
- Key files to read before starting work
- AI agent navigation protocol (load this → system-diagram → ownership → hard-gates)

### `docs/guides/repository-architecture.md`
Full reference for the repository structure decisions:
- Domain-first vs. layer-first comparison
- Dependency direction rules and enforcement
- Module size guidelines and split criteria
- AI agent constraints at scale

---

## 12. v1 Compatibility

The following v1 components are unchanged:

| Component | Status |
|-----------|--------|
| `.ai/agents/` (6 core agents) | Unchanged |
| `.ai/workflows/` (4 core workflows) | Updated — `pre_check` field added |
| `.ai/planner/` | Unchanged |
| `.ai/orchestrator/` | Updated — handles `pre_check` invocation |
| `.ai/memory/` | Updated — `architecture-decisions.md` gains ADR entries |
| `.ai/context/` | Updated — `ownership.md` added |
| `.ai/policies/` | Unchanged |
| `.ai/templates/` | Updated — `adr-template.md` added |
| `.ai/artifacts/` | Unchanged |
| `.ai/skills/` | Unchanged |
| `.ai/prompts/` | Unchanged |
| `.ai/tools/` | Unchanged |
| `CLAUDE.md` | Unchanged |
| `AGENTS.md` | Unchanged |
| `README.md` | Unchanged |

**Workflow update:** `pre_check` is additive — existing steps still execute identically. The governance-agent runs before the step's main agent; if it returns PASS or ADVISORY only, the workflow continues as before.

---

## 13. New Files Summary

| File | Type | Purpose |
|------|------|---------|
| `.ai/agents/governance-agent.md` | Agent | Tiered governance enforcement |
| `.ai/governance/README.md` | Doc | Governance directory guide |
| `.ai/governance/hard-gates.md` | Policy | HG-001 to HG-005 blocking rules |
| `.ai/governance/advisory-rules.md` | Policy | AR-001 to AR-005 advisory rules |
| `.ai/governance/ai-safety-rules.md` | Policy | AS-001 to AS-005 AI behaviour rules |
| `.ai/governance/dependency-rules.md` | Policy | apps→services→libs enforcement |
| `.ai/governance/large-codebase-rules.md` | Policy | Size limits, split criteria |
| `.ai/governance/refactor-policy.md` | Policy | 20% refactor window policy |
| `.ai/context/ownership.md` | Context | Agent-readable ownership map |
| `docs/architecture/adr/README.md` | Doc | ADR system guide |
| `docs/architecture/adr/ADR-000-template.md` | Template | ADR authoring template |
| `docs/architecture/adr/ADR-001-domain-driven-organization.md` | ADR | First real ADR |
| `docs/architecture/system-diagram.md` | Doc | Living system boundary diagram |
| `docs/health/README.md` | Doc | Health monitoring guide |
| `docs/health/metrics.md` | Doc | Tool-agnostic metrics reference |
| `docs/health/health-report-template.md` | Template | Release health report scaffold |
| `docs/guides/repository-architecture.md` | Guide | Domain-first structure guide |
| `docs/guides/codebase-map.md` | Guide | Navigation entry point |
| `CODEOWNERS` | Config | VCS-enforced ownership |

**Modified files (additive only):**
- `.ai/memory/architecture-decisions.md` — ADR-001 entry added
- `.ai/registry.md` — governance-agent + new governance files registered
- `docs/architecture/adr/` — directory created under existing `docs/architecture/`

---

## 14. Open Questions

None — all design decisions resolved during brainstorming session 2026-03-11.

---

*Generated by the Superpowers brainstorming workflow on 2026-03-11.*
*Extends: docs/specs/2026-03-11-ai-framework-design.md*
