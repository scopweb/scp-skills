---
name: go-build
description: >
  Guide usage of the go-build-mcp MCP server, which exposes the Go toolchain
  (build, test, vet, run, fmt, mod tidy, list) safely to clients without shell
  access (e.g. Claude Desktop). Use when the user asks to compile, test, vet,
  format, tidy modules, or run a Go project via MCP, or when you need to decide
  which go-build tool to invoke. Triggers: "compile Go", "go build", "go test",
  "go vet", "go fmt", "go mod tidy", "go list", "go run", "go-build-mcp",
  cross-compile, build tags, ldflags, GOOS/GOARCH, any Go project task.
---

# go-build-mcp — Quick Reference

The `go-build-mcp` server exposes 7 tools that wrap fixed `go` subcommands with
strict input validation, workspace confinement, timeouts, and a 5 MB output
cap. Source: [main.go](../../clone/mcp-go-go-build/main.go) (single file).

## Tool Selection Guide

| Goal | Tool | Key params |
|------|------|------------|
| Compile the project | `go_build` | `path`, `tags`, `ldflags`, `goos`, `goarch`, `verbose` |
| Run tests | `go_test` | `path`, `tags`, `verbose` |
| Static analysis | `go_vet` | `path`, `tags` |
| Execute a package/file | `go_run` | `target` (required), `path`, `tags`, `runArgs[]` |
| Format code (rewrites files) | `go_fmt` | `path` |
| Sync module dependencies | `go_mod_tidy` | `path` |
| List packages | `go_list` | `path`, `json` |

All tools share `path` (relative to workspace root, optional) and `timeoutMs`
(optional, 1000–600000, default 120000).

## Project Context

- **Workspace root** is fixed by `GO_BUILD_WORKSPACE_ROOT` env var on the MCP
  server, or falls back to the server's CWD. Every `path` is confined to that
  root; escapes (`..`, absolute paths, other Windows drives) are rejected.
- The server expects `go` to be on the host `PATH` (`exec.LookPath`).
- All tools return a JSON payload with: `success`, `summary`, `command`,
  `path`, `exitCode`, `durationMs`, `timedOut`, `truncated`, `stdout` (head+
  tail with `truncateLines` if long), `stderr`.
- Single binary, no Node. Recompile with `go build -o go-build-mcp.exe ./...`
  from [mcp-go-go-build](../../clone/mcp-go-go-build).

## Common Workflows

### Compile and validate a project
1. `go_build` — quick smoke build
2. `go_vet` — static analysis
3. `go_test` — run tests (with `verbose=true` for first run)
4. Fix issues, repeat

### Cross-compile a release
1. `go_list` — inventory packages
2. `go_build` with `goos`/`goarch` and `ldflags="-s -w -X main.version=X.Y.Z"`
3. Inspect the output's `exitCode` and `stderr` for missing stdlib or build tags

### Iterate on a single command without rebuilding the whole repo
- `go_run` with `target="./cmd/tool"` and `runArgs=["--flag","value"]` to test
  program behavior

## Security Invariants (do not bypass)

1. No shell — argv is passed literally to `os/exec`; no command injection.
2. Only fixed `go` subcommands; the LLM/user cannot pick the binary or verb.
3. **Path confinement** to `GO_BUILD_WORKSPACE_ROOT` is enforced server-side.
4. The `go` binary is resolved to an absolute path once via `exec.LookPath`.
5. Per-call `context` timeout (clamped to 1–600 s) and a 5 MB per-stream cap.
6. Option validation: `tags` (`[A-Za-z0-9_,. ]+`), `goos`/`goarch`
   (`[a-z0-9]+`), `ldflags` (no control chars, ≤ 2000 chars),
   `target`/`runArgs` (no control chars, `target` must resolve inside root).

> Treat any of these as a server contract, not a client-side check. If the
> server rejects an argument, change the input — do not try to work around.

## Common Pitfalls

- **Cross-compile without CGO awareness**: native deps fail silently. Tell the
  user to set `CGO_ENABLED=0` if needed (not currently a tool param — call it
  out and suggest switching the workspace or adding a wrapper).
- **`go_fmt` rewrites files**: treat as a side effect, not a query.
- **`go_run` executes code**: confirm the target is in a trusted workspace.
- **Path with spaces on Windows**: pass `./relative/with space` as-is; the
  server cleans it. Do not pre-escape.
- **`truncated: true`** in the result means stdout or stderr hit the 5 MB cap —
  the underlying `go` command may have produced more than what you see.

## Reference

For complete parameter tables, JSON examples, and security details see
[tools-reference.md](reference/tools-reference.md).
