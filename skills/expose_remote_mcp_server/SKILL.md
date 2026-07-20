---
name: expose_remote_mcp_server
description: >
  USE when BUILDING or EXPOSING a remote MCP server (Streamable HTTP) that hosted
  agents must authenticate against — anything ending in a
  `https://mcp.<product>.com/mcp` connector URL added in Claude/ChatGPT. Read it
  BEFORE designing the auth flow. Encodes the two blockers that are invisible
  until a real connector tries to connect: (1) hosted clients refuse tokens whose
  `aud` is not bound to the resource (RFC 8707), and most OIDC providers cannot
  emit that `aud`, so you MUST build an OAuth 2.1 authorization-server shim at the
  resource edge; (2) the MCP SDK returns 403 to EVERY authenticated request when
  the server listens on loopback behind a reverse proxy (DNS-rebinding heuristic).
  Also covers instrumentation, the deploy/verify sequence, and the security-review
  items a production OAuth AS needs. Does NOT apply to CONSUMING MCP servers —
  for that see `use_mcp_tools` and the `setup-mcp-*` workflows.
---

# Expose a Remote MCP Server (OAuth 2.1) to Hosted Agents

How to build and ship an MCP server that hosted agent connectors (Claude,
ChatGPT) can actually connect to.

> **Why this skill exists:** a production rollout took multiple failed connector
> attempts because **two independent bugs were stacked and the first masked the
> second**. Both are architectural, not typos — anyone exposing a remote MCP
> server behind a reverse proxy will hit them.

---

## Step 0 — Decide if you need an authorization server at all

| Client | Auth | AS shim needed? |
|---|---|---|
| Your own CLI / backend | Bearer from your IdP directly | **No** |
| Hosted agent connector ("custom connector") | Full OAuth 2.1 discovery + DCR + PKCE | **Yes** — read on |

Hosted connectors enforce the MCP spec's confused-deputy protection: they will
**not reuse an access token whose `aud` is not bound to the resource** they are
calling. They send the RFC 8707 `resource=https://mcp.<product>.com/mcp`
parameter and expect that exact value back in the token's `aud`.

## Step 1 — Confirm the blocker before building anything

**Most OIDC providers cannot emit a URL in `aud` today.** RFC 8707 (Resource
Indicators) is not widely implemented, and the usual workarounds do not help:

| Attempt | Typical result |
|---|---|
| Native RFC 8707 resource indicators | Unsupported by most providers; the `resource` parameter is silently ignored |
| Injecting `aud` via a custom-claim / claims-mapping hook | Providers generally refuse to let a hook overwrite a reserved claim like `aud` |
| An "extra audience" setting at app/API level | Usually accepts only client/API identifiers, never arbitrary URIs |
| Token Exchange (RFC 8693) | The exchanged token's `aud` is still an identifier, not your resource URL |

