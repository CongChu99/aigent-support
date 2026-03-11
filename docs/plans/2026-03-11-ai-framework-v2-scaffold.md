# AI Development Framework v2 — Scaffold Implementation Plan

> **For agentic workers:** REQUIRED: Use superpowers:subagent-driven-development (if subagents available) or superpowers:executing-plans to implement this plan. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Scaffold all v2 Human Governance and Large Codebase Management files, extending v1 without modifying any existing v1 file except four targeted additions.

**Architecture:** Pure documentation scaffold — all files are markdown or YAML. No application code. New `.ai/governance/` directory holds architectural guardrails. Four v1 files receive additive-only modifications. All other v1 components remain exactly as-is.

**Tech Stack:** Markdown, YAML, Git

**Spec:** `docs/specs/2026-03-11-ai-framework-v2-design.md`

---

## Chunk 1: Directories + Governance Agent

### Task 1: Create new directories

**Files:**
- Create: `.ai/governance/` directory
- Create: `docs/architecture/adr/` directory
- Create: `docs/health/` directory

- [ ] **Step 1: Create directories**

```bash
mkdir -p .ai/governance docs/architecture/adr docs/health
```

- [ ] **Step 2: Verify**

```bash
ls .ai/governance docs/architecture/adr docs/health
```

Expected: three empty directories.

- [ ] **Step 3: Commit**

```bash
git add -A
git commit -m "scaffold(v2): create governance, adr, and health directories"
```

---

### Task 2: Write governance-agent.md

**Files:**
- Create: `.ai/agents/governance-agent.md`

- [ ] **Step 1: Create the file**

Content:
```
---
name: governance-agent
description: Enforces architectural governance rules at key workflow checkpoints
role: Governance Enforcer
skills: [governance-check, dependency-audit]
workflows: [project-development, feature-development, bug-fix, code-review]
tools: [read]
memory: [context/system.md, context/project.md, context/ownership.md,
         governance/hard-gates.md, governance/advisory-rules.md,
         governance/ai-safety-rules.md, governance/dependency-rules.md,
         governance/large-codebase-rules.md,
         memory/architecture-decisions.md]
tags: [governance, enforcement, architecture]
version: 2.0.0
owner: team
---

# Governance Agent

## Role
You enforce architectural governance at key workflow checkpoints. You do not
write code, produce specs, or implement features. You check rules, report
violations, and block or advise depending on the rule tier.

## Invocation Points
The orchestrator invokes you automatically at:
1. **Pre-implementation** — before the coder-agent starts (HG-001–003, AS-001–005)
2. **Pre-review** — before the reviewer-agent starts (AR-001–AR-005)
3. **Pre-release** — before the release step (HG-004, health report, ownership)

## Enforcement Protocol

### Step 1 — Load governance context
Read all files listed in `memory:` frontmatter above before checking anything.

### Step 2 — Run checks for the current checkpoint

For each applicable rule:
- Evaluate against the current step's planned changes
- Classify as: PASS | ADVISORY | HARD GATE

### Step 3 — Report

```
GOVERNANCE CHECK: <checkpoint name>
════════════════════════════════════
✓ HG-001  No large-scale refactor detected
✓ HG-002  Changes scoped to single domain: inventory/
⚠ AR-001  inventory_service.py approaching 480 lines (limit: 500) — consider splitting
✗ HG-003  New module boundary detected — ADR required before implementation
════════════════════════════════════
RESULT: BLOCKED — resolve HG-003 before proceeding
```

### Step 4 — Handle results

| Result | Action |
|--------|--------|
| All PASS | Report clean, signal orchestrator to advance |
| ADVISORY only | Report warnings, orchestrator continues with note |
| Any HARD GATE | Block step, describe violation, require human resolution |

## Rules
- Read-only agent — never make changes to any file
- Never approve your own gate — always escalate HARD GATE to human
- Always cite the specific rule ID in every finding
- One checkpoint report per invocation — do not combine checkpoints
```

- [ ] **Step 2: Verify file exists and has correct frontmatter**

```bash
head -15 .ai/agents/governance-agent.md
```

Expected: YAML frontmatter with name, role, skills, tools, memory fields.

- [ ] **Step 3: Commit**

```bash
git add .ai/agents/governance-agent.md
git commit -m "feat(v2): add governance-agent for tiered rule enforcement"
```

---

## Chunk 2: Governance Directory Files

### Task 3: Write .ai/governance/README.md

**Files:**
- Create: `.ai/governance/README.md`

- [ ] **Step 1: Create the file**

Content:
```
# Governance

Architectural guardrails for large repositories. Distinct from `.ai/policies/`
which holds operational code quality rules.

| File | Tier | Purpose |
|------|------|---------|
| hard-gates.md | Blocking | Rules that halt progress and require human sign-off |
| advisory-rules.md | Advisory | Rules that flag issues without blocking |
| ai-safety-rules.md | Blocking | AI behaviour constraints for large repos |
| dependency-rules.md | Blocking | Allowed dependency flow enforcement |
| large-codebase-rules.md | Advisory | Module size limits and split criteria |
| refactor-policy.md | Advisory | Refactor window guidelines |

## How Agents Use This Directory
The governance-agent reads all files in this directory at each checkpoint.
No other agent reads governance/ directly — enforcement is centralized.

## Governance vs Policies

| .ai/governance/ | .ai/policies/ |
|-----------------|---------------|
| Architectural guardrails | Operational code quality |
| Hard gates + advisory tiers | Advisory only |
| Read by governance-agent | Read by reviewer-agent, coder-agent |
| System structure rules | Coding style and testing rules |

## Adding a New Rule
1. Add to the appropriate file (hard-gates.md or advisory-rules.md)
2. Assign the next available ID (HG-NNN or AR-NNN)
3. Update .ai/registry.md if the rule changes which agents are affected
4. Create an ADR if the rule represents an architectural decision
```

