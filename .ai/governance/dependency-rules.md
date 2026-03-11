# Dependency Governance

Defines the allowed dependency flow between architectural layers.
Violations trigger HG-005 (hard gate).

---

## Allowed Flow

apps → services → libs

One direction only. Never reversed.

## Layer Definitions

### libs/
- Zero knowledge of services or apps
- Pure utilities, shared types, constants
- No business logic
- May depend on: external third-party libraries only

### services/
- Business domain implementations
- May depend on: libs/, external third-party libraries
- Must NOT import from: other services/, apps/
- Cross-service communication: via defined interfaces or APIs only

### apps/
- User-facing applications (web, mobile, CLI)
- May depend on: services/, libs/, external libraries
- Must NOT contain: business logic (belongs in services/)

## Explicitly Forbidden

| Import direction | Why |
|-----------------|-----|
| libs → services | libs must be reusable without business context |
| libs → apps | libs must be reusable without application context |
| services → apps | services must be deployable without UI layer |
| services → other services (direct) | creates tight coupling; use APIs |

## Enforcement

The reviewer-agent checks import paths during every code review.
The governance-agent validates dependency direction at pre-review checkpoint.
Any violation is reported as HG-005 and blocks the review step.

## Examples

CORRECT:
  apps/web/checkout.py imports from services/billing/billing_service.py
  services/billing/billing_service.py imports from libs/date_utils.py

INCORRECT:
  libs/date_utils.py imports from services/billing/billing_service.py  ← HG-005
  services/inventory/inventory_service.py imports from apps/web/config.py  ← HG-005
