# reward-pool

A ZK-gated SOL escrow that locks SOL until a halo2 proof verifies
on-chain, then atomically releases the reward to the claimer in a
single CPI'd tx. Part of the [Sol-0z Protocol](../) workspace, built
on [`halo2-solana-verifier-program`](../halo2-solana-verifier-program/)
and [`halo2-solana-verifier`](../halo2-solana-verifier/) (via cross-
repo path dep on `range-check-circuit`).

Program ID (devnet):
[`13AspyxT…Qh4q`](https://explorer.solana.com/address/13AspyxTTyVs5PE6mApQDuspMDD5tmuWrBuV2278Qh4q?cluster=devnet).

## The hot path

`reward-pool::CLAIM` does a CPI into `verifier-program::STAGE2`, gets
back a Solana `Ok`, and atomically transfers the locked SOL to the
claimer. End-to-end on devnet at 1.06 M CU under the 1.4 M cap:

| Step | Tx | Status |
|---|---|---|
| `init_pool` (locks 0.1 SOL) | [`2hGRJEUS…dedF8`](https://explorer.solana.com/tx/2hGRJEUSSD1m2Lq12h4HtMuS1x5cmpxFV7hTJQkPKvwVNsv5TFtd4qn6evof7typwMvXcsQU5G9aYGFBufTdedF8?cluster=devnet) | Ok |
| `verifier::STAGE1` (claimer) | [`3nWawDwz…icxe`](https://explorer.solana.com/tx/3nWawDwzqQjbeTnUgeLda8B5no6yqt9GwGFdtwrZg9vBrhzSLR3Nu7kDDWRt1H7sB5UA9k1abesy82FqwPa1icxe?cluster=devnet) | Ok |
| **`reward-pool::CLAIM`** (CPI's verifier + transfers SOL) | [`2EbQHB17…ME47`](https://explorer.solana.com/tx/2EbQHB17RVvYsVqBKbmA5c3kSUovrGXZzUo6iLcqU2r4wV8R8kdAFvLeyHj2Heg2Abub6FbAzqDZEFnZLeqBME47?cluster=devnet) | **Ok, 1,065,591 CU** |

Re-claiming the same pool fails fast at `Custom 0x501
POOL_ALREADY_CLAIMED` (1,848 CU, verifier never invoked).

Full design + replay-protection mechanism in
[`docs/reward_pool.md`](docs/reward_pool.md).

## Quick start

This repo path-depends on `../halo2-solana-verifier/circuits/range-check`
for proof generation. Clone both repos side-by-side under the same
parent directory.

```bash
# Build + deploy the program (~0.6 SOL on devnet).
cargo build-sbf --manifest-path programs/reward-pool/Cargo.toml --features bpf-entrypoint
solana program deploy --url devnet target/deploy/reward_pool.so

# Authority creates pool, locks reward.
cargo run -p reward-pool-cli -- init \
    --reward 100000000 --nonce 2 \
    --reward-pool-program <DEPLOYED_PROGRAM_ID>

# Claimer generates proof and atomically claims the SOL.
cargo run -p reward-pool-cli -- claim \
    --authority $(solana address) --nonce 2 \
    --reward-pool-program <DEPLOYED_PROGRAM_ID>
```

Tests: 4 / 4.

## License

MIT OR Apache-2.0. See `LICENSE-MIT` and `LICENSE-APACHE`.
