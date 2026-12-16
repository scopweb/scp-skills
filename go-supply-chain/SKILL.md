---
name: go-supply-chain
description: Security hardening for Go module dependencies and supply chain. Use this skill whenever working on Go projects that need dependency security, auditing go.mod/go.sum, setting up GONOSUMCHECK/GOFLAGS, reviewing third-party modules, or protecting against supply chain attacks. Also use when the user wants to detect malicious code, telemetry, obfuscated code, or suspicious network calls in Go dependencies. Trigger on: "go dependencies", "go security", "go modules audit", "go.sum", "GOFLAGS", "telemetry in go", "go code ofuscado", "código malicioso go", "descargas sospechosas go", "go get security", "dependency review", "supply chain Go", "go mod tidy security", "audit go modules", or any request to harden, review, audit, or secure dependencies in a Go project.
---

# Go Supply Chain Security

Complementa el skill `golang` (código). Este skill cubre **dependencias y supply chain**.

---

## Principio fundamental

Go NO tiene `postinstall` scripts → el vector de ataque principal de npm no existe.  
Pero sí existen riesgos: módulos maliciosos, typosquatting, dependencias comprometidas post-publicación.

---

## Checklist rápido por proyecto

```bash
# 1. Verificar integridad del go.sum
go mod verify

# 2. Ver dependencias directas e indirectas
go mod graph

# 3. Detectar dependencias no usadas / faltantes
go mod tidy

# 4. Ver vulnerabilidades conocidas (Go 1.21+)
go run golang.org/x/vuln/cmd/govulncheck@latest ./...

# 5. Listar todas las dependencias con versión
go list -m all
```

---

## Variables de entorno — hardening global

Añadir a `~/.bashrc`, `~/.zshrc`, o CI:

```bash
# Modo solo-lectura: falla si go.sum no está actualizado
export GOFLAGS="-mod=readonly"

# Forzar uso del proxy oficial (por defecto, pero explícito)
export GOPROXY="https://proxy.golang.org,direct"

# Verificar TODOS los módulos contra el sum database
export GONOSUMCHECK=""        # vacío = verificar todo
export GONOSUMDB=""           # vacío = verificar todo

# Para módulos privados (ajustar al dominio propio)
export GOPRIVATE="github.com/scopweb/*"
export GONOSUMDB="github.com/scopweb/*"
export GONOPROXY="github.com/scopweb/*"
```

> **Nota**: `GOPRIVATE` aplica automáticamente `GONOSUMDB` y `GONOPROXY` para esos patrones.

---

## go.sum — la protección clave

```bash
# NUNCA eliminar go.sum del repositorio
# NUNCA añadir go.sum a .gitignore

# Verificar que los hashes no han sido alterados
go mod verify
# Output esperado: "all modules verified"

# Si falla → dependencia comprometida o go.sum corrupto
# Investigar ANTES de hacer go mod tidy
```

### En CI — bloquear cambios no auditados

```yaml
# GitHub Actions
- name: Verify modules
  run: |
    go mod verify
    go mod tidy
    git diff --exit-code go.sum  # falla si go.sum cambió
```

---

## govulncheck — auditoría de CVEs

```bash
# Instalar
go install golang.org/x/vuln/cmd/govulncheck@latest

# Auditar proyecto completo
govulncheck ./...

# Auditar un módulo específico
govulncheck -mode=module ./...

# Output: solo vulnerabilidades que afectan código que USAS
# (no todas las del módulo, solo las reachable)
```

> Diferencia con `go list`: `govulncheck` analiza el call graph real, no solo imports.

---

## Revisar una dependencia nueva antes de añadirla

```bash
# 1. Ver qué versiones existen
go list -m -versions github.com/user/pkg

# 2. Ver el módulo SIN añadirlo al proyecto
GOFLAGS="" go get -d github.com/user/pkg@v1.2.3  # solo descarga

# 3. Inspeccionar el código antes de usar
ls $(go env GOMODCACHE)/github.com/user/pkg@v1.2.3/

# 4. Ver el hash esperado en sum database
curl "https://sum.golang.org/lookup/github.com/user/pkg@v1.2.3"
```

