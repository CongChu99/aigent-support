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
