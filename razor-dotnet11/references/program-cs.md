# Program.cs — Razor Pages + API + Auth Pipeline

> Targeted at **.NET 11.0.1** (SDK 11.0.101, C# 15). Pair with [`global.json`](../SKILL.md#pin-sdk-with-globaljson) and `RuntimeFrameworkVersion=11.0.1` in `Directory.Build.props`.
>
> **Security (Dec 2026):** runtime 11.0.1+ is required — it fixes 24 CVEs, among them MVC model-binding and formatter DoS (**CVE-2026-133298**, **CVE-2026-133291**, **CVE-2026-133292**), Identity DoS (**CVE-2026-133289**, **CVE-2026-136581**) and the MsQuic RCE behind HTTP/3 on Windows (**CVE-2026-135352**, CVSS 9.8).

## Program.cs completo

```csharp
var builder = WebApplication.CreateBuilder(args);

// ── Services ──────────────────────────────────────────────────
builder.Services.AddRazorPages();
builder.Services.AddControllersWithViews(); // opcional si es pure Razor Pages
builder.Services.AddControllers();          // API controllers

// Data — Dapper para business data
builder.Services.AddScoped<IDbConnection>(_ =>
    new SqlConnection(builder.Configuration.GetConnectionString("Default")));
builder.Services.AddScoped<IProductRepository, ProductRepository>();

// Caching (HybridCache L1, opcional L2 con Redis/SQL)
builder.Services.AddHybridCache();

// Output cache (nativo)
builder.Services.AddOutputCache(o =>
{
    o.AddPolicy("ProductDetail", b => b.SetVaryByQuery("id").Expire(TimeSpan.FromMinutes(1)));
    o.AddPolicy("PublicList",   b => b.Expire(TimeSpan.FromMinutes(5)));
});

// Rate limiting (nativo — shared framework, sin paquete NuGet; sustituye a ConcurrencyLimiter, eliminado en .NET 11)
builder.Services.AddRateLimiter(o =>
{
    o.AddFixedWindowLimiter("api", opt =>
    {
        opt.Window = TimeSpan.FromMinutes(1);
        opt.PermitLimit = 100;
        opt.QueueLimit = 0;
    });
    o.RejectionStatusCode = StatusCodes.Status429TooManyRequests;
});

// ProblemDetails centralizado (validación + errores)
builder.Services.AddProblemDetails();

// Identity — EF Core SOLO para user store, Dapper para todo lo demás
builder.Services.AddDbContext<AppIdentityDbContext>(o =>
    o.UseSqlServer(builder.Configuration.GetConnectionString("Default")));
builder.Services.AddIdentity<AppUser, IdentityRole>(o =>
{
    o.Password.RequiredLength = 8;
    o.Lockout.MaxFailedAccessAttempts = 5;
    o.User.RequireUniqueEmail = true;
    o.SignIn.RequireConfirmedEmail = false; // true para producción
})
.AddEntityFrameworkStores<AppIdentityDbContext>()
.AddDefaultTokenProviders();

// Cookie auth (Razor Pages / MVC)
builder.Services.ConfigureApplicationCookie(o =>
{
    o.LoginPath = "/Account/Login";
    o.AccessDeniedPath = "/Account/AccessDenied";
    o.SlidingExpiration = true;
    o.ExpireTimeSpan = TimeSpan.FromHours(8);
    // No redirigir llamadas API — devolver 401 JSON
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
});

// JWT Bearer (API)
builder.Services.AddAuthentication()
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
            ClockSkew = TimeSpan.FromMinutes(1) // reduce default de 5 min
        };
    });

// Authorization policies
builder.Services.AddAuthorization(o =>
{
    o.AddPolicy("AdminOnly", p => p.RequireRole("Admin"));
    o.AddPolicy("ApiAccess", p => p.RequireAuthenticatedUser()
        .AddAuthenticationSchemes(JwtBearerDefaults.AuthenticationScheme));
});

// OpenAPI — nativo (sin Swashbuckle). Genera OpenAPI 3.2 por defecto en .NET 11
builder.Services.AddOpenApi();
// Si un cliente/generador aún no soporta 3.2:
// builder.Services.AddOpenApi(o => o.OpenApiVersion = OpenApiSpecVersion.OpenApi3_1);

var app = builder.Build();

// ── Middleware pipeline ───────────────────────────────────────
if (app.Environment.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
    app.MapOpenApi();
    app.MapScalarApiReference(); // /scalar/v1
}
else
{
    app.UseExceptionHandler(); // usa AddProblemDetails() para el cuerpo
    app.UseHsts();
}

app.UseHttpsRedirection();
app.MapStaticAssets();           // fingerprint + Brotli/Gzip (sustituye a UseStaticFiles)
app.UseRouting();
app.UseRateLimiter();            // ← antes de auth para no procesar req bloqueadas
app.UseAuthentication();         // ← SIEMPRE antes de UseAuthorization
app.UseAuthorization();
app.UseOutputCache();            // ← tras auth (la caché puede variar por usuario)

app.MapRazorPages();
app.MapControllers();

app.Run();
```

> **Orden importa.** Pipeline arriba-orden-abajo:
> 1. Static assets (`MapStaticAssets()` — fingerprint + precompression; no añadir `UseStaticFiles()` salvo contenido fuera del build, p.ej. uploads)
> 2. Routing
> 3. Rate limiting (rechazo temprano)
> 4. AuthN → AuthZ
> 5. Output cache (para no re-correr el pipeline entero si hay hit)
> 6. Endpoints

## appsettings.json

```json
{
  "Jwt": {
    "Key": "your-secret-key-min-32-chars-long!!",
    "Issuer": "https://yourdomain.com",
    "Audience": "https://yourdomain.com"
  },
  "ConnectionStrings": {
    "Default": "Server=.;Database=MyDb;Trusted_Connection=True;TrustServerCertificate=True"
  }
}
```

> ⚠️ En producción usa **Azure Key Vault** o equivalente — nunca commitear el secreto. En dev, `dotnet user-secrets set "Jwt:Key" "..."`.

## Global error handling — `IExceptionHandler` (.NET 8+ idiomático)

En lugar de un lambda gigante en `UseExceptionHandler(...)`, implementa `IExceptionHandler` y registrá varios. El primero que devuelva `true` corta la cadena:

```csharp
// Infrastructure/ExceptionHandlers/GlobalExceptionHandler.cs
public sealed class GlobalExceptionHandler(
    ILogger<GlobalExceptionHandler> logger,
    IProblemDetailsService problemDetails) : IExceptionHandler
{
    public async ValueTask<bool> TryHandleAsync(
        HttpContext httpContext,
        Exception exception,
        CancellationToken cancellationToken)
    {
        logger.LogError(exception, "Unhandled exception on {Path}", httpContext.Request.Path);

        httpContext.Response.StatusCode = StatusCodes.Status500InternalServerError;
        return await problemDetails.TryWriteAsync(new ProblemDetailsContext
        {
            HttpContext = httpContext,
            ProblemDetails = new ProblemDetails
            {
                Title = "An unexpected error occurred.",
                Status = StatusCodes.Status500InternalServerError,
                Detail = httpContext.RequestServices
                    .GetRequiredService<IHostEnvironment>().IsDevelopment()
                    ? exception.Message : null
            }
        });
    }
}

// Program.cs
builder.Services.AddExceptionHandler<GlobalExceptionHandler>();
builder.Services.AddProblemDetails();
app.UseExceptionHandler();
```

> Manejar errores de forma consistente (sin filtrar detalles internos y sin dejar excepciones sin gestionar) es exactamente lo que **OWASP Top 10:2025 A10 — Mishandling of Exceptional Conditions** pide auditar.

## Migrating from .NET 10

> .NET 11 es **STS** (soporte hasta 14-nov-2028). .NET 10 LTS tiene soporte hasta noviembre 2028: migrar compensa por las novedades, no por el soporte.

1. `global.json` → SDK `11.0.101`, `rollForward: latestPatch`.
2. `Directory.Build.props` → `net11.0`, `LangVersion 15`, `RuntimeFrameworkVersion 11.0.1`.
3. Paquetes `Microsoft.*` `10.*` → `11.*`; `Microsoft.Data.SqlClient` `6.*` → `7.*` (+ `Microsoft.Data.SqlClient.Extensions.Azure` solo si usas Entra ID). Revisar avisos `NU1510` (paquetes que ya vienen en el shared framework) y quitarlos.
4. `dotnet-ef` local tool → `11.0.x`. Las migraciones nuevas incluyen el ID en el nombre de clase (CA1707 puede saltar) y `UseSqlServer` asume compatibility level 160 — fija `UseCompatibilityLevel(...)` si tu servidor es otro.
5. Servidor IIS: instalar el **ASP.NET Core 11 Hosting Bundle** antes de desplegar.
6. Hardware: el JIT exige **x86-64-v2** como mínimo; VMs muy antiguas fallan al arrancar.

| Breaking change | Qué hacer |
|-----------------|-----------|
| `OpenApiVersion` = `OpenApi3_2` por defecto; `Microsoft.OpenApi` 3.x | Revisar transformers; fijar `OpenApi3_1` si el cliente no soporta 3.2 |
| OpenAPI incluye todos los `[ProducesResponseType]` por status code | Revisar clientes generados (pueden ganar `anyOf`) |
| `ConcurrencyLimiter` middleware eliminado | `AddRateLimiter` + `AddConcurrencyLimiter` |
| Opciones de compatibilidad MVC eliminadas | Quitar `SetCompatibilityVersion(...)` y similares (detalle en la página oficial del breaking change) |
| Miembros obsoletos de `ImageTagHelper` y `ModelMetadataIdentity.ForProperty` eliminados | Usar las sobrecargas actuales |
| Passkey sign-in exige email/teléfono confirmado y lockout | Revisar flujo de alta passwordless |
| External login keys con comparación ordinal | Revisar logins externos con mayúsculas/minúsculas distintas |
| OIDC `max_age` valida `auth_time` | El IdP debe emitir `auth_time` |
| Hosting emite tags OpenTelemetry por defecto | Opt-out: switch `Microsoft.AspNetCore.Hosting.SuppressActivityOpenTelemetryData` |
| Response compression siempre añade `Vary: Accept-Encoding` | Revisar reglas de CDN/proxy |
| SqlClient 7: Entra ID en paquete aparte, `ActiveDirectoryPassword` obsoleto | Añadir `Microsoft.Data.SqlClient.Extensions.Azure`; migrar a otro modo de auth |
| `IHost.RunAsync`/`StopAsync` lanzan si falla un `BackgroundService` | Capturar errores dentro de `ExecuteAsync` |
| Cadenas vacías en un proveedor de config posterior sobrescriben valores | Revisar `appsettings.{Env}.json` y variables de entorno vacías |

### Novedades aprovechables

| Feature | Uso en este stack |
|---------|-------------------|
| Union types en cuerpos JSON | Respuestas tipo `Ok \| NotFound \| Problem` sin wrapper; OpenAPI como `anyOf` |
| `[ShortCircuit]` attribute | Endpoints triviales (health, robots) sin pasar por el pipeline |
| Validación asíncrona (`AsyncValidationAttribute`, `IAsyncValidatableObject`, `AddValidation()`) | Unicidad en BD sin bloquear hilos (Minimal APIs) |
| `IOutputCachePolicyProvider` | Políticas de output cache resueltas por request |
| Identity con `TimeProvider` | Tests de expiración de tokens sin esperar |
| Runtime async | Stack traces limpios en cadenas async largas |
