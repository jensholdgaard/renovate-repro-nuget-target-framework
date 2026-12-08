# Renovate reproduction: NuGet updates ignore the project's target framework

Reproduction for [renovatebot/renovate discussion #48032](https://github.com/renovatebot/renovate/discussions/48032).

## Current behavior

`App.csproj` targets `net10.0` and references `Microsoft.AspNetCore.OpenApi` `10.0.0`.
Renovate proposes `11.0.0`, even with `constraintsFiltering: strict`.
That release only supports `net11.0`, so the build fails.

## Expected behavior

With `constraintsFiltering: strict`, Renovate proposes the latest `10.0.x` release, which supports `net10.0`, and skips `11.0.0`.
