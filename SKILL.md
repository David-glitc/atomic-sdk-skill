---
name: atomic-sdk
description: >-
  Guides agents building with @atomicprotocol/sdk — AtomicClient, ConvictionClient,
  PCW display vs raw, event parsers, and BYO indexer adapters. Use when integrating
  Atomic Proof of Conviction, @atomicprotocol/sdk, conviction metrics, PCW/CW,
  AtomicClient.fromApiKey, or Atomic event indexing.
---

# Atomic Protocol SDK

TypeScript SDK for Atomic Proof of Conviction (`@atomicprotocol/sdk`).

Default API base: `https://atomiclabs.cc`. Pass `x-api-key` via `AtomicClient.fromApiKey`.

## Install

```bash
npm install @atomicprotocol/sdk
```

## Choose a track

- **HTTP client (umbrella)**: [references/client.md](references/client.md)
- **Conviction / PCW**: [references/conviction.md](references/conviction.md)
- **Events + indexer**: [references/events-indexer.md](references/events-indexer.md)
- **Gotchas**: [references/gotchas.md](references/gotchas.md)

## Hard rules

1. Prefer display-grade metrics (`getToken` / `getPcw`) — `pcw` is the **display index**, not raw chain PCW.
2. Raw on-chain PCW lives on `pcwRaw` / `getPcwRaw()`.
3. Mint addresses are **case-sensitive** base58 — never lowercase them for API calls.
4. Keyed routes need `ATOMIC_API_KEY`; explore / leaderboards / feed are public.
5. Subpath imports: `@atomicprotocol/sdk/conviction`, `/events`, `/indexer`.

## Get an API key

1. Open https://atomiclabs.cc/dashboard/developer and sign in (wallet / email / X).
2. In the developer command centre, **Create API key** (name optional).
3. Copy the secret **once** — only shown on create/rotate.
4. Store server-side: `ATOMIC_API_KEY=...` — never ship in browser bundles.
5. Use `AtomicClient.fromApiKey(process.env.ATOMIC_API_KEY!)` or header `x-api-key`.

Rotate/revoke from the same dashboard if a key leaks.

## Quick start

```typescript
import { AtomicClient } from "@atomicprotocol/sdk";

const atomic = AtomicClient.fromApiKey(process.env.ATOMIC_API_KEY!);

const token = await atomic.getTokenConviction("MintAddress...");
const history = await atomic.getPcwHistory("MintAddress...");
const boards = await atomic.getLeaderboards();
```

Package: npm `@atomicprotocol/sdk` · source of truth for API behavior: live Atomic API docs / this skill’s references.
