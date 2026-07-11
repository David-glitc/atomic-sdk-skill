# Conviction / PCW module

```typescript
import { ConvictionClient } from "@atomicprotocol/sdk/conviction";
// or: atomic.conviction from AtomicClient
```

## Display PCW vs raw

The SDK **normalizes** API responses so:

| Field | Meaning |
|-------|---------|
| `pcw` / `pcwIndex` | Display conviction index (same scale as Atomic / Orby UI) |
| `pcwRaw` | Raw on-chain PCW (u128-scale number) |

Do **not** show `pcwRaw` in product UI unless the user asked for oracle/settlement grade values.

Helpers: `pcwToIndex`, `normalizeDisplayTokenMetrics` (used internally by the client).

## Methods

| Method | Endpoint intent |
|--------|-----------------|
| `getToken(mint)` / `getTokenMetrics(mint)` | Display-grade `/api/token/:mint/metrics` |
| `getTokenV1(mint)` | Legacy `/api/v1/token/:mint/conviction` (still normalized) |
| `getPcw(mint)` | Display index + metadata |
| `getPcwRaw(mint)` | Raw PCW |
| `getPcwHistory(mint, limit?)` | History series |
| `getAccount(wallet)` | Account conviction |
| `batch({ wallets?, mints? })` | Batch rollup |
| `comparePcw(mints)` | Compare display PCW across mints |

## Construct

```typescript
const conviction = ConvictionClient.fromApiKey(process.env.ATOMIC_API_KEY!);
const metrics = await conviction.getTokenMetrics("Mint...");
// metrics.pcw === metrics.pcwIndex  (display)
// metrics.pcwRaw                   (chain)
```

## Rich protocol metrics

`TokenProtocolMetrics` may include `totalUsdLocked`, `capitalExposureUsd`, asset composition, lock-type share, and degradation flags (`degraded`, `breakdownDegraded`). Treat missing composition as optional UI, not a hard failure.
