[← Nakaraan: Mga Parameter ng Network](6-network-parameters.md) | [📘 Talaan ng mga Nilalaman](index.md) | [Susunod: Gabay sa Wallet →](8-wallet-guide.md)

---

# Kabanata 7: Sanggunian ng RPC Interface

Kumpletong sanggunian para sa mga RPC command ng Bitcoin-PoCX, kabilang ang mga mining RPC, pamamahala ng assignment, at binagong mga blockchain RPC.

---

## Talaan ng mga Nilalaman

1. [Configuration](#configuration)
2. [Mga PoCX Mining RPC](#mga-pocx-mining-rpc)
3. [Mga Assignment RPC](#mga-assignment-rpc)
4. [Mga Binagong Blockchain RPC](#mga-binagong-blockchain-rpc)
5. [Mga Naka-disable at Restricted na RPC](#mga-naka-disable-at-restricted-na-rpc)
6. [Mga Halimbawa ng Integrasyon](#mga-halimbawa-ng-integrasyon)
7. [Paghawak ng Error](#paghawak-ng-error)

---

## Configuration

### Mga Mining RPC

Ang `get_mining_info` ay laging available kapag na-compile na may `ENABLE_POCX=ON`; ang `submit_nonce` ay nangangailangan din ng build na may wallet (`ENABLE_WALLET`). Kinakailangan ang standard RPC authentication. Ang `submit_nonce` ay nililimitahan lamang ng submission queue (1000 entry); kapag puno ang queue, nabibigo ang call at dapat umulit ang miner.

**Implementasyon**: `src/pocx/rpc/mining.cpp`

---

## Mga PoCX Mining RPC

### get_mining_info

**Kategorya**: mining

**Kailangan ang Wallet**: Hindi

**Layunin**: Nagbabalik ng mga kasalukuyang mining parameter na kailangan ng mga external miner upang i-scan ang mga plot file at kalkulahin ang mga deadline.

**Mga Parameter**: Wala

**Mga Return Value**:
```jsonc
{
  "blocks": 12344,                           // numeric, kasalukuyang block height
  "currentblockweight": 4000,                // numeric, opsyonal (huling na-assemble na block)
  "currentblocktx": 0,                       // numeric, opsyonal (huling na-assemble na block)
  "pooledtx": 3,                             // numeric, mga transaksyon sa mempool
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // pangalan ng network
  "signet_challenge": "5121...",             // hex, signet lamang
  "generation_signature": "abc123...",       // hex, 64 na karakter
  "base_target": 36650387592,                // numeric
  "height": 12345,                           // numeric, susunod na block height
  "block_hash": "def456...",                 // hex, kasalukuyang chain tip
  "target_quality": 18446744073709551615,    // uint64_max (tinatanggap lahat ng solusyon)
  "minimum_compression_level": 1,            // numeric
  "target_compression_level": 2,             // numeric
  "warnings": []                             // array ng mga string (mga babala ng network at blockchain)
}
```

**Mga Paglalarawan ng Field**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Mga pangkalahatang field ng node, gaya ng sa `getmininginfo` ng Bitcoin Core
- `generation_signature`: Deterministic mining entropy para sa block height na ito
- `base_target`: Kasalukuyang difficulty (mas mataas = mas madali)
- `height`: Block height na dapat i-target ng mga miner
- `block_hash`: Hash ng kasalukuyang chain tip (ang parent ng block na mina-mine). Dapat ibalik nang walang pagbabago sa `submit_nonce`; ang mismatch ay tinatanggihan bilang stale
- `target_quality`: Quality threshold (kasalukuyang uint64_max, walang filtering)
- `minimum_compression_level`: Minimum na scaling level na tinatanggap
- `target_compression_level`: Inirerekomendang scaling level

**Mga Error Code**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Nag-i-import o nagri-reindex ng mga block ang node (hindi lumalabas sa normal na network sync)

**Halimbawa**:
```bash
bitcoin-cli get_mining_info
```

**Implementasyon**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategorya**: mining

**Kailangan ang Wallet**: Oo (para sa mga private key)

**Layunin**: Magsumite ng solusyon sa PoCX mining. Vine-validate ang proof, kinuqueue para sa time-bended forging, at awtomatikong gumagawa ng block sa naka-iskedyul na oras.

**Mga Parameter**:
1. `block_hash` (string hex, kinakailangan) - Hash ng kasalukuyang chain tip (`block_hash` mula sa `get_mining_info`)
2. `height` (numeric, kinakailangan) - Height ng block na mina-mine (`height` mula sa `get_mining_info`)
3. `generation_signature` (string hex, kinakailangan) - Generation signature (64 na karakter)
4. `base_target` (numeric, kinakailangan) - Base target para sa block na ito
5. `account_id` (string hex, kinakailangan) - Account ID (eksaktong 40 hex na karakter = 20 byte; hindi tinatanggap ang address)
6. `seed` (string hex, kinakailangan) - Plot seed (64 hex na karakter = 32 byte)
7. `nonce` (numeric, kinakailangan) - Mining nonce
8. `compression` (numeric, kinakailangan) - Scaling level ng plot; dapat nasa loob ng `minimum_compression_level`..`target_compression_level` mula sa `get_mining_info` (kasalukuyang 1-2)
9. `raw_quality` (numeric, kinakailangan) - Quality na kinalkula ng miner (advisory; kinakalkula ito ulit ng node)
10. `coinbase_outputs` (array, opsyonal) - Hati ng payout ng pool `[{"address": "...", "amount_sat": n}, ...]`; ang natitira (hindi nailaang reward kasama ang lahat ng fee) ay napupunta sa effective signer. Kapag hindi ibinigay = isang output sa effective signer

**Mga Return Value** (tagumpay):
```jsonc
{
  "raw_quality": 120,       // raw quality mula sa proof validation
  "poc_time": 45            // time-bended forge time sa segundo
}
```

Walang `accepted` na field. Sa pag-reject, **hindi** nagbabalik ng JSON object ang RPC — naghahagis ito ng `JSONRPCError` (tingnan ang Mga Error Code sa ibaba).

**Mga Hakbang ng Validation**:
1. **Format Validation** (fail-fast):
   - Account ID: eksaktong 40 hex na karakter
   - Seed: eksaktong 64 hex na karakter
2. **Context Validation**:
   - Ang block hash ay dapat tumugma sa kasalukuyang tip
   - Ang height ay dapat tumugma sa kasalukuyang tip + 1
   - Ang generation signature ay dapat tumugma sa kasalukuyan
   - Ang base target ay dapat tumugma sa kasalukuyan
3. **Wallet Verification**:
   - Tukuyin ang effective signer (suriin kung may mga aktibong assignment)
   - I-verify na ang wallet ay may private key para sa effective signer
4. **Proof Validation** (mahal):
   - I-validate ang PoCX proof na may mga compression bound
   - Kalkulahin ang raw quality
5. **Pagsusumite sa Scheduler**:
   - I-queue ang nonce para sa time-bended forging
   - Awtomatikong gagawin ang block sa forge_time

**Mga Error Code** (inihahagis bilang `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Invalid na format (account_id, seed), height mismatch (`"Invalid height: expected X, got Y"`), compression level na nasa labas ng [minimum, target], o maling anyo ng entry sa `coinbase_outputs`
- `RPC_VERIFY_REJECTED`: Block hash mismatch, generation signature mismatch, base target mismatch, o nabigo ang proof validation
- `RPC_INVALID_ADDRESS_OR_KEY`: Walang private key para sa effective signer, o invalid na address sa `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` na wala sa saklaw sa `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Naka-lock ang wallet na may hawak ng key ng effective signer (i-unlock gamit ang `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Puno ang submission queue
- `RPC_INTERNAL_ERROR`: Nabigong i-initialize ang PoCX scheduler

**Mga Proof Validation Error Code** (`error_code` sa mensaheng `PoCX validation failed: ...` ng isang `RPC_VERIFY_REJECTED` error; ang `-2`, `-107` at `-108` ay lumalabas lamang sa block validation, hindi kailanman mula sa `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Halimbawa**:
```bash
bitcoin-cli submit_nonce \
  "blockhash..." \
  12345 \
  "gensig..." \
  18325193796 \
  "1234567890abcdef1234567890abcdef12345678" \
  "seed..." \
  999888777 \
  1 \
  123456789
```

**Mga Tala**:
- Ang pagsusumite ay asynchronous - agad na bumabalik ang RPC, nag-forge ng block sa ibang pagkakataon
- Ang Time Bending ay nagde-delay ng mga magagandang solusyon upang payagan ang network-wide plot scanning
- Sistema ng assignment: kung naka-assign ang plot, ang wallet ay dapat may key ng forging address
- Ang mga compression bound ay dynamic na inaayos batay sa block height

**Implementasyon**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Mga Assignment RPC

### get_assignment

**Kategorya**: mining

**Kailangan ang Wallet**: Hindi

**Layunin**: I-query ang forging assignment status para sa isang plot address. Read-only, hindi kailangan ang wallet.

**Mga Parameter**:
1. `plot_address` (string, kinakailangan) - Plot address (bech32 P2WPKH format)
2. `height` (numeric, opsyonal) - Block height na i-query (default: kasalukuyang tip)

**Mga Return Value** (walang assignment):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Mga Return Value** (aktibong assignment):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": false
}
```

**Mga Return Value** (nagri-revoke):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "REVOKING",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": true,
  "revocation_txid": "def456...",
  "revocation_height": 12300,
  "revocation_effective_height": 13020
}
```

**Mga Return Value** (nakabinbing operasyon sa mempool, idinadagdag sa alinman sa nasa itaas):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": "",
  "pending": {
    "type": "assignment",
    "txid": "abc123...",
    "forging_address": "pocx1qforger..."
  }
}
```

Lumalabas lamang ang `pending` kapag walang ibinigay na `height` at ang mempool ay may hindi pa kumpirmadong assignment o revocation para sa plot. Ang `type` ay `"assignment"` o `"revocation"`; ang `forging_address` ay naroon lamang para sa isang assignment. Ang lahat ng iba pang field ay nananatiling kumpirmadong view.

**Mga Assignment State**:
- `UNASSIGNED`: Walang assignment
- `ASSIGNING`: Nakumpirma ang assignment tx, kasalukuyang nagaganap ang activation delay
- `ASSIGNED`: Aktibo ang assignment, naidelegado na ang mga karapatan sa forging
- `REVOKING`: Nakumpirma ang revocation tx, aktibo pa rin hanggang lumipas ang delay
- `REVOKED`: Kumpleto na ang revocation, ang mga karapatan sa forging ay bumalik sa may-ari ng plot

**Mga Error Code**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Invalid na address o hindi P2WPKH (bech32)

**Halimbawa**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementasyon**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategorya**: wallet

**Kailangan ang Wallet**: Oo (dapat na-load at naka-unlock)

**Layunin**: Gumawa ng forging assignment transaction upang magdelega ng mga karapatan sa forging sa ibang address (hal., mining pool).

**Mga Parameter**:
1. `plot_address` (string, kinakailangan) - Address ng may-ari ng plot (dapat nagmamay-ari ng private key, P2WPKH bech32)
2. `forging_address` (string, kinakailangan) - Address na ia-assign ng mga karapatan sa forging (P2WPKH bech32)
3. `fee_rate` (numeric, opsyonal) - Fee rate sa BTCX/kvB (default: `0` → standard na minimum-fee estimate ng wallet; ang 10× minRelayFee na default ay para lamang sa Qt GUI dialog, hindi sa RPC na ito)

**Mga Return Value**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Mga Kinakailangan**:
- Na-load at naka-unlock ang wallet
- Private key para sa plot_address na nasa wallet
- Ang parehong address ay dapat P2WPKH (bech32 format: pocx1q... mainnet, tpocx1q... testnet)
- Ang plot address ay dapat may mga nakumpirmang UTXO (nagpapatunay ng pagmamay-ari)
- Ang plot ay dapat UNASSIGNED o REVOKED (tinatanggihan ang plot na ASSIGNING, ASSIGNED o REVOKING; i-revoke muna at hintaying lumipas ang revocation delay)

**Istruktura ng Transaksyon**:
- Input: UTXO mula sa plot address (nagpapatunay ng pagmamay-ari)
- Output: OP_RETURN script (46 byte) = `OP_RETURN` opcode + 1-byte push length + 44-byte data payload (`POCX` marker 4 + plot_address 20 + forging_address 20)
- Output: Sukli na ibinabalik sa wallet

**Activation**:
- Ang assignment ay nagiging ASSIGNING sa confirmation
- Nagiging ASSIGNED pagkatapos ng `nForgingAssignmentDelay` block
- Pinipigilan ng delay ang mabilis na reassignment sa panahon ng mga chain fork

**Mga Error Code**:
- `RPC_WALLET_NOT_FOUND`: Walang available na wallet
- `RPC_WALLET_UNLOCK_NEEDED`: Naka-encrypt at naka-lock ang wallet
- `RPC_WALLET_ERROR`: Nabigong gumawa ng transaksyon (hindi P2WPKH na address, walang coin sa plot address, kulang ang pondo, fee estimation, paglagda)
- `RPC_TRANSACTION_REJECTED`: Tinanggihan ng lokal na mempool ang transaksyon (hal. `plot-not-available-for-assignment`, `assignment-conflict`); ina-abandon ito ng wallet, kaya magagastos muli ang plot coin

Kapag `-walletbroadcast=0`, ang transaksyon ay itinatala lamang sa wallet, hindi isinusumite, at walang mempool check na ginagawa.

**Halimbawa**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementasyon**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategorya**: wallet

**Kailangan ang Wallet**: Oo (dapat na-load at naka-unlock)

**Layunin**: Mag-revoke ng kasalukuyang forging assignment, ibinabalik ang mga karapatan sa forging sa may-ari ng plot.

**Mga Parameter**:
1. `plot_address` (string, kinakailangan) - Plot address (dapat nagmamay-ari ng private key, P2WPKH bech32)
2. `fee_rate` (numeric, opsyonal) - Fee rate sa BTCX/kvB (default: `0` → standard na minimum-fee estimate ng wallet; ang 10× minRelayFee na default ay para lamang sa Qt GUI dialog, hindi sa RPC na ito)

**Mga Return Value**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Mga Kinakailangan**:
- Na-load at naka-unlock ang wallet
- Private key para sa plot_address na nasa wallet
- Ang plot address ay dapat P2WPKH (bech32 format)
- Ang plot address ay dapat may mga nakumpirmang UTXO

**Istruktura ng Transaksyon**:
- Input: UTXO mula sa plot address (nagpapatunay ng pagmamay-ari)
- Output: OP_RETURN script (26 byte) = `OP_RETURN` opcode + 1-byte push length + 24-byte data payload (`XCOP` marker 4 + plot_address 20)
- Output: Sukli na ibinabalik sa wallet

**Epekto**:
- Nagti-transition ang state sa REVOKING kapag nakumpirma na ang revocation (hanggang doon, iniuulat ito ng `get_assignment` bilang `pending`)
- Ang forging address ay maaari pa ring mag-forge sa panahon ng delay period
- Nagiging REVOKED pagkatapos ng `nForgingRevocationDelay` block
- Ang may-ari ng plot ay maaaring mag-forge pagkatapos maging epektibo ang revocation
- Maaaring gumawa ng bagong assignment pagkatapos makumpleto ang revocation

**Mga Error Code**:
- `RPC_WALLET_NOT_FOUND`: Walang available na wallet
- `RPC_WALLET_UNLOCK_NEEDED`: Naka-encrypt at naka-lock ang wallet
- `RPC_WALLET_ERROR`: Nabigong gumawa ng transaksyon (hindi P2WPKH na address, walang coin sa plot address, kulang ang pondo, fee estimation, paglagda)
- `RPC_TRANSACTION_REJECTED`: Tinanggihan ng lokal na mempool ang transaksyon (hal. `cannot-revoke-inactive`, `revocation-conflict`); ina-abandon ito ng wallet, kaya magagastos muli ang plot coin

Kapag `-walletbroadcast=0`, ang transaksyon ay itinatala lamang sa wallet, hindi isinusumite, at walang mempool check na ginagawa.

**Halimbawa**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Mga Tala**:
- Tanging ASSIGNED na plot ang maaaring i-revoke; sa anumang ibang state, nabibigo ang call na may `RPC_TRANSACTION_REJECTED` at ina-abandon ang transaksyon
- Hindi maaaring kanselahin ang revocation kapag naisumite na

**Implementasyon**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Mga Binagong Blockchain RPC

### getdifficulty

**Mga Modipikasyon ng PoCX**:
- **Kalkulasyon**: `reference_base_target / current_base_target`
- **Sanggunian**: 1 TiB na kapasidad ng network (base_target = 36650387592)
- **Interpretasyon**: Tinatayang kapasidad ng network storage sa TiB
  - Halimbawa: `1.0` = ~1 TiB
  - Halimbawa: `1024.0` = ~1 PiB
- **Pagkakaiba sa PoW**: Kumakatawan sa kapasidad, hindi hash power

**Halimbawa**:
```bash
bitcoin-cli getdifficulty
# Nagbabalik ng: 2048.5 (network ~2 PiB)
```

**Implementasyon**: `src/rpc/blockchain.cpp`

---

### getblockheader

**Mga Idinagdag na Field ng PoCX**:
- `time_since_last_block` (numeric) - Mga segundo mula noong nakaraang block (idinagdag kasabay ng mediantime)
- `poc_time` (numeric) - Time-bended forge time sa segundo
- `base_target` (numeric) - Base target ng PoCX difficulty
- `generation_signature` (string hex) - Ang generation signature
- `pocx_proof` (object):
  - `account_id` (string) - Plot account bilang bech32 address
  - `seed` (string hex) - Plot seed (32 byte)
  - `nonce` (numeric) - Mining nonce
  - `compression` (numeric) - Scaling level na ginamit
  - `quality` (numeric) - Idineklarang quality value
- `pubkey` (string hex) - Public key ng block signer (33 byte)
- `signer_address` (string, opsyonal) - Address ng block signer (naroon lamang kung valid ang pubkey)
- `signature` (string hex) - Block signature (65 byte)

**Mga Inalis na Field ng PoCX**:
- `nonce`, `bits`, `target` - Inalis (tiyak sa PoW; pinapanatili ang `mediantime`)

**Halimbawa**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementasyon**: `src/rpc/blockchain.cpp`

---

### getblock

**Mga Modipikasyon ng PoCX**: Pareho sa getblockheader, kasama ang buong data ng transaksyon

**Halimbawa**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose na may mga detalye ng tx
```

**Implementasyon**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**Mga Idinagdag na Field ng PoCX**:
- `base_target` (numeric) - Kasalukuyang base target
- `generation_signature` (string hex) - Kasalukuyang generation signature

**Mga Binagong Field ng PoCX**:
- `difficulty` - Gumagamit ng kalkulasyon ng PoCX (batay sa kapasidad)

**Mga Inalis na Field ng PoCX**:
- `bits`, `target` - Inalis (tiyak sa PoW; pinapanatili ang `mediantime`)

**Halimbawa**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementasyon**: `src/rpc/blockchain.cpp`

---

### getchainstates

**Mga Idinagdag na Field ng PoCX** (bawat chainstate):
- `base_target` (numeric) - Base target ng PoCX difficulty
- `generation_signature` (string hex) - Generation signature ng PoCX

**Mga Inalis na Field ng PoCX**:
- `bits`, `target` - Inalis (tiyak sa PoW)

**Implementasyon**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**Mga Idinagdag na Field ng PoCX**:
- `pocx_type` (string, opsyonal) - `assignment` o `revocation` kung ang transaksyon ay may dalang PoCX OP_RETURN marker; wala kung hindi

**Implementasyon**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**Mga Idinagdag na Field ng PoCX**:
- `generation_signature` (string hex) - Para sa pool mining
- `base_target` (numeric) - Para sa pool mining

**Mga Inalis na Field ng PoCX**:
- `target` - Inalis (pinalitan ng `base_target`)
- `noncerange` - Inalis (tiyak sa PoW)
- `bits` - Inalis (tiyak sa PoW)

**Mga Tala**:
- Kasama pa rin ang buong data ng transaksyon para sa block construction
- Ginagamit ng mga pool server para sa coordinated mining

**Halimbawa**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementasyon**: `src/rpc/mining.cpp`

---

### submitblock

**Mga Modipikasyon ng PoCX**:
- Kung walang signature ang isinumiteng block, nilalagdaan ito ng node sa mismong lugar gamit ang wallet key ng effective signer (dapat naka-load at naka-unlock ang wallet na may hawak ng key na iyon)
- Ang block na may signature na ay pinoproseso nang walang pagbabago
- Inihahagis ang `RPC_INVALID_ADDRESS_OR_KEY` kung hindi malagdaan ang block

**Implementasyon**: `src/rpc/mining.cpp`

---

## Mga Naka-disable at Restricted na RPC

Ang mga sumusunod na RPC na tiyak sa PoW ay naka-disable o restricted sa PoCX mode:

### getnetworkhashps
- **Dahilan**: Hindi applicable ang hash rate sa Proof of Capacity
- **Alternatibo**: Gamitin ang `getdifficulty` para sa tantiya ng kapasidad ng network

### getmininginfo
- **Dahilan**: Nagbabalik ng impormasyong tiyak sa PoW
- **Alternatibo**: Gamitin ang `get_mining_info` (tiyak sa PoCX)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Katayuan**: Available bilang mga hidden command (ang `generatetoaddress`, `generatetodescriptor`, `generateblock` ay gumagana sa regtest para sa testing; ang `generate` ay isang stub na laging nagbabalik ng `RPC_METHOD_NOT_FOUND`, gaya ng sa Bitcoin Core)
- **Tandaan**: Sa regtest, ang mga command na ito ay nag-fo-forge ng mga block gamit ang isang deterministic na synthetic proof na nilagdaan ng built-in na regtest account; walang kasangkot na plot file at wallet. Kapag naka-set ang mocktime (`-mocktime` / `setmocktime`), iniuusad ang orasan sa forge time; kung hindi, nabibigo ang call na may "block not yet forgeable" hanggang lumipas ang deadline. Tingnan ang [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Production**: Gumamit ng external na plotter + miner + `submit_nonce`

**Implementasyon**: `src/rpc/mining.cpp`

---

## Mga Halimbawa ng Integrasyon

### Integrasyon ng External Miner

**Pangunahing Mining Loop**:
```python
import requests
import time

RPC_URL = "http://user:pass@localhost:8332"

def rpc_call(method, params=[]):
    payload = {
        "jsonrpc": "2.0",
        "id": "miner",
        "method": method,
        "params": params
    }
    response = requests.post(RPC_URL, json=payload).json()
    if response.get("error"):
        raise RuntimeError(f"{response['error']['code']}: {response['error']['message']}")
    return response["result"]

# Mining loop
while True:
    # 1. Kunin ang mga mining parameter
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. I-scan ang mga plot file (external implementation)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Isumite ang pinakamahusay na solusyon (naghahagis ang rpc_call ng RuntimeError sa pag-reject)
    try:
        result = rpc_call("submit_nonce", [
            info["block_hash"],
            height,
            gen_sig,
            base_target,
            best_nonce["account_id"],
            best_nonce["seed"],
            best_nonce["nonce"],
            best_nonce["compression"],
            best_nonce["raw_quality"]
        ])
        print(f"Solution accepted! Quality: {result['raw_quality']}, "
              f"Forge time: {result['poc_time']}s")
    except RuntimeError as e:
        print(f"Rejected: {e}")

    # 4. Maghintay ng susunod na block
    time.sleep(10)  # Poll interval
```

---

### Pattern ng Integrasyon ng Pool

**Workflow ng Pool Server**:
1. Ang mga miner ay gumagawa ng mga forging assignment sa pool address
2. Ang pool ay nagpapatakbo ng wallet na may mga key ng forging address
3. Tinatawagan ng pool ang `get_mining_info` at ipinamamahagi sa mga miner
4. Nagsusumite ang mga miner ng mga solusyon sa pamamagitan ng pool (hindi direkta sa chain)
5. Vine-validate ng pool at tinatawagan ang `submit_nonce` gamit ang mga key ng pool
6. Ibinahagi ng pool ang mga reward ayon sa polisiya ng pool

**Pamamahala ng Assignment**:
```bash
# Gumagawa ang miner ng assignment (mula sa wallet ng miner)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Maghintay ng activation (30 block mainnet)

# Sinusuri ng pool ang assignment status
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Maaari na ngayong magsumite ang pool ng mga nonce para sa plot na ito
# (ang pool wallet ay dapat may pocx1qpool... private key)
```

---

### Mga Query ng Block Explorer

**Pag-query ng PoCX Block Data**:
```bash
# Kunin ang pinakabagong block
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Kunin ang mga detalye ng block na may PoCX proof
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# I-extract ang mga field na tiyak sa PoCX
echo $BLOCK | jq '{
  height: .height,
  time_since_last: .time_since_last_block,
  poc_time: .poc_time,
  base_target: .base_target,
  generation_signature: .generation_signature,
  pocx_proof: .pocx_proof,
  signer_address: .signer_address,
  plot_address: .pocx_proof.account_id
}'
```

**Pagtukoy ng mga Assignment Transaction**:
```bash
# I-scan ang transaksyon para sa OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Suriin ang assignment marker (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Paghawak ng Error

### Mga Karaniwang Pattern ng Error

**Height Mismatch** (inihahagis na `RPC_INVALID_PARAMETER`, code -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Solusyon**: I-fetch ulit ang mining info, umusad ang chain

**Generation Signature Mismatch** (inihahagis na `RPC_VERIFY_REJECTED`, code -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Solusyon**: I-fetch ulit ang mining info, dumating ang bagong block

**Walang Private Key**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Solusyon**: I-import ang key para sa plot o forging address

**Nakabinbin ang Assignment Activation**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Solusyon**: Maghintay na lumipas ang activation delay

---

## Mga Sanggunian ng Code

- **Mga Mining RPC**: `src/pocx/rpc/mining.cpp`
- **Mga Assignment RPC**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Mga Blockchain RPC**: `src/rpc/blockchain.cpp`
- **Proof Validation**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Assignment State**: `src/pocx/assignments/assignment_state.cpp`
- **Paggawa ng Transaksyon**: `src/pocx/assignments/transactions.cpp`

---

## Mga Cross-Reference

Mga kaugnay na kabanata:
- [Kabanata 3: Consensus at Mining](3-consensus-and-mining.md) - Mga detalye ng proseso ng mining
- [Kabanata 4: Mga Forging Assignment](4-forging-assignments.md) - Arkitektura ng sistema ng assignment
- [Kabanata 6: Mga Parameter ng Network](6-network-parameters.md) - Mga halaga ng assignment delay
- [Kabanata 8: Gabay sa Wallet](8-wallet-guide.md) - GUI para sa pamamahala ng assignment

---

[← Nakaraan: Mga Parameter ng Network](6-network-parameters.md) | [📘 Talaan ng mga Nilalaman](index.md) | [Susunod: Gabay sa Wallet →](8-wallet-guide.md)
