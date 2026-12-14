# Sentinel DevStudio — Release Watch

A sample customer agent built on [PlayPulse](https://github.com/srikanthlogic/PlayPulse) (the Google Play sentiment API), demo set 2. Demo customer org: `sentinel-devstudio` — this repository is that customer's agent codebase, with its own OpenCode session (see `opencode.json` / `AGENTS.md`) and a live showcase at <https://srikanthlogic.github.io/sentinel-devstudio-agent/> (the agent-generated dashboard, also in `showcase/`).

## What it does

Release-watch over an 8-app portfolio: exhaustively pages newest 1- and 2-star reviews (token-chained, checkpointed/resumable), breaks complaints down by app version, and samples developer-reply coverage. Budget is page-based (1 credit/page, default cap 2,400 pages).

Calls per full run: per app × score: paged GET /v2/apps/{id}/reviews?score=1|2&num=100 until the token chain ends or the page budget hits; GET /v2/me/credits at both ends.

The API returns review text, scores and listing metadata; analysis and scoring happen in this repo's code. Reviewer names are never written to outputs.

## Run it

No dependencies — Node >= 22 built-ins only.

```bash
export PLAYPULSE_API_KEY=gpa_<prefix>_<secret>   # never commit this
node agent.mjs --dry-run   # prints the plan + credit estimate, no API calls
node agent.mjs             # live run -> showcase/ (report, dashboard, dataset) + telemetry.jsonl appended
```

Behaviour contract (PlayPulse agent guide: https://gplayapiv2.fly.dev/llms.txt): check `GET /v2/me/credits` first; on 402 stop and report (never retry-loop); on 429/504 honour `Retry-After` with backoff. Long runs are budget-guarded and checkpointed where paging is involved — re-running resumes instead of re-spending.

## Outputs

- `showcase/` — the agent's live report(s), dashboard HTML, dataset (CSV where applicable), and `telemetry.jsonl` (per-call: path, status, latency, credits from `X-Credits-Charged`, attempts; no keys or reviewer identity)
- `index.html` — the GitHub Pages showcase (the agent-generated dashboard)

## License

MIT (this customer agent code). The PlayPulse API service it calls is AGPL-3.0-only; see its repository for terms.