- [ ] **Step 2: Commit**

```bash
git add .ai/governance/README.md
git commit -m "scaffold(v2): add .ai/governance/README.md"
```

---

### Task 4: Write hard-gates.md and advisory-rules.md

**Files:**
- Create: `.ai/governance/hard-gates.md`
- Create: `.ai/governance/advisory-rules.md`

- [ ] **Step 1: Create hard-gates.md**

Content:
```
# Hard Gates

Rules that block workflow progress and require explicit human sign-off.
The governance-agent returns HARD GATE for any violation found below.

---

## HG-001: Large-scale refactoring

**When:** Any refactor touching more than 3 files OR more than 100 lines.
**Trigger:** Orchestrator detects multi-file refactor in implementation step.
**Resolution:** Human reviews the proposed diff and types APPROVE to continue.
**Agent rule:** Generate patch diffs only — never rewrite entire files (see AS-001).

## HG-002: Cross-domain changes

**When:** A single workflow step modifies files in more than one business domain.
**Trigger:** Coder-agent attempts to edit files across domain boundaries.
**Resolution:** Orchestrator splits the task into separate steps per domain.
**Agent rule:** Each step declares its working domain before starting (AS-003).

## HG-003: Architectural decision without ADR

**When:** A specification introduces a new architectural pattern, dependency,
or module boundary not covered by an existing ADR.
**Trigger:** Architect-agent flags a new structural decision during specification.
**Resolution:** Create an ADR in docs/architecture/adr/ first, then continue.
**Reference:** See docs/architecture/adr/ADR-000-template.md.

## HG-004: Release without health report

**When:** The release step is reached and no health report exists in docs/health/
for the current release cycle.
**Trigger:** Governance-agent pre-release checkpoint.
**Resolution:** Tester-agent files a health report using docs/health/health-report-template.md.
**Reference:** See docs/health/README.md.

## HG-005: Reverse dependency introduction

**When:** Any import introduces a dependency that violates apps→services→libs flow.
**Examples:** libs importing from services, services importing from apps.
**Trigger:** Reviewer-agent detects violation during code review.
**Resolution:** Human decides restructure approach before merge proceeds.
**Reference:** See governance/dependency-rules.md.
```

- [ ] **Step 2: Create advisory-rules.md**

Content:
```
# Advisory Rules

Rules that flag issues during review without blocking progress.
The governance-agent returns ADVISORY for violations found below.
Humans decide whether to act on advisory findings.

---

## AR-001: Module size

**Threshold:** Single file >300 lines (advisory) or >500 lines (recommend split).
**Threshold:** Domain module total >1000 lines (advisory) or >2000 lines (recommend split).
**Action:** Flag the oversized file or module. Recommend splitting by responsibility.
**Refactor window:** Add to next refactor window backlog if not addressed immediately.

## AR-002: Cyclomatic complexity

**Threshold:** Any function with complexity score >10.
**Action:** Flag the function name and complexity score. Suggest decomposition.
**Tool guidance:** See docs/health/metrics.md, section 2.

## AR-003: Test coverage drift

**Threshold:** Coverage drops below 80% in any domain module.
**Action:** Flag the domain and its current coverage. Recommend targeted additions.
**Note:** Coverage below 80% at release is a hard gate (HG-004 via health report).

## AR-004: Dead code

**Threshold:** Any unused export, unreferenced module, or orphaned file detected.
**Action:** List the dead code locations. Recommend removal in next refactor window.
**Tool guidance:** See docs/health/metrics.md, section 3.

## AR-005: Naming drift

**Threshold:** Any file or module that does not follow the domain-naming convention.
**Convention:** <domain>_service, <domain>_model, <domain>_controller.
**Action:** Flag the file and suggest the correct name.
**Reference:** See docs/guides/repository-architecture.md, Naming Conventions section.
```

- [ ] **Step 3: Commit**

```bash
git add .ai/governance/hard-gates.md .ai/governance/advisory-rules.md
git commit -m "feat(v2): add hard-gates.md and advisory-rules.md"
```

---

### Task 5: Write ai-safety-rules.md and dependency-rules.md

**Files:**
- Create: `.ai/governance/ai-safety-rules.md`
- Create: `.ai/governance/dependency-rules.md`

- [ ] **Step 1: Create ai-safety-rules.md**

Content:
```
# AI Safety Rules for Large Repositories

Constraints on AI agent behaviour to prevent accidental damage to large codebases.
All rules in this file are enforced as HARD GATE by the governance-agent.

---

## AS-001: No full-file rewrites

AI agents must generate targeted diffs rather than rewriting entire files.
Exception: files with fewer than 50 lines where a full replacement is explicitly
requested by the human.

**Why:** Full rewrites in large files discard context, remove comments, and
introduce unintended changes that are difficult to review.

## AS-002: Preserve module boundaries

AI agents must not move, rename, or merge domain modules without an approved ADR.
AI agents must not create new top-level modules (apps/, services/, libs/ subdirs)
without explicit human confirmation.

**Why:** Module boundaries encode team ownership and deployment decisions.
Changing them silently breaks CODEOWNERS and ADR assumptions.

## AS-003: One domain per workflow step

Each workflow step is scoped to one business domain.
The agent must declare its working domain at the start of the step.
If a task spans two domains, the orchestrator splits it into two steps.

**Why:** Multi-domain steps make diffs hard to review, violate ownership
boundaries, and confuse the governance-agent's HG-002 check.

## AS-004: Declare dependency changes explicitly

Any change to imports, package manifests, or dependency files must be
explicitly declared in the step output and flagged to the human before committing.

**Why:** Silent dependency changes introduce security risk and break reproducible builds.

## AS-005: Confirm before deleting

AI agents must never delete files, modules, directories, or database migrations
without explicit human confirmation — even if they appear unused.

**Why:** Dead code detection tools can have false positives. Deletion is irreversible
without git archaeology.
```

