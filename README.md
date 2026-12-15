# CZB News MCP server

Read CZB News from an AI assistant: the daily and weekly crypto briefs, in-depth articles and a glossary of crypto terms. The server is hosted by us, read-only, and needs no account or key.

```
https://news.czb.com/mcp
```

Transport: Streamable HTTP. [Documentation and terms](https://news.czb.com/en/api)

## Connect

**Claude Code**

```bash
claude mcp add --transport http czb-news https://news.czb.com/mcp
```

**Claude**: Settings → Connectors → Add custom connector. Enter the URL above and leave the OAuth fields empty.

**Cursor**: add this to `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "czb-news": { "url": "https://news.czb.com/mcp" }
  }
}
```

## Tools

| Tool | What it returns |
|---|---|
| `latest_reports` | The newest Morning Brief, Weekly and Monthly, with a source link and time for each highlight |
| `search_articles` | Articles and reports by keyword, type, topic and time |
| `get_article` | One item by id; articles come as Markdown with their source list |
| `glossary_lookup` | Definitions of crypto and finance terms |
| `list_topics` | The topics used to group the coverage |

Try asking: "What happened in crypto today, according to CZB News?"

## Languages and AI labels

The originals are in Simplified Chinese. `lang=en`, `ja`, `ko` or `vi` returns AI translations where they exist. In-depth articles are written with AI and reviewed by an editor before publishing; brief highlights are written by AI. Each item says so in its data.

News flashes, prices and other third-party data are not included.

## Limits and terms

60 requests a minute and 5,000 a day per IP address. Credit the content as "Source: CZB News" with a link to the item's page. The [terms](https://news.czb.com/en/api#terms) have the rest.

Questions: contact@czb.com

## About this repository

It holds `server.json`, the entry for the [MCP Registry](https://registry.modelcontextprotocol.io), and the workflow that publishes it. The server's own code is not here.
