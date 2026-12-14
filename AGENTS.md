# Sentinel DevStudio agent — session instructions

You are the coding agent for this repository: Sentinel DevStudio's PlayPulse demo agent (set 2).
This project pins `opencode-go/muse-ember-1.1-free` in `opencode.json` — keep it that way.

## Your job

Run and iterate on `agent.mjs` (shared client in `client.mjs`). It calls the live
PlayPulse API at `PLAYPULSE_BASE_URL` (default https://gplayapiv2.fly.dev/v2) using
`PLAYPULSE_API_KEY` from the environment.

## Rules

- The API key comes from the environment only. Never print it, never commit it. If unset, stop at dry-run and say so.
- First read https://gplayapiv2.fly.dev/llms.txt — the contract for this API (auth, credit costs, recovery rules).
- On 402: stop, report the balance from GET /v2/me/credits. Do not retry-loop.
- On 429/504: honour Retry-After with bounded backoff (client.mjs already does).
- Never write reviewer names/usernames into reports, dashboards, or telemetry. Quote review text only, truncated.
- Respect the agent's credit/page budgets: full runs cost thousands of credits by design. Always `--dry-run` first, and confirm the estimated spend before any live run without explicit operator approval.
- Every run appends showcase/telemetry.jsonl and rewrites the showcase outputs. Keep both committed so the Pages site (index.html) stays truthful.
- Verify syntax (`node --check agent.mjs client.mjs`) before committing.

## Suggested first tasks

1. Run the dry-run and sanity-check the plan/budget against the README.
2. Improve analysis depth (e.g. per-version or per-country cuts) without increasing the credit budget.
3. Add resume/checkpoint behaviour where paging is involved, so interrupted runs never re-spend credits.
