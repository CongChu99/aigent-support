# Advisory Rules

Rules that flag issues during review without blocking progress.
The governance-agent returns ADVISORY for violations found below.
Humans decide whether to act on advisory findings.

---

## AR-001: Module size

**Threshold:** Single file >300 lines (advisory) or >500 lines (recommend split).
**Threshold:** Domain module total >1000 lines (advisory) or >2000 lines (recommend split).
**Action:** Flag the oversized file or module. Recommend splitting by responsibility.
**Refactor window:** Add to next refactor window backlog if not addressed immediately.

## AR-002: Cyclomatic complexity

**Threshold:** Any function with complexity score >10.
**Action:** Flag the function name and complexity score. Suggest decomposition.
**Tool guidance:** See docs/health/metrics.md, section 2.

## AR-003: Test coverage drift

**Threshold:** Coverage drops below 80% in any domain module.
**Action:** Flag the domain and its current coverage. Recommend targeted additions.
**Note:** Coverage below 80% at release is a hard gate (HG-004 via health report).

## AR-004: Dead code

**Threshold:** Any unused export, unreferenced module, or orphaned file detected.
**Action:** List the dead code locations. Recommend removal in next refactor window.
**Tool guidance:** See docs/health/metrics.md, section 3.

## AR-005: Naming drift

**Threshold:** Any file or module that does not follow the domain-naming convention.
**Convention:** <domain>_service, <domain>_model, <domain>_controller.
**Action:** Flag the file and suggest the correct name.
**Reference:** See docs/guides/repository-architecture.md, Naming Conventions section.
