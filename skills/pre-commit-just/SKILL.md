---
name: pre-commit-just
description: Add or fix the format-justfile pre-commit/prek hook from pre-commit-just. Use when the user asks to format justfiles on commit, add a just formatter hook, or a format-justfile hook fails.
---

# pre-commit-just

Add it to `.pre-commit-config.yaml` (pin the newest tag from the GitHub releases page):

```yaml
- repo: https://github.com/evocaslab/pre-commit-just
  rev: "v0.2.2"
  hooks:
    - id: format-justfile
```

`just` must be on `PATH` (in CI: `uv tool install rust-just`). The hook checks `justfile`, `.justfile`, `Justfile`
and `*.just`. When it fails:

| Output | Meaning | Do |
| --- | --- | --- |
| `Formatting required for <file>` | the file was reformatted | stage the file and commit again |
| `Error: Failed to format <file>` with a `just` error | the file does not parse | fix the reported line; the file was not changed |
| `Error: 'just' binary not found` | `just` is not installed | install it; do not skip the hook |

## Rules

- This skill runs no scripts and fetches nothing; it tells you which command or API to use.
- Read the README before you change how the project is used; the repo's own rules for agents are in AGENTS.md.
