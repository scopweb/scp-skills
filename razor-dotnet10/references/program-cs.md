# Program.cs — Razor Pages + API + Auth Pipeline

> Targeted at **.NET 10.0.15** (SDK 10.0.404, C# 14). Pair with [`global.json`](../SKILL.md#pin-sdk-with-globaljson) and `RuntimeFrameworkVersion` in `Directory.Build.props`.
>
> **Security:** minimum runtime/SDK, the CVE list and the upgrade checklist are in [security-baseline.md](security-baseline.md) — not duplicated here. Two items touch this pipeline directly: audit `UseRequestDecompression()` and any `HttpClientHandler.AutomaticDecompression` (CVE-2026-111497), and rotate the Data Protection key ring if the app ever ran on 10.0.0–10.0.6 (CVE-2026-40372).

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

// Output cache (nativo desde .NET 7)
builder.Services.AddOutputCache(o =>
{
    o.AddPolicy("ProductDetail", b => b.SetVaryByQuery("id").Expire(TimeSpan.FromMinutes(1)));
    o.AddPolicy("PublicList",   b => b.Expire(TimeSpan.FromMinutes(5)));
});

// Rate limiting (nativo desde .NET 7 — shared framework, sin paquete NuGet)
// OJO: un limiter con nombre NO particionado es un único contador para TODOS los clientes.
// Para límite por usuario/IP usa AddPolicy + RateLimitPartition (y UseForwardedHeaders tras un proxy).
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
    o.Password.RequiredLength = 12; // alineado con blazor-security-audit (≥ 12)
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
    // .NET 10 handles 401/403 for known API endpoints using metadata.
    // Keep the default redirect events.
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

// OpenAPI — nativo en .NET 10 (sin Swashbuckle)
builder.Services.AddOpenApi();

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
app.MapStaticAssets();           // endpoints para assets del build; UseStaticFiles para archivos fuera del manifiesto
app.UseRouting();
app.UseRateLimiter();            // limitador compartido; si particiona por usuario, mover tras UseAuthentication
app.UseAuthentication();         // ← SIEMPRE antes de UseAuthorization
app.UseAuthorization();
app.UseOutputCache();            // la política por defecto no cachea respuestas autenticadas

app.MapRazorPages();
app.MapControllers().RequireRateLimiting("api");

app.Run();
```

> **Orden importa.** Pipeline arriba-orden-abajo:
> 1. `MapStaticAssets()` registra endpoints; no corta el pipeline como `UseStaticFiles()`. Usa este último para contenido fuera del manifiesto.
> 2. Routing
> 3. Rate limiting: tras routing; tras Authentication si la partición usa `HttpContext.User`. La política "api" se aplica a los controllers.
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
>
> `TrustServerCertificate=True` es solo para SQL Server local de desarrollo: en producción desactiva la validación del certificado (MITM) y `blazor-security-audit` lo marca como hallazgo.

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

## .NET 11 — GA, optional upgrade

> **.NET 11.0.0 / SDK 11.0.100 son GA desde el 10-nov-2026** (STS — soporte hasta nov-2028; las fuentes discrepan entre el 9 y el 14), con C# 15 y EF Core 11 (que exige .NET 11). .NET 8 y .NET 9 quedaron fuera de soporte ese día.
> .NET 10 LTS → soporte hasta el **14-nov-2028**. Este skill sigue en .NET 10; el resumen de "qué mirar antes de migrar" está en `SKILL.md`.
>
> Las dos tablas siguientes se capturaron de las notas de **RC2** y **no se han revalidado contra GA** — contrastar con la página oficial de breaking changes de .NET 11 antes de migrar.

| Feature | Impacto en este stack |
|---------|----------------------|
| `Runtime Async V2` | Elimina deadlocks al mezclar async con primitivas síncronas legacy |
| `Identity TimeProvider` | Identity usa `TimeProvider` — mejor testabilidad para expiración de tokens |
| `Passkeys AAGUID inference` | Nombres automáticos para passkeys hardware (Windows Hello, iCloud, etc.) |
| `OpenAPI 3.2` | `AddOpenApi()` genera OpenAPI 3.2 **por defecto** — fijar la versión o regenerar clientes/snapshots |
| Mínimo de CPU | x64 exige x86-64-v2, Windows Arm64 exige LSE — el runtime no arranca en CPUs anteriores |
| `Native OpenTelemetry en ASP.NET Core` | Tracing integrado sin paquetes adicionales |
| `IOutputCachePolicyProvider` | Políticas de output cache personalizadas por request |
| `C# 15 collection expression args` | `List<T> items = [with(capacity: n), ..source]` |
| `Microsoft.AspNetCore.Grpc.AspNetCore 3.x` | Solo si se añade gRPC |
| `CoreCLR for WebAssembly` | Solo relevante si se añade Blazor WASM más adelante |

### Cambios en RC2 que rompen (ASP.NET Core)

| Cambio | Impacto |
|--------|---------|
| `AddRazorRuntimeCompilation` — sobrecargas restantes obsoletas | Nuevo aviso `ASPDEPR003` al recompilar. Quita el paquete en producción; usa Hot Reload en desarrollo |
| `IValidationMessageFormatter` eliminado | Los atributos de validación personalizados deben sobrescribir `ValidationAttribute.FormatMessage(string format, string name)` |
| QuickGrid `AnchorMode` / `ItemComparer` ya no experimentales | Dejan de marcado `[Experimental("ASP0030")]` — ya no hay que suprimir el diagnóstico |
| Kestrel rechaza saltos de línea en trailers HTTP/2 y en entradas de la tabla HPACK dinámica | Endurecimiento del servidor HTTP |
| `Microsoft.AspNetCore.Authentication.DeviceBoundSessions` (experimental) retirada | La configuración de RC1 no se puede arrastrar; usa un esquema soportado |

Ruta de migración .NET 10 → .NET 11: cambiar `TargetFramework`, subir los paquetes `Microsoft.*` a 11.0.x (quitar cualquier `11.0.0-rc.*`), mover el pin de `global.json` a `11.0.100` y repasar las tablas anteriores.
