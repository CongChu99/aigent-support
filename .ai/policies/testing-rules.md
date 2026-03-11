# Testing Rules

## Coverage
- Minimum 80% test coverage before the review step
- 100% coverage required for security-critical paths

## Required Test Types
- Unit tests: required for all public functions and methods
- Integration tests: required for all API endpoints and external integrations
- Regression tests: required for every bug fix (test that reproduces the bug)

## Test Design
- Test behavior, not implementation details
- Cover edge cases and failure paths, not just happy paths
- Tests must be deterministic — no flaky tests
- Each test has one clear assertion

## TDD Requirement
- Write failing tests before writing implementation
- Never mark an implementation step complete without passing tests

## Before Release
- All tests must pass
- Coverage report must meet the 80% threshold
- No skipped or pending tests without documented justification
