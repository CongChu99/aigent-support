# Memory

Persistent project knowledge that survives across sessions.

| File | Purpose |
|------|---------|
| index.md | Quick discovery index — read this first |
| architecture-decisions.md | ADR-style log of key design decisions |
| coding-patterns.md | Reusable patterns and idioms discovered during development |
| lessons-learned.md | Session retrospectives and process improvements |
| reusable-solutions.md | Solved problems worth applying again |

## Protocol
- Memory files are **append-only** — never overwrite existing entries
- The orchestrator updates memory at the end of each workflow release step
- Agents declared with `memory:` in their frontmatter read those files before starting
- Add entries using the format established in each file
