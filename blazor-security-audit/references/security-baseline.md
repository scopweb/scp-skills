# Security Baseline — versiones mínimas y CVE (.NET 10, Blazor Server)

**Fuente única de versiones y CVE de este skill.** El resto de ficheros dicen "mínimo del baseline"
y apuntan aquí. Última actualización: **14-nov-2026** (release 10.0.15).

## Mínimos exigibles

| | Valor |
|---|---|
| Runtime (`Microsoft.AspNetCore.App`) | **≥ 10.0.15** (10-nov-2026) |
| SDK | **≥ 10.0.404** (banda 4xx) o **10.0.115** (banda 1xx) |
| Visual Studio (equipos dev / agentes de build) | ≥ 18.11.4 |
| TFMs soportados | `net10.0` (LTS hasta 14-nov-2028), `net11.0` (GA 10-nov-2026). **.NET 8 y .NET 9 fuera de soporte desde el 10-nov-2026** |

**Severidad**: runtime o SDK por debajo del mínimo = hallazgo **High** por sí solo (valorar
**Critical** si la app es accesible desde Internet, por CVE-2026-114146). Un proyecto en `net8.0` /
`net9.0` = **High**.

"Corregido en 10.0.x" es historia: lo exigible es siempre el mínimo de arriba, no el parche en el
que se corrigió cada CVE.

```bash
dotnet --list-runtimes   # Microsoft.AspNetCore.App >= 10.0.15 — en CADA host
dotnet --version         # SDK >= 10.0.404 (o 10.0.115) — en cada agente de build
dotnet list package --vulnerable --include-transitive
dotnet list package --include-transitive | findstr /i "System.Formats.Cbor"   # >= 10.0.15
```

Banda de SDK: la 3xx termina en 10.0.303 (runtime 10.0.10). Un `global.json` pineado a 10.0.302/303
con `rollForward: latestPatch` **nunca** llega al runtime parcheado → hallazgo.

## CVE que NO se arreglan actualizando el runtime

Son los que más se escapan en auditoría: el host puede estar al día y la app seguir siendo vulnerable.

| CVE | Qué | Qué comprobar | Severidad |
|-----|-----|---------------|-----------|
| **CVE-2026-118741** (nov-2026, CVSS 8.1) | `ForgotPassword` / `ResendEmailConfirmation` scaffolded (Razor Pages y `Components/Account`) envían el correo a la dirección de la petición, no a la almacenada | Destinatario en `SendPasswordResetLinkAsync` / `SendConfirmationLinkAsync` / `SendEmailAsync`: debe ser `UserManager.GetEmailAsync(user)`, no `Input.Email`. Detalle en [auth-and-authorization.md](auth-and-authorization.md). Herramientas corregidas (no reparan código ya generado): SDK 10.0.404, `Microsoft.VisualStudio.Web.CodeGeneration.Design` 10.0.3, `dotnet-scaffold` 20.3.0 | High |
| **CVE-2026-118747** (nov-2026) | DoS en `System.Formats.Cbor` (paquete versionado aparte) | Paquete ≥ 10.0.15, directo o transitivo (librerías WebAuthn/COSE) | Medium |
| **CVE-2026-102870** (oct-2026) | RCE en el depurador de Blazor WebAssembly; la build del 13-oct no lo corregía del todo | Solo si la solución sirve WASM: `Microsoft.AspNetCore.Components.WebAssembly.Server` y `.DevServer` con versión exacta ≥ 10.0.14 (no `10.*`) | High |
| **CVE-2026-40372** (corregido 10.0.7) | Bypass HMAC en Data Protection; los tokens falsificados en 10.0.0–10.0.6 siguen siendo válidos tras actualizar | Si la app llegó a correr en 10.0.0–10.0.6: ¿se rotó el key ring? Detalle en [deployment-and-infra.md](deployment-and-infra.md) | High |
| **CVE-2026-114148** (oct-2026) | Ownership incorrecto en tarballs Linux de .NET 10 compilados desde fuente | Solo builds propios de .NET: reaplicar ownership | Low |
| RCE de Visual Studio (CVE-2026-114151, -114152, -118745, -114158, -114159; nov-2026) | Exposición en equipos de desarrollo y agentes de build | Visual Studio ≥ 18.11.4 | Medium |

## CVE corregidos por el runtime

