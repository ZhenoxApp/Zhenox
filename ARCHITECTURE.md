# Zhenox Architecture

## 1. Overview

Zhenox is an AI character chat marketplace on BNB Chain, combining creator-owned AI personas, a dual-LLM routing layer, and a non-custodial Web3 identity model. Users discover characters, chat in real time, and pay with `$ZHNX` — all without surrendering private keys or personal data beyond what a wallet signature reveals.

Architecturally, Zhenox is a Next.js 16 monolith that fans out to three classes of service: **Supabase** for persistent state, **LLM providers** (Google Vertex AI + DeepSeek) for generation, and **BSC** for on-chain identity and payments. A thin safety layer — the LLM router — sits between the user and every generation call, enforcing a strict wall between SFW and NSFW traffic. The whole app is deployed via Coolify to a Hostinger VPS at `zhenox.com`.

---

## 2. Frontend

- **Framework:** Next.js 16 (App Router) with Turbopack as the default bundler for dev and prod builds.
- **Rendering strategy:** Server components by default. Client components are treated as **islands** — isolated to the minimum surface needed, primarily for wagmi / RainbowKit hooks and interactive chat UI.
- **Styling:** Tailwind CSS 4 (`@theme` inline config). Brand palette centers on pink (`#FF2E7E`) and deep near-black (`#0A0A0F`).
- **TypeScript:** Strict mode everywhere, `noUncheckedIndexedAccess` on, `exactOptionalPropertyTypes` on.
- **Key client islands:**
  - `<Web3Provider>` — wagmi config, dynamically imported with `ssr: false`
  - `<ChatStream>` — SSE consumer with optimistic UI
  - `<WalletButton>` — RainbowKit connect modal trigger

Static assets (character portraits, hero art) live under `/public/chars/` and are served directly by the Next.js static handler.

---

## 3. i18n Architecture

Zhenox supports **English (`/en`)** and **Simplified Chinese (`/zh`)** at launch.

