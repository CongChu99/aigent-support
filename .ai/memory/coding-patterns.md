# Coding Patterns

## Pattern: Single-responsibility skill files
Each skill does exactly one thing. Compose skills via workflows rather than
nesting skill logic. If a skill is doing two things, split it.

## Pattern: Agent-per-role
One agent per distinct role. Agents do not share responsibilities.
When in doubt about ownership, the orchestrator decides.

## Pattern: Append-only memory
Memory files grow forward. Never edit or delete past entries.
Mark outdated entries as `[superseded]` rather than removing them.

## Pattern: Spec before code
No implementation step begins without a spec document in `docs/specs/`.
The orchestrator enforces this as a `depends_on` constraint.

---
<!-- Append new patterns below -->
