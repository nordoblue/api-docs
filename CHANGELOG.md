# Changelog

All notable changes to the **Orion Ledger** `/v1` public API are listed here. Details that affect only the dashboards or private admin APIs are omitted.

## 1.2.0 — 2026-04-02

- Documented `as_of` semantics for `GET /v1/analytics/portfolio/summary` when valuations trail real-time by one session.
- Clarified idempotency replay windows: production holds keys for **24 hours**; sandbox may expire sooner during load tests.

## 1.1.0 — 2025-11-18

- Rate limiting: `X-Orion-RateLimit-Limit`, `X-Orion-RateLimit-Remaining`, and `X-Orion-RateLimit-Reset` returned on all API responses.
- Errors: validation failures may include a `details` array with per-field `issue` strings.

## 1.0.0 — 2025-06-10

- Stable `/v1` release: accounts, balances, transactions (`GET` / `POST`), and portfolio summary analytics.
- Bearer API keys (`ol_sandbox_*` / `ol_live_*`) and OAuth 2.0 authorization code flow for user-delegated access.