**Verify it against your own IdP before assuming either way.** We use
[Prysm:ID](https://prysmid.com) as the identity provider; at the time of writing
it does not emit resource-bound audiences, so the shim below is required. Your
provider may differ — check its discovery document for
`resource_indicators_supported` before building anything.

**Symptom if you skip this step:** the OAuth flow succeeds end-to-end (the IdP
logs show `/token → 200`), the client downloads your JWKS and validates the
token — and then **silently discards it, never sending a bearer**. Zero
authenticated requests reach your server, and the connector shows a generic
"authorization failed" with no server-side trace.

→ **The fix is an OAuth 2.1 AS shim at the edge of the MCP resource.**

## Step 2 — Build the shim

The shim speaks OAuth to the hosted client, delegates identity to your IdP
upstream, and mints its OWN token with `aud = <your resource URL>`.

**Trust path — keep your API untouched.** The shim stores the user's UPSTREAM IdP
tokens in a session; the MCP endpoint forwards the **IdP** token to your API
(never the shim's own token). Your API's existing validation does not change.
*Do not* teach the API to trust a second issuer — that widens your most sensitive
trust surface for no benefit.

**Build vs adopt.** Build the narrow AS yourself and adopt vetted primitives. MCP
SDKs typically provide metadata *types* (RFC 8414/9728/7591) and client helpers
but **no AS server**. Avoid pulling in a full authorization-server framework:
wrong shape and a much larger surface for a delegating shim with two grants,
public PKCE clients and no consent UI of its own.

**Surface to expose** (same host as the MCP endpoint):

| Endpoint | Notes |
|---|---|
| `/.well-known/oauth-protected-resource` (RFC 9728) | `authorization_servers` MUST point at the **shim**, not your IdP. This is the pivot that makes the client run OAuth against you |
| `/.well-known/oauth-authorization-server` (RFC 8414) | `resource_indicators_supported: true`, `code_challenge_methods_supported: ["S256"]`, `token_endpoint_auth_methods_supported: ["none"]` |
| `POST /register` (RFC 7591 DCR) | Hosted clients register themselves on the fly |
| `GET /authorize`, `POST /token`, `GET /jwks` | Your own AS |
| `GET /oauth/upstream/callback` | Where your IdP returns |

**Sign with a managed KMS key** (asymmetric RSA, sign/verify): sign per token and
fetch the public key once at boot to publish the JWKS. The private key never
leaves the KMS. Fail closed at startup if the key is unreachable.

**Client authentication against your IdP:** do **not** trust the client-auth
method your provider's console or API *reports*. Some providers report a public
client while the token endpoint still demands a secret. Probe it directly with a
throwaway code:

```bash
curl -sS -X POST https://<idp>/oauth/v2/token \
  -d grant_type=authorization_code -d code=bogus \
  -d redirect_uri=<your-callback> -d code_verifier=aaaa...(64 chars) \
  -d client_id=<client-id>
```

| Response | Meaning |
|---|---|
| `invalid_client` (missing/empty secret) | Confidential — you must send `client_secret_basic` |
| An error about the **code** (e.g. `invalid_grant`) | ✅ Client auth PASSED; it is only rejecting the bogus code |

Support **both** modes in your config (secret optional): Basic auth when a secret
is configured, `client_id` in the body when not.

## Step 3 — The reverse-proxy 403 (kills every authenticated request)

**This one is invisible until a bearer actually arrives.**

MCP SDKs' Streamable HTTP handlers auto-enable DNS-rebinding protection: if a
request arrives on a **loopback listener** with a **non-loopback `Host`**, they
answer `403 Forbidden: invalid Host header`. The heuristic assumes you are a
local development server. The standard production topology (CDN → reverse proxy
terminating TLS → `127.0.0.1:<port>`) trips it on **every** request.

Do **not** simply disable the protection. Replace it with a stricter, explicit rule:

```go
&mcp.StreamableHTTPOptions{
    Stateless: true, JSONResponse: true,
    DisableLocalhostProtection: true,   // false positive behind our proxy
}
// …and wrap the handler with your own Host allowlist:
// accept ONLY the canonical public host (from your resource URL) + loopback
// (on-box health checks). Everything else → 403 + log.
```

Verify **on the box**, since the proxy rewrites `Host`:

```bash
curl -o /dev/null -w "%{http_code}\n" -H "Host: evil.example"      http://127.0.0.1:<port>/mcp   # 403
curl -o /dev/null -w "%{http_code}\n" -H "Host: mcp.<product>.com" http://127.0.0.1:<port>/mcp   # 401 (reaches auth)
```

## Step 4 — Instrument BEFORE you debug

A connector failure gives you a generic client-side message and nothing else.
Log from the start:

- **Every OAuth request**: method, **path only**, status. *Never* query strings —
  they carry authorization codes, `state` and PKCE material.
- **The upstream token error CODE** (`invalid_client`, `invalid_grant`) — that is
  diagnostic and not sensitive. Never the `error_description` or raw body, which
  can echo request material.
- **Accepted bearers** (subject + tenant only), not just rejections. Without this,
  "the client never called" is indistinguishable from "it called and the
  transport rejected it".
- **On the MCP endpoint**: method, status, whether an `Authorization` header was
  present (never its value), and the `Accept` header (Streamable HTTP negotiates
  JSON vs SSE with it).

## Step 5 — Deploy and verify

1. Deploy with the shim **behind a flag, off** → confirm zero behaviour change.
2. Provision the signing key and grant the runtime role sign + get-public-key.
   Additive; restarts nothing.
3. Write the config, flip the flag, and **verify + auto-rollback in the same
   step** (health endpoint must report the shim active; if not, revert the flag
   and restart).
4. Public smoke: `authorization_servers` points at the shim, the AS metadata
   advertises `resource_indicators_supported`, `/jwks` serves your key, and
   `/mcp` returns 401 with a `WWW-Authenticate … resource_metadata` challenge.
5. **Verify by a real tool call from the connector** — never by URL probing.

## Security review — items a production AS must pass

Found by adversarial review of a real implementation; check all of them:

- **Session store race** — if the store's mutex only guards the map, a concurrent
  token refresh can zero the upstream-token bytes *while another request copies
  them into an outbound header*, forwarding a truncated bearer. Guard the session
  fields themselves and single-flight the refresh (two callers spending the same
  upstream refresh token trips the IdP's reuse detection and kills the session).
  **Run your race detector in CI.**
- **Upstream endpoints must be https-validated** — client credentials ride an
  Authorization header.
- **Open-redirect via DCR** — anyone can register a client with their own redirect
  URI. Answer structural pre-login `/authorize` errors with a plain 400 instead of
  redirecting, or you become an open redirector on a trusted domain.
- **Token responses must be `no-store`** — watch for a shared JSON writer that
  overwrites the header with a cacheable one.
- **Strip AS-controlled query keys** (`code`, `state`, `error`) from a registered
  `redirect_uri` before merging your own parameters.
- **Fail closed** — if the shim is enabled but cannot build, return 503 rather
  than silently downgrading to a weaker auth path.

## Method rules (learned the hard way)

- **An endpoint that returns 401 without a token is NOT proven.** It only proves
  it rejects. If no authenticated request has ever succeeded, the happy path is
  unexercised — that is exactly where the second bug lived.
- **Never declare success from server logs alone.** The OAuth flow completing on
  your side does not mean the client connected. Confirm on the client.
- **When two symptoms disagree, suspect stacked bugs.** Fixing the first can
  reveal a second that was previously unreachable.
- A changed error message ("authorization failed" → "could not connect") means
  you moved to a **different** failure — that is progress; re-diagnose instead of
  re-applying the old fix.

## Rules / Constraints

- NEVER put a client secret in a remote-command string, a log line, or a repo.
  Store it in a secrets manager and read it on the box at deploy time.
- NEVER log query strings on OAuth endpoints.
- NEVER weaken DNS-rebinding protection without replacing it with a stricter
  explicit Host allowlist.
- Your API remains the authorization authority; the shim only rebinds the audience.
- In-memory sessions mean a restart invalidates issued tokens and clients must
  re-authenticate. Note this before promising uptime, or persist them encrypted.
