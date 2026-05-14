# Authentication

Machine clients use **API keys**. When your product acts for an end user, use **OAuth 2.0** (authorization code) for refreshable, revocable access. All traffic must use TLS 1.2+.

---

## API keys

Keys are scoped to **sandbox** or **production** and carry the environment in their prefix.

| Prefix | Environment |
|--------|---------------|
| `ol_sandbox_` | Sandbox |
| `ol_live_` | Production |

### Bearer header

```http
Authorization: Bearer ol_sandbox_01HXYZ...
```

### Request

```bash
curl -sS "https://api.sandbox.orion-ledger.example/v1/accounts" \
  -H "Authorization: Bearer $ORION_API_KEY" \
  -H "X-Orion-Request-Id: $(uuidgen)"
```

Store secrets in a vault or secret manager; rotate on leaving teams or suspected compromise. Request only the [scopes](#scopes) you need.

---

## OAuth 2.0

Use the authorization code flow when a user authorizes your application. Token endpoints match the environment of the client (sandbox vs production hosts).

| Step | HTTP |
|------|------|
| Authorize | `GET /oauth/authorize` |
| Token | `POST /oauth/token` |
| Revoke | `POST /oauth/revoke` |

### Token exchange

```bash
curl -sS -X POST "https://api.sandbox.orion-ledger.example/oauth/token" \
  -H "Content-Type: application/x-www-form-urlencoded" \
  -d "grant_type=authorization_code" \
  -d "code=$AUTH_CODE" \
  -d "redirect_uri=https://your-app.example/oauth/callback" \
  -d "client_id=$CLIENT_ID" \
  -d "client_secret=$CLIENT_SECRET"
```

### Token response

```json
{
  "token_type": "Bearer",
  "access_token": "oly_sandbox_01HACCESS...",
  "expires_in": 3600,
  "refresh_token": "olr_sandbox_01HREFRESH...",
  "scope": "accounts:read transactions:read transactions:write"
}
```

Use `Authorization: Bearer` on API calls the same way as with API keys.

---

## Scopes

| Scope | Grants |
|-------|--------|
| `accounts:read` | `GET /accounts`, balance reads |
| `accounts:write` | Account metadata updates where enabled |
| `transactions:read` | Transaction reads |
| `transactions:write` | `POST /transactions` and related writes |
| `analytics:read` | Portfolio analytics endpoints |

Insufficient scope returns `403` with a structured error—see [Errors](errors.md).

---

## Request headers

| Header | Usage |
|--------|--------|
| `X-Orion-Request-Id` | UUID per request; include on mutating calls for tracing |
| `Idempotency-Key` | **Required** on `POST /transactions` and other non-idempotent writes |

```http
POST /v1/transactions HTTP/1.1
Host: api.sandbox.orion-ledger.example
Authorization: Bearer ol_sandbox_01HXYZ...
Content-Type: application/json
Idempotency-Key: 7f3c9b2a-4d1e-4f9a-9c2e-8b1a0d5e6f7c
X-Orion-Request-Id: 9c4e2b10-8f3a-4c7d-9e1a-0b2c3d4e5f60
```

---

## Request signing (enterprise)

Tenants that negotiated **HMAC-SHA256** signing send a canonical string over method, path, timestamp, and body digest. Include `X-Orion-Timestamp` (Unix seconds) and `X-Orion-Signature` (hex). Reject requests outside a **5-minute** skew. Your integration contact provides the exact canonical format and `signing_secret` distribution.

---

## Authentication issues

| Outcome | Likely cause | Action |
|---------|--------------|--------|
| `401` `invalid_api_key` | Wrong environment or revoked key | Match prefix to host; roll a new key |
| `401` `token_expired` | OAuth access token TTL | Refresh or re-authorize |
| `403` `insufficient_scope` | Credential too narrow | Re-issue with required scopes |
| Intermittent `401` with signing | Clock drift | Sync NTP; check `X-Orion-Timestamp` |

---

## See also

- [Quickstart](quickstart.md)
- [Errors](errors.md)
- [Rate limits](rate-limits.md)