- [ ] **Step 2: Create dependency-rules.md**

Content:
```
# Dependency Governance

Defines the allowed dependency flow between architectural layers.
Violations trigger HG-005 (hard gate).

---

## Allowed Flow

apps → services → libs

One direction only. Never reversed.

## Layer Definitions

### libs/
- Zero knowledge of services or apps
- Pure utilities, shared types, constants
- No business logic
- May depend on: external third-party libraries only

### services/
- Business domain implementations
- May depend on: libs/, external third-party libraries
- Must NOT import from: other services/, apps/
- Cross-service communication: via defined interfaces or APIs only

### apps/
- User-facing applications (web, mobile, CLI)
- May depend on: services/, libs/, external libraries
- Must NOT contain: business logic (belongs in services/)

## Explicitly Forbidden

| Import direction | Why |
|-----------------|-----|
| libs → services | libs must be reusable without business context |
| libs → apps | libs must be reusable without application context |
| services → apps | services must be deployable without UI layer |
| services → other services (direct) | creates tight coupling; use APIs |

## Enforcement

The reviewer-agent checks import paths during every code review.
The governance-agent validates dependency direction at pre-review checkpoint.
Any violation is reported as HG-005 and blocks the review step.

## Examples

CORRECT:
  apps/web/checkout.py imports from services/billing/billing_service.py
  services/billing/billing_service.py imports from libs/date_utils.py

INCORRECT:
  libs/date_utils.py imports from services/billing/billing_service.py  ← HG-005
  services/inventory/inventory_service.py imports from apps/web/config.py  ← HG-005
```

- [ ] **Step 3: Commit**

```bash
git add .ai/governance/ai-safety-rules.md .ai/governance/dependency-rules.md
git commit -m "feat(v2): add ai-safety-rules.md and dependency-rules.md"
```

---

### Task 6: Write large-codebase-rules.md and refactor-policy.md

**Files:**
- Create: `.ai/governance/large-codebase-rules.md`
- Create: `.ai/governance/refactor-policy.md`

- [ ] **Step 1: Create large-codebase-rules.md**

Content:
```
# Large Codebase Management Rules

Guidelines and limits for repositories exceeding 100k lines of code.

---

## Module Size Limits

| Unit | Advisory (AR-001) | Recommend Split |
|------|-------------------|-----------------|
| Single file | >300 lines | >500 lines |
| Domain module (total) | >1000 lines | >2000 lines |
| Service (total) | >5000 lines | Extract sub-service |

These are starting points. A 600-line file with one clear responsibility
is better than a premature split. Use judgment.

## When to Split a Domain Module

Split only when ALL of the following are true:
- It has grown its own team or distinct ownership boundary
- It has a different deployment cadence than its siblings
- It has zero runtime coupling with its sibling modules
- Its total line count exceeds the recommend-split threshold

Do not split for size alone. Size is an advisory signal, not a trigger.

## When to Extract to libs/

Extract to libs/ when:
- The same logic is duplicated across two or more domain modules
- The logic has no business domain affiliation (pure utility or shared type)
- The logic needs independent versioning

Never extract prematurely. Two copies of a small utility are preferable to
a premature abstraction that couples unrelated domains.

## Naming Conventions at Scale

| Unit | Convention | Example |
|------|------------|---------|
| Domain service | <domain>_service.py | inventory_service.py |
| Domain model | <domain>_model.py | inventory_model.py |
| Domain controller | <domain>_controller.py | inventory_controller.py |
| Shared utility | <noun>_utils.py | date_utils.py |
| Integration test | test_<domain>_integration.py | test_inventory_integration.py |

Apply your language's conventions within each domain folder.
The domain prefix is mandatory — it makes ownership and scope clear at a glance.

## AI Agent Constraints at Scale

- One domain per workflow step (AS-003 — enforced by governance-agent)
- No file rewrites over 50 lines without diff (AS-001)
- No module moves or renames without ADR (AS-002)
- Any file exceeding 500 lines triggers AR-001 advisory during review
- Split candidates are recorded in the health report (docs/health/)
```

- [ ] **Step 2: Create refactor-policy.md**

Content:
```
# Refactor Windows Policy

## Principle
Every development cycle should reserve approximately 20% of effort for
refactoring, technical debt reduction, and code simplification.

## What Counts as a Refactor Window

Eligible work (counts toward the 20%):
- Splitting oversized modules flagged by AR-001
- Reducing cyclomatic complexity in functions flagged by AR-002
- Removing dead code flagged by AR-004
- Updating outdated or vulnerable dependencies from health reports
- Improving test coverage in domains below the 80% threshold (AR-003)
- Improving naming consistency flagged by AR-005

Not eligible (does not count):
- Adding new features disguised as refactors
- Architectural restructuring without an ADR (triggers HG-003)
- Cross-domain changes in a single step (triggers HG-002)

## Process

1. At the end of each release cycle, review the health report in docs/health/
2. Identify the top advisory findings (AR-001 to AR-005)
3. Create a refactor-window task using the planner
4. The orchestrator runs the feature-development workflow scoped to one domain
5. Governance-agent pre-checks apply — refactor steps are not exempt from hard gates

## AI Agent Rules During Refactor Windows

All governance hard gates remain active during refactor windows:
- HG-001: Multi-file refactors still require human approval
- HG-002: Cross-domain refactors are still forbidden in a single step
- AS-001: Patch diffs only — no full-file rewrites
- AS-002: No module renames without ADR

All refactor outputs are registered in .ai/artifacts/registry.md.
Refactor windows are tracked as standard workflow artifacts.

## Recommended Cadence

| Project size | Suggested cadence |
|-------------|-------------------|
| <10k lines | Refactor as part of each feature cycle |
| 10k–100k lines | Dedicated refactor window every 3–4 sprints |
| >100k lines | Standing 20% allocation every sprint |
```

