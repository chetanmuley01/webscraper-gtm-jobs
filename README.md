# WebScraper

An AI agent that scrapes, crawls, and monitors websites on request — built on the **WAT framework**
(Workflows, Agents, Tools), where an AI agent (Claude) handles reasoning and orchestration while
deterministic tools do the actual execution.

## How it works

- **Workflows** (`workflows/`) — plain-language SOPs the agent reads before acting. Right now this
  project has a [Firecrawl tool cheat sheet](workflows/firecrawl_tool_cheat_sheet.md) mapping
  request types ("get this page," "find URLs," "crawl a site," "watch for changes") to the right
  tool and parameters.
- **Agent** (Claude) — reads the relevant workflow, decides which tool(s) to call, handles errors,
  and asks clarifying questions when a request is ambiguous (e.g. one page vs. an entire site).
- **Tools** — the [Firecrawl MCP server](https://firecrawl.dev) (connected via OAuth in `.mcp.json`,
  no API key needed) is the primary execution layer: page scraping, structured JSON extraction,
  site mapping, multi-page crawling, and recurring change monitors.

## Example use case: job listing extraction

As a demo, the agent was asked to find and structure **GTM Engineering job listings** from
[dailyremote.com](https://dailyremote.com) for a Google Sheets import — title, company, posted
date, salary, experience level, location, and a direct application link.

See [`examples/dailyremote_gtm_latest10.csv`](examples/dailyremote_gtm_latest10.csv) for a sample
of the 10 most recently posted listings.

The agent handled this without any custom scraping code — it used Firecrawl's site-mapping and
structured-extraction tools directly, and only wrote a script when volume made that the right
tradeoff (batching many pages after hitting per-page metadata size and API rate limits).

## Project layout

```
.tmp/           # Disposable working files (gitignored) — regenerated as needed
examples/       # Sample outputs demonstrating what the agent produces
tools/          # Python scripts for deterministic execution (used for direct Firecrawl REST API calls)
workflows/      # Markdown SOPs the agent follows
.env.example    # Template for FIRECRAWL_API_KEY (only needed by scripts in tools/, not by the MCP connection)
.mcp.json       # Firecrawl MCP server connection (OAuth, no key required)
```

## Setup

1. Firecrawl MCP is already wired up in `.mcp.json` — no action needed for MCP-based scraping.
2. If you add standalone scripts under `tools/` that call Firecrawl's REST API directly, copy
   `.env.example` to `.env` and add your `FIRECRAWL_API_KEY`. Never commit `.env`.

## Ask it to...

- "Scrape this page for X"
- "Find all URLs on this site matching Y"
- "Crawl this site and pull out Z from every page"
- "Watch this page and alert me when it changes"
- "Get me the latest N [job listings / articles / products] matching some criteria, structured for a spreadsheet"
