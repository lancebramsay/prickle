# Tokenomics

This document describes the economic design of the Hedgehog Den NFT ecosystem: how NFTs are backed, how `$HEDGE` is earned and spent, and how genesis holders shape future releases.

Specific numbers — emission rates, tier thresholds, lock periods — are intentionally omitted. These are parameters for genesis holders to set through governance, not values fixed at launch.

---

## Hedgehog Den NFT collection

### Overview

Each Hedgehog Den NFT is a unique generative hedgehog and a self-sovereign Den license for Open Hedgie. Holding one unlocks the full Den feature set — liabilities, investment portfolio, savings goals, net worth tracking — directly in the browser, with no account or subscription.

NFTs are valid across Ethereum, Arbitrum, Base, and Polygon.

### Tiers

The collection is organized into tiers. Higher tiers require more backing and have longer lock periods, but generate `$HEDGE` at a higher rate. Specific backing amounts, emission rates, and lock durations are set by genesis holders through governance prior to each release.

| Tier | Name | Backing required | Lock period | `$HEDGE` generation |
|---|---|---|---|---|
| 1 | Pebble | Low | Shortest | Base rate |
| 2 | Burrow | Moderate | Medium | Higher |
| 3 | Warren | High | Long | Much higher |
| 4 | Den | Highest | Longest | Highest |

Each subsequent release may introduce new tiers or adjust parameters within existing ones — subject to governance approval by prior release holders.

---

## Backing model

### How backing works

When an NFT is minted, the holder locks a backing asset (ETH, with LP token options planned) into the staking contract. This backing is:

- Keyed to the token ID, not to any wallet address
- Locked for a minimum period determined by the NFT's tier
- Released only when the NFT is burned

Because backing is keyed to the token ID rather than the holder, it travels with the NFT on transfer. Whoever holds the NFT at expiry holds the right to redeem the backing.

### Backing as a market floor

A Tier 4 Den NFT with a large ETH backing and a lock nearing expiry has a rational secondary market floor close to its backing value. As the lock window closes, the NFT price converges toward the redeemable amount. Fresh-minted NFTs with long locks trade at a discount — the buyer accepts the lock in exchange for accumulated `$HEDGE` upside and future emissions.

### Redeeming the backing

`redeem(tokenId)` is available once `block.timestamp >= lockExpiry`. Calling it burns the NFT and transfers the full backing to the caller. This is final and irreversible.

---

## Non-custodial staking

NFTs are never transferred to a staking contract. The holder's wallet retains custody at all times.

The staking contract reads `ownerOf(tokenId)` at claim time to verify ownership. Whoever holds the NFT at the moment of claiming receives the accrued `$HEDGE`. There is no separate staking step — staking begins at mint and is recorded on-chain by the mint transaction's block timestamp.

### Transfers and reward handoff

When an NFT is transferred (sold, gifted, or moved), any `$HEDGE` accrued up to that point is automatically claimed and sent to the outgoing holder before the transfer completes. The incoming holder begins accumulating from the moment of receipt.

This means:
- Sellers always receive earned rewards before relinquishing the NFT
- Buyers accumulate from day one of ownership
- The backing travels with the NFT across all transfers

---

## `$HEDGE` token

`$HEDGE` is a participation token. It has no promoted exchange value and is not designed as a financial instrument. It measures engagement within the Prickle community.

### Emission

`$HEDGE` is earned continuously by NFT holders. The accrual rate is determined by tier and set by governance. Tokens are minted by the staking contract — there is no pre-minted supply.

```
accrued = (current time − last claim time) × emission rate for tier
```

Emission rates for each new NFT release are voted on by holders of prior releases before that collection opens.

### Governance control over emissions

The staking contract exposes a `setEmissionRate(tier, rate)` function callable only by the governance contract. This means the community — not the team — controls how much `$HEDGE` flows from future releases. Genesis holders have strong incentive to set rates that grow the ecosystem without diluting their own rewards.

---

## `$HEDGE` sinks

`$HEDGE` spent in Prickle is burned unless otherwise noted. Sinks are designed to scale with community activity so that burn rate grows alongside emission rate.

### Continuous sinks

These operate daily as the community is active:

**Post boosting**
Spend `$HEDGE` to elevate a Signal, proposal, or idea in Prickle's feed. The more active the community, the more boosting occurs. This is the primary continuous sink.

**Tipping**
Send `$HEDGE` to another member's post or idea to reward a good contribution. A small fee is burned on transfer; the remainder goes to the recipient.

**Charitable giving allocation**
Burn `$HEDGE` to direct a portion of the community fund toward a designated cause. The burn is the vote — no monetary value changes hands.

### Periodic sinks

These occur less frequently but carry larger individual burn amounts:

**Proposal submission**
Submitting a governance proposal requires a `$HEDGE` fee. This is the spam guard — it filters low-effort proposals without requiring any holder to hold a minimum balance for voting.

**Priority mint access**
Before a new collection opens to the public, spend `$HEDGE` to lock a whitelist slot. The `$HEDGE` is burned at reservation time regardless of whether the slot is used.

**Trait rerolls**
Spend `$HEDGE` to reroll the visual attributes of an existing NFT. Cosmetic only — no effect on tier, backing, or emission rate. Provides a sink for holders who want to refine their hedgehog's appearance.

---

## Governance

### Voting power

Voting power is weighted by NFT tier, not by `$HEDGE` balance. This keeps governance in the hands of committed, backed holders rather than token accumulators.

```
Voting weight per NFT:
Pebble  → 1
Burrow  → 5
Warren  → 25
Den     → 100
```

Multiple NFTs stack. A holder with one Den and one Warren holds 125 votes.

`$HEDGE` is not used for voting — only for proposal submission fees. This separation ensures that governance reflects long-term commitment (backing + lock) rather than token accumulation.

### What genesis holders govern

Prior release holders vote on the parameters of each subsequent NFT collection before it opens:

| Parameter | Description |
|---|---|
| Collection size | Total number of NFTs in the release |
| Available tiers | Which tiers are offered in this collection |
| Backing requirements | Minimum ETH (or LP token equivalent) per tier |
| Lock periods | Minimum lock duration per tier |
| Emission rates | `$HEDGE` per day per tier |
| Release timestamp | When minting opens |

A passed vote calls `CollectionFactory.deployCollection(params)` — a permissioned function owned by the governance contract. The team cannot deploy a new collection unilaterally.

### Governance process

1. Any holder with sufficient `$HEDGE` submits a proposal
2. A voting period opens (duration set by governance parameters)
3. NFT holders vote weighted by tier
4. A passed proposal enters a timelock (minimum 48 hours)
5. After the timelock, anyone can execute the proposal on-chain

The timelock gives all holders a window to react before changes take effect.

### Governance over governance

Governance parameters themselves (voting period, quorum, timelock duration, proposal fee) are also governed. Changes to governance require passing the same process they govern.

---

## Phased rollout

| Phase | Scope |
|---|---|
| Genesis release | First NFT collection; emission rates set by the team; governance contract deployed but parameters advisory |
| Governance activation | Voting weight goes live; subsequent releases require community approval |
| Full autonomy | Team removes admin keys; all parameters controlled by governance contract |

The transition from advisory to binding governance happens at a block height announced at launch, giving the community time to organize before it takes effect.

---

**→ Back to:** [README](README.md)
