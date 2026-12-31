# Luma Events Scraper MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-luma-events-scraper/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-luma-events-scraper) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-luma-events-scraper%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-luma-events-scraper&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-luma-events-scraper)](https://www.npmjs.com/package/@mambalabsdev/mcp-luma-events-scraper) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-luma-events-scraper)](https://www.npmjs.com/package/@mambalabsdev/mcp-luma-events-scraper) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-luma-events-scraper)](https://github.com/mambalabsdev/mcp-luma-events-scraper/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-luma-events-scraper) <a href="https://serverdex.io/server/com-mambabuilt-mcp-luma-events-scraper?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Luma Events Scraper: listed on Serverdex" width="123" height="40" loading="lazy"></a>
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mambalabsdev-mcp-luma-events-scraper-a5a571b0/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mambalabsdev-mcp-luma-events-scraper-a5a571b0)


An MCP server for the Mamba Labs Luma Events Scraper actor on Apify. Upcoming public Luma events by city, category, or organizer calendar.

![Luma Events Scraper output sample](docs/screenshots/luma-events-scraper.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Give Luma cities, categories, organizer calendars, or event links. The actor reads Luma's public event feeds, the same ones luma.com shows a logged out visitor, and returns one row per upcoming event: date, venue, ticket price, guest count, host names, the organizer's links, and each host's website domain, LinkedIn company page, and X handle. Events already returned by an earlier source are skipped free. Attendee lists are never read.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-luma-events-scraper": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-luma-events-scraper"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_luma_events` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "List AI events in San Francisco in the next two weeks."
- "What events does the luma.com/genai-sf calendar have coming up?"
- "Find paid tech events in New York this month with their organizers' websites."

## Tool

`search_luma_events`. One tool. Example arguments:

```json
{
  "cities": [
    "sf"
  ],
  "categories": [
    "ai"
  ],
  "days_ahead": 14
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `cities` | array | no | Luma cities, by the slug or name on luma.com/discover, for example sf, nyc, london, berlin, or San Francisco. Each city is one search of its upcoming events. One per line. In Clay, put the column inside a one item list. |
| `categories` | array | no | Optional. Luma categories to search inside each city: ai, tech, crypto, climate, arts, food, fitness, wellness, books, games, running, family. Each city and category pair is one search. |
| `calendars` | array | no | Luma calendar links or slugs of organizers, communities, or companies, for example https://luma.com/genai-sf. Each calendar returns its upcoming events. |
| `event_urls` | array | no | Luma event links, for example https://luma.com/t7e37p66. Each returns one row with its categories and description. |
| `keywords` | array | no | Optional. Keep only events whose name contains one of these words, for example founders or GTM. Matching ignores case. |
| `days_ahead` | number | no | Only events that start within this many days from now. Default 30, up to 365. |
| `max_events_per_source` | number | no | Stop each city, calendar, or city and category search after this many new events. Default 100, up to 1,000. |
| `include_details` | boolean | no | true reads each event's page data for its categories and description (one more request per event, same price). Default false. |
| `max_charge_usd` | string | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `event-row`, one event | $0.004 | $0.0038 | $0.0036 | $0.0034 |
| `apify-actor-start`, per run start | $0.005 | $0.005 | $0.005 | $0.005 |

Sources with no match, unknown cities, calendars, or categories, repeats, rate limits, API errors, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/luma-events-scraper](https://apify.com/mambalabs/luma-events-scraper)

## License

MIT. See [LICENSE](LICENSE).
