# Release process

Approach from [Publishing your first NuGet package with AppVeyor and MyGet](https://andrewlock.net/publishing-your-first-nuget-package-with-appveyor-and-myget/).

Every push to `master` builds and publishes a pre-release package to the MyGet CI feed
(`belgaard-ci`) automatically — no action needed for that. Pushing a `vX.Y.Z` tag runs
`.github/workflows/publish.yml`, which builds, tests and publishes `X.Y.Z` to nuget.org through
[Trusted Publishing](https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing), so no
long-lived API key is stored anywhere. The workflow refuses a tag that does not match the
`version:` line in `appveyor.yml`, which `Release.ps1` keeps in step. The version flows into
every `.csproj` via `$(appveyor_build_version)`.

The nuget.org side is a Trusted Publishing policy (owner `belgaard`, repository `Leantest`,
workflow `publish.yml`, no environment) at <https://www.nuget.org/account/trustedpublishing>.

To cut a release once CI is green on `master`:

```powershell
./Release.ps1 -Version 4.15.0
# review the commit and tag, then:
git push origin master --tags
```

Or do both in one step with `-Push`.

Bump the minor version for anything that changes the supported target frameworks or is
otherwise more than a fix (e.g. a .NET upgrade); patch otherwise. This mirrors past releases —
e.g. the .NET 5 → 8 upgrade bumped 4.13 → 4.14, the .NET 8 → 10 upgrade bumped 4.14 → 4.15.

Commit message convention: `Bumped to X.Y.Z`, tag `vX.Y.Z` on the same commit.

## Regenerating docs/

The `docs/` folder (GitHub Pages) is generated from the `.md`/`.cs` sources by
[LiterateCS](https://github.com/johtela/LiterateCS), a separate pass from the release itself.
LiterateCS targets .NET 6.0; run it with `DOTNET_ROLL_FORWARD=LatestMajor` set so it rolls
forward to whatever runtime is actually installed:

```powershell
$env:DOTNET_ROLL_FORWARD = "LatestMajor"
literatecs -tv -d .md -e .cs -f html -m DefaultTheme.dll -o docs -s LeanTest.sln "**.cs" "**.md"
```

Do not pass `-u`/`--updatetoc` — it dumps every discovered `.cs`/`.md` file into `TOC.yml`,
overwriting the hand-curated navigation menu.