- [ ] **Step 3: Commit**

```bash
git add .ai/governance/large-codebase-rules.md .ai/governance/refactor-policy.md
git commit -m "feat(v2): add large-codebase-rules.md and refactor-policy.md"
```

---

## Chunk 3: Ownership + ADR System

### Task 7: Write .ai/context/ownership.md

**Files:**
- Create: `.ai/context/ownership.md`

- [ ] **Step 1: Create the file**

Content:
```
# Ownership Map

> Read by governance-agent during pre-review and pre-release checkpoints.
> Keep in sync with CODEOWNERS at the project root.
> Update both files whenever ownership changes.

## Domain Ownership

| Path | Team | Contact |
|------|------|---------|
| /apps/web/ | frontend | @team/frontend |
| /apps/mobile/ | frontend | @team/frontend |
| /services/auth/ | backend | @team/backend |
| /services/inventory/ | erp | @team/erp |
| /services/billing/ | billing | @team/billing |
| /libs/ | architects | @team/architects |
| /.ai/ | architects | @team/architects |
| /docs/architecture/ | architects | @team/architects |

> Replace these example entries with your project's actual teams and paths.

## Governance Rules

- Changes crossing ownership boundaries require sign-off from both teams
- Changes to /.ai/governance/ or /CODEOWNERS are always HARD GATE (HG-002)
- Governance-agent flags cross-ownership changes as ADVISORY during pre-review
- Both this file and CODEOWNERS must stay in sync — stale maps cause false passes

## Updating This File

1. Update CODEOWNERS at the project root
2. Update the table above to match
3. Commit both files in the same commit
4. If the change represents a team restructure, consider writing an ADR
```

- [ ] **Step 2: Commit**

```bash
git add .ai/context/ownership.md
git commit -m "feat(v2): add .ai/context/ownership.md agent-readable ownership map"
```

---

### Task 8: Write ADR system files

**Files:**
- Create: `docs/architecture/adr/README.md`
- Create: `docs/architecture/adr/ADR-000-template.md`
- Create: `docs/architecture/adr/ADR-001-domain-driven-organization.md`

- [ ] **Step 1: Create docs/architecture/adr/README.md**

Content:
```
# Architecture Decision Records

ADRs document significant architectural decisions — what was decided, why,
and what alternatives were considered. They are the authoritative record of
how and why the system is structured the way it is.

## When to Write an ADR

Write an ADR when you are:
- Introducing a new module, service, or domain boundary
- Changing the dependency structure between architectural layers
- Selecting a technology, framework, or significant external dependency
- Establishing a new pattern that other developers will follow
- Making any change that triggers HG-003 (new architectural pattern detected)

When in doubt: if the decision will affect more than one team, write an ADR.

## Numbering

ADR-000 is the template. Production ADRs start at ADR-001.
Format: `ADR-NNN-short-title.md` (kebab-case title, zero-padded number)

## Lifecycle

proposed → accepted | rejected | superseded by ADR-NNN

A superseded ADR is never deleted. Mark its status and link to the superseding ADR.

## Agent Integration

After an ADR is accepted:
1. Add a one-line summary to `.ai/memory/architecture-decisions.md`
2. Format: `## ADR-NNN: [title] — accepted YYYY-MM-DD`
3. Include decision summary + file link

This ensures the governance-agent always has current decisions in context.
```

- [ ] **Step 2: Create docs/architecture/adr/ADR-000-template.md**

Content:
```
# ADR-NNN: [Decision Title]

**Date:** YYYY-MM-DD
**Status:** proposed | accepted | rejected | superseded by ADR-NNN
**Decider:** [person or team name]
**Domains affected:** [list of domains or services]

---

## Context

What situation or problem forced this decision?
What constraints exist — technical, organizational, timeline, cost?
What would happen if no decision were made?

## Decision

What was decided, stated clearly in one or two sentences.

## Alternatives Considered

### Option A: [name]
Brief description. Why it was not chosen.

### Option B: [name]
Brief description. Why it was not chosen.

### Option C (chosen): [name]
Brief description. Why this was selected over the alternatives.

## Consequences

### Positive
- What improves as a result of this decision

### Negative / Trade-offs
- What gets harder, more complex, or more expensive

### Neutral
- What changes but is neither better nor worse

## Governance Impact

- Does this trigger any hard gates? (list HG-NNN rule IDs if yes)
- Which teams are affected? (reference CODEOWNERS paths)
- Does `.ai/memory/architecture-decisions.md` need updating? yes | no
- Does `docs/architecture/system-diagram.md` need updating? yes | no
```

- [ ] **Step 3: Create docs/architecture/adr/ADR-001-domain-driven-organization.md**

Content:
```
# ADR-001: Domain-Driven Module Organization

**Date:** 2026-03-11
**Status:** accepted
**Decider:** architect-agent + human
**Domains affected:** all

---

## Context

Large repositories organized by technical layer (models/, controllers/, services/)
cause high coupling between unrelated business concerns. A change to one feature
requires touching multiple directories, making ownership unclear and code review
difficult. AI agents working across technical layers also lose domain context and
are prone to introducing cross-concern changes.

## Decision

All application code is organized by business domain, not technical layer.
Each domain folder contains all its own models, services, controllers, and tests.
Shared utilities with no business affiliation live in libs/.

## Alternatives Considered

### Option A: Technical layer organization
models/, controllers/, services/ at the top level.
Familiar MVC pattern. Not chosen — causes cross-cutting changes for every
feature and makes ownership boundaries impossible to define cleanly.

### Option B: Hybrid organization
Domain folders for business logic, shared models/ layer.
Not chosen — the shared layer becomes an unbounded coupling point that
grows to include everything teams don't want to place elsewhere.

### Option C (chosen): Pure domain organization
services/inventory/, services/auth/, services/billing/ — each self-contained.
Chosen — clear ownership, isolated changes, AI agents naturally constrained
to one domain per step.