| CVE | Corregido en | Impacto en Blazor Server | Dónde mirar |
|-----|--------------|--------------------------|-------------|
| **CVE-2026-114146** (**Critical**, CVSS 9.0) | 10.0.15 | Conexiones SignalR no ligadas de forma consistente a la identidad negociada: mensajes inyectados ejecutan invocaciones de Hub como la víctima. El advisory nombra SignalR; aplicarlo a todo circuito Blazor Server es **inferencia** (circuito = conexión SignalR). Sin mitigación por configuración. Self-contained y contenedores: recompilar y redesplegar | [circuit-and-signalr.md](circuit-and-signalr.md) |
| CVE-2026-70175 (EoP ASP.NET Core) | 10.0.13, **re-listado en 10.0.15** | Motivo del re-listado no publicado: no dar por buenos 10.0.13/10.0.14 | — |
| CVE-2026-114147, -114149, -114154 | 10.0.15 | DoS de ASP.NET Core | — |
| CVE-2026-109476 / CVE-2026-114157 | 10.0.15 | Information disclosure / security-feature bypass de ASP.NET Core | — |
| CVE-2026-105544, -114155, -109475 | 10.0.15 | EoP / DoS de .NET | — |
| **CVE-2026-111497** | 10.0.14 (OOB) | Out-of-bounds write en el decodificador Brotli: `UseRequestDecompression()`, `HttpClientHandler.AutomaticDecompression`, APIs Brotli de `System.IO.Compression`. `MapStaticAssets()` **no** está afectado | [circuit-and-signalr.md](circuit-and-signalr.md), [web-vulnerabilities.md](web-vulnerabilities.md) |
| **CVE-2026-70197** | 10.0.14 (10.0.13 era parcial) | Corrupción de memoria en `SocketAsyncEventArgs`: SignalR, `HttpClient` saliente | [circuit-and-signalr.md](circuit-and-signalr.md) |
| Lote 10.0.13 | 10.0.13 | 44 CVE, 12 de ASP.NET Core: RCE CVE-2026-96230, EoP CVE-2026-70179, bypass CVE-2026-70183/88092/70188, DoS varios; SDK: RCE CVE-2026-96237, EoP CVE-2026-70161/70165/70190, bypass CVE-2026-96238/96957; QUIC RCE CVE-2026-105016 | — |
| CVE-2026-45591 | 10.0.9 | DoS (stack overflow) en el hub protocol MessagePack — solo hubs con `AddMessagePackProtocol()` | [circuit-and-signalr.md](circuit-and-signalr.md) |
| CVE-2026-45491 | 10.0.9 | Symlink traversal en `TarFile.ExtractToDirectory` — solo si se extraen archivos subidos | [web-vulnerabilities.md](web-vulnerabilities.md) |
| CVE-2026-45490 | 10.0.9 | EoP por named pipe del SDK en Windows | — |

## Historial de releases

| Release | Fecha | SDK |
|---------|-------|-----|
| **10.0.15** | 10-nov-2026 | **10.0.404** / 10.0.115 (sin SDK 3xx) |
| 10.0.14 | 25-oct-2026 (OOB) | 10.0.403 / 10.0.114 |
| 10.0.13 | 13-oct-2026 | 10.0.402 / 10.0.113 |
| 10.0.12 | 8-sep-2026 | 10.0.401 / 10.0.112 |
| 10.0.11 | 11-ago-2026 | 10.0.303 / 10.0.400 / 10.0.111 — empieza la banda 4xx |
| 10.0.10 | 14-jul-2026 | 10.0.302 / 10.0.110 |

## Mantenimiento del skill en el próximo parche

Cuando salga 10.0.N, editar **solo**:

1. **Este fichero** — mínimos, comandos, tablas de CVE, historial.
2. **`SKILL.md`** — la línea "Versiones mínimas" (una) y el bloque "Dependency Vulnerability Check".
3. **`REVIEW.md`** — un addendum con fuentes y qué quedó sin verificar.

No añadir números de versión "mínimo actual" en ningún otro sitio: las referencias describen el
mecanismo de cada CVE ("corregido en X") y remiten aquí con "mínimo del baseline".

Fuentes: post mensual de servicing del blog de .NET, release notes de `dotnet/core`
(`release-notes/10.0/10.0.N/10.0.N.md` — el día de la release los títulos de CVE pueden figurar
como "TBD"), advisories de `dotnet/announcements` para el detalle, y la página de descargas de
.NET 10 para las bandas de SDK.
