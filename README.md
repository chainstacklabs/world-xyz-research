# How World works

Independent technical research on **World** (world.xyz) — the Solana prediction market —
reversed from the deployed programs, on-chain state, and DFlow routing.

> **Mainnet.** World is live on Solana mainnet-beta (launch 2026-07-01; on-chain
> activity from 2026-06-20). Not affiliated with World, world.xyz, Phantom, DFlow, or
> Bridge. Every claim here is reproducible from RPC and cryptographically-verified
> Anchor discriminators; World's / Phantom's own messaging is treated as a claim to verify,
> not ground truth. No warranty.

**Also by Chainstack** — [how to place limit orders on World prediction markets](https://github.com/chainstacklabs/world-xyz-limit-orders).

## What World is

World is a prediction market built into the Phantom wallet and world.xyz: you bet on
event outcomes — a football match, BTC up or down in the next 15 minutes — by buying a
token that pays out $1 if you're right and $0 if you're wrong. Positions sit in your own
wallet as ordinary Solana tokens, and payouts settle in **CASH**, a dollar stablecoin
issued by Bridge (Stripe's stablecoin arm).

It is not one program but a composed system: World's own market program (**prediCt**)
holds the collateral and mints outcome tokens; **market makers** (JanusFI, BisonFI, Tri3NG) quote
prices and provide liquidity; the **DFlow** router connects your wallet to the makers; and
CASH is the money layer underneath. Who controls which piece, and what that means for
your position, is set out in [Who controls what](#who-controls-what).

## How a bet works

Every market is a pair of tokens: **YES** and **NO**. The program mints them only as
equal pairs — lock 1 CASH, get 1 YES + 1 NO (a *complete set*) — and burns them the same
way. At resolution a winning token redeems for exactly 1 CASH; the losing one goes to
zero. That's the whole on-chain protocol: an exact, fee-free vault with no pricing math
in it. Since 26 November 2026 the program mints sets only for the market makers; anyone
holding both tokens can still redeem them on most markets.

Prices come from the market makers. When you buy, your CASH goes through DFlow to a
maker, which either mints a complete set, hands you the side you bet on and keeps the
other, or sells you that side from its own inventory; one fill can combine both.
The price you pay is the market's probability for your outcome — 0.25 CASH per YES token
means the market says 25%. The maker prices the two sides to sum slightly above $1; that
gap is its fee. **The size of that take is not fixed** — it is a per-fill parameter set
by whoever builds the transaction, and has been observed from ~0% to over 10% of the stake;
see [the fee note](docs/reference.md#worked-trade-decode-price-and-fee).

You are not locked in until resolution — outcome tokens are ordinary tokens with a
continuous maker on the other side, so you can sell back to CASH anytime. The wallet's
cash-out flow pays the sell's proceeds to an account outside your wallet — self-custody
ends at that boundary. When the market resolves, World's operator pushes the payout to
winners automatically; there is no claim step.

If the model sounds like Polymarket, that's because it mechanically is — with different
liquidity and resolution choices:

| | **World** | **Polymarket** |
|---|---|---|
| Outcome tokens | Solana Token-2022 YES/NO pairs | Ethereum ERC-1155 YES/NO (Gnosis CTF) |
| Collateral | CASH (Bridge/Stripe stablecoin) | USDC |
| Price formation | market maker quotes, mints sets on demand | order book (off-chain book, on-chain settle) |
| Trading fee | variable, integrator-set; ~0% to over 10% of stake observed | 0% trading fee (historically) |
| Sell / early exit | yes — swap back to CASH anytime | yes — sell on the book anytime |
| Payout | operator pushes CASH to winners | claim/redeem yourself |
| Resolution | single operator key, no on-chain oracle | UMA optimistic oracle with dispute window |

The full trade decode — real transaction, price and fee math to the raw unit — is in
[`docs/reference.md`](docs/reference.md#worked-trade-decode-price-and-fee).

## Who controls what

- **One automated operator key runs every market's lifecycle** — it creates the market,
  declares the winner, pays the winners, and closes the market down. Resolution is a
  2-byte value that key writes; the instruction carries no oracle account, price feed, or
  proof. World's Chainlink integration (Data Streams + CRE) operates off-chain and feeds
  this key — the chain cannot tell whether an outcome came from Chainlink or from anyone
  else holding the key. There is no dispute window or refund instruction.
- **prediCt and JanusFI share one upgrade key.** One key can rewrite both the market rules
  and JanusFI's pricing. BisonFI and Tri3NG
  have their own upgrade keys; DFlow is third-party infrastructure.
- **Every program in the path is upgradeable.** None is immutable. The 2026-11-26 `prediCt`
  upgrade, for example, limited `split`, the instruction that mints outcome tokens, to the
  market makers.
- **Outcome tokens carry a permanent delegate.** Each market's token pair carries a
  *permanent delegate* — the standard Token-2022 mechanism World uses to burn the losing
  side at settlement. The same power means the protocol authority can move or destroy
  positions.
- **CASH belongs to Bridge, not World.** The issuer holds freeze and clawback authority
  over every CASH account, independent of anything World does.

Full analysis, including how World's setup maps to Chainlink's documented integration
patterns, in [`docs/trust-model.md`](docs/trust-model.md).

## Risks

- Outcome integrity rests on one operator key and World's off-chain pipeline — treat it
  as counterparty risk and size positions accordingly.
- Program upgrades can change market rules or maker pricing at any time.
- Positions can be seized or burned by the protocol authority (inherent to settlement).
- CASH collateral can be frozen or clawed back by its issuer.
- A misresolved market has no on-chain recourse.

Severity and mitigations in the [risk table](docs/trust-model.md#risk-summary).

## How World has changed

| When | Change | For a builder |
|---|---|---|
| 2026-07-01 | Launch. Quotes only through DFlow's API, which needs a key | Scripts could mint (`split`) and redeem (`merge`) sets, but not get quotes |
| By 2026-09-11 | World's web app ships; its quote server answers anyone | Scripts could quote, trade, mint and redeem |
| October 2026 | The quote server answers only World's web app (Cloudflare Turnstile) | No quotes or one-sided trades from scripts; the market catalog stays readable |
| 2026-11-26 | `prediCt` upgrade: `split` only for World's market makers | Only the makers can mint YES + NO; `merge` stays open on markets that hold their own vault |
| December 2026 (first seen) | Some markets share one CASH vault through a [Group](docs/reference.md#group-account): 36% of all markets on 2026-12-30, and 78% of the long-dated ones | `merge` fails on those markets |

Trading in World's app works as before. Reading state, and holding or moving tokens, stay
open to everyone.

## On-chain vs backend: what each surface can do

A World action is usually not one call — it spans two surfaces. The **on-chain programs**
hold the money and enforce the rules; **off-chain backends** decide what markets exist,
what a trade is worth, and when to resolve, then hand the user a transaction to sign.

**Buying is the clearest case.** It is two steps, and World and its makers control both:

1. **Off-chain.** The app asks an order server for a quote. DFlow picks a market maker, which sets the price and the fee and returns a *fully built
   transaction*. World's own `aggregator-api-proxy.world-xyz.workers.dev/order` serves these
   quotes only to its web app: the app passes a Cloudflare Turnstile browser check and sends
   the token as a bearer header; without it every path returns an empty `404`. DFlow's own
   `quote-api.dflow.net` needs an API key.
2. **On-chain.** The user signs and submits that transaction. It routes through the maker
   into `prediCt.split`, which mints a complete set and hands over one leg. Since the
   2026-11-26 upgrade, `split` accepts only the market makers: called from an ordinary
   wallet it fails with `Unauthorized`.

So the price, the market catalog and the minting of outcome tokens are all decided by
World and its makers. What any holder can still do directly is redeem: `merge` burns a
YES + NO pair back into exactly 1 CASH, with no maker and no API key, on markets that hold
their own CASH vault ([`selfserve/`](selfserve/)).

### On-chain — the programs

Who calls each instruction on mainnet. Details in [`docs/reference.md`](docs/reference.md).

| Action | Instruction | Who can call | Off-chain half |
|---|---|---|---|
| **Buy** (mint set, take one leg) | maker CPI → `split` | market makers only (since 2026-11-26) | DFlow `/order` builds the tx + maker quote |
| **Sell / exit early** | swap → `merge` / transfer | anyone | DFlow `/order` (reverse) |
| **Merge directly** | `merge` | **any holder** of both legs, on markets that hold their own CASH vault — 1.0 basis | none — pure on-chain, bypasses the spread |
| **Split directly** | `split` | refused for ordinary wallets since 2026-11-26 (`Unauthorized`) | — |
| **Hold / transfer positions** | Token-2022 transfer | anyone — but the per-market permanent delegate can seize | none |
| **Create a market** | `initialize_market` | operator key only | World's off-chain automation triggers it |
| **Resolve** | `determine_outcome` | operator key only | Chainlink Data Streams + CRE compute the outcome off-chain |
| **Pay winners** | `redeem_outcome_for_user` | operator (pushed to you) | operator's automation triggers it |
| **Close a market** | `close_market` | operator key only | operator's automation triggers it |
| **Read any state** | `getAccountInfo` / `getProgramAccounts` | anyone | backends index a subset |

### Off-chain — the backends

What runs off-chain, and what's reachable. Endpoint detail and reproduce steps
in [`docs/reference.md`](docs/reference.md#off-chain-surfaces). Verified 2026-12-09; market catalog
re-checked 2026-12-30.

| Surface | Host | Role | Access |
|---|---|---|---|
| World frontend | `world.xyz` | Full React SPA | open |
| Market catalog | `markets-api-proxy.world-xyz.workers.dev/api/v1/markets` | Every market with live bid/ask, volume, open interest, rules, and the on-chain `marketLedger`/`yesMint`/`noMint` | **no key, but needs the header `origin: https://world.xyz`** (`403` without it) |
| Trade quotes & tx build | `aggregator-api-proxy.world-xyz.workers.dev/order` | Maker RFQ quote + constructed swap tx; carries the platform fee | **web app only** (Cloudflare Turnstile token; empty `404` without it) |
| World backend | `api.world.xyz` | Not the path the web app uses | **gated** (Cloudflare 403) |
| Outcome-token metadata | `m.world.xyz/<mint>` | Per-market name/symbol JSON | open per mint (404s once a market closes) |
| Trade quotes (DFlow direct) | `quote-api.dflow.net` `GET /order` | Same surface, DFlow-hosted | **gated** (`x-api-key`, approval) |
| Resolution data | Chainlink Data Streams + CRE | Prices / match outcomes feeding the operator key | off-chain pipeline |

## What's in this repo

- [`docs/reference.md`](docs/reference.md) — the technical reference: contract inventory,
  CPI graph, recovered prediCt instruction set + discriminators, account layouts, handler
  arithmetic, decoded trade, DFlow, open questions.
- [`docs/trust-model.md`](docs/trust-model.md) — what you're trusting: resolution,
  upgradeability, seizability, the Bridge-stablecoin layer, risk table.
- [`ADDRESSES.md`](ADDRESSES.md) — every address the research relies on, with role and
  verification method.
- [`world_idls/`](world_idls/) — on-chain IDLs (DFlow publishes; prediCt/Janus/Bison/Tri3NG do not).
- [`tools/`](tools/) — Python that reproduces every on-chain claim (read-only; no keys).
- [`selfserve/`](selfserve/) — wallet-signing scripts that transact directly with the
  protocol (swap, merge, sweep). These **sign and broadcast real mainnet txs**;
  they demonstrate that any holder can merge a complete set without a maker, on markets
  that hold their own CASH vault.

## Reproduce

`SOL_RPC` needs a Solana mainnet archive endpoint, such as a Solana node from your [Chainstack account](https://console.chainstack.com/sign-up?utm_source=github&utm_medium=referral&utm_campaign=world-xyz-research).

```bash
cp .env.example .env        # set SOL_RPC (Solana mainnet archive)
uv sync
uv run tools/verify_program.py                # program → ProgramData → upgrade authority
uv run tools/fetch_idl.py DF1ow4tspfHX9JwWJsAb9epbkA8hmpSEAtxXy1V27QBH   # DFlow IDL
uv run tools/map_predict.py 60                # recover prediCt instruction set from logs
uv run tools/classify_ix.py DetermineOutcome  # show resolution has no oracle account
```

## Scope

Primarily read-only reverse-engineering and documentation. The one exception is
[`selfserve/`](selfserve/), wallet-signing scripts that transact directly to verify the
merge finding; they never generate or hold a key and simulate before sending. Bytecode disassembly (maker pricing curve, PDA seeds, event payloads) is out of
the current scope — see [open questions](docs/reference.md#open-questions).
