---
name: razor-dotnet11
description: >
  Best practices for ASP.NET Core Razor Pages + MVC + API Controllers with .NET 11.0.1
  (SDK 11.0.101, Dec 2026 STS), C# 15, SQL Server, and Dapper. Use this skill for
  Razor Pages (.cshtml), MVC Controllers, API Controllers, authentication
  (Cookie/Identity + JWT Bearer), minimal middleware pipelines, and Dapper data access.
  Triggers on: Razor Pages, PageModel, @page, MVC controller, IActionResult,
  ActionResult of T, API endpoint, JWT, cookie auth, Identity, AddAuthentication,
  AddAuthorization, MapControllers, RouteAttribute, ViewData, TempData, ModelState,
  anti-forgery, Dapper query, SqlConnection, Program.cs middleware, net11.0, C# 15
  union types, OpenAPI 3.2, or any ASP.NET Core MVC/API pattern on .NET 11.
  Different from blazor-dotnet11 — this skill covers HTTP request/response model,
  not Blazor circuits. For .NET 10 LTS projects use razor-dotnet10.
license: MIT
---

# ASP.NET Core Razor Pages + MVC + API — .NET 11 & C# 15

**.NET 11.0.1** (STS — .NET 11 GA Nov 10 2026; current patch Dec 8 2026) with **SDK 11.0.101** and **C# 15**.
Focused on the **HTTP request/response** model (Razor Pages, MVC, API Controllers).

## Versions

| Component | Version |
|-----------|---------|
| .NET Runtime | 11.0.1 |
| .NET SDK | 11.0.101 |
| C# | 15 |
| TargetFramework | `net11.0` |
| LangVersion | `15` |
| EF Core (Identity tables) | 11.0.x |
| Microsoft.Data.SqlClient | 7.x |
| Support | STS — until **Nov 14 2028** |

> SDK 11.0.101 is the banded SDK that ships 11.0.1 — pin your `global.json` to it for reproducible builds.
>
> **STS vs LTS:** .NET 11 is Standard Term Support (24 months). If the project must stay on an LTS train, keep it on .NET 10 and use **`razor-dotnet10`** instead.
>
> **11.0.1 is a security patch (Dec 8 2026)** — 24 CVEs; never run 11.0.0 in production. Fixes relevant here:
>
> - **CVE-2026-133298** (7.5) — DoS in MVC collection model binding.
> - **CVE-2026-133291** (5.3) / **CVE-2026-133292** (7.5) — DoS in MVC XML formatter validation and in the Newtonsoft.Json validation-error limit.
> - **CVE-2026-133289** (7.5) / **CVE-2026-136581** (6.5) — DoS in Identity text normalization and Identity passkeys.
> - **CVE-2026-133290** (7.5) — EoP in Negotiate auth identity mapping on Linux.
> - **CVE-2026-136570** (7.5) — DoS in the `System.Text.Json` property-name cache.
> - **CVE-2026-133296** (3.7) — Kestrel HTTP/2 / HTTP/3 minimum request-body data rate.
> - **CVE-2026-133293** (8.1), **CVE-2026-135352** (9.8), **CVE-2026-139922** (8.1) — RCE in async sockets and MsQuic on Windows (MsQuic backs HTTP/3).
>
> Align security reviews with **OWASP Top 10:2025** (A03 Software Supply Chain Failures, A10 Mishandling of Exceptional Conditions; SSRF folds into A01). For a full audit (cookies, antiforgery, JWT validation, redirect handling), use the **`blazor-security-audit`** skill — its checklist applies to Razor/MVC/API too.

## What's New in .NET 11 (Razor/MVC/API)

Everything in the .NET 10 baseline still applies (`MapStaticAssets()`, native OpenAPI + Scalar, `OutputCache`, HybridCache, `IExceptionHandler` + `ProblemDetails`, built-in rate limiting, passkeys). The deltas for a request/response app:

