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
