[📘 Table of Contents](index.md) | [Next: Plot Format →](2-plot-format.md)

---

# Chapter 1: Introduction and Overview

## What is Bitcoin-PoCX?

Bitcoin-PoCX is a Bitcoin Core integration that adds **Proof of Capacity neXt generation (PoCX)** consensus support. It keeps Bitcoin Core's architecture and replaces Proof of Work completely with energy-efficient Proof of Capacity mining.

**Key Distinction**: This is a **new chain** without backward compatibility with Bitcoin PoW. PoCX blocks are incompatible with PoW nodes by design.

---

## Project Identity

- **Organization**: Proof of Capacity Consortium
- **Project Name**: Bitcoin-PoCX
- **Full Name**: Bitcoin Core with PoCX Integration
- **Status**: Mainnet Live (since 3 May 2026)

---

## What is Proof of Capacity?

Proof of Capacity (PoC) is a consensus mechanism where mining power is proportional to **disk space** rather than computational power. Miners pre-generate large plot files containing cryptographic hashes, then use these plots to find valid block solutions.

**Energy Efficiency**: Plot files are generated once and reused indefinitely. Mining consumes minimal CPU power—primarily disk I/O.

**PoCX Enhancements**:
- Fixed the XOR compression attack (50% time–memory tradeoff in POC2)
- 16-nonce-aligned layout for modern hardware
- Scalable proof-of-work in plot generation (Xn scaling levels)
- Native C++ integration directly into Bitcoin Core
- Time Bending algorithm for improved block time distribution

### Terms Used in This Documentation

- **Plot**: a file of precomputed hashes bound to one address. **Nonce**: one 256 KiB unit of a plot, made of 4096 **scoops** of 64 bytes. **Warp**: 4096 nonces (1 GiB).
- **Plot address**: the P2WPKH address a plot is bound to. **Account ID** (also *account payload*): the 20-byte key hash inside that address, written as 40 hex characters.
- **Scaling level** (Xn): the amount of proof-of-work embedded in a plot. Code, RPC fields and error names call it *compression*.
- **Quality**: the 64-bit number a nonce yields for the current block; lower is better. **Base target**: the inverse of difficulty. **Deadline**: the waiting time derived from quality and base target.
- **Forging**: producing and signing a block once the deadline has passed. **Effective signer**: the address that must sign the block: the plot address, or the forging address while an assignment is active.

---

## Architecture Overview

### Repository Structure

```
bitcoin-pocx/
├── bitcoin/             # Bitcoin Core v31.3 + PoCX integration
│   └── src/pocx/        # PoCX implementation
└── docs/                # This documentation
```

### Integration Philosophy

**Minimal Integration Surface**: Changes isolated in `/src/pocx/` directory with clean hooks into Bitcoin Core validation, mining, and RPC layers.

**Feature Flagging**: All modifications under `#ifdef ENABLE_POCX` preprocessor guards. Bitcoin Core builds normally when disabled.

**Upstream Compatibility**: Regular sync with Bitcoin Core updates maintained through isolated integration points.

**Native C++ Implementation**: SIMD-optimized cryptographic algorithms (Shabal256 with AVX2/SSE2, scoop calculation, compression) integrated directly into Bitcoin Core for consensus validation.

---

## Key Features

### 1. Complete Consensus Replacement

- **Block Structure**: PoCX-specific fields replace PoW nonce and difficulty bits
  - Generation signature (deterministic mining entropy)
  - Base target (inverse of difficulty)
  - PoCX proof (account ID, seed, nonce, compression, quality)
  - Block signature (proves plot ownership)

- **Validation**: 5-stage validation pipeline from header check through block connection

- **Difficulty Adjustment**: Every-block adjustment using moving average of recent base targets

### 2. Time Bending Algorithm

**Problem**: Traditional PoC block times follow exponential distribution, leading to long blocks when no miner finds a good solution.

**Solution**: Distribution transformation from exponential to Weibull (shape k=3) using cube root: `Y = scale × (X^(1/3))` where `X = raw_quality / base_target`.

