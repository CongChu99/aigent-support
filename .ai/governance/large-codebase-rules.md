# Large Codebase Management Rules

Guidelines and limits for repositories exceeding 100k lines of code.

---

## Module Size Limits

| Unit | Advisory (AR-001) | Recommend Split |
|------|-------------------|-----------------|
| Single file | >300 lines | >500 lines |
| Domain module (total) | >1000 lines | >2000 lines |
| Service (total) | >5000 lines | Extract sub-service |

These are starting points. A 600-line file with one clear responsibility
is better than a premature split. Use judgment.

## When to Split a Domain Module

Split only when ALL of the following are true:
- It has grown its own team or distinct ownership boundary
- It has a different deployment cadence than its siblings
- It has zero runtime coupling with its sibling modules
- Its total line count exceeds the recommend-split threshold

Do not split for size alone. Size is an advisory signal, not a trigger.

## When to Extract to libs/

Extract to libs/ when:
- The same logic is duplicated across two or more domain modules
- The logic has no business domain affiliation (pure utility or shared type)
- The logic needs independent versioning

Never extract prematurely. Two copies of a small utility are preferable to
a premature abstraction that couples unrelated domains.

## Naming Conventions at Scale

| Unit | Convention | Example |
|------|------------|---------|
| Domain service | <domain>_service.py | inventory_service.py |
| Domain model | <domain>_model.py | inventory_model.py |
| Domain controller | <domain>_controller.py | inventory_controller.py |
| Shared utility | <noun>_utils.py | date_utils.py |
| Integration test | test_<domain>_integration.py | test_inventory_integration.py |

Apply your language's conventions within each domain folder.
The domain prefix is mandatory — it makes ownership and scope clear at a glance.

## AI Agent Constraints at Scale

- One domain per workflow step (AS-003 — enforced by governance-agent)
- No file rewrites over 50 lines without diff (AS-001)
- No module moves or renames without ADR (AS-002)
- Any file exceeding 500 lines triggers AR-001 advisory during review
- Split candidates are recorded in the health report (docs/health/)
