# Renovate reproduction: NuGet updates ignore the project's target framework

Reproduction for [renovatebot/renovate discussion #48032](https://github.com/renovatebot/renovate/discussions/48032) and [renovatebot/renovate#48737](https://github.com/renovatebot/renovate/pull/48737).

`App.csproj` targets `net10.0`, and `renovate.json` sets `constraintsFiltering: strict` for NuGet.

## Current behavior

Renovate proposes `11.0.0` for every package, even with `constraintsFiltering: strict`.
For the first three packages, `11.0.0` only supports `net11.0`, so the build fails.

## Expected behavior

| Package | `11.0.0` supports | Expected update |
| --- | --- | --- |
| `Microsoft.AspNetCore.OpenApi` | `net11.0` only | Latest `10.0.x`, skip `11.0.0` |
| `Microsoft.EntityFrameworkCore` | `net11.0` only | Latest `10.0.x`, skip `11.0.0` |
| `Microsoft.AspNetCore.Components.WebAssembly` | `net11.0` only | Latest `10.0.x`, skip `11.0.0` |
| `Microsoft.Extensions.Logging` | `net10.0`, `net11.0`, .NET Standard, .NET Framework | `11.0.0` |

`Microsoft.Extensions.Logging` shows the filtering is based on which target frameworks a release supports, not on its major version.
