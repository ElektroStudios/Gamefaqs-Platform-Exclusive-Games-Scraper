---
name: gamefaqs-platform-exclusive-games-scraper
description: >-
  Maintain, review, test and extend the VB.NET GameFAQs Platform Exclusive Games Scraper: platform metadata, exclusivity classification, offline HTML parsing, Markdown and Internet shortcuts, console lifecycle, file integrity and net48 MSTest. Use for changes to this repository. Usar al corregir, revisar, probar o ampliar este scraper y sus catálogos.
---

# GameFAQs Platform Exclusive Games Scraper

Use the current repository as the authority. This is a Windows interactive console catalog generator, not a GUI, not a game downloader, and not a generic web crawler. Keep the requested scope. Respond to the user in Spanish; repository code, XML documentation, tests, messages and commit proposals in English.

## Required workflow

1. Read [coding standards](references/coding-standards.md) completely and [repository and standards](references/repository-and-standards.md) before editing. Inspect the actual worktree, project registrations, dependencies and tests; preserve uncommitted changes. Explicit user constraints and the project-specific contracts override general defaults.
2. Load relevant references: [classification and platforms](references/platforms-and-classification.md), [reports and file integrity](references/reports-and-files.md), [console and external services](references/console-and-lifecycle.md), [testing and verification](references/testing-and-verification.md), [lessons and regressions](references/lessons-and-regressions.md), [delivery and release](references/delivery-and-release.md). Read the regression reference for any behavioral change.
3. Keep data collection, classification and output separable. Use only authorized data sources; treat denial, rate limiting, challenges and missing/malformed content as explicit conditions, never as valid empty catalogs. Do not bypass access restrictions, rotate identities to defeat limits, or use live scraping as a unit test. Prefer offline synthetic fixtures and injected transport. Do not expand the historical external-service bypass behavior.
4. Identify compatibility, destructive operations, process ownership and output consumers before changes. Add focused regression tests for changed behavior; never weaken assertions to make a run green. Do not initiate live requests, kill external processes, or overwrite existing catalog files for verification.
5. Follow the actual Windows build/test configuration when permitted; obey static-only instructions. Report actual results, skips and blocked checks. Provide English commit title/body for changes when requested; do not commit, push or release without explicit authorization.

## Definition of done

- Platform discovery, URL and category integrity, classification, report ordering and output encoding remain correct; no title loss from duplicate filenames or incomplete source data.
- Preserve the 1-based selection/resume contract, natural sort and exit-code meanings. Validate only the APIs available on the actual net48 target.
- Any destructive output or process-lifecycle change demonstrates ownership, recoverability and failure handling. Existing audit candidates are not requirements to preserve bugs or authorization for unrelated changes.
- Verify the relevant tests with actual totals and record limitations; no live GameFAQs access is required. Preserve the current release policy and exact project paths.
