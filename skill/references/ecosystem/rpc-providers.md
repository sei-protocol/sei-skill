---
title: Sei RPC Endpoints — Public, Community, and Paid
description: Curated list of EVM and Cosmos RPC endpoints for Sei mainnet (pacific-1) and testnet (atlantic-2). Free community providers, paid SaaS providers, rate limits, and selection guidance.
---

# Sei RPC Endpoints

Public, community, and paid RPC endpoints for Sei. Use this as the source of truth when wiring an RPC URL into a dApp, indexer, script, or wallet config.

> The canonical, **always-current** list lives at https://docs.sei.io/learn/rpc-providers. The table below is for quick lookup; defer to docs.sei.io for any production decision.

## Quick decision: which provider?

| Use case | Recommended | Why |
|---|---|---|
| **Local dev / hackathon** | Sei Foundation public endpoint | Zero setup; rate-limited but generous |
| **Production frontend (low volume)** | Sei Foundation public + fallback to community | Free; spread load across multiple |
| **Production frontend (high volume)** | Paid (Alchemy, QuickNode, dRPC) | SLA, dedicated capacity, archive |
| **Indexer / heavy backend** | Self-hosted node OR paid archive | Full event history, no rate limit |
| **Server-side scripts** | Sei Foundation public + community fallback | Free + diversified |
| **Production with strict SLA** | Multiple paid providers (failover) | Single-provider outage shouldn't kill you |

## Mainnet (pacific-1) — Chain ID 1329

### Sei Foundation (official)

| Endpoint | Type | Notes |
|---|---|---|
| `https://evm-rpc.sei-apis.com` | EVM JSON-RPC | Primary EVM endpoint |
| `https://rpc.sei-apis.com` | Cosmos Tendermint RPC | Native Cosmos RPC |
| `https://rest.sei-apis.com` | Cosmos REST/LCD | Cosmos SDK REST |

