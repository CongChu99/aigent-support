# Codebase Map

Navigation entry point for developers and AI agents.
Read this before starting any feature, bug fix, or investigation.

---

## Where Things Live

| What you need | Where to look |
|---------------|---------------|
| Business logic | services/<domain>/ |
| UI components | apps/web/ or apps/mobile/ |
| Shared utilities | libs/ |
| End-to-end tests | tests/ |
| Architecture decisions | docs/architecture/adr/ |
| System boundary diagram | docs/architecture/system-diagram.md |
| Health reports | docs/health/ |
| AI workflow system | .ai/ |
| Governance rules | .ai/governance/ |
| Team ownership map | .ai/context/ownership.md |

---

## Domain Quick Reference

Replace example rows with your project's actual domains.

| Domain | Path | What it does | Owner |
|--------|------|-------------|-------|
| auth | services/auth/ | Login, tokens, permissions | @team/backend |
| inventory | services/inventory/ | Products, stock, warehousing | @team/erp |
| billing | services/billing/ | Invoices, payments, receipts | @team/billing |

---

## Key Files to Read Before Starting Work

Before any feature or investigation, read in this order:

1. `docs/architecture/system-diagram.md` — understand domain boundaries
2. `docs/architecture/adr/` — understand past decisions that affect your work
3. `.ai/context/ownership.md` — know which team owns what
4. `.ai/governance/hard-gates.md` — know what will block you

---

## AI Agent Navigation Protocol

When the orchestrator starts a workflow, the agent must:

1. Load this file to understand the domain index
2. Load `docs/architecture/system-diagram.md` for boundary details
3. Load `.ai/context/ownership.md` for team ownership
4. Load `.ai/governance/hard-gates.md` to know active blockers
5. Declare the working domain for this step (AS-003)
6. Flag any planned cross-domain work to the human before starting

---

## Adding a New Domain

When adding a new business domain:
1. Create the domain folder under services/
2. Write an ADR documenting the domain boundary decision
3. Add the domain to `docs/architecture/system-diagram.md`
4. Add ownership to CODEOWNERS and `.ai/context/ownership.md`
5. Add a row to the Domain Quick Reference table above
