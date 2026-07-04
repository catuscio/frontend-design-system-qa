# frontend-design-system-qa

Local Codex skill that mirrors the shipped **oh-my-openagent v4.14.0** frontend design-system + visual QA workflow.

It enforces a design-system-first UI workflow:

- create or update `DESIGN.md` before component work
- extract references into design tokens and reusable primitives
- include personas, accessibility constraints, critique, design debt, handoff, and synthetic user-testing guidance through the v4.14.0 designpowers layer
- verify rendered browser/TUI surfaces with fresh visual QA evidence
- treat CJK/Korean/Japanese/Chinese line breaks and terminal wide-character drift as first-class visual defects

## Install

Copy or symlink this folder into your Codex skills directory:

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R ./ "${CODEX_HOME:-$HOME/.codex}/skills/frontend-design-system-qa"
```

Then use prompts involving frontend, UI, UX, redesign, visual QA, `DESIGN.md`, accessibility, responsive UI, CJK line breaks, or reference-fidelity work.

## Provenance

The upstream frontend and visual-qa skill files are vendored from npm package `oh-my-openagent@4.14.0`:

- `references/upstream-v4.14.0/frontend/`
- `references/upstream-v4.14.0/visual-qa/`

See `references/upstream-v4.14.0/SOURCE.md` and upstream attribution/license files.