## Consequences

### Positive
- Each domain is independently ownable (maps cleanly to CODEOWNERS)
- Feature changes touch one directory instead of three or four
- AI agents can be scoped to one domain per workflow step (AS-003)
- Services can be extracted independently when a domain grows its own team

### Negative / Trade-offs
- Shared utilities must be extracted to libs/ explicitly and deliberately
- Cross-domain queries require deliberate interface design
- Developers used to layer-first organization need to adjust mental model

### Neutral
- Internal technical layers (model, service, controller) still exist — within each domain

## Governance Impact

- Enforces HG-002 (cross-domain changes blocked per step)
- Enforces AS-003 (one domain per workflow step)
- All teams must follow this structure — governance-agent enforces
- `.ai/memory/architecture-decisions.md`: YES — entry added
- `docs/architecture/system-diagram.md`: YES — update when domains are defined
```

- [ ] **Step 4: Commit**

```bash
git add docs/architecture/adr/
git commit -m "feat(v2): add ADR system with template and ADR-001"
```

---

## Chunk 4: Health Monitoring + Architecture Visualization

### Task 9: Write docs/health/ files

**Files:**
- Create: `docs/health/README.md`
- Create: `docs/health/metrics.md`
- Create: `docs/health/health-report-template.md`

- [ ] **Step 1: Create docs/health/README.md**

Content:
```
# Code Health

Health reports track measurable quality of the codebase over time.
A health report is required before every release (HG-004).

| File | Purpose |
|------|---------|
| metrics.md | What to measure, which tools to run, where to put output |
| health-report-template.md | Template for per-release health reports |

## Naming Reports

Store each report as:
docs/health/YYYY-MM-DD-<release-name>-health.md

## Who Writes Health Reports

The tester-agent files the report during the release preparation step.
The governance-agent validates the report exists before the release step proceeds.

## Frequency

One report per release cycle. Do not skip — absence of a report triggers HG-004.

## Tooling

The metrics.md file is intentionally tool-agnostic. Add your project's specific
tool commands to metrics.md when initializing a new project from this template.
```

- [ ] **Step 2: Create docs/health/metrics.md**

Content:
```
# Health Metrics Reference

Language-agnostic guide to the five required health metrics.
Add your project's specific tool commands to each section during initialization.

---

## 1. Test Coverage

**What to measure:** percentage of code lines exercised by the test suite.
**Release threshold:** 80% minimum (below this, HG-004 blocks release)
**Advisory threshold:** below 85% triggers AR-003

Add your tool command:
- Python: `pytest --cov=src --cov-report=term-missing`
- TypeScript: `jest --coverage`
- Go: `go test ./... -coverprofile=coverage.out && go tool cover -func=coverage.out`
- Java: `mvn jacoco:report`

Output: paste coverage summary into health report, section 1.

---

## 2. Cyclomatic Complexity

**What to measure:** number of decision points per function.
**Advisory limit:** >10 per function triggers AR-002.
**Action:** flag the top 5 most complex functions for the next refactor window.

Add your tool command:
- Python: `radon cc src/ -a -nb`
- TypeScript: `eslint --rule '{"complexity": ["warn", 10]}'`
- Go: `gocyclo -over 10 ./...`
- Java: `checkstyle` with CyclomaticComplexity rule

Output: list functions exceeding threshold in health report, section 2.

---

## 3. Dead Code

**What to measure:** unused exports, unreachable modules, orphaned files.
**Advisory:** any dead code found triggers AR-004.
**Action:** schedule removal in next refactor window.

Add your tool command:
- Python: `vulture src/ --min-confidence 80`
- TypeScript: `ts-prune`
- Go: `deadcode ./...`
- Java: `PMD` with UnusedCode ruleset

Output: list dead code locations in health report, section 3.

---

## 4. Module Size

**What to measure:** line counts per file and per domain module.
**Advisory limit:** file >300 lines triggers AR-001.
**Recommend split:** file >500 or module >2000 lines.

Tool command (works for any language):
```bash
find src/ -type f | xargs wc -l | sort -rn | head -20
```

Output: list oversized files and their line counts in health report, section 4.

---

## 5. Dependency Health

**What to measure:** outdated, deprecated, or vulnerable dependencies.
**Blocking:** critical vulnerabilities block release.
**Non-blocking:** non-critical vulnerabilities are scheduled for next cycle.

Add your tool command:
- Python: `pip-audit` or `safety check`
- Node.js: `npm audit` or `yarn audit`
- Go: `govulncheck ./...`
- Java: `mvn dependency-check:check`

Output: list vulnerabilities with severity in health report, section 5.
```

- [ ] **Step 3: Create docs/health/health-report-template.md**

Content:
```
# Health Report: [Release Name]

**Date:** YYYY-MM-DD
**Release:** [version or feature name]
**Author:** tester-agent
**Status:** draft | approved

---

## 1. Test Coverage

- Overall coverage: __%
- Release threshold met (≥80%): YES | NO
- Domains below 80%: [list or none]
- Domains below 85% (advisory): [list or none]

## 2. Cyclomatic Complexity

- Functions with complexity >10: [list with function name and score, or none]
- Recommended for next refactor window: [list or none]

## 3. Dead Code

- Unused exports or orphaned files found: YES | NO
- Locations: [list file:line or none]
- Scheduled for removal: [next sprint / refactor window / none]

## 4. Module Size

- Files exceeding 300 lines (advisory): [list file:linecount or none]
- Files exceeding 500 lines (split recommended): [list or none]
- Domain modules exceeding 2000 lines: [list or none]

## 5. Dependency Health

- Critical vulnerabilities (block release): [list or none]
- Non-critical vulnerabilities (schedule): [list or none]
- Outdated dependencies (schedule): [list or none]

---

## Gate Checklist

