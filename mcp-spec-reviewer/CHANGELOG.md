# Changelog

All notable changes to the `mcp-spec-reviewer` skill are documented in this file.

---

## [1.2.0] — 2026-03-25

### Added
- **SKILL.md**: New "Tracking Spec Changes" section with comprehensive URLs for monitoring MCP spec evolution under Linux Foundation governance
  - Official sources (spec current/draft, draft changelog, blog, roadmap 2026)
  - GitHub tracking (repo, releases, SEPs as PRs, discussions, TypeScript schema)
  - Community & governance (governance page, Working Groups, Discord, SDK tiers)
  - Extensions & ecosystem (extensions overview, auth extensions, MCP Apps, Registry)
  - Update process guide for maintaining this skill when spec changes
- **SKILL.md**: Added "Next release" row to Ecosystem Context table (tentatively June 2026)

### Context
- MCP is now maintained by the Agentic AI Foundation (Linux Foundation), not Anthropic alone
- SEPs have moved from GitHub Issues to Pull Requests (since Nov 2025)
- 2026 roadmap published March 9, 2026 — 4 priorities: transport scalability, agent communication, governance maturation, enterprise readiness
- Next spec release tentatively June 2026

---

## [1.1.0] — 2026-03-25

### Verified against spec
Full review against the official MCP specification at https://modelcontextprotocol.io/specification/2025-11-25 and its changelog from 2025-06-18.

### Added
- **authorization.md**: New reference file covering OAuth 2.1 + PKCE authorization framework for Streamable HTTP, based on the actual spec (RFC 9728, RFC 8707, RFC 8414, Client ID Metadata Documents, scope challenges, token passthrough prohibition)
- **SKILL.md**: Step 8 (authorization) added to the review process with RFC-specific checks
- **SKILL.md**: Changelog URL added as source reference
- **SKILL.md**: Step 5 now checks `title` field and content annotations
- **compliance-checklist.md**: Request ID session uniqueness rule
- **compliance-checklist.md**: Instructions field section (lifecycle)
- **compliance-checklist.md**: Content annotations section (`audience`, `priority`, `lastModified`)
- **compliance-checklist.md**: Authorization section expanded from 13 to 24 rules across Discovery/Server/Client/Communication Security
- **compliance-checklist.md**: Icons section expanded from 3 to 10 rules with MUST-level security requirements
- **server-features.md**: `execution.taskSupport` field in tool definition
- **server-features.md**: `size` field in resource definition
- **client-features.md**: `tools` and `toolChoice` parameters in sampling (new in 2025-11-25)
- **protocol-overview.md**: `theme` field for icons
- **protocol-overview.md**: Required MIME type support for icon rendering
- **protocol-overview.md**: Icon security requirements (HTTPS/data URI only, reject unsafe schemes, fetch without credentials)

### Fixed
- **utilities.md (Tasks)**: Task creation uses `task` field in request params — NOT `_meta.task.create: true`
- **utilities.md (Tasks)**: Tasks MUST begin in `working` status — NOT `created`
- **utilities.md (Tasks)**: Status notification is `notifications/tasks/status` — NOT `notifications/tasks/status_changed`
- **utilities.md (Tasks)**: Task IDs MUST be strings, unique among all receiver tasks — NOT "unique within session"
- **utilities.md (Tasks)**: Added `input_required` status with `tasks/result` blocking behavior
- **utilities.md (Tasks)**: Added `io.modelcontextprotocol/related-task` metadata requirement
- **utilities.md (Tasks)**: Added `createdAt`/`lastUpdatedAt` MUST requirement
- **utilities.md (Tasks)**: Added security section (context-binding, cryptographic IDs)
- **utilities.md (Tasks)**: Added tool-level task negotiation (`execution.taskSupport`)
- **compliance-checklist.md (Tasks)**: Rewritten from 7 rules (some incorrect) to 16 spec-accurate rules
- **authorization.md**: Completely rewritten — previous version was simplified/invented without spec verification
- **protocol-overview.md**: Icon `src` URI restrictions corrected (MUST be HTTPS or `data:`, not "can be https://, data: URI, or other")

### Verified
- **Claude Desktop**: Confirmed sending `protocolVersion: "2025-11-25"` (via Stripe MCP issue #290 payload capture)
- **Claude Code**: Confirmed using `protocolVersion: "2025-11-25"` (current releases)
- **lifecycle-and-capabilities.md**: Updated Known Client Versions table — both clients now on 2025-11-25
- **claude-desktop-compat.md**: Updated verification date to 2026-03, confirmed both clients on latest spec

### Changed
- **All files**: Unified language to English (previously mixed Spanish/English)
- **SKILL.md**: Review process expanded from 8 to 9 steps
- **SKILL.md**: Ecosystem context table translated to English
- **SKILL.md**: Reference files table updated with authorization.md entry

---

## [1.0.0] — 2026-03-20

### Added
- Initial skill creation with 8 reference files
- Coverage of MCP spec 2025-11-25: protocol overview, lifecycle, transports, server features, client features, utilities, compliance checklist, Claude Desktop compatibility
- 8-step review process in SKILL.md
- Ecosystem context notes (governance, registry, tasks, Streamable HTTP scaling)
- Version auto-detection pattern with Go/TypeScript/Python examples
- MIT license
