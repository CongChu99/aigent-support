# AI Framework Registry

> Read this file at session start for a quick overview of available resources.
> Update this file whenever you add a skill, agent, workflow, or policy.

## Skills

| Name | File | Description |
|------|------|-------------|
| example-skill | skills/example-skill.md | Demonstrates the skill file format |

## Agents

| Name | File | Role |
|------|------|------|
| architect-agent | agents/architect-agent.md | System design, specification, planning |
| research-agent | agents/research-agent.md | Research and knowledge gathering |
| coder-agent | agents/coder-agent.md | Implementation |
| tester-agent | agents/tester-agent.md | Testing and verification |
| reviewer-agent | agents/reviewer-agent.md | Code and spec review |
| orchestrator-agent | agents/orchestrator-agent.md | Workflow coordination |
| governance-agent | agents/governance-agent.md | Tiered governance enforcement |

## Workflows

| Name | File | Description |
|------|------|-------------|
| project-development | workflows/project-development.yml | Full lifecycle: research → release |
| feature-development | workflows/feature-development.yml | Feature lifecycle |
| bug-fix | workflows/bug-fix.yml | Debug → fix → verify |
| code-review | workflows/code-review.yml | Review → feedback → resolve |

## Policies

| Name | File |
|------|------|
| coding-standards | policies/coding-standards.md |
| architecture-principles | policies/architecture-principles.md |
| testing-rules | policies/testing-rules.md |
| security-rules | policies/security-rules.md |

## Templates

| Name | File | Use For |
|------|------|---------|
| spec-template | templates/spec-template.md | Specification documents |
| plan-template | templates/plan-template.md | Implementation plans |
| task-plan-template | templates/task-plan-template.md | Planner output |
| adr-template | templates/adr-template.md | Architecture decisions |
| review-template | templates/review-template.md | Code review outputs |

## Tools

| Name | File | Description |
|------|------|-------------|
| example-tool | tools/example-tool.md | Demonstrates tool integration format |

## Governance

| Name | File | Tier | Purpose |
|------|------|------|---------|
| hard-gates | governance/hard-gates.md | Blocking | HG-001 to HG-005 blocking rules |
| advisory-rules | governance/advisory-rules.md | Advisory | AR-001 to AR-005 advisory rules |
| ai-safety-rules | governance/ai-safety-rules.md | Blocking | AS-001 to AS-005 AI behaviour rules |
| dependency-rules | governance/dependency-rules.md | Blocking | Dependency flow enforcement |
| large-codebase-rules | governance/large-codebase-rules.md | Advisory | Module size limits and split criteria |
| refactor-policy | governance/refactor-policy.md | Advisory | Refactor window guidelines |
