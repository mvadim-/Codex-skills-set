---
name: skill-eval-enforcer
description: Enforce skill-first behavior before implementation. Use when the workflow requires explicit skill evaluation and activation before execution.
---

# Skill Evaluation Enforcer

Force a skill evaluation step before implementation.

## Workflow

1. Inspect available skills and identify all relevant matches for the request.
2. Announce which skills apply and why.
3. Activate all relevant skills before implementing anything.
4. If no skills match, proceed directly.

## Script

Use `scripts/skill-forced-eval-hook.sh` as a reusable reminder payload when integrating this behavior into hook-based systems.

## Expected Behavior

- Never mention a relevant skill without activating it.
- Activate multiple skills when the request spans multiple domains.
- Keep the evaluation step brief, then execute.
