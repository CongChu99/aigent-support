# System Architecture Diagram

> Living document. Update when domains are added, removed, or restructured.
> Read by governance-agent to enforce domain boundaries (AS-003, HG-002).
> Read by developers before starting any feature or investigation.

## Update Protocol

1. Adding a domain: update diagram + domain table, create ADR, update CODEOWNERS
2. Removing a domain: update diagram + table, mark domain ADR as superseded
3. Restructuring: create ADR first, then update this file

---

## System Overview

Replace the example below with your actual system diagram.
Use ASCII art, Mermaid, or a link to an image file.

```
+-----------------------------------------------------+
|                      apps/                           |
|  +-------------+  +-------------+                   |
|  |   web app   |  |  mobile app |                   |
|  +------+------+  +------+------+                   |
+---------|----------------|--------------------------+
          |                |  (apps depend on services)
          v                v
+-----------------------------------------------------+
|                    services/                          |
|  +-----------+  +-------------+  +--------------+   |
|  |  auth/    |  | inventory/  |  |  billing/    |   |
|  +-----+-----+  +------+------+  +------+-------+   |
+---------|--------------|-----------------|-----------+
          |              |                 |
          | (services depend on libs)      |
          v              v                 v
+-----------------------------------------------------+
|                      libs/                           |
|  +-----------+  +-------------+  +--------------+   |
|  | date_utils|  |shared_models|  | http_client  |   |
|  +-----------+  +-------------+  +--------------+   |
+-----------------------------------------------------+
```

---

## Domain Registry

Replace example rows with your project's actual domains.

| Domain | Path | Owner | Purpose |
|--------|------|-------|---------|
| auth | services/auth/ | @team/backend | Authentication and authorization |
| inventory | services/inventory/ | @team/erp | Product and stock management |
| billing | services/billing/ | @team/billing | Invoicing and payments |

---

## AI Agent Usage

The governance-agent reads this file to:
- Identify domain boundaries before enforcing AS-003 (one domain per step)
- Detect cross-domain changes before enforcing HG-002
- Understand team ownership for pre-release checks

Update this file before creating new domains. Agents read it to determine
scope — an outdated diagram leads to incorrect governance decisions.
