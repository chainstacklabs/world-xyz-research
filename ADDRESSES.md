# Addresses

Every on-chain address the research relies on, with its role and how it was verified.
Mainnet-beta. Addresses verified 2026-07-10; program state re-checked 2026-09-11, 2026-12-09 and 2026-12-30.
Reproduce with the tools in [`tools/`](tools/); the
narrative for each lives in [`docs/reference.md`](docs/reference.md) and
[`docs/trust-model.md`](docs/trust-model.md).

## Programs

| Program | Address | Role | Upgrade authority | Deploy slot | Verified how |
|---|---|---|---|---|---|
| **prediCt** | `prediCtPZCttYMvm2W3PtxmMxLmT1dtN7riU6Cxh6tM` | World market program — `split`/`merge` complete sets, `determine_outcome`, `redeem_outcome_for_user`, `close_market`. Anchor, IDL withheld. | `6YrRV52Eq3qmWYyMsq9Wn3kCTokk1xYQJgpKQTWrKj7b` (World) | 429,950,041 | `tools/verify_program.py` → ProgramData → upgrade authority |
| **JanusFI** | `JanusXpm3gsW3c9ErNoUgHppL8dGLvZKB7uekkJEYFP` | Market-maker AMM, CPIs `prediCt.split/merge`. Shares prediCt's upgrade key. | `6YrRV52Eq3qmWYyMsq9Wn3kCTokk1xYQJgpKQTWrKj7b` (same as prediCt) | 431,476,444 | `verify_program.py`; CPI edges via `tools/map_relations.py` |
| **BisonFI** | `2DNbzPochEcyCcWMbL4d9S3u9QqQEj5bbe6cSZFvKsbh` | Market-maker AMM, CPIs `prediCt.split/merge`. **Independent** — own key. | `6dDjBZdpafRKe7WuVHYTF1HphW1BWiKqioMD5eBGYipS` | 431,241,143 | `verify_program.py`; CPI edges via `map_relations.py` |
| **Tri3NG** | `Tri3NG4HkZ6DddYPKoX2ehgkqFtDuej9Aspw5BmvSo4` | Market-maker program, CPIs `prediCt.split/merge`; DFlow routes to it like JanusFI and BisonFI. No IDL. | `thxNtkTCcsZY45eA4R67wkJBEgLi5ERCPm93fZRxY4B` (its own key) | 473,908,515 | `verify_program.py`; call path via `getTransaction` |
| **BiSoNH** | `BiSoNHVpsVZW2F7rx2eQ59yQwKxzU5NvBcmKshCSUypi` | Second Bison program (legacy SPL Token, never CPIs prediCt). Spot-swap venue on the pay-in ramp — executes SOL→USDC→CASH legs inside DFlow routes ([`docs/reference.md`](docs/reference.md#peripheral-liquidity-not-world--the-cashusdcsol-onoff-ramp)). | `6dDjBZdpafRKe7WuVHYTF1HphW1BWiKqioMD5eBGYipS` (same as BisonFI) | — | `verify_program.py`; leg decode via `getTransaction` |
| **DFlow orchestrator** | `DF1ow4tspfHX9JwWJsAb9epbkA8hmpSEAtxXy1V27QBH` | RFQ router / entrypoint (`swap`, `swap_with_destination`). Third-party. IDL published. | `9uo2iJKJkmiYwy5MrkrbGQXbPqwHXqvQaUqxhCkowgsh` | 431,673,740 | `tools/fetch_idl.py DF1ow…` pulls the on-chain IDL |

All six are upgradeable (BPFLoaderUpgradeable) — none immutable. prediCt was deployed
first; all loaders/slots via `getAccountInfo` → ProgramData.

> **Re-checked 2026-09-11 and 2026-12-09 — the four original programs have all been upgraded
> since this table was written.** The slot column is the *last ProgramData write*, not the
> original deployment, so it moves on every upgrade:
>
> | Program | slot above | slot on 2026-09-11 | slot on 2026-12-09 |
> |---|---|---|---|
> | prediCt | 429,950,041 | **436,239,452** | **474,014,577** (2026-11-26) |
> | JanusFI | 431,476,444 | unchanged | **457,294,564** |
> | BisonFI | 431,241,143 | unchanged | **478,720,859** |
> | DFlow orchestrator | 431,673,740 | **445,366,103** | **479,095,093** |
>
> On 2026-12-14 the DFlow orchestrator had moved again, to slot **479,873,678**; the other four
> were unchanged.
>
> On 2026-12-30 three programs had moved: the DFlow orchestrator to slot **484,726,056**
> (2026-12-22), BiSoNH to **485,054,998** (2026-12-23) and JanusFI to **487,614,441**
> (2026-12-30). prediCt, BisonFI and Tri3NG were unchanged.
>
> Upgrade authorities are unchanged. The 2026-11-26 prediCt upgrade limited `split` to the
> market makers — see [Who can split and merge](docs/reference.md#who-can-split-and-merge).
> The earlier upgrade, to slot 436,239,452 (recorded 2026-09-11), is where two instructions
> absent from the original survey came from — see
> [the instruction set](docs/reference.md#predict-instruction-set). Anything in this repo
> describing prediCt's behaviour should be read against the version it was surveyed on.

## Maker trading accounts

The accounts each market maker signs `split`/`merge` with and holds CASH and outcome tokens
under (verified 2026-12-14; details in [World core](docs/reference.md#world-core)).

| Maker | Account | Kind | Verified how |
|---|---|---|---|
| Tri3NG | `Ae52671Qs6UYCdvCmiEw3DVSNq3yfjMaZ3AjQHxJkw24` | system wallet, all markets | account 0 of Tri3NG's `prediCt` CPIs; `getAccountInfo` owner = System |
| JanusFI | `4H6mGpUjmqMkHesdZim6AhrNkWtjqxPSBkjpM5LTGLw4` | JanusFI state account | account 0 of JanusFI's `prediCt` CPIs; owner = JanusFI |
| BisonFI | one data-less PDA per market (e.g. `4LMi3fjvSd43qqSGEkrxPoLAsWxUNEpuduw1VJT7mvMw`) | holds that market's tokens, signs `split` | account 0 of BisonFI's `prediCt` CPIs; token transfers it authorizes are CPIs from BisonFI |
| BisonFI CASH | `7ZqA8dqjSE95wa6Nr2hSigwJ4bYLALjzjSjcSBFo7TCR` | 128-byte BisonFI account, owner of Bison's CASH | CASH balance deltas in Bison fills; owner = BisonFI |

## $CASH — collateral (Bridge-issued stablecoin, not a World asset)

| Field | Address / value | Verified how |
|---|---|---|
| Mint | `CASHx9KJUStyftLFWGvEVf59SGeG9sh5FfcnZMVPCASH` | `getAccountInfo` — Token-2022, 6 decimals |
| Supply | ~125M CASH, actively minted (moving) | `getTokenSupply` |
| Mint authority | `HJT2TXrhbWta2ax7V86vcnmX7ZmAVzua4v2yrGwchXB7` | mint account fields |
| Permanent delegate, close + confidential-transfer authority | `E7JdFMP5AqdndJKstZV2mHdekLwAQbNWRHMpoozyB3qw` | Token-2022 extension — **can claw back / burn any holder** |
| Freeze authority | `DtE4jDNfrKXmPs3ghBbdtZpP5CmYA5vaVDkZyZzgbr5f` (2026-12-14; was `AyCP3oW19DHZKvx8oU6mvseW2qn7XfmQ5STrXPa6prY5` on 2026-07-10) | mint account fields |
| Metadata pointer, metadata update + transferHook authority | `3etmwgxP4Lt2LLEyYpN2f9oKKi1onGy5XHRSP4BRq2vb` | Token-2022 extensions (no hook program set) |
| Issuer | **Bridge** (Stripe) | metadata uri → `token-metadata.bridge.xyz/solana/cash.json` |

## Key accounts and PDAs

| Account | Address / pattern | Notes |
|---|---|---|
| Operator key | `DDucv2DeUsTsg1rfAcWAnUSUVpqfdHEzxX66ARB2JYVg` | Automated bot — creates, resolves, pays, closes every market (1,000 signatures in about an hour on 2026-12-14). Not a PDA; the sole resolution signer. |
| User settings PDA | one per trader, 113 B, disc `93e578389e564dd1` | Owner wallet at offset 8. **29,674** existed on 2026-09-11 — a chain-derived floor on wallets that have ever traded World. |
| Event authority | `3szuQmavzLtzPitk9LbuUtcRd6W3299f7zNGNKD5vK82` | prediCt `__event_authority` (Anchor event-CPI) |
| Twelfth `split` account | `8xeaWCsJYxRoudEZGJWURdfrtFhLYZz9b4iHJnW5tb3d` | Read-only on every `split` since the 2026-11-26 upgrade. A system account with no data; role open. |
| Group | prediCt account, disc `d1f9d03fb659bafe` | Lists a set of markets and owns their shared CASH vault ([details](docs/reference.md#group-account)). |
| Per-market authority | Market PDA (per market) | One PDA per market = mint + permanent-delegate + close + metadata-update authority for that market's YES/NO mints. Seed derivation computed in-program → not recovered. |
| Outcome mints | YES/NO Token-2022 pair per market, 6 decimals | Name/symbol in tokenMetadata ext; uri `m.world.xyz/<mint>` (404s once closed). Example: `4mQhMnqNYWwY3XLFcFFVtuCCzRtSwbw5THLGvkLZmAA8` = "ARG vs EGY: ARG wins (YES)". Closed on settlement. |

## Not World — the CASH↔USDC/SOL ramp

DFlow also routes CASH↔USDC/SOL through general Solana DEXs (Jupiter, Raydium, Orca,
Meteora, PumpSwap, pump.fun, Manifest). None are prediction-market machinery — they
price the stablecoin ramp only. Full list in [`docs/reference.md`](docs/reference.md#peripheral-liquidity-not-world--the-cashusdcsol-onoff-ramp).
