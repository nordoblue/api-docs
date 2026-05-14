# Quickstart

The steps below use the **sandbox** base URL. Swap the host and key prefix for production when you are ready to go live.

**Sandbox base URL**

```text
https://api.sandbox.orion-ledger.example/v1
```

| Requirement | Notes |
|-------------|--------|
| API key | `ol_sandbox_…` for these examples |
| Transport | HTTPS only |
| Format | JSON bodies and responses |

---

## List accounts

```bash
curl -sS -G "https://api.sandbox.orion-ledger.example/v1/accounts" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "X-Orion-Request-Id: $(uuidgen)"
```

**`200 OK`**

```json
{
  "object": "list",
  "data": [
    {
      "id": "acct_01HABC",
      "object": "account",
      "status": "active",
      "type": "cash",
      "currency": "USD",
      "label": "Operating",
      "created_at": "2026-04-01T12:00:00.000Z"
    }
  ],
  "has_more": false,
  "next_cursor": null
}
```

---

## Read a balance

```bash
ACCOUNT_ID="acct_01HABC"

curl -sS "https://api.sandbox.orion-ledger.example/v1/accounts/${ACCOUNT_ID}/balance" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "X-Orion-Request-Id: $(uuidgen)"
```

**`200 OK`**

```json
{
  "object": "balance",
  "account_id": "acct_01HABC",
  "currency": "USD",
  "posted": {
    "value": "15432.77",
    "as_of": "2026-05-14T18:00:00.000Z"
  },
  "available": {
    "value": "15200.00",
    "as_of": "2026-05-14T18:00:00.000Z"
  }
}
```

---

## Create a transaction

`POST /transactions` requires **`Idempotency-Key`**. Reuse it only when retrying the identical payload after a network failure.

```bash
curl -sS -X POST "https://api.sandbox.orion-ledger.example/v1/transactions" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: $(uuidgen)" \
  -H "X-Orion-Request-Id: $(uuidgen)" \
  -d '{
    "type": "transfer",
    "amount": { "value": "250.00", "currency": "USD" },
    "from_account_id": "acct_01HABC",
    "to_account_id": "acct_01HDEF",
    "reference": "payroll-batch-14"
  }'
```

**`201 Created`**

```json
{
  "id": "txn_01HJ89ABCDEF",
  "object": "transaction",
  "status": "posted",
  "type": "transfer",
  "amount": { "value": "250.00", "currency": "USD" },
  "from_account_id": "acct_01HABC",
  "to_account_id": "acct_01HDEF",
  "reference": "payroll-batch-14",
  "created_at": "2026-05-14T19:01:02.010Z",
  "posted_at": "2026-05-14T19:01:02.055Z"
}
```

---

## Pagination

Lists are **cursor-based**.

| Parameter | Role |
|-----------|------|
| `limit` | Page size; default **25**, max **100** |
| `starting_after` | Opaque cursor from `next_cursor` |

```bash
curl -sS -G "https://api.sandbox.orion-ledger.example/v1/transactions" \
  --data-urlencode "limit=50" \
  --data-urlencode "starting_after=txn_01HPREVIOUS" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "X-Orion-Request-Id: $(uuidgen)"
```

Typical envelope:

```json
{
  "object": "list",
  "data": [],
  "has_more": true,
  "next_cursor": "txn_01HJ89ABCDEF"
}
```

Stop when `has_more` is `false`. Offset-based paging is not supported.

---

## Idempotency

| Topic | Behavior |
|-------|-----------|
| Scope | One ledger outcome per `(resource, Idempotency-Key)` |
| Retention | **24 hours** in production; sandbox may be shorter under test load |
| Replay | Same **status** and **body** as the first accepted request |

`409` with `idempotency_key_mismatch` means the key was reused with a different body—issue a new key.

---

## Optional shell exports

```bash
export ORION_API_KEY="ol_sandbox_01HXYZ..."
export ORION_BASE_URL="https://api.sandbox.orion-ledger.example/v1"
```

---

## See also

- [Authentication](authentication.md)
- [Transactions and accounts API](transactions-api.md)
- [Errors](errors.md)
- [Rate limits](rate-limits.md)
