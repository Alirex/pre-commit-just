# Brand book: pre-commit-just

Name: `pre-commit-just`. Tagline: "Justfiles, formatted on commit." The name, colours, fonts and marks are one source,
[brand/brand.yaml](../brand/brand.yaml), with the master SVGs in [brand/masters/](../brand/masters/); this page is the
prose around them. The name follows the pre-commit hook convention `pre-commit-<tool>`; there is no package to publish.

## Mission

Run `just --fmt` on every justfile and just module in a commit, with one hook line.

## Vision

No justfile in a repo that uses the hook is ever out of format, and nobody has to think about it.

## Audience

Developers who use just as their task runner and pre-commit or prek as their hook runner. Second: AI agents that set up hooks in a repo and need the exact config lines.

## Values

1. **Let just decide.** The format is `just --fmt`; the hook adds no rules of its own.
2. **Leave good files alone.** A file that needs no change is not touched; a broken file fails with just's error.
3. **Runs anywhere.** Plain bash 3.2, Linux and macOS, pre-commit and prek.

## Voice

Plain and exact: say what the tool does to which file, with the command that shows it. No marketing words.

| Do | Do not |
| --- | --- |
| Write "the hook runs `just --fmt` on `*.just` files" | Write "beautifies your build scripts" |
| Keep the name in code type: `pre-commit-just` | Capitalise it, translate it or add a logo-style suffix |

## Logo rules

The mark is three aligned lines with a check in the ink colour, with one dot in the accent colour. Use it as supplied, on the paper
colour or a calm background; keep a quarter of its width free on every side; 16 px is the smallest size (use the small
mark there). Do not stretch, rotate, recolour or add effects. The artwork is CC-BY-4.0; a fork uses its own name and
mark.
