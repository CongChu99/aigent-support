# Architecture Decisions

## ADR-001: Language-agnostic template structure
- **Date:** 2026-03-11
- **Status:** Accepted
- **Decision:** Keep `.ai/` tool-agnostic with no language-specific tooling in root
- **Rationale:** Template must work equally for Python, TypeScript, Go, and other stacks
- **Consequences:** Developers add their own `src/` tooling and build systems

## ADR-002: Flat file structure inside .ai/
- **Date:** 2026-03-11
- **Status:** Accepted
- **Decision:** No subdirectory nesting inside skill/agent/workflow directories
- **Rationale:** Simplicity over premature organization — template goal is clarity
- **Consequences:** Add subdirectories when a category exceeds ~20 files

## ADR-003: No runtime engine for workflows
- **Date:** 2026-03-11
- **Status:** Accepted
- **Decision:** Claude interprets and executes workflows; no code runs them
- **Rationale:** Keeps the framework tool-agnostic and zero-dependency
- **Consequences:** Workflow branching and parallelism not supported in v1

---
<!-- Append new ADRs below using the format above -->

## ADR-001: Domain-driven module organization — accepted 2026-03-11
All application code organized by business domain (services/inventory/, services/auth/).
Replaces technical layer organization (models/, controllers/, services/ at root).
Enforces HG-002 (cross-domain changes) and AS-003 (one domain per step).
See: docs/architecture/adr/ADR-001-domain-driven-organization.md
