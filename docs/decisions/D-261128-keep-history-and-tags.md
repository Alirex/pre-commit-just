---
id: D-261128-keep-history-and-tags
status: accepted
date: 2026-11-28
reopen_when: a credential is found in the history, or the hook moves to a new repository for another reason
---

# Keep a contributor's address in the history; no second rewrite

## Context

The public-repo standard asks for a history without personal or third-party e-mail addresses. The maintainer's own address was replaced by a rewrite on 2026-11-28 (see CHANGELOG.md); the check still fails on one address: an outside contributor's, on a merged pull request. The repository is public, and many repositories pin its tags in their `.pre-commit-config.yaml` `rev`. A second rewrite would again change every commit and move every tag those configs point at, and would take the credit off the contributor's commit.

## Drivers

- existing hook configs keep working
- a contributor's credit stays on their commit
- the history check of the standard

## Considered options

| Option | Fits the drivers | Cost | Hard to undo | Evidence |
| --- | --- | --- | --- | --- |
| **keep the history** (chosen) | configs: yes; check: no, an exception | none | no | the check output |
| rewrite the history | configs pinned by tag break or silently change | every user | yes | the check output |
| fresh repository under the same name | tags gone | every user | yes | the standard's fresh-repo steps |

## Decision

In the context of a public hook repository pinned by tag in many configs, facing a history check that flags a contributor's address, we chose to keep the history over a rewrite, to achieve configs that keep working and credit that stays, accepting that the `emails` check reports it until it has an exception list.

## Consequences

- Good: no config changes; released tags keep their commits.
- Bad: the public-ready check fails on `emails` for this repository.

## Confirmation

Review only: the public-ready check reports the address; this record is the reason.

## Sources

- Public-repo standard, history rules and the fresh-repo steps
