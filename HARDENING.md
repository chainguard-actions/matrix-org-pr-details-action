<!-- markdownlint-disable -->

# Hardening Report: matrix-org--pr-details-action/v1.1

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **matrix-org--pr-details-action/v1.1** was hardened automatically. 1 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### unpinned-uses (severity: high)

action.yml uses a mutable tag reference instead of a full 40-character commit SHA: `uses: actions/github-script@v5`. Pin it to a commit SHA (with a version comment).

Locations:

- `action.yml:30`

## Iteration Notes

### Iteration 1

**Fixes applied:** unpinned-uses

**Notes:**

Pinned actions/github-script@v5 to 211cb3fefb35a799baa5156f9321bb774fe56294 (# v5) in action.yml.

