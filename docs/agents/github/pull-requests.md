# Pull requests

- Title: a Conventional Commit subject, since the squash merge turns it into the commit on `main`.
- Body: write it with the `pr` and `writing` skills. End it with the proof from `docs/agents/verification.md`, and with `Closes #issue_number` when an issue exists.
- Open it ready for review.
- Merge when asked with `gh pr merge --squash --delete-branch`, then clean up the merged change's worktree and local branch.
