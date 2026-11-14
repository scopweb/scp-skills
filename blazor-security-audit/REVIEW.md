# Review of blazor-security-audit Skill

**Date**: Jul 2026
**Reviewer**: opencode (k3) — verified against official `dotnet/core` release metadata, release notes 10.0.8/10.0.9/10.0.10, and local environment (`dotnet --list-sdks/runtimes`)
**Scope**: SKILL.md + 4 references. Cross-checked against sibling `blazor-dotnet10` to avoid content duplication.

## Executive Summary

Skill sólido y bien enfocado: checklist accionable por categorías, mapeo OWASP Top 10:2025, reglas de metodología de auditoría correctas (read-only, verificar hallazgos contra código real, no confiar en blacklists regex), y buena separación de responsabilidades con `blazor-dotnet10` (este skill = hardening/auditoría; el otro = patrones de desarrollo). **No hay duplicación significativa** entre ambos.

## Findings & Fixes Applied

### P0 — Datos incorrectos (corregidos)

1. ~~**CVE-2026-40372 (DataProtection HMAC) era fabricado.**~~ **CORREGIDO EN LA REVISIÓN DE OCT-2026 — este hallazgo era erróneo.** El CVE **sí existe**: está en el metadata oficial `dotnet/core` → `release-notes/10.0/releases.json`, list bajo la release **10.0.7 (21-abr-2026)**, y las notas oficiales de 10.0.7 lo describen: *"ASP.NET Core Security Feature Bypass Vulnerability — A regression in the Microsoft.AspNetCore.DataProtection 10.0.0-10.0.6 NuGet packages causes the managed authenticated encryptor to compute its HMAC validation tag over the wrong bytes of the payload…"*. El error original fue verificarlo **solo contra el markdown de las release notes de 10.0.8/10.0.9/10.0.10** (donde, lógicamente, no aparece un CVE corregido en 10.0.7) en vez de contra el metadata completo de releases.
   El CVE ha sido **restaurado** en la revisión de oct-2026, con dos correcciones adicionales respecto a como lo describía `razor-dotnet10`:
   - se corrigió la versión: fue corregido en **10.0.7**, no en 10.0.9;
   - se añadió el punto que faltaba en todas las skills: el aviso oficial dice que los tokens falsificados durante la ventana vulnerable **siguen siendo válidos tras actualizar salvo que se rote el key ring de Data Protection** → es un hallazgo de auditoría, no solo un requisito de versión.
   Ubicaciones restauradas: `SKILL.md` (versiones mínimas, checklist §5, tabla de severidad, tabla de anti-patterns), `references/deployment-and-infra.md` (Data Protection API) y `references/web-vulnerabilities.md` (nota de Data Protection).

2. **Versiones mínimas desactualizadas.** El skill exigía runtime ≥ 10.0.9 / SDK ≥ 10.0.301 (jun-2026). Verificado: la última release es **10.0.10 (14-jul-2026), security release con 17 CVEs**, con SDKs **10.0.302** y 10.0.110 (la banda 2xx — 10.0.204 — no recibió SDK para 10.0.10). Actualizado en:
   - `SKILL.md`: bloque de versiones mínimas, checklists §2/§3/§5, tabla de severidad (High), comandos de verificación, tabla de anti-patterns (2 filas)
   - `references/deployment-and-infra.md`: sección Dependency Auditing
   - `references/circuit-and-signalr.md`: sección MessagePack (CVE-2026-45591)
   - `references/web-vulnerabilities.md`: sección TarFile (CVE-2026-45491)
   - Los CVE de junio (45591, 45490, 45491) se conservan con nota "corregido en 10.0.9" — son reales y están confirmados en las notas de 10.0.9.

## Addendum — Revisión oct-2026 (runtime ≥ 10.0.14 / SDK ≥ 10.0.403)

**Reviewer**: opencode (k3) — verificado contra el metadata oficial `dotnet/core` (`release-notes/10.0/releases.json`), las notas de 10.0.7, 10.0.11, 10.0.12, 10.0.13 y 10.0.14, y el anuncio OOB del blog de .NET (25-oct-2026).

**Contexto de versiones**: la banda de SDK cambió — 10.0.11 (11-ago-2026) introdujo la **banda 4xx** (`10.0.400`); 10.0.12 → `10.0.401`, 10.0.13 → `10.0.402`, 10.0.14 → `10.0.403`. La banda 3xx termina en `10.0.303`, de modo que un `global.json` pineado a `10.0.302` con `rollForward: latestPatch` **nunca puede llegar a 10.0.14**. Requisito nuevo: **runtime ≥ 10.0.14 y SDK ≥ 10.0.403**.

