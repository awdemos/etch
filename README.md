# Etch

[![Sponsor on GitHub](https://img.shields.io/badge/Sponsor-GitHub%20Sponsors-ea4aaa?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/awdemos)

Etch is a small timestamping blockchain in Rust. It does one thing: record 256-byte payloads in blocks that are proven with Scrypt proof-of-work, signed with an Ed25519 key, and shared between nodes over libp2p. There are no smart contracts, accounts, balances, or tokens.

## What it does

- Timestamps payloads of exactly 256 bytes, up to 1024 payloads per block.
- Proves each block with Scrypt proof-of-work (Scrypt is a memory-hard hashing function, used here so that block creation costs real CPU and memory). Target is about 2 minutes per block.
- Signs each block with an Ed25519 key (an elliptic curve signature scheme), so anyone can check who produced a block.
- Gossips blocks to connected peers over libp2p, a peer-to-peer networking library, using gossipsub (its publish/subscribe topic protocol).
- Stores blocks in flat binary files under a data directory, with pruning to bound disk usage.
- Picks the chain with the most cumulative proof-of-work when two chains compete, and adopts orphans.
- Adjusts difficulty once a year by majority vote of the miners.

## What it does not do

- No virtual machine, smart contracts, or scripting.
- No balances, transfers, coins, UTXOs, or staking.
- No wallets, key recovery, or key encryption.
- No dynamic peer discovery; peers are configured explicitly with a static bootstrap list.
- No mempool; payloads are read from a file, one per line.

## Requirements

- A Rust toolchain 1.75 or newer (the crate declares `rust-version = "1.75"` and edition 2021).
- A machine that can afford Scrypt hashing. The parameters are deliberately memory-hard, so mining costs CPU and memory per attempt.
- Network access between nodes if you want to run more than one.

## Quick start

```bash
# Build the project
cargo build --release

# Generate a miner keypair (save the secret!)
cargo run --release -- generate-key
# address:  a1b2c3...
# secret:   d4e5f6...

# Start a node
cargo run --release -- node --data-dir ~/.etch --peer /ip4/1.2.3.4/tcp/9090/p2p/12D3...

# Submit a payload (must be exactly 256 bytes, hex-encoded)
cargo run --release -- submit-payload --payload $(python3 -c "print('00'*256)")

# Mine blocks locally
cargo run --release -- mine --data-dir ~/.etch --secret <your-secret-hex>
```

The build produces both a library and a binary named `etch`. The command line interface lives in `src/cli.rs`; run the binary with `--help` to see the subcommands and flags for your build.

## Examples

The `examples/` directory contains runnable programs. Cargo builds and runs them with `cargo run --example <name>`:

```bash
cargo run --example basic_chain
cargo run --example custom_payload
cargo run --example verify_block
```

- [`examples/basic_chain.rs`](examples/basic_chain.rs): open a chain, mine, and query blocks.
- [`examples/custom_payload.rs`](examples/custom_payload.rs): encode strings as 256-byte payloads.
- [`examples/verify_block.rs`](examples/verify_block.rs): validate blocks against the consensus rules.

These files are the best reference for the library API, since they are compiled against the current source.

## Using as a library

Etch ships as both a library and a binary. Depend on it from git:

```toml
[dependencies]
etch = { git = "https://github.com/awdemos/etch" }
```

Pin a branch or revision if you need reproducible builds.

## Source layout

| Module | Responsibility |
|--------|----------------|
| `src/types.rs` | Block, header, payload, difficulty, chain config, Merkle root |
| `src/crypto.rs` | Ed25519 key generation, signing, verification |
| `src/storage.rs` | Append-only flat-file block storage and pruning |
| `src/consensus.rs` | Block validation, difficulty adjustment, cumulative work, reorg |
| `src/chain.rs` | Chain state, tip tracking, orphan adoption |
| `src/p2p.rs` | libp2p gossipsub for block propagation, identify, ping |
| `src/miner.rs` | Scrypt proof-of-work mining loop |
| `src/cli.rs` | Command line interface |

For the exact block layout, field names, and consensus constants, read `src/types.rs` and `src/consensus.rs`; those are the authoritative definitions.

## Consensus rules

- The genesis block is hardcoded and exempt from proof-of-work validation.
- Target block time is 2 minutes, about 720 blocks per day.
- Difficulty is carried in the block header as an `i8` vote: `-1` decrease, `0` keep, `+1` increase.
- Adjustment happens once a year, by simple majority of the last 1000 blocks (more than 500 agreeing votes).
- Chain selection follows most cumulative Scrypt work, with orphan adoption when a competing branch catches up.
- Maximum 1024 payloads per block, each exactly 256 bytes.
- Every block carries an Ed25519 signature over the block hash from the miner.

## Block structure

```rust
Block {
    header: BlockHeader {
        previous_hash: [u8; 32],    // SHA-256 of parent
        merkle_root: [u8; 32],      // SHA-256 of payload Merkle tree
        timestamp: u64,             // Unix seconds
        miner_address: [u8; 32],    // Ed25519 public key
        difficulty_vote: i8,        // -1, 0, or +1
        payload_count: u32,         // number of payloads in this block
    },
    payloads: Vec<[u8; 256]>,        // Up to 1024 payloads
    nonce: u64,                     // Scrypt PoW nonce
}
```

## Storage format

Flat binary files in the data directory:

- `chain.bin`: append-only raw blocks
- `index.bin`: height to file offset mapping
- `meta.bin`: chain tip, height, difficulty state

Blocks beyond the last 1000 are pruned to header-only, so disk usage stays bounded while recent history stays complete.

## Protocol parameters

| Parameter | Value |
|-----------|-------|
| Scrypt N | 32,768 |
| Scrypt r | 8 |
| Scrypt p | 1 |
| Target block time | 120 seconds |
| Max payloads/block | 1,024 |
| Payload size | 256 bytes |
| Key algorithm | Ed25519 |
| Serialization | Postcard |
| P2P transport | libp2p (TCP + Noise + Yamux + Gossipsub) |
| Difficulty adjustment | Annual, miner majority vote |

## Testing

```bash
# Unit tests (fast)
cargo test --lib

# Integration test: 3 nodes, 100 blocks, consensus verification.
# Ignored by default, and takes about 60 seconds in release mode because of Scrypt.
cargo test --release --test integration -- --ignored
```

The integration test in `tests/integration.rs` exercises multiple nodes and block propagation. Scrypt is slow by design, so release mode is much faster than debug.

## License

MIT
