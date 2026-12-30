---
title: Found Silent
weight: 4
---

Every check a project runs has an off switch: `// NOLINT`, `# noqa`, `-Wno-…`, `continue-on-error`. Each is reasonable on its own. Together they decide how much of your checking actually happens. Found Silent will list all of them, in any language, in one report.

- **The big ones first.** One line of configuration can switch off a check for thousands of files.
- **Blanket or specific.** Does it silence one rule, or everything on the line?
- **Explained or bare.** Is there a reason next to it?

It is at the design stage: there is nothing to install yet.
