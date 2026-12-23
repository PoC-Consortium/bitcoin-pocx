[← Previous: RPC Reference](7-rpc-reference.md) | [📘 Table of Contents](index.md)

---

# Chapter 8: Wallet and GUI User Guide

Complete guide to Bitcoin-PoCX Qt wallet and forging assignment management.

---

## Table of Contents

1. [Overview](#overview)
2. [Currency Units](#currency-units)
3. [Forging Assignment Dialog](#forging-assignment-dialog)
4. [Transaction History](#transaction-history)
5. [Address Requirements](#address-requirements)
6. [Mining Integration](#mining-integration)
7. [Troubleshooting](#troubleshooting)
8. [Security Best Practices](#security-best-practices)

---

## Overview

### Bitcoin-PoCX Wallet Features

The Bitcoin-PoCX Qt wallet (`bitcoin-qt`) provides:
- Standard Bitcoin Core wallet functionality (send, receive, transaction management)
- **Forging Assignment Manager**: GUI for creating/revoking plot assignments
- **Mining Features**: Mining RPCs and forging assignments are always available when compiled with `ENABLE_POCX=ON`
- **Transaction History**: Assignment and revocation transaction display

### Starting the Wallet

**Node Only** (no mining):
```bash
./build/bin/bitcoin-qt
```

**With RPC** (for external miners):
```bash
./build/bin/bitcoin-qt -server
```

**Command Line Alternative**:
```bash
./build/bin/bitcoind
```

### Mining Requirements

**For Mining Operations**:
- Wallet with P2WPKH addresses and private keys
- External plotter (`pocx_plotter`) for plot generation
- External miner (`pocx_miner`) for mining

**For Pool Mining**:
- Create forging assignment to pool address
- No wallet needed on the mining machine; the pool's node holds the forging key in its wallet

---

## Currency Units

### Unit Display

Bitcoin-PoCX uses the currency unit **BTCX** (not BTC):

| Unit | Satoshis | 1 BTCX shown as |
|------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**GUI Settings**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Forging Assignment Dialog

### Accessing the Dialog

- **Toolbar Tab**: "Forging Assignment" in the main toolbar (visible when compiled with `ENABLE_POCX=ON`). A wallet must be loaded first: on first start click "Create a new wallet", then create a plot address under Receive with address type "Bech32 (SegWit)".
- **Window Size**: 600×450 pixels

### Dialog Modes

#### Mode 1: Create Assignment

**Purpose**: Delegate forging rights to pool or another address while retaining plot ownership.

**Use Cases**:
- Pool mining (assign to pool address)
- Cold storage (mining key separate from plot ownership)
- Shared infrastructure (delegate to hot wallet)

**Requirements**:
- Plot address (P2WPKH bech32, must own private key)
- Forging address (P2WPKH bech32, different from plot address)
- Wallet unlocked (if encrypted). The dialog does not prompt for the passphrase: unlock first in Window → Console with `walletpassphrase "your_passphrase" 300`
- Plot address has confirmed UTXOs

**Steps**:
1. Select "Create Assignment" mode
2. Choose plot address from dropdown or enter manually
3. Enter forging address (pool or delegate)
4. Click "Send Assignment" (labelled "Send Transaction" until a mode is selected; enabled when inputs are valid)
5. Transaction broadcast immediately
6. Assignment active after `nForgingAssignmentDelay` blocks:
   - Mainnet/Testnet: 30 blocks (~1 hour)
   - Regtest: 4 blocks (~8 minutes at 120s spacing)

**Transaction Fee**: Fixed at 10× `minRelayFee` in the GUI; the `create_assignment` / `revoke_assignment` RPCs accept an optional `fee_rate`

**Transaction Structure**:
- Input: UTXO from plot address (proves ownership)
- OP_RETURN output (46-byte script, 44-byte data payload): `POCX` marker + plot_address + forging_address
- Change output: Returned to wallet

#### Mode 2: Revoke Assignment

**Purpose**: Cancel forging assignment and return rights to plot owner.

**Requirements**:
- Plot address (must own private key)
- Plot is in ASSIGNED state (an ASSIGNING plot cannot be revoked until it activates; otherwise: "Cannot revoke assignment: plot is in ... state")
- Wallet unlocked (if encrypted); unlock as described under Mode 1
- Plot address has confirmed UTXOs

**Steps**:
1. Select "Revoke Assignment" mode
2. Choose plot address
3. Click "Send Revocation"
4. Transaction broadcast immediately
5. Revocation effective after `nForgingRevocationDelay` blocks:
   - Mainnet/Testnet: 720 blocks (~24 hours)
   - Regtest: 8 blocks (~16 minutes at 120s spacing)

**Effect**:
- Forging address can still forge during delay period
- Plot owner regains rights after revocation complete
- Can create new assignment afterward

**Transaction Structure**:
- Input: UTXO from plot address (proves ownership)
- OP_RETURN output (26-byte script, 24-byte data payload): `XCOP` marker + plot_address
- Change output: Returned to wallet

#### Mode 3: Check Assignment Status

**Purpose**: Query current assignment state for any plot address.

**Requirements**: Loaded wallet (read-only, no private keys or unlock needed). Without a wallet use `bitcoin-cli get_assignment`.

**Steps**:
1. Select "Check Assignment Status" mode
2. Enter plot address
3. Click "Check Status"
4. Status box displays current state with details

**State Indicators** (color-coded):

**Gray - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Orange - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Green - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Red-Orange - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Red - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Transaction History

### Assignment Transaction Display

- **Type**: "Assignment"
- **Icon**: Mining icon (same as mined blocks)
- **Address Column**: Plot address (address whose forging rights are being assigned)
- **Amount Column**: Transaction fee (negative, outgoing transaction)
- **Status Column**: Confirmation count (0-6+)

**Details** (when clicked):
- Transaction ID
- Assignment plot address
- Assignment forging address (parsed from OP_RETURN)
- Assignment activation height ("Pending confirmation" until confirmed)
- Transaction fee
- Timestamp

### Revocation Transaction Display

- **Type**: "Revocation"
- **Icon**: Mining icon
- **Address Column**: Plot address
- **Amount Column**: Transaction fee (negative)
- **Status Column**: Confirmation count

**Details** (when clicked):
- Transaction ID
- Revocation plot address
- Revocation effective height
- Transaction fee
- Timestamp

### Transaction Filtering

**Available Filters**:
- "All" (default, includes assignments/revocations)
- Date range
- Minimum amount
- Search by address
- Search by transaction ID
- Search by label (if address labeled)

**Note**: Assignment/Revocation transactions currently appear under "All" filter. Dedicated type filter not yet implemented.

### Transaction Sorting

**Sort Order** (by UI sort key):
- Sent (SendToAddress, SendToOther)
- Received (RecvWithAddress, RecvFromOther)
- Assignment (PoCXAssignment)
- Revocation (PoCXRevocation)
- Other / Generated

---

## Address Requirements

### P2WPKH (SegWit v0) Only

**Forging operations require**:
- Bech32 encoded addresses (starting with "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- P2WPKH (Pay-to-Witness-Public-Key-Hash) format
- 20-byte key hash

**NOT Supported**:
- P2PKH (legacy, starting with "b" on mainnet)
- P2SH (wrapped SegWit, starting with "d" on mainnet)
- P2TR (Taproot, starting with "pocx1p")

**Rationale**: PoCX block signatures require specific witness v0 format for proof validation.

### Address Dropdown Filtering

**Plot Address ComboBox**:
- Automatically populated with wallet's receiving addresses
- Filters out non-P2WPKH addresses
- Shows format: "Label (address)" if labeled, otherwise just address
- First item: "-- Enter custom address --" for manual entry

**Manual Entry**:
- Validates format when entered
- Must be valid bech32 P2WPKH
- Button disabled if invalid format

### Validation Error Messages

**Dialog Errors**:
- "Plot address must be segwit v0 (bech32)"
- Invalid forging address silently disables the Send button
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (wallet is locked; the RPCs report "Error: Please enter the wallet passphrase with walletpassphrase first." instead)

---

## Mining Integration

### Setup Requirements

**Node Configuration**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Wallet Requirements**:
- P2WPKH addresses for plot ownership
- Private key of the plot address (or of the forging address while an assignment is active)
- Confirmed UTXOs for transaction creation

**External Tools**:
- `pocx_plotter`: Generate plot files
- `pocx_miner`: Scan plots and submit nonces

### Workflow

#### Solo Mining

1. **Generate Plot Files**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. The optional `-x <scaling_level>` sets the plot's scaling level (default: 1).

2. **Start Node** with RPC enabled:
   ```bash
   bitcoin-qt -server
   ```

3. **Configure Miner** in `miner_config.yaml`:
   - Under `chains:` set the node RPC endpoint (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), cookie authentication (`rpc_auth` with `type: cookie` and `cookie_path` pointing to the `.cookie` file in the node's data directory) and `submission_mode: wallet`
   - List the plot file directories under `plot_dirs:`

4. **Start Mining**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Monitor**:
   - Miner calls `get_mining_info` every block
   - Scans plots for best deadline
   - Calls `submit_nonce` when solution found
   - Node validates and forges block automatically

#### Pool Mining

1. **Generate Plot Files** (same as solo mining)

2. **Create Forging Assignment**:
   - Open Forging Assignment Dialog
   - Select plot address
   - Enter pool's forging address
   - Click "Send Assignment"
   - Wait for activation delay (30 blocks mainnet/testnet)

3. **Configure Miner**:
   - Point to **pool** endpoint (not local node)
   - Pool handles `submit_nonce` to chain

4. **Pool Operation**:
   - Pool wallet has forging address private keys
   - Pool validates submissions from miners
   - Pool calls `submit_nonce` to blockchain
   - Pool distributes rewards per pool policy

### Coinbase Rewards

**No Assignment**:
- Coinbase pays plot owner address directly
- Check balance in plot address

**With Assignment**:
- Coinbase pays forging address
- Pool receives rewards
- Miner receives share from pool

This is the node's default. A pool can pay participants directly through the `coinbase_outputs` parameter of `submit_nonce`, and the coinbase destination is not consensus-enforced.

**Reward Schedule**:
- Initial: 10 BTCX per block
- Halving: Every 1050000 blocks (~4 years)
- Schedule: 10 → 5 → 2.5 → 1.25 → ...

---

## Troubleshooting

### Common Issues

#### "Cannot create transactions with watch-only wallet"

- **Cause**: The loaded wallet was created with private keys disabled
- **Solution**: Open or create a wallet that has private keys enabled (File → Create Wallet…, leave "Disable Private Keys" unchecked), import the plot key there with the `importdescriptors` RPC (e.g. a `wpkh(<WIF>)` descriptor), and select that wallet

#### "Cannot create assignment: plot is in ... state"

- **Cause**: Plot is not in UNASSIGNED or REVOKED state
- **Solution**:

1. Revoke existing assignment
2. Wait for revocation delay (720 blocks mainnet/testnet, 8 blocks regtest)
3. Create new assignment

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Cause**: Address not P2WPKH bech32
- **Solution**:
  - Use addresses starting with "pocx1q" (mainnet) or "tpocx1q" (testnet)
  - Generate new address if needed: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Cause**: Network mempool congestion or fee too low for relay
- **Solution**:
  - Use the `create_assignment` / `revoke_assignment` RPC with a higher `fee_rate` (the dialog's fee is fixed)
  - Wait for mempool clearance

#### "ASSIGNING - Assignment pending activation"

- **Cause**: Activation delay not yet elapsed
- **Solution**:
  - Check status: blocks remaining until activation
  - Wait for delay period to complete

#### "No coins available at the plot address"

- **Cause**: Plot address has no confirmed UTXOs
- **Solution**:

1. Send funds to plot address
2. Wait for 1 confirmation
3. Retry assignment creation

### Debug Steps

1. **Check Wallet Status**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Verify Address Ownership**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Check: "ismine": true, "solvable": true
   ```

3. **Check Assignment Status**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **View Recent Transactions**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Check Node Sync**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verify: blocks == headers (fully synced)
   ```

---

## Security Best Practices

### Plot Address Security

**Key Management**:
- Store plot address private keys securely
- Assignment transactions prove ownership via signature
- Only plot owner can create/revoke assignments

**Backup**:
- Backup wallet regularly (`backupwallet`)
- Store wallet.dat in secure location

### Forging Address Delegation

**Security Model**:
- Forging address receives block rewards
- Forging address can sign blocks (mining)
- Forging address **cannot** modify or revoke assignment
- Plot owner retains full control

**Use Cases**:
- **Hot Wallet Delegation**: Plot key in cold storage, forging key in hot wallet for mining
- **Pool Mining**: Delegate to pool, retain plot ownership
- **Shared Infrastructure**: Multiple miners, one forging address

### Network Time Synchronization

**Importance**:
- PoCX consensus requires accurate time
- Clock drift >10s triggers warning
- Clock drift >15s prevents mining

**Solution**:
- Keep system clock synchronized with NTP
- Monitor: `bitcoin-cli getnetworkinfo` for time offset warnings
- Use reliable NTP servers

### Assignment Delays

**Activation Delay** (30 blocks mainnet/testnet):
- Prevents rapid reassignment during chain forks
- Allows network to reach consensus
- Cannot be bypassed

**Revocation Delay** (720 blocks mainnet/testnet):
- Provides stability for mining pools
- Prevents assignment "griefing" attacks
- Forging address remains active during delay

### Wallet Encryption

**Enable Encryption**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Unlock for Transactions**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Best Practices**:
- Use strong passphrase (20+ characters)
- Don't store passphrase in plain text
- Lock the wallet after creating assignments, unless this node solo-mines: block signing needs the wallet unlocked. A solo-mining node must stay unlocked (`walletpassphrase "your_passphrase" <seconds>` with a timeout that covers the mining session); otherwise `submit_nonce` fails with "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Code References

- **Forging Assignment Dialog**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Transaction Display**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Transaction Parsing**: `src/qt/transactionrecord.cpp`
- **Wallet Integration**: `src/pocx/assignments/transactions.cpp`
- **Assignment RPCs**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI Main**: `src/qt/bitcoingui.cpp`

---

## Cross-References

Related chapters:
- [Chapter 3: Consensus and Mining](3-consensus-and-mining.md) - Mining process
- [Chapter 4: Forging Assignments](4-forging-assignments.md) - Assignment architecture
- [Chapter 6: Network Parameters](6-network-parameters.md) - Assignment delay values
- [Chapter 7: RPC Reference](7-rpc-reference.md) - RPC command details

---

[← Previous: RPC Reference](7-rpc-reference.md) | [📘 Table of Contents](index.md)