- **C# 15 union types in HTTP bodies** — `public union Payment(Card, Transfer);` works as a JSON request/response body in MVC and Minimal APIs (anywhere `System.Text.Json` runs). **Not** supported for route, query, header or form binding. OpenAPI renders them as `anyOf`; use `[JsonUnion]` to disambiguate cases with the same JSON shape.
- **OpenAPI 3.2 by default** (breaking) — `Microsoft.OpenApi` moved to 3.x (source-breaking for custom transformers). Keep 3.1 for older tooling with `options.OpenApiVersion = OpenApiSpecVersion.OpenApi3_1`. `[Obsolete]` endpoints/properties emit `deprecated: true`; every `[ProducesResponseType]` per status code is now kept.
- **Async validation** — `AsyncValidationAttribute` (override `IsValidAsync`) and `IAsyncValidatableObject` with `builder.Services.AddValidation()` (Minimal APIs); validation messages localizable via `AddLocalization()` + `ValidationOptions.LocalizerProvider`.
- **`[ShortCircuit]` attribute** — on controllers/actions and minimal endpoints (`[ShortCircuit(404)]`) to skip the rest of the pipeline for health/robots/etc.
- **Identity** — uses `TimeProvider` internally (testable expirations); passkey names inferred from AAGUID; **passkey sign-in now enforces email/phone confirmation and lockout** (breaking); external-login keys compared ordinally.
- **OpenTelemetry semantic-convention tags** on the HTTP server activity by default (`http.request.method`, `url.path`, `http.response.status_code`…). Opt out with the AppContext switch `Microsoft.AspNetCore.Hosting.SuppressActivityOpenTelemetryData`.
- **Removed/obsolete** — `ConcurrencyLimiter` middleware removed (use `AddRateLimiter` concurrency limiter), MVC compatibility options removed, obsolete `ImageTagHelper` members removed, Kestrel `TlsClientHelloBytesCallback` obsolete (use `ListenOptions.UseTlsClientHelloListener`).
- **Other behavior changes** — response compression always sends `Vary: Accept-Encoding`; OIDC `max_age` now validates `auth_time`; Kestrel tightens HTTP protocol compliance.
- **Data stack** — Microsoft.Data.SqlClient **7.0**: Entra ID auth moved to `Microsoft.Data.SqlClient.Extensions.Azure`, `ActiveDirectoryPassword` obsolete. EF Core 11 (Identity tables) defaults SQL Server compatibility level to **160** and `Migrate()` throws when no migrations exist.
- **Runtime/host** — runtime-native async (cleaner stack traces; `<Features>runtime-async=on</Features>`, opt out with `<UseRuntimeAsync>false</UseRuntimeAsync>`); x64 JIT minimum is now **x86-64-v2**; `IHost.RunAsync` throws when a `BackgroundService` fails; empty strings in later config providers now override earlier values.
- **C# 15** — union types, `closed` hierarchies, collection-expression arguments (`[with(capacity: n), ..src]`), extension indexers, labeled `break`/`continue` — see the highlights block below.

> See **`blazor-dotnet11`** for the **Blazor**-specific changes (`CacheView`, auto-antiforgery, async form validation, circuit pause, QuickGrid URL navigation) — they don't apply here.

## Reference Files

| File | Read when... |
|------|--------------|
| [program-cs.md](references/program-cs.md) | Configuring `Program.cs`, pipeline, services, Identity, JWT, Scalar/OpenAPI |
| [razor-pages.md](references/razor-pages.md) | PageModel, routing, handlers, model binding, validation, TempData, tag helpers |
| [api-controllers.md](references/api-controllers.md) | `[ApiController]`, routing, `ActionResult<T>`, filters, versioning, ProblemDetails, OpenAPI |
| [auth.md](references/auth.md) | Identity setup, Cookie + JWT Bearer dual auth, policies, claims, antiforgery |
| [dapper.md](references/dapper.md) | `SqlConnection`, `CommandDefinition`, transactions, TVP, multi-mapping, repository pattern |
| [anti-patterns.md](references/anti-patterns.md) | Common mistakes in Razor Pages, MVC, auth, Dapper, async, DI |

Read the relevant reference file **before** implementing.

---

## Project Setup

### Pin SDK with `global.json`

Place at repo root to lock the SDK to **11.0.101** for reproducible builds:

```json
{
  "sdk": {
    "version": "11.0.101",
    "rollForward": "latestPatch"
  }
}
```

> `latestPatch` stays within the 11.0.1xx band (picks up security patches, stays reproducible). `latestFeature` would silently jump to 11.0.2xx when installed. Note: `dnx` scripts bypass `global.json` SDK selection in .NET 11.

### Shared MSBuild properties (`Directory.Build.props`)

Place at repo root to apply consistent settings across every project in the solution. Each `.csproj` inherits these automatically:

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <LangVersion>15</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <WarningsNotAsErrors>CS1591</WarningsNotAsErrors> <!-- missing XML doc; noisy -->
    <InvariantGlobalization>false</InvariantGlobalization>
    <AnalysisLevel>latest</AnalysisLevel>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
  </PropertyGroup>
