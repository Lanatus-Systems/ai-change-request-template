# Branch protection for AI change requests

A written policy says "a developer decides what ships". Branch protection turns
part of that into a setting. These steps use GitHub's
[protected branch rules](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)
(or the equivalent rulesets); most Git hosts have similar options.

## Suggested rules for the default branch

1. **Require a pull request before merging.** No direct pushes to `main`.
2. **Require approvals: 1.** Raise it to 2 for the "Two developers" areas by
   giving those paths their own code owners (see below).
3. **Require review from Code Owners.** With the example
   [`.github/CODEOWNERS`](../.github/CODEOWNERS), changes under auth, billing,
   API, data, migrations, infrastructure and `.github/` need a named owner.
4. **Dismiss stale approvals when new commits are pushed.** A change made after
   the review gets reviewed again.
5. **Require status checks to pass** (build, tests, lint).
6. **Do not allow bypassing the above settings**, including for admins, unless
   your team has a written break-glass process.
7. **Restrict who can push to matching branches** to developers.

## Keep the decision with a developer

- If your Git host lets an AI reviewer's approval count toward required
  approvals, leave that off for this branch, or limit it to paths outside the
  areas a developer must decide on. An AI review can add to a developer's
  review; under this policy it doesn't replace it.
- Don't give requesters or AI tools write access to the default branch. If a
  tool lets a non-engineer approve and merge from inside it, turn that off.

## Labels

The issue form in this kit adds the label `ai-change-request`. Create that label
so you can filter these issues and see how many reach review each week.

## Checklist

- [ ] `main` requires a pull request and at least one approval
- [ ] Code owner review is required, and CODEOWNERS lists real teams
- [ ] Stale approvals are dismissed on new commits
- [ ] Status checks are required
- [ ] Bypass is off (or covered by a written break-glass process)
- [ ] AI reviewer approvals don't count toward required approvals on engineer-first paths
- [ ] The `ai-change-request` label exists
