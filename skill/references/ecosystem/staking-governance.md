---
title: Staking and Governance on Sei
description: Delegated proof-of-stake on Sei — delegation, unbonding, redelegation, rewards, and on-chain governance via CLI, Staking precompile, and Governance precompile.
---

# Staking and Governance on Sei

## Staking Overview

Sei uses **delegated proof-of-stake (dPoS)**:
- Token holders delegate to validators, who sign blocks
- Delegators earn proportional rewards from gas fees and genesis unlocks
- **No slashing of funds** — jailed validators lose rewards but not stake
- Unbonding period: **7 days**, set by [SIP-7](https://github.com/sei-protocol/sips/blob/main/sips/sip-7.md) through [Proposal 131](https://seistream.app/proposals/131) on November 30, 2026. It was 21 days before. Undelegations and redelegations created before Proposal 131 took effect still complete after 21 days, so read each entry's completion time from the chain instead of computing it

---

## Delegation via CLI

```bash
# Delegate to a validator
seid tx staking delegate <VALIDATOR_ADDRESS> 1000000usei \
  --from mykey \
  --chain-id pacific-1 \
  --node https://rpc.sei-apis.com \
  --fees 20000usei

# Example: delegate 1 SEI (1_000_000 usei)
seid tx staking delegate sei1valoper...abc 1000000usei \
  --from mykey --chain-id pacific-1

# Query your delegation
seid q staking delegation $(seid keys show mykey -a) sei1valoper...abc \
  --node https://rpc.sei-apis.com

# Query all delegations for your address
seid q staking delegations $(seid keys show mykey -a) \
  --node https://rpc.sei-apis.com
```

## Undelegation (Unbonding)

```bash
# Undelegate — starts 7-day unbonding period
seid tx staking unbond <VALIDATOR_ADDRESS> 500000usei \
  --from mykey \
  --chain-id pacific-1 \
  --node https://rpc.sei-apis.com \
  --fees 20000usei

# Check unbonding progress
seid q staking unbonding-delegation $(seid keys show mykey -a) sei1valoper...abc \
  --node https://rpc.sei-apis.com
```

**During unbonding**:
- Tokens are locked (not earning rewards, not transferable)
- After 7 days they return to your wallet automatically

## Redelegation

Move stake between validators instantly without waiting for unbonding.

```bash
seid tx staking redelegate <SRC_VALIDATOR> <DST_VALIDATOR> 500000usei \
  --from mykey \
  --chain-id pacific-1 \
  --node https://rpc.sei-apis.com \
  --fees 20000usei
```

**Redelegation rules**:
- Instant move — no unbonding wait
- You cannot redelegate out of the destination validator until the incoming redelegation's on-chain completion time passes (7 days for new redelegations)
- Max 7 redelegations in progress per delegator, for each source and destination validator pair

---

## Staking Rewards

```bash
# Query pending rewards
seid q distribution rewards $(seid keys show mykey -a) \
  --node https://rpc.sei-apis.com

# Withdraw all rewards from all validators
seid tx distribution withdraw-all-rewards \
  --from mykey \
  --chain-id pacific-1 \
  --node https://rpc.sei-apis.com \
  --fees 20000usei

# Withdraw from a specific validator
seid tx distribution withdraw-rewards <VALIDATOR_ADDRESS> \
  --from mykey \
  --chain-id pacific-1 \
  --node https://rpc.sei-apis.com \
  --fees 20000usei
```

---

## Staking via EVM (Precompile)

See [`precompiles/staking-distribution.md`](../precompiles/staking-distribution.md) for full examples. Quick reference:

```solidity
import { STAKING_PRECOMPILE_ADDRESS, STAKING_PRECOMPILE_ABI } from '@sei-js/precompiles';

// Delegate: takes ETH value in wei
STAKING(0x1005).delegate{value: amount}(validatorAddress);

// Undelegate: amount in usei (6 decimals), not wei
STAKING(0x1005).undelegate(validatorAddress, amountInUsei);

// Claim the caller's rewards from one validator
DISTRIBUTION(0x1007).withdrawDelegationRewards(validatorAddress);
```

**Critical**: `delegate` is `payable` (send wei). `undelegate`/`redelegate` take amounts in **usei** (1 SEI = 1,000,000 usei).

---

## Governance

### Parameters

| Parameter | Mainnet | Testnet |
|---|---|---|
| Min deposit | 3,500 SEI | 10 SEI |
| Min expedited deposit | 7,000 SEI | 20 SEI |
| Deposit period | 2 days | — |
| Voting period | 3 days | 12 hours |
| Expedited voting period | 24 hours | 6 hours |
| Quorum | 33.4% | — |
| Expedited quorum | 66.7% | — |
| Approval threshold | 50% | — |
| Expedited threshold | 66.7% | — |
| Veto threshold | 33.4% | — |

### Voting

A proposal **passes** when:
- Quorum met (≥33.4% of bonded tokens voted)
- Approval > 50% (excluding abstain)
- NoWithVeto < 33.4%

A proposal is **vetoed** if NoWithVeto ≥ 33.4%, regardless of Yes votes.

---

## Submitting Proposals via CLI

### Text Proposal

```bash
seid tx gov submit-proposal \
  --title "My Proposal" \
  --description "Detailed description..." \
  --type Text \
  --deposit 3500000000usei \
  --from mykey \
  --chain-id pacific-1 \
  --node https://rpc.sei-apis.com \
  --fees 20000usei
```

### Parameter Change Proposal

```bash
# proposal.json
cat > proposal.json << 'EOF'
{
  "title": "Update Max Validators",
  "description": "Increase max validators from 100 to 125",
  "changes": [
    {
      "subspace": "staking",
      "key": "MaxValidators",
      "value": 125
    }
  ],
  "deposit": "3500000000usei"
}
EOF

# param-change reads the deposit from the JSON file; it has no --deposit flag
seid tx gov submit-proposal param-change proposal.json \
  --from mykey \
  --chain-id pacific-1 \
  --node https://rpc.sei-apis.com \
  --fees 20000usei
```

#### Driving the SC memiavl→flatkv migration (`migration` subspace)

Since v6.7.0 ([sei-chain#3650](https://github.com/sei-protocol/sei-chain/pull/3650)) the per-block state-commit (SC) migration rate is an on-chain governance param, **not** an `app.toml` config. The former `state-commit.sc-keys-to-migrate-per-block` field was removed; the rate now lives in the `migration` subspace under key `NumKeysToMigratePerBlock` and is raised via a `ParameterChangeProposal`.

- Default is `0` (migration **paused**); valid range is `0`–`1000000` — larger values fail the parameter's validation (`NumKeysToMigratePerBlock must be <= 1000000`).
- Every validator reads the param in `BeginBlock`, so all nodes drain at the identical rate once it passes — a per-node config would diverge the AppHash.
- The value is a **string** in the proposal JSON (e.g. `"12345"`).

```bash
# migration_param_change_proposal.json
cat > migration_param_change_proposal.json << 'EOF'
{
  "title": "Update Migration Batch Size",
  "description": "Set NumKeysToMigratePerBlock to 12345 to drive the SC memiavl->flatkv migration",
  "changes": [
    {
      "subspace": "migration",
      "key": "NumKeysToMigratePerBlock",
      "value": "12345"
    }
  ],
  "deposit": "3500000000usei",
  "is_expedited": false
}
EOF

seid tx gov submit-proposal param-change migration_param_change_proposal.json \
  --from mykey \
  --chain-id pacific-1 \
  --node https://rpc.sei-apis.com \
  --fees 20000usei
```

Query the current value (defaults to `0` until a proposal raises it):

```bash
seid q params subspace migration NumKeysToMigratePerBlock --output json \
  | jq -r .value | tr -d '"'
```

**Operator notes:**
- A node only follows the governance-driven migration when running in **auto** write mode. As of v6.7.0, `state-commit.sc-write-mode-enable-auto` defaults to `true` (it is not written into `app.toml` unless you add it), which forces auto and ignores any explicit `sc-write-mode`. In auto the effective mode comes from the on-disk migration state, advanced by `NumKeysToMigratePerBlock`, so no `app.toml` edit is needed when governance starts the migration.
- To pin an explicit `sc-write-mode` (e.g. `memiavl_only`, `flatkv_only`, `evm_migrated`) you must also set `sc-write-mode-enable-auto = false`; only then is `sc-write-mode` honored. A pinned node does not take part in the governance-driven migration and diverges from the network once the chain migrates.

### Software Upgrade Proposal

```bash
seid tx gov submit-proposal software-upgrade v5.9.0 \
  --upgrade-height 20000000 \
  --upgrade-info "https://github.com/sei-protocol/sei-chain/releases/v5.9.0" \
  --title "Sei v5.9.0 Upgrade" \
  --description "Performance improvements and bug fixes" \
  --deposit 3500000000usei \
  --from mykey \
  --chain-id pacific-1 \
  --node https://rpc.sei-apis.com \
  --fees 20000usei
```

### Expedited Proposal (Fast-Track)



> **App-hash-breaking upgrades delete state (e.g. v6.8).** The v6.8 upgrade removes the `oracle` module and **deletes its store** at the upgrade height via `StoreUpgrades.Deleted`, also removing the oracle module version from the version map. This is app-hash breaking at the plan height. Operational consequences a software-upgrade proposal implies:
> - Unupgraded (v6.7) binaries **halt** at the plan height instead of producing a divergent block.
> - A v6.7 binary **cannot reopen** a database already migrated by v6.8 — it panics on the missing oracle store. Downgrade past v6.8 is impossible once migration has run; back up data before upgrading.
> - After v6.8, oracle commands are gone (`seid q oracle ...` returns `unknown command "oracle"`) and store queries for oracle return `no such store: oracle`. Only oracle `Msg` types remain decodable so historical blocks still trace; oracle transactions submitted after the upgrade are rejected **without charging a fee** (`ErrDeprecated`).


```bash
seid tx gov submit-proposal software-upgrade emergency-patch \
  --upgrade-height 20100000 \
  --upgrade-info "https://github.com/sei-protocol/sei-chain/releases/emergency-patch" \
  --title "Emergency Security Patch" \
  --description "Critical security fix" \
  --deposit 7000000000usei \    # doubled deposit required
  --expedited \
  --from mykey \
  --chain-id pacific-1 \
  --fees 20000usei
```

---

## Voting on Proposals

```bash
# Vote options: yes | no | abstain | no_with_veto
seid tx gov vote 42 yes \
  --from mykey \
  --chain-id pacific-1 \
  --node https://rpc.sei-apis.com \
  --fees 20000usei

# Weighted vote (split voting power)
seid tx gov weighted-vote 42 "yes=0.6,no=0.4" \
  --from mykey \
  --chain-id pacific-1 \
  --fees 20000usei
```

## Querying Proposals

```bash
# All proposals
seid q gov proposals --node https://rpc.sei-apis.com

# Active proposals only
seid q gov proposals --status voting_period --node https://rpc.sei-apis.com

# Specific proposal
seid q gov proposal 42 --node https://rpc.sei-apis.com

# Vote tally
seid q gov tally 42 --node https://rpc.sei-apis.com

# All votes on a proposal
seid q gov votes 42 --node https://rpc.sei-apis.com
```

---

## Governance via EVM (Precompile)

See [`precompiles/governance.md`](../precompiles/governance.md) for full examples.

```solidity
// Vote on proposal ID 42
GOVERNANCE(0x1006).vote(42, 1);  // 1=Yes, 2=Abstain, 3=No, 4=NoWithVeto

// Weighted vote: weights must sum to "1.0"
GOVERNANCE(0x1006).voteWeighted(42, [
    { option: 1, weight: "0.7" },  // 70% Yes
    { option: 3, weight: "0.3" }   // 30% No
]);

// Add deposit
GOVERNANCE(0x1006).deposit(42);  // send SEI value with the call
```

---

## Validator List and Querying

```bash
# All active validators sorted by voting power
seid q staking validators --status bonded --node https://rpc.sei-apis.com

# Single validator details
seid q staking validator sei1valoper...abc --node https://rpc.sei-apis.com

# Delegations to a specific validator
seid q staking delegations-to sei1valoper...abc --node https://rpc.sei-apis.com
```
