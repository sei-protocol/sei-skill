---
title: TokenFactory (removed in v6.8.0)
description: Sei's tokenfactory module, which created native factory/ denoms, was removed in v6.8.0. What fails now, what still works for existing factory denoms, and what to use for a new token.
---

# TokenFactory (removed in v6.8.0)

Sei had a tokenfactory module that let any account create a native denom of the form `factory/<creator>/<subdenom>`, mint and burn it, set its metadata, and change its admin. The v6.8 upgrade removed it ([sei-chain#4536](https://github.com/sei-protocol/sei-chain/pull/4536)): its store, params, CLI, query and Msg services, and every CosmWasm binding except `burn_tokens` are gone. Both networks have applied v6.8 (pacific-1 at height `245131382`, atlantic-2 at `282577035`; read them from `/cosmos/upgrade/v1beta1/applied_plan/v6.8` on each network's REST endpoint).

**For a new token, deploy an ERC20** (see [contracts/tokens.md](../contracts/tokens.md)). It works in EVM wallets directly, with no pointer.

## What fails now

- **Every tokenfactory transaction.** `seid tx tokenfactory` (`create-denom`, `update-denom`, `mint`, `burn`, `change-admin`, `set-denom-metadata`) no longer exists. The messages still decode so historical blocks replay, but a new `MsgCreateDenom`, `MsgUpdateDenom`, `MsgMint`, `MsgBurn`, `MsgChangeAdmin`, or `MsgSetDenomMetadata` fails validation with `tokenfactory module is deprecated` before any fee is charged.
- **Every tokenfactory query.** `seid q tokenfactory` (`params`, `denom-authority-metadata`, `denoms-from-creator`) no longer exists, and a v6.8 node answers store queries for it with `no such store: tokenfactory` at every height. Tokenfactory state from before the upgrade is served by frozen nodes: v6.7.5 for heights from the v6.7 upgrade height up to (not including) the v6.8 upgrade height, v6.6.4 for heights below the v6.7 upgrade height. See "Freeze Height" in [node-operations.md](../ecosystem/node-operations.md).
- **A new ERC20 pointer for a denom.** Pointer creation was retired in v6.8.0 as well; see [overview.md](overview.md).

## What still works for existing factory denoms

- **Balances.** A `factory/` denom is an ordinary bank balance. Holders can still send it (`seid tx bank send`), and the Bank precompile reports it.
- **Existing pointers.** An ERC20 pointer registered before v6.8.0 keeps working. Find it with `seid q evm pointer NATIVE <denom>` or the PointerView precompile; an unregistered denom returns `exists = false`:

  ```typescript
  const [pointerAddress, version, exists] = await pointerView.getNativePointer(
    "factory/sei1abc.../MYTOKEN"
  );
  ```

- **Contract burns.** A CosmWasm contract that issued a denom can still burn it with the `burn_tokens` custom message ([sei-chain#4549](https://github.com/sei-protocol/sei-chain/pull/4549)). It burns from the calling contract's own balance and accepts only `factory/<contract>/<subdenom>` denoms whose `<contract>` is the caller; any other denom fails with `<denom> was not created by <contract>`.
