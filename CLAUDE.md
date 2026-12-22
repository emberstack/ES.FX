# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Documentation (read first)

The authoritative, maintained documentation lives in **[`docs/`](docs/index.md)** — portable, SDK-style
Markdown. Use it as the source of truth for architecture and usage instead of duplicating it here:

- **Getting started / quickstart** → [`docs/getting-started/`](docs/getting-started/index.md)
- **Patterns & contributor rules** (Result/Problem, primitives, hosting, conventions, testing, *creating a
  library*) → [`docs/development/`](docs/development/index.md)
- **Additions** (one-per-dependency helpers) → [`docs/additions/`](docs/additions/index.md)
- **Ignite & Sparks** (the bootstrap, configuration model, per-Spark reference, *creating a Spark*) →
  [`docs/ignite/`](docs/ignite/index.md)
- **Feature libraries** (Transactional Outbox, Migrations, Zendesk API client, Hermes Agent API client) → [`docs/libraries/`](docs/libraries/index.md)

> **Keep the docs in sync.** `docs/` is a first-class deliverable, not an afterthought. When you add,
> change, or remove a public API, package, Spark, or convention, update the matching `docs/` page **in the
> same change**. Treat documentation drift as a bug. Prefer linking to a docs page over repeating its
> content in this file or in code comments.

## Project Overview

ES.FX (EmberStack Framework) is a collection of reusable .NET extensions and application frameworks published
as NuGet packages under the `ES.FX.*` namespace. The flagship is **Ignite**, an opinionated, "just add water"
application bootstrap (OpenTelemetry, health checks, resilience, service integrations).

All library projects target **.NET 10** (`net10.0`). Nearly every project in `src/` builds a NuGet package;
the exception is `ES.FX.Zendesk.MCP.Host`, a deployable ASP.NET Core MCP-server host (Docker-targeted) that
opts out with `GeneratePackageOnBuild=false` / `IsPackable=false`. `tests/` and `playground/` are never
published.

## Commands

The solution uses the newer XML-based `.slnx` format (`ES.FX.slnx`) — there is no `.sln`. Recent `dotnet`
SDKs pick it up automatically at the repo root.

```bash
# Build (packages for ES.FX.* are produced automatically into .artifacts/nuget)
dotnet build
dotnet build --configuration Release

# Test — functional tests need Docker running (Testcontainers spins up real services).
# dotnet test runs in Microsoft.Testing.Platform mode (global.json): no VSTest --filter/--logger/--collect.
dotnet test --verbosity normal
dotnet test --project tests/ES.FX.Tests/ES.FX.Tests.csproj                                    # one project
dotnet test --project tests/ES.FX.Tests/ES.FX.Tests.csproj --filter-class "*.ClassName"       # one class
dotnet test --project tests/ES.FX.Tests/ES.FX.Tests.csproj --filter-method "*.Class.Method"   # one test
dotnet test --output Detailed

dotnet format          # apply formatting/style fixes
dotnet clean
```

Test results are written as TRX to `.artifacts/TestResults/`; NuGet packages to `.artifacts/nuget/`.

### Running the playground
```bash
dotnet run --project playground/Playground.Microservice.Api.Host      # ASP.NET API host
dotnet run --project playground/Playground.Microservice.Worker.Host    # background worker host
dotnet run --project playground/Playground.SimpleConsole               # minimal console
```

## Architecture (orientation — see `docs/` for depth)

Five independently consumable layers; dependencies point downward only:

1. **ES.FX** — framework-agnostic core primitives (`Result`/`Problem`, `Optional<T>`, `DurationValue`,
   `ValueRange`, BCL-style extensions). → [`docs/development/`](docs/development/index.md)
2. **ES.FX.Additions.\*** — focused, low-opinion helpers; each augments exactly one third-party dependency.
   → [`docs/additions/`](docs/additions/index.md)
3. **ES.FX.Hosting** — `ProgramEntry`/`ProgramEntryBuilder` wrap `Main` with structured startup, error
   handling, and graceful shutdown. → [`docs/development/hosting.md`](docs/development/hosting.md)
4. **ES.FX.Ignite** (+ `ES.FX.Ignite.Spark` base + the `ES.FX.Ignite.{Provider}` **Sparks**) — the
   opinionated bootstrap. → [`docs/ignite/`](docs/ignite/index.md)
5. **Feature libraries** — Transactional Outbox, Migrations, the Zendesk API client, and the Hermes
   Agent API client, usable without Ignite. → [`docs/libraries/`](docs/libraries/index.md)

Ignite activates in **two phases**: `builder.Ignite(...)` on `IHostApplicationBuilder` (pre-build), then
`app.Ignite()` on `IHost` (post-build). A **Spark** plugs a service into Ignite (config binding, DI
registration, health checks, OpenTelemetry) and follows a fixed shape — study
`src/ES.FX.Ignite.StackExchange.Redis/` as the canonical example. Full model and per-Spark reference:
[`docs/ignite/`](docs/ignite/index.md) and [`docs/ignite/creating-a-spark.md`](docs/ignite/creating-a-spark.md).

A newer Zendesk vertical spans the layers: `ES.FX.Zendesk` (typed Zendesk API client,
[`docs/libraries/zendesk-client.md`](docs/libraries/zendesk-client.md)), `ES.FX.Ignite.Zendesk` (its Spark,
[`docs/ignite/sparks/zendesk.md`](docs/ignite/sparks/zendesk.md)), and `ES.FX.Zendesk.MCP.Host` (the
deployable MCP server app exposing the client as 215 read/write MCP tools,
[`docs/libraries/zendesk-mcp-server.md`](docs/libraries/zendesk-mcp-server.md); its MCP wiring is
host-inline — there is no MCP Spark package).

