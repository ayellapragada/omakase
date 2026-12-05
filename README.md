# Omakase

Omakase is a personal Codex conductor skill for coding work that is intended to land. Codex remains the application and coding agent; Omakase coordinates relevant verification, proportionate review, and publication within existing user and repository authority.

This repository is shared for reference. It is built for my own environment and workflow, not maintained as a general-purpose tool. There is no promise of portability, compatibility, support, or a stable interface. The setup notes below describe my usage; adapting it to another environment is up to you.

It is deliberately not a second agent harness, issue tracker, daemon, or replacement UI.

## What it coordinates

- A small delivery workflow that scales with the change
- Repository-selected checks, preserving valid passes during failed-suite retries
- Self-review for routine work and independent review when risk warrants it
- Authorized publication and requested CI or review follow-up
- Optional setup, visual, and provider references loaded only when needed

## Personal setup

The active personal installation links this repository's skill directory into the shared agent-skills directory:

```text
~/.agents/skills/omakase -> ~/Code/omakase/skills/omakase
```

Changes to `skills/omakase/` therefore apply to the installed skill without a separate copy or packaging step.

Use a suitable existing checkout. Isolation is appropriate when an active editor, concurrent edits, or repository requirements make it necessary. Follow the host's worktree provider; Treehouse is optional and its lifecycle guidance applies only when selected.

A machine-local project profile is optional. Missing profiles, unrelated lease maintenance, and optional screenshot uploads do not block ordinary delivery.

## Repository structure

- `skills/omakase/SKILL.md` defines the conductor behavior and trigger boundary.
- `skills/omakase/references/` contains focused supporting guidance.
- `skills/omakase/assets/` contains the local project-profile template.
- `skills/omakase/scripts/` contains deterministic helper scripts.
- `skills/omakase/agents/` contains Codex-facing display metadata.
- `scripts/` contains repository-level validation entry points.
- `tests/` verifies executable behavior and repository structure.
- `evals/` records categorized manual behavioral scenarios; CI validates their structure but does not execute them.

Temporary design specs and implementation plans are working artifacts, not maintained repository documentation.

## Validation

Install the development dependency, then run the contract and helper tests:

```bash
python3 -m pip install -r requirements-dev.txt
python3 -m unittest discover -s tests -v
```

Validate the Codex skill structure:

```bash
python3 scripts/validate_skill.py skills/omakase
```

## License

[MIT](LICENSE). The license permits reuse; it does not change this project's personal scope or support expectations.
