# Bitcoin-PoCX

Bitcoin Core with Proof of Capacity neXt generation (PoCX) consensus integration.

- **Status**: Mainnet Live (since 3 May 2026)
- **Organization**: Proof of Capacity Consortium
- **License**: MIT

---

## Documentation

📘 **[Complete Technical Documentation](docs/index.md)** - 8-chapter browseable guide covering all aspects of the system

📄 **[Whitepaper](docs/whitepaper.md)** - Academic overview, design rationale, and architecture

**Quick Links**:
- [Introduction and Overview](docs/1-introduction.md)
- [Consensus and Mining](docs/3-consensus-and-mining.md)
- [RPC Reference](docs/7-rpc-reference.md)
- [Wallet Guide](docs/8-wallet-guide.md)

---

## Quick Start

### Clone with Submodules

```bash
git clone --recursive https://github.com/PoC-Consortium/bitcoin-pocx.git
cd bitcoin-pocx/bitcoin
```

### Build with PoCX

```bash
cmake -B build -DBUILD_GUI=ON
cmake --build build -j$(nproc)
```

### Run Node

```bash
# Node only
./build/bin/bitcoind

# Qt wallet (with RPC server for external miners)
./build/bin/bitcoin-qt -server
```

**Build Requirements**: Standard Bitcoin Core dependencies ([see Bitcoin Core docs](https://github.com/PoC-Consortium/bitcoin/blob/pocx-31.x/doc/build-unix.md))

---

## Repository Structure

```
bitcoin-pocx/                           # Main integration repository
├── bitcoin/                            # Bitcoin Core v31.3 + PoCX (submodule)
│   └── src/pocx/                      # PoCX implementation
├── docs/                               # Complete technical documentation
│   ├── index.md                       # Documentation hub
│   ├── whitepaper.md                  # Academic whitepaper
│   └── [1-8]-*.md                     # 8-chapter guide
└── README.md                           # This file
```

### Submodule Repository

- **bitcoin/** → [PoC-Consortium/bitcoin](https://github.com/PoC-Consortium/bitcoin) - Bitcoin Core v31.3 with PoCX integration (branch `pocx-31.x`)

---

## What is Bitcoin-PoCX?

Bitcoin-PoCX integrates Proof of Capacity consensus into Bitcoin Core as a complete replacement for Proof of Work. Mining power derives from pre-generated plot files stored on disk rather than computational hashing, reducing energy consumption by several orders of magnitude.

**Key Features**:
- Energy-efficient Proof of Capacity consensus
- 120-second block time (2 minutes)
- 10 BTCX initial subsidy, halving every 1,050,000 blocks (~4 years)
- ~21 million BTCX total supply
- Native C++ implementation in `/src/pocx/`
- Feature-flagged integration (`#ifdef ENABLE_POCX`)
- Time Bending algorithm for reduced block time variance
- Forging assignment system (OP_RETURN-based delegation)
- Dynamic scaling (plot scaling levels rise with the halving schedule)

**Network Status**:
- Mainnet: Live (since 3 May 2026)
- Testnet: Available for testing
- Regtest: Fully functional for development

---

## Mining

Bitcoin-PoCX uses external mining tools that connect via RPC:

1. **Generate plot files** using `pocx_plotter` ([reference implementation](https://github.com/PoC-Consortium/pocx/tree/master/pocx_plotter))
2. **Run Bitcoin-PoCX node** (mining RPCs are always available; use `-server` with `bitcoin-qt`)
3. **Connect miner** using `pocx_miner` ([reference implementation](https://github.com/PoC-Consortium/pocx/tree/master/pocx_miner))

See [Chapter 3: Consensus and Mining](docs/3-consensus-and-mining.md) and [Chapter 7: RPC Reference](docs/7-rpc-reference.md) for complete details.

---

## Development

### Tests

Build as shown in [Quick Start](#quick-start), then run from `bitcoin-pocx/bitcoin`:

```bash
# Run tests (see bitcoin/test/pocx/README.md)
ctest --test-dir build
./build/test/functional/test_runner.py
```

### Windows Cross-Compilation

Build Windows installer from Linux:

```bash
# Install dependencies (Ubuntu/Debian)
sudo apt install g++-mingw-w64-x86-64-posix nsis

# Build depends
cd bitcoin-pocx/bitcoin/depends
make HOST=x86_64-w64-mingw32 -j$(nproc)

# Configure and build
cd ..
cmake -B build-win --toolchain depends/x86_64-w64-mingw32/toolchain.cmake
cmake --build build-win -j$(nproc)

# Create installer
cmake --build build-win --target deploy -j$(nproc)
# Output: build-win/bitcoin-pocx-win64-setup.exe
```

### Developer Resources

- **[PoCX tests](https://github.com/PoC-Consortium/bitcoin/blob/pocx-31.x/test/pocx/README.md)** - How the unit, functional and fuzz tests are organised
- **[Documentation](docs/index.md)** - Complete technical reference
- **[Bitcoin Core docs](https://github.com/PoC-Consortium/bitcoin/tree/pocx-31.x/doc)** - Upstream Bitcoin Core documentation

---

## Project Information

- **Bitcoin Core Base**: v31.3
- **PoCX Framework**: [github.com/PoC-Consortium/pocx](https://github.com/PoC-Consortium/pocx)
- **Integration Repository**: [github.com/PoC-Consortium/bitcoin-pocx](https://github.com/PoC-Consortium/bitcoin-pocx)

**Attribution**:
- Plot format based on POC2 (Burstcoin) with security enhancements
- Miner based on [scavenger](https://github.com/PoC-Consortium/scavenger)
- Plotter based on [engraver](https://github.com/PoC-Consortium/engraver)

Attribution details in [Chapter 1](docs/1-introduction.md#attribution).

---

## License

Bitcoin-PoCX inherits Bitcoin Core's MIT license. See [COPYING](https://github.com/PoC-Consortium/bitcoin/blob/pocx-31.x/COPYING) for details.

---

## Support

- **Documentation**: [docs/index.md](docs/index.md)
- **Issues**: [GitHub Issues](https://github.com/PoC-Consortium/bitcoin-pocx/issues)

---

**Get Started**: [📘 Read the Documentation →](docs/index.md)
