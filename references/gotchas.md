# Gotchas

## Mint casing

Solana mint addresses are base58 and **case-sensitive**. Never `.toLowerCase()` a mint before calling the API or comparing to PDA seeds. Cache keys may use a separate normalized form — do not feed that into SDK calls.

## PCW scale confusion

Legacy APIs sometimes put raw PCW on `pcw`. The SDK detects large values (`>= 1_000_000`) and splits into `pcwRaw` + display `pcwIndex`. Always prefer SDK-normalized fields after a client method returns.

## API key

Keyed v1 conviction routes return 401 without `x-api-key`. Public explore/leaderboard/feed routes work without a key. Do not put the key in browser bundles for production apps — proxy keyed calls through your backend.

## Base URL

Default is `https://atomiclabs.cc`. Override only for staging or self-hosted Atomic. Trailing slashes are unnecessary; paths are absolute (`/api/...`).

## Node version

Package engines: Node `>=20`. ESM package (`"type": "module"`).

## Subpath exports

Use package exports:

- `@atomicprotocol/sdk`
- `@atomicprotocol/sdk/conviction`
- `@atomicprotocol/sdk/events`
- `@atomicprotocol/sdk/indexer`

Deep imports into `dist/...` are unsupported.

## npm

```bash
npm install @atomicprotocol/sdk
```

Current published line: `0.2.x` — check npm for the latest patch.
