# maintenance

Central home for the maintenance automation shared by petrsvihlik's repositories. Each
procedure is defined once here; the repos only carry thin callers.

| Path | What it is |
|---|---|
| `repos.yml` | The repo inventory: default branch, stack, build/test commands, merge mode, gotchas. Add a repo here first. |
| `.github/workflows/dependabot-auto-merge.yml` | Reusable workflow: approves and merges non-major Dependabot PRs (`native` auto-merge mode for public repos, `after-ci` for private Free-plan repos). |
| `.github/workflows/dependabot-rebase-queue.yml` | Reusable workflow: serially asks Dependabot to rebase PRs that fell behind, escalating to recreate when the rebase is a no-op. For repos that require up-to-date branches. |
| `templates/` | The caller files to copy into a repo's `.github/workflows/`. |
| `skills/dotnet-upgrade/` | Claude procedure for retargeting a repo to a new .NET major: a retarget PR (TFMs, SDK pin, LangVersion, CI, Docker, Microsoft.* packages, breaking changes), then a separate modernize PR adopting new C#/runtime features. |
| `skills/dependency-pr-shepherd/` | Claude procedure for the scheduled dependency run: fixes what the workflows can't land, merges, reports. |

## Scheduled tasks (Claude, run on the subscription)

| Task | Skill | Schedule |
|---|---|---|
| Dependency PR shepherd | `skills/dependency-pr-shepherd` | daily |
| .NET release check | `skills/dotnet-upgrade` | weekly, Monday 19:17 Prague; opens retarget PRs only when a `stack: dotnet` repo is behind the newest GA .NET |

## Onboarding a repo

1. Add it to `repos.yml`.
2. Copy the matching caller(s) from `templates/` into `.github/workflows/` and fill in the
   placeholders (`CI_WORKFLOW_NAME`, `DEFAULT_BRANCH`).
3. Add the `AUTOMATION_PAT` secret (fine-grained PAT owned by petrsvihlik: Contents and
   Pull requests read/write on the repo) under **Settings → Secrets and variables →
   Actions**. Public (`native`) repos also need it under **Dependabot** on the same page,
   because runs triggered by Dependabot on `pull_request` only see Dependabot secrets.
   Personal accounts have no shared secrets, so this is per repo.
4. Public repos: enable **Allow auto-merge** in the repo settings.

## Versioning

Callers track `@main`, so a merge here takes effect in every repo on its next run. Keep
input changes backward compatible; if one can't be, publish a tag and pin the callers to it.
