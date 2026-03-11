# Code Health

Health reports track measurable quality of the codebase over time.
A health report is required before every release (HG-004).

| File | Purpose |
|------|---------|
| metrics.md | What to measure, which tools to run, where to put output |
| health-report-template.md | Template for per-release health reports |

## Naming Reports

Store each report as:
docs/health/YYYY-MM-DD-<release-name>-health.md

## Who Writes Health Reports

The tester-agent files the report during the release preparation step.
The governance-agent validates the report exists before the release step proceeds.

## Frequency

One report per release cycle. Do not skip — absence of a report triggers HG-004.

## Tooling

The metrics.md file is intentionally tool-agnostic. Add your project's specific
tool commands to metrics.md when initializing a new project from this template.
