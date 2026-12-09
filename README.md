# Knowra MCP Server Guide

Connect AI assistants to [Knowra](https://knowra.app) via the remote Model Context Protocol (MCP) server for audited research digests, full-text Scout screening reports, and arXiv/OpenAlex literature search around your Research Focus.

- **Remote endpoint:** `https://mcp.knowra.app/mcp` (Streamable HTTP)
- **Official MCP Registry:** `app.knowra/knowra`
- **Authentication:** OAuth 2.1 or personal API key (requires a [Knowra](https://knowra.app) account)
- **Website:** https://knowra.app

## What Knowra MCP Provides

Knowra shares your account, Research Focus, Scout allowance, and unlocked papers across Email Digests, MCP clients, Web, and iOS.

| Tool | Description |
| --- | --- |
| `get_digest` | Read public weekly digests (15 research tracks) or your personal weekly/monthly digest, with drill-down into paper items audited against the original papers. |
| `get_scout` | Read a structured full-text Scout screening report (methods, quantitative findings, experimental setup, limitations, and verification points) for a paper. |
| `search_papers` | Search recent arXiv preprints and OpenAlex journal/conference literature, with `scout_available` hints for deeper screening. |
| `get_research_focus` | View your saved Research Focus (`scope`, `preferences`, `cadences`) and monthly MCP update allowance. |
| `set_research_focus` | Update your saved Research Focus (`scope` and `preferences`). |
| `get_usage` | Check your current Scout allowance, remaining quota, and reset timestamp. |

> **Scope note:** Digests and Scout reports are paper-screening tools to help you decide which papers deserve a full PDF read. They do not replace reading the original paper.

## Authentication

All requests to `https://mcp.knowra.app/mcp` require a Knowra account using either:

1. **OAuth 2.1 (Recommended):** Supported clients discover OAuth metadata automatically from `https://mcp.knowra.app/.well-known/oauth-protected-resource` and open a browser login flow.
2. **Personal API Key:** Generate a personal key (`knowra_...`) from your [Knowra Account](https://knowra.app/account) page and send it in the `Authorization: Bearer <KNOWRA_API_KEY>` header.

## Client Setup

### VS Code / GitHub Copilot

Add to your `.vscode/mcp.json` (or user `mcp.json`):

```json
{
  "servers": {
    "knowra": {
      "type": "http",
      "url": "https://mcp.knowra.app/mcp"
    }
  }
}
```

VS Code will prompt you to sign in via OAuth on first connect. To use a personal API key instead, add a `headers` block with `"Authorization": "Bearer ${input:knowra-api-key}"`.

### Cursor

Add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "knowra": {
      "url": "https://mcp.knowra.app/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http knowra https://mcp.knowra.app/mcp
```

### OpenAI Codex CLI

Using OAuth:

```bash
codex mcp add knowra --url https://mcp.knowra.app/mcp
codex mcp login knowra
```

Or using a personal API key in `~/.codex/config.toml` (with `KNOWRA_API_KEY` exported in your environment):

```toml
[mcp_servers.knowra]
url = "https://mcp.knowra.app/mcp"
bearer_token_env_var = "KNOWRA_API_KEY"
tool_timeout_sec = 120
```

## Example Prompts

- *"What mattered most in my research focus this week, and which 2 or 3 papers should I read first?"*
- *"Search recent arXiv and OpenAlex papers on [topic], then pull Scout reports for the top 3 so we can compare their experimental setups and limitations."*
- *"Check my latest Knowra digest and flag any papers that challenge what I'm working on right now."*

## Support & Feedback

- **Issues:** Open an issue in this repository for MCP integration bugs or documentation feedback.
- **Email:** support@knowra.app
- **Website:** https://knowra.app

## License

This documentation repository is licensed under the [MIT License](./LICENSE). The hosted Knowra MCP service (`https://mcp.knowra.app/mcp`) is a proprietary service operated by Knowra.
