# sdd-starter-app

A starter kit for spec driven development (SDD) with GitHub Spec Kit and GitHub Copilot in VS Code. It holds the Spec Kit prompts, templates and helper scripts, so Copilot Chat can walk a feature from a constitution to a spec, a plan, tasks and the build. No app was built on it.

Active: 2025.

## What's here

| Path | What it is |
| --- | --- |
| `.github/prompts/` | Copilot Chat prompts for each Spec Kit step: `speckit.constitution`, `speckit.specify`, `speckit.clarify`, `speckit.plan`, `speckit.tasks`, `speckit.analyze`, `speckit.checklist`, `speckit.implement` |
| `.specify/templates/` | Templates for the spec, plan, tasks, checklist and agent files |
| `.specify/scripts/bash/` | Helper scripts the prompts call (new feature branch, plan setup, prerequisite checks, agent context) |
| `.specify/memory/constitution.md` | The constitution template, still unfilled |
| `.vscode/` | Recommended extensions (GitHub Copilot and Copilot Chat) and settings |

To use it:

1. Open the folder in VS Code and install the recommended extensions.
2. Sign in to GitHub in VS Code so Copilot runs.
3. In Copilot Chat, run a Spec Kit prompt, for example `/speckit.constitution for a data visualization web app`, and follow the steps it gives back.

## Status

Archived in December 2026 in a repo cleanup.