**CVE nuevos aplicados**:

| CVE | Versión | Impacto en Blazor Server | Dónde se aplicó |
|-----|---------|--------------------------|------------------|
| **CVE-2026-111497** | 10.0.14 (OOB) | Out-of-bounds write en el decodificador Brotli — `UseRequestDecompression()`, `HttpClientHandler.AutomaticDecompression`, APIs de `System.IO.Compression` | `SKILL.md` (versiones, §2, anti-patterns), `circuit-and-signalr.md` (sección nueva), `web-vulnerabilities.md` (sección nueva) |
| **CVE-2026-102870** | 10.0.14 (re-publicado) | RCE del depurador de Blazor WebAssembly — **actualizar el runtime compartido NO lo arregla**: hay que subir `Microsoft.AspNetCore.Components.WebAssembly.Server` y `.DevServer` | `SKILL.md` (versiones, §5, anti-patterns) |
| **CVE-2026-70197** | 10.0.14 (re-publicado) | Corrupción de memoria en `SocketAsyncEventArgs` — 10.0.13 solo la corregía parcialmente | `SKILL.md` (versiones, §2), `circuit-and-signalr.md` |
| **CVE-2026-114148** | 10.0.14 (OOB) | Ownership incorrecto en tarballs Linux de .NET 10 compilados desde fuente — solo afecta a builds propios | `SKILL.md` (versiones) |
| Lote 10.0.13 | 10.0.13 | 44 CVEs, 12 de ASP.NET Core: RCE CVE-2026-96230, EoP CVE-2026-70175/70179, bypass CVE-2026-70183/88092/70188, DoS varios; SDK RCE CVE-2026-96237, SDK EoP CVE-2026-70161/70165/70190, SDK bypass CVE-2026-96238/96957; QUIC RCE CVE-2026-105016 | `SKILL.md` (versiones) |
| **CVE-2026-40372** | 10.0.7 | Data Protection HMAC bypass + **key ring rotation pendiente** | restaurado — ver punto 1 |

**Nota sobre `MapStaticAssets()`**: el pipeline de assets precomprimidos **no** está afectado por CVE-2026-111497 (sirve bytes precomprimidos; no descomprime entrada de cliente). Se dejó constancia explícita en `circuit-and-signalr.md` para evitar falsos positivos en auditoría.

## Addendum — Revisión nov-2026 (runtime ≥ 10.0.15 / SDK ≥ 10.0.404)

**Reviewer**: Claude (14-nov-2026). Fuentes: blog de .NET "November 2026 servicing updates", página de descargas de .NET 10, `dotnet/announcements` #504 (CVE-2026-114146) y #525 (CVE-2026-118741), GHSA de CVE-2026-118747, documentación de passkeys de Microsoft Learn. El markdown de las release notes 10.0.15 de `dotnet/core` se descargó en una segunda pasada (URL raw): 17 CVE, SDK 10.0.404 / 10.0.115, VS 18.11.4, sin known issues; en ese fichero todos los CVE salvo CVE-2026-118741 siguen titulados "TBD", así que títulos y detalle vienen del blog y de los advisories. Tras esa pasada se añadieron CVE-2026-70175 (re-listado, motivo no publicado) y los cinco RCE de Visual Studio. **Sin verificación local** (no se ejecutó `dotnet` ni build en esta ronda).

| CVE | Corregido en | Impacto | Dónde se aplicó |
|-----|--------------|---------|------------------|
| **CVE-2026-114146** | 10.0.15 | **Critical (CVSS 9.0)** — conexiones SignalR no ligadas a la identidad negociada; invocaciones de Hub como la víctima. El advisory nombra SignalR; aplicarlo a Blazor Server es una **inferencia** (circuito = conexión SignalR) | `SKILL.md` (versiones, §2, §5, severidad, anti-patterns), `circuit-and-signalr.md` (sección nueva) |
| **CVE-2026-118741** | plantillas 10.0.15 / CodeGeneration 10.0.3 / dotnet-scaffold 20.3.0 | **High (CVSS 8.1)** — `ForgotPassword`/`ResendEmailConfirmation` scaffolded envían a la dirección de la petición. **Código generado: el runtime no lo arregla** | `SKILL.md` (versiones, §1, §5, severidad, anti-patterns), `auth-and-authorization.md` (sección nueva + tabla) |
| **CVE-2026-118747** | paquete `System.Formats.Cbor` 10.0.15 | DoS — paquete versionado aparte | `SKILL.md` (§5, anti-patterns), `deployment-and-infra.md` |
| Resto 10.0.15 | 10.0.15 | DoS ASP.NET Core (114147/114149/114154), info disclosure (109476), bypass (114157), EoP/DoS .NET (105544/114155/109475) | `SKILL.md` (versiones) |

