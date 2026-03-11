# Context

Persistent context files loaded by agents at session start.

| File | Purpose |
|------|---------|
| system.md | Framework-level rules and conventions |
| project.md | Project-specific context — fill this in per project |
| architecture.md | Living architecture document |
| runtime.md | Current session state — updated after each major step |

## Read Order
Load in this order at session start:
1. system.md
2. project.md
3. architecture.md
4. runtime.md (if resuming a session)
