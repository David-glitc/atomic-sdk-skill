# AtomicClient — HTTP umbrella

## Construct

```typescript
import { AtomicClient } from "@atomicprotocol/sdk";

const atomic = AtomicClient.fromApiKey(
  process.env.ATOMIC_API_KEY!,
  "https://atomiclabs.cc", // optional baseUrl
);

// Or: new AtomicClient({ baseUrl, apiKey })
```

`atomic.conviction` is a nested `ConvictionClient` sharing the same options.

## Methods

| Method | Auth | Notes |
|--------|------|--------|
| `getTokenConviction(mint)` | Keyed | Display metrics via conviction module |
| `getAccountConviction(wallet)` | Keyed | Account CW / locks summary |
| `getAccountLocks(wallet)` | Keyed | Lock list |
| `getAccountReputation(wallet)` | Keyed | Reputation metrics |
| `batchConviction({ wallets?, mints? })` | Keyed | Batch conviction |
| `getPcwHistory(mint, limit?)` | Public path | PCW history points |
| `getLeaderboards()` | Public | Protocol leaderboards |
| `getTrending()` | Public | From `/api/tokens/explore` |
| `getFeedEvents({ since?, limit?, eventType? })` | Public | Feed events |
| `getMinLock()` | Public | Protocol min lock USD / SOL |

## Public vs keyed

| Needs `x-api-key` | Public |
|-------------------|--------|
| `/api/v1/token/*`, `/api/v1/account/*`, `/api/v1/conviction/batch` | `/api/v1/feed/events`, `/api/v1/protocol/min-lock`, `/api/v1/protocol/lock-preview` |
| | `/api/tokens/explore`, `/api/tokens/token/*/pcw-history`, `/api/leaderboards` |

## Types

Import types from `@atomicprotocol/sdk`:

- `TokenConvictionMetrics`, `TokenProtocolMetrics`
- `AccountConvictionMetrics`, `ConvictionLockMetrics`
- `PcwHistoryPoint`, `LeaderboardResponse`, `FeedEventRecord`

## Format helpers

`@atomicprotocol/sdk` also re-exports display formatters from `utils/format` (PCW labels, etc.). Prefer SDK-normalized `pcw` / `pcwIndex` over inventing your own scale.