- Uses Next.js 16's native **dictionaries pattern** — no `next-intl`, no `next-i18next`.
- Dictionaries live at `app/[lang]/dictionaries/{en,zh}.json` and are loaded per-request in the root layout.
- Locale detection happens in `proxy.ts` (Next 16's middleware successor):
  1. Check URL prefix (`/en`, `/zh`)
  2. Fall back to `Accept-Language` header
  3. Default to `en`
- A `<LocaleSwitch>` client island writes a cookie that `proxy.ts` reads on subsequent requests.
- Server components receive `lang` as a route param and pass dictionaries down as plain props — no context provider needed.

---

## 4. Backend

- **Database:** Self-hosted Supabase at `api.tudi.click` (Postgres 15 + GoTrue + PostgREST + Realtime).
- **Access pattern:** All `/api/*` routes use the **service role key** and enforce authorization in app code. Direct client reads (where enabled) use the anon key with RLS policies.
- **Auth:** Wallet-based. User signs a SIWE-style nonce, server verifies via `viem.verifyMessage`, then issues a JWT signed by `jose` (HS256, 24h expiry). JWT includes wallet address and age-verified flag.
- **File storage:** Supabase Storage buckets for user-uploaded character art; public CDN-backed URLs.

---

## 5. LLM Router

The router is the safety heart of Zhenox. Every message flows through `preBlockCheck()` first — no exceptions, no fast paths.

```
                 ┌─────────────────────────────┐
  user message ─▶│      preBlockCheck()        │
                 │  (CSAM + illegal filter)    │
                 └──────┬──────────────────────┘
                        │
          ┌─────────────┴─────────────┐
          │ match?                     │
          │ YES ─▶ REFUSE + log + ban  │
          │ NO  ─▶ continue            │
          └─────────────┬─────────────┘
                        │
             ┌──────────▼──────────┐
             │ character.nsfw?     │
             └──┬───────────────┬──┘
                │ YES           │ NO
                ▼               ▼
       ┌────────────────┐   ┌────────────────────────┐
       │ DeepSeek       │   │ Gemini Flash classify  │
       │ (Zhenox Eros)  │   │  (cheap, fast)         │
       └────────────────┘   └──────────┬─────────────┘
                                       │
                         ┌─────────────┼──────────────┐
                         │             │              │
                       SAFE          NSFW          BLOCKED
                         │             │              │
                         ▼             ▼              ▼
                ┌────────────────┐  ┌──────┐  ┌────────────────┐
                │ Vertex Gemini  │  │ REFUSE│  │  REFUSE        │
                │ (Zhenox Core)  │  │ (no  │  │ (Zhenox        │
                │                │  │ silent│  │  Guardian)     │
                │                │  │ esc.) │  │                │
                └────────────────┘  └──────┘  └────────────────┘
```

**Key invariants:**

- A SAFE classification **never** escalates to DeepSeek silently. The user sees a refusal instead.
- A NSFW character **never** routes through Vertex AI. The router has no code path that could.
- BLOCKED returns a polite refusal from **Zhenox Guardian**, a static persona — no LLM call happens.

---

## 6. Image Pipeline

Image generation follows the same SFW/NSFW wall as chat.

- **SFW images:** Vertex AI **Imagen 4**. Output is saved to `/public/chars/{slug}.webp` via a build-time script. Runtime generation is disabled in production for cost predictability.
- **NSFW images:** Replicate **Animagine 3.1**. Produced by a **separate operator script** — never invoked from user-facing request paths — and uploaded to `/public/chars/` after manual review.

Both pipelines write to the same bucket but via different credentials. The Vertex key is scoped to SFW project IDs; the Replicate key is separate and rotated independently.

---

## 7. Web3 Layer

- **Stack:** wagmi `2.19` + viem `2.47` + RainbowKit `2.2`.
- **Chains:** BSC mainnet (56) and BSC testnet (97). Chain selector exposed in dev only.
- **Provider boot:** `<Web3Provider>` is a client island loaded via `next/dynamic` with `ssr: false` — wagmi's browser-only APIs require this.
- **Custom hooks:**
  - `useTokenBalance(address)` — wraps `useReadContract` against the `$ZHNX` BEP-20, polls every 12 seconds, debounced on focus change
  - `useSignInWithWallet()` — nonce fetch → `signMessage` → JWT issue
  - `useRequireAge()` — gates NSFW routes on age attestation

All contract addresses and ABIs live in `src/contracts/` as typed constants, codegenned from Foundry artifacts.

---

## 8. Chat Streaming

- **Transport:** Server-Sent Events (SSE) over `POST /api/chat/stream` (chunked response body).
- **Event shape:**
  - `meta` — conversation ID, model name, safety route taken
  - `delta` — incremental token chunks
  - `done` — final usage counts + persistence receipt
- **Persistence:** Messages are inserted into `xeleb_messages` on `done`. Persistence is **best-effort** — if Supabase is unreachable, the UI still sees the full reply, and the message is queued for retry. Users never see a streaming failure because the database was slow.
- **Backpressure:** If the consumer disconnects, we cancel the upstream LLM call via `AbortController` to stop billing.

---

## 9. Data Model

All tables use the `xeleb_` prefix — see footnote on legacy naming.

| Table                  | Purpose                                                                    |
| ---------------------- | -------------------------------------------------------------------------- |
| `xeleb_users`          | Wallet address (PK), age-verified flag, locale, created_at                 |
| `xeleb_conversations`  | User ↔ character conversation sessions, model route taken, token counters  |
| `xeleb_messages`       | Message log: role, content, tokens, safety classification                  |
| `xeleb_characters`     | Character metadata: slug, name, nsfw flag, owner wallet, system prompt     |
| `xeleb_rate_limits`    | Sliding-window counters (phase 2 will move this to Redis)                  |
| `xeleb_access_logs`    | Audit log: blocked prompts, CSAM hits, ban events                          |

> **Legacy schema naming:** The `xeleb_` prefix is a historical artifact from an earlier fork. The product, brand, and all user-facing UI use **Zhenox** exclusively. A future migration may rename the schema; until then, do not rename tables piecemeal — it will break migrations.

---

## 10. Deployment

- **Platform:** Coolify on a Hostinger VPS.
- **Domain:** `zhenox.com` (Cloudflare proxied, TLS terminated at Coolify's Traefik).
- **CI:** GitHub Actions → build image → push to Coolify registry → Coolify auto-deploys on tag.
- **Env management:** Secrets injected at container start via Coolify's encrypted env vars. No `.env` file is baked into the image.
- **Observability:** Coolify container logs + a lightweight `/api/health` endpoint checking Supabase and Vertex reachability.

---

## 11. Known Limitations

- **Rate limiting is per-worker.** Multi-worker deployments (currently 2 workers) allow roughly 2× the nominal rate. Phase 2 migration to Redis is on the roadmap and will also give us distributed CSAM hash sets.
- **DeepSeek key requires credit.** If the DeepSeek balance hits zero, NSFW chat returns a graceful "service temporarily unavailable" message rather than silently falling back — we never escalate to Vertex.
- **Supabase migrations are manual.** Self-hosted Supabase doesn't run `supabase db push` cleanly against our Coolify-managed instance, so schema changes are applied via the SQL editor. A proper migration runner is planned.
- **Image pipeline has no live NSFW generation.** All NSFW art is pre-produced offline. Users cannot request custom NSFW images in v1.
- **No mobile app.** The web app is mobile-responsive, but a native or PWA wrapper is phase 2.

---

_Architecture reviews are welcome via PR against this document. For security-sensitive concerns, see [`SECURITY.md`](./SECURITY.md)._
