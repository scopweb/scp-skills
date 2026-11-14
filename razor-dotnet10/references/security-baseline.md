# Security Baseline & Patch Upgrade — .NET 10 (Razor Pages / MVC / API)

**Single source of truth for version/CVE material in this skill.** Other files state only the
current pin and point here. Last updated: **Nov 14, 2026** (release 10.0.15).

## Current minimum

| | Value |
|---|---|
| Runtime | **≥ 10.0.15** (Nov 10, 2026) |
| SDK | **≥ 10.0.404** (4xx band) or **10.0.115** (1xx band) |
| Visual Studio | ≥ 18.11.4 (ships SDK 10.0.404) |
| .NET 10 support | LTS until Nov 14, 2028 |

"Fixed in 10.0.x" below is history. The requirement is always *the current minimum above*, never the
patch in which an individual CVE was fixed.

## Release history (10.0.7 → 10.0.15)

| Release | Date | SDK | Notes |
|---------|------|-----|-------|
| **10.0.15** | Nov 10 2026 | **10.0.404** / 10.0.115 | Security release (17 CVEs). Same day as .NET 11 GA. No 3xx SDK |
| 10.0.14 | Oct 25 2026 | 10.0.403 / 10.0.114 | Out-of-band security release — Brotli OOB write + re-released fixes |
| 10.0.13 | Oct 13 2026 | 10.0.402 / 10.0.113 | Large security batch — 44 CVEs, 12 of them ASP.NET Core |
| 10.0.12 | Sep 8 2026 | 10.0.401 / 10.0.112 | Security + fixes (6 CVEs) |
| 10.0.11 | Aug 11 2026 | 10.0.303 / **10.0.400** / 10.0.111 | Security (10 CVEs) — **the 4xx SDK band starts here**; the 3xx band ends at 10.0.303 |
| 10.0.9 | Jun 2026 | 10.0.301 | CVE-2026-45591, -45490, -45491 |
| 10.0.7 | Apr 21 2026 | — | CVE-2026-40372 (Data Protection) |

## CVEs that need more than a runtime update

These are the ones to act on — patching the host is not enough.

| CVE | What | Action |
|-----|------|--------|
| **CVE-2026-118741** (High, CVSS 8.1; Nov 2026) | **Directly relevant to this skill.** Scaffolded Identity `ForgotPassword` / `ResendEmailConfirmation` handlers (Razor Pages in `Areas/Identity/Pages/Account`, and the Blazor equivalents) mail the *request-supplied* address instead of the account's stored one | **Fix your generated code** — see [auth.md](auth.md#scaffolded-identity-pages--cve-2026-118741). Fixed tooling: SDK 10.0.404 (`Microsoft.DotNet.Web.ProjectTemplates.10.0` 10.0.15), `Microsoft.VisualStudio.Web.CodeGeneration.Design` / `CodeGenerators.Mvc` 10.0.3, `dotnet-scaffold` 20.3.0 — updating them does **not** repair existing code, and re-scaffolding with old tooling reintroduces it |
| **CVE-2026-40372** (fixed 10.0.7) | Data Protection computed its HMAC over the wrong bytes in 10.0.0–10.0.6; tokens forged in that window stay valid after upgrading | **Rotate the Data Protection key ring** if the app ever ran on 10.0.0–10.0.6. It backs auth cookies, antiforgery tokens, TempData and OIDC state |
| **CVE-2026-118747** (Nov 2026) | `System.Formats.Cbor` DoS — independently versioned package | Bump the **package** to 10.0.15 if referenced directly or transitively (WebAuthn/COSE libraries) |
| **CVE-2026-102870** (Oct 2026) | Blazor WebAssembly debugger RCE; the Oct 13 build did not fully fix it | Only if the solution hosts Blazor WASM: exact-pin `Microsoft.AspNetCore.Components.WebAssembly.Server` and `.DevServer` ≥ 10.0.14 (never floating `10.*`) |
| **CVE-2026-114148** (Oct 2026) | Linux .NET tarball ownership — *source-built* tarballs only | Re-apply file ownership after upgrading |
| Visual Studio RCEs (CVE-2026-114151, -114152, -118745, -114158, -114159; Nov 2026) | Dev-machine / build-agent exposure | Visual Studio ≥ 18.11.4 |

## CVEs fixed by the runtime update

