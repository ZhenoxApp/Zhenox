# Zhenox Whitepaper

**Version 1.0 — April 2026**
**Domain:** [zhenox.com](https://zhenox.com)
**Token:** `ZHNX` (BEP-20, Binance Smart Chain)
**Tagline:** *Sovereign AI Companions. On-Chain. Unrestricted.*

---

## 1. Abstract

Zhenox is a decentralized AI character platform built on the BNB Chain that enables users to create, train, own, and interact with persona-driven large language models. The platform couples a dual-LLM routing architecture — a safety-aligned model for general-purpose chat and an unrestricted model for age-gated adult content — with on-chain creator economics denominated in the native ZHNX token. By combining Web2-grade conversational quality with on-chain ownership, tokenized creator rewards, and jurisdiction-aware compliance primitives, Zhenox positions itself as the sovereign alternative to centralized AI companion platforms. This document describes the protocol's architecture, tokenomics, creator economy, safety framework, and phased roadmap toward a permissionless AI personality marketplace.

---

## 2. Introduction

The AI companion market has grown from a niche curiosity in 2022 to a category generating billions in annualized revenue by 2026. Platforms such as Character.AI, Replika, Janitor AI, and Myshell collectively serve hundreds of millions of monthly conversations. However, the category remains dominated by Web2 infrastructure: user data is siloed, creator royalties are opaque or non-existent, adult content is either forbidden or routed through payment rails that carry reputational and regulatory risk, and no platform permits true ownership of the characters users spend hours co-creating.

In parallel, the crypto-native audience — now numbering in the hundreds of millions across Asia, Latin America, and emerging markets — has demonstrated appetite for applications that combine AI with verifiable on-chain assets. Virtuals Protocol, ai16z, MyShell, and a growing cohort of "AI-agent-coin" projects have surfaced demand for an asset class where AI personalities themselves are tokenized primitives. Yet none of these projects have shipped a polished consumer-grade chat experience with NSFW capability, bilingual support, and a functional tipping economy.

Zhenox exists to close that gap. The platform is designed for two overlapping audiences: the global crypto-native user who wants to own and trade AI characters, and the overseas Chinese diaspora — a large, underserved segment with strong purchasing power and an existing cultural affinity for character-driven entertainment ecosystems.

---

## 3. Problem

Three structural deficiencies define the current AI companion landscape.

**3.1 Walled Gardens.** Character.AI and its peers operate as closed Web2 platforms. Users do not control their data, cannot export their characters, cannot migrate conversation histories, and have no recourse if the platform deplatforms them or modifies content policies. A creator who spends six months building a popular persona accrues no portable reputation and no transferable asset.

**3.2 Broken Creator Economics.** Existing platforms offer limited revenue share, typically gated behind opaque partnership programs, paid out in fiat with 30–90 day delays, and subject to unilateral clawback. There is no permissionless way for a creator in Jakarta, Manila, or Lagos to monetize a popular character in real time. Tipping is either impossible or routed through intermediaries that extract 20–40 percent.

**3.3 Payment Rails and Adult Content.** Credit-card and PayPal rails reliably decline transactions flagged as adult. Platforms that attempt to serve 18+ audiences are routinely demonetized, banking-blocked, or forced into compliance architectures that destroy user experience. Crypto rails solve this problem at the payment layer, but no serious platform has combined crypto payments, age-gated NSFW generation, and robust safety filters in a single product.

Zhenox addresses all three simultaneously.

---

## 4. Solution

Zhenox is a unified platform with four foundational pillars.

**4.1 On-Chain Ownership.** Characters minted on Zhenox are anchored to the creator's BNB Chain wallet. Metadata, training prompts, conversation embeddings, and revenue streams are bound to the on-chain identity. Creators retain export rights in perpetuity. Phase 2 introduces per-character token launches, enabling fans to acquire fractional economic exposure to a persona.

**4.2 Dual-LLM Routing.** Zhenox operates two distinct inference pipelines. **Zhenox Core** routes to Google Vertex Gemini 2.5 Flash for safety-aligned chat, educational content, and general-purpose conversation. **Zhenox Eros** routes to DeepSeek for explicit adult content, gated behind wallet-age-verification and tier thresholds. The two pipelines never share infrastructure, never share credentials, and never share logs. This separation is a hard architectural invariant, not a policy choice.

**4.3 Bilingual by Default.** The product ships in English and Simplified Chinese from day one, with Traditional Chinese, Bahasa Indonesia, and Vietnamese scheduled for Phase 2. Character prompts are language-tagged and the inference layer routes accordingly.

**4.4 Tokenized Creator Economy.** All tipping, subscription, and unlock flows settle in ZHNX on BNB Chain. Creators receive 95 percent of gross revenue on their characters, paid instantly to their wallet. A protocol treasury captures the remaining 5 percent, split between buyback, LP incentives, and operations.

---

## 5. Architecture

Zhenox is composed of four architectural layers: a Next.js 16 frontend, a Supabase backend, a dual-LLM inference router, and a BNB Chain smart contract suite.

### 5.1 Frontend

The client is a server-rendered Next.js 16 application using the App Router and React 19. State management is handled by Zustand, wallet connection by wagmi + viem, and styling by Tailwind CSS v4. The application is deployed to a CDN edge with regional failover.

### 5.2 Backend

The backend is a Supabase deployment providing Postgres, row-level security, realtime subscriptions for live chat, and storage for user-generated media. Authentication is wallet-based: users sign a SIWE-style message to establish a session. No email or phone is collected.

### 5.3 LLM Routing

All inference requests pass through the Zhenox Router, a stateless edge function that enforces safety policy, selects the appropriate downstream provider, and logs telemetry.

```
                       ┌─────────────────────────────┐
                       │       User Chat Input       │
                       └──────────────┬──────────────┘
                                      │
                                      ▼
                       ┌─────────────────────────────┐
                       │    Zhenox Router (Edge)     │
                       │   - Auth check              │
                       │   - Tier check              │
                       │   - CSAM filter (hard)      │
                       │   - NSFW intent detection   │
                       └──────┬──────────────┬───────┘
                              │              │
                   SFW intent │              │ NSFW intent
                              │              │ + age-gate pass
                              ▼              ▼
                ┌──────────────────┐  ┌──────────────────┐
                │   Zhenox Core    │  │   Zhenox Eros    │
                │ Vertex Gemini    │  │    DeepSeek      │
                │    2.5 Flash     │  │   (unaligned)    │
                └────────┬─────────┘  └────────┬─────────┘
                         │                     │
                         └──────────┬──────────┘
                                    ▼
                       ┌─────────────────────────────┐
                       │    Response Post-Filter     │
                       │  - CSAM hash check          │
                       │  - Jurisdiction redaction   │
                       └──────────────┬──────────────┘
                                      ▼
                       ┌─────────────────────────────┐
                       │        User Client          │
                       └─────────────────────────────┘
```

Image generation follows the same bifurcation: **Vertex Imagen 4** for SFW character portraits and scene generation; **Replicate Animagine 3.1** for age-gated NSFW imagery. A blocked-intent classifier runs in parallel and terminates any request that matches CSAM, real-minor, or non-consensual likeness patterns before it reaches either provider.

### 5.4 Web3 Layer

The smart contract suite is deployed to BNB Chain (BSC mainnet, chain ID 56).

- **ZHNX Token** — BEP-20 deployed via Four.meme's fair-launch wrapper, standard bonding-curve mechanics, no mint function.
- **Tip Router** — receives ZHNX tips, splits 95/5 between creator and protocol treasury, emits events indexed by the frontend.
- **Character Registry** — lightweight on-chain registry binding character IDs to creator wallets and royalty parameters.
- **Staking (Phase 3)** — optional ZHNX staking for governance + protocol fee distribution.

Secondary contracts (Tip Router, Character Registry, Staking) are deployed post-migration to PancakeSwap and audited prior to Phase 2. Ownership is transferred to a multisig after Phase 1 stability is confirmed. Four.meme handles the token contract, bonding curve, and LP migration automatically — no separate vesting vault is required because there is no pre-allocated supply to vest.

---

## 6. Tokenomics

ZHNX is the native utility token of the Zhenox protocol. It governs access tiers, settles creator payments, and accrues value through protocol fee buybacks.

### 6.1 Utility

- **Access Tiers** — token balance thresholds unlock escalating platform capabilities (see Section 6.3).
- **Tipping** — the exclusive denomination for creator tips and unlock fees.
- **Governance (Phase 3)** — staked ZHNX votes on content policy, LLM provider selection, and treasury allocation.
- **Launchpad Collateral (Phase 2)** — ZHNX is required to bond per-character token launches.

### 6.2 Distribution — 100% Fair Launch

ZHNX launches on **Four.meme** via a public bonding curve with **zero pre-allocation**. There is no team allocation, no presale, no VC round, no private sale, no advisor allocation, no marketing reserve, and no treasury tranche. The entire supply is made available to the public at launch through Four.meme's standard mechanics.

```
┌────────────────────────────────────────────────────────────┐
│                   ZHNX Distribution                         │
├────────────────────────────────────────────────────────────┤
│  ████████████████████████████████████████████████  100%     │
│                 Four.meme Bonding Curve                     │
│                 (public, no pre-allocation)                 │
└────────────────────────────────────────────────────────────┘
```

| Allocation             | % of Supply | Unlock Terms                                              |
|------------------------|-------------|-----------------------------------------------------------|
| Four.meme Bonding Curve | 100%       | Public fair launch, no team/VC/presale, LP auto-migrated  |

Once the bonding curve completes its target, Four.meme automatically pairs the resulting liquidity with BNB and migrates the market to PancakeSwap. The LP is locked by Four.meme's protocol mechanics — no separate lock contract is required. All trading, price discovery, and distribution happens on-chain and transparently from block zero.

**Rationale.** A fair-launch distribution eliminates the founder-dump controversy, removes VC unlock overhang, and aligns ZHNX with the community-owned character-tokenization thesis the protocol embodies. Tipping, creator rewards, and treasury operations are funded from protocol fee revenue post-launch — not from a pre-minted reserve.

### 6.3 Access Tiers

| Tier       | ZHNX Held    | Daily Messages | NSFW Access | Image Gen | VIP Support |
|------------|--------------|----------------|-------------|-----------|-------------|
| Free       | 0            | 20             | No          | 3/day     | No          |
| Standard   | 10,000       | Unlimited      | No          | 50/day    | No          |
| Unlocked   | 100,000      | Unlimited      | Yes         | 100/day   | No          |
| VIP        | 500,000      | Unlimited      | Yes         | 500/day   | Yes         |

Balances are checked on-chain at session establishment and cached for the session duration. No lock-up or staking is required at Phase 1; tier access is held-balance-based.

### 6.4 Sink Mechanisms

Value accrual is driven by four sink mechanisms:

1. **Protocol Fee Buyback** — 50 percent of the 30 percent protocol cut of tips is used to market-buy ZHNX weekly and route to LP incentives.
2. **Character Unlock Burns** — a portion of per-character unlock fees is burned permanently, reducing circulating supply.
3. **Launchpad Bonding (Phase 2)** — per-character launches require ZHNX bonded as collateral, removing tokens from active circulation for the bond duration.
4. **Governance Staking (Phase 3)** — voters must stake ZHNX, further reducing circulating supply.

---

## 7. Creator Economy

Zhenox is designed so that creators earn in proportion to the attention their characters generate, with settlement measured in seconds rather than months.

### 7.1 Tipping Flow

A user sends a tip by calling the Tip Router contract with a ZHNX amount and a character ID. The router splits the payment: 95 percent transfers immediately to the creator's wallet, 5 percent accrues to the protocol treasury. A `Tipped` event is emitted; the frontend indexes the event and updates leaderboards in realtime.

### 7.2 Revenue Share Summary

| Stream                        | Creator | Protocol | Notes                         |
|-------------------------------|---------|----------|-------------------------------|
| Direct tips                   | 70%     | 30%      | Instant on-chain settlement   |
| Per-character unlock fees     | 60%     | 40%      | Partial burn on protocol side |
| NSFW premium character access | 50%     | 50%      | Higher protocol share         |
| Phase-2 character token sales | 80%     | 20%      | Bond returned post-lock       |

### 7.3 Per-Character Token Launches (Phase 2)

Creators who accumulate ten thousand ZHNX in lifetime tips qualify to launch a character-specific token via the Zhenox Launchpad. The launch bonds 100,000 ZHNX from the creator as skin-in-the-game collateral, returned after a twelve-month lock. Fans who hold the character token gain exclusive conversation modes, cosmetic privileges, and a pro-rata share of that character's future tip flow.

### 7.4 Discovery and Reputation

Characters are ranked by a composite score blending message volume, retention, tips received, and community ratings. The top one hundred characters earn streaming rewards from the Creator Rewards Pool.

---

## 8. Safety and Compliance

Safety is treated as an architectural constraint rather than a feature. Violations of the invariants in this section constitute protocol bugs, not policy exceptions.

### 8.1 Hard Rule: NSFW Never Touches Vertex

Zhenox Eros traffic — any inference classified as adult or age-gated — is routed exclusively to DeepSeek. No NSFW prompt, completion, or embedding is ever sent to Google Vertex infrastructure. This is enforced at the router layer with dual classifiers, a pre-flight allowlist on the Vertex path, and automated test suites that fail the deploy if any Eros-labeled request reaches the Vertex endpoint. This invariant exists to protect Google Cloud account standing, to respect provider terms of service, and to maintain clean separation of liability.

### 8.2 Age Verification

NSFW access requires two independent checks: wallet-balance tier (≥ 100,000 ZHNX) and an explicit age-attestation signature stored on-chain. Users in jurisdictions with mandatory third-party age verification (United Kingdom, parts of the United States, Australia) are routed to a partner verifier (Persona, Veriff, or equivalent) before any Eros endpoint is unlocked for their wallet.

### 8.3 CSAM Filtering

All prompts and generated media pass through a multi-stage CSAM filter combining prompt-classifier models, NeuralHash-equivalent perceptual hashing against known databases, and metadata heuristics. A positive match immediately terminates the session, wallet-bans the address, and files an automated report to the appropriate jurisdiction's hotline (NCMEC equivalents). There are no second chances and no appeals.

### 8.4 Likeness and Consent

Generation of sexual imagery of real, identifiable persons is prohibited regardless of consent claims. Public-figure personas are permitted for non-sexual satire and roleplay in Zhenox Core only; any attempt to route a real-person persona through Zhenox Eros is rejected at the router.

### 8.5 Geographic Blocks

Zhenox Eros is geo-blocked in jurisdictions where the content is illegal regardless of age. The block list is maintained transparently in the project repository and updated as legal guidance evolves. VPN circumvention is the user's responsibility and violates the Terms of Service.

### 8.6 2257 Records

While Zhenox generates synthetic imagery rather than recording real performers, the platform maintains records equivalent to 18 U.S.C. § 2257 requirements for all Eros-tier content: prompt hash, model version, wallet address of the requester, and timestamp. Records are retained for seven years and made available to lawful requests.

---

## 9. Roadmap

Zhenox ships in four phases across approximately six months.

### Phase 1 — Launch (Month 0–1)

- ZHNX fair launch on Four.meme
- Core chat product with Zhenox Core (Vertex Gemini 2.5 Flash)
- Tier gating, wallet-based auth, tipping
- Fifty seed characters across political, entertainment, and anime verticals
- Bilingual UI (English + Simplified Chinese)

### Phase 2 — Creator Economy (Month 2–3)

- Zhenox Eros activation (DeepSeek + Animagine 3.1, fully geo-gated)
- Creator character editor with custom system prompts and memory
- Per-character token launchpad with ZHNX bonding
- Revenue dashboards, leaderboards, streaming rewards
- Traditional Chinese + Bahasa Indonesia + Vietnamese localization

### Phase 3 — Governance (Month 4)

- ZHNX staking and on-chain governance for policy parameters
- Community-elected safety council for edge-case adjudication
- Treasury-funded grants program for top creators
- Public API for third-party character integrations

### Phase 4 — Expansion (Month 5–6)

- Multi-modal voice chat (TTS routed identically to text: Core vs Eros)
- Mobile applications (iOS TestFlight, Android APK; NSFW web-only)
- Cross-chain ZHNX bridge (BSC ↔ Solana ↔ Base)
- Partnership integrations with complementary AI-agent protocols

---

## 10. Team and Advisors

The founding team combines experience across consumer AI products, Web3 infrastructure, and gaming economies. The team operates pseudonymously during the fair-launch and early growth phase to ensure equal distribution of tokens and to minimize regulatory signaling risk. Full doxxing of founders and advisors will occur post-launch upon completion of Phase 2 milestones, legal review of individual jurisdictions, and multisig transition of treasury controls.

Advisory contributors with demonstrated track records in large language model deployment, platform safety, Chinese-market growth, and BNB Chain ecosystem leadership may participate in the project. Because ZHNX is 100% fair-launched with no pre-allocation, any team or advisor compensation is funded from post-launch protocol fee revenue, not from a pre-minted tranche.

---

## 11. Disclaimer

This document is published for informational purposes only. Nothing herein constitutes financial advice, investment advice, legal advice, tax advice, or an offer to sell securities in any jurisdiction.

**Not Financial Advice (NFA).** ZHNX is a utility token intended to provide access to the Zhenox platform. Its market price is determined by open secondary markets and may fluctuate to zero. Participants should assume total loss of capital as a baseline scenario and size positions accordingly.

**18+ Only.** Zhenox Eros features produce explicit adult content. Access is restricted to users who are of legal majority in their jurisdiction (18 or 21 depending on location) and who have completed on-chain age attestation. Minors are forbidden from accessing the platform under any circumstance.

**Jurisdictional Responsibility.** Users are solely responsible for compliance with the laws of their jurisdiction, including but not limited to laws governing digital asset ownership, adult content consumption, taxation of crypto-denominated income, and sanctions. Access from jurisdictions where any component of the platform is illegal is prohibited. The protocol's geo-blocks are provided in good faith but are not a legal defense for end users.

**No Guarantees of Service.** The Zhenox protocol is experimental software provided on an as-is basis. Downstream LLM providers (Google Vertex, DeepSeek, Replicate) may modify their terms, pricing, or availability at any time, and such changes may degrade or suspend platform functionality without notice.

**Forward-Looking Statements.** Roadmap items, tokenomics parameters, and architectural plans described in this document are targets, not commitments. The protocol reserves the right to modify any non-immutable parameter in response to operational, security, or regulatory considerations.

By interacting with the Zhenox protocol or holding ZHNX, participants acknowledge that they have read, understood, and accepted this disclaimer in full.

---

*End of Whitepaper v1.0*
