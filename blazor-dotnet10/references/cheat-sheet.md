# Blazor Server .NET 10 — Cheat Sheet

Quick reminder card. For the full reasoning, read [SKILL.md](../SKILL.md) and the linked reference files.

## The 5 Patterns You Use Every Day

### 1. EF Core — service + `IDbContextFactory`

```csharp
public sealed class OrderService(IDbContextFactory<AppDbContext> contextFactory)
{
    public async Task<Order?> GetByIdAsync(int id, CancellationToken ct = default)
    {
        await using var ctx = await contextFactory.CreateDbContextAsync(ct);
        return await ctx.Orders.AsNoTracking().FirstOrDefaultAsync(o => o.Id == id, ct);
    }
}
// builder.Services.AddDbContextFactory<AppDbContext>(o => o.UseSqlServer(cs));
// NEVER: @inject AppDbContext in a component
```

### 2. Dapper — service + `IDbConnectionFactory` + `CommandDefinition`

```csharp
await using var conn = await connectionFactory.CreateConnectionAsync(ct);
var rows = await conn.QueryAsync<OrderDto>(
    new CommandDefinition(sql, new { Active = "Active" }, cancellationToken: ct));
return rows.AsList(); // materialize at the boundary — never return lazy IEnumerable
// NEVER: sync Query/Execute in Blazor Server (blocks the circuit)
```

### 3. Prerender → interactive handoff — `PersistentComponentState`

```csharp
_sub = State.RegisterOnPersisting(PersistAsync);
if (!State.TryTakeFromJson<List<OrderDto>>("orders", out var saved))
    _orders = await OrderService.GetAllAsync();
else
    _orders = saved!;
// Without this, data is fetched TWICE (prerender + circuit)
```

### 4. External callbacks — `InvokeAsync`

```csharp
// Timer / SignalR / event → marshal back to the circuit
await InvokeAsync(() => { _message = data; StateHasChanged(); });
// After OnInitializedAsync/OnParametersSetAsync Blazor re-renders automatically
```

### 5. Domain errors — `Result<T>`

```csharp
return order is not null
    ? Result<Order>.Success(order)
    : Result<Order>.Failure("Order not found");
// Exceptions only for infrastructure failures, never for domain errors
```

## MANDATORY — condensed

| ✅ ALWAYS | ❌ NEVER |
|----------|---------|
| Service + `IDbContextFactory` / `IDbConnectionFactory` | DbContext or `new SqlConnection` in a component |
| `*Async` + `CancellationToken` everywhere | Sync calls, `.Result`, `.Wait()` |
| `.AsNoTracking()` / `.AsList()` at service boundary | Tracked reads, lazy `IEnumerable` returns |
| `<EditForm>` + `DataAnnotationsValidator` | HTML `<form>` |
| `[Parameter, EditorRequired]` | Parameter without default |
| `SemaphoreSlim(1,1)` on submit handlers | Letting users fire the same handler N times |
| `<ErrorBoundary>` at app level | Unhandled exception → yellow screen |
| `IAsyncDisposable` for CTS/timers | Forgetting to dispose |
| `DateTime.UtcNow` | `DateTime.Now` |
| `HybridCache.GetOrCreateAsync` | Raw `IMemoryCache` for shared state |
| `app.MapStaticAssets()` | `UseStaticFiles()` only |
| `/health/live` (no deps) + `/health/ready` (DB+cache) | DB checks in `/live` |
| Service check + `[Authorize]` + tenant filter | UI-only authorization |
| `ItemsProvider` + `Virtualize` for >1k rows | In-memory `IQueryable` for the whole table |
| Runtime ≥ 10.0.15, SDK ≥ 10.0.404 | Running an unpatched 10.0.x (CVE-2026-114146 SignalR EoP, CVE-2026-111497, CVE-2026-70197) |

## Version Pins (Nov 2026)

```json
// global.json
{ "sdk": { "version": "10.0.404", "rollForward": "latestPatch" } }
```

```xml
<TargetFramework>net10.0</TargetFramework>
<LangVersion>14</LangVersion>
<RuntimeFrameworkVersion>10.0.15</RuntimeFrameworkVersion> <!-- optional -->
```

> SDK 10.0.404 ships runtime 10.0.15. The old `10.0.302` (3xx) pin stops at 10.0.303 and **cannot** reach 10.0.15.
> Minimum runtime for Blazor Server: **10.0.15** (CVE-2026-114146 Critical SignalR identity-binding EoP; plus CVE-2026-111497 Brotli OOB write and CVE-2026-70197 socket memory corruption from 10.0.14).
> If the solution hosts Blazor WASM: pin `Microsoft.AspNetCore.Components.WebAssembly.Server` and `...WebAssembly.DevServer` to ≥ `10.0.14` (current `10.0.15`) (CVE-2026-102870).
> Scaffolded Identity UI: fix `ForgotPassword` / `ResendEmailConfirmation` to mail `UserManager.GetEmailAsync(user)` (CVE-2026-118741 — generated code, no runtime fix).
> .NET 11 is GA (Nov 10, 2026) but this skill stays on .NET 10 LTS; EF Core 11 requires .NET 11.
