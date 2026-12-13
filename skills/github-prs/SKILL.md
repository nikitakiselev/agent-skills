---
name: github-prs
description: >-
  Use when starting or finishing a GitHub development task under the issue branch convention, including choosing a
  branch, preparing Conventional Commits, or opening and updating a pull request into main.
---

# Following the GitHub workflow

Do development work on a branch named `issue/SHORT-FEATURE-NAME`. Bring every change into `main` through a GitHub pull
request. Keep `main` free of direct development commits and pushes.

## Start the work

1. Inspect the current branch, working tree, and existing PRs for the task. Reuse its existing work branch or PR.
   For new work, use a short lowercase, hyphen-separated name after `issue/`, such as `issue/add-release-checks`.
   Link an existing issue when relevant. The branch prefix also applies to work without a tracking issue.
2. Base a new branch on the latest available remote `main`, or on the project's explicitly configured base branch.
   Preserve existing local edits. If changes are already present on a stale or unrelated branch, isolate and transfer
   only the task's changes to the work branch. Use a separate worktree when it helps preserve the original checkout
   and staging area.
3. Keep the diff focused. Run relevant project checks, review staged changes, and use Conventional Commit messages
   such as `feat(ci): add release checks` or `docs: clarify skill installation`.
   [Conventional Commits](https://www.conventionalcommits.org/en/v1.0.0/)

## Open or update the PR

1. When asked to submit the work, push the `issue/` branch and open a PR with `main` as its base, or use the project's
   explicitly configured base. Update an existing PR for the branch if one is already open. Use a Conventional Commit
   title so squash merges can preserve the change type. Preserve any breaking-change footer in the resulting commit
   message.
2. Summarize what changed and how it was verified. Link a relevant issue when one exists. Confirm the PR's target, diff,
   and available checks. Fix actionable failures within the task and report any required checks or reviews that remain
   pending. Follow the repository's merge policy and leave the merge to the maintainer unless the user requests it.
3. Keep bot-generated PR branches, such as those created by Release Please, in the format expected by their automation.
   Use the same PR review and merge route for those branches.

For example, a README fix can use `issue/clarify-skill-installation` and the commit and PR title
`docs: clarify skill installation`. The PR targets `main`. Its body describes the wording change and records the
Markdown link and whitespace checks.

## Enforce the policy on GitHub

When asked to configure repository enforcement, inspect existing rulesets and set
**Require a pull request before merging** on `main`. Apply it to every actor expected to use a PR. Keep the
repository's review policy and require only CI checks confirmed to report for that target branch. If enforcing the
branch naming convention, scope the rule to development branches and accommodate configured bot branches.
[GitHub ruleset configuration](https://docs.github.com/en/rest/repos/rules#create-a-repository-ruleset)
