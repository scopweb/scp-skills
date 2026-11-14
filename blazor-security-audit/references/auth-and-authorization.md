# Authentication & Authorization — Blazor Server .NET 10

## Table of Contents

1. [Authentication Schemes](#authentication-schemes)
2. [ASP.NET Core Identity](#aspnet-core-identity)
3. [Cookie Configuration](#cookie-configuration)
4. [OAuth2 / OIDC](#oauth2--oidc)
5. [Authorization Patterns](#authorization-patterns)
6. [Passkeys / WebAuthn (.NET 10)](#passkeys--webauthn)
7. [AuthenticationStateProvider](#authenticationstateprovider)
8. [Common Vulnerabilities](#common-vulnerabilities)

---

## Authentication Schemes

Blazor Server authenticates at circuit start via the SignalR connection. The auth context persists for the circuit lifetime and is re-evaluated on reconnection.

### Cookie Authentication (most common for internal apps)

```csharp
builder.Services.AddAuthentication(CookieAuthenticationDefaults.AuthenticationScheme)
    .AddCookie(options =>
    {
        options.LoginPath = "/Account/Login";
        options.LogoutPath = "/Account/Logout";
        options.AccessDeniedPath = "/Account/AccessDenied";
        options.ExpireTimeSpan = TimeSpan.FromHours(8);
        options.SlidingExpiration = true;
        options.Cookie.HttpOnly = true;
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
        options.Cookie.SameSite = SameSiteMode.Strict;
        options.Cookie.Name = ".MyApp.Auth";
    });
```

**Security rules for cookies:**
- `HttpOnly = true` — Prevents JS access (XSS mitigation)
- `SecurePolicy = Always` — Only sent over HTTPS
- `SameSite = Strict` — CSRF protection (use Lax if cross-site auth needed)
- Custom cookie name — Avoids fingerprinting default names
- Reasonable expiration — 8h for work apps, shorter for sensitive

### Identity-Based (recommended for user management)

```csharp
builder.Services.AddDbContext<AppDbContext>(o =>
    o.UseSqlServer(connectionString));

builder.Services.AddDefaultIdentity<ApplicationUser>(options =>
{
    // Password policy
    options.Password.RequiredLength = 12;
    options.Password.RequireDigit = true;
    options.Password.RequireLowercase = true;
    options.Password.RequireUppercase = true;
    options.Password.RequireNonAlphanumeric = true;
    options.Password.RequiredUniqueChars = 4;

    // Lockout
    options.Lockout.DefaultLockoutTimeSpan = TimeSpan.FromMinutes(15);
    options.Lockout.MaxFailedAccessAttempts = 5;
    options.Lockout.AllowedForNewUsers = true;

    // User
    options.User.RequireUniqueEmail = true;
    options.SignIn.RequireConfirmedEmail = true;
})
.AddRoles<IdentityRole>()
.AddEntityFrameworkStores<AppDbContext>();
```

**Identity UI — dos variantes, ambas válidas:**

- **Blazor Web App template (.NET 8+)**: Identity se genera como componentes Razor en `Components/Account/` renderizados con **static SSR** (no interactivos). Deben seguir siendo estáticos: `SignInManager` necesita un `HttpContext` real para emitir la cookie, así que **no** les pongas `@rendermode InteractiveServer`.
- **Default UI clásica** (`AddDefaultIdentity` + `Microsoft.AspNetCore.Identity.UI`): Razor Pages en `Areas/Identity`. También válida dentro de una app Blazor.

### Scaffolded Identity — CVE-2026-118741 (nov-2026, High, CVSS 8.1)

Las plantillas/scaffolding de Identity generaban `ForgotPassword` y `ResendEmailConfirmation`
(Razor Pages **y** sus equivalentes Blazor en `Components/Account/Pages`) enviando el correo a la
dirección **recibida en la petición** en lugar de a la almacenada en la cuenta (CWE-640).
**El fallo está en el código generado de la app: ni el runtime ni actualizar las herramientas lo
reparan.**

Check de auditoría — buscar en ambos handlers el destinatario del envío:

```csharp
// ❌ Generado por plantillas <= 10.0.14
await EmailSender.SendPasswordResetLinkAsync(user, Input.Email, callbackUrl);

// ✅ Mantener Input.Email solo para localizar la cuenta; enviar a la dirección almacenada
var email = await UserManager.GetEmailAsync(user)
    ?? throw new InvalidOperationException("User has no stored email.");
await EmailSender.SendPasswordResetLinkAsync(user, email, callbackUrl);
```

- Aplica igual a `SendConfirmationLinkAsync` y a `IEmailSender.SendEmailAsync(Input.Email, …)` en Razor Pages (`_userManager`).
- No tocar la búsqueda de usuario, las respuestas de "usuario inexistente", las comprobaciones de confirmación ni la generación del token.
- Reaplicar el arreglo si se vuelve a ejecutar el scaffolding. Herramientas corregidas: SDK 10.0.404 (`Microsoft.DotNet.Web.ProjectTemplates.10.0` 10.0.15), `Microsoft.VisualStudio.Web.CodeGeneration.Design` / `CodeGenerators.Mvc` 10.0.3, `dotnet-scaffold` 20.3.0.
- Apps sin Identity scaffolded (cookie propia, OIDC puro) no están afectadas.

---

## OAuth2 / OIDC

For external identity providers (Microsoft Entra, Google, etc.):

```csharp
builder.Services.AddAuthentication(options =>
{
    options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
    options.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
})
.AddCookie()
.AddOpenIdConnect(options =>
{
    options.Authority = "https://login.microsoftonline.com/{tenant-id}/v2.0";
    options.ClientId = builder.Configuration["AzureAd:ClientId"];
    options.ClientSecret = builder.Configuration["AzureAd:ClientSecret"];
    options.ResponseType = "code";
    options.SaveTokens = true;
    options.Scope.Add("openid");
    options.Scope.Add("profile");
    options.TokenValidationParameters.ValidateIssuer = true;
});
```

**Never store ClientSecret in appsettings.json** — Use User Secrets (dev) or Key Vault (prod).

---

## Authorization Patterns

### Page-level authorization

```razor
@page "/admin/dashboard"
@attribute [Authorize(Roles = "Admin")]

<!-- Or with policy -->
@attribute [Authorize(Policy = "RequireAdminRole")]
```

### Component-level

```razor
<AuthorizeView Roles="Admin">
    <Authorized>
        <AdminPanel />
    </Authorized>
    <NotAuthorized>
        <p>Access denied.</p>
    </NotAuthorized>
</AuthorizeView>
```

### Policy-based (recommended over roles for complex scenarios)

```csharp
builder.Services.AddAuthorizationBuilder()
    .AddPolicy("RequireAdminRole", policy =>
        policy.RequireRole("Admin"))
    .AddPolicy("CanEditOrders", policy =>
        policy.RequireClaim("Permission", "Orders.Edit"))
    .AddPolicy("MinimumAge", policy =>
        policy.Requirements.Add(new MinimumAgeRequirement(18)));
```

### Service-level authorization

```csharp
public sealed class OrderService(
    IDbContextFactory<AppDbContext> contextFactory,
    IAuthorizationService authService,
    AuthenticationStateProvider authStateProvider)
{
    public async Task<Result<Order>> DeleteOrderAsync(int id, CancellationToken ct)
    {
        var authState = await authStateProvider.GetAuthenticationStateAsync();
        var user = authState.User;

        var authResult = await authService.AuthorizeAsync(user, "CanDeleteOrders");
        if (!authResult.Succeeded)
            return Result<Order>.Failure("Not authorized to delete orders");

        // proceed with deletion...
    }
}
```

---

## Passkeys / WebAuthn (.NET 10)

.NET 10 adds built-in support for passwordless authentication:

```csharp
// Program.cs — no existe AddPasskeys() en la API RTM (era un nombre de las previews).
// Los passkeys se activan con el esquema v3 de Identity + una migración EF (tabla AspNetUserPasskeys).
builder.Services.AddIdentityCore<ApplicationUser>(options =>
    {
        options.SignIn.RequireConfirmedAccount = true;
        options.Stores.SchemaVersion = IdentitySchemaVersions.Version3;
    })
    .AddEntityFrameworkStores<AppDbContext>()
    .AddSignInManager()
    .AddDefaultTokenProviders();

builder.Services.Configure<IdentityPasskeyOptions>(options =>
{
    options.ServerDomain = "app.example.com"; // Relying Party ID — fijarlo explícitamente en producción
});
```

Puntos de auditoría:

- Solo la plantilla **Blazor Web App** trae endpoints y UI de passkeys; en MVC/Razor Pages hay que portarlos.
- **`ServerDomain` (RP ID)**: si no se fija, se deriva del host de la petición → exige validación de Host header (`AllowedHosts` ≠ `*`, y cabeceras reenviadas correctas tras ARR/YARP). Un RP ID de dominio padre (`example.com`) hace válido el passkey en **todos** los subdominios: no usarlo si alguno sirve contenido no confiable.
- La implementación **no valida attestation statements** por defecto y está limitada a escenarios de autenticación de Identity (no es una librería WebAuthn completa).
- Requiere contexto seguro (HTTPS) y la migración del esquema v3 aplicada.
- Los passkeys son un factor primario resistente a phishing; mantener un flujo de recuperación de cuenta igual de robusto (ver CVE-2026-118741 arriba).

---

## AuthenticationStateProvider

### Security stamp revalidation (default template — keep it!)

The `IdentityRevalidatingAuthenticationStateProvider` revalidates the security stamp every 30 minutes for connected circuits. This detects if a user's security context changed (password change, role change, etc.).

**Do NOT remove or replace this** unless you understand the implications. If the revalidation interval is too long, a compromised account could stay active.

```csharp
// Default: revalidates every 30 minutes
// For high-security apps, consider reducing to 5-10 minutes
// Trade-off: more frequent DB queries vs faster invalidation
```

---

## Common Vulnerabilities

Corresponden principalmente a **OWASP Top 10:2025** A07 (Authentication Failures) y A01 (Broken Access Control).

| Vulnerability | Impact | Detection |
|--------------|--------|-----------|
| Missing `[Authorize]` on pages | Unauthorized access | Search for `@page` without `[Authorize]` |
| `[AllowAnonymous]` on sensitive pages | Auth bypass | Audit all `[AllowAnonymous]` usages |
| No account lockout | Brute force attacks | Check Identity options |
| Weak password policy | Account compromise | Check `Password.RequiredLength` |
| No email confirmation | Fake account creation | Check `SignIn.RequireConfirmedEmail` |
| Token/secret in appsettings | Credential exposure | Scan for API keys, connection strings |
| Missing HTTPS on auth endpoints | Credential interception | Check `Cookie.SecurePolicy` |
| Custom AuthStateProvider bugs | Auth bypass | Review custom implementations carefully |
| Scaffolded `ForgotPassword`/`ResendEmailConfirmation` mailing `Input.Email` (CVE-2026-118741) | Account takeover via reset link sent to attacker address | Grep `Input.Email` in `SendPasswordResetLinkAsync` / `SendConfirmationLinkAsync` / `SendEmailAsync` calls |
| `@rendermode InteractiveServer` on Identity account components | Sign-in cookie cannot be issued / broken auth flow | Check `Components/Account/**` stays static SSR |
