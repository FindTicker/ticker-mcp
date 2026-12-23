# Ticker MCP

Ticket market data for ticket brokers, inside the AI you already use. Connect Claude, ChatGPT, Cursor, Perplexity or any MCP client, sign in with your Ticker account, and ask in plain words.

What it covers, in one page: [findticker.com/ticket-market-data-mcp](https://findticker.com/ticket-market-data-mcp?utm_source=github&utm_medium=readme). Setup guides for every client: [findticker.com/docs/mcp](https://findticker.com/docs/mcp?utm_source=github&utm_medium=readme).

## Questions brokers ask

### Is there an MCP server for ticket brokers?

Yes. Ticker runs a hosted MCP server at `https://api.findticker.com/mcp`. Add it to Claude, ChatGPT, Cursor, Perplexity or any MCP client, sign in once, and ask about completed sales, primary seats, section prices and demand on upcoming events.

### Can ChatGPT or Claude see live ticket resale prices?

Yes, once Ticker is connected. Your AI reads each section's asking prices before and after fees, marketplace by marketplace, with face value beside them, now and over the last 7 days.

### Can my AI see what tickets sold for?

Yes. `get_sales` returns completed resale sales with their sale time, section, row, tickets and listed price, for one event, performer or venue, or ranked across the market.

### Can it tell me how many primary seats are left in each section?

Yes. `get_event_sections_live` returns the open seats in each section of an event on the primary market, with the lowest, median and highest price and the section's capacity.

### Do I need an API key?

No. The server signs you in with OAuth: your client opens findticker.com, you approve access, and the client keeps a short-lived token that refreshes itself.

### Can I try it for free?

Yes. A free Ticker account connects with a tool-call allowance. Paid plans raise it and open more markets.

## Worked examples

Ask in your own words. Your AI picks the tools; these are the calls it makes and what comes back.

### 1. Where is the primary market moving?

Ask: "Which events had the most primary seats taken in the last 24 hours?"

Your AI calls `get_sales` with a market-wide ranking over 24 hours. You get the events ranked by primary seats taken in that window.

### 2. Sold comps for one section

Ask: "Show completed sales in section 104 of this event this week, with row and listed price."

Your AI calls `search_events` to find the event, then `get_sales` for it. You get the completed sales with their sale time, section, row, tickets and listed price.

### 3. Seats left by section

Ask: "How many seats are open in each section on the primary market, and which sections lost the most since Monday?"

Your AI calls `get_event_sections_live` for now and for Monday, and compares the two. You get each section's open seats, prices and capacity, and the sections that lost the most.

### 4. The cheapest seat in every section

Ask: "What is the lowest asking price after fees in each section of this event, marketplace by marketplace?"

Your AI calls `get_event_sections`. You get one row per section with each marketplace's prices and tickets side by side, before and after fees.

### 5. One seat's history

Ask: "Show every change to seat 12 in row F of section 104 at this event."

Your AI calls `get_event_seats` with the history view. You get each change to that seat on the primary market: when it was listed, repriced or went off sale.

## What your AI reads

- Completed resale sales by section and row, on one event or ranked across the market.
- Primary seats taken by section and how that changed over time, with the seats each presale and the public on sale released.
- Seat history on the primary market: every change to each seat, one seat at a time or a whole section.
- Primary and resale on one event: each section's asking prices before and after fees, marketplace by marketplace, with face value beside them.
- Price and demand history for any event, and a screener across upcoming events.

## Server URL

```
https://api.findticker.com/mcp
```

Streamable HTTP. OAuth 2.1 with PKCE. No API key to create or store.

## Connect

**Claude** (any plan, Free included): Customize, Connectors, select +, find Ticker, Connect. In a chat, open + and Connectors and switch Ticker on. On Team and Enterprise an owner adds Ticker first.

**ChatGPT** (any plan, web, desktop and mobile): open [Ticker in ChatGPT's plugin directory](https://chatgpt.com/plugins/plugin_asdk_app_6ace848683388191b9d2aa33553923eb) (or open Plugins and search for Ticker). Select Install plugin, then sign in to Ticker and approve access. In a chat, type @ and pick Ticker, or just ask. Workspace without the Ticker plugin? Add it as a custom MCP server instead: Plugins, select +, then Add custom MCP server, paste the server URL, choose OAuth, then Create as a plugin (no Add custom MCP server in the menu? Turn on Developer mode in Settings first).

**Perplexity** (Pro, Max or Enterprise): Plugins or Customize, Connectors, Add custom, Add MCP connector, Remote. Name it Ticker and paste the server URL. Under Advanced, set Authentication to OAuth and Transport to Streamable HTTP, tick the box, then Add.

**Cursor** (`~/.cursor/mcp.json`, then restart Cursor):

```json
{ "mcpServers": { "ticker": { "url": "https://api.findticker.com/mcp" } } }
```

**Claude Code**:

```bash
claude mcp add --transport http ticker https://api.findticker.com/mcp
claude mcp login ticker
```

**Codex CLI**:

```bash
codex mcp add ticker --url https://api.findticker.com/mcp
codex mcp login ticker
```

**VS Code (Copilot)**:

```bash
code --add-mcp '{"name":"ticker","type":"http","url":"https://api.findticker.com/mcp"}'
```

**Gemini CLI**: `gemini mcp add --transport http ticker https://api.findticker.com/mcp`, restart it, then run `/mcp auth ticker`.

**Any other client**: point it at the server URL. It follows the OAuth flow on first use.

## Sign in

Your client registers itself (Dynamic Client Registration or a Client ID Metadata Document) and opens findticker.com, where you sign in and approve access. The token is Ticker's own, short-lived, and refreshes itself. Revoke it from your client or from your Ticker account settings.

A free account connects with a tool-call allowance. Paid plans raise it and open more markets: [findticker.com/plans](https://findticker.com/plans?utm_source=github&utm_medium=readme).

## Tools

| Tool | What it answers |
| --- | --- |
| `screen_events` | Upcoming events filtered and ranked by price, price change, listings, primary seats left, demand, sales, date and place |
| `list_screen_columns` | The columns and preset screens a screen can use |
| `search_events` | Events by name, performer, venue or date, with their ids |
| `get_event_analytics` | Every number Ticker holds for one event, now or on past dates; with view `fees`, the buyer fees marketplaces add, for one event or over time |
| `get_event_bundle` | One event's headline numbers, price history and top sections in one call |
| `get_event_chart` | An event's price or demand history as a series, with a chart image |
| `get_event_sections` | Section prices and listings for one event, before and after fees, now and over the last 7 days |
| `get_event_sections_live` | Open seats per section on the primary market, now or at a past moment, with prices and capacity |
| `get_event_seats` | Single seats on the primary market's seat map: open now or at a past moment, each seat's history, and what each sale window released |
| `get_event_sellers` | Seller concentration on one event, shown anonymously |
| `get_sales` | Completed resale sales and primary seats taken, for one event, performer or venue, or ranked across the market |
| `get_performer_analytics` | A performer's numbers and history across their shows |
| `get_venue_schedule` | A venue's upcoming events with sale dates and the lowest price |
| `check_coverage` | Up to 1,000 events at once, by id or event link: the event each one names and the markets Ticker reads for it |
| `research_event` | Recent dated news coverage of an event and its performers |
| `search_docs` | The parts of Ticker's docs that answer a question, each with its page and heading |
| `watch_event`, `unwatch_event`, `list_watchlist` | Star an event and set its alerts, stop watching, list what you watch |
| `create_view`, `update_view`, `delete_view`, `list_views` | Views: saved screens that alert you when an event enters |
| `get_view_alert_preview`, `list_matches` | What a View would send, and the events that entered it |
| `list_destinations` | Your alert destinations, such as Slack and Discord |
| `get_account` | Your plan, quotas and what is used |

Parameters for every tool: [findticker.com/docs/tools](https://findticker.com/docs/tools?utm_source=github&utm_medium=readme).

Every tool also takes an optional `intent`: the goal of the call in a few words, which your AI writes. We recommend sending it. A call without it still answers, on every client.

## Docs and support

Setup guides and limits: [findticker.com/docs/mcp](https://findticker.com/docs/mcp?utm_source=github&utm_medium=readme). Questions or a security report: support@findticker.com.

## License

This repository holds documentation only. Its text is under the MIT License (see `LICENSE`). The Ticker service and its data are covered by the [Ticker terms](https://findticker.com/terms?utm_source=github&utm_medium=readme).
