# EF Core & Data Access Patterns

## IDbContextFactory (Required for Blazor Server)

Blazor Server circuits are long-lived. DbContext is NOT thread-safe. Always use the factory pattern.

```csharp
// ✅ Registration
builder.Services.AddDbContextFactory<AppDbContext>(options =>
    options.UseSqlServer(connectionString));

// ✅ Service usage — create and dispose per operation
public sealed class OrderService(
    IDbContextFactory<AppDbContext> contextFactory,
    ILogger<OrderService> logger)
{
    public async Task<List<Order>> GetActiveAsync(CancellationToken ct = default)
    {
        await using var ctx = await contextFactory.CreateDbContextAsync(ct);
        return await ctx.Orders
            .AsNoTracking()
            .Where(o => o.IsActive)
            .OrderByDescending(o => o.Created)
            .ToListAsync(ct);
    }

    public async Task<bool> UpdateStatusAsync(int id, OrderStatus status, CancellationToken ct = default)
    {
        await using var ctx = await contextFactory.CreateDbContextAsync(ct);
        var order = await ctx.Orders.FindAsync([id], ct);
        if (order is null) return false;

        order.Status = status;
        order.Modified = DateTime.UtcNow;
        await ctx.SaveChangesAsync(ct);
        return true;
    }
}
```

```csharp
// ❌ NEVER inject DbContext directly in Blazor Server components
@inject AppDbContext Context  // WRONG — shared across the circuit lifetime
```

---

## Query Optimization

### AsNoTracking for reads

```csharp
// ✅ Read-only queries — always AsNoTracking
var orders = await ctx.Orders
    .AsNoTracking()
    .Where(o => o.CustomerId == customerId)
    .ToListAsync(ct);

// ✅ Global default for read-heavy contexts
ctx.ChangeTracker.QueryTrackingBehavior = QueryTrackingBehavior.NoTracking;
```

### Projections — select only what you need

```csharp
// ✅ Project to DTO
var summaries = await ctx.Orders
    .AsNoTracking()
    .Where(o => o.Year == 2026)
    .Select(o => new OrderSummary(o.Id, o.Code, o.Amount, o.Created))
    .ToListAsync(ct);

// ❌ Loading full entity when you only need 3 fields
var orders = await ctx.Orders.ToListAsync();
var codes = orders.Select(o => o.Code); // Loaded ALL columns for nothing
```

### Split Queries (avoid cartesian explosion)

```csharp
// ✅ When including multiple collections
var order = await ctx.Orders
    .AsSplitQuery()
    .Include(o => o.Items)
    .Include(o => o.Documents)
    .FirstOrDefaultAsync(o => o.Id == id, ct);
```

### Compiled Queries (hot paths)

```csharp
// ✅ For frequently executed queries
private static readonly Func<AppDbContext, int, CancellationToken, Task<Order?>> _getById =
    EF.CompileAsyncQuery((AppDbContext ctx, int id, CancellationToken ct) =>
        ctx.Orders.AsNoTracking().FirstOrDefault(o => o.Id == id));

public Task<Order?> GetByIdAsync(int id, CancellationToken ct)
    => _getById(ctx, id, ct);
```

### Pagination

```csharp
// ✅ Keyset pagination (better than Skip/Take for large datasets)
var nextPage = await ctx.Orders
    .AsNoTracking()
    .Where(o => o.Id > lastSeenId)
    .OrderBy(o => o.Id)
    .Take(pageSize)
    .ToListAsync(ct);

// ✅ Standard pagination (OK for small datasets)
var page = await ctx.Orders
    .AsNoTracking()
    .OrderByDescending(o => o.Created)
    .Skip((pageNumber - 1) * pageSize)
    .Take(pageSize)
    .ToListAsync(ct);
```

---

## EF Core 11 Highlights (Nov 2026)

EF Core 11 requires the .NET 11 SDK and runtime (it does not run on .NET 10 or .NET Framework). The most useful additions for this stack:

### Breaking changes to check first