---

## Dependencias mínimas — regla de oro

```go
// go.mod: usa versiones mínimas específicas, no ranges
require (
    github.com/user/pkg v1.2.3  // correcto: versión exacta
)

// NUNCA en go.mod:
// github.com/user/pkg v1.2     // ambiguo
// github.com/user/pkg latest   // peligroso
```

### Reducir superficie de ataque

```bash
# Ver qué añade una dependencia transitiva
go mod why github.com/suspicious/pkg

# Si no es necesaria, eliminarla
go mod tidy

# Ver árbol de dependencias de un módulo
go mod graph | grep suspicious/pkg
```

---

## Reemplazar dependencia comprometida (emergencia)

```go
// go.mod — replace temporal mientras se publica fix
replace github.com/compromised/pkg => github.com/safe-fork/pkg v1.2.4

// O apuntar a un commit específico verificado
replace github.com/compromised/pkg => github.com/compromised/pkg v1.2.3-0.20240101000000-abcdef123456
```

---

## Dependencias privadas / MCPs propios

Para repos privados bajo `github.com/scopweb/*`:

```bash
# En ~/.bashrc
export GOPRIVATE="github.com/scopweb/*"

# Verificar que no pasan por proxy público
go env GOPRIVATE  # debe mostrar el patrón

# Para módulos privados en GitHub con token
export GOAUTH="basic://github.com:TOKEN@github.com"
# O usar .netrc:
echo "machine github.com login scopweb password TOKEN" >> ~/.netrc
chmod 600 ~/.netrc
```

---

## CI/CD — pipeline de seguridad mínimo

```yaml
# .github/workflows/security.yml
name: Security
on: [push, pull_request]

jobs:
  audit:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-go@v5
        with:
          go-version-file: go.mod

      - name: Verify modules
        run: go mod verify

      - name: Check go.sum up to date
        run: |
          go mod tidy
          git diff --exit-code go.mod go.sum

      - name: Vulnerability scan
        run: |
          go install golang.org/x/vuln/cmd/govulncheck@latest
          govulncheck ./...
```

---

## Señales de alerta en una dependencia

- Módulo con nombre similar a uno popular (typosquatting)
- Versión publicada hace menos de 72h con cambios grandes
- `go.sum` con hash diferente al de `sum.golang.org`
- `replace` directives en el `go.mod` del módulo (raro, investiga)
- Dependencias transitivas que apuntan a git:// o URLs directas

```bash
# Detectar replaces sospechosos en dependencias transitivas
go mod graph | xargs -I{} sh -c 'go mod download -json {} 2>/dev/null' | grep -i replace
```

---

## Análisis de código malicioso en dependencias del proyecto

### PASO 1 — Descargar código fuente de todas las dependencias

```bash
go mod download
MODCACHE=$(go env GOMODCACHE)
```

### PASO 2 — Detectar telemetría (llamadas a casa)

```bash
# Llamadas HTTP/red hardcodeadas
grep -rn --include="*.go" \
  -e "http\.Get\|http\.Post\|http\.Do\|http\.NewRequest" \
  -e "net\.Dial\|net\.DialTCP\|net\.DialUDP" \
  -e "exec\.Command\|os\.StartProcess" \
  "$MODCACHE" 2>/dev/null | grep -v "_test.go"

# URLs hardcodeadas fuera de dominios Go oficiales
grep -rn --include="*.go" \
  -e '"https\?://[^"]*"' \
  "$MODCACHE" 2>/dev/null \
  | grep -v -e "golang.org" -e "github.com" -e "pkg.go.dev" \
             -e "example.com" -e "_test.go"
```

### PASO 3 — Detectar código ofuscado

