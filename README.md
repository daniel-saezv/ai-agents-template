# ai-agents-template

Shared rules for coding agents, in `AGENTS.md`, plus a pull request template.

## New repository

Click **Use this template** on GitHub, fill in "This project" in `AGENTS.md`, and replace this README with the project's own.

## Existing repository

1. Set aside the project-specific notes in its `AGENTS.md` and `CLAUDE.md`.
2. If `CLAUDE.md` is a symlink, delete the link first. Copy `AGENTS.md` and `CLAUDE.md` from here, and `.github/PULL_REQUEST_TEMPLATE.md` if the project has none.
3. Fill in "This project" and put only those notes under it. Deliberate differences from "General" go under "Exceptions to the general rules"; drop old general rules that "General" replaces. Claude-only notes may stay in `CLAUDE.md` below the import line.

## Update

When "General" changes here, update each project through a small pull request: replace from `## General` up to the line before `## This project`, and leave "This project" unchanged.

`CLAUDE.md` imports `AGENTS.md` instead of being a symlink because symlinks break in Windows clones.
