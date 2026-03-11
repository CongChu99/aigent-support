# Policies

Governance rules enforced across all agents and workflows.

| File | Enforced By |
|------|-------------|
| coding-standards.md | coder-agent, reviewer-agent |
| architecture-principles.md | architect-agent, reviewer-agent |
| testing-rules.md | tester-agent, reviewer-agent |
| security-rules.md | reviewer-agent (required before release) |

Agents that declare these files in their `memory:` frontmatter read them
before starting work. The reviewer-agent reads all policy files.
