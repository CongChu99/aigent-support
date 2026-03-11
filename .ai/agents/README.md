# Agents

Agent role definitions. Each agent has a role, a set of skills it can use,
and the workflows it participates in.

## Format

---
name: agent-name
description: One-line description
role: Role Title
skills: [skill-name-1, skill-name-2]
workflows: [workflow-name]
tools: [read, write]
memory: [context/system.md, context/project.md]
tags: [category]
version: 1.0.0
owner: team
---

## Core Agents

| Agent | Role |
|-------|------|
| orchestrator-agent | Coordinates workflows, tracks state |
| architect-agent | Designs systems, writes specs, creates plans |
| research-agent | Gathers knowledge and summarizes findings |
| coder-agent | Implements features following plans |
| tester-agent | Writes and runs tests |
| reviewer-agent | Reviews code and specs |

## Rules
- Agents do not call each other directly
- All coordination flows through the orchestrator
- Each agent has one clear responsibility
