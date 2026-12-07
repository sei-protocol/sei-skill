---
title: Pointer Contracts
description: How Sei's pointer contracts make one asset visible to both EVM and Cosmos wallets, how to look up existing pointers, and why no new pointers can be created since v6.8.0.
---

# Pointer Contracts

## What Problem They Solve

EVM wallets (MetaMask, Rabby) can only see ERC20/ERC721 tokens. Cosmos wallets (Compass, Keplr) can only see native and CW20/CW721 tokens. Without pointer contracts, the same underlying asset would be invisible to half of Sei's users.

**Pointer contracts make a single token visible in both ecosystems.**

When an ERC20 token has a registered pointer, it gets a corresponding CW20 interface on the Cosmos side. When a native Sei token has a registered pointer, it gets an ERC20 address that MetaMask can display and interact with.

## Pointer creation is retired (v6.8.0)

No new pointer of any kind can be created on Sei since v6.8.0. Existing pointers keep working, and you can still look them up (below).

- The Pointer precompile (`0x000000000000000000000000000000000000100B`) stays registered, but every call to `addNativePointer`, `addCW20Pointer`, `addCW721Pointer`, or `addCW1155Pointer` reverts with `pointer precompile is retired; EVM pointer creation is disabled` ([sei-chain#4230](https://github.com/sei-protocol/sei-chain/pull/4230)).
- `seid tx evm register-evm-pointer`, `register-cw-pointer`, and `add-erc-native-pointer` are gone from `seid`.
- CosmWasm wrappers for EVM tokens are retired too: `MsgRegisterPointer` fails with `MsgRegisterPointer is deprecated` ([sei-chain#4198](https://github.com/sei-protocol/sei-chain/pull/4198)).
- Pointer governance proposals fail with `pointer governance proposals are deprecated`.

For a new token, deploy an ERC20/ERC721/ERC1155 directly. A CW20/CW721 or native denom that has no pointer by now will not get one.

## Pointer Types

Each original asset has at most one pointer of each type. `seid q evm pointer` looks up every type below; the PointerView precompile covers only `NATIVE`, `CW20`, `CW721`, and `CW1155`:

| From | To | Pointer Type |
|---|---|---|
| CW20 contract | ERC20 pointer | `CW20` |
| CW721 contract | ERC721 pointer | `CW721` |
| CW1155 contract | ERC1155 pointer | `CW1155` |
| Native denom (e.g., factory/...) | ERC20 pointer | `NATIVE` |
| ERC20 contract | CW20 pointer | `ERC20` |
| ERC721 contract | CW721 pointer | `ERC721` |
| ERC1155 contract | CW1155 pointer | `ERC1155` |

## Querying Existing Pointers

### Via CLI

```bash
# Query if a CW20 has a pointer
seid q evm pointer CW20 <CW20_CONTRACT_ADDRESS> \
  --node https://rpc-testnet.sei-apis.com

# Query if a native denom has an ERC20 pointer
seid q evm pointer NATIVE <DENOM> \
  --node https://rpc-testnet.sei-apis.com

# Query if an ERC20 has a CW20 pointer
seid q evm pointer ERC20 <ERC20_ADDRESS> \
  --node https://rpc-testnet.sei-apis.com
```

### Via PointerView Precompile

PointerView (`0x000000000000000000000000000000000000100A`) has `getNativePointer`, `getCW20Pointer`, `getCW721Pointer`, and `getCW1155Pointer`. Each takes the denom or `sei1...` contract address and returns `(address addr, uint16 version, bool exists)`; an unregistered asset returns `exists = false` instead of reverting.

```typescript
import { POINTERVIEW_PRECOMPILE_ADDRESS, POINTERVIEW_PRECOMPILE_ABI } from '@sei-js/precompiles';

const pointerView = new ethers.Contract(
  POINTERVIEW_PRECOMPILE_ADDRESS,
  POINTERVIEW_PRECOMPILE_ABI,
  provider
);

// Check if a native denom has an ERC20 pointer
const [pointerAddress, version, exists] = await pointerView.getNativePointer("usei");
if (exists) {
  console.log("USEI is accessible as ERC20 at:", pointerAddress);
} else {
  console.log("No ERC20 pointer registered for usei");
}

// Check if a CW20 has an ERC20 pointer
const [cwPointer, cwVersion, cwExists] = await pointerView.getCW20Pointer("sei1cw20contract...");
```

## How Pointer Contracts Work in Practice

When a user with MetaMask sends an ERC20 pointer token to someone:

1. User calls `transfer()` on the ERC20 pointer contract (standard ERC20)
2. The pointer contract translates this into a native token transfer on the Cosmos side
3. The recipient's Cosmos wallet balance updates
4. Both wallets see the same total supply — no minting occurs

When a user with Compass (Cosmos) sends a CW20 pointer token to an EVM address:

1. User calls `execute` on the CW20 pointer contract (standard CW20)
2. The pointer contract translates to an EVM token transfer
3. The EVM wallet balance updates

**The underlying token is the same** — the pointer is just a translation layer, not a bridge that locks/mints.

## Important Notes

- **One pointer per asset and type** — an asset that already has a pointer keeps that one canonical address
- **Pointer is canonical** — the registered pointer is the official EVM interface; users should not use unregistered wrappers
- **CosmWasm deprecated** — per SIP-3, CW20/CW721 token creation is deprecated, and v6.8.0 removed tokenfactory and pointer creation; deploy new tokens as ERC20/ERC721/ERC1155
