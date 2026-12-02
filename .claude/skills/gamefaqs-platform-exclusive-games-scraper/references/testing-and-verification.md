# Tests and verification

Current project: `Source/Tests/Gamefaqs Platform Exclusive Games Scraper.Tests.vbproj`, MSTest 4.5.2 net48 SDK-style, AnyCPU/Prefer32Bit false. 74 TestMethod attributes at inspected revision (not the count of expanded cases). Keep actual ProjectReference and InternalsVisibleTo; maintain strict VB and source-relative namespaces. `AssemblyAttributes.vb` opts into ClassLevel parallelization (Workers=0); methods in a class remain sequential. New shared-global-state tests must be isolated or explicitly nonparallel, with restoration in Finally.

## Current coverage and expansion

| Test files | Existing purpose |
| --- | --- |
| `ProgramTests.vb`, `Model/ExitCodesTests.vb` | Menu input and numeric codes |
| `Model/GameInfoTests.vb`, `Model/PlatformInfoTests.vb` | Model construction/properties and URL derivation |
| `Platforms/PlatformDefinitionsTests.vb` | All discovered definitions, names/slugs, URLs, filters, market IDs, constructors |
| `Platforms/PlatformBaseTests.vb` | Guards, Markdown headers/culture and Dispose |
| `Utils/GameFAQsUtilTests.vb` | Year parsing, Markdown tables/escaping/footer/order, ETA |
| `Utils/MiscUtilTests.vb` | Filename replacements/truncation, discovery, failure-page detection, SleepRandom |
| `Helpers/TestHelper.vb` | Fixtures, nonpublic reflection, WindowsOnly category |

- Tests must run offline. Existing tests do not exercise live collection or full store classification. Extract a pure parser/classifier or inject a fake transport if requested; use minimal synthetic HTML/JSON for valid/empty/malformed/denied/partial data; test canceled releases, localized aliases, canonical title, compilation/store intersections, identical titles with distinct URIs, and absence of false exclusives on incomplete pages. Do not claim real scraping validated by these fixtures.
- Test the four historical fixes by mutation/reversion only in scratch copies when appropriate; do not revert the user's worktree. Ensure no test calls PrintErrorAndExit/Main or the real process-killing helper in-process. Use GUID-owned temporary paths for all file/archive tests, no real output tree or external service. Subprocess tests: concurrent stdout/stderr draining, deadline covers stream reads, owned child cleanup, actual exit code. Restore culture, working directory and environment on all paths. `WindowsOnly` tests exercise native path behavior; check actual conditions before running elsewhere.
- Run all tests on real Windows, including paths and native interop. Historical net8 auxiliary tests (138 reported passing; two Windows-specific methods noted as excluded in transcript) are not current net48 verification. Do not treat auxiliary compilation, Mono or a platform stub as evidence of Windows runtime behavior. Count actual runner results, not attributes; distinguish passed/failed/skipped/not executed.

## Windows verification example (PowerShell 5.1, from repo root)

Use installed Visual Studio/MSBuild, .NET Framework 4.8 targeting pack and NuGet. Detect MSBuild on PATH or via vswhere and report missing prerequisites; no unauthorized tool installs or dependency migrations. AppVeyor restores and builds Release then runs dotnet test; Sonar separately passes `GenerateResourceUsePreserializedResources=false`. For a normal local build mirror AppVeyor; use the Sonar property only when reproducing that configuration. If user requests static-only, do not run these commands.

```powershell
$solution = 'Source\Gamefaqs Platform Exclusive Games Scraper.sln'
$testProject = 'Source\Tests\Gamefaqs Platform Exclusive Games Scraper.Tests.vbproj'
& nuget restore $solution
if ($LASTEXITCODE -ne 0) { throw 'NuGet restore failed.' }
& msbuild $solution /p:Configuration=Release /maxcpucount
if ($LASTEXITCODE -ne 0) { throw 'Build failed.' }
$results = Join-Path ([IO.Path]::GetTempPath()) ('GameFAQs-Tests-' + [Guid]::NewGuid().ToString('N'))
[IO.Directory]::CreateDirectory($results) | Out-Null
& dotnet test $testProject -c Release --no-build --results-directory $results --logger 'trx;LogFileName=results.trx'
$testExit = $LASTEXITCODE
$trxPath = Join-Path $results 'results.trx'
if (-not (Test-Path -LiteralPath $trxPath -PathType Leaf)) { throw "Missing TRX (exit $testExit)." }
[xml]$trx = Get-Content -LiteralPath $trxPath -Raw
$c = $trx.TestRun.ResultSummary.Counters
if ($null -eq $c) { throw 'Missing test counters.' }
$total = [int]$c.total; $executed = [int]$c.executed; $passed = [int]$c.passed
Write-Host "Total=$total Executed=$executed Passed=$passed Failed=$($c.failed) NotExecuted=$($c.notExecuted) Inconclusive=$($c.inconclusive) Exit=$testExit"
if ($testExit -ne 0 -or $total -le 0 -or $executed -ne $total -or $passed -ne $total -or [int]$c.failed -ne 0 -or [int]$c.notExecuted -ne 0 -or [int]$c.inconclusive -ne 0) { throw "Full suite not verified. See $results" }
```

A filtered run (e.g. excluding WindowsOnly) is partial, not full verification; run only on a compatible target. Never use --no-build on stale binaries or count missing TRX as success. Record actual warnings and errors, exit status, tested revision and platform. This example was prepared statically, not executed during skill creation.