```bash
# Strings base64 hardcodeadas largas
grep -rn --include="*.go" \
  -e 'base64\.StdEncoding\.DecodeString\|base64\.RawStdEncoding' \
  -e '"[A-Za-z0-9+/]\{40,\}=="' \
  "$MODCACHE" 2>/dev/null | grep -v "_test.go"

# Uso sospechoso de reflect/unsafe/plugins
grep -rn --include="*.go" \
  -e "unsafe\.Pointer" \
  -e "plugin\.Open\|plugin\.Lookup" \
  "$MODCACHE" 2>/dev/null | grep -v "_test.go"
```

### PASO 4 — Detectar acceso a credenciales y entorno

```bash
# Variables de entorno sensibles
grep -rn --include="*.go" \
  -e 'os\.Getenv("AWS\|os\.Getenv("SECRET\|os\.Getenv("TOKEN' \
  -e 'os\.Getenv("KEY\|os\.Getenv("PASS\|os\.Getenv("SSH' \
  "$MODCACHE" 2>/dev/null | grep -v "_test.go"

# Acceso a ficheros sensibles del sistema
grep -rn --include="*.go" \
  -e '\.ssh\|\.aws\|\.gnupg\|\.netrc\|/etc/passwd\|/etc/shadow' \
  "$MODCACHE" 2>/dev/null | grep -v "_test.go"
```

### PASO 5 — Auditoría enfocada solo en deps del proyecto actual

```bash
# Solo las deps de tu go.mod (no todo el GOMODCACHE)
# Requiere: sudo apt install jq
go list -m -json all | jq -r '.Dir' | while read dir; do
  [ -z "$dir" ] && continue
  echo "=== $dir ==="
  grep -rn --include="*.go" \
    -e "http\.Get\|http\.Post" \
    -e "exec\.Command" \
    -e "os\.Getenv" \
    "$dir" 2>/dev/null | grep -v "_test.go" | head -20
done
```

### Interpretar resultados

| Patrón encontrado | Riesgo | Acción |
|-------------------|--------|--------|
| `http.Get` en `init()` o global | 🔴 Alto | Revisar qué URL y cuándo se llama |
| `os.Getenv("TOKEN")` fuera de config | 🔴 Alto | ¿Por qué necesita ese token? |
| `base64.DecodeString` de literal larga | 🔴 Alto | Decodificar y analizar el contenido |
| `exec.Command` con args variables | 🟡 Medio | ¿Los args vienen de input externo? |
| `http.Get` en funciones de utilidad | 🟡 Medio | Normal en clientes HTTP, revisar contexto |
| `os.Getenv("HOME")` | 🟢 Bajo | Común para rutas de config |
| `unsafe.Pointer` en libs de bajo nivel | 🟢 Bajo | Normal en libs de performance |

### Herramientas complementarias

```bash
# gosec — análisis estático de seguridad
go install github.com/securego/gosec/v2/cmd/gosec@latest
gosec ./...

# nancy — auditoría de CVEs vía OSS Index
go install github.com/sonatypecommunity/nancy@latest
go list -json -m all | nancy sleuth

# staticcheck — detecta bugs y código sospechoso
go install honnef.co/go/tools/cmd/staticcheck@latest
staticcheck ./...
```

---

## Referencia rápida de comandos

| Objetivo | Comando |
|----------|---------|
| Verificar integridad | `go mod verify` |
| Auditar CVEs | `govulncheck ./...` |
| Ver árbol deps | `go mod graph` |
| Por qué existe una dep | `go mod why <mod>` |
| Limpiar deps no usadas | `go mod tidy` |
| Ver versiones disponibles | `go list -m -versions <mod>` |
| Modo solo lectura global | `export GOFLAGS=-mod=readonly` |
| Análisis estático seguridad | `gosec ./...` |
| Buscar telemetría en deps | `grep -rn "http\.Get\|exec\.Command" $(go env GOMODCACHE)` |
| Buscar credenciales robadas | `grep -rn 'os\.Getenv("TOKEN\|SECRET\|KEY"' $(go env GOMODCACHE)` |
| CVEs vía OSS Index | `go list -json -m all \| nancy sleuth` |
