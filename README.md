# CZB News MCP server

Read CZB News from an AI assistant: the daily and weekly crypto briefs, in-depth articles, a glossary of crypto terms, the CZB theft database (major crypto hacks and thefts, CC BY 4.0) and our own on-chain alerts (USDT/USDC mints and burns, large transfers, Bitcoin difficulty, Ethereum gas). The server is hosted by us and read-only.

```
https://news.czb.com/mcp
```

Transport: Streamable HTTP. [Documentation and terms](https://news.czb.com/en/api)

## Get a free API key

1. Sign in at [news.czb.com/en/api](https://news.czb.com/en/api) with a CZB account (free; register at czb.com).
2. Create a key on that page (up to 3 per account). The full key is shown once: save it.
3. Send it with every request in the header `X-API-Key: <key>` (or `Authorization: Bearer <key>`).

Connecting and listing the tools work without a key; calling a tool needs one. Never put the key in the URL.

## Connect

**Claude Code**

```bash
claude mcp add --transport http czb-news https://news.czb.com/mcp --header "X-API-Key: YOUR_KEY"
```

**Cursor**: add this to `~/.cursor/mcp.json`.

```json
{
  "mcpServers": {
    "czb-news": {
      "url": "https://news.czb.com/mcp",
      "headers": { "X-API-Key": "YOUR_KEY" }
    }
  }
}
```

Other clients: any MCP client that can send a custom header with Streamable HTTP. Clients that only take a URL (and OAuth) cannot call the tools.

## Tools

| Tool | What it returns |
|---|---|
| `latest_reports` | The newest Morning Brief, Weekly and Monthly, with a source link and time for each highlight |
| `search_articles` | Articles and reports by keyword, type, topic and time |
| `get_article` | One item by id; articles come as Markdown with their source list |
| `glossary_lookup` | Definitions of crypto and finance terms |
| `list_topics` | The topics used to group the coverage |
| `get_topic` | One topic with its timeline of articles, reports and on-chain alerts |
| `search_hacks` | Cases of the CZB theft database by year, victim, method, chain, amount or keyword |
| `get_hack` | One case with its progress entries and sources |
| `latest_onchain_alerts` | Our own on-chain alerts, with transaction or block links |

Try asking: "What happened in crypto today, according to CZB News?"

## Languages and AI labels

The originals are in Simplified Chinese. `lang=en`, `ja`, `ko`, `vi`, `th` or `tr` returns AI translations where they exist; the theft database comes in Chinese and English. In-depth articles are written with AI and reviewed by an editor before publishing; brief highlights are written by AI. Each item says so in its data.

Third-party news flashes, prices and other third-party data are not included.

## Limits and terms

60 requests a minute and 5,000 a day per account (all its keys together). Credit the content as "Source: CZB News" with a link to the item's page; the theft database is CC BY 4.0. The [terms](https://news.czb.com/en/api#terms) have the rest.

Questions: contact@czb.com

## About this repository

It holds `server.json`, the entry for the [MCP Registry](https://registry.modelcontextprotocol.io), and the workflow that publishes it. The server's own code is not here.
