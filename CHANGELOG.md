# Changelog

All notable changes to `reward-pool` (reference 2-tx ZK-gated SOL
escrow dApp) will be documented here.

## [0.1.0] — 2026-05-11

Initial public release. Reference dApp showing the 2-tx ZK-gated
claim pattern over `halo2-solana-verifier-program::STAGE2`. Status:
alpha, devnet-live, not externally audited.

### Program: reward-pool

- `INIT` — set up reward-pool PDA owned by authority; deposit
  initial SOL.
- `CLAIM` — CPIs `verifier-program::STAGE2`, then transfers the
  per-claim reward from the pool PDA to the claimer iff the proof
  accepts and `instance_hash` matches the dApp context.
- `WITHDRAW` — authority-only sweep of remaining lamports.

### Soundness binding

The claim handler recomputes
`keccak(pool_id || claimer_pubkey || nonce)` and compares to
`Stage2Output.instance_hash`. Without that check, a valid proof
against a different context could be replayed.

### Double-claim prevention

A `(pool_id, claimer)` PDA marker is allocated on first claim. Second
claim fails at the system program level with a clean
"account already in use" error.

### Devnet deployment

- `reward-pool` deployed at
  `13AspyxTTyVs5PE6mApQDuspMDD5tmuWrBuV2278Qh4q`.
- See `docs-site/index.html` for live transaction hashes.

### Client: reward-pool-cli

CLI driver under `clients/reward-pool-cli/` covering `init`, `claim`,
and `withdraw`. Uses the local proof generator under
`circuits/standard-plonk` for proof creation.

### Known gaps

- Single fixed reward amount; no per-claimer tiers.
- No epoch / time-based gating.

[0.1.0]: https://github.com/nzengi/reward-pool/releases/tag/v0.1.0
