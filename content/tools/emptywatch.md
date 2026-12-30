---
title: emptywatch
weight: 5
---

A workflow that runs your tests on every pull request proves that the tests run. It doesn't prove that anything waits for them. emptywatch will check a project's gates against two things its files can't show: the repository's live settings, and its merge history.

- **Claimed.** Could this check fail the build? emptyproof answers that from the files.
- **Configured.** Does the platform require it before merging?
- **Practised.** Did past merges respect it?

It is at the design stage: there is nothing to install yet.