</Project>
```

> The per-project `.csproj` can still override any of these. `Directory.Build.props` removes duplication and makes upgrades (e.g. new SDK) a one-line change.

### Project file (`Microsoft.NET.Sdk.Web`)

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">
  <PropertyGroup>
    <TargetFramework>net11.0</TargetFramework>
    <LangVersion>15</LangVersion>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <!-- Pin runtime to 11.0.1 for self-contained/published apps -->
    <RuntimeFrameworkVersion>11.0.1</RuntimeFrameworkVersion>
    <ServerGarbageCollection>true</ServerGarbageCollection>
  </PropertyGroup>

  <ItemGroup>
    <!-- Data access -->
    <PackageReference Include="Dapper" Version="2.*" />
    <PackageReference Include="Microsoft.Data.SqlClient" Version="7.*" />
    <!-- Only for Entra ID auth (moved out of SqlClient 7):
    <PackageReference Include="Microsoft.Data.SqlClient.Extensions.Azure" Version="7.*" /> -->

    <!-- Identity (EF Core only for Identity tables) -->
    <PackageReference Include="Microsoft.AspNetCore.Identity.EntityFrameworkCore" Version="11.*" />
    <PackageReference Include="Microsoft.EntityFrameworkCore.SqlServer" Version="11.*" />

    <!-- Auth — JWT Bearer for API endpoints -->
    <PackageReference Include="Microsoft.AspNetCore.Authentication.JwtBearer" Version="11.*" />

    <!-- OpenAPI 3.2 by default + Scalar UI (no Swashbuckle) -->
    <PackageReference Include="Microsoft.AspNetCore.OpenApi" Version="11.*" />
    <PackageReference Include="Scalar.AspNetCore" Version="2.*" />

    <!-- Caching -->
    <PackageReference Include="Microsoft.Extensions.Caching.Hybrid" Version="11.*" />
    <!-- Rate limiting + output cache middleware ship in the shared framework — no package needed -->
  </ItemGroup>
</Project>
```

> `TargetFramework` stays `net11.0` (a floating major). `RuntimeFrameworkVersion` is what pins the **runtime** patch to `11.0.1`; `global.json` pins the **SDK** band to `11.0.101`. Use both when reproducibility matters.
>
> For full modern structure (`.slnx`, `Directory.Build.props`, central package management via `Directory.Packages.props`, SourceLink, `RELEASE_NOTES.md`), see the `dotnet-project-structure` skill.

---

## MANDATORY Patterns

| Task | ✅ SIEMPRE | ❌ NUNCA |
|------|-----------|---------|
| DB queries | Dapper + `CommandDefinition` + CT | `string.Format` / interpolated SQL |
| Identity DB | EF Core (solo Identity tables) | Dapper para Identity |
| Business data | Dapper | EF Core para queries de negocio |
| Service returns | `Result<T>` / `Respuesta<T>` de `Extct.DTO` | Lanzar excepciones para errores de dominio |
| API errors | `ProblemDetails` / respuestas tipadas | `throw` desde controller |
| Timestamps | `DateTime.UtcNow` / `SYSUTCDATETIME()` | `DateTime.Now` |
| Async | `await` + CT en toda la cadena | `.Result` / `.Wait()` |
| Input models | Record `InputModel` separado | Bindear directamente la entidad de dominio |
| Auth routes | `[Authorize]` en PageModel o action | Comprobar `User.Identity` manualmente |
| Redirect tras POST | `RedirectToPage` / `RedirectToAction` | Devolver `Page()` tras éxito |
| JWT secret | `appsettings.json` + user secrets | Hardcodeado en código fuente |
| Static assets | `app.MapStaticAssets()` | `app.UseStaticFiles()` para assets del build |
| Validation errors | `AddProblemDetails()` + `IProblemDetailsService` | Custom JSON error shape per controller |
| Throttling | `AddRateLimiter` built-in middleware (shared framework) | Homegrown token bucket / `ConcurrencyLimiter` (eliminado en .NET 11) |
| Union types | Solo en cuerpos JSON (request/response) | En route/query/header/form binding (no soportado) |
| Tiempo | Inyectar `TimeProvider` | `DateTime.UtcNow` directo en servicios testeables |

---

## Quick Patterns

### Dual auth (Cookie + JWT) in one pipeline

