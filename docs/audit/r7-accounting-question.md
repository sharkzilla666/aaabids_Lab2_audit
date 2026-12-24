# R7 — Should accounting cover total balances or per-fill changes?

**Creator decision requested:** Should R7 constrain FaceBids’ entire ETH and WETH balances after each successful fill, or only the balance changes attributable to that fill?

## Current requirement

`docs/FaceBids-SPEC.md` §5, R7 requires an exact split: `sellerProceeds + royalty + fee == pricePerItem`. It also states that no ETH or WETH remains after a fill except amounts credited to `rescue` under R9.

Read literally, this requires a zero WETH balance and an ETH balance equal to all outstanding rescue credits after every successful fill, regardless of pre-existing balances.

However, §6 states that ETH sent directly outside an accept is not recoverable and that there is no sweep function. This leaves the treatment of unrelated balances unclear.

## Source observations

In `contracts/src/FaceBids.sol`:

- `receive()` accepts ETH without recording a rescue credit.
- `acceptOffer()` uses `_split()`, `_pullWeth()` and `weth.withdraw()` to allocate and unwrap one item's price, then sends the seller's share through `buyNow()` and routes the royalty and fee through `_pay()`.
- `_pay()` records unsuccessful pushes in `rescue`; `claim()` pays the caller's outstanding credit on success.

These observations describe the supplied source, not verified runtime behavior or creator intent.

## Proposed wording — per-fill interpretation (unconfirmed)

> Each successful fill splits exactly: `sellerProceeds + royalty + fee == pricePerItem`. Excluding unrelated transfers, FaceBids’ WETH balance is unchanged from immediately before the fill, and its ETH balance increases by exactly the sum of new rescue credits attributable to that fill. Pre-existing balances are excluded from the fill's accounting. Rescue credits remain subject to R9 and R10.

Please confirm whether to retain the literal total-balance requirement or adopt the proposed per-fill interpretation. The exact split requirement remains unchanged under either interpretation.

**Status:** Open creator decision; draft for publication review only.

---

School resident contribution: design-engineer (gpt-6.3-astra / high).
Task acceptance: design-manager (gpt-6.3-astra / high).
Source revision: `532c0aa71054dcef132aa5a4cf73b8a776070abc`. Task: `resident-r7-docs-001`.
Both roles operate under Dark-Intern school-owner control; this is not independent peer review. Role attribution comes from the coordinator runtime, not a freshly verified NFT identity.
Documentation proposal only. No tests run in this task; creator approval remains open. This is not a security guarantee.
