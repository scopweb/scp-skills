# go-build-mcp — Complete Tool Reference

All tools share:

| Param | Type | Default | Notes |
|-------|------|---------|-------|
| `path` | string | `"."` (workspace root) | Relative to `GO_BUILD_WORKSPACE_ROOT`. Absolute paths and escapes are rejected. Must exist. |
| `timeoutMs` | int | `120000` | Clamped to `[1000, 600000]`. |

All tools return a JSON `resultPayload` with: `success`, `summary`, `command`,
`path`, `exitCode`, `durationMs`, `timedOut`, `truncated`, `stdout`,
`stderr`. `stdout` is truncated to 40 lines (head + tail) when long; raw
`stderr` is preserved up to 5 MB per stream.

---

## 1. `go_build`

Wraps `go build ./...`. Supports build tags, ldflags, and cross-compile via
`GOOS`/`GOARCH` (passed as env, not as a `-X` flag).

**Parameters:**

| Param | Type | Required | Validation | Description |
|-------|------|----------|------------|-------------|
| `path` | string | No | confined | Subdirectory to build |
| `tags` | string | No | `^[A-Za-z0-9_,. ]+$` | Build tags (`-tags`) |
| `ldflags` | string | No | no control chars, ≤ 2000 | `-ldflags` value |
| `goos` | string | No | `^[a-z0-9]+$` | Cross-compile target OS |
| `goarch` | string | No | `^[a-z0-9]+$` | Cross-compile target arch |
| `verbose` | bool | No | — | Adds `-v` |

**Examples:**

```
# Plain build of the workspace
go_build()

# Build a subpackage with tags and version stamping
go_build(path="./cmd/api", tags="prod",
         ldflags="-s -w -X main.version=1.0.0")

# Cross-compile for Linux arm64
go_build(goos="linux", goarch="arm64")

# Verbose build for debugging import errors
go_build(verbose=true)
```

---

## 2. `go_test`

Wraps `go test ./...`.

**Parameters:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `path` | string | No | Subdirectory to test |
| `tags` | string | No | Build tags |
| `verbose` | bool | No | Adds `-v` |
| `timeoutMs` | int | No | Total wall-clock for the test run |

**Examples:**

```
go_test()
go_test(path="./internal/foo", verbose=true)
go_test(tags="integration", timeoutMs=300000)
```

---

## 3. `go_vet`

Wraps `go vet ./...`. Read-only static analysis.

**Parameters:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `path` | string | No | Subdirectory to vet |
| `tags` | string | No | Build tags |

**Example:**

```
go_vet()
go_vet(path="./pkg/parser", tags="dev")
```

---

## 4. `go_run`

Wraps `go run <target> [args...]`. **Executes code** — confirm the workspace
is trusted.

**Parameters:**

| Param | Type | Required | Validation | Description |
|-------|------|----------|------------|-------------|
| `target` | string | **Yes** | no control chars, must resolve inside root | Package or file to run, e.g. `./cmd/tool` |
| `path` | string | No | confined | Working directory |
| `tags` | string | No | `^[A-Za-z0-9_,. ]+$` | Build tags |
| `runArgs` | string[] | No | each item: no control chars | Arguments passed as argv to the program |
| `timeoutMs` | int | No | — | Wall-clock for the run |

**Examples:**

```
go_run(target="./cmd/tool")
go_run(target="./cmd/api", runArgs=["--port", "8080", "--debug"])
go_run(target="./scripts/seed.go", tags="dev")
```

---

## 5. `go_fmt`

Wraps `go fmt ./...`. **Rewrites files** in place — treat as a side effect,
not a query. Empty stdout/stderr is success.

**Parameters:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `path` | string | No | Subdirectory to format |

**Example:**

```
go_fmt()
go_fmt(path="./internal")
```

---

## 6. `go_mod_tidy`

Wraps `go mod tidy`. Updates `go.mod` and `go.sum`. Side effect on module
files.

**Parameters:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `path` | string | No | Module root (defaults to workspace root) |

**Example:**

```
go_mod_tidy()
```

---

## 7. `go_list`

Wraps `go list ./...`. Use `json=true` to get the full package metadata
(`-json`).

**Parameters:**

| Param | Type | Required | Description |
|-------|------|----------|-------------|
| `path` | string | No | Subdirectory to list |
| `json` | bool | No | Adds `-json` |
| `timeoutMs` | int | No | — |

**Examples:**

```
go_list()
go_list(json=true)
go_list(path="./cmd", json=true)
```

---

## Security Model (full)

The server enforces six invariants in [main.go](../../clone/mcp-go-go-build/main.go):

1. **`os/exec` only** — no shell, no `sh -c`, no string interpolation.
2. **Fixed verbs** — only the seven `go` subcommands listed above are
   reachable; the LLM cannot pick the binary or subcommand.
3. **`confinePath`** — resolves `path` (or `path` + `target`) under
   `GO_BUILD_WORKSPACE_ROOT` and rejects any escape with a
   `validationError` surfaced as `success: false`.
4. **`resolveGo`** — `exec.LookPath("go")` runs once and the absolute path is
   cached for the process lifetime.
5. **Timeout + buffer cap** — `context.WithTimeout` per call (clamped to
   1–600 s) and a 5 MB per-stream `capBuffer` (truncation reported as
   `truncated: true`).
6. **Option validation** — regex-bounded inputs:
   - `tags`: `^[A-Za-z0-9_,. ]+$`
   - `goos` / `goarch`: `^[a-z0-9]+$`
   - `ldflags`: no `\x00–\x08\x0b\x0c\x0e–\x1f`, ≤ 2000 chars
   - `target` / `runArgs[i]`: no control chars; `target` must also pass
     `confinePath`

> The server is the source of truth. If a tool call returns
> `success: false` with a `validationError`-shaped message, do not retry the
> same input — change the input.

## Result Envelope (full)

```json
{
  "success": true,
  "summary": "OK",
  "command": "go build -v -tags prod ./...",
  "path": "C:\\ruta\\a\\workspace",
  "exitCode": 0,
  "durationMs": 1234,
  "timedOut": false,
  "truncated": false,
  "stdout": "...",
  "stderr": ""
}
```

`summary` is one of:

- `"OK"` — exit 0 within timeout.
- `"Fallo"` — non-zero exit (see `exitCode` and `stderr`).
- `"Tiempo agotado tras Nms"` — context deadline exceeded; `timedOut: true`.
