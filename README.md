# Veil Contracts

**Soroban smart contracts and Circom ZK circuits for [Veil Protocol](https://github.com/Calebux/VIEL-PROTOCOL) — private payments on Stellar.**

This repository holds the on-chain layer: the Groth16 verifier, the shielded pool, the withdrawal circuits, and the deploy/ceremony tooling.

Companion repositories:
- **veil-sdk** — TypeScript SDK + relayer service
- **veil-frontend** — Next.js 14 web app

## Structure

```
contracts/                   # Soroban smart contracts (Rust)
├── groth16-verifier/        # BN254 Groth16 proof verifier
├── veil-pool/               # Shielded pool (deposit/withdraw/Merkle tree)
└── swap-router/             # Token swap routing

circuits/                    # Circom ZK circuits
├── withdraw.circom          # Main withdrawal circuit (depth 20)
├── subset.circom            # Subset membership circuit
└── lib/                     # Poseidon, Merkle, DualMux

scripts/                     # Build, deploy, ceremony, demo scripts
```

## Contracts

| Contract | Description |
|----------|------------|
| **Groth16 Verifier** | BN254 Groth16 proof verification using `bn254_g1_add`, `bn254_g1_mul`, `bn254_multi_pairing_check` |
| **Veil Pool** | Shielded pool with incremental Merkle tree (depth 20), nullifier tracking, 100-root ring buffer |
| **Swap Router** | Token swap routing for multi-asset pools |

## Circuit

The withdrawal circuit (`circuits/withdraw.circom`) proves:

1. Knowledge of `(nullifier, secret)` such that `Poseidon(nullifier, secret)` is a leaf in the Merkle tree
2. The `nullifierHash = Poseidon(nullifier)` matches the claimed value (prevents double-spend)
3. The Merkle proof is valid for the given root
4. The `recipient`, `relayer`, `fee`, and `refund` values are bound to the proof (prevents frontrunning)

**Depth**: 20 levels (~1M deposit capacity)
**Hash**: Poseidon(2) over BN254 Fr
**Proof system**: Groth16 (constant-size proof, ~3–5s browser generation)

## Prerequisites

- Node.js >= 18
- Rust + `wasm32v1-none` target
- [Circom 2.0](https://docs.circom.io/getting-started/installation/)
- [Stellar CLI](https://soroban.stellar.org/docs/getting-started/setup)

## Quick Start

```bash
npm install

# Compile ZK circuit
npm run compile:circuit

# Run trusted setup ceremony
npm run setup:ceremony

# Build Soroban contracts
npm run build:contracts

# Deploy to testnet
npm run deploy

# Run the demo
npm run demo
```

Copy `.env.example` to `.env` and fill in your deployment keys before running the deploy scripts.

## Design Notes

### Groth16 on Soroban
The verifier contract uses Soroban's native BN254 host functions for efficient on-chain proof verification — no custom elliptic curve arithmetic needed.

### Poseidon Hash Alignment
Both the Circom circuits and the Soroban Merkle tree use Poseidon over the BN254 Fr field, ensuring zero parameter mismatch between off-chain proof generation and on-chain verification.

## Security

- **Double-spend prevention**: Nullifier hashes are stored on-chain; reuse is rejected
- **Frontrun prevention**: Recipient/relayer/fee bound to proof via dummy constraints
- **Root staleness**: Contract stores last 100 roots; proofs against stale roots are rejected

## License

MIT
