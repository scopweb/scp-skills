# Review of blazor-Server-net10 Skill (for .NET 10.0.8 / SDK 10.0.300)

**Date of review**: 2026 (current session)  
**Skill location**: `C:\MCPs\SKILLS\blazor-Server-net10`  
**Target**: Blazor Server .NET 10.0.8 (LTS), SDK 10.0.300, C# 14, EF Core + Dapper, SQL Server  
**Reviewer**: Grok (via deep file reads, cross-skill comparison, env verification with exact SDK/runtime, compilation experiments, web searches for official confirmation)

> **Addendum (Jul 2026)**: the skill has since been updated to **.NET 10.0.10 / SDK 10.0.302** (Jul 14, 2026 servicing band — security release fixing 17 CVEs). Verified against the official `dotnet/core` release metadata and release notes: **CVE-2026-45591** (SignalR/Blazor Server MessagePack DoS) and **CVE-2026-45490** (dotnet.exe workload EoP) are confirmed as fixed in 10.0.9. The 10.0.10 release only shipped SDKs 10.0.302 and 10.0.110 — the 2xx band (10.0.204, tied to 10.0.8) received no 10.0.10 SDK. Version references below to 10.0.8 / SDK 10.0.300 reflect the state at the time of this review and are kept for traceability. The P0 fixes listed at the end were applied; the QuickGrid `RowClass` gap (P1 #7) has also been addressed.
>
> ⚠️ **Correction to the Jul 2026 addendum**: it stated that **CVE-2026-40372** was "removed because it does not appear in any official release notes (unverified/fabricated)". That was wrong — it was checked against the *release-notes markdown* of 10.0.9/10.0.10 only. The CVE **is** in the official `dotnet/core` `release-notes/10.0/releases.json` metadata, listed under **10.0.7 (Apr 21, 2026)**: *"ASP.NET Core Security Feature Bypass Vulnerability — A regression in the Microsoft.AspNetCore.DataProtection 10.0.0-10.0.6 NuGet packages causes the managed authenticated encryptor to compute its HMAC validation tag over the wrong bytes…"*. The advisory also states that tokens forged during the vulnerable window **remain valid after upgrading unless the Data Protection key ring is rotated**. The sibling `razor-dotnet10` skill had it right (it required runtime ≥ 10.0.9); `blazor-security-audit` had it removed and must be restored.

> **Addendum 3 (Oct 2026)**: the skill has been updated to **.NET 10.0.14 / SDK 10.0.403** (Oct 25, 2026). Verified against the official `dotnet/core` `release-notes/10.0/releases.json` metadata plus the release notes of 10.0.7, 10.0.11, 10.0.12, 10.0.13 and 10.0.14, and the .NET blog OOB announcement.
>
> **What changed in the SDK band.** 10.0.11 (Aug 11, 2026) introduced a **new 4xx SDK band** (`10.0.400`); 10.0.12 → `10.0.401`, 10.0.13 → `10.0.402`, 10.0.14 → `10.0.403`. The previous 3xx band stops at `10.0.303`, so a `global.json` pinned to `10.0.302` with `rollForward: latestPatch` **can never reach 10.0.14**. The pin was migrated to `10.0.403` and `RuntimeFrameworkVersion` to `10.0.14`.
>
> **New actionable findings applied to the skill**:
> 1. **CVE-2026-111497 (Brotli decoder out-of-bounds write, fixed 10.0.14, OOB release).** Affects ASP.NET Core request decompression, `HttpClientHandler.AutomaticDecompression` and the `System.IO.Compression` Brotli APIs. Added to `references/blazor-server.md` and the upgrade checklist.
> 2. **CVE-2026-102870 (Blazor WebAssembly debugger RCE).** Fixed in 10.0.14, but the Oct 13 build did *not* fully address it and **updating the shared runtime alone does not fix it** — `Microsoft.AspNetCore.Components.WebAssembly.Server` and `...WebAssembly.DevServer` must be pinned to `10.0.14`. Added an explicit package block to the project setup plus a warning against floating `10.*` for those two packages.
> 3. **CVE-2026-70197 (`SocketAsyncEventArgs` memory corruption).** Re-released in 10.0.14 because 10.0.13 only partially fixed it — apps must not stop at 10.0.13.
> 4. **CVE-2026-114148 (Linux .NET tarball ownership).** Source-built tarballs only; re-apply ownership after upgrading.
> 5. **10.0.13 (Oct 13, 2026)** carried 44 CVEs (12 ASP.NET Core): RCE CVE-2026-96230, EoP CVE-2026-70175/70179, security-feature bypass CVE-2026-70183/88092/70188, SDK RCE CVE-2026-96237, SDK EoP CVE-2026-70161/70165/70190, SDK security-feature bypass CVE-2026-96238/96957, QUIC RCE CVE-2026-105016.
> 6. **Data Protection key-ring rotation** for apps that ever ran on 10.0.0–10.0.6 (CVE-2026-40372) — the upgrade checklist now calls this out explicitly.
> 7. **.NET 11 section added** — GA Nov 10, 2026 (STS), RC3 shipped Oct 25, 2026; captured the RC2 breaking changes that affect Blazor (`AddRazorRuntimeCompilation` obsoletion → `ASPDEPR003`, `BasePath` namespace move, `IValidationMessageFormatter` removal, `DeviceBoundSessions` removal, QuickGrid `AnchorMode`/`ItemComparer` no longer experimental).
>
> No source-level changes are required for the 10.0.10 → 10.0.14 move: 10.0.11 … 10.0.14 are runtime servicing releases with no API changes.
>
> **Empirical verification (local, Oct 2026)** — `dotnet --list-sdks` confirms SDK 10.0.403 and runtime 10.0.14 installed alongside 10.0.303/10.0.402/10.0.204 and the 11.0.100-rc.3 prerelease.
> - `global.json` `{ "version": "10.0.403", "rollForward": "latestPatch" }` → `dotnet --version` = **10.0.403** (does not drift to 11.x).
> - Counterfactual confirmed: `{ "version": "10.0.302", "rollForward": "latestPatch" }` → `dotnet --version` = **10.0.303**. The 3xx band really does strand you on 10.0.10's runtime; it can never reach 10.0.14. This is the single most important change in this update.
> - `{ "version": "10.0.403", "rollForward": "latestFeature" }` → **10.0.403** today (the installed 11.0.100-rc.3 is a prerelease and is not selected), but it *would* roll to 10.0.5xx once that band ships — hence the `latestPatch` recommendation stands.
> - `dotnet new blazor` scaffold with the 10.0.403 pin, `app.MapStaticAssets()` in place of `app.UseStaticFiles()`, plus `<RuntimeFrameworkVersion>10.0.14</RuntimeFrameworkVersion>` → **Release build succeeded, 0 warnings / 0 errors**. MSBuild resolves `BundledNETCoreAppPackageVersion = 10.0.14`, `LangVersion = 14.0`, `TargetFramework = net10.0`.

> **Addendum 4 (Nov 14, 2026)** — Reviewer: Claude. Updated to **.NET 10.0.15 / SDK 10.0.404** (Nov 10, 2026; 1xx band: 10.0.115; no 3xx SDK shipped). Sources: .NET Blog "November 2026 servicing updates", dotnet.microsoft.com download page, `dotnet/announcements` #504 (CVE-2026-114146) and #525 (CVE-2026-118741), GHSA for CVE-2026-118747, .NET 11 GA announcement. The `dotnet/core` 10.0.15 release-notes markdown was fetched in a second pass (raw URL): 17 CVEs, SDKs 10.0.404 / 10.0.115, VS 18.11.4, no known issues listed; package table confirms `WebAssembly.Server`, `Microsoft.EntityFrameworkCore`, `System.Formats.Cbor` and `Microsoft.DotNet.Web.ProjectTemplates.10.0` at 10.0.15. In that file every CVE except CVE-2026-118741 is still titled "TBD" — titles/details come from the blog and the individual advisories. CVE-2026-70175 re-listed (reason unpublished) and the five Visual Studio RCEs were added to the baseline after this pass. **Not verified locally** — no `dotnet --list-sdks` / build was run in this round.
>
> Version/security changes:
> 1. **CVE-2026-114146** (Critical, CVSS 9.0 — SignalR connections not consistently bound to the negotiated identity; fixed 10.0.15). Advisory names SignalR, not Blazor; the skill treats Blazor Server as affected because a circuit is a SignalR connection (**inference**, stated as such). Added to SKILL.md baseline, `blazor-server.md`, cheat-sheet.
> 2. **CVE-2026-118741** (High — scaffolded Identity `ForgotPassword`/`ResendEmailConfirmation` mail the request-supplied address). Lives in generated app code; added to baseline + upgrade checklist row 9.
> 3. **CVE-2026-118747** (`System.Formats.Cbor` package → 10.0.15). Upgrade checklist row 10.
> 4. Locked-restore NU1004 note (row 11) — from a third-party upgrade PR, not from Microsoft docs.
> 5. **.NET 11 section rewritten**: GA Nov 10, 2026 (11.0.0 / SDK 11.0.100, C# 15, EF Core 11 requires .NET 11, raised x64/Arm64 CPU baseline, OpenAPI 3.2 default). The RC2 breaking-change table was **kept but not re-verified** against the GA breaking-changes page. STS end date given as "Nov 2028" because sources disagree (Nov 9 vs Nov 14).
>
> Content fixes found while reviewing (not version-related):
> - `IdentityConstants.ApplicationCookie` does not exist → `IdentityConstants.ApplicationScheme` + `AddIdentityCookies()` (SKILL.md, `auth.md`). The original review (line ~200) had waved this through as "both fine".
> - `[StreamRendering]` was described as "the default for InteractiveServer in .NET 8+" (SKILL.md, `blazor-server.md`, `persistent-state.md`). It is opt-in and acts on the static SSR / prerender pass. Corrected.
>
> **Refactor applied (same day, approved by the user)**: the release table, CVE lists and upgrade checklist moved out of SKILL.md into the new `references/security-baseline.md` (single source of truth; ends with a "Maintaining this skill on the next patch" section listing exactly which lines to touch). SKILL.md keeps a 4-bullet summary + pointer (−32 lines). Per-skill rather than shared, because each skill is packaged and installed on its own. A monthly patch now touches: the baseline, the pins in SKILL.md, the cheat-sheet pin block, and this file.

> **Addendum 2 (Jul 2026, second review round)**: a second-pass review (Grok) was triaged against the actual files. Applied: SemaphoreSlim/double-submit guard promoted to the MANDATORY table; minimal fallback `Result<T>` shape documented for users outside the org (no `Extct.DTO` feed); `HybridCacheHealthCheck` added to the SKILL.md health-check quick pattern; minimal `Program.cs` pipeline with `MapStaticAssets()` added to Project Setup; CPM pinning note; UI-string localization note; new `references/cheat-sheet.md` one-pager. Rejected as already-covered or stale: compiled-query fix (already passes `ctx` correctly at ef-core-data.md:93), `splitOn` guidance (already explicit at dapper-data.md:215), Dapper→QuickGrid materialization warning (already at quickgrid.md:32), duplicated .NET 10 delta callout (already in "What's New").

## Executive Summary

This is a **high-quality, specialized, production-oriented skill** focused exclusively on the unique challenges of **Blazor Server** (long-lived SignalR circuits, state, concurrency, prerender handoff) on the precise .NET 10.0.8 band. It correctly differentiates itself from the sibling `razor-dotnet10` skill (HTTP request/response model).

**Strengths** (many):
- Deep, correct emphasis on Blazor Server circuit semantics (IDbContextFactory, *always* async Dapper + CommandDefinition + CT, InvokeAsync(StateHasChanged), PersistentComponentState + StreamRendering to avoid double-fetch, ErrorBoundary placement, SemaphoreSlim for concurrent clicks).
- Excellent decision tables, mandatory patterns checklist, anti-patterns catalog.
- Strong, consistent advocacy for `Result<T>` (Extct.DTO) for domain errors, primary constructors, records for DTOs, CancellationToken propagation, DateTime.UtcNow, short-lived connections/contexts.
- Accurate coverage of C# 14 (extension blocks/members, `field` keyword, null-conditional assignment `?.=`, pattern matching).
- Good integration points with `blazor-security-audit` (auth, circuits, hardening).
- Version pinning guidance (global.json + optional RuntimeFrameworkVersion) is precise and matches the environment (SDK 10.0.300 ships exactly runtime 10.0.8).

**Critical Issues Found** (must fix):
1. **Factual error: `AddDbConnectionFactory<T>` is not built-in**. Code examples will not compile. See detailed section.
2. **Misleading "built-in" language for HybridCache and resilience**. Packages are required; no `PackageReference` examples provided anywhere.
3. **Outdated Blazor Server registration example** for CircuitOptions (uses pre-.NET 8 `AddServerSideBlazor`).

**Other Issues** (medium/high priority for polish):
- Duplicated ErrorBoundary content in `blazor-server.md`.
- No alignment with modern project structure from `dotnet-project-structure` skill (.slnx, Directory.Build.props, CPM, etc.).
- Missing consolidated package reference list (unlike `razor-dotnet10`).
- Minor feature gaps (e.g., QuickGrid `RowClass` added in .NET 10).
- Some internal assumptions (Extct.DTO) not documented for external consumers of the skill.

Overall rating: **8.5/10** — excellent domain depth for its niche; a few factual/ completeness fixes will make it 9.5+.

The skill was read **completely** (SKILL.md + all 10 references). Cross-checked against:
- `blazor-security-audit` (and its refs)
- `razor-dotnet10`
- `console-dotnet10`
- `dotnet-project-structure`
- `dotnet-core-expert` (older .NET 8 focused)
- Live env: exact 10.0.300 SDK + 10.0.8 runtime present.
- Compilation tests (temp projects with global.json pinned to 10.0.300).
- Web searches for official .NET 10 / C# 14 / Blazor / HybridCache confirmation (learn.microsoft.com, release notes, blogs).

## Verified Version & Feature Alignment

| Claim in Skill | Verification | Status |
|---------------|--------------|--------|
| .NET Runtime 10.0.8, SDK 10.0.300, C# 14, `net10.0` / `LangVersion=14` | `dotnet --list-sdks/runtimes` in workspace confirms exact band present. global.json example correct. | ✅ |
| Extension blocks, `field` keyword, `order?.Notes = "..."` (null-cond assign) | Official C# 14 release notes + multiple deep-dive articles confirm exact syntax and semantics used in `csharp-14.md`. | ✅ |
| HybridCache (L1+L2, stampede, tags, `GetOrCreateAsync<T>`) | GA/stable in .NET 10 per MS docs. Package `Microsoft.Extensions.Caching.Hybrid` required. | ⚠️ (package claim loose) |
| QuickGrid (built-in, ItemsProvider, Virtualize, Pagination) | Stabilized .NET 8; .NET 10 added `RowClass` etc. | ✅ (minor gap) |
| `AddDbContextFactory` + short-lived contexts | Core, correct for Blazor Server. | ✅ |
| PersistentComponentState + `[StreamRendering]` for prerender handoff | Core .NET 8+ feature, heavily improved/emphasized in .NET 10 docs. Skill coverage excellent. | ✅ |
| Polly v8 via `AddStandardResilienceHandler` / `AddResiliencePipeline` | Integrated via `Microsoft.Extensions.Http.Resilience` + `Microsoft.Extensions.Resilience` packages (shipped with .NET 8+). | ⚠️ (phrasing) |

## Detailed Findings by File

### SKILL.md (main entry point)

**Positives**:
- Frontmatter description + triggers excellent (distinguishes circuit vs HTTP).
- "MANDATORY Patterns" table is gold — forces good architecture.
- Decision flowcharts useful.
- Quick patterns section gives copy-paste value while pointing to refs.
- Correctly calls out "Never access DbContext directly from components".

**Issues**:
- No `<PackageReference>` section at all (critical for HybridCache, Resilience, Dapper + Microsoft.Data.SqlClient, EF, etc.).
- Project Setup shows only minimal csproj + global.json. Should at minimum cross-link `dotnet-project-structure` and show a starter with `ImplicitUsings`, `TreatWarningsAsErrors`, etc.
- Quick HybridCache / Resilience examples omit the required package.
- Spanish strings in some examples ("Cargando...", "Hola") while rest English — acceptable if audience is Spanish-speaking, but note inconsistency.
- Promotes `Extct.DTO.Result<T>` heavily with `Success`/`SuccessM`/`Failure`/`FailureM` but no source or package reference.

### references/dapper-data.md (most problematic file)

**Core Error**:
```csharp
// ❌ Does not exist
builder.Services.AddDbConnectionFactory<SqlConnection>(
    builder.Configuration.GetConnectionString("Default"));
```
**Empirical proof**: Scaffolding a net10.0 web app (global.json pinned 10.0.300) + Microsoft.Data.SqlClient + injecting the call produces:
- CS0246: SqlConnection not found (missing using, but more importantly)
- CS1061: "IServiceCollection" does not contain a definition for "AddDbConnectionFactory"

The custom `SqlConnectionFactory : IDbConnectionFactory` + `AddSingleton<IDbConnectionFactory>` example later in the file is the **correct** pattern. The "Built-in factory" header and registration line are wrong/misleading.

**Recommendations**:
- Remove or clearly mark "built-in" claim.
- Always show the interface + impl + registration of the impl.
- Optionally provide a small reusable extension method example if the org wants the `AddDbConnectionFactory<T>` sugar.
- Emphasize `await using var conn = await factory.CreateConnectionAsync(ct);` + `CommandDefinition(..., cancellationToken: ct)` — this part is excellent.

Other Dapper content (CommandDefinition, multi-mapping, transactions, type handlers, bulk, EF+Dapper hybrid, anti-patterns returning lazy IEnumerable) is **very strong**.

### references/blazor-server.md

**Issue: Legacy registration** (SignalR / Circuit section):
```csharp
builder.Services.AddServerSideBlazor()
    .AddCircuitOptions(options => { ... });
```
This is the old model. Modern .NET 8/9/10 Blazor Server:
```csharp
builder.Services.AddRazorComponents()
    .AddInteractiveServerComponents(options => { ... DisconnectedCircuit* ... });
...
app.MapRazorComponents<App>()
    .AddInteractiveServerRenderMode();
```
(The `CircuitOptions` surface is similar but attached differently.)

Cross-reference: `blazor-security-audit/references/circuit-and-signalr.md` and main SKILL use the modern `AddRazorComponents` + `AddInteractiveServerComponents` (good).

**Duplication**:
- "Error Boundaries" heading + example (~line 261)
- Then later full "## ErrorBoundary" section with almost identical content and App-level wrapper (~line 327).
Remove one.

**Other**:
- Lifecycle, parameters, cascading, StateHasChanged rules, forms, JS interop, localization, streaming — all accurate and well explained.
- Good callout that ErrorBoundary does **not** catch event handler exceptions (must wrap in try/catch).

### references/hybrid-cache.md

**Good**:
- Excellent coverage of stampede protection, tags, `ValueTask`, caching `Result<T>`, lists, LocalCacheExpiration vs Expiration.
- Anti-patterns solid (don't cache lazy IEnumerable or DbContext).

**Issue**:
- Opening sentence: "`Microsoft.Extensions.Caching.Hybrid` is the modern, two-tier cache **built into** .NET 9 and stable in .NET 10."
  Reality (official docs): Install the package explicitly. Not "in the box" without the reference.
- No `dotnet add package` or csproj snippet in registration section.
- For L1+L2 it shows `AddStackExchangeRedisCache` + `AddHybridCache` but no package for either.

### references/resilience.md

Similar phrasing issue:
> .NET 8 ships **Polly v8** integrated into `Microsoft.Extensions.Http.Resilience`.

Accurate enough (the integration package), but examples should mention the package (or assume it's in a shared Directory.Packages.props).

Non-HTTP pipelines for Dapper (targeting specific SqlException numbers for deadlock/timeout) are pragmatic and good.

Observability notes nice.

### references/ef-core-data.md

**Excellent**:
- IDbContextFactory requirement explained perfectly for Blazor.
- AsNoTracking, projections, SplitQuery, CompiledQuery, keyset pagination, FromSqlInterpolated, views, SPs, FILESTREAM pattern (separate *_Blobs table), explicit transactions, tinyint casting gotcha, migrations (idempotent scripts, no auto-migrate prod).

Minor: The compiled query example uses a static `Func<...>` capturing `ctx` from outer scope — in practice the factory-created ctx must be passed in. Minor nit.

### references/quickgrid.md

Solid for <1k / paged / virtualized.

**Gap**: .NET 10 added `RowClass` parameter (confirmed via release notes / articles). Example:
```razor
<QuickGrid ... RowClass="@(o => o.Status == Overdue ? "row-danger" : null)">
```
Worth adding under "Row Click / Selection" or new "Styling" subsection.

`Items` expects `IQueryable<T>` at service boundary — correctly noted (materialize in service for Dapper path).

### references/auth.md

Good high-level for Blazor side (cascading, AuthorizeView, [Authorize], programmatic via AuthenticationStateProvider, resource-based with handlers, custom ASP, UserContext scoped for non-identity per-circuit state).

**Cross-check with blazor-security-audit**:
- Overlap is healthy (this one = "how to use", security one = "harden + audit").
- Minor: this uses `IdentityConstants.ApplicationCookie`; security uses `CookieAuthenticationDefaults`. Both fine.
- Good warning never to trust UI-only checks.

### references/persistent-state.md

One of the best files. Correctly explains the double-fetch problem, `RegisterOnPersisting` timing, TryTake before load, async PersistAsJsonAsync, combining with StreamRendering, what *not* to persist (connections, secrets, large blobs).

Anti-patterns section calls out the common "register after load" mistake.

Scoped service distinction is important.

### references/health-checks.md

Correct live vs ready separation (Predicate), tags, custom IHealthCheck for HybridCache, ResponseWriter for JSON, auth on endpoints.

Anti-patterns good (don't put DB in /live, don't duplicate EF+SqlServer checks, etc.).

### references/anti-patterns.md

Comprehensive and ruthless (the right tone for a "best practices" skill). Covers Blazor (DbContext in component, StateHasChanged from wrong thread, HTML forms, missing IDisposable, redundant StateHasChanged, huge .razor files), EF (N+1, tracked reads, full entities), Dapper (sync, held conn, lazy return, missing tx, raw in component, SELECT *), async (.Result, async void, no CT), DI (captive), HttpClient new(), SQL (OR in JOINs, tinyint cast, missing indexes), UI (desktop tables on mobile, else-if status icons).

All map back to advice in other files.

### references/csharp-14.md

Accurate, practical examples for the features that matter in this stack (field for validation/lazy/INPC, extension blocks for domain math, null-conditional assign, primary ctors, records, collection expr, async patterns, nullable discipline).

Good "old style vs new" comparisons.

## Cross-Skill Consistency

- **Good alignment** on `Result<T>` philosophy, `net10.0` + `LangVersion=14`, `DateTime.UtcNow`, primary constructors, CT everywhere, async-all-the-way, Dapper `CommandDefinition`.
- **Blazor vs Razor split** is respected (this skill never talks HTTP controllers; razor one avoids circuit concerns).
- **Security**: Proper handoff — this skill says "see blazor-security-audit for hardening"; security skill does not duplicate component lifecycle.
- **Project structure**: This skill is behind `dotnet-project-structure` (no .slnx, no Directory.* props, no central packages, no RELEASE_NOTES). Opportunity to modernize.
- `dotnet-core-expert` is .NET 8 / MAUI focused — not directly conflicting.

## Recommendations (Prioritized)

### P0 (Correctness — do first)
1. Fix Dapper connection factory:
   - Update `dapper-data.md` and SKILL.md quick example.
   - Show interface + concrete factory + `AddSingleton` (or AddScoped if appropriate).
   - Remove "built-in" / "AddDbConnectionFactory<>" sugar or clearly label as "optional helper you can add".
2. Add package installation guidance:
   - In SKILL.md "Project Setup" add full recommended ItemGroup (EF, Dapper, Microsoft.Data.SqlClient, HybridCache, Http.Resilience, etc.).
   - Update hybrid-cache.md + resilience.md + SKILL.md quick sections with `dotnet add package ...` or csproj.
3. Update the CircuitOptions example in `blazor-server.md` to modern `AddRazorComponents` + `AddInteractiveServerComponents`.

### P1 (Completeness / Polish)
4. Deduplicate ErrorBoundary content in `blazor-server.md`.
5. Add "Modern .NET Project Structure" subsection or explicit link + minimal example from `dotnet-project-structure` (global.json is already there; add .slnx note, Directory.Build.props for LangVersion/Nullable/TreatWarningsAsErrors).
6. Document or link the `Extct.DTO` Result<T> (at least a one-liner: "Internal/Extct.DTO package providing SuccessM/FailureM variants").
7. Add QuickGrid `RowClass` example.
8. Add a "Required NuGet Packages" table or section (can live in SKILL.md or new small ref).
9. In csharp-14.md or SKILL, note that extension blocks live inside a static class.

### P2 (Nice-to-have)
10. Add a small ".NET 10 Blazor Server delta" callout (PersistentComponentState improvements, any QuickGrid RowClass, form validation, etc.).
11. Consider a one-page "cheat sheet" summary (or strengthen the MANDATORY table).
12. Ensure all code samples consistently use `sealed`, primary constructors, `= default!` for [Inject], `IReadOnlyList<T>` returns, etc.
13. Add health check for Dapper connectivity (similar to HybridCache example).

## Suggested Next Steps for Maintainer

1. Apply P0 fixes (I can assist with search_replace or implement).
2. Run the updated skill against a real Blazor Server net10.0 project (compile + runtime circuit tests).
3. Optionally spawn a "best-of-n" or review subagent for further polish.
4. Add this `REVIEW.md` (or a CHANGELOG entry) to the skill.

## Fixes Applied During This Review (P0 Criticals)

- **dapper-data.md**: Removed false "built-in `AddDbConnectionFactory<T>`" claim and non-compiling registration. Now correctly documents that you implement `IDbConnectionFactory<T>` + `SqlConnectionFactory` (with interface shown) and register via `AddSingleton<IDbConnectionFactory<SqlConnection>>`. Updated header, registration, and implementation for consistency (generic interface + concrete return).
- **SKILL.md**:
  - Updated the Dapper "quick pattern" registration example to use the explicit `AddSingleton` of the factory (with comment pointing to dapper-data.md).
  - Added full recommended `<ItemGroup>` of packages (EF, Dapper/SqlClient, HybridCache, Http.Resilience, Resilience) in Project Setup.
  - Added note + link to `dotnet-project-structure` skill for .slnx / Directory.* / central packages.
  - Tweaked "built into" phrasing for HybridCache and Resilience sections to be accurate.
- **references/blazor-server.md**:
  - Replaced legacy `AddServerSideBlazor().AddCircuitOptions(...)` example with modern `AddRazorComponents().AddInteractiveServerComponents(...)` (cross-ref to security skill for the MapRazorComponents side).
  - Removed the short/duplicate "## Error Boundaries" section + example (the later detailed "## ErrorBoundary" + app-level + limits + "does not catch event handlers" remains and is authoritative).
- **references/hybrid-cache.md**: Clarified opening sentence: it's delivered via the `Microsoft.Extensions.Caching.Hybrid` NuGet package (stable in .NET 10) rather than purely "built into" the runtime.

These changes were verified for textual uniqueness before edit. The Dapper factory change was the highest-severity correctness fix (would have caused compile failures for anyone following the skill literally).

## Remaining Recommendations (from original analysis)

(See the P1/P2 list earlier in this document — especially adding QuickGrid RowClass example, documenting Extct.DTO source, and ensuring all samples stay in sync after the hosting model update.)

## Appendix: Compilation / Env Evidence (excerpts)

- SDK list confirmed 10.0.300 present alongside 10.0.108/204 and 11 preview.
- Runtime: Microsoft.NETCore.App 10.0.8 exactly.
- AddDbConnectionFactory test: explicit CS1061 + CS0246 on pinned 10.0.300 project.
- HybridCache: requires package (builds only after `dotnet add`).

All tool calls, searches, and file reads performed in this session for traceability.

---

**End of Review**. The skill is already one of the stronger domain-specific ones in the collection; the P0 fixes (especially the Dapper factory + packages + modern registration) significantly improve correctness and usability. Ready for use in Blazor Server .NET 10.0.8 / SDK 10.0.300 work.