| CVE | Fixed in | What it means for a Razor/MVC/API app |
|-----|----------|----------------------------------------|
| **CVE-2026-114146** (Critical, CVSS 9.0) | 10.0.15 | SignalR connections were not consistently bound to the identity negotiated at connection establishment; injected messages could run Hub invocations as the victim. **Only applies if the app maps SignalR hubs** (`MapHub<T>()`). No config-level mitigation |
| CVE-2026-70175 (ASP.NET Core EoP) | 10.0.13, **listed again in 10.0.15** | No explanation published for the re-listing — do not treat 10.0.13/10.0.14 as sufficient |
| CVE-2026-114147, -114149, -114154 | 10.0.15 | ASP.NET Core DoS |
| CVE-2026-109476 / CVE-2026-114157 | 10.0.15 | ASP.NET Core information disclosure / security-feature bypass |
| CVE-2026-105544, -114155, -109475 | 10.0.15 | .NET EoP / DoS |
| **CVE-2026-111497** | 10.0.14 | Brotli *decoder* out-of-bounds write: `UseRequestDecompression()`, `HttpClientHandler.AutomaticDecompression`, `System.IO.Compression` Brotli APIs. None on by default, but `AutomaticDecompression = DecompressionMethods.All` is very common on typed clients calling external APIs — audit them |
| **CVE-2026-70197** | 10.0.14 (10.0.13 was partial) | `SocketAsyncEventArgs` memory corruption — Kestrel and outbound `HttpClient` |
| 10.0.13 batch | 10.0.13 | ASP.NET Core RCE (CVE-2026-96230), EoP (CVE-2026-70179), security-feature bypass (CVE-2026-70183, -88092, -70188), several DoS; SDK RCE (CVE-2026-96237), SDK EoP (CVE-2026-70161, -70165, -70190), SDK bypass (CVE-2026-96238, -96957); QUIC RCE (CVE-2026-105016) |
| CVE-2026-45591 | 10.0.9 | MessagePack hub protocol DoS — only with `AddMessagePackProtocol()` |
| CVE-2026-45491 | 10.0.9 | `TarFile.ExtractToDirectory` symlink traversal — only if you extract user-supplied archives |
| CVE-2026-45490 | 10.0.9 | Windows `dotnet.exe` workload EoP (SDK) |
| CVE-2026-42899 | 10.0.8 | ASP.NET Core DoS |

> For auditing an existing app against these (cookies, antiforgery, JWT validation, redirects), use
> the **`blazor-security-audit`** skill — its checklist applies to Razor/MVC/API too. Align reviews
> with **OWASP Top 10:2025** (A03 Software Supply Chain Failures, A10 Mishandling of Exceptional
> Conditions; SSRF folds into A01).

## Upgrade checklist (any 10.0.x → current)

No framework-driven source changes: 10.0.10 … 10.0.15 are servicing releases with no API changes.
The exception is your own generated Identity code (row 9).

| # | Action | Why |
|---|--------|-----|
| 1 | `global.json` → `"version": "10.0.404"`, `rollForward: latestPatch` | The 3xx band stops at 10.0.303 and can **never** reach 10.0.15. A 10.0.40x pin with `latestPatch` rolls forward by itself once the newer SDK is installed |
| 2 | `RuntimeFrameworkVersion` → `10.0.15` (if you pin it) | Self-contained / published apps otherwise ship the unpatched runtime |
| 3 | Rebuild + republish self-contained apps, rebuild container images | The app carries its own runtime; a newer runtime on the host does nothing |
| 4 | Blazor WASM host only: exact-pin `WebAssembly.Server` / `.DevServer` ≥ 10.0.14 | CVE-2026-102870 |
| 5 | Audit `AutomaticDecompression`, `UseRequestDecompression()`, direct Brotli usage | CVE-2026-111497 |
| 6 | Rotate the Data Protection key ring if the app ever ran on 10.0.0–10.0.6 | CVE-2026-40372 |
| 7 | Clean rebuild (`dotnet clean`, delete `bin`/`obj`) when the SDK band changes | Stale MSBuild state can survive a band change |
| 8 | `dotnet --list-runtimes` / `dotnet --version` on every host and build agent | Patches only help where they are actually installed |
| 9 | Scaffolded Identity pages: fix `ForgotPassword` + `ResendEmailConfirmation` | CVE-2026-118741 — generated code |
| 10 | `System.Formats.Cbor` → 10.0.15 if referenced (`dotnet list package --include-transitive`) | CVE-2026-118747 |
| 11 | Regenerate `packages.lock.json` if you restore with `--locked-mode` | The SDK's implicit packages move with the patch → NU1004 (seen in third-party upgrade PRs, not in Microsoft docs) |

## Maintaining this skill on the next patch

When 10.0.N ships, edit **only**:

1. **This file** — current minimum, release-history row, CVE tables, checklist rows 1–2.
2. **`SKILL.md`** — the version in the frontmatter `description`, the intro line, "Last reviewed",
   the Versions table, the "Security baseline" summary, the `global.json` block and the
   `RuntimeFrameworkVersion` line in the `.csproj` example.
3. **`program-cs.md`** — the one-line "Targeted at" header.

Do **not** add version numbers anywhere else: `auth.md` and `anti-patterns.md` describe mechanisms
and point here for the current minimum.

Sources to check: .NET Blog monthly servicing post, `dotnet/core` release notes
(`release-notes/10.0/10.0.N/10.0.N.md` — CVE titles there may still read "TBD" on release day),
`dotnet/announcements` advisories for per-CVE detail, and the .NET 10 download page for SDK bands.