| Change | Action |
|--------|--------|
| `UseSqlServer` defaults to compatibility level **160** (SQL Server 2022) | Set `o.UseSqlServer(cs, s => s.UseCompatibilityLevel(150))` for older servers, or `170` for SQL Server 2025 features |
| Microsoft.Data.SqlClient **7.0** | Entra ID auth needs `Microsoft.Data.SqlClient.Extensions.Azure`; `ActiveDirectoryPassword` is obsolete |
| `SqlVector<T>` properties not loaded by default | Project them explicitly or set `IsAutoLoaded` |
| `Migrate()` throws when no migrations are found | Suppress `RelationalEventId.MigrationsNotFound` only if intended |
| Scaffolded migration class names include the ID (`_20261118152232_AddBlog`) | Expect CA1707; don't rename by hand |
| Tools packages no longer reference `Microsoft.EntityFrameworkCore.Design` | Reference `.Design` explicitly (`PrivateAssets="all"`) |
| `Property()` no longer configures primitive collections | Use `PrimitiveCollection()` |
| Split queries throw `DbQueryConcurrencyException` on concurrent modification | Wrap in a transaction or use single query |
| Assigning the same owned instance to several navigations throws | Create one instance per navigation |

### SQL Server: full-text search in the model

```csharp
modelBuilder.HasFullTextCatalog("ftCatalog");
modelBuilder.Entity<Customer>()
    .HasFullTextIndex(c => c.FullName)
    .UseKeyIndex("PK_Customers")
    .UseCatalog("ftCatalog");          // migrations emit CREATE FULLTEXT CATALOG/INDEX
```

`FreeTextTable` / `ContainsTable` return key + rank for ranked search.

### SQL Server: JSON

```csharp
// JSON index on a complex property stored as native json
modelBuilder.Entity<Customer>()
    .ComplexProperty(c => c.Contact, b => b.ToJson().HasColumnType("json"))
    .HasIndex("Contact.Address.City");   // CREATE JSON INDEX

// Contains on a primitive collection → JSON_CONTAINS with compat level 170 (else OPENJSON)
options.UseSqlServer(cs, s => s.UseCompatibilityLevel(170));

// JSON_PATH_EXISTS (SQL Server 2022+)
.Where(c => EF.Functions.JsonPathExists(c.Settings, "$.theme"))
```

### Other EF Core 11 additions

- Complex types and JSON columns work with **TPT/TPC** inheritance; keys and indexes can use complex-type paths (`HasKey(c => c.CustomerId.Value)`).
- Temporal tables: map period columns to CLR properties (`HasPeriodStart`/`HasPeriodEnd`).
- LINQ: `FullJoin`, `MaxByAsync`/`MinByAsync`, `List<T>.Exists`, `EF.Functions.DateTrunc()`; leaner SQL (join pruning in split queries, `NULLIF`).
- `ChangeTracker.GetEntriesForState(...)`; analyzer **EF1004** flags `ToAsyncEnumerable` on queries (use `AsAsyncEnumerable`).
- Tooling: `dotnet ef database update <Name> --add` creates and applies a migration in one step; `migrations remove --offline`; `--context "*"` for `database update`/`migrations script`; `LastMigrationId` in the snapshot surfaces branch conflicts.

## Carried over from EF Core 10

Still current in EF Core 11:

### Named query filters (multiple filters per entity)

```csharp
// ✅ Two independent global filters on the same entity
modelBuilder.Entity<Order>()
    .HasQueryFilter("SoftDelete", o => !o.IsDeleted)
    .HasQueryFilter("Tenant", o => o.TenantId == tenantProvider.TenantId);

// ✅ Disable only one filter for a specific query
var includingDeleted = await ctx.Orders
    .IgnoreQueryFilters(["SoftDelete"])   // tenant filter still applies
    .AsNoTracking()
    .ToListAsync(ct);
```

> Before EF Core 10 an entity could only have **one** query filter and `IgnoreQueryFilters()` was all-or-nothing — a common source of tenant-leak bugs.

### SQL Server 2025 JSON columns

```csharp
// ✅ Map to the native `json` column type (SQL Server 2025)
modelBuilder.Entity<Order>()
    .OwnsOne(o => o.Metadata, b => b.ToJson());   // stored/queried as JSON
```

### SQL Server 2025 VECTOR columns

