# AGENTS.md

<!-- issue-rule:start -->
## Issue rule: no work without an issue

This block is a pinned copy from `github-agent-execution-protocol` (`docs/issue-rule.md`). Change it there, not here.

1. **Before the first edit**, find the open GitHub issue whose scope covers the work. This applies to every feature, fix, refactor, review finding and problem noticed along the way.
2. **If none covers it, create one first**, with the outcome, the scope and how it will be checked. Creating this issue needs no further approval. Never write the issue after the work to satisfy the rule.
3. **If the work belongs to a parent issue**, create a sub-issue for this task and use that one.
4. **Every pull request links its issue** in the description: `Closes #123` when it finishes the issue, `Part of #123` when more pull requests follow. A plain mention is not a link.
5. **The only exceptions** are dependency-update bots, and small docs fixes or paths listed in `.github/issue-rule.json`; those pull requests say `No issue: <reason>`. Agent rules and workflows always need an issue.
6. **A red `issue-rule` check is a stop**, even where GitHub allows the merge. Fix the link; never weaken the check to pass it.

`close_issue_at` in `.github/issue-rule.json` says when the issue closes: `merge`, or `done` when the board closes it after the last step.

This rule approves creating issues only. Pushing, merging, publishing and deleting still follow this repository's other rules.
<!-- issue-rule:end -->
