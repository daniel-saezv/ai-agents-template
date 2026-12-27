# AGENTS.md

## General

Version: 2026-12-27.3

This part is copied verbatim from [ai-agents-template](https://github.com/daniel-saezv/ai-agents-template); in a project, change it only by replacing it whole with a newer copy from there. Only what is written under "Exceptions to the general rules" wins over it.

### Work

1. Verify the real result: run the feature, read the actual output, inspect the diff. Compiling is not enough. Show the evidence: test output, or a screenshot for visual changes.
2. Fix the cause, not the symptom.
3. Make the smallest change that solves the problem, and remove what it leaves unused.
4. Write code that explains itself. Comment only why, when the code cannot say it.
5. When adding or upgrading a dependency, use its latest stable release, checked in the registry or official docs, not from memory. In Node projects, use pnpm.
6. Use the real names of files, commands and symbols, and cut filler from docs, commits and pull requests.

### Tests

7. Test what the user can observe, not internals. If a test already covers that behaviour, extend it instead of adding another. For a bug fix, first write a test that fails because of the bug, when it can be tested.
8. While working, run only the tests for what you touched. Run the full suite once at the end, or leave it to CI if CI runs all of it.
9. If a check fails, fix the cause before running it again. If it fails twice, stop and report. Never bypass commit or push checks.

### Shared computer

10. Never open, focus or activate desktop windows: run tests and apps headless or in the background.
11. Run at most two test processes at once, always with a time limit.
12. Before finishing, stop everything you started and delete temporary files.
13. Take screenshots and recordings only with sample data.

### Delivery

14. One small change per branch and pull request. Say what was not tested.
15. Commit, push and open pull requests on your own branch without asking. Merge only when the owner approves it.
16. Do not edit AGENTS.md unless asked.

### Review

17. Whoever coordinates the work asks for the review; a worker does not start its own.
18. Text and small tweaks: tests only. Other changes: one reviewer with fresh context. Saved data, security, money, releases or core parts: a reviewer from another model maker.
19. The reviewer runs the project, reports only serious problems with steps to reproduce them, and does not edit code. The author reproduces each one before fixing it.
20. A second round, with a new reviewer, only after serious problems. Then the owner decides.

### Language

21. Talk to people in their language. Write code, comments, docs, commits and pull requests in English.

Some rules are adapted from [pstack](https://github.com/cursor/plugins/tree/main/pstack) by Lauren Tan, under the MIT license.

## This project

- What it is: [FILL IN: one or two sentences]
- Commands:
  - Install: [FILL IN: command]
  - Run: [FILL IN: command]
  - Test one: [FILL IN: command]
  - Test all: [FILL IN: command]
- Architecture: [FILL IN: main parts and where they live]
- Decisions: [FILL IN: choices already made and why]
- Language of the product's texts: [FILL IN: language or languages, or "none"]
- Exceptions to the general rules: [FILL IN: rule number and what applies instead of it, or "none"]