EF Core supports the SQL Server 2025 `VECTOR` type (via `Microsoft.Data.SqlClient`'s `SqlVector`) for similarity search — map the column type explicitly and use `EF.Functions.VectorDistance(...)` in LINQ. EF Core 11 adds `HasVectorIndex`, `VectorSearch` and `WithApproximate` (experimental, EF9105) and stops loading `SqlVector<T>` columns by default.

### LINQ improvements

General translation improvements — as always, verify generated SQL for hot paths with `.ToQueryString()` / logging.

---

## SQL Server Specifics

### Raw SQL when EF falls short

```csharp
// ✅ FormattableString — parameterized automatically
var orders = await ctx.Orders
    .FromSqlInterpolated($"""
        SELECT * FROM Pedidos
        WHERE CodiGDP LIKE {pattern}
        AND SerieGDP = {serie}
    """)
    .AsNoTracking()
    .ToListAsync(ct);

// ✅ Execute raw SQL for complex operations
await ctx.Database.ExecuteSqlInterpolatedAsync($"""
    UPDATE Pedidos SET EstatPedido = {newStatus}
    WHERE ID = {orderId}
""", ct);
```

### Views (C1-C6 convention)

```csharp
// ✅ Map views in DbContext — read-only, no key tracking
modelBuilder.Entity<C4PedidosView>(entity =>
{
    entity.HasNoKey();
    entity.ToView("C4PedidosRepresentant");
});

// ✅ Query views
var view = await ctx.Set<C4PedidosView>()
    .FromSqlRaw("SELECT * FROM C4PedidosRepresentant WHERE RepID = @p0", repId)
    .AsNoTracking()
    .ToListAsync(ct);
```

### Stored Procedures

```csharp
// ✅ Call stored procedures
var result = await ctx.Database
    .SqlQueryRaw<SpResult>("EXEC sp_GetOrderSummary @OrderId = {0}", orderId)
    .ToListAsync(ct);
```

---

## FILESTREAM / Blob Storage

Pattern: separate blob tables (`*_Blobs`) with FILESTREAM columns.

```csharp
// ✅ Service pattern for document management
public sealed class DocumentService(
    IDbContextFactory<AppDbContext> contextFactory,
    ILogger<DocumentService> logger)
{
    public async Task<byte[]?> GetDocumentAsync(int documentId, CancellationToken ct = default)
    {
        await using var ctx = await contextFactory.CreateDbContextAsync(ct);
        var blob = await ctx.DocumentBlobs
            .AsNoTracking()
            .Where(b => b.DocumentId == documentId)
            .Select(b => b.Content)
            .FirstOrDefaultAsync(ct);
        return blob;
    }

    public async Task SaveDocumentAsync(int documentId, byte[] content, string fileName, CancellationToken ct = default)
    {
        await using var ctx = await contextFactory.CreateDbContextAsync(ct);
        var blob = new DocumentBlob
        {
            DocumentId = documentId,
            Content = content,
            FileName = fileName,
            Created = DateTime.UtcNow
        };
        ctx.DocumentBlobs.Add(blob);
        await ctx.SaveChangesAsync(ct);
    }
}
```

---

## Transactions

```csharp
// ✅ Explicit transaction for multi-step operations
public async Task TransferOrderAsync(int orderId, int newRepId, CancellationToken ct = default)
{
    await using var ctx = await contextFactory.CreateDbContextAsync(ct);
    await using var transaction = await ctx.Database.BeginTransactionAsync(ct);
    try
    {
        var order = await ctx.Orders.FindAsync([orderId], ct)
            ?? throw new InvalidOperationException($"Order {orderId} not found");

        order.RepresentantId = newRepId;
        order.Modified = DateTime.UtcNow;

        ctx.AuditLogs.Add(new AuditLog
        {
            EntityId = orderId,
            Action = "Transfer",
            Details = $"Rep changed to {newRepId}"
        });

        await ctx.SaveChangesAsync(ct);
        await transaction.CommitAsync(ct);
    }
    catch
    {
        await transaction.RollbackAsync(ct);
        throw;
    }
}
```

---

## Type Casting (SQL Server ↔ C#)

Common gotcha: SQL Server `tinyint` maps to C# `byte`, not `int`.

```csharp
// ✅ Map column types explicitly when needed
modelBuilder.Entity<Order>(entity =>
{
    entity.Property(e => e.Status)
        .HasColumnType("tinyint");
});

// ✅ In raw SQL, CAST to avoid materialization errors
var items = await ctx.Database
    .SqlQueryRaw<StatusDto>("""
        SELECT CAST(EstatPedido AS int) AS Status, COUNT(*) AS Count
        FROM Pedidos
        GROUP BY EstatPedido
    """)
    .ToListAsync(ct);
```

---

## Migrations

```bash
# Add migration
dotnet ef migrations add AddOrderTracking --project Data --startup-project Web

# Update database
dotnet ef database update --project Data --startup-project Web

# Generate SQL script (for production)
dotnet ef migrations script --idempotent --project Data --startup-project Web -o migration.sql
```

Best practices:
- Always review generated migration before applying
- Use `--idempotent` scripts for production
- Never auto-migrate in production (`Database.Migrate()` in startup)
- Keep migrations small and focused
