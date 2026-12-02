# Repository and engineering baseline

Inspected `main` at `9c9b824e71efd5ace5648357d9428201a400d279` (32 commits through the inspected revision). The supplied archive is the working source; re-check current files on every task. Version 2.0.1.0 in AssemblyInfo; Docs/CHANGELOG.md v2.0.1. The repository builds catalog tables for the separate video-game exclusivity catalog project; do not edit that other repository unless asked.

| Path | Role |
| --- | --- |
| `Source/Gamefaqs Platform Exclusive Games Scraper.sln` | Windows solution |
| `Source/Solution/Gamefaqs Platform Exclusive Games Scraper.vbproj` | Classic VB.NET console Exe, .NET Framework 4.8, AnyCPU, Prefer32Bit false |
| `Source/Solution/Program.vb` | Interactive selection and sequential orchestration |
| `Source/Solution/Model/` | IPlatform, PlatformBase, PlatformBaseWithOnlineStore, PlatformInfo, PlatformType, GameInfo, ExitCodes |
| `Source/Solution/Platforms/` | 114 platform definitions under Home/Handheld consoles, PC and other platform groups |
| `Source/Solution/Utils/GamefaqsUtil.vb` | Collection, parsing, Markdown and URL archives |
| `Source/Solution/Utils/MiscUtil.vb` | Network boundary, platform discovery, path helpers, errors |
| `Source/Solution/Helpers/`, `Win32/` | External-process and console/native interop |
| `Source/Tests/Gamefaqs Platform Exclusive Games Scraper.Tests.vbproj` | SDK-style MSTest net48, real ProjectReference to app |
| `README.md`, `Docs/CHANGELOG.md`, `appveyor.yml`, `.github/workflows/build.yml` | Documentation and CI |

- App: PackageReference HtmlAgilityPack 1.13.1 and System.Text.Json 10.0.14. No packages.config or System.Resources.Extensions in this snapshot. No reason to add either to facilitate a sandbox build. Test packages: Microsoft.NET.Test.Sdk 18.11.0, MSTest.TestAdapter and MSTest.TestFramework 4.5.2, Microsoft.NETFramework.ReferenceAssemblies 1.0.3 (private). Do not migrate to xUnit or modern .NET without authorization.
- Both projects use Option Strict On, Explicit On, Infer Off, Compare Binary. New hand-written VB follows full coding standards; preserve existing file encoding (all 142 VB files in snapshot UTF-8 BOM/CRLF), explicit Compile Include registrations in the classic app; SDK test globs. Preserve generated My Project files unless necessary. Do not add a WinForms theme, unrelated API library or modern-only API. General UI rules are conditional and normally inapplicable here.
- Preserve Friend visibility, `InternalsVisibleTo("Gamefaqs Platform Exclusive Games Scraper.Tests")`, inheritance and interfaces. Do not seal the abstract platform bases. `Platforms` is the exact reflection namespace; category folders are not namespaces. Tests use actual app types, not duplicate implementations.
- Documentation: user-facing English, existing XML and #Region formatting; no decorative dashed XML comments in new code. Natural sorting of game titles uses StrCmpLogicalW on Windows; do not silently replace it with ordinal or culture sort. Platform menu discovery currently orders by PlatformInfo.Name (not the same contract as game ordering).
