# Authorization

**Spec revision**: 2025-11-25
**Source**: https://modelcontextprotocol.io/specification/2025-11-25/basic/authorization

---

## Overview

MCP provides an **optional** authorization framework for HTTP-based transports, based on **OAuth 2.1** with PKCE.

- Implementations using HTTP-based transport **SHOULD** conform to this specification
- Implementations using stdio transport **SHOULD NOT** follow this — retrieve credentials from the environment instead
- Implementations using alternative transports **MUST** follow established security best practices for their protocol
- Clients and servers **MAY** negotiate custom authentication strategies

### Standards

Based on a selected subset of:
- OAuth 2.1 ([draft-ietf-oauth-v2-1-13](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-13))
- OAuth 2.0 Authorization Server Metadata ([RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414))
- OAuth 2.0 Dynamic Client Registration ([RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591))
- OAuth 2.0 Protected Resource Metadata ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728))
- OAuth Client ID Metadata Documents ([draft-ietf-oauth-client-id-metadata-document-00](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-client-id-metadata-document-00))
- Resource Indicators for OAuth 2.0 ([RFC 8707](https://www.rfc-editor.org/rfc/rfc8707.html))

---

## Roles

- **MCP server** acts as OAuth 2.1 **resource server** — accepts requests with access tokens
- **MCP client** acts as OAuth 2.1 **client** — makes requests on behalf of resource owner
- **Authorization server** — issues access tokens (may be hosted with MCP server or separate)

---

## Authorization Flow

### Discovery

1. Client sends request to MCP server without token
2. Server responds **401 Unauthorized** with `WWW-Authenticate: Bearer` header
3. Client discovers authorization server via Protected Resource Metadata ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728))

### Protected Resource Metadata Discovery

MCP servers **MUST** implement [RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728) and provide at least one of:

1. **`WWW-Authenticate` header** with `resource_metadata` URL in 401 responses
2. **Well-known URI**: `/.well-known/oauth-protected-resource/<path>` or `/.well-known/oauth-protected-resource`

MCP clients **MUST** support both mechanisms. Use `resource_metadata` from `WWW-Authenticate` when present; fall back to well-known URIs.

### Authorization Server Metadata Discovery

