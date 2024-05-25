# Description

This page contains information about the merging a pull request automatically into the main branch. Auto-merge prevents you from waiting around for requirements to be met, so you can move on to other tasks.

Read [this documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request#about-auto-merge) to learn more.

# Enabling auto-merge

To enable auto-merge to `main` branch, we should protect `main` branch so that our pull request can't be merged immediately. See [this documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/incorporating-changes-from-a-pull-request/automatically-merging-a-pull-request#enabling-auto-merge).

## Managing protection rule for `main` branch

To protect `main` branch, we need create a branch protection rule for `main` branch. See [this documentation](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/managing-a-branch-protection-rule#creating-a-branch-protection-rule).

We've already configured a branch protection rule for `main` branch. Here is what we did:

- Checking `Require status checks to pass before merging`
- In `Status check that are required` we added `check (1.10, ubuntu-latest x64)` that [corresponds to this workflow](https://github.com/tensor4all/T4ARegistry/blob/8c2ab93b05564096b347d61f23e09c911846ad45/.github/workflows/registry-consistency-ci.yml#L15-L29)
