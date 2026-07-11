# Events + BYO indexer

## Parsers

```typescript
import {
  parseEventsFromTransaction,
  // other parser exports from @atomicprotocol/sdk/events
} from "@atomicprotocol/sdk/events";
```

Typical input: Solana tx logs + signature + slot + program id.

```typescript
const events = parseEventsFromTransaction({
  logs: tx.meta?.logMessages ?? [],
  signature: tx.transaction.signatures[0],
  slot: tx.slot,
  programId: "YourProgramId...",
});
```

## Indexer pipeline

```typescript
import {
  processChainEvents,
  MemoryIndexerAdapter,
  type IndexerAdapter,
} from "@atomicprotocol/sdk/indexer";

const adapter = new MemoryIndexerAdapter();
await processChainEvents(adapter, events);
```

Implement `IndexerAdapter` for Postgres, ClickHouse, Redis, etc. `MemoryIndexerAdapter` is for tests and prototypes only.

## Subpath map

| Import | Purpose |
|--------|---------|
| `@atomicprotocol/sdk/events` | On-chain event parsers |
| `@atomicprotocol/sdk/indexer` | `processChainEvents` + adapters |

Keep indexing **out of band** from the read API client: parse chain → adapter → your store; use `AtomicClient` for live HTTP metrics.
