# Contributing

## Branching

- `main` is the integration branch. Create branches from `github/main` and
  merge them into `main` through pull requests.
- Name branches `<category>/<slug>`, for example `feature/branching-strategy-doc`.
  Categories such as `feature`, `bugfix`, and `spike` are defined in the
  [branch naming guide](https://github.com/reedable/reedable/blob/main/docs/development/story-workflow.md#story-branch-and-worktree-names).
  A story branch uses the story's category and slug.
- Pushing to `main` starts the deployment workflows in `.github/workflows/`.

## Worktrees

Linked checkouts follow the
[Git worktree conventions](https://github.com/reedable/reedable/blob/main/docs/git/git-worktrees.md).