**Effect**: Extremely fast blocks are delayed and extremely slow blocks are shortened, reducing variance while preserving average block time at 120 seconds.

**Details**: [Chapter 3: Consensus and Mining](3-consensus-and-mining.md)

### 3. Forging Assignment System

**Capability**: Plot owners can delegate forging rights to other addresses while maintaining plot ownership.

**Use Cases**:
- Pool mining (plots assign to pool address)
- Cold storage (mining key separate from plot ownership)
- Multi-party mining (shared infrastructure)

**Architecture**: OP_RETURN-only design—no special UTXOs, assignments tracked separately in chainstate database.

**Details**: [Chapter 4: Forging Assignments](4-forging-assignments.md)

### 4. Defensive Forging

**Problem**: Fast clocks could provide timing advantages within the 15-second future tolerance.

**Solution**: When receiving a competing block for the same height (built on the same parent), automatically check local quality. If better, forge immediately.

**Effect**: Eliminates incentive for clock manipulation—fast clocks only help if you already have the best solution.

**Details**: [Chapter 5: Timing Security](5-timing-security.md)

### 5. Dynamic Compression Scaling

**Economic Alignment**: Scaling level requirements increase on an exponentially spaced schedule (Years 4, 12, 28, 60, 124 = halvings 1, 3, 7, 15, 31).

**Effect**: As block rewards decrease, plot generation difficulty increases. Maintains safety margin between plot creation and lookup costs.

**Prevents**: Capacity inflation from faster hardware over time.

**Details**: [Chapter 6: Network Parameters](6-network-parameters.md)

---

## Design Philosophy

### Code Safety

- Defensive programming practices throughout
- Comprehensive error handling in validation paths
- No nested locks (deadlock prevention)
- Atomic database operations (UTXO + assignments together)

### Modular Architecture

- Clean separation between Bitcoin Core infrastructure and PoCX consensus
- PoCX core framework provides cryptographic primitives
- Bitcoin Core provides validation framework, database, networking

### Performance Optimizations

- Fast-fail validation ordering (cheap checks first)
- Single context fetch per submission (no repeated cs_main acquisitions)
- Atomic database operations for consistency

### Reorg Safety

- Full undo data for assignment state changes
- Forging state reset on chain tip changes
- Staleness detection at all validation points

---

## How PoCX Differs from Proof of Work

| Aspect | Bitcoin (PoW) | Bitcoin-PoCX |
|--------|---------------|--------------|
| **Mining Resource** | Computational power (hash rate) | Disk space (capacity) |
| **Energy Consumption** | High (continuous hashing) | Low (disk I/O only) |
| **Mining Process** | Find nonce with hash < target | Find nonce with deadline < elapsed time |
| **Difficulty** | `bits` field, adjusted every 2016 blocks | `base_target` field, adjusted every block |
| **Block Time** | ~10 minutes (exponential distribution) | 120 seconds (time-bended, reduced variance) |
| **Subsidy** | 50 BTC → 25 → 12.5 → ... | 10 BTCX → 5 → 2.5 → ... |
| **Hardware** | ASICs (specialized) | HDDs (commodity hardware) |
| **Mining Identity** | Anonymous | Plot owner or delegate |

---

## System Requirements

### Node Operation

**Same as Bitcoin Core**:
- **CPU**: Modern x86_64 processor
- **Memory**: 4-8 GB RAM
- **Storage**: Can grow ~5× faster than Bitcoin's chain (2-minute blocks, assignment database)
- **Network**: Stable internet connection
- **Clock**: NTP synchronization recommended for optimal operation

**Note**: Plot files are NOT required for node operation.

### Mining Requirements

**Additional requirements for mining**:
- **Plot Files**: Pre-generated using `pocx_plotter` (reference implementation)
- **Miner Software**: `pocx_miner` (reference implementation) connects via RPC
- **Wallet**: `bitcoind` or `bitcoin-qt` with private keys for mining address. Pool mining does not require local wallet.

---

## Getting Started

### 1. Build Bitcoin-PoCX

