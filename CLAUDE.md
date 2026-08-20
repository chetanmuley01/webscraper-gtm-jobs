# WebScraper Project

This project exists to pull data from websites — extracting content, taking screenshots,
crawling entire sites, mapping site structure, structured JSON extraction, and monitoring
pages for changes. Follow the WAT framework from the parent CLAUDE.md (Workflows → Agents →
Tools); this file adds project-specific context on top of that.

## How to gather data here

- The **Firecrawl MCP server** is connected (`.mcp.json`, OAuth — no API key needed for MCP
  calls) and is the primary way to interact with websites. Don't write custom scraping code
  (requests/BeautifulSoup/Selenium/etc.) when a Firecrawl tool already covers the job.
- Before calling any Firecrawl tool, check
  [workflows/firecrawl_tool_cheat_sheet.md](workflows/firecrawl_tool_cheat_sheet.md) — it maps
  request types ("get this page," "find URLs," "crawl a site," "watch for changes," etc.) to
  the right tool and its key parameters. Read it, don't guess which tool to use.
- The `.env` `FIRECRAWL_API_KEY` is separate from the MCP connection — it's only for
  standalone Python scripts in `tools/` that call the Firecrawl REST API directly outside MCP.

## Project-specific conventions

- Scraped/crawled output is a deliverable unless the user says otherwise — ask where it should
  land (Google Sheet, file, etc.) rather than assuming `.tmp/` is the final home.
- For anything recurring ("watch this page," "alert me when X changes"), use
  `firecrawl_monitor_create` rather than re-scraping manually or building a cron-based tool.
- If a request is ambiguous between scraping one page vs. an entire site, ask before running
  `firecrawl_crawl` — it can pull far more than intended and take a while.
