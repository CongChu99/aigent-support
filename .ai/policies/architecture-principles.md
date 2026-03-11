# Architecture Principles

## YAGNI — You Aren't Gonna Need It
Do not add features, abstractions, or configuration for hypothetical future needs.
Build only what the current spec requires.

## Single Responsibility
Each file, class, and function has one clear purpose.
If you cannot describe what it does in one sentence, split it.

## Explicit over Implicit
Prefer code that is obvious over code that is clever.
Side effects must be visible and intentional.

## Small Units
Prefer many small, focused files over few large ones.
Files that change together should live together.

## No Premature Optimization
Write correct code first. Optimize only when there is measured evidence of a problem.

## Interfaces First
Design interfaces and contracts before implementing internals.
Code to the interface, not the implementation.
