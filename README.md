# MCP Toplist — MCP Server

**Over a quarter million MCP servers tracked.** [MCP Toplist](https://mcptoplist.com) follows Model Context Protocol servers across all major registries and ranks them by adoption and activity. This repository documents the hosted MCP server that exposes that index to AI assistants, so an agent can find the right MCP server for any task instead of browsing directories by hand.

- **Endpoint:** `https://mcptoplist.com/mcp`
- **Transport:** Streamable HTTP
- **Auth:** none (read-only)
- **Website:** [mcptoplist.com](https://mcptoplist.com) · [setup guide for all clients](https://mcptoplist.com/connect)

## Tools

| Tool | Description |
|---|---|
| `search_servers` | Keyword search by name, organization, and description — over a quarter million MCP servers tracked, ranked by relevance and popularity |
| `get_server_details` | Full detail for one server: description, GitHub stars, rank, version count, and registry listings |

## Quick start

**Claude Code**

```sh
claude mcp add --transport http mcptoplist https://mcptoplist.com/mcp
```

**Claude (web / desktop)** — Settings → Connectors → Add custom connector → `https://mcptoplist.com/mcp`

**Cursor / VS Code / Windsurf**

```json
{
  "mcpServers": {
    "mcptoplist": {
      "url": "https://mcptoplist.com/mcp"
    }
  }
}
```

**ChatGPT** — Settings → Connectors → Advanced → Developer mode → add MCP connector with URL `https://mcptoplist.com/mcp`

## Example prompts

- *"Find an MCP server for Postgres with good adoption"*
- *"What are the top browser automation MCP servers right now?"*
- *"Compare the most popular GitHub MCP servers"*

Every result carries a `mcptoplistUrl` linking to the server's live ranking page, and an `auth` object saying whether it runs without setup or needs credentials.

## About the data

Rankings update twice a day from the official MCP registry, Glama, Smithery, mcp.so and PulseMCP — deduplicated so each server is counted once — with adoption signals from GitHub, npm and PyPI. See [mcptoplist.com](https://mcptoplist.com) for the live leaderboard, category breakdowns, and organization pages.

Built by [BIFF.ai](https://biff.ai).
