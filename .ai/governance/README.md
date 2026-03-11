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
