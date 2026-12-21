# agent-readiness-ci-check

Free GitHub Action that scores a public HTTPS URL with the EuroDoc Agent-Readiness Worker.

```yaml
- uses: PerysDev/agent-readiness-ci-check@v1
  with:
    url: https://example.com/
    min_score: "60"
```

The job fails when the Worker score is below `min_score`. Real-time regression Watchlists are on https://eurodoc-camt053-api.perysdev.workers.dev/watchlists. Stripe stays on TEST checkout at https://eurodoc-camt053-api.perysdev.workers.dev/sales.

OFAC-blocked jurisdictions receive HTTP 403. RapidAPI is excluded.
