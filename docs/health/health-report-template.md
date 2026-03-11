# Health Report: [Release Name]

**Date:** YYYY-MM-DD
**Release:** [version or feature name]
**Author:** tester-agent
**Status:** draft | approved

---

## 1. Test Coverage

- Overall coverage: __%
- Release threshold met (≥80%): YES | NO
- Domains below 80%: [list or none]
- Domains below 85% (advisory): [list or none]

## 2. Cyclomatic Complexity

- Functions with complexity >10: [list with function name and score, or none]
- Recommended for next refactor window: [list or none]

## 3. Dead Code

- Unused exports or orphaned files found: YES | NO
- Locations: [list file:line or none]
- Scheduled for removal: [next sprint / refactor window / none]

## 4. Module Size

- Files exceeding 300 lines (advisory): [list file:linecount or none]
- Files exceeding 500 lines (split recommended): [list or none]
- Domain modules exceeding 2000 lines: [list or none]

## 5. Dependency Health

- Critical vulnerabilities (block release): [list or none]
- Non-critical vulnerabilities (schedule): [list or none]
- Outdated dependencies (schedule): [list or none]

---

## Gate Checklist

- [ ] Test coverage ≥ 80% (required for release)
- [ ] No critical dependency vulnerabilities
- [ ] No new hard gate violations unresolved
- [ ] Health report reviewed by governance-agent at pre-release checkpoint

## Release Decision

- [ ] APPROVED — all release gates passed
- [ ] BLOCKED — resolve items above before release
