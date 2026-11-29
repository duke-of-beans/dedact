# DEDACT proof sheet

Compiled on 2026-11-29 from this repository at commit `d5f8960497a6daf22221b3712fac1a1c1bd2c7fc`.
Every field below is checkable from this repository. The version, file inventory, authorship, and history fields have exact git commands in "How to verify". Nothing here is sourced from outside the repository.

## At a glance

| Field | Fact |
| --- | --- |
| Asset | dedact |
| Repository contents | Two files: `README.md` and `BACKLOG.md`. Documentation only. |
| Version | No published version. No git tags exist. Current revision is `d5f8960`. |
| Commits | 3, from 2026-08-09 to 2026-09-16, all by DK. |
| Last commit | 2026-09-16, `d5f8960`, "Voice pass: hyphens as connective punctuation, not em-dashes" |
| Tests | 0 test files, 0 test cases, no test runner, no CI configuration. |
| Installable software | No. No package manifest, build file, entry point, or release artifact. |
| License | None declared in this repository. |

## What it does

The README describes dedact as forensic PDF analysis with four intended functions:

- de-redaction detection, meaning checking whether redaction actually removed underlying text rather than only covering it visually;
- document extraction;
- metadata analysis;
- entity resolution across a document or document set, so inconsistent names for the same person or organization can be tracked together.

That description is the only product statement in the repository. There is no implementation here to confirm it.

## What it does not do

- It does not run. This repository contains no source code, package manifest, build step, or executable.
- It makes no accuracy, performance, or benchmark claims, because it contains no measurements.
- It ships no tests or CI, so there is no test evidence in this repository.
- It has no tagged release or version number, only the commit history above.
- It has no license file, so reuse terms are not stated here.
- It has no usage guide, example input, or sample output.
- It makes no chain-of-custody or court-admissibility claim. For forensic use, the method would need independent validation outside this repository.

## Commit history

```
13a75f44a67573e905651a1aa75a757d91fc2d65  2026-08-09  docs: initial companion README
6f422540ad77dcdfbee12bc89722fe04e8c519cd  2026-08-26  docs: PLEXUS research findings — redaction leakage and forensic analysis
d5f8960497a6daf22221b3712fac1a1c1bd2c7fc  2026-09-16  Voice pass: hyphens as connective punctuation, not em-dashes
```

All three commits are authored by `DK <213939863+duke-of-beans@users.noreply.github.com>`.
The `BACKLOG.md` file contains two unchecked reading items on redaction information leakage. They are planned research, not completed work.

## Install and run

There is nothing to install. This repository is a companion README, as its first commit message says.

To inspect it, clone the repository and read the two files. No dependencies are required.

## How to verify

Run these in a clone of the repository:

```
git ls-files
git tag -l
git log --format='%H %ad %s' --date=short
git shortlog -sne --all
```

Expected results at the revision above:

- `git ls-files` lists only `BACKLOG.md` and `README.md`.
- `git tag -l` prints nothing.
- `git log` prints the three commits above.
- `git shortlog` prints one author, DK.

## What would make this sheet stronger

These are not claims about current work. They are the missing evidence a buyer would want next:

1. A tagged release with the source at that tag.
2. A test command and its exact output.
3. A license file.
4. One worked example with a sample PDF and its output.
5. A dated, reproducible benchmark or accuracy note if any performance claim is made.
