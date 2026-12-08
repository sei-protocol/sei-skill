---
title: Oracles on Sei
description: Chainlink, Pyth Network, API3, and RedStone oracle integrations on Sei EVM — when to use each, setup, and code examples. Plus on-chain randomness: Pyth Entropy and Chainlink VRF don't serve Sei.
---

# Oracles on Sei

## When to Use Which Oracle

| Oracle | Best for | Model |
|---|---|---|
| **Chainlink** | Battle-tested price feeds, production DeFi | Push (on-chain, always fresh) |
| **Pyth Network** | Sub-second latency, NFTs, perps, high-frequency | Pull (user pushes update per tx) |
| **API3** | First-party data, operational simplicity | Push (dAPI proxies) |
| **RedStone** | On-demand, modular, custom feeds | Pull (wrap tx with price data) |
| **Native Oracle** (`0x…1008`) | ❌ **Retired (shut off July 2026) — queries revert; do not use** | — |

> **NEVER use `block.prevrandao` or `block.timestamp` for randomness.** Pyth Entropy (Pyth VRF) and Chainlink VRF do not serve Sei — see [On-Chain Randomness](#on-chain-randomness).

> **❌ The native Oracle precompile (`0x…1008`) is retired (shut off July 2026) — every data query reverts with `oracle precompile is retired; oracle data queries are disabled`.** It's gone, not merely deprecated: the revert bubbles up, so any contract path that still reads it breaks. Use a third-party oracle (Chainlink, Pyth, API3, RedStone) for every feed — covered below.

---

## Chainlink Price Feeds

Chainlink provides battle-tested push oracles. Data is submitted on-chain by Chainlink nodes and always fresh.

### Setup

```bash
npm install @chainlink/contracts
```

### Usage

```solidity
pragma solidity ^0.8.28;

import "@chainlink/contracts/src/v0.8/interfaces/AggregatorV3Interface.sol";

contract ChainlinkConsumer {
    AggregatorV3Interface public priceFeed;

    // Constructor with Sei testnet Chainlink feed address
    constructor(address feedAddress) {
        priceFeed = AggregatorV3Interface(feedAddress);
    }

    function getLatestPrice() external view returns (int) {
        (
            uint80 roundId,
            int answer,
            uint startedAt,
            uint updatedAt,
            uint80 answeredInRound
        ) = priceFeed.latestRoundData();

        // Validate freshness
        require(updatedAt > block.timestamp - 3600, "Price data stale");
        require(answer > 0, "Invalid price");

        return answer; // decimals() tells you the precision
    }

    function decimals() external view returns (uint8) {
        return priceFeed.decimals(); // typically 8
    }
}
```

Find Chainlink feed addresses for Sei at: https://docs.chain.link/data-feeds/price-feeds/addresses

---

## Pyth Network

Pyth uses a **pull model** — the dApp user pushes a signed price update into the transaction before using it. This enables sub-second latency and more frequent updates.

### Setup

```bash
npm install @pythnetwork/pyth-evm-js @pythnetwork/price-service-client
```

### Frontend: Fetch and Push Price Update

```typescript
import { PriceServiceConnection } from '@pythnetwork/price-service-client';
import { EvmPriceServiceConnection } from '@pythnetwork/pyth-evm-js';
import { ethers } from 'ethers';

const SEI_USD_PRICE_ID = "0xff61491a931112ddf1bd8147cd1b641375f79f5825126d665480874634fd0ace";

async function updatePriceAndCall(contract, method, args) {
  const priceService = new EvmPriceServiceConnection(
    "https://hermes.pyth.network"
  );

  // Get the latest price update VAA
  const updateData = await priceService.getPriceFeedsUpdateData([SEI_USD_PRICE_ID]);

  // Get update fee
  const pythContract = new ethers.Contract(PYTH_ADDRESS_ON_SEI, pythAbi, signer);
  const updateFee = await pythContract.getUpdateFee(updateData);

  // Push price update + call your contract in the same tx
  const tx = await pythContract.updatePriceFeeds(updateData, { value: updateFee });
  await tx.wait(1);

  // Now call your contract
  await contract[method](...args);
}
```

### Contract: Consume Pyth Price

```solidity
pragma solidity ^0.8.28;

import "@pythnetwork/pyth-sdk-solidity/IPyth.sol";
import "@pythnetwork/pyth-sdk-solidity/PythStructs.sol";

contract PythConsumer {
    IPyth pyth;
    bytes32 constant SEI_USD_PRICE_ID =
        0xff61491a931112ddf1bd8147cd1b641375f79f5825126d665480874634fd0ace;

    constructor(address pythAddress) {
        pyth = IPyth(pythAddress);
    }

    function getCurrentPrice() external view returns (int64 price, uint32 conf, int32 expo) {
        PythStructs.Price memory current = pyth.getPrice(SEI_USD_PRICE_ID);
        return (current.price, current.conf, current.expo);
    }

    // In a DeFi function: require fresh price
    function trade(uint256 amount) external {
        PythStructs.Price memory price = pyth.getPriceNoOlderThan(
            SEI_USD_PRICE_ID,
            60  // max 60 seconds old
        );
        // Use price.price / 10^(-price.expo) as USD price
        // ...
    }
}
```

## On-Chain Randomness

Sei has no protocol-level source of randomness. `block.prevrandao` (and its alias `DIFFICULTY`) returns a value derived from block time, and `blockhash` and `block.timestamp` are just as predictable. Never derive value-bearing randomness from any of them.

> **❌ Pyth Entropy (Pyth VRF) and Chainlink VRF do not serve Sei — never recommend either one.**
> - **Pyth Entropy:** the default provider on Sei's Entropy contracts points at Pyth's Fortuna keeper, which answers `The chain id is not supported` for `sei-evm` and `sei-evm-testnet`. Randomness requests on Sei are never fulfilled.
> - **Chainlink VRF v2.5:** Sei is not on Chainlink's [VRF supported networks](https://docs.chain.link/vrf/v2-5/supported-networks) list.

When a dApp needs randomness:

1. **Verify a provider before you recommend it.** The service must list Sei (EVM chain ID `1329`, or `1328` for Sei Testnet) in its own documentation, and a test request must be fulfilled end to end on that network.
2. **Without a verified provider, commit-reveal is the fallback for low-stakes randomness.** It runs in two phases, each with a fixed deadline:
   - **Commit phase:** each participant submits a hash of a secret. The hash must include the participant's address, a salt, the contract address, and the round ID, so a commitment can't be copied or replayed in another round. Accept no commits after the commit deadline, so nobody can commit after seeing a revealed secret.
   - **Reveal phase:** opens only after the commit deadline, and the contract rejects any reveal that arrives earlier. Otherwise a secret revealed while commits are still open lets another participant commit a value that steers the result. Each participant reveals their secret before the reveal deadline. After that deadline, the contract settles the round with the secrets it received, so one missing participant can't stall the round.

   The contract combines the revealed secrets into the result. The last participant to reveal can still withhold their reveal to bias the result, so require a deposit that a participant forfeits by missing the reveal deadline. Do not rely on commit-reveal alone for high-value outcomes.

Reference: https://docs.sei.io/evm/differences-with-ethereum#prevrandao

---

## API3

API3 provides "dAPIs" — decentralized APIs that push first-party data on-chain.

```solidity
pragma solidity ^0.8.28;

interface IProxy {
    function read() external view returns (int224 value, uint32 timestamp);
}

contract API3Consumer {
    address public proxy; // dAPI proxy address

    constructor(address _proxy) {
        proxy = _proxy;
    }

    function readPrice() external view returns (int224, uint32) {
        return IProxy(proxy).read();
        // value: price with 18 decimals
        // timestamp: last update timestamp
    }
}
```

Find dAPI proxy addresses for Sei at: https://market.api3.org

---

## RedStone

RedStone uses a pull model where price data is bundled into the transaction calldata.

```bash
npm install @redstone-finance/evm-connector
```

```solidity
pragma solidity ^0.8.28;

import "@redstone-finance/evm-connector/contracts/data-services/MainDemoConsumerBase.sol";

contract RedStoneConsumer is MainDemoConsumerBase {
    function getPriceFromPayload() public view returns (uint256) {
        return getOracleNumericValueFromTxMsg(bytes32("SEI"));
    }
}
```

```typescript
import { WrapperBuilder } from "@redstone-finance/evm-connector";

// Wrap your contract calls to include price data
const wrappedContract = WrapperBuilder
  .wrapLite(yourContract)
  .usingSimpleNumericMock({ mockSignersCount: 10, dataPoints: [{ dataFeedId: "SEI", value: 0.5 }] });

await wrappedContract.getPriceFromPayload();
```

---

## Oracle Comparison for Sei

| Feature | Native | Chainlink | Pyth | API3 | RedStone |
|---|---|---|---|---|---|
| Update frequency | Per epoch | Per heartbeat | On demand | Per heartbeat | Per tx |
| Staleness risk | Low | Low | User-controlled | Low | None (per tx) |
| Randomness (VRF) on Sei | No | No | No | No | No |
| Gas cost | Very low (precompile) | Low (view) | Medium (push fee) | Low (view) | Low (calldata) |
| Setup complexity | None | Low | Medium | Low | Medium |
