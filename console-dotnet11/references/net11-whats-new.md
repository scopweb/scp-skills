# .NET 11 — What Changed for Console / CLI Tools

> .NET 11 GA: Nov 10 2026 (SDK 11.0.100). Current patch: **11.0.1 / SDK 11.0.101** (Dec 8 2026, 24 CVEs). **STS** — supported until Nov 14 2028.

---

## Runtime

### Runtime-native async
The runtime manages async suspension/resumption instead of compiler-generated state machines: readable stack traces (no `MoveNext` noise), better debugger breakpoints in async methods, fewer allocations on hot paths.

```xml
<!-- net11.0: no EnablePreviewFeatures needed -->
<Features>runtime-async=on</Features>
<!-- opt a project out -->
<UseRuntimeAsync>false</UseRuntimeAsync>
```

The `DOTNET_RuntimeAsync` environment variable is gone.

### Hardware baseline
- x64 JIT/AOT minimum is **x86-64-v2** (SSE4.2, POPCNT…). ReadyToRun code targets **x86-64-v3** (AVX2) on Windows/Linux, so very old CPUs run but lose R2R benefits.
- Old CPUs fail at startup with *"The current CPU is missing one or more of the baseline instruction sets."* Check old VMs and scheduled-task servers before deploying.

### Crash reports
`DOTNET_EnableCrashReport=1` writes an in-process crash report — useful for unattended tools.

---

## Libraries

### `Process` — no more boilerplate for running commands
```csharp
// Run, capture stdout/stderr and the exit code in one call
var output = await Process.RunAndCaptureTextAsync("git", ["status", "--porcelain"]);
if (output.ExitStatus.ExitCode != 0)
    return Result<string>.Fail("git failed");

return Result<string>.Ok(output.StandardOutput);
```

Also new: `Process.Run`/`RunAsync`, `StartAndForget`, `StartDetached`, `KillOnParentExit` (Windows), `WaitForExitStatusAsync`, `Signal(PosixSignal)`, `TryGetProcessById`.

> Pass arguments as a list (as above), never as one concatenated string built from user input.

### Console and environment
- `FORCE_COLOR` is honored: ANSI colors are kept when output is redirected (CI logs).
- **Breaking:** `Environment.GetCommandLineArgs()[0]` now keeps the apphost name as invoked.

### Compression and archives
- ZIP reads validate CRC32 (corrupt entries throw `InvalidDataException`); TAR reads verify header checksums.
- Zstandard in `System.IO.Compression`; span-based `ZLibEncoder`/`GZipEncoder`/`DeflateEncoder`.
- `ZipArchiveEntry.Open(FileAccess)`, encrypted-entry reading.

### System.Text.Json
- C# 15 unions serialize as the active case; `[JsonUnion(TypeClassifier = typeof(JsonUnionTypeStructuralClassifier))]` for same-shape cases.
- `SerializeAsyncEnumerable(..., topLevelValues: true)` writes **JSON Lines** — handy for streaming CLI output.
- `[JsonPolymorphic(InferClosedTypePolymorphism = true)]` for `closed` hierarchies.

### Other useful APIs
- LINQ `FullJoin` and tuple-returning `Join`/`GroupJoin`.
- `Validator.ValidateObjectAsync`, `AsyncValidationAttribute`, `IAsyncValidatableObject`.
- Generic `[LoggerMessage]` methods in the logging source generator.
- `MemoryCacheOptions.TrackStatistics = true` → `dotnet.cache.*` metrics.

---

## Microsoft.Extensions — breaking changes

| Change | What to do |
|--------|-----------|
| `IHost.RunAsync`/`StopAsync` throw when a `BackgroundService` fails | Handle recoverable errors in `ExecuteAsync`; let fatal ones exit non-zero |
| Empty strings in a later config provider override earlier values | Remove empty env vars / empty JSON values that relied on being ignored |
| DI scope disposal aggregates exceptions (`AggregateException`) | Don't catch a specific exception type around scope disposal |
| `FileConfigurationSource.OnLoadException` also fires for IO errors | Review custom handlers |
| Options validation generator reports SYSLIB1205 for explicit `Validate` | Let the generator implement it or remove the attribute |
| Some `Microsoft.Extensions.*` packages are in the shared framework | Remove references flagged with `NU1510` |

---

## SDK

### File-based apps (`dotnet run app.cs`)
Single-file tools without a `.csproj` — good for ops scripts:

```csharp
#!/usr/bin/env dotnet
#:package System.CommandLine@2.0.1
#:property Nullable=enable
#:include Helpers.cs

Console.WriteLine($"Args: {string.Join(' ', args)}");
```

- `#:include` pulls in other `.cs` files (or a `.dll` as a reference); `#:property`, `#:package`, `#:project`, `#:ref` accept metadata.
- `dotnet format app.cs`, `dotnet reference add --file app.cs <project>`; Native AOT outputs are reused when unchanged.
- Promote it to a real project (`.csproj` + tests) once it grows past a script.

### CLI
- `dotnet run -e KEY=VALUE` passes environment variables.
- The CLI host is Native AOT by default (fast `--version`/`--info`/`--help`); opt out with `DOTNET_CLI_ENABLEAOT=false`. MSBuild server is on by default (`DOTNET_CLI_USE_MSBUILD_SERVER=false` to disable).
- CLI telemetry moved from Application Insights to OpenTelemetry.
- `dotnet nuget add source --min-publish-age-hours` — supply-chain guard against freshly published packages.
- `dnx` scripts bypass `global.json` SDK selection.
- Restore no longer searches the global packages folder for a higher version than requested.

### Native AOT
`UseOptimizedPublish` defaults to `false` for AOT projects in .NET 11. On Unix, native library outputs get the `lib` prefix; non-blittable `UnmanagedCallersOnly` signatures are rejected.

---

## C# 15 for CLI code

```csharp
// Union for command outcomes — exhaustive switch maps to exit codes
public sealed record Done(int Processed);
public sealed record Skipped(string Reason);
public sealed record Failed(string Error);
public union RunOutcome(Done, Skipped, Failed);

int ToExitCode(RunOutcome outcome) => outcome switch
{
    Done    => 0,
    Skipped => 0,
    Failed  => 1
};

// Labeled continue instead of flag variables
records: foreach (var file in files)
{
    foreach (var line in File.ReadLines(file))
    {
        if (line.StartsWith('#')) continue records;
    }
}

// Collection expression arguments
HashSet<string> seen = [with(StringComparer.OrdinalIgnoreCase)];
```

`closed` hierarchies and extension indexers are also stable; the memory-safety rules are preview-only.

---

## Migration Checklist (.NET 10 → .NET 11)

- [ ] `global.json` → `11.0.101` (`rollForward: latestPatch`); `TargetFramework` → `net11.0`; `LangVersion` → `15`.
- [ ] `dotnet list package --outdated` — move `Microsoft.Extensions.*` `10.*` → `11.*`; remove packages flagged `NU1510`.
- [ ] System.CommandLine beta code → 2.0 API (`SetAction`, `Required`, `Parse(args).InvokeAsync()`).
- [ ] Review `BackgroundService` error handling (host now throws) and empty configuration values.
- [ ] Verify target machines meet **x86-64-v2**; install the .NET 11 runtime (11.0.1+) on servers running framework-dependent tools.
- [ ] Tests: xUnit v3 (`IAsyncLifetime` returns `ValueTask`), `Microsoft.NET.Test.Sdk` 18.x.
- [ ] Re-run `dotnet publish` for self-contained/AOT tools and compare output size.
