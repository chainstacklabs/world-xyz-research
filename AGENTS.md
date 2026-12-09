# world-xyz-research

A technical reference on World (world.xyz), the Solana prediction market, reverse-engineered
from mainnet: programs, accounts, IDLs and routing. Read-only research, plus wallet scripts in
`selfserve/`.

## Run

- `cp .env.example .env` and set `SOL_RPC` to a Solana mainnet archive endpoint. Scripts read
  it from the environment; never write an endpoint into a script or a doc.
- `uv run tools/<tool>.py` reproduces the on-chain claims: read-only RPC, no keys.
- `selfserve/` scripts sign real mainnet transactions. They simulate unless given `--send`.
  Use a throwaway wallet, and on mainnet only simulate unless the person says to send.

## Writing the docs

- This is a reference, not an investigation log: state verified conclusions plainly, in a
  neutral tone.
- Verify every claim against mainnet before writing it, with RPC as the source and explorers
  only to cross-check, and date it. Anything unverified goes under Open questions or nowhere.
- No transaction hashes in the docs: give the RPC call and parameters to reproduce instead.
- Numbers only as evidence for a claim, never as statistics for their own sake.
- No data from our own trading: no wallet, market, transaction or amount of ours.
- Raw dumps (`sources/`), scratch tools (`_tools/`) and `*.local.*` files stay out of git.

## Changes

- Every change goes through a pull request. Show the diff and the commit message before
  committing.