```bash
# Clone with submodules
git clone --recursive https://github.com/PoC-Consortium/bitcoin-pocx.git
cd bitcoin-pocx/bitcoin

# Build (-DBUILD_GUI=ON is needed for bitcoin-qt)
cmake -B build -DBUILD_GUI=ON
cmake --build build
```

**Details**: See `bitcoin/doc/build-*.md` for platform-specific build instructions

### 2. Run Node

```bash
./build/bin/bitcoind             # RPC server is on by default
./build/bin/bitcoin-qt -server   # GUI; -server enables RPC for external miners
```

**Details**: [Chapter 6: Network Parameters](6-network-parameters.md)

### 3. Generate Plot Files

Use `pocx_plotter` (reference implementation) to generate PoCX-format plot files.

**Details**: [Chapter 2: Plot Format](2-plot-format.md)

### 4. Set Up Mining

Use `pocx_miner` (reference implementation) to connect to your node's RPC interface.

**Details**: [Chapter 7: RPC Reference](7-rpc-reference.md) and [Chapter 8: Wallet Guide](8-wallet-guide.md)

---

## Attribution

### Plot Format

Based on POC2 format (Burstcoin) with enhancements:
- Fixed security flaw (XOR compression attack)
- Scalable proof-of-work
- SIMD-optimized layout
- Seed functionality

### Source Projects

- **pocx_miner**: Reference implementation based on [scavenger](https://github.com/PoC-Consortium/scavenger)
- **pocx_plotter**: Reference implementation based on [engraver](https://github.com/PoC-Consortium/engraver)

---

## Technical Specifications Summary

- **Block Time**: 120 seconds (all networks: mainnet, testnet, regtest)
- **Block Subsidy**: 10 BTCX initial, halving every 1050000 blocks (~4 years)
- **Total Supply**: ~21 million BTCX (same as Bitcoin)
- **Future Tolerance**: 15 seconds (blocks up to 15s ahead accepted)
- **Clock Warning**: 10 seconds (warns operators of time drift)
- **Assignment Delay**: 30 blocks (~1 hour)
- **Revocation Delay**: 720 blocks (~24 hours)
- **Address Format**: PoCX mining and forging assignments accept P2WPKH addresses only (bech32, pocx1q...)

---

## Code Organization

**Bitcoin Core Modifications**: Minimal changes to core files, feature-flagged with `#ifdef ENABLE_POCX`

**New PoCX Implementation**: Isolated in `src/pocx/` directory

---

## Security Considerations

### Timing Security

- 15-second future tolerance prevents network fragmentation
- 10-second warning threshold alerts operators to clock drift
- Defensive forging eliminates incentive for clock manipulation
- Time Bending reduces impact of timing variance

**Details**: [Chapter 5: Timing Security](5-timing-security.md)

### Assignment Security

- OP_RETURN-only design (no UTXO manipulation)
- Transaction signature proves plot ownership
- Activation delays prevent rapid state manipulation
- Reorg-safe undo data for all state changes

**Details**: [Chapter 4: Forging Assignments](4-forging-assignments.md)

### Consensus Security

- Signature excluded from block hash (prevents malleability)
- Bounded signature sizes (prevents DoS)
- Compression bounds validation (prevents weak proofs)
- Every-block difficulty adjustment (responsive to capacity changes)

**Details**: [Chapter 3: Consensus and Mining](3-consensus-and-mining.md)

---

## Network Status

- **Mainnet**: Live (since 3 May 2026)
- **Testnet**: Available for testing
- **Regtest**: Fully functional for development

**Genesis Block Parameters**: [Chapter 6: Network Parameters](6-network-parameters.md)

---

## Next Steps

**For Understanding PoCX**: Continue to [Chapter 2: Plot Format](2-plot-format.md) to learn about plot file structure and format evolution.

**For Mining Setup**: Jump to [Chapter 7: RPC Reference](7-rpc-reference.md) for integration details.

**For Running a Node**: Review [Chapter 6: Network Parameters](6-network-parameters.md) for configuration options.

---

[📘 Table of Contents](index.md) | [Next: Plot Format →](2-plot-format.md)
