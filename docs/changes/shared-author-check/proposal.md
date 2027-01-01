---
adr: "docs/decisions/SKEL-0001 Version-Independent Model Attribution.md"
status: proposed
decisions: ["Version-Independent Model Attribution"]
---

# Shared author check

## Why

SKEL-0001 lets a new model version commit without a policy edit, but only under a `nexus.local` address. Sessions now commit with the GitHub address of one machine account. The check accepts that address for listed models only. So every new model needs the same edit in every repository, and the copies already spell one model in two ways.

A list of models adds no protection. The check never proves which model ran.

## What Changes

- An `authors:` entry named `Any Model (*)` accepts every model on one GitHub machine account.
- The pull request check runs from seer, with the author list that seer keeps. The `authors.yaml` of a repository adds its own people and bots.
- The check before a push reads both lists too. Without a network it uses the list of the repository alone.
- `author-identity.py resolve` writes the machine account address when the policy names one.

## Capabilities

### Modified Capabilities

- `attribution-check-enforcement`: where the trusted lists come from.
- `commit-author-attribution`: the rule for a machine account.

## Impact

- Seer must have its `authorship.yaml` workflow on `main` before this change merges.
- Repositories take the change through their next template update. Until then their own check still needs one entry per model.
- A mistake in the seer list affects every repository that calls it.
- SKEL-0007 takes the checker and the policy from the pull request base. The checker and the shared list now come from seer, and a pull request still cannot change them.
- Archive `skeleton-adoption-fixes` before this change, because both modify one requirement.
- Older checkers and the current Rune release can read a list that has the new entry. They ignore the rule.
