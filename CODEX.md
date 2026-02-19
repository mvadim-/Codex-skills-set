# CODEX.md

This file provides contributor guidance for this repository.

## Repository Purpose

This repository provides reusable, Codex-native skills in the `skills/` directory.

## Key Rules

- Keep `README.md` up to date whenever skills, scripts, or layout change.
- Use generic, portable paths and commands; avoid machine-specific setup.
- Keep skill docs self-contained and concise.

## Structure

- `skills/<skill-name>/SKILL.md` - required skill entrypoint
- `skills/<skill-name>/scripts/` - optional executable helpers
- `skills/<skill-name>/references/` - optional reference material
- `skills/<skill-name>/assets/` - optional output resources

## Skill Conventions

- `SKILL.md` frontmatter must contain only:
  - `name`
  - `description`
- Use progressive disclosure: keep core workflow in `SKILL.md`, put heavy details into `references/`.
- Prefer deterministic scripts for repetitive tasks.

## Validation

- Run shell syntax checks for changed scripts.
- Run Python script self-tests when available.
- Verify that documented paths in each skill match actual files.
