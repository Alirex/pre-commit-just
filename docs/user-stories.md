# User stories: pre-commit-just

Reviewed against the code on 2026-11-28.

One entry per goal a person or agent reaches with pre-commit-just, the Given/When/Then lines that confirm it, and the
test that proves it. Status: `built` (every line names a test that exists), `partial`, `planned`, `gap`.

The tests named below are numbered cases in `tests/test.sh`, named by their comment line. `dossier check` finds tests only by function name in test files, so these entries say `partial` until it reads shell test cases.

## Index

| Id | Goal | Actor | Status |
| --- | --- | --- | --- |
| US-1 | keep every justfile formatted on commit | developer using just | partial |
| US-2 | see why the hook failed | developer using just | partial |

## US-1: keep every justfile formatted on commit

```yaml
schema: 1
id: US-1
actor: developer using just
goal: keep every justfile formatted on commit
why: so that diffs show changes, not whitespace
status: partial
accept:
  - gwt: Given several just files, when the hook runs, then each is formatted.
    test: Several files, including a space in the path and a module
  - gwt: Given formatted files, when the hook runs again, then nothing changes.
    test: A second run changes nothing
proof:
  cmd: tests/test.sh
```

## US-2: see why the hook failed

```yaml
schema: 1
id: US-2
actor: developer using just
goal: see why the hook failed
why: so that a broken file or a missing tool is fixed at once
status: partial
accept:
  - gwt: Given a file that does not parse, when the hook runs, then it fails and leaves the file alone.
    test: A file that does not parse fails and is left alone
  - gwt: Given no just on PATH, when the hook runs, then it fails with a message.
    test: No `just` on PATH fails with a message
proof:
  cmd: tests/test.sh
```

## Retired

None.
