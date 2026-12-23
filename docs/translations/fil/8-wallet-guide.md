[← Nakaraan: Sanggunian ng RPC](7-rpc-reference.md) | [📘 Talaan ng mga Nilalaman](index.md)

---

# Kabanata 8: Gabay sa Wallet at GUI ng Gumagamit

Kumpletong gabay sa Bitcoin-PoCX Qt wallet at pamamahala ng forging assignment.

---

## Talaan ng mga Nilalaman

1. [Pangkalahatang-tanaw](#pangkalahatang-tanaw)
2. [Mga Yunit ng Pera](#mga-yunit-ng-pera)
3. [Dialog ng Forging Assignment](#dialog-ng-forging-assignment)
4. [Kasaysayan ng Transaksyon](#kasaysayan-ng-transaksyon)
5. [Mga Kinakailangan sa Address](#mga-kinakailangan-sa-address)
6. [Integrasyon sa Mining](#integrasyon-sa-mining)
7. [Pag-troubleshoot](#pag-troubleshoot)
8. [Mga Pinakamahusay na Kasanayan sa Seguridad](#mga-pinakamahusay-na-kasanayan-sa-seguridad)

---

## Pangkalahatang-tanaw

### Mga Tampok ng Bitcoin-PoCX Wallet

Ang Bitcoin-PoCX Qt wallet (`bitcoin-qt`) ay nagbibigay ng:
- Standard na functionality ng Bitcoin Core wallet (magpadala, makatanggap, pamamahala ng transaksyon)
- **Forging Assignment Manager**: GUI para sa paggawa/pag-revoke ng mga plot assignment
- **Mga Tampok sa Mining**: Ang mga Mining RPC at forging assignment ay laging available kapag na-compile na may `ENABLE_POCX=ON`
- **Kasaysayan ng Transaksyon**: Display ng assignment at revocation transaction

### Pagpapaandar ng Wallet

**Node Lamang** (walang mining):
```bash
./build/bin/bitcoin-qt
```

**May RPC** (para sa mga external miner):
```bash
./build/bin/bitcoin-qt -server
```

**Alternatibong Command Line**:
```bash
./build/bin/bitcoind
```

### Mga Kinakailangan sa Mining

**Para sa mga Operasyon ng Mining**:
- Wallet na may mga P2WPKH address at private key
- External plotter (`pocx_plotter`) para sa plot generation
- External miner (`pocx_miner`) para sa mining

**Para sa Pool Mining**:
- Gumawa ng forging assignment sa pool address
- Hindi kailangan ng wallet sa mining machine; ang node ng pool ang may hawak ng forging key sa wallet nito

---

## Mga Yunit ng Pera

### Display ng Yunit

Ginagamit ng Bitcoin-PoCX ang yunit ng pera na **BTCX** (hindi BTC):

| Yunit | Satoshi | Pagpapakita ng 1 BTCX |
|------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**Mga Setting ng GUI**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Dialog ng Forging Assignment

### Pag-access sa Dialog

- **Toolbar Tab**: "Forging Assignment" sa pangunahing toolbar (nakikita kapag na-compile na may `ENABLE_POCX=ON`). Dapat munang may naka-load na wallet: sa unang pagsisimula, i-click ang "Create a new wallet", pagkatapos ay gumawa ng plot address sa ilalim ng Receive na may address type na "Bech32 (SegWit)".
- **Laki ng Window**: 600×450 pixel

### Mga Mode ng Dialog

#### Mode 1: Gumawa ng Assignment

**Layunin**: Magdelega ng mga karapatan sa forging sa pool o ibang address habang pinapanatili ang pagmamay-ari ng plot.

**Mga Kaso ng Paggamit**:
- Pool mining (mag-assign sa pool address)
- Cold storage (ang mining key ay hiwalay sa pagmamay-ari ng plot)
- Shared infrastructure (magdelega sa hot wallet)

**Mga Kinakailangan**:
- Plot address (P2WPKH bech32, dapat nagmamay-ari ng private key)
- Forging address (P2WPKH bech32, iba sa plot address)
- Naka-unlock ang wallet (kung naka-encrypt). Hindi hinihingi ng dialog ang passphrase: i-unlock muna sa Window → Console gamit ang `walletpassphrase "your_passphrase" 300`
- Ang plot address ay may mga nakumpirmang UTXO

**Mga Hakbang**:
1. Piliin ang "Create Assignment" mode
2. Pumili ng plot address mula sa dropdown o manual na ilagay
3. Ilagay ang forging address (pool o delegado)
4. I-click ang "Send Assignment" (may label na "Send Transaction" hanggang may mapiling mode; na-e-enable kapag valid ang mga input)
5. Agad na ibino-broadcast ang transaksyon
6. Nagiging aktibo ang assignment pagkatapos ng `nForgingAssignmentDelay` block:
   - Mainnet/Testnet: 30 block (~1 oras)
   - Regtest: 4 block (~8 minuto sa 120s na spacing)

**Transaction Fee**: Nakapirmi sa 10× `minRelayFee` sa GUI; tumatanggap ang mga RPC na `create_assignment` / `revoke_assignment` ng opsyonal na `fee_rate`

**Istruktura ng Transaksyon**:
- Input: UTXO mula sa plot address (nagpapatunay ng pagmamay-ari)
- OP_RETURN output (46-byte na script, 44-byte na data payload): `POCX` marker + plot_address + forging_address
- Change output: Ibinabalik sa wallet

#### Mode 2: Mag-revoke ng Assignment

**Layunin**: Kanselahin ang forging assignment at ibalik ang mga karapatan sa may-ari ng plot.

**Mga Kinakailangan**:
- Plot address (dapat nagmamay-ari ng private key)
- Ang plot ay nasa ASSIGNED state (ang ASSIGNING na plot ay hindi maaaring i-revoke hangga't hindi ito nag-a-activate; kung hindi: "Cannot revoke assignment: plot is in ... state")
- Naka-unlock ang wallet (kung naka-encrypt); i-unlock gaya ng inilarawan sa Mode 1
- Ang plot address ay may mga nakumpirmang UTXO

**Mga Hakbang**:
1. Piliin ang "Revoke Assignment" mode
2. Pumili ng plot address
3. I-click ang "Send Revocation"
4. Agad na ibino-broadcast ang transaksyon
5. Nagiging epektibo ang revocation pagkatapos ng `nForgingRevocationDelay` block:
   - Mainnet/Testnet: 720 block (~24 oras)
   - Regtest: 8 block (~16 minuto sa 120s na spacing)

**Epekto**:
- Ang forging address ay maaari pa ring mag-forge sa panahon ng delay period
- Ang may-ari ng plot ay nakukuha ulit ang mga karapatan pagkatapos makumpleto ang revocation
- Maaaring gumawa ng bagong assignment pagkatapos

**Istruktura ng Transaksyon**:
- Input: UTXO mula sa plot address (nagpapatunay ng pagmamay-ari)
- OP_RETURN output (26-byte na script, 24-byte na data payload): `XCOP` marker + plot_address
- Change output: Ibinabalik sa wallet

#### Mode 3: Suriin ang Assignment Status

**Layunin**: I-query ang kasalukuyang assignment state para sa anumang plot address.

**Mga Kinakailangan**: Naka-load na wallet (read-only, hindi kailangan ng mga private key o pag-unlock). Kung walang wallet, gamitin ang `bitcoin-cli get_assignment`.

**Mga Hakbang**:
1. Piliin ang "Check Assignment Status" mode
2. Ilagay ang plot address
3. I-click ang "Check Status"
4. Ang status box ay nagpapakita ng kasalukuyang state na may mga detalye

**Mga State Indicator** (may-kulay na coding):

**Abo - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Kahel - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Berde - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Pula-Kahel - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Pula - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Kasaysayan ng Transaksyon

### Display ng Assignment Transaction

- **Uri**: "Assignment"
- **Icon**: Mining icon (pareho sa mga mined block)
- **Address Column**: Plot address (address na ang mga karapatan sa forging ay ina-assign)
- **Amount Column**: Transaction fee (negatibo, papalabas na transaksyon)
- **Status Column**: Bilang ng confirmation (0-6+)

**Mga Detalye** (kapag nag-click):
- Transaction ID
- Plot address ng assignment
- Forging address ng assignment (na-parse mula sa OP_RETURN)
- Activation height ng assignment ("Pending confirmation" hanggang makumpirma)
- Transaction fee
- Timestamp

### Display ng Revocation Transaction

- **Uri**: "Revocation"
- **Icon**: Mining icon
- **Address Column**: Plot address
- **Amount Column**: Transaction fee (negatibo)
- **Status Column**: Bilang ng confirmation

**Mga Detalye** (kapag nag-click):
- Transaction ID
- Plot address ng revocation
- Height kung kailan epektibo ang revocation
- Transaction fee
- Timestamp

### Pag-filter ng Transaksyon

**Mga Available na Filter**:
- "All" (default, kasama ang mga assignment/revocation)
- Saklaw ng petsa
- Minimum na halaga
- Paghahanap ayon sa address
- Paghahanap ayon sa transaction ID
- Paghahanap ayon sa label (kung naka-label ang address)

**Tandaan**: Ang mga Assignment/Revocation transaction ay kasalukuyang lumalabas sa ilalim ng "All" filter. Hindi pa naipapatupad ang dedikadong type filter.

### Pag-sort ng Transaksyon

**Pagkakasunud-sunod ng Pag-sort** (ayon sa UI sort key):
- Ipinadala (SendToAddress, SendToOther)
- Natanggap (RecvWithAddress, RecvFromOther)
- Assignment (PoCXAssignment)
- Revocation (PoCXRevocation)
- Iba pa / Generated

---

## Mga Kinakailangan sa Address

### P2WPKH (SegWit v0) Lamang

**Kinakailangan ng mga forging operation ang**:
- Mga Bech32 encoded address (nagsisimula sa "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- Format na P2WPKH (Pay-to-Witness-Public-Key-Hash)
- 20-byte na key hash

**HINDI Sinusuportahan**:
- P2PKH (legacy, nagsisimula sa "b" sa mainnet)
- P2SH (wrapped SegWit, nagsisimula sa "d" sa mainnet)
- P2TR (Taproot, nagsisimula sa "pocx1p")

**Rasyonal**: Ang mga PoCX block signature ay nangangailangan ng tiyak na witness v0 format para sa proof validation.

### Pag-filter ng Address Dropdown

**Plot Address ComboBox**:
- Awtomatikong napupunan ng mga receiving address ng wallet
- Inalis ang mga hindi P2WPKH address
- Ipinapakita ang format: "Label (address)" kung naka-label, kung hindi ay address lamang
- Unang item: "-- Enter custom address --" para sa manual entry

**Manual na Paglalagay**:
- Vine-validate ang format kapag inilagay
- Dapat valid na bech32 P2WPKH
- Naka-disable ang button kung invalid ang format

### Mga Mensahe ng Validation Error

**Mga Dialog Error**:
- "Plot address must be segwit v0 (bech32)"
- Ang invalid na forging address ay tahimik na nagdi-disable sa Send button
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (naka-lock ang wallet; sa halip nito, iniuulat ng mga RPC ang "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Integrasyon sa Mining

### Mga Kinakailangan sa Setup

**Configuration ng Node**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Mga Kinakailangan ng Wallet**:
- Mga P2WPKH address para sa pagmamay-ari ng plot
- Private key ng plot address (o ng forging address habang aktibo ang isang assignment)
- Mga nakumpirmang UTXO para sa paggawa ng transaksyon

**Mga External Tool**:
- `pocx_plotter`: Mag-generate ng mga plot file
- `pocx_miner`: I-scan ang mga plot at magsumite ng mga nonce

### Workflow

#### Solo na Mining

1. **Mag-generate ng mga Plot File**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. Itinatakda ng opsyonal na `-x <scaling_level>` ang scaling level ng plot (default: 1).

2. **Simulan ang Node** na naka-enable ang RPC:
   ```bash
   bitcoin-qt -server
   ```

3. **I-configure ang Miner** sa `miner_config.yaml`:
   - Sa ilalim ng `chains:`, itakda ang node RPC endpoint (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), ang cookie authentication (`rpc_auth` na may `type: cookie` at `cookie_path` na nakaturo sa `.cookie` file sa data directory ng node) at `submission_mode: wallet`
   - Ilista ang mga direktoryo ng plot file sa ilalim ng `plot_dirs:`

4. **Simulan ang Mining**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Subaybayan**:
   - Tinatawagan ng miner ang `get_mining_info` bawat block
   - Ini-scan ang mga plot para sa pinakamahusay na deadline
   - Tinatawagan ang `submit_nonce` kapag may nakitang solusyon
   - Awtomatikong vine-validate ng node at nag-forge ng block

#### Mining sa Pool

1. **Mag-generate ng mga Plot File** (pareho sa solo mining)

2. **Gumawa ng Forging Assignment**:
   - Buksan ang Forging Assignment Dialog
   - Piliin ang plot address
   - Ilagay ang forging address ng pool
   - I-click ang "Send Assignment"
   - Maghintay ng activation delay (30 block mainnet/testnet)

3. **I-configure ang Miner**:
   - Ituro sa **pool** endpoint (hindi lokal na node)
   - Hinahawakan ng pool ang `submit_nonce` sa chain

4. **Operasyon ng Pool**:
   - Ang pool wallet ay may mga private key ng forging address
   - Vine-validate ng pool ang mga submission mula sa mga miner
   - Tinatawagan ng pool ang `submit_nonce` sa blockchain
   - Ibinahagi ng pool ang mga reward ayon sa polisiya ng pool

### Mga Coinbase Reward

**Walang Assignment**:
- Direktang nagbabayad ang coinbase sa plot owner address
- Suriin ang balanse sa plot address

**May Assignment**:
- Nagbabayad ang coinbase sa forging address
- Natatanggap ng pool ang mga reward
- Natatanggap ng miner ang bahagi mula sa pool

Ito ang default ng node. Maaaring direktang bayaran ng pool ang mga kalahok sa pamamagitan ng parameter na `coinbase_outputs` ng `submit_nonce`, at ang destinasyon ng coinbase ay hindi ipinapatupad ng consensus.

**Iskedyul ng Reward**:
- Panimula: 10 BTCX bawat block
- Halving: Bawat 1050000 block (~4 na taon)
- Iskedyul: 10 → 5 → 2.5 → 1.25 → ...

---

## Pag-troubleshoot

### Mga Karaniwang Isyu

#### "Cannot create transactions with watch-only wallet"

- **Sanhi**: Ang naka-load na wallet ay ginawa nang naka-disable ang mga private key
- **Solusyon**: Magbukas o gumawa ng wallet na naka-enable ang mga private key (File → Create Wallet…, iwanang walang check ang "Disable Private Keys"), i-import doon ang plot key gamit ang `importdescriptors` RPC (hal. isang `wpkh(<WIF>)` descriptor), at piliin ang wallet na iyon

#### "Cannot create assignment: plot is in ... state"

- **Sanhi**: Ang plot ay wala sa UNASSIGNED o REVOKED state
- **Solusyon**:

1. I-revoke ang kasalukuyang assignment
2. Hintayin ang revocation delay (720 block mainnet/testnet, 8 block regtest)
3. Gumawa ng bagong assignment

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Sanhi**: Hindi P2WPKH bech32 ang address
- **Solusyon**:
  - Gumamit ng mga address na nagsisimula sa "pocx1q" (mainnet) o "tpocx1q" (testnet)
  - Mag-generate ng bagong address kung kailangan: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Sanhi**: Congestion ng network mempool o masyadong mababa ang fee para sa relay
- **Solusyon**:
  - Gamitin ang RPC na `create_assignment` / `revoke_assignment` na may mas mataas na `fee_rate` (nakapirmi ang fee ng dialog)
  - Maghintay na ma-clear ang mempool

#### "ASSIGNING - Assignment pending activation"

- **Sanhi**: Hindi pa lumipas ang activation delay
- **Solusyon**:
  - Suriin ang status: ilang block ang natitira bago ma-activate
  - Maghintay na makumpleto ang delay period

#### "No coins available at the plot address"

- **Sanhi**: Walang nakumpirmang UTXO ang plot address
- **Solusyon**:

1. Magpadala ng pondo sa plot address
2. Maghintay ng 1 confirmation
3. Subukang muli ang paggawa ng assignment

### Mga Hakbang sa Debug

1. **Suriin ang Wallet Status**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **I-verify ang Pagmamay-ari ng Address**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Suriin: "ismine": true, "solvable": true
   ```

3. **Suriin ang Assignment Status**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Tingnan ang mga Kamakailang Transaksyon**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Suriin ang Node Sync**:
   ```bash
   bitcoin-cli getblockchaininfo
   # I-verify: blocks == headers (ganap na na-sync)
   ```

---

## Mga Pinakamahusay na Kasanayan sa Seguridad

### Seguridad ng Plot Address

**Pamamahala ng Key**:
- I-store nang secure ang mga private key ng plot address
- Ang mga assignment transaction ay nagpapatunay ng pagmamay-ari sa pamamagitan ng signature
- Tanging ang may-ari ng plot lamang ang maaaring gumawa/mag-revoke ng mga assignment

**Backup**:
- Regular na i-backup ang wallet (`backupwallet`)
- I-store ang wallet.dat sa secure na lokasyon

### Pag-delegate ng Forging Address

**Modelo ng Seguridad**:
- Natatanggap ng forging address ang mga block reward
- Maaaring lagdaan ng forging address ang mga block (mining)
- Ang forging address ay **hindi maaaring** baguhin o i-revoke ang assignment
- Pinapanatili ng may-ari ng plot ang buong kontrol

**Mga Kaso ng Paggamit**:
- **Hot Wallet Delegation**: Ang plot key ay nasa cold storage, ang forging key ay nasa hot wallet para sa mining
- **Pool Mining**: Magdelega sa pool, panatilihin ang pagmamay-ari ng plot
- **Shared Infrastructure**: Maraming miner, isang forging address

### Sinkronisasyon ng Oras ng Network

**Kahalagahan**:
- Ang consensus ng PoCX ay nangangailangan ng tumpak na oras
- Ang clock drift na >10s ay nag-trigger ng babala
- Ang clock drift na >15s ay pumipigil sa mining

**Solusyon**:
- Panatilihing naka-synchronize ang system clock sa NTP
- Subaybayan: `bitcoin-cli getnetworkinfo` para sa mga babala sa time offset
- Gumamit ng mga maaasahang NTP server

### Mga Assignment Delay

**Activation Delay** (30 block mainnet/testnet):
- Pumipigil sa mabilis na reassignment sa panahon ng mga chain fork
- Pinapayagan ang network na maabot ang consensus
- Hindi maaaring i-bypass

**Revocation Delay** (720 block mainnet/testnet):
- Nagbibigay ng katatagan para sa mga mining pool
- Pumipigil sa mga "griefing" attack ng assignment
- Ang forging address ay nananatiling aktibo sa panahon ng delay

### Encryption ng Wallet

**I-enable ang Encryption**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**I-unlock para sa mga Transaksyon**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Mga Pinakamahusay na Kasanayan**:
- Gumamit ng matibay na passphrase (20+ na karakter)
- Huwag i-store ang passphrase sa plain text
- I-lock ang wallet pagkatapos gumawa ng mga assignment, maliban kung nagso-solo mining ang node na ito: kailangang naka-unlock ang wallet para sa paglagda ng block. Dapat manatiling naka-unlock ang node na nagso-solo mining (`walletpassphrase "your_passphrase" <seconds>` na may timeout na sumasaklaw sa mining session); kung hindi, nabibigo ang `submit_nonce` na may "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Mga Sanggunian ng Code

- **Dialog ng Forging Assignment**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Display ng Transaksyon**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Pag-parse ng Transaksyon**: `src/qt/transactionrecord.cpp`
- **Integrasyon sa Wallet**: `src/pocx/assignments/transactions.cpp`
- **Mga Assignment RPC**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI Main**: `src/qt/bitcoingui.cpp`

---

## Mga Cross-Reference

Mga kaugnay na kabanata:
- [Kabanata 3: Consensus at Mining](3-consensus-and-mining.md) - Proseso ng mining
- [Kabanata 4: Mga Forging Assignment](4-forging-assignments.md) - Arkitektura ng assignment
- [Kabanata 6: Mga Parameter ng Network](6-network-parameters.md) - Mga halaga ng assignment delay
- [Kabanata 7: Sanggunian ng RPC](7-rpc-reference.md) - Mga detalye ng RPC command

---

[← Nakaraan: Sanggunian ng RPC](7-rpc-reference.md) | [📘 Talaan ng mga Nilalaman](index.md)
