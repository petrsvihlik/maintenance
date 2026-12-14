---
name: dotnet-upgrade
description: Retarget a .NET repository to a newer .NET major version (TFMs, SDK pin, LangVersion, CI, Docker, Microsoft.* packages), then adopt new C# and runtime features in a separate PR. Use for "upgrade to .NET N", "retarget", or when the weekly .NET release check finds a repo behind.
---

# .NET upgrade

Two PRs per repo, in order. Never mix them.

1. **Retarget PR**: the mechanical bump, build and tests green. Title: `Retarget to .NET <N>`.
2. **Modernize PR**: opened after the retarget PR merges. Adopts new language/runtime features. Title: `Adopt .NET <N> / C# <L> features`.

## 0. Decide the target

- Read `https://raw.githubusercontent.com/dotnet/core/main/release-notes/releases-index.json`.
  The target is the newest channel whose `support-phase` is `active` (GA). Both LTS and STS count.
  Previews (`support-phase: preview` / `go-live`) are only used when the repo's `repos.yml` entry sets `dotnet: {previews: true}`.
- Current target = highest `netX.Y` TFM in the repo. If it already equals the target, stop: nothing to do.
- Note the channel's `latest-sdk` (for the CI/global.json pin) and the C# version that ships with it
  (find it on "What's new in C# <L>" on learn.microsoft.com; use the Microsoft Learn MCP tools when available).

## 1. Inventory every place a version lives

Search the whole repo, not just `src/`:

- `TargetFramework` / `TargetFrameworks` in `*.csproj`, `*.fsproj`, `Directory.Build.props`, `*.props`, `*.targets`.
  Keep non-`netX` targets (e.g. `netstandard2.0`, `net48`) untouched; only replace the `netX.Y` entry.
  Multi-targeting that deliberately keeps an older `netX` (a library supporting N-1) stays: add the new TFM rather than replacing it if the repo already multi-targets several `netX` versions.
- `global.json` `sdk.version`.
- `LangVersion` pins (a numeric pin must be bumped; `latest`/`preview`/unset need nothing).
- CI: `actions/setup-dotnet` `dotnet-version:` values, composite actions under `.github/actions/`, Azure Pipelines `UseDotNet@2`, any `DOTNET_VERSION` env.
- `Dockerfile*`, compose files, devcontainer: `mcr.microsoft.com/dotnet/{sdk,aspnet,runtime,runtime-deps}:<X.Y>` tags.
- `.vscode/launch.json`, `tasks.json`, scripts, READMEs and docs mentioning `netX.Y` or ".NET X" as the supported version.
- `PackageReference`s whose major tracks the runtime: `Microsoft.Extensions.*`, `Microsoft.AspNetCore.*`, `Microsoft.EntityFrameworkCore.*`, `System.*` OOB packages, `Microsoft.NET.Sdk.*` workloads, Aspire (`Aspire.*`, `Aspire.AppHost.Sdk`). Respect central package management (`Directory.Packages.props`).
- Repo-level notes (`CLAUDE.md`, `AGENTS.md`, `CONTRIBUTING.md`) that state the target framework: update them in the same PR.

Read the repo's `dotnet.keep` list in `repos.yml` first: those pins stay. Some repos also keep an older SDK/runtime on purpose (e.g. a tool that only runs on N-1). Read the comments and CLAUDE.md around a pin before changing it; when a pin is documented as intentional, leave it and say so in the PR body.

## 2. Normalize while you're there (once per repo)

So the next upgrade is a two-line change:

- One `Directory.Build.props` at the root holds `TargetFramework` (plus `ImplicitUsings`/`Nullable` if every project shares them); remove the duplicates from the `.csproj` files.
- `global.json` pins the SDK: `{"sdk": {"version": "<N>.0.100", "rollForward": "latestFeature", "allowPrerelease": false}}`.
- CI installs from it: `actions/setup-dotnet` with `global-json-file: global.json` instead of a hardcoded `dotnet-version`.

Skip any of these the repo already does differently on purpose.

## 3. Check breaking changes

- Read "Breaking changes in .NET <N>" on learn.microsoft.com and the ASP.NET Core / EF Core migration pages if the repo uses them.
- Grep the repo for every API/behavior listed that could apply; fix each hit in the retarget PR.
- Obsoletions that surface as new warnings: fix them if the repo treats warnings as errors; otherwise list them in the PR body for the modernize PR.

## 4. Build and test

- `dotnet restore && dotnet build -warnaserror` (respect the repo's own commands from CLAUDE.md/README/CI) and `dotnet test`.
- If the .NET SDK can't be installed in the session (network policy), say so in the PR body and use the PR's CI as the build check. Wait for CI and fix failures before reporting the PR as ready.

## 5. Open the retarget PR

- Branch from the default branch; one commit is fine.
- PR body: old → new TFM, SDK pin, every file category touched, breaking changes checked (with the ones that applied), anything intentionally left on the old version and why.
- Watch CI until green.

## 6. Modernize PR (after the retarget merges)

Goal: use what the new version offers where it is a clear net win, not churn.

- Read "What's new in C# <L>" and "What's new in .NET <N>" (runtime, libraries, ASP.NET Core, SDK).
- For each feature, search for code it simplifies or speeds up. Good candidates: new collection/LINQ APIs replacing hand-rolled loops, new language features removing boilerplate, new analyzers' code fixes (`dotnet format analyzers --severity info` with the new SDK), obsolete API replacements, performance features (e.g. new `Span`/`SearchValues`-style APIs) on hot paths.
- Raise `AnalysisLevel` to the new version if the repo pins it.
- Keep each change behavior-preserving; tests must stay green. Skip public API changes in packaged libraries unless they are additive.
- PR body groups changes by feature with one before/after example each.

## Fleet runs

When run by the scheduled check, iterate over `repos.yml` entries with `stack: dotnet` (skip any with `dotnet: {skip: true}`), run steps 0–5 per repo, and report a table: repo, from → to, PR link, CI state. Never merge; the owner merges.