> **No Cosmos gRPC (since v6.8.0).** `seid` no longer runs the Cosmos gRPC (port 9090) or gRPC-Web (port 9091) server ([sei-chain#4570](https://github.com/sei-protocol/sei-chain/pull/4570)): the `[grpc]` and `[grpc-web]` sections are gone from `app.toml`, and the `--grpc.*` / `--grpc-web.*` start flags are accepted but ignored. The former `grpcs://grpc.sei-apis.com:443` endpoint no longer serves gRPC. Query over Cosmos REST/LCD (`https://rest.sei-apis.com`) or Tendermint RPC (`https://rpc.sei-apis.com`) instead.

### Community (free)

| Provider | EVM RPC | Cosmos RPC |
|---|---|---|
| **Polkachu** | (varies) | https://sei-rpc.polkachu.com |
| **Lavender.Five Nodes** | (varies) | https://sei-rpc.lavenderfive.com |
| **Brochain** | (varies) | https://sei-rpc.brocha.in |
| **Stingray** | (varies) | https://rpc-sei.stingray.plus |
| **kjnodes** | (varies) | https://sei.rpc.kjnodes.com |
| **Allnodes** | (varies) | https://sei-rpc.publicnode.com:443 |
| **1RPC** | https://1rpc.io/sei (verify) | https://1rpc.io/sei-rpc |

> Verify via https://chainlist.org/chain/1329 and https://www.comparenodes.com/protocols/sei/ before relying on a community endpoint.

### Paid / SaaS

| Provider | Tier | Notes |
|---|---|---|
| **QuickNode** | Free + paid | Archive nodes, high RPS |
| **dRPC** | Free + paid ($10/mo+) | Multi-chain pool |
| **Alchemy** | Free + paid | Wide chain support; Sei via custom RPC |
| **Ankr** | Free + paid | Public + premium |
| **RHINO Stake** | Enterprise | Validator + RPC infra |
| **GetBlock** | Free + paid | API-key-based |

## Testnet (atlantic-2) — Chain ID 1328

| Endpoint | Type | Notes |
|---|---|---|
| `https://evm-rpc-testnet.sei-apis.com` | EVM JSON-RPC | Foundation primary |
| `https://rpc-testnet.sei-apis.com` | Cosmos Tendermint RPC | Foundation primary |
| `https://rest-testnet.sei-apis.com` | Cosmos REST/LCD | Foundation primary |

Testnet faucet: https://atlantic-2.app.sei.io/faucet (link via [networks.md](../networks.md)).

## Selection checklist

Before wiring an endpoint into production:

- [ ] Confirm it's the right network (testnet vs mainnet — chain IDs 1328 vs 1329).
- [ ] Confirm protocol (EVM JSON-RPC vs Cosmos Tendermint RPC vs Cosmos REST). They are different APIs. Cosmos gRPC is gone since v6.8.0.
- [ ] Test rate limits with a representative load: `for i in {1..50}; do curl ...; done`.
- [ ] Test from your production region; latency varies.
- [ ] Test archive features if you need historical state (`eth_getBalance` with old block).
- [ ] Plan for failover: at least two providers, ideally three for production.

## Failover with viem

```ts
import { createPublicClient, fallback, http } from "viem";

const client = createPublicClient({
  chain: { id: 1329, /* ... */ },
  transport: fallback([
    http("https://evm-rpc.sei-apis.com"),
    http("https://1rpc.io/sei"),
    http("https://your-paid-provider.example/sei"),
  ], { rank: true }),
});
```

`rank: true` periodically benchmarks endpoints and routes to the fastest.

## Failover with ethers v6

```ts
import { JsonRpcProvider, FallbackProvider } from "ethers";

const provider = new FallbackProvider([
  { provider: new JsonRpcProvider("https://evm-rpc.sei-apis.com"), priority: 1 },
  { provider: new JsonRpcProvider("https://1rpc.io/sei"), priority: 2 },
], 1329);
```

## Self-hosted (recommended for serious backends)

For indexers, high-volume APIs, or anyone who can't tolerate third-party rate limits, run your own Sei node. See [node-operations.md](node-operations.md) for setup, snapshot sync, and configuration.

## RPC method coverage

Standard Ethereum JSON-RPC methods supported on Sei EVM:
- `eth_call`, `eth_getTransactionReceipt`, `eth_getLogs`, `eth_getBalance`, `eth_blockNumber`, etc.
- `eth_sendRawTransaction` — submit signed transactions.
- `eth_estimateGas`, `eth_gasPrice` — note Sei's 50 gwei minimum.

Sei-specific methods (varies by provider, check before relying):
- `sei_getEVMAddress` / `sei_getSeiAddress` — dual-address lookup.
- `debug_traceTransaction` — trace support depends on provider; archive providers have it.

> **Removed (Sei v6.7.0):** The `sei2_*` namespace and every legacy `sei_*` method except `sei_getSeiAddress`, `sei_getEVMAddress`, and `sei_getCosmosTx` are gone ([sei-chain#3912](https://github.com/sei-protocol/sei-chain/pull/3912), [#3924](https://github.com/sei-protocol/sei-chain/pull/3924), [#3927](https://github.com/sei-protocol/sei-chain/pull/3927), [#3945](https://github.com/sei-protocol/sei-chain/pull/3945)) — including block/receipt getters, their `*ExcludeTraceFail` variants, `sei_getTransactionReceipt`, `sei_sign`, and `sei_associate`. (The `sei_traceBlockBy*ExcludeTraceFail` endpoints were removed in v6.6.0.) Use standard `eth_*` / `debug_*` methods. `eth_getProof` is also unsupported since v6.7.0 (`-32000`).

> **Deprecation:** The three remaining `sei_*` methods (EVM HTTP only) are **deprecated and scheduled for removal**. They are **gated** by the `[evm].enabled_legacy_sei_apis` allowlist in `app.toml` (read internally through the `evm.enabled_legacy_sei_apis` AppOptions/viper key; there is no dedicated `seid` CLI flag); `seid init` / `DefaultConfig` enables all three. Any other `sei_*` name returns a JSON-RPC error (HTTP 200, `code` `-32601`, `data` `"legacy_sei_deprecated"`, message saying it is not enabled); `sei2_*` names return the standard `-32601` "does not exist".
>
> Successful allowlisted `sei_*` calls pass through **unchanged** but may set the HTTP response header `Sei-Legacy-RPC-Deprecation` (JSON body is not mutated).

Methods that may **not** be supported on every endpoint:
- `eth_subscribe` (WebSockets) — provider-dependent; Sei Foundation supports WS at `wss://evm-ws.sei-apis.com` (verify).
- `debug_*` and `trace_*` — typically only on archive nodes / paid tiers.

Exposed-but-unsupported:
- `eth_blobBaseFee` — exposed but always returns a JSON-RPC error (code `-32000`, message `"blobs not supported on this chain"`) because Sei does not support EIP-4844 blob transactions. Do not expect a fee value from this method.



The following methods are also **registered but explicitly unsupported** on Sei EVM RPC. Each returns a JSON-RPC error with code `-32000` (not `-32601` method not found), so clients get a stable, documented failure. Do not expect a result from any of them:

| Method | `error.message` |
|---|---|
| `eth_syncing` | `eth_syncing is not supported on Sei EVM RPC` |
| `eth_newPendingTransactionFilter` | `eth_newPendingTransactionFilter is not supported on Sei EVM RPC` |
| `eth_getProof` | `eth_getProof is not supported yet; please reach out to the Sei Labs if you need this endpoint` (since v6.7.0) |
| `debug_getRawBlock` | `debug_getRawBlock is not supported on Sei EVM RPC` |
| `debug_getRawHeader` | `debug_getRawHeader is not supported on Sei EVM RPC` |
| `debug_getRawReceipts` | `debug_getRawReceipts is not supported on Sei EVM RPC` |
| `debug_getRawTransaction` | `debug_getRawTransaction is not supported on Sei EVM RPC` |

- `eth_syncing` — Sei's consensus model differs from Ethereum's sync semantics; do not rely on this method (Ethereum returns `false` or a sync object).
- `eth_newPendingTransactionFilter` — Sei has instant finality and does not expose Ethereum-style pending-tx filters.
- `debug_getRaw*` — raw RLP block/header/receipt/tx payloads are not served on this surface.

## Rate limits — typical (verify per provider)

| Provider | Free RPS | Paid RPS |
|---|---|---|
| Sei Foundation | unspecified, throttled | n/a |
| 1RPC | ~100 RPS | n/a (free only) |
| QuickNode | 25 RPS (free) | 1500+ (paid) |
| dRPC | shared pool | tier-based |

> RPS limits change frequently; benchmark against your actual load before launch.

A self-hosted node rate-limits too. Since v6.8.0 ([sei-chain#4403](https://github.com/sei-protocol/sei-chain/pull/4403)) `seid` limits each client IP by default: EVM JSON-RPC (`[evm]` in `app.toml`: `rate_limiting_enabled = true`, `ip_rate_limit_rps = 200`, `ip_rate_limit_burst = 200`, `batch_request_limit = 100`) and CometBFT RPC (`[rpc]` in `config.toml`: `rate-limiting-enabled = true`, `ip-rate-limit-rps = 200`, `ip-rate-limit-burst = 400`). Over-budget requests get HTTP `429` `too many requests`. Config files written by v6.7 set `rate_limiting_enabled = false` (`app.toml`) and `rate-limiting-enabled = false` (`config.toml`) explicitly, so an upgraded node keeps the old behaviour until you change them. Behind a load balancer, set `trusted_proxy_cidrs` (`[evm]`) and `trusted-proxy-cidrs` (`[rpc]`), or every client shares the proxy's budget. See [node-operations.md](node-operations.md).

## WebSocket endpoints

For event subscriptions:

| Network | WSS endpoint |
|---|---|
| Mainnet | `wss://evm-ws.sei-apis.com` (verify) |
| Testnet | `wss://evm-ws-testnet.sei-apis.com` (verify) |

Most paid providers offer WSS on their dedicated tier. Don't rely on a single WSS — connections can drop; reconnect with exponential backoff.

## Indexer-friendly archive RPC

For backfilling subgraphs or doing historical analytics, you need archive RPC (full state at any past block). Free public endpoints typically don't support this; use a paid archive provider or self-host.

Self-hosting archive: see [node-operations.md](node-operations.md). Disk requirements are 5-10× a pruned full node.

An archive node on the current release does not reproduce everything below an upgrade height. Since v6.8.0 a node runs `eth_call` and `debug_trace*` at any height with its current precompiles ([sei-chain#4551](https://github.com/sei-protocol/sei-chain/pull/4551) removed the per-height copies), and the v6.8 upgrade deleted the `feegrant`, `oracle`, `tokenfactory`, and IBC stores, so queries for them fail with `no such store: <name>` at every height. Route those heights to frozen nodes instead, as half-open ranges: v6.7.5 serves heights `>=` the v6.7 upgrade height and `<` the v6.8 upgrade height, and v6.6.4 serves heights `<` the v6.7 upgrade height. A frozen node stops before its freeze height, so each upgrade block itself (for example `245131382` on pacific-1) belongs to the newer release. IBC is the exception: v6.7 already removed the IBC queries, so only the v6.6.4 node answers them, and only for heights below the v6.7 upgrade. See "Freeze Height" in [node-operations.md](node-operations.md).

## Sei-specific notes

- **Always set `gasPrice ≥ 50 gwei`** in calls submitted via these endpoints; under-priced txs will be rejected by the RPC or evicted from mempool.
- **Cosmos and EVM RPCs are separate.** A `sei1...`-targeted operation needs the Cosmos Tendermint RPC (`rpc.sei-apis.com`); a `0x...`-targeted call needs the EVM RPC (`evm-rpc.sei-apis.com`).
- **Block tags**: `latest`, `pending`, `earliest` are supported; `safe` and `finalized` are not (Sei has instant finality, so `latest` is functionally equivalent to `finalized`).
- **Endpoint freshness**: Sei is a fast-moving project — verify endpoints monthly against [docs.sei.io/learn/rpc-providers](https://docs.sei.io/learn/rpc-providers).
- For agent-driven RPC usage, see [rpc-agent-skills.md](rpc-agent-skills.md) for the canonical 17 RPC skills, retry/backoff patterns, and response-shape expectations.