MCP authorization servers **MUST** provide at least one of:
- OAuth 2.0 Authorization Server Metadata ([RFC 8414](https://datatracker.ietf.org/doc/html/rfc8414))
- [OpenID Connect Discovery 1.0](https://openid.net/specs/openid-connect-discovery-1_0.html)

MCP clients **MUST** support both. For issuer URLs with path components, try in order:
1. `/.well-known/oauth-authorization-server/<path>`
2. `/.well-known/openid-configuration/<path>`
3. `/<path>/.well-known/openid-configuration`

---

## Client Registration

Three mechanisms (priority order for clients supporting all):

1. **Pre-registration** — use existing client credentials if available
2. **Client ID Metadata Documents** — if authorization server supports it (`client_id_metadata_document_supported: true`)
3. **Dynamic Client Registration** ([RFC 7591](https://datatracker.ietf.org/doc/html/rfc7591)) — fallback for backwards compatibility
4. Prompt user to enter client information if no other option

### Client ID Metadata Documents (Recommended)

Client uses an HTTPS URL as `client_id` pointing to a JSON metadata document:

```json
{
  "client_id": "https://app.example.com/oauth/client-metadata.json",
  "client_name": "Example MCP Client",
  "redirect_uris": ["http://127.0.0.1:3000/callback"],
  "grant_types": ["authorization_code"],
  "response_types": ["code"],
  "token_endpoint_auth_method": "none"
}
```

Client requirements:
- `client_id` URL **MUST** use HTTPS scheme and contain a path component
- Metadata **MUST** include `client_id`, `client_name`, `redirect_uris`
- `client_id` in metadata **MUST** match the document URL exactly

---

## Resource Parameter (RFC 8707)

MCP clients **MUST** implement Resource Indicators:

- **MUST** include `resource` parameter in both authorization and token requests
- **MUST** identify the MCP server the token is intended for
- **MUST** use the canonical URI of the MCP server

```
&resource=https%3A%2F%2Fmcp.example.com
```

MCP clients **MUST** send this parameter regardless of whether authorization servers support it.

---

## Scope Selection Strategy

Priority order for initial authorization:
1. Use `scope` from the `WWW-Authenticate` header in 401 response, if provided
2. If absent, use all scopes from `scopes_supported` in Protected Resource Metadata
3. If `scopes_supported` undefined, omit `scope` parameter

### Scope Challenge Handling (Step-Up Authorization)

When client has a token but needs additional permissions:
- Server responds **403 Forbidden** with `WWW-Authenticate: Bearer error="insufficient_scope", scope="required_scopes"`
- Client **SHOULD** initiate re-authorization with increased scopes
- Client **SHOULD** implement retry limits and track scope upgrade attempts

---

## Access Token Usage

| Rule | Level |
|------|-------|
| Client MUST use `Authorization: Bearer <token>` header | MUST |
| Authorization MUST be included in every HTTP request (even within same session) | MUST |
| Access tokens MUST NOT be in URI query string | MUST |
| Server MUST validate tokens on every request ([OAuth 2.1 Section 5.2](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-13#section-5.2)) | MUST |
| Server MUST validate tokens were issued for them as intended audience | MUST |
| Invalid/expired tokens MUST receive 401 response | MUST |
| Client MUST NOT send tokens to servers other than the issuing server's authorization server | MUST |
| Server MUST NOT accept or transit other tokens | MUST |
| Server MUST NOT pass through received tokens to upstream APIs | MUST |
| Client SHOULD attempt token refresh before re-authorization | SHOULD |

---

## Error Handling

| Status Code | Usage |
|-------------|-------|
| 401 Unauthorized | Authorization required or token invalid |
| 403 Forbidden | Invalid scopes or insufficient permissions |
| 400 Bad Request | Malformed authorization request |

---

## Security Requirements

| Rule | Level |
|------|-------|
| Authorization servers MUST implement OAuth 2.1 | MUST |
| MCP servers MUST implement Protected Resource Metadata ([RFC 9728](https://datatracker.ietf.org/doc/html/rfc9728)) | MUST |
| MCP clients MUST use PKCE for all authorization code requests | MUST |
| MCP clients MUST use S256 code challenge method when capable | MUST |
| Client MUST verify PKCE support via authorization server metadata before proceeding | MUST |
| If `code_challenge_methods_supported` absent, client MUST refuse to proceed | MUST |
| All authorization server endpoints MUST be served over HTTPS | MUST |
| All redirect URIs MUST be localhost or HTTPS | MUST |
| Authorization servers MUST validate exact redirect URIs (no wildcards) | MUST |
| Clients MUST store tokens securely | MUST |
| Client MUST include `resource` parameter per RFC 8707 | MUST |
| Server MUST validate token audience | MUST |
| Authorization servers SHOULD issue short-lived access tokens | SHOULD |
| For public clients, authorization servers MUST rotate refresh tokens | MUST |
| Clients and servers SHOULD support Client ID Metadata Documents | SHOULD |
| Clients and servers MAY support Dynamic Client Registration | MAY |

---

## Relationship to Other Auth Mechanisms

- **MCP Authorization** (this section): Authenticates the MCP client to the MCP server over Streamable HTTP
- **Elicitation URL mode**: Server redirects user to external URL for third-party auth (separate from MCP auth)
- **stdio transport**: No HTTP-level auth — server runs as subprocess with inherited permissions

---

## Extensions

MCP Authorization Extensions are optional, additive, composable, and versioned independently.
See: https://github.com/modelcontextprotocol/ext-auth