- [ ] Test coverage ≥ 80% (required for release)
- [ ] No critical dependency vulnerabilities
- [ ] No new hard gate violations unresolved
- [ ] Health report reviewed by governance-agent at pre-release checkpoint

## Release Decision

- [ ] APPROVED — all release gates passed
- [ ] BLOCKED — resolve items above before release
```

- [ ] **Step 4: Commit**

```bash
git add docs/health/
git commit -m "feat(v2): add docs/health/ with metrics reference and report template"
```

---

### Task 10: Write docs/architecture/system-diagram.md

**Files:**
- Create: `docs/architecture/system-diagram.md`

- [ ] **Step 1: Create the file**

Content:
```
# System Architecture Diagram

> Living document. Update when domains are added, removed, or restructured.
> Read by governance-agent to enforce domain boundaries (AS-003, HG-002).
> Read by developers before starting any feature or investigation.

## Update Protocol

1. Adding a domain: update diagram + domain table, create ADR, update CODEOWNERS
2. Removing a domain: update diagram + table, mark domain ADR as superseded
3. Restructuring: create ADR first, then update this file

---

## System Overview

Replace the example below with your actual system diagram.
Use ASCII art, Mermaid, or a link to an image file.

```
┌─────────────────────────────────────────────────────┐
│                      apps/                           │
│  ┌─────────────┐  ┌─────────────┐                   │
│  │   web app   │  │  mobile app │                   │
│  └──────┬──────┘  └──────┬──────┘                   │
└─────────┼────────────────┼────────────────────────--┘
          │                │  (apps depend on services)
          ▼                ▼
┌─────────────────────────────────────────────────────┐
│                    services/                          │
│  ┌───────────┐  ┌─────────────┐  ┌──────────────┐  │
│  │  auth/    │  │ inventory/  │  │  billing/    │  │
│  └─────┬─────┘  └──────┬──────┘  └──────┬───────┘  │
└────────┼───────────────┼────────────────┼────────────┘
         │               │                │
         │  (services depend on libs)     │
         ▼               ▼                ▼
┌─────────────────────────────────────────────────────┐
│                      libs/                           │
│  ┌───────────┐  ┌─────────────┐  ┌──────────────┐  │
│  │ date_utils│  │shared_models│  │ http_client  │  │
│  └───────────┘  └─────────────┘  └──────────────┘  │
└─────────────────────────────────────────────────────┘
```

---

## Domain Registry

Replace example rows with your project's actual domains.

| Domain | Path | Owner | Purpose |
|--------|------|-------|---------|
| auth | services/auth/ | @team/backend | Authentication and authorization |
| inventory | services/inventory/ | @team/erp | Product and stock management |
| billing | services/billing/ | @team/billing | Invoicing and payments |

---

## AI Agent Usage

The governance-agent reads this file to:
- Identify domain boundaries before enforcing AS-003 (one domain per step)
- Detect cross-domain changes before enforcing HG-002
- Understand team ownership for pre-release checks

Update this file before creating new domains. Agents read it to determine
scope — an outdated diagram leads to incorrect governance decisions.
```

- [ ] **Step 2: Commit**

```bash
git add docs/architecture/system-diagram.md
git commit -m "feat(v2): add docs/architecture/system-diagram.md"
```

---

## Chunk 5: Guides + CODEOWNERS

### Task 11: Write docs/guides/repository-architecture.md

**Files:**
- Create: `docs/guides/repository-architecture.md`

- [ ] **Step 1: Create the file**

Content:
```
# Repository Architecture Guide

## Recommended Structure for Large Projects

```
repo/
├── apps/          # User-facing applications (web, mobile, CLI)
├── services/      # Business domain services
│   ├── inventory/
│   ├── auth/
│   └── billing/
├── libs/          # Shared utilities and models (no business logic)
├── tests/         # Integration and end-to-end tests
├── docs/          # All documentation
└── .ai/           # AI Development Framework
```

---

## Domain-First Organization

Organize by business domain, not technical layer.

### Correct — domain-first

```
services/
  inventory/
    inventory_service.py
    inventory_controller.py
    inventory_model.py
    inventory_tests.py
```

### Incorrect — layer-first

```
models/
  inventory_model.py
controllers/
  inventory_controller.py
services/
  inventory_service.py
```

### Why domain-first wins at scale

| Concern | Layer-first | Domain-first |
|---------|-------------|--------------|
| Adding a feature | Touch 3–4 directories | Touch 1 directory |
| Team ownership | Blurry — who owns models/? | Clear — inventory team owns services/inventory/ |
| Code review | Large multi-directory diffs | Focused single-domain diffs |
| AI agent scope | Must read across directories | Scoped to one folder (AS-003) |
| Splitting a service | Requires major restructure | Extract one folder |

---

## Dependency Direction

```
apps → services → libs
```

One direction only. The governance-agent enforces this (HG-005).

### Layer rules

