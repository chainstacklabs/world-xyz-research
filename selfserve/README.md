# selfserve/ — transacting directly with World (wallet-signing scripts)

**These scripts sign and broadcast real mainnet transactions** with a wallet you control.
That is the difference from [`../tools/`](../tools/), which is read-only RPC reproduction
(no keys, no sends). Use these only with a throwaway test wallet.

## The finding they demonstrate

`merge` on `prediCt` is open to any holder: a wallet holding N YES + N NO of one market can
redeem them for exactly N CASH directly, with **no market maker and no spread or platform
fee**, on markets that hold their own CASH vault. On a market whose vault belongs to a
[Group](../docs/reference.md#group-account), `merge.py` stops before simulating.

`split` (N CASH → N YES + N NO) was open the same way until the 2026-11-26 prediCt upgrade.
Since then it refuses ordinary wallets with `Unauthorized`, so there is no `split.py` any
more. See [`../docs/reference.md`](../docs/reference.md#who-can-split-and-merge).

## Key handling

**You** own the keypair. Every script reads a keyfile path you pass (`--keypair`); none
generates, prints, or transmits a secret. Every script **simulates by default** and only
broadcasts with `--send`. Keyfiles are gitignored.

```bash
uv run python selfserve/keygen.py ~/world-test.json    # generate your keyfile locally
```

Fund it with a little SOL for fees. `merge` needs YES and NO of the same market in this
wallet, bought in World's app.

## Flow

```bash
KP=~/world-test.json

# 0. see what's there
uv run python selfserve/balances.py <PUBKEY>

# 1. merge N YES + N NO back into N CASH before the market resolves (drop --send to dry-run)
uv run python selfserve/merge.py --keypair $KP --amount 1.0 --market <MARKET> --send

# 2. unwind + return funds
uv run python selfserve/swap.py --keypair $KP --from CASH --to SOL --amount <CASH> --send
uv run python selfserve/sweep.py --keypair $KP --dest <YOUR_MAIN_WALLET> --send
```

`swap.py` also goes the other way (`--from SOL --to CASH`). Each `--send` prints its tx
signature; effects are checkable over RPC — YES and NO burned 1:1, CASH out of the vault.

## Single-leg buy / sell

Not scripted here. Buying/selling one leg (YES *or* NO) needs a counterparty — the World
maker via the DFlow orchestrator. Outcome tokens have no open AMM route (Jupiter returns
"not tradable") and DFlow builds the route off-chain, so it can't be self-routed; it
requires World's quote endpoint, which serves only World's web app (Cloudflare Turnstile). A real buy decodes as a single
signer, so it's doable given that endpoint — but it isn't reproduced here.

## Notes

- Markets close after resolution (`close_market`), and then their mints and vault are gone:
  merge before that.
- After resolution the winning leg redeems 1 CASH, the loser 0.
