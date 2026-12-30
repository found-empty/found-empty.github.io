---
title: emptyproof
weight: 1
---

emptyproof scores how well a project's engineering practices are enforced: tests, analysis, formatting, coverage, dependency checks and more. It reads the project's build, CI and tool configuration, and never runs its code.

- **Hard to game.** A tool counts only if CI runs it on the product's code and it can fail the build. Rules turned off and suppressions subtract.
- **Actionable.** Every point lost names what to do next.
- **Keeps people and LLMs in check.** Comparing the scores of two commits shows what a change weakened.

It works today, from its repository or [in your browser](https://found-empty.com/emptyproof/app/). It is not released yet.