A NousResearch Hermes Agent vertical follows the same pattern (client + Spark, no MCP host):
`ES.FX.NousResearch.HermesAgent` (typed Hermes Agent API client,
[`docs/libraries/hermes-agent-client.md`](docs/libraries/hermes-agent-client.md)) and
`ES.FX.Ignite.NousResearch.HermesAgent` (its Spark,
[`docs/ignite/sparks/hermes-agent.md`](docs/ignite/sparks/hermes-agent.md)).

## Conventions & Build Configuration

Global settings live in `Directory.Build.props` and apply to every project:
- **Warnings are errors** (`TreatWarningsAsErrors=true`), nullable + implicit usings enabled, XML docs
  generated, debug symbols embedded.
- `ES.FX.*` non-test projects **auto-pack on build** (`GeneratePackageOnBuild=true`) into `.artifacts/nuget`;
  they embed `README.md` and `package.icon.png`, MIT-licensed, `JetBrains.Annotations` referenced privately.
  Host apps opt out by setting `GeneratePackageOnBuild=false` in their `.csproj`.
- Test projects (name contains `.Tests`, including `.Tests.SUT`) are excluded from packing and from code
  coverage, and write per-project xUnit TRX reports (via `TestingPlatformCommandLineArguments`).
- **Central Package Management**: all versions are pinned in `Directory.Packages.props`
  (`ManagePackageVersionsCentrally=true`). Add/bump versions there, never inline in a `.csproj`.

Naming:
- Namespaces mirror folders: `ES.FX.{Component}.{SubComponent}`.
- Sparks: package `ES.FX.Ignite.{Provider}`, classes `{Service}Spark` / `{Service}SparkOptions` /
  `{Service}SparkSettings` / `{Service}HostingExtensions`. See
  [`docs/ignite/creating-a-spark.md`](docs/ignite/creating-a-spark.md).
- Tests: `{Project}.Tests`; integration hosts under test are `{Project}.Tests.SUT`; fixtures are
  `{Service}Fixture`.

## Testing

- **xUnit v3** (`xunit.v3`) on **Microsoft.Testing.Platform** (`global.json` opts `dotnet test` into MTP
  mode), Moq.
- Functional tests use **Testcontainers** and require a running Docker engine: MsSql, Redis, PostgreSQL,
  MariaDB. Shared fixtures live in `tests/ES.FX.Shared.{Service}.Tests`. These are plain class libraries
  (`xunit.v3.extensibility.core`, no `IsTestProject`), because MTP fails a test app that runs zero tests.
- `SqlServerContainerFixture` is an **assembly** fixture (`[assembly: AssemblyFixture(...)]`); tests needing
  a clean database call `CreateDatabaseAsync`. Never call a fixture's `InitializeAsync()` from a test, because
  each call starts another container.
- `.SUT` projects are real hosts (ASP.NET etc.) started via `Microsoft.AspNetCore.Mvc.Testing` for
  end-to-end coverage of a Spark. `ES.FX.Hosting.Tests.SUT` is a console app run as a child process: never
  signal the test process itself (MTP aborts the session on SIGINT). Details:
  [`docs/development/testing.md`](docs/development/testing.md).

## CI/CD

`.github/workflows/pipeline.yaml` (single pipeline, all branches, per-branch concurrency cancel):
- Installs .NET `10.x` and **GitVersion 7.0.x** (pinned to match `gittools/actions` v5, which supports only
  `>=7.0.0 <7.1.0`; bump them together); `dorny/paths-filter` skips the build when only non-source paths
  change (docs-only changes don't build).
- `build` is the `main` ruleset's required check. GitHub treats a *skipped* required check as passing, so
  `build` also runs, and fails, when `discovery` fails. Keep that `if:` guard when editing the job.
- Versioning via `GitVersion.yaml` (GitVersion 7 nested `calculation:`/`output:` layout): tag prefix `v`,
  commit-message bumps (`+semver: major|minor|patch`); `main` defaults to a **patch** increment per merge,
  other branches produce prerelease versions labeled by branch.
- `main` builds `Release`; all other branches build `Debug`.
- **Publishing**: any direct branch push (not PRs, not Dependabot) that touches source pushes the built
  packages to **GitHub Packages** — so pushing a feature branch publishes prerelease packages. `main`
  additionally publishes to **NuGet.org** and cuts a GitHub release (`v{semver}`). The NuGet.org push uses
  **trusted publishing** (OIDC via `NuGet/login`, `release` environment, `id-token: write`) — there is no
  NuGet.org API key secret; the nuget.org policy is bound to the workflow file name `pipeline.yaml`.
- Dependabot: `.github/dependabot.yaml` groups all NuGet + GitHub Actions bumps into one daily batch;
  `.github/workflows/dependabot.auto.yaml` auto-approves and squash-auto-merges Dependabot PRs once checks
  pass. Stale issues are handled by `stale.yaml`. `Microsoft.Extensions.*` / `Microsoft.AspNetCore.*` /
  `Microsoft.EntityFrameworkCore*` major bumps are ignored, keeping them on the target .NET major (10.x), and
  `OpenTelemetry*` is held below 1.21 (it pulls the .NET 11 `System.Diagnostics.DiagnosticSource`); see
  [`docs/development/conventions.md`](docs/development/conventions.md#net-versioned-packages-follow-the-target-framework).
