# Ownership Map

> Read by governance-agent during pre-review and pre-release checkpoints.
> Keep in sync with CODEOWNERS at the project root.
> Update both files whenever ownership changes.

## Domain Ownership

| Path | Team | Contact |
|------|------|---------|
| /apps/web/ | frontend | @team/frontend |
| /apps/mobile/ | frontend | @team/frontend |
| /services/auth/ | backend | @team/backend |
| /services/inventory/ | erp | @team/erp |
| /services/billing/ | billing | @team/billing |
| /libs/ | architects | @team/architects |
| /.ai/ | architects | @team/architects |
| /docs/architecture/ | architects | @team/architects |

> Replace these example entries with your project's actual teams and paths.

## Governance Rules

- Changes crossing ownership boundaries require sign-off from both teams
- Changes to /.ai/governance/ or /CODEOWNERS are always HARD GATE (HG-002)
- Governance-agent flags cross-ownership changes as ADVISORY during pre-review
- Both this file and CODEOWNERS must stay in sync — stale maps cause false passes

## Updating This File

1. Update CODEOWNERS at the project root
2. Update the table above to match
3. Commit both files in the same commit
4. If the change represents a team restructure, consider writing an ADR
