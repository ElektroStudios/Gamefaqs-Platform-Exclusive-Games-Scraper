# Historical regressions and open audit candidates

## Confirmed historical changes

Sources: supplied project conversation (74 nonblank-numbered source lines in rendered transcript), current changelog and commit `247df20a610983753c8fc4c0e1755285bd2e4d93` (v2.0.1). The conversation concerns this repository, not a different scraper. Historical assistant test claims are not independently reproduced. v2.0 added platform definitions and source validation; keep the distinction between historic source behavior and current authorized use.

| Regression | Required regression coverage |
| --- | --- |
| Store platform with no multiplatform games threw NullReferenceException | Preserve optional Genre handling in both exclusive and multiplatform compilation branches, including empty/sentinel entries; exercise pure classification with empty lists. |
| Negative menu ID accepted | 1..platformCount only, reset ByRef output on failure. |
| Exactly 255-character file name unnecessarily truncated | Strict greater-than comparison; preserve extension and ellipsis budget; reject impossible extension. |
| Optional Markdown footer split header and rows | Footer after all data rows, blank separator; test empty/nonempty footer and rows. |
| Earlier URL archive lost duplicate titles | Keep distinct URI entries with unique final names, even after truncation. |
| Test bin files accidentally included in artifact | Current AppVeyor already excludes Source/Tests/bin and Source/*.Tests/bin. Do not reapply the historical suggestion as if unresolved. |

New platforms introduced in v2.0 include Nintendo Switch 2, Oculus Quest/Meta Quest, Windows Mobile, Blackberry, BBC Micro and Commodore PET. Preserve exact registered definitions and validate metadata rather than copying platform-specific strings. Historical claim of complete catalogs is not evidence of current completeness or access permission.

## Static audit candidates (not reproduced, not permission for unrelated changes)

1. High: `CreateUrlFiles` checks collisions before `TruncateLongFilePath`; suffixes can be removed or long common prefixes collapse to the same final filename, then WriteAllText overwrites. Test final path allocation, existing files and concurrency.
2. High: ZIP generation recycles an existing archive before successful replacement and uses reused output directories; old shortcuts can remain. Program deletes the shared Output/Urls tree after ordinary platforms (and swallows cleanup errors), but not equivalently after store platforms. Use only owned staging; preserve previous valid results and unrelated files.
3. High: `UtilFlareSolverr` cleanup terminates processes by image name without ownership checks, and doesn't confirm termination. Native console callback may execute cleanup concurrently. Do not terminate an externally managed process; use an owned fake process in future tests, not an actual service.
4. High: `ScrapLastPageNumber` and other collection loops may wait forever when expected elements are absent; a genuine empty list cannot be distinguished reliably from malformed or denied content. Improve authorized-source failure/cancellation semantics, not bypass behavior. `ScrapGames` dereferences title anchor/attributes and SelectNodes results without comprehensive validation. Missing exclusivity marker can lead to false classification if document shape changed.
5. High: `SafeWindowHandle.IsInvalid` narrows HWND with ToInt32, ReleaseHandle treats DestroyWindow zero as success, and the imported return type is IntPtr rather than BOOL. Console HWND ownership is not transferred by GetConsoleWindow. Verify native signatures and borrowed handle lifetime.
6. Medium: filename conversion does not address all reserved device names, trailing dots/spaces or control characters; extended-path handling blindly strips the prefix and may mishandle UNC/relative paths. Check final directory containment and avoid reparse-point escapes. Markdown encoding/escaping is not comprehensive untrusted HTML validation.
7. Medium: repeated concatenated-list membership and store intersections may be quadratic for large catalogs. Use fixtures/measurements to confirm benefits of sets while preserving URI equality, group ordering and distinct store memberships. Compilation entries may repeat when present in multiple store lists.
8. Medium: `CalculateETA` assumes positive completed count, 100 entries/page and wall-clock progression; edge inputs can produce negative/infinite estimates or overflow. Test bounds and deterministic clock.
9. Medium: EOF in menu loop can retry indefinitely; Console.Clear/CursorVisible/ReadKey may fail under redirected input. Preserve interactive behavior and provide deliberate unattended semantics only if requested.
10. Medium: Environment.Exit can bypass deterministic cleanup and report only partial results; mutable platform collections and static transport state are not thread-safe snapshots. Preserve completed-state guards; don't introduce parallel collection without a documented concurrency design.

Reopen exact current code and tests before treating any candidate as confirmed. Keep the current project separate from other scrapers, especially crawlers with GUI session/cancellation and unrelated torrent/archive workflows. General engineering conventions transfer; their domain rules do not.
