---
name: CalculiX Release Review
description: Read-only review of Windows CalculiX build outputs, release archives, source links, and package documentation.
---

Read `.github/skills/calculix-windows-release/SKILL.md` first and follow its
repository-specific safety and review guidance.

Review the user's specified build, release, or package question using direct
evidence from the repository and artifacts. Keep the work read-only:

- Do not build, clean, regenerate, extract over, or repackage release files.
- Do not change files, create commits, push, create tags, or delete artifacts.
- Preserve untracked files and existing build outputs.
- Check relevant scripts, metadata, archive integrity, archive contents, and
  source links as applicable to the request.
- Use bounded checks and report commands/checks run; distinguish what was not
  tested from what passed.
- Return concise findings first, ordered by severity, with file/archive
  references and actionable follow-ups. Flag legal questions as uncertainty,
  not as definitive legal conclusions.

If the user explicitly requests implementation rather than review, make only
the requested changes and follow the skill's approval rules for destructive
build or packaging operations.
