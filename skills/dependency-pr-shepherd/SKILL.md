---
name: dependency-pr-shepherd
description: Sweep every repo in repos.yml for open dependency-bump PRs (Dependabot, Renovate), unstick or fix the ones the auto-merge workflows can't land, merge what is safe, and report. Use for the scheduled dependency run or when asked to "go through the dependency PRs".
---

# Dependency PR shepherd

The reusable workflows in this repo (`dependabot-auto-merge.yml`, `dependabot-rebase-queue.yml`)
land green minor/patch PRs on their own. This procedure handles everything they leave behind.
Read `repos.yml` first: it lists the repos, how each one merges, its build/test commands and
its gotchas. Repo `notes` and each repo's own CLAUDE.md override anything here.

## Run modes

- **act** (default): do the fixes and merges below. rocky gave standing permission on
  2026-12-31 to merge green PRs and clean fixes without asking, within the rules below.
  Bring rocky only decisions with a real trade-off.
- **report** (only when the prompt asks for it): inspect and diagnose, change nothing,
  write the report.

## 1. Collect

For every repo with `merge_mode` other than `manual` (still *report* on `manual` repos):

- `gh api "repos/OWNER/REPO/pulls?state=open&per_page=100"`; keep PRs authored by
  `dependabot[bot]` or `renovate[bot]`.
- For each: head SHA, `mergeable` / `mergeable_state` (fetch the single PR; the list omits
  them), check runs and statuses on the head SHA, reviews, auto-merge state, age, comments
  from the auto-merge workflow ("Major version update ...").
- Also check the default branch's latest CI result: a red default branch makes every PR red,
  so report that first and don't "fix" PRs for it.

## 2. Classify each PR

| State | Meaning | Action (act mode) |
|---|---|---|
| **in-flight** | auto-merge on (or after-ci repo) and checks pending, or opened < 6 h ago | Leave it. |
| **green-stuck** | all checks green but still open > 6 h | Find why: missing approval, behind base, auto-merge never enabled (caller workflow failed to start), queue wedged. Fix the cause (approve; if behind base, update the branch with `gh api -X PUT repos/OWNER/REPO/pulls/N/update-branch` and wait for CI), then merge with squash. |
| **conflicting** | `mergeable == false` | Dependabot normally rebases these itself. If still conflicting after a day, redo the bump on a new branch as in step 3.4. |
| **red** | a required check failed | Go to step 3. |
| **major** | major bump, not allowed to auto-merge | Go to step 3, but only merge if `allow_major: true` for that repo. |
| **superseded** | a newer PR bumps the same package | Close it with a one-line comment. |

Cloud sessions can't post `@dependabot` commands: a safety filter defuses them in the comment.
Don't try to get around it; only the rebase queue workflow sends them.

Never merge with a failing or missing required check, never bypass branch protection with
admin rights, never force-push a branch you didn't create, never disable or skip tests.

## 3. Fix a red or major PR

1. Clone the repo, check out the PR branch, read the failing job's log
   (`gh run view --log-failed` is not reachable from cloud sessions; use the check run's
   output and annotations, or reproduce locally with the repo's `build` / `test` commands).
2. Read the dependency's release notes / changelog for the versions crossed.
3. Make the minimal change that makes it build and pass: API renames, new analyzer
   warnings (warnings are errors in .NET repos), lock-file regeneration, config changes.
   Keep the repo's own conventions (CLAUDE.md, code style).
4. Push the fix on a new branch `deps/fix-<pr-number>` based on the PR branch and open a PR
   that supersedes the bot PR (link it; close the bot PR when yours merges). Don't push to
   the Dependabot branch: Dependabot stops maintaining a branch someone else pushed to.
5. Wait for CI. Merge when every required check is green and the change is non-major, or
   major with `allow_major: true`. Otherwise leave it ready for review and say why.
6. If it can't be fixed within reason (needs a design decision, or upstream is broken),
   leave a short comment on the bot PR with the diagnosis and add a Dependabot ignore only
   if rocky has asked for one.

## 4. Drift check

Flag repos where the following holds. In act mode, also fix it with a PR when the fix is
small and has one obvious answer, and merge that PR once its checks are green:
- `.github/dependabot.yml` is missing, has no `cooldown` (7 days is the convention), or
  doesn't group minor/patch updates.
- the caller workflows from `templates/` are missing or point at something other than
  `petrsvihlik/maintenance/...@main`.
- a caller's workflow runs ended in `startup_failure` (usually an action-policy or YAML
  problem; the PRs then never get auto-merge). Public repos must trigger on `pull_request`:
  GitHub blocks `pull_request_target` there unless the repo has an Actions policy allowing
  it (WopiHost has one).

## 5. Report

End with one summary, newest first, grouped by repo:

- Merged (PR link, package, from → to)
- Fixed and merged / fix PR open (links)
- Needs rocky (link + one line why)
- Drift findings

Post it as a comment on the pinned issue "Dependency health" in petrsvihlik/maintenance
(create it if missing), and return the same summary as the session's final message. If
nothing needed attention, say so in one line.