```csharp
builder.Services.AddAuthentication(o =>
{
    o.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    o.DefaultChallengeScheme = CookieAuthenticationDefaults.AuthenticationScheme;
})
.AddCookie(o =>
{
    o.LoginPath = "/Account/Login";
    o.SlidingExpiration = true;
    o.ExpireTimeSpan = TimeSpan.FromHours(8);
    // Don't redirect API calls — return 401 JSON instead
    o.Events.OnRedirectToLogin = ctx =>
    {
        if (ctx.Request.Path.StartsWithSegments("/api"))
        {
            ctx.Response.StatusCode = StatusCodes.Status401Unauthorized;
            return Task.CompletedTask;
        }
        ctx.Response.Redirect(ctx.RedirectUri);
        return Task.CompletedTask;
    };
})
.AddJwtBearer(o =>
{
    o.TokenValidationParameters = new()
    {
        ValidateIssuer = true,
        ValidateAudience = true,
        ValidateLifetime = true,
        ValidateIssuerSigningKey = true,
        ValidIssuer = builder.Configuration["Jwt:Issuer"],
        ValidAudience = builder.Configuration["Jwt:Audience"],
        IssuerSigningKey = new SymmetricSecurityKey(
            Encoding.UTF8.GetBytes(builder.Configuration["Jwt:Key"]!)),
        ClockSkew = TimeSpan.FromMinutes(1) // reduce from 5 min default
    };
});
```

See [auth.md](references/auth.md) for policies, claim helpers, and Identity seeding.

### Output cache (native)

```csharp
builder.Services.AddOutputCache(o =>
{
    o.AddPolicy("ProductDetail", b => b.SetVaryByQuery("id").Expire(TimeSpan.FromMinutes(1)));
    o.AddPolicy("PublicList",   b => b.Expire(TimeSpan.FromMinutes(5)));
});

app.UseOutputCache();
app.MapGet("/api/products/{id:int}", ...).CacheOutput("ProductDetail");
app.MapGet("/api/public/catalog", ...).CacheOutput("PublicList");
```

### Rate limiting (built-in)

```csharp
builder.Services.AddRateLimiter(o =>
{
    o.AddFixedWindowLimiter("api", opt =>
    {
        opt.Window = TimeSpan.FromMinutes(1);
        opt.PermitLimit = 100;
        opt.QueueLimit = 0; // reject immediately, don't queue
    });
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
});

app.UseRateLimiter();
app.MapControllers().RequireRateLimiting("api");
```

### C# 15 Highlights (plus C# 14 still in use)

```csharp
// Union type (C# 15) — one of a fixed set of types, exhaustive switch
public union PaymentResult(Approved, Declined, Pending);

IActionResult ToResult(PaymentResult r) => r switch
{
    Approved a => Ok(a),
    Declined d => UnprocessableEntity(d),
    Pending p  => Accepted(p)
}; // no discard needed — the compiler checks exhaustiveness

// Closed hierarchy (C# 15) — only this assembly can derive; switch is exhaustive
public closed record OrderEvent;
public sealed record Placed(int Id) : OrderEvent;
public sealed record Cancelled(int Id, string Reason) : OrderEvent;

// Collection expression arguments (C# 15)
HashSet<string> roles = [with(StringComparer.OrdinalIgnoreCase), "Admin", "admin"];
List<OrderDto> page   = [with(capacity: rows.Count), .. rows];

// Labeled break/continue (C# 15) — no flag variables or goto
outer: foreach (var order in orders)
{
    foreach (var line in order.Lines)
    {
        if (line.IsInvalid) continue outer;
    }
}

// field keyword (C# 14) — no manual backing field
public string Name
{
    get => field;
    set => field = value?.Trim() ?? string.Empty;
}

// Extension blocks (must live inside a static class)
public static class StringExtensions
{
    extension(string s)
    {
        public bool IsBlank() => string.IsNullOrWhiteSpace(s);
        public string Truncate(int max) => s.Length <= max ? s : s[..max] + "…";
    }
}

// Null-conditional assignment
user?.LastSeenAt = DateTime.UtcNow;

// Pattern matching with switch expressions
var status = order.State switch
{
    { IsPaid: true, IsShipped: false } => "ready_to_ship",
    { IsShipped: true }                => "completed",
    _                                  => "pending"
};
```

### Static assets (`MapStaticAssets`)

Since .NET 10, replace `UseStaticFiles()` with `MapStaticAssets()` so CSS/JS bundles get fingerprinted URLs + Brotli/Gzip precompression:

```csharp
// ❌ Old .NET 8 style
app.UseStaticFiles();

// ✅ .NET 10+ — fingerprinting + precompression
app.MapStaticAssets();
```

`<link>` and `<script>` tag helpers output the fingerprinted URLs automatically once `MapStaticAssets()` is in the pipeline.

---

## Migrating from .NET 10

Checklist in [references/program-cs.md](references/program-cs.md#migrating-from-net-10). Breaking changes that most often bite this stack: OpenAPI 3.2 default, `ConcurrencyLimiter` removal, MVC compatibility options removal, passkey sign-in enforcing confirmation/lockout, SqlClient 7 Entra ID package split, and `IHost` throwing on `BackgroundService` failure.
