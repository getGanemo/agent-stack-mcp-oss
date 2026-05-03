---
description: Wire up an HTTP-streamable MCP server in Claude Code at user scope. Generic example — replace placeholders with the values your MCP service provides. Goal is to register the server via the `claude mcp add` CLI, verify it connects, and validate that its tools are visible in the next session.
---

## CONTEXT (READ FIRST)

- **Target transport:** HTTP streamable (NOT the legacy SSE transport). Modern MCP servers expose a single endpoint (often `/mcp/`) that speaks streamable HTTP.
- **Canonical URL pattern:** `https://<your-mcp-server>/mcp/?token=<TOKEN>` — note the **trailing slash on `/mcp/`** to avoid an HTTP→HTTPS 307 redirect that breaks the connection through a CDN.
- **Auth:** typically a token passed as a query param (`?token=...`) or as `Authorization: Bearer <token>` header. The server-side ASGI middleware resolves the tenant/user from there.
- **Lesson learned (IMPORTANT):** on Windows, `claude mcp add` with `--scope project` sometimes fails to resolve the project path because of inconsistent backslash/forward-slash handling and drive-letter capitalisation. Use **`--scope user`** to guarantee the entry works in any session.

Throughout this workflow, the following placeholders appear:

| Placeholder | What it means |
|---|---|
| `<your-mcp-server>` | Hostname of the MCP server (e.g. `api.example.com`) |
| `<service-name>` | Short slug for the server, used as the entry name in `claude mcp` (e.g. `myservice`) |
| `<TOKEN>` | The API token issued by the service |

## PROCEDURE (STRICT, SEQUENTIAL)

### 1. PRE-FLIGHT DIAGNOSIS

1.1 Detect OS, shell, and where Claude Code's config lives:
   - Windows: `C:\Users\<user>\.claude.json`
   - macOS/Linux: `~/.claude.json`

1.2 Check the `claude` CLI is available:
```bash
claude --version
```

1.3 List the MCPs already registered, save the output for comparison:
```bash
claude mcp list
```

### 2. TOKEN COLLECTION

2.1 Ask the user for their **MCP token for `<service-name>`**.

2.2 If the user does not yet have a token, walk them through generating one in the service UI:
   - Log in
   - Go to **Settings**
   - Find **MCP Tokens** (or **API Tokens**)
   - Name it (e.g. `Claude Code`) and click **Create token**
   - Copy the value displayed once — most services do not show it again
   - Paste it back into the chat

2.3 If the service documents a token format (prefix, length), validate it before continuing. Otherwise check it is a non-empty string.

### 3. CONFIG BACKUP

3.1 Back up `~/.claude.json` before changing it:
```bash
# Windows (Git Bash)
cp "$HOME/.claude.json" "$HOME/.claude.json.bak.$(date +%s)" 2>/dev/null || cp "/c/Users/$USER/.claude.json" "/c/Users/$USER/.claude.json.bak.$(date +%s)"
# macOS/Linux
cp ~/.claude.json ~/.claude.json.bak.$(date +%s)
```

### 4. REGISTER AT USER SCOPE

4.1 Register the MCP via the CLI. `--scope user` is global — it works in every project:
```bash
claude mcp add --scope user <service-name> --transport http "https://<your-mcp-server>/mcp/?token=<TOKEN>"
```

**Critical notes:**
- Use `--scope user` (NOT `project` — on Windows the project path may not resolve correctly).
- Use `--transport http` (NOT `sse` — modern MCP servers use streamable HTTP).
- Keep the **trailing slash** on `/mcp/` (without it many servers respond with a 307 redirect to HTTP that breaks the connection).

### 5. CONNECTION CHECK

5.1 Confirm the entry appears and connects:
```bash
claude mcp list | grep -i <service-name>
```
Expected output:
```
<service-name>: https://<your-mcp-server>/mcp/?token=... (HTTP) - ✓ Connected
```

5.2 If it shows `✗ Failed to connect`:
   - Confirm reachability: `curl -s https://<your-mcp-server>/health` should return a healthy payload (if the service exposes one).
   - Confirm the token is alive:
```bash
curl -s -X POST "https://<your-mcp-server>/mcp/?token=<TOKEN>" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"initialize","params":{"protocolVersion":"2024-11-05","capabilities":{},"clientInfo":{"name":"test","version":"1.0"}}}' \
  --max-time 10
```
The response should be `200 OK` with `event: message` and the `initialize` handshake.
   - If `curl` works but `claude mcp list` shows failed → the entry is in the wrong place in `~/.claude.json`. It must sit under the top-level `mcpServers` key (user scope), not nested inside `projects.<path>.mcpServers`.

### 6. SESSION ACTIVATION

6.1 MCPs are loaded **at startup** in Claude Code. Tell the user to:
   - Fully close Claude Code (close the window — `/clear` is not enough)
   - Reopen it
   - Return to this workspace

### 7. POWER VALIDATION (KPIs)

Once Claude Code has restarted, confirm the tools are visible (use `ToolSearch` with the service name as the query). The expected tools are whichever the service ships — consult its docs for the canonical list. Lightweight examples: `list_documents`, `whoami`, `ping`.

7.2 Make a real call. If the response says `{"error": "No workspace found"}` or similar, the token did not resolve a tenant — return to step 2 and reissue the token.

## RULES OF THUMB

- **LOGS:** show the exact commands run and their output.
- **IDEMPOTENCE:** if the MCP is already registered (`claude mcp list` shows it), do not duplicate — run `claude mcp remove <service-name> --scope user` first if you need to update the token.
- **NO HARDCODING** the token in repo files or commits. The token lives in `~/.claude.json`, outside the repo.
- **ERRORS:** on failure, stop, identify the root cause, propose a fix, and wait for confirmation.
- **VALIDATION:** do not advance to the next step until the previous one is confirmed.

## AGENT WRAP-UP

Once the tools respond:
1. A **summary** of what the service exposes for this user (e.g. how many documents the workspace already holds, how many repos are connected, any quotas reported).
2. Suggest **2 concrete first tasks** the user can run now (e.g. "ingest your recent meeting notes via `ingest_document`", "search with a question about your processes").
3. Remind the user that in the service's **Settings → GitHub** (or equivalent) they can connect one or more repos so edits and crystallizations land as commits/PRs.