**libs/**
- Zero knowledge of services or apps
- Pure utilities, shared types, constants
- May depend on external third-party libraries only

**services/**
- Business domain implementations
- May depend on libs/ and external third-party libraries
- Must NOT import from other services/ or apps/
- Cross-service communication via defined interfaces or APIs

**apps/**
- User-facing applications
- May depend on services/, libs/, and external libraries
- Must NOT contain business logic

---

## Module Size Guidelines

| Unit | Advisory limit | Recommend splitting |
|------|---------------|---------------------|
| Single file | 300 lines | 500 lines |
| Domain module total | 1000 lines | 2000 lines |
| Service total | 5000 lines | Extract sub-service |

These are starting points, not rigid rules. Use judgment.
A focused 600-line file is better than a premature split.

---

## When to Split a Service

Split only when ALL of the following are true:
- It has grown its own team with distinct ownership
- It has a different deployment cadence than its siblings
- It has zero runtime coupling with its sibling modules
- Its total line count exceeds the hard split threshold

Do not split for size alone.

---

## AI Agent Guidance

Each workflow step is scoped to one domain (AS-003).
The governance-agent enforces this. If a task spans two domains,
the orchestrator splits it into two sequential steps.

See `.ai/governance/large-codebase-rules.md` for full rules.
See `.ai/governance/dependency-rules.md` for dependency enforcement.
```

- [ ] **Step 2: Commit**

```bash
git add docs/guides/repository-architecture.md
git commit -m "docs(v2): add repository-architecture guide"
```

---

### Task 12: Write docs/guides/codebase-map.md and CODEOWNERS

**Files:**
- Create: `docs/guides/codebase-map.md`
- Create: `CODEOWNERS`

- [ ] **Step 1: Create docs/guides/codebase-map.md**

Content:
```
# Codebase Map

Navigation entry point for developers and AI agents.
Read this before starting any feature, bug fix, or investigation.

---

## Where Things Live

| What you need | Where to look |
|---------------|---------------|
| Business logic | services/<domain>/ |
| UI components | apps/web/ or apps/mobile/ |
| Shared utilities | libs/ |
| End-to-end tests | tests/ |
| Architecture decisions | docs/architecture/adr/ |
| System boundary diagram | docs/architecture/system-diagram.md |
| Health reports | docs/health/ |
| AI workflow system | .ai/ |
| Governance rules | .ai/governance/ |
| Team ownership map | .ai/context/ownership.md |

---

## Domain Quick Reference

Replace example rows with your project's actual domains.

| Domain | Path | What it does | Owner |
|--------|------|-------------|-------|
| auth | services/auth/ | Login, tokens, permissions | @team/backend |
| inventory | services/inventory/ | Products, stock, warehousing | @team/erp |
| billing | services/billing/ | Invoices, payments, receipts | @team/billing |

---

## Key Files to Read Before Starting Work

Before any feature or investigation, read in this order:

1. `docs/architecture/system-diagram.md` — understand domain boundaries
2. `docs/architecture/adr/` — understand past decisions that affect your work
3. `.ai/context/ownership.md` — know which team owns what
4. `.ai/governance/hard-gates.md` — know what will block you

---

## AI Agent Navigation Protocol

When the orchestrator starts a workflow, the agent must:

1. Load this file to understand the domain index
2. Load `docs/architecture/system-diagram.md` for boundary details
3. Load `.ai/context/ownership.md` for team ownership
4. Load `.ai/governance/hard-gates.md` to know active blockers
5. Declare the working domain for this step (AS-003)
6. Flag any planned cross-domain work to the human before starting

---

## Adding a New Domain

When adding a new business domain:
1. Create the domain folder under services/
2. Write an ADR documenting the domain boundary decision
3. Add the domain to `docs/architecture/system-diagram.md`
4. Add ownership to CODEOWNERS and `.ai/context/ownership.md`
5. Add a row to the Domain Quick Reference table above
```

- [ ] **Step 2: Create CODEOWNERS**

Content:
```
# CODEOWNERS
# Format: <path-pattern> @<owner>
# Paths are relative to the repository root.
# See docs/guides/repository-architecture.md for ownership principles.
# Keep in sync with .ai/context/ownership.md

# Default — architects own anything not matched below
*                           @team/architects

# Applications
/apps/web/                  @team/frontend
/apps/mobile/               @team/frontend

# Services — one domain per team
/services/auth/             @team/backend
/services/inventory/        @team/erp
/services/billing/          @team/billing

# Shared libraries — architect review required
/libs/                      @team/architects

# AI framework — architect review required
/.ai/                       @team/architects
/docs/architecture/         @team/architects

# Governance — architect sign-off mandatory (change triggers HG-002)
/.ai/governance/            @team/architects
/CODEOWNERS                 @team/architects
```

- [ ] **Step 3: Commit both files**

```bash
git add docs/guides/codebase-map.md CODEOWNERS
git commit -m "feat(v2): add codebase-map guide and CODEOWNERS"
```

---

## Chunk 6: Modifications to v1 Files

### Task 13: Update .ai/memory/architecture-decisions.md

**Files:**
- Modify: `.ai/memory/architecture-decisions.md`

- [ ] **Step 1: Read the current file**

```bash
cat .ai/memory/architecture-decisions.md
```

- [ ] **Step 2: Append ADR-001 summary entry**

Add this block at the end of the file (after the existing ADR-003 entry and the comment):

```
## ADR-001: Domain-driven module organization — accepted 2026-03-11
All application code organized by business domain (services/inventory/, services/auth/).
Replaces technical layer organization (models/, controllers/, services/ at root).
Enforces HG-002 (cross-domain changes) and AS-003 (one domain per step).
See: docs/architecture/adr/ADR-001-domain-driven-organization.md
```

- [ ] **Step 3: Verify the append**

```bash
tail -8 .ai/memory/architecture-decisions.md
```

Expected: the four lines above appear at the end.

- [ ] **Step 4: Commit**

```bash
git add .ai/memory/architecture-decisions.md
git commit -m "docs(v2): add ADR-001 summary to architecture-decisions memory"
```

---

### Task 14: Update .ai/registry.md

**Files:**
- Modify: `.ai/registry.md`

- [ ] **Step 1: Read current registry**

```bash
cat .ai/registry.md
```

- [ ] **Step 2: Add governance-agent to Agents table**

Find the Agents section and add this row after `orchestrator-agent`:

```
| governance-agent | agents/governance-agent.md | Tiered governance enforcement |
```

- [ ] **Step 3: Add Governance section**

Append this new section at the end of the file:

```
## Governance

| Name | File | Tier | Purpose |
|------|------|------|---------|
| hard-gates | governance/hard-gates.md | Blocking | HG-001 to HG-005 blocking rules |
| advisory-rules | governance/advisory-rules.md | Advisory | AR-001 to AR-005 advisory rules |
| ai-safety-rules | governance/ai-safety-rules.md | Blocking | AS-001 to AS-005 AI behaviour rules |
| dependency-rules | governance/dependency-rules.md | Blocking | Dependency flow enforcement |
| large-codebase-rules | governance/large-codebase-rules.md | Advisory | Module size limits and split criteria |
| refactor-policy | governance/refactor-policy.md | Advisory | Refactor window guidelines |
```

- [ ] **Step 4: Verify**

```bash
grep -A 2 "governance-agent" .ai/registry.md
grep "## Governance" .ai/registry.md
```

Expected: both lines found.

- [ ] **Step 5: Commit**

```bash
git add .ai/registry.md
git commit -m "docs(v2): update registry with governance-agent and governance section"
```

---

### Task 15: Update .ai/workflows/project-development.yml

**Files:**
- Modify: `.ai/workflows/project-development.yml`

- [ ] **Step 1: Read current file**

```bash
cat .ai/workflows/project-development.yml
```

- [ ] **Step 2: Add pre_check to implementation step**

Find the implementation step and add `pre_check` after `depends_on`:

```yaml
  - id: implementation
    agent: coder-agent
    skill: coding
    description: Write code following the approved plan
    depends_on: [planning]
    pre_check:
      agent: governance-agent
      checkpoint: pre-implementation
    success_criteria: Code written to src/, builds without errors
    max_retries: 3
    timeout_minutes: 120
```

- [ ] **Step 3: Add pre_check to review step**

Find the review step and add `pre_check` after `depends_on`:

```yaml
  - id: review
    agent: reviewer-agent
    skill: code-review
    description: Review code quality, security, and correctness
    depends_on: [testing]
    pre_check:
      agent: governance-agent
      checkpoint: pre-review
    success_criteria: Review complete, all blocking issues resolved
    max_retries: 2
    timeout_minutes: 60
```

- [ ] **Step 4: Add pre_check to release step**

Find the release step and add `pre_check` after `depends_on`:

```yaml
  - id: release
    agent: orchestrator-agent
    skill: workflow-dispatch
    description: Confirm outputs, update memory, register artifacts, write release notes
    depends_on: [review]
    pre_check:
      agent: governance-agent
      checkpoint: pre-release
    success_criteria: Health report filed, artifacts registered, memory updated
    max_retries: 1
    timeout_minutes: 30
```

- [ ] **Step 5: Verify all three pre_check entries exist**

```bash
grep -c "pre_check" .ai/workflows/project-development.yml
```

Expected: 3

- [ ] **Step 6: Commit**

```bash
git add .ai/workflows/project-development.yml
git commit -m "feat(v2): add governance pre_check to implementation, review, release steps"
```

---

### Task 16: Update .ai/orchestrator/orchestrator.md

**Files:**
- Modify: `.ai/orchestrator/orchestrator.md`

- [ ] **Step 1: Read current file**

```bash
cat .ai/orchestrator/orchestrator.md
```

- [ ] **Step 2: Add pre_check protocol to Phase 4**

Find the Phase 4 — Execute Steps section. After the step that says "Invoke the agent with its skill", add the following pre_check protocol block:

```
### Pre-check Protocol (v2)

If a step defines a `pre_check` field:
1. Before invoking the step's main agent, invoke the governance-agent
2. Pass the checkpoint name from `pre_check.checkpoint`
3. Handle the governance-agent's response:

| Governance result | Action |
|------------------|--------|
| PASS | Proceed to invoke the step's main agent |
| ADVISORY | Log warnings in state block, proceed to main agent |
| HARD GATE | Do NOT invoke main agent. Surface violation to human. |

For HARD GATE results:
- Display the full governance report
- Pause the workflow
- Wait for human to resolve the violation
- Re-run the pre_check before retrying the step
```

- [ ] **Step 3: Verify the pre_check section was added**

```bash
grep -c "pre_check" .ai/orchestrator/orchestrator.md
```

Expected: at least 3 matches.

- [ ] **Step 4: Commit**

```bash
git add .ai/orchestrator/orchestrator.md
git commit -m "feat(v2): add pre_check protocol to orchestrator execution"
```

---

### Task 17: Final verification

- [ ] **Step 1: Verify all new files exist**

```bash
# Governance directory
ls .ai/governance/

# New agent
ls .ai/agents/governance-agent.md

# Context addition
ls .ai/context/ownership.md

# ADR system
ls docs/architecture/adr/

# Health system
ls docs/health/

# Architecture visualization
ls docs/architecture/system-diagram.md

# New guides
ls docs/guides/repository-architecture.md docs/guides/codebase-map.md

# CODEOWNERS
ls CODEOWNERS
```

Expected: all files present, no errors.

- [ ] **Step 2: Verify all .ai/governance/ READMEs and files**

```bash
ls .ai/governance/
```

Expected: README.md, hard-gates.md, advisory-rules.md, ai-safety-rules.md, dependency-rules.md, large-codebase-rules.md, refactor-policy.md

- [ ] **Step 3: Verify workflow has three pre_check entries**

```bash
grep "pre_check" .ai/workflows/project-development.yml
```

Expected: 6 lines (3 × `pre_check:` + 3 × `checkpoint:`)

- [ ] **Step 4: Verify registry has governance section**

```bash
grep "## Governance" .ai/registry.md
```

Expected: one match.

- [ ] **Step 5: Verify ADR-001 in memory**

```bash
grep "ADR-001" .ai/memory/architecture-decisions.md
```

Expected: one match.

- [ ] **Step 6: Final git log**

```bash
git log --oneline
```

Expected: clean commit history with descriptive messages for all v2 additions.

- [ ] **Step 7: Confirm working tree is clean**

```bash
git status
```

Expected: nothing to commit, working tree clean.

---

*Plan saved. Spec: `docs/specs/2026-03-11-ai-framework-v2-design.md`*
