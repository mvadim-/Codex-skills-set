# Codex Skills Set

Curated, reusable skills for Codex.

## Install

Install all skills into your Codex home:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R skills/* "${CODEX_HOME:-$HOME/.codex}/skills/"
```

Install one skill:

```bash
cp -R skills/planning-make "${CODEX_HOME:-$HOME/.codex}/skills/"
```

## Skill Catalog

| Skill | Description |
|------|-------------|
| `brainstorm-do` | Collaborative design dialogue from idea to concrete approach |
| `planning-make` | Structured implementation plan creation in `docs/plans/` |
| `review-pr` | Deep PR/issue review workflow |
| `writing-style` | Concise technical writing style guide |
| `release-new` | Release workflow with semantic versioning and notes |
| `release-last-tag` | Commits summary since latest tag |
| `dialectic` | Opposing-view analysis to reduce confirmation bias |
| `root-cause-investigator` | 5-Why based root cause analysis |
| `workflow-clarify` | Clarify expectation vs reality and decide fix path |
| `workflow-learn` | Capture strategic project knowledge into `CODEX.md` |
| `workflow-md-copy` | Format result as markdown and copy to clipboard |
| `workflow-txt-copy` | Copy generated text to clipboard |
| `workflow-wrong` | Reset and re-evaluate a failing approach |
| `skill-eval-enforcer` | Enforce skill evaluation before implementation |

## Repository Layout

- `skills/` - Codex-native skills and resources
- `CODEX.md` - contributor conventions for this repository

## License

MIT
