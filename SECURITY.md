# Security Policy

Security is a first-class concern at Zhenox. This document outlines what we support, how to report vulnerabilities, our safety architecture, and the policies that keep users, creators, and infrastructure safe.

---

## 1. Supported Versions

Only the latest minor release line receives security patches. Older versions are end-of-life and should not be deployed to production.

| Version | Supported          | Notes                                      |
| ------- | ------------------ | ------------------------------------------ |
| 1.x     | Yes                | Current stable — all CVEs patched          |
| 0.9.x   | Critical fixes only| Pre-mainnet beta — migrate ASAP            |
| < 0.9   | No                 | Unsupported, do not use                    |

---

## 2. Reporting a Vulnerability

Please report security issues privately. **Do not open a public GitHub issue for suspected vulnerabilities.**

- **Email:** `security@zhenox.com`
- **PGP:** Available on request before sending sensitive details
- **Response SLA:** Acknowledgement within 48 hours, triage within 5 business days

We practice **coordinated responsible disclosure**:

1. Report the issue privately with reproduction steps.
2. We confirm, investigate, and agree on a disclosure timeline (typically 30–90 days depending on severity).
3. We ship a patched release and credit the reporter in the changelog (optional, with consent).
4. Public disclosure happens jointly after users have had reasonable time to upgrade.

Eligible findings may receive a bounty once the formal program launches in phase 2.

---

## 3. Scope

**In scope:**

- `zhenox.com` web app and all `/api/*` routes
- Next.js server components, server actions, and SSE streaming endpoints
- LLM routing logic, pre-block filters, and classification paths
- Supabase RLS policies and database schema (`xeleb_*` tables)
- Smart contracts deployed under the `$ZHNX` token and any staking/reward contracts
- CI/CD workflows and dependency supply chain

**Out of scope:**

- Social engineering of Zhenox staff or users
- Denial-of-service attacks against production infrastructure
- Third-party services (Supabase managed plane, Coolify, VPS provider) — report to the vendor directly
- Vulnerabilities in end-user wallet extensions (MetaMask, Rabby, etc.)
- Clickjacking on pages with no sensitive actions

---

## 4. Safety Architecture — NSFW Never Touches Vertex AI

This is a **hard architectural rule**, not a runtime flag.

- Any character flagged `nsfw = true` is routed exclusively to **DeepSeek** for chat and **Replicate** (Animagine 3.1) for imagery.
- Vertex AI (Gemini family) and Imagen 4 are reserved for SFW (Safe-For-Work) traffic only.
- The LLM router has **no silent escalation path** from SFW to NSFW — a SAFE classification can never land in the NSFW lane, and vice versa.
- This separation protects us against Google Cloud ToS violations and keeps Google-hosted inference clean for general audiences.

If a code reviewer sees any path where NSFW content could reach a Google endpoint, treat it as a P0 vulnerability.

---

## 5. Age Verification Flow

Zhenox enforces **18+ attestation** before any NSFW character can be opened.

- **Phase 1 (current):** localStorage attestation + server-side cookie flag. User must explicitly confirm they are 18+. Attestation is revocable from profile settings.
- **Phase 2 (planned):** Signed EIP-712 message tied to the connected wallet, stored in `xeleb_users.age_verified_sig`. Makes attestation tamper-evident and auditable.
- **Phase 3 (jurisdictional):** Optional KYC provider integration for regions with stricter legal requirements.

Unverified users are served the SFW catalog only. NSFW characters do not appear in search or recommendations until attestation passes.

---

## 6. CSAM and Illegal Content — Zero Tolerance

Zhenox operates a **pre-block keyword and classifier filter** that runs **before any LLM call**, on every message and every image prompt, regardless of route (SFW or NSFW).

- Any prompt or response matching our CSAM signal set is:
  1. Blocked at the edge — no LLM is called.
  2. Logged to `xeleb_access_logs` with full context (wallet, IP hash, timestamp, content hash).
  3. Rate-limited and, on repeat offence, permanently banned.
- Confirmed CSAM content is reported to **NCMEC** (National Center for Missing & Exploited Children) via CyberTipline as required by US federal law, and preserved per 18 U.S.C. § 2258A.
- Law enforcement requests follow standard MLAT / subpoena procedures.

There is no exception, no override, no "creator mode" that disables this filter.

---

## 7. Wallet Security — Non-Custodial by Design

- Zhenox is **fully non-custodial**. We never request, receive, or store user private keys or seed phrases.
- All transaction signing happens client-side via wagmi / RainbowKit inside the user's wallet.
- Our backend only sees signed payloads and public addresses.
- We do not proxy RPC traffic — users talk directly to their configured BSC RPC endpoint or ours (read-only, no key material).

---

## 8. Rate Limiting

- **Current:** In-memory per-worker rate limiter (sliding window) on all `/api/*` routes. Tiered by wallet connection state and endpoint cost.
- **Limitation:** Limits are per Node worker, not globally shared. A multi-worker deployment can allow 2–4× the nominal rate.
- **Phase 2:** Redis-backed shared limiter with token bucket semantics. Tracked on the roadmap.

Abuse that circumvents rate limits is in scope for bug bounty.

---

## 9. Supabase Row-Level Security

- All API routes use the **service role key** and enforce access control in application code.
- Direct client-side reads (where used) go through **anon key + RLS policies** scoped via `auth.jwt() ->> 'sub'` to match the user's wallet address.
- RLS policies are enabled on every `xeleb_*` table by default. New tables ship with `DENY ALL` and require an explicit opt-in policy before PR merge.
- Service role key is never exposed to the browser, never committed, and rotated on any suspected incident.

---

## 10. Dependency Policy

- `pnpm audit --prod` runs on every CI build. Critical CVEs block merge.
- Dependabot monitors `package.json`, smart contract Foundry/Hardhat deps, and CI action versions.
- Critical CVEs: patched within 24 hours. High: 7 days. Medium: next sprint.
- We prefer small, well-maintained dependencies over large monolithic ones, and we pin exact versions for security-sensitive packages (`jose`, `viem`, `wagmi`).

---

## 11. Smart Contract Audit

Phase 1 ships the `$ZHNX` BEP-20 token (1B fixed supply, no mint function, ownership renounced post-launch).

- **Audit target:** CertiK or Hacken, completed and published before mainnet liquidity event.
- **Scope:** Token contract, any staking or reward distribution contracts, and admin multisig logic.
- **Publication:** Full audit report linked from the README and whitepaper.
- **Post-audit monitoring:** On-chain anomaly alerts via Forta or equivalent.

No audited contract is immutable by accident — upgradable contracts use a transparent timelock (minimum 48h) so users can exit before any change takes effect.

---

_Last updated: 2026-04-14. This policy is versioned in git; see history for changes._
