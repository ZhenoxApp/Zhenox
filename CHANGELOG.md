# Changelog

All notable changes to Zhenox will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned
- Wallet-signed authentication (`/api/wallet/verify`) replacing trust-on-faith wallet field
- Creator character authoring endpoint (`/api/characters/create`)
- On-chain tipping flow with `/api/tips`
- Persistent conversation export (JSON + plaintext)
- Voice replies via ElevenLabs streaming
- Mobile-first gesture nav for the character marketplace

## [0.1.0] - 2026-04-15

Initial MVP release.

### Added
- Sidebar layout with persistent navigation and collapsible on mobile
- Character marketplace with 5 discovery rows (Featured, New, Trending, 18+, Originals)
- Live chat with Server-Sent Events streaming for token-by-token responses
- Dual LLM routing — Zhenox Core for safe conversations, Zhenox Eros for 18+ content, Zhenox Guardian for blocked prompts
- 16 AI-generated character portraits via Vertex Imagen 4
- 3 NSFW character portraits via Replicate Animagine 3.1 (kept strictly off Vertex)
- Wallet connect via wagmi + RainbowKit, supporting BNB Chain mainnet and BSC testnet
- Age verification modal with localStorage persistence across sessions
- Token gate system with four tiers: Basic (free), Unlimited (10K $ZHNX), NSFW Access (100K $ZHNX), VIP (500K $ZHNX)
- In-memory rate limiting: 20 requests/min anonymous, 60 requests/min with wallet
- Bilingual UI (English + 简体中文) using native Next.js 16 i18n routing
- Supabase-backed chat history persistence with graceful fallback to in-memory storage when Supabase is unreachable
- Interactive About and Config tabs on each character detail page
- Pink + dark color palette across the full surface, including chat bubbles, sidebar, and modals
- 20 candidate Z logos generated via Vertex Imagen 3, plus 30 recolor variants across the brand palette

### Security
- Hard rule enforced at the router layer — NSFW classifications never touch Vertex, they route exclusively to DeepSeek
- Local pre-block filter running before any LLM call, catching CSAM and other illegal-content prompts before tokens leave the process
- NSFW gating is double-locked: the user must have `ageVerified` set AND hold the 100K $ZHNX tier before Zhenox Eros is reachable
- Internal LLM provider names are never surfaced in API responses or UI; clients see only Zhenox Core / Eros / Guardian labels

[Unreleased]: https://zhenox.com/changelog
[0.1.0]: https://zhenox.com/changelog#0-1-0
