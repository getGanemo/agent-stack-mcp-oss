# agent-stack-mcp

MCP (Model Context Protocol) tooling and integration setups for [AWaC](https://github.com/) workspaces.

## What lives here

- **`rules/`** — `use_mcp_tools.md`, `use_notebooklm_research.md`. Conventions for invoking MCP tools and using NotebookLM as a research surface.
- **`workflows/`** — `setup-mcp-http-antigravity.md`, `setup-mcp-http-claude.md`, `setup-mcp-notebooklm.md`. Setup recipes for connecting workspaces to MCP servers.

## When to include

Add `mcp` to `workspace.yml/stacks` whenever the project will leverage MCP servers (knowledge brains, NotebookLM, Antigravity, etc.) from inside the agent.
