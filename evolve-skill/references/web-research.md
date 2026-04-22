# Deep Web Research with a Scraping Tool

Guidance for escalating from `WebFetch`/`WebSearch` to a dedicated scraping skill during skill evolution. Load this reference when the user explicitly asks to **scrape**, **deeply navigate**, or **comprehensively fetch** documentation, or when simple WebFetch returns insufficient content (JS-rendered SPAs, paginated docs, authenticated content, multi-page crawls).

## When to use a scraping tool

When the user explicitly asks to **scrape**, **deeply navigate**, or **comprehensively fetch** documentation for an evolution, escalate from simple WebFetch/WebSearch to a dedicated scraping skill (e.g., a `scrapper` skill if available in the project). These typically offer a tiered engine (HTTP+cheerio → AI browser → Chrome DevTools) capable of navigating JS-rendered SPAs, paginated docs, authenticated content, and complex multi-page crawls.

### Decision table: scraping tool vs WebFetch

| Situation | Tool |
|-----------|------|
| Fetch a single known URL | `WebFetch` (built-in, fast) |
| Search for a doc page | `WebSearch` (built-in, fast) |
| User says "scrape the docs", "deeply navigate", "comprehensive fetch" | **Scraping skill** |
| Official docs are a JS-rendered SPA (React/Vue/Angular) | **Scraping skill** (AI-browser tier) |
| Docs require clicking through tabs, dropdowns, sidebars, pagination | **Scraping skill** (AI-browser tier, act + extract) |
| Need to crawl an entire docs section (e.g., all API reference pages) | **Scraping skill** (AI-browser tier with agent mode) |
| Docs are behind authentication or anti-bot protection | **Scraping skill** (AI-browser tier with auth patterns) |
| Simple static HTML docs | `WebFetch` is sufficient — don't over-engineer |

## How to use a scraping tool during evolution

1. **Identify the doc URLs** from Step 1c's scan (url-index.md, inline URLs, Official References)
2. **Start at Tier 1** (HTTP/WebFetch) — many doc sites are static HTML or SSR
3. **Escalate to the AI-browser tier** only if Tier 1 fails or the content is JS-rendered/paginated
4. **Extract structured data** using a schema (e.g., Zod) — API signatures, parameter tables, code examples, deprecation notices
5. **Navigate deeply** — follow sidebar links, expand collapsible sections, paginate through results. An agent-mode navigator can autonomously traverse a docs site and extract across multiple pages
6. **Synthesize** — don't dump raw scraped content into the skill. Extract the relevant patterns, API changes, and new capabilities, then adapt to the skill's voice and structure

## Scraping-tool integration checklist

- [ ] User explicitly requested scraping or deep web navigation
- [ ] Simple WebFetch/WebSearch was insufficient (404, JS-rendered, paginated, or too shallow)
- [ ] Identified specific doc URLs or sections to scrape
- [ ] Used Tier 1 first, escalated only when needed
- [ ] Extracted structured information, not raw HTML
- [ ] Attributed scraped sources in CHANGELOG entry
- [ ] Updated any stale URLs discovered during scraping

## Example: Evolving a reference skill with deep scraping

```
User: "Evolve the <reference-skill> — scrape their latest docs to catch any new APIs"

1. Read the skill's SKILL.md → find the Official References URL table (with the docs domain)
2. Tier 1: WebFetch a core docs URL → check for new APIs
3. AI-browser tier (if SPA): structured extract() on each docs page with a schema for API signatures
4. Compare extracted APIs against what the skill currently documents
5. Add new APIs/patterns to the skill, update stale examples
6. Log with source attribution in CHANGELOG
```
