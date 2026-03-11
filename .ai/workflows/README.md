# Workflows

Multi-step development workflows. Each file defines an ordered sequence of
agent + skill steps. The orchestrator executes them.

## Format

name: workflow-name
description: What this workflow accomplishes
version: 1.0.0
tags: [category]
owner: team

steps:
  - id: step-id
    agent: agent-name
    skill: skill-name
    description: What this step does
    depends_on: [previous-step-id]   # optional
    success_criteria: Measurable condition to advance
    max_retries: 2                   # optional, default 1
    timeout_minutes: 30              # optional

## Core Workflows

| Workflow | Purpose |
|----------|---------|
| project-development.yml | Full lifecycle: research → release |
| feature-development.yml | Feature: brainstorm → review |
| bug-fix.yml | Bug: research → fix → verify |
| code-review.yml | Review: review → feedback → resolve |

## Rules
- Steps execute in dependency order
- The orchestrator validates `success_criteria` before advancing
- Failed steps are retried `max_retries` times before escalating
