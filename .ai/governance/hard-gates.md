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
