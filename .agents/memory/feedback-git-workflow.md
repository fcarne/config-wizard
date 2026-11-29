---
name: feedback-git-workflow
description: "After finishing verified work, commit, push and open a pull request without asking again"
metadata:
  node_type: memory
  type: feedback
  modified: 2026-11-29T00:00:00.000Z
---

When a change is implemented and verified, commit it, push the branch and open a pull request without asking for separate confirmation each time, unless the user says otherwise.

**Why:** the user does not want to repeat the commit, push and merge-request instruction for every change.

**How to apply:** use a gitmoji-prefixed single-line commit subject (see [[feedback-commit-messages]]). Give the pull request a single gitmoji-prefixed title and a body that summarizes the change and its verification. If GitHub CLI is not authenticated, push over SSH and ask the user to run `gh auth login` before opening the pull request.
