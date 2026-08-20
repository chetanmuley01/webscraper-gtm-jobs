# Firecrawl Tool Cheat Sheet

Reference for picking the right Firecrawl MCP tool when a data-gathering request comes in.
Connected via `.mcp.json` (OAuth) — no API key needed for these calls. The `.env` key is
only for standalone Python scripts in `tools/` that hit the Firecrawl REST API directly.

## Quick decision table

| Request sounds like...                                   | Use                                  |
|------------------------------------------------------------|---------------------------------------|
| "Get me the content/data from this one page"              | `firecrawl_scrape`                    |
| "What URLs exist on this site?" (no content needed)        | `firecrawl_map`                       |
| "Pull content from every page on this site / this section" | `firecrawl_crawl`                     |
| "Find pages/sources about X" (don't have a URL yet)        | `firecrawl_search`                    |
| "Research X across multiple sources and summarize/structure it" | `firecrawl_agent` + `firecrawl_agent_status` |
| "Extract data from this PDF/Word/Excel file"                | `firecrawl_parse`                     |
| "Log in / click / fill a form / run JS on a live page"      | `firecrawl_interact`                  |
| "Check this page/search periodically and alert on changes"  | `firecrawl_monitor_create`            |
| "Find medical/clinical/arXiv papers on X"                    | `firecrawl_research_search_papers` (and related `research_*` tools) |
| "Find GitHub issues/PRs/docs about a coding problem"          | `firecrawl_search` with `categories: ["developer"]` |

## Core tools

### `firecrawl_scrape` — one known page
- **Use when:** the target URL is known and you need its content or specific fields.
- **Key params:** `url` (required), `formats` (markdown/html/links/screenshot/json/query/...),
  `jsonOptions.schema` for structured extraction, `onlyMainContent`, `maxAge` (cache control).
- **Gotchas:** results may be served from cache — set `maxAge: 0` to force a live fetch when
  freshness matters (e.g. prices, stock, live status).

### `firecrawl_map` — discover URLs on a site (no content)
- **Use when:** you need an inventory of pages/URLs before deciding what to scrape, or the
  exact page URL isn't known yet.
- **Key params:** `url` (required), `search` (narrow by term), `limit`, `sitemap`
  (`include`/`skip`/`only`), `includeSubdomains`.
- **Gotchas:** returns URLs only, not page bodies. Follow up with `firecrawl_scrape` (single
  page) or `firecrawl_crawl` (many pages).

### `firecrawl_crawl` — content across many pages on one site
- **Use when:** you need actual content (not just URLs) from a whole site or section.
- **Key params:** `url` (required), `includePaths`/`excludePaths`, `limit`,
  `maxDiscoveryDepth`, `scrapeOptions` (same shape as `scrape`'s params, applied per page).
- **Gotchas:** can be large/slow — set a conservative `limit` unless full-site coverage is
  actually needed. Synchronous in this MCP (starts, polls, returns final data), but
  `firecrawl_check_crawl_status` can re-check an existing crawl `id` if needed.

### `firecrawl_search` — find pages/sources (don't have URLs yet)
- **Use when:** the ask is "find me info/sources about X" rather than "get this page."
- **Key params:** `query` (required), `categories` (`github`, `research`, `pdf`, `developer`),
  `includeDomains`/`excludeDomains` (mutually exclusive), `sources` (web/images/news),
  operators like `site:`, `-term`, `intitle:`.
- **Gotchas:** `categories: ["developer"]` searches GitHub issues/PRs/READMEs/docs — good for
  coding questions. `categories: ["research"]` filters to research-affiliated *websites*; for
  actual paper full-text/abstracts use the `firecrawl_research_*` tools instead (different index:
  PubMed, bioRxiv, medRxiv, arXiv). `scrapeOptions` here uses a fixed cache window — use
  `firecrawl_scrape` separately if a live fetch is required.

### `firecrawl_agent` + `firecrawl_agent_status` — multi-source research (async)
- **Use when:** the task needs synthesis across multiple sources into a structured result,
  and can wait (often several minutes).
- **Flow:** call `firecrawl_agent` with a `prompt` (+ optional `urls` seed list, `schema`) →
  it returns a job `id` only → poll `firecrawl_agent_status` with that `id` every 15–30s until
  `completed`/`failed`.
- **Gotchas:** if the job won't finish in time, fall back to `firecrawl_search` +
  `firecrawl_scrape` for a synchronous approximation.

## Other tools

### `firecrawl_parse` — local documents (PDF, Word, RTF, ODF, spreadsheets)
- **Use when:** the source is a file, not a web URL (web URLs go to `firecrawl_scrape`, which
  also handles PDFs via `parsers: ["pdf"]`).
- **Key params:** `filePath` (local), `formats`, `jsonOptions.schema`, `pdfOptions.maxPages`.

### `firecrawl_interact` / `firecrawl_interact_stop` — live browser sessions
- **Use when:** the page needs a login, clicks, form fills, or JS execution before/instead of
  a plain scrape (dynamic sites, gated content).
- **Gotchas:** acts on the *live* site — actions like form submission are real and can have
  external side effects. Close the session with `firecrawl_interact_stop` when done.

### `firecrawl_monitor_*` — recurring checks
- **Use when:** the ask is ongoing ("watch this page/search and tell me when it changes"),
  not a one-off pull.
- **Key tools:** `monitor_create` (page/pages or search `queries` + a `goal`), `monitor_list`,
  `monitor_get`, `monitor_run` (trigger a check now), `monitor_checks`/`monitor_check`
  (history/detail), `monitor_update`, `monitor_delete`.

### `firecrawl_research_*` — biomedical/arXiv literature
- **Use when:** the request is specifically clinical, life-science, or arXiv research (not
  general web search). Includes `research_search_papers`, `research_read_paper`,
  `research_inspect_paper`, `research_related_papers`, `research_search_github`.

## General notes
- Prefer the narrowest tool for the job: `scrape` for one page beats `crawl` for one page.
- For anything recurring/scheduled, use `monitor_create` rather than re-running `scrape` by hand.
- If a request is ambiguous between "one page" and "whole site," ask before running `crawl` —
  it can be slow and pull far more than intended.
