# Skills

Reusable AI skill instructions. Each file defines one skill.

## Format
Each skill is a markdown file with YAML frontmatter:

---
name: skill-name
description: One-line description
triggers: [keyword1, keyword2]
tags: [category]
version: 1.0.0
owner: team
inputs:
  - name: input_name
    description: What this input provides
outputs:
  - name: output_name
    description: What this skill produces
examples:
  - "Example usage"
---

## Naming
Use `kebab-case.md`. Match the `name` field in the frontmatter.

## Discovery
All skills are listed in `.ai/registry.md`. Update the registry when adding a skill.

## Precedence
Custom skills here take precedence over Superpowers base skills with the same name.
