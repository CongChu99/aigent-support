# Health Metrics Reference

Language-agnostic guide to the five required health metrics.
Add your project's specific tool commands to each section during initialization.

---

## 1. Test Coverage

**What to measure:** percentage of code lines exercised by the test suite.
**Release threshold:** 80% minimum (below this, HG-004 blocks release)
**Advisory threshold:** below 85% triggers AR-003

Add your tool command:
- Python: `pytest --cov=src --cov-report=term-missing`
- TypeScript: `jest --coverage`
- Go: `go test ./... -coverprofile=coverage.out && go tool cover -func=coverage.out`
- Java: `mvn jacoco:report`

Output: paste coverage summary into health report, section 1.

---

## 2. Cyclomatic Complexity

**What to measure:** number of decision points per function.
**Advisory limit:** >10 per function triggers AR-002.
**Action:** flag the top 5 most complex functions for the next refactor window.

Add your tool command:
- Python: `radon cc src/ -a -nb`
- TypeScript: `eslint --rule '{"complexity": ["warn", 10]}'`
- Go: `gocyclo -over 10 ./...`
- Java: `checkstyle` with CyclomaticComplexity rule

Output: list functions exceeding threshold in health report, section 2.

---

## 3. Dead Code

**What to measure:** unused exports, unreachable modules, orphaned files.
**Advisory:** any dead code found triggers AR-004.
**Action:** schedule removal in next refactor window.

Add your tool command:
- Python: `vulture src/ --min-confidence 80`
- TypeScript: `ts-prune`
- Go: `deadcode ./...`
- Java: `PMD` with UnusedCode ruleset

Output: list dead code locations in health report, section 3.

---

## 4. Module Size

**What to measure:** line counts per file and per domain module.
**Advisory limit:** file >300 lines triggers AR-001.
**Recommend split:** file >500 or module >2000 lines.

Tool command (works for any language):
find src/ -type f | xargs wc -l | sort -rn | head -20

Output: list oversized files and their line counts in health report, section 4.

---

## 5. Dependency Health

**What to measure:** outdated, deprecated, or vulnerable dependencies.
**Blocking:** critical vulnerabilities block release.
**Non-blocking:** non-critical vulnerabilities are scheduled for next cycle.

Add your tool command:
- Python: `pip-audit` or `safety check`
- Node.js: `npm audit` or `yarn audit`
- Go: `govulncheck ./...`
- Java: `mvn dependency-check:check`

Output: list vulnerabilities with severity in health report, section 5.
