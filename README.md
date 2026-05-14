# Orion Ledger API

REST API for **accounts**, **balances**, **ledger transactions**, and **portfolio analytics**. Integrations are server-to-server over HTTPS with JSON request and response bodies.

---

## Environments

| Environment | API base URL |
|-------------|----------------|
| Sandbox | `https://api.sandbox.orion-ledger.example/v1` |
| Production | `https://api.orion-ledger.example/v1` |

Sandbox uses credentials prefixed with `ol_sandbox_`; production uses `ol_live_`. Keys and OAuth clients are **not** portable across environments.

---

## Versioning

The path prefix (`/v1`) is the API **major version**. Non-breaking changes (new optional fields, additional error `code` values, new endpoints) may ship without a version bump. Breaking changes are announced in advance and released under a new major path when required.

Deprecation windows and migration guides are published on the docs site before removal dates.

---

## Capabilities

| Area | What it covers |
|------|----------------|
| Accounts | List and retrieve accounts; metadata and lifecycle state |
| Balances | Posted and available balances per account |
| Transactions | Cursor-paginated history; idempotent `POST` for movements |
| Analytics | Read-only portfolio summary and allocation views |

---

## Getting started

1. Create an API key (and optional OAuth client) in the **Developer** area of the console. See [Authentication](docs/authentication.md).
2. Call **List accounts** with your key:

```bash
curl -sS "https://api.sandbox.orion-ledger.example/v1/accounts" \
  -H "Authorization: Bearer ol_sandbox_01HXYZ..." \
  -H "X-Orion-Request-Id: $(uuidgen)"
```

3. Continue with [Quickstart](docs/quickstart.md), then [Transactions and accounts API](docs/transactions-api.md) for full endpoint detail.

---

## Guides

| Guide | Topics |
|-------|--------|
| [Authentication](docs/authentication.md) | API keys, OAuth 2.0, scopes, signing |
| [Quickstart](docs/quickstart.md) | First calls, pagination, idempotency |
| [Transactions and accounts API](docs/transactions-api.md) | Resources, parameters, responses |
| [Errors](docs/errors.md) | Error model, HTTP status, remediation |
| [Rate limits](docs/rate-limits.md) | Quotas, headers, retries |

---

## Create a transfer (sandbox)

```bash
curl -sS -X POST "https://api.sandbox.orion-ledger.example/v1/transactions" \
  -H "Authorization: Bearer ol_sandbox_01HXYZ..." \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: 7f3c9b2a-4d1e-4f9a-9c2e-8b1a0d5e6f7c" \
  -H "X-Orion-Request-Id: $(uuidgen)" \
  -d '{
    "type": "transfer",
    "amount": {
      "value": "100.00",
      "currency": "USD"
    },
    "from_account_id": "acct_01HABC",
    "to_account_id": "acct_01HDEF",
    "reference": "invoice-4421"
  }'
```

**`201 Created`** response body:

```json
{
  "id": "txn_01HJ89ABCDEF",
  "object": "transaction",
  "status": "posted",
  "type": "transfer",
  "amount": {
    "value": "100.00",
    "currency": "USD"
  },
  "from_account_id": "acct_01HABC",
  "to_account_id": "acct_01HDEF",
  "reference": "invoice-4421",
  "created_at": "2026-05-14T18:22:11.003Z",
  "posted_at": "2026-05-14T18:22:11.047Z"
}
```

---

## Operations

- Treat **`X-Orion-Request-Id`** (or the `request_id` returned in errors) as your primary correlation handle with support.
- Send **`Idempotency-Key`** on every non-safe write; reuse the same key only when retrying the **same** payload after transport failure.
- Honor **`Retry-After`** and rate-limit headers—see [Rate limits](docs/rate-limits.md).

---

## Changelog

Release notes for the public API surface: [CHANGELOG.md](CHANGELOG.md).

---

## Repository

This repository is the **public-facing** API reference that mirrors the canonical documentation set. Internal-only material (runbooks, incident comms, unreleased features) is maintained outside this tree.
