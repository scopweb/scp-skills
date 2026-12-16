# C# 15 Features (.NET 11)

C# 15 is the default language version for `net11.0` with SDK 11.0.1xx. Everything below is **stable** except memory safety, which needs `<LangVersion>preview</LangVersion>`. C# 14 features (extension blocks, `field`, `?.=`) are in [csharp-14.md](csharp-14.md).

## Union Types

A value that is exactly one of a fixed set of types. Each case converts implicitly to the union, and `switch` is checked for exhaustiveness.

```csharp
public sealed record Loading;
public sealed record Loaded(IReadOnlyList<OrderDto> Orders);
public sealed record Failed(string Message);

public union LoadState(Loading, Loaded, Failed);

private LoadState _state = new Loading();

protected override async Task OnInitializedAsync()
{
    var result = await OrderService.GetActiveAsync(_cts.Token);
    _state = result.IsSuccess ? new Loaded(result.Value!) : new Failed(result.Error!);
}
```

```razor
@switch (_state)
{
    case Loading:
        <p>Cargando...</p>
        break;
    case Loaded l:
        <OrderGrid Orders="l.Orders" />
        break;
    case Failed f:
        <p class="text-danger">@f.Message</p>
        break;
}
```

```csharp
// ✅ Exhaustive switch expression — adding a case breaks the build where it isn't handled
string Describe(LoadState s) => s switch
{
    Loading  => "loading",
    Loaded l => $"{l.Orders.Count} orders",
    Failed f => f.Message
};

// ❌ A discard arm hides new cases
string Describe(LoadState s) => s switch { Loaded l => "ok", _ => "?" };
```

### Unions in Blazor

- **Supported** (JSON via `System.Text.Json`): JS interop arguments/results, `PersistentComponentState`, prerendered component parameters, SignalR `JsonHubProtocol`.
- **Not supported**: SignalR MessagePack or Newtonsoft.Json protocols; route, query, header and form binding.
- STJ writes the active case directly (no wrapper). When two object cases share the same JSON shape, add `[JsonUnion(TypeClassifier = typeof(JsonUnionTypeStructuralClassifier))]` (selects by root property names; throws `JsonException` on zero or several matches) or write a `JsonTypeClassifierFactory`.

> Unions vs `Result<T>` (`Extct.DTO`): keep `Result<T>` as the service contract — it carries the UI `Message` channel. Use unions for **UI state** and for closed sets of DTO shapes.

## Closed Hierarchies

`closed` on a class means only the declaring assembly can derive from it. The class is implicitly `abstract` (can't combine with `sealed`, `static` or explicit `abstract`), and `switch` over it is exhaustive.

```csharp
public closed record OrderEvent;
public sealed record OrderPlaced(int OrderId) : OrderEvent;
public sealed record OrderCancelled(int OrderId, string Reason) : OrderEvent;

string Log(OrderEvent e) => e switch
{
    OrderPlaced p    => $"placed {p.OrderId}",
    OrderCancelled c => $"cancelled {c.OrderId}: {c.Reason}"
};
```

> Exhaustiveness is not transitive: an intermediate base must also be `closed` for its subtypes to count. With STJ, `[JsonPolymorphic(InferClosedTypePolymorphism = true)]` infers the derived types (explicit `[JsonDerivedType]` replaces the inference).

## Collection Expression Arguments

`with(...)` as the first element passes constructor arguments:

```csharp
List<OrderDto> page = [with(capacity: rows.Count), .. rows];
HashSet<string> roles = [with(StringComparer.OrdinalIgnoreCase), "Admin", "admin"]; // 1 element
Dictionary<string, int> totals = [with(StringComparer.Ordinal)];
```

## Extension Indexers

Indexers inside an `extension(...)` block (named receiver required):

```csharp
public static class GridExtensions
{
    extension(IReadOnlyList<OrderDto> orders)
    {
        public OrderDto? this[string code] => orders.FirstOrDefault(o => o.Code == code);
    }
}

var order = _orders["PED-0042"];
```

## Labeled `break` / `continue`

Labels go on the loop or `switch` statement; replaces flag variables and `goto` (IDE0410 suggests it).

```csharp
validate: foreach (var order in orders)
{
    foreach (var line in order.Lines)
    {
        if (line.Quantity <= 0)
        {
            errors.Add(order.Code);
            continue validate;
        }
    }
}
```

## Memory Safety (preview — don't use in production)

`<LangVersion>preview</LangVersion>` plus the `updated-memory-safety-rules` feature: `&`, `fixed`, `stackalloc` to pointer and `sizeof` no longer need `unsafe`; `unsafe(expr)` scopes one expression; `unsafe` on a member means callers need an unsafe context. Irrelevant for typical Blazor Server code.
