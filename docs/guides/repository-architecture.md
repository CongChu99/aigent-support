# Repository Architecture Guide

## Recommended Structure for Large Projects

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

---

## Domain-First Organization

Organize by business domain, not technical layer.

### Correct — domain-first

services/
  inventory/
    inventory_service.py
    inventory_controller.py
    inventory_model.py
    inventory_tests.py

### Incorrect — layer-first

models/
  inventory_model.py
controllers/
  inventory_controller.py
services/
  inventory_service.py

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

apps → services → libs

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
