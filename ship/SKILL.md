---
name: ship
description: Commit, open, watch and merge GitHub pull requests. Group mixed changes into coherent commits and independent or stacked PRs, fix failing checks and review feedback, and merge when asked. Use before any commit, push or PR, even when only implied by other instructions, and for any part of the PR lifecycle.
---

# Ship

## Objective

Carry intentional code changes to the endpoint the user asks for, and no further:

- **Commit:** create the commits on task branches, and push them if asked.
- **Open:** create the PRs and leave them open.
- **Watch:** follow the named PRs, or the ones this task opened, through checks and reviews during the session. Push fixes for what they turn up, and leave the PRs open. On a PR the user doesn't own, report what you find and push nothing unless asked.
- **Ship / land:** merge and verify the result.

Do the prerequisite branching, committing, and corrective pushes within that scope. Never report an outcome you have not verified.

## 1. Inspect and partition

Read the repository's instructions. Inspect the current and base branches, the remote, existing PRs, the full `base...HEAD` diff, staged and unstaged changes, and untracked files. Before staging, check for credentials, generated files, and other unintended content.

The request decides which changes are in scope. A request to ship the working tree or branch covers all the finished work in it, a request that follows a task in this session covers that task's changes, and a request about an existing PR covers that PR. Leave every other change as you found it, however deliberate it looks, and ask about ownership only when the answer changes what can safely ship.

Group changes into units of behavior, not files. Keep a unit's code, tests, and docs together even across files, and separate unrelated behavior even within one file by staging selected hunks. Each commit should be reviewable and valid in the order it will land.

Choose the smallest PR graph that matches how the changes actually relate:

- **One PR** for related commits that share a purpose and can be reviewed and reverted together.
- **Independent PRs** from the same base for changes that build and test without each other.
- **Stacked PRs** only when one change needs another to compile, test, or make sense. Put foundations below consumers, and have each PR show only its own layer against its parent.

Don't split a change whose parts depend on each other just to make more PRs. If an apparently independent change turns out to rely on another, revise the graph rather than publish a misleading diff. Continue an existing PR instead of duplicating it. Share the proposed grouping in a brief progress update and proceed once the boundaries are clear.

## 2. Prepare commits and branches

Run relevant local checks for each unit, and for the integrated result where units depend on each other.

Follow the repository's conventions for commit messages, branch names, PR titles, and merge method, as shown by its instructions, settings, and recent history. Where it has none, use Conventional Commits (`feat:`, `fix:`, `chore:`, or `build:` as appropriate) for commit messages and PR titles, name branches `<type>/<short-kebab-case-description>`, for example `feat/cook-mode`, and squash-merge.

Create branches from the intended base, and child branches from their parent in a stack. When the working tree holds several groups, isolate them with a temporary index, staging branch, or worktrees. Record any pre-existing staged changes and keep their grouping, and stage chosen paths and hunks instead of everything with `git add -A`. A new branch still carries any unrelated commits from the branch it was created on, so check ancestry.

Before pushing, inspect every staged diff, every commit, and each PR's eventual `base...head` diff, and confirm that local changes outside the task are still intact.

Push only branches this task owns. No destructive resets, ordinary force pushes, or direct pushes to the base branch. If a lower-layer fix must be propagated through a published stack, confirm ownership and remote state, then use the repository's stack tooling or `--force-with-lease` on the affected task branches only. Stop if anyone else's work could be overwritten, and rerun affected checks after the rewrite.

## 3. Open the PRs

Open independent PRs against the intended base. Open a stack bottom-up, with each child targeting the branch directly below it. Use GitHub's stack features when available, or ordinary PRs with explicit parent bases when not. Confirm each diff contains only its intended unit before publishing. Use a concise title that describes the outcome, for example `fix: use the user's timezone for reminders`.

Write the shortest PR description that explains what changed and why. Include additional context only when it materially helps someone review or merge the change, such as a relevant check that could not run, a risk, or rollout steps. For a stack, link the parent PR and state the merge order.

```markdown
Fix reminders using the previous day's date after midnight by taking the date from the user's timezone.
```

## 4. Watch and repair

Monitor PRs in scope during the session. Wait for each state change with one blocking or background command, such as `gh pr checks <n> --watch --fail-fast`, rather than polling in repeated turns. Then read live PR state, failed-job logs, published reviews and comments, and all unresolved review threads, paginating as needed. On the first read, handle feedback that is already there, and ignore unpublished reviews. Checks that passed on an old SHA do not validate a new push or a changed base.

- **Feedback:** Verify it against the current code. Fix valid issues in the unit that owns them, run focused checks, commit, push, and recheck that PR and any descendants. Resolve your own or automated threads only after verifying the fix. Leave other people's threads to them unless the user authorized resolving them. Surface requests that need a human answer or renewed approval.
- **Failed checks:** Diagnose before changing code. Fix branch-caused failures at their source. Retry likely transient failures up to three times. Stop and name the exact blocker when a failure recurs with no new diagnosis or an external service is down.
- **Moving bases and stacks:** When the base moves or a lower layer changes, is rebased, or is retargeted, recheck every affected diff, check, and review state. Each remaining child must still contain only its own change. Use the repository's stack workflow if it has one. Otherwise update dependents carefully and verify their PR bases.

Keep watching pending checks and required or explicitly requested reviews until the requested endpoint is reached or only a blocker is left. While only a review is pending, wait in long background intervals, not per-minute turns. If no checks appear, give expected workflows time to register and inspect repository settings before concluding none apply. Don't treat an optional review as a merge gate.

## 5. Merge and sync

Merge only when merging is in scope. When squash-merging, use the PR title as the commit subject so the base branch gets one clearly named commit per PR. Merge independent PRs once their gates pass, and stacks from the bottom up. A stack tool may land several layers together only if every included PR is ready and each keeps its own commits on the base branch.

Immediately before each merge, freshly confirm the latest head, passing checks for that revision, valid required approvals, no actionable feedback or unresolved blocking threads, and mergeability. Then pass the SHA you checked to `gh pr merge --match-head-commit <SHA>`, so a push that lands in between stops the merge. Honor branch protections. Never self-approve or use an admin bypass. If a person must approve or a permission blocks progress, keep watching while the session can run, or report the blocker.

After each merge, verify the PR's merged state and the resulting commit on the intended base. In a stack, recheck the next child's base, diff, checks, and approvals before continuing.

Then sync local state. Fetch, fast-forward local target branches, update dependent local branches and worktrees, and move off a merged task branch onto the updated base. Delete owned merged branches once they're no longer needed. Preserve unrelated staged and unstaged changes. If a branch can't be updated safely, leave it intact and report the pending sync.

## 6. Report

Lead with the verified outcome and link any PRs. Match length to what the user needs. A clean merge may take one sentence, while several PRs in different states may warrant compact bullets or a table. Mention checks, caveats, or remaining work only when they affect the outcome, and don't restate the PR description.

For example: `Merged [#42: fix: use the user's timezone for reminders](PR URL). Tests and CI passed.`

If the endpoint leaves PRs open, report observed checks and feedback, any pending next action, and that monitoring ends with this session. If blocked, link the open PRs, name the exact gate and next action, and identify intentional local changes left untouched.
