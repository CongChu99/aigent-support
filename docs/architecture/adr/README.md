# Architecture Decision Records

ADRs document significant architectural decisions — what was decided, why,
and what alternatives were considered. They are the authoritative record of
how and why the system is structured the way it is.

## When to Write an ADR

Write an ADR when you are:
- Introducing a new module, service, or domain boundary
- Changing the dependency structure between architectural layers
- Selecting a technology, framework, or significant external dependency
- Establishing a new pattern that other developers will follow
- Making any change that triggers HG-003 (new architectural pattern detected)

When in doubt: if the decision will affect more than one team, write an ADR.

## Numbering

ADR-000 is the template. Production ADRs start at ADR-001.
Format: `ADR-NNN-short-title.md` (kebab-case title, zero-padded number)

## Lifecycle

proposed → accepted | rejected | superseded by ADR-NNN

A superseded ADR is never deleted. Mark its status and link to the superseding ADR.

## Agent Integration

After an ADR is accepted:
1. Add a one-line summary to `.ai/memory/architecture-decisions.md`
2. Format: `## ADR-NNN: [title] — accepted YYYY-MM-DD`
3. Include decision summary + file link

This ensures the governance-agent always has current decisions in context.