**Otros cambios de contexto**: .NET 11 GA el 10-nov-2026; .NET 8 y .NET 9 fuera de soporte desde ese día → ítem nuevo en §5 y en la tabla de severidad.

**Correcciones de contenido (no ligadas a versión)**:

1. `auth-and-authorization.md` afirmaba que la UI de Identity "usa Razor Pages, no componentes Blazor — NO convertir". Falso desde .NET 8: la plantilla Blazor Web App genera Identity como componentes en `Components/Account` (static SSR). Reescrito; la regla correcta es "no hacerlos interactivos".
2. `.AddPasskeys()` no existe en la API RTM de .NET 10 (nombre de preview). Sustituido por `Stores.SchemaVersion = IdentitySchemaVersions.Version3` + `IdentityPasskeyOptions`, con puntos de auditoría (RP ID / Host header, attestation no validada por defecto).
3. `X-Frame-Options: DENY` junto a `frame-ancestors 'self'` en el mismo snippet se contradecían → `SAMEORIGIN` en `SKILL.md`, nota en `deployment-and-infra.md`.
4. Rate limiter particionado por `RemoteIpAddress`: tras IIS ARR/YARP es la IP del proxy. Añadido ítem de checklist §5 (`UseForwardedHeaders` + `KnownProxies`) y comentario en el snippet. **No** se añadió un snippet completo de ForwardedHeaders — pendiente si se quiere.

**Refactor aplicado (mismo día, aprobado por el usuario)**: el párrafo de "Versiones mínimas" (28 líneas) y los mínimos repetidos se movieron al nuevo `references/security-baseline.md` (fuente única: mínimos, CVE que el runtime no arregla, CVE corregidos por el runtime, historial, y sección de mantenimiento con las líneas exactas a tocar en cada parche). En `SKILL.md` y en las otras referencias los "≥ 10.0.x mínimo actual" pasan a "mínimo del baseline"; se conservan los "corregido en X" porque son hechos fijos. Las severidades Medium/Low asignadas en el baseline a Cbor, Visual Studio y tarballs son criterio del revisor, no de Microsoft. Un parche mensual toca ahora: el baseline, una línea + el bloque de comandos de `SKILL.md`, y este fichero.

### P1 — Consistencia con blazor-dotnet10 (corregido)

3. **`app.UseStaticFiles()` en el pipeline de seguridad** → `app.MapStaticAssets()` (pipeline fingerprinted/precompressed de .NET 10, alineado con el ejemplo añadido a `blazor-dotnet10`).

## Verified as Correct (no action)

- CVE-2026-45591 (SignalR MessagePack DoS), CVE-2026-45490 (SDK named pipe EoP), CVE-2026-45491 (TarFile symlink traversal) — los tres confirmados en release notes oficiales de 10.0.9.
- Pipeline de middleware (orden auth → authorization → antiforgery) correcto.
- `AddInteractiveServerComponents` + `MapRazorComponents` (modelo moderno, no legacy `AddServerSideBlazor`).
- Nota correcta en circuit-and-signalr.md: `MaximumReceiveMessageSize` NO mitiga CVE-2026-45591.
- Reglas de metodología (auditoría read-only, gitleaks sobre historial completo, rotar credenciales antes de reescribir historia) — excelentes.

## Observations (no aplicadas — evaluar en futura ronda)

- La solapa con `blazor-dotnet10` es mínima y sana (ambos mencionan los CVE de runtime y el registro de circuitos; cada uno desde su ángulo). No requiere deduplicación.
- El checklist §2 menciona `MapBlazorHub()` en circuit-and-signalr.md (API del modelo legacy de hosting); en el modelo Razor Components el hub se mapea vía `AddInteractiveServerRenderMode()`. El snippet de CORS podría aclararlo. **→ Aplicado en esta sesión**: el snippet ahora usa `MapRazorComponents<App>().AddInteractiveServerRenderMode().RequireCors(...)` con nota de que `MapBlazorHub()` es legacy (≤ .NET 7).
- Considerar añadir al checklist §5 una nota sobre la banda de SDK: para 10.0.10 solo existen SDKs 10.0.302/10.0.110 — un `global.json` pineado a la banda 2xx (10.0.204) se queda en 10.0.8. **→ Aplicado en esta sesión** (ítem añadido a §5 de SKILL.md).
