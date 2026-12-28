# agent-readiness-ci-check

Free GitHub Action that audits any public HTTPS URL for **AI-search crawlability (GEO)** — scoring `/robots.txt` (`GPTBot`, `OAI-SearchBot`, `ClaudeBot`, `PerplexityBot`, `Google-Extended`), `/llms.txt`, `/sitemap.xml`, and `Schema.org` JSON-LD on a 0–100 scale.

```yaml
- uses: PerysDev/agent-readiness-ci-check@v1
  with:
    url: https://example.com/
    min_score: "60"
```

The CI step fails whenever the site's Agent-Readiness score drops below `min_score`.

## Bulk Domain Audits, CSV/Excel Reports & Scheduled Monitoring
- **Audit 10–1,000 URLs in 1 click (Apify Store Pay-Per-Event):** [GEO & AI Agent-Readiness Auditor (`perys_dev/site-geo-seo-metadata-extractor`)](https://apify.com/perys_dev/site-geo-seo-metadata-extractor) — `$5 / 1,000` URLs with `onlyChanges: true` regression diffs (`$0` when unchanged).
- **Browser Checker & `/llms.txt` Generator:** https://eurodoc-camt053-api.perysdev.workers.dev/readiness
- **Streamable HTTP MCP Server (46 live tools):** `https://eurodoc-camt053-api.perysdev.workers.dev/mcp`
- **Continuous Watchlists & Slack/Discord Webhooks:** https://eurodoc-camt053-api.perysdev.workers.dev/watchlists
- **Full PerysLabs Actor Catalog:** https://eurodoc-camt053-api.perysdev.workers.dev/actors

OFAC-blocked jurisdictions receive HTTP 403. RapidAPI is excluded.
