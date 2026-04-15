# Zhenox API Reference

This document describes the public HTTP surface for the Zhenox AI companion platform. The API is intentionally small during the MVP phase — one streaming chat endpoint does the heavy lifting, and additional endpoints are reserved for creator tooling, wallet attestation, and on-chain tipping.

## Base URL

```
https://zhenox.com/api
```

All endpoints are HTTPS only. CORS is open for the official frontend domains; third-party integrations should contact the team before building against the API directly.

## Authentication

The MVP currently ships **without authentication**. Requests are rate-limited per IP, with an optional `wallet` field providing a generous per-address bucket.

Phase 2 will introduce wallet-signed message authentication:

1. Client requests a nonce via `GET /api/wallet/nonce`.
2. User signs the nonce with their BNB Chain wallet (EIP-191 personal_sign).
3. Client posts the signature to `POST /api/wallet/verify` and receives a short-lived bearer token.
4. Subsequent `/api/chat` calls include `Authorization: Bearer <token>` and unlock holder-tier rate limits and token-gated characters.

Until Phase 2 ships, the `wallet` body parameter is trusted-on-faith and only used for rate-limit bucketing — it does **not** unlock gated content.

## POST /api/chat

Streams an AI companion response as Server-Sent Events.

### Request

```
POST /api/chat
Content-Type: application/json
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `slug` | string | yes | Character slug, e.g. `lyra-nova` |
| `message` | string | yes | User message, 1–2000 chars |
| `language` | `"en" \| "zh"` | no | Forces response language. Defaults to auto-detect |
| `history` | array | no | Prior turns as `[{role: "user"\|"assistant", content: string}]`, max 20 |
| `ageVerified` | boolean | no | Must be `true` to unlock 18+ characters |
| `wallet` | string | no | Checksum BNB address for rate-limit bucket + holder tier |

### Response

The response is a stream of `text/event-stream` events. Each event has a `kind` discriminator.

```ts
type Event =
  | { kind: "context"; conversationId: string }
  | { kind: "meta"; model: "gemini" | "deepseek" | "blocked"; classification: "SAFE" | "NSFW" | "BLOCKED" }
  | { kind: "delta"; text: string }
  | { kind: "done" }
  | { kind: "error"; message: string };
```

**Event order:** `context` → `meta` → many `delta` → `done`. An `error` event may replace any trailing events and always closes the stream.

**Client display mapping.** The `meta.model` field reflects internal routing. The Zhenox client maps it to the user-facing brand label before rendering:

| `meta.model` | UI label |
|--------------|----------|
| `gemini` | Zhenox Core |
| `deepseek` | Zhenox Eros |
| `blocked` | Zhenox Guardian |

Backend provider names are an implementation detail and must not be surfaced verbatim in third-party UIs.

### Example

```bash
curl -N -X POST https://zhenox.com/api/chat \
  -H "Content-Type: application/json" \
  -d '{
    "slug": "lyra-nova",
    "message": "Tell me about the new moon",
    "language": "en",
    "ageVerified": false
  }'
```

Sample stream:

```
data: {"kind":"context","conversationId":"c_8f2a..."}

data: {"kind":"meta","model":"gemini","classification":"SAFE"}

data: {"kind":"delta","text":"The new moon"}

data: {"kind":"delta","text":" is a threshold..."}

data: {"kind":"done"}
```

## Rate Limits

Limits are evaluated per bucket on a rolling one-minute window. Exceeded limits return HTTP `429` with a `Retry-After` header.

| Bucket | Limit |
|--------|-------|
| Anonymous (IP only) | 20 req / min |
| Wallet-attached (any balance) | 60 req / min |
| $ZHNX holder (≥ 10K tier) | Unlimited (fair-use throttling may apply) |

## Error Codes

| HTTP | Meaning |
|------|---------|
| `400` | Bad request — malformed JSON, missing `slug`/`message`, message too long |
| `404` | Character not found — the `slug` does not match a live character |
| `429` | Rate limited — retry after the window in `Retry-After` |
| `500` | Internal error — upstream LLM outage or unexpected server fault |

Errors also surface mid-stream as `{kind:"error", message}` when the stream has already begun. Clients should handle both out-of-stream HTTP errors and in-stream error events.

## Future Endpoints

These are reserved in the URL namespace and will ship in subsequent releases:

- `POST /api/characters/create` — creator-side character authoring with prompt, portrait upload, and token-gate config.
- `POST /api/wallet/verify` — signed-message authentication and bearer issuance.
- `POST /api/tips` — on-chain $ZHNX tipping flow for characters and creators, with server-side indexing.

Schemas for these endpoints will be published here when each ships; expect them to follow the same SSE conventions where streaming makes sense.
