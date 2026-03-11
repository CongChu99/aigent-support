# Artifact Registry

> Append-only. Updated by the orchestrator after each workflow step.
> Never delete rows. Mark outdated entries as `superseded`.

## Active Artifacts

| Date | Type | Workflow | Step | File | Status |
|------|------|----------|------|------|--------|
| 2026-03-11 | spec | — | design | docs/specs/2026-03-11-ai-framework-design.md | active |
| 2026-03-11 | plan | — | planning | docs/plans/2026-03-11-ai-framework-scaffold.md | active |

## Artifact Types

| Type | Produced By | Destination |
|------|-------------|-------------|
| research | research-agent | docs/specs/ |
| spec | architect-agent | docs/specs/ |
| plan | architect-agent | docs/plans/ |
| review | reviewer-agent | docs/specs/ |
| release | orchestrator-agent | docs/ |
