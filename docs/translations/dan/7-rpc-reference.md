[<- Forrige: Netvaerksparametre](6-network-parameters.md) | [Indholdsfortegnelse](index.md) | [Naeste: Wallet-guide ->](8-wallet-guide.md)

---

# Kapitel 7: RPC-graensefladereference

Komplet reference til Bitcoin-PoCX RPC-kommandoer, inklusive mining-RPC'er, assignment-styring og modificerede blockchain-RPC'er.

---

## Indholdsfortegnelse

1. [Konfiguration](#konfiguration)
2. [PoCX Mining-RPC'er](#pocx-mining-rpcer)
3. [Assignment-RPC'er](#assignment-rpcer)
4. [Modificerede Blockchain-RPC'er](#modificerede-blockchain-rpcer)
5. [Deaktiverede RPC'er](#deaktiverede-rpcer)
6. [Integrationseksempler](#integrationseksempler)

---

## Konfiguration

### Mining-RPC'er

`get_mining_info` er altid tilgaengelig, nar der er kompileret med `ENABLE_POCX=ON`; `submit_nonce` kraever desuden et build med wallet-understottelse (`ENABLE_WALLET`). Standard RPC-godkendelse kraeves. Mining-RPC'er er rate-begraenset af kokapacitet.

**Implementering**: `src/pocx/rpc/mining.cpp`

---

## PoCX Mining-RPC'er

### get_mining_info

**Kategori**: mining
**Kraever wallet**: Nej

**Formal**: Returnerer nuvaerende miningparametre, der er nodvendige for, at eksterne minere kan scanne plotfiler og beregne deadlines.

**Parametre**: Ingen

**Returvaerdier**:
```json
{
  "blocks": 12344,                           // numerisk, nuvaerende blokhojde
  "currentblockweight": 4000,                // numerisk, valgfrit (senest samlede blok)
  "currentblocktx": 0,                       // numerisk, valgfrit (senest samlede blok)
  "pooledtx": 3,                             // numerisk, mempool-transaktioner
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // netvaerksnavn
  "signet_challenge": "5121...",             // hex, kun signet
  "generation_signature": "abc123...",       // hex, 64 tegn
  "base_target": 36650387592,                // numerisk
  "height": 12345,                           // numerisk, naeste blokhojde
  "block_hash": "def456...",                 // hex, forrige blok
  "target_quality": 18446744073709551615,    // uint64_max (alle losninger accepteres)
  "minimum_compression_level": 1,            // numerisk
  "target_compression_level": 2,             // numerisk
  "warnings": []                             // array af strenge (netvaerks- og blockchain-advarsler)
}
```

**Feltbeskrivelser**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Generelle node-felter, som i Bitcoin Cores `getmininginfo`
- `generation_signature`: Deterministisk miningentropy for denne blokhojde
- `base_target`: Nuvaerende svaerhed (hojere = lettere)
- `height`: Blokhojde minere bor sigte efter
- `block_hash`: Forrige blokhash (informativ)
- `target_quality`: Kvalitetsgraensevaerdi (i oejeblikket uint64_max, ingen filtrering)
- `minimum_compression_level`: Minimumkompression kraevet til validering
- `target_compression_level`: Anbefalet kompression til optimal mining

**Fejlkoder**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Noden importerer eller genindekserer blokke (udloses ikke under normal netvaerkssynkronisering)

**Eksempel**:
```bash
bitcoin-cli get_mining_info
```

**Implementering**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategori**: mining
**Kraever wallet**: Ja (til private nogler)

**Formal**: Indsend en PoCX-mininglosning. Validerer bevis, saetter i ko til time-bendet forging og opretter automatisk blok pa planlagt tidspunkt.

**Parameters**:
1. `block_hash` (string hex, required) - Previous block hash
2. `height` (numeric, required) - Block height
3. `generation_signature` (string hex, required) - Generation signature (64 characters)
4. `base_target` (numeric, required) - Base target for this block
5. `account_id` (string hex, required) - Account ID (praecis 40 hex-tegn = 20 bytes; en adresse accepteres ikke)
6. `seed` (string hex, required) - Plot seed (64 hex characters = 32 bytes)
7. `nonce` (numeric, required) - Mining nonce
8. `compression` (numeric, required) - Compression level used (1-6)
9. `raw_quality` (numeric, required) - Raw quality from proof validation
10. `coinbase_outputs` (array, valgfrit) - Pool-udbetalingsfordeling `[{"address": "...", "amount_sat": n}, ...]`; resten (ikke-fordelt belonning plus alle gebyrer) gar til den effektive underskriver. Udeladt = et enkelt output til den effektive underskriver

**Returvaerdier** (succes):
```json
{
  "raw_quality": 120,       // ra kvalitet fra bevisvalidering
  "poc_time": 45            // time-bendet forgetid i sekunder
}
```

Der er intet `accepted`-felt. Ved afvisning returnerer RPC'en **ikke** et JSON-objekt — den kaster en `JSONRPCError` (se Fejlkoder nedenfor).

**Valideringstrin**:
1. **Formatvalidering** (hurtig-fejl):
   - Konto-ID: praecis 40 hex-tegn
   - Seed: praecis 64 hex-tegn
2. **Kontekstvalidering**:
   - Hojde skal matche nuvaerende tip + 1
   - Generationssignatur skal matche nuvaerende
3. **Wallet-verifikation**:
   - Bestem effektiv underskriver (kontroller for aktive assignments)
   - Bekraeft wallet har privat nogle til effektiv underskriver
4. **Bevisvalidering** (dyr):
   - Valider PoCX-bevis med kompressionsgraenser
   - Beregn ra kvalitet
5. **Scheduler-indsendelse**:
   - Saet nonce i ko til time-bendet forging
   - Blok vil blive oprettet automatisk ved forge_time

**Fejlkoder** (kastet som `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Ugyldigt format (account_id, seed), hojdemismatch (`"Invalid height: expected X, got Y"`), kompressionsniveau uden for [minimum, mal] eller fejlformateret `coinbase_outputs`-post
- `RPC_VERIFY_REJECTED`: Blokhash-mismatch, generationssignaturmismatch, base target-mismatch eller bevisvalidering fejlede
- `RPC_INVALID_ADDRESS_OR_KEY`: Ingen privat nogle til effektiv underskriver eller ugyldig adresse i `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` uden for gyldigt interval i `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet'en, der holder den effektive underskrivers nogle, er last (las op med `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Indsendelsesenko fuld
- `RPC_INTERNAL_ERROR`: Kunne ikke initialisere PoCX-scheduler

**Bevisvalideringsfejlkoder**:
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Eksempel**:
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

**Bemaaerkninger**:
- Indsendelse er asynkron - RPC returnerer med det samme, blok forges senere
- Time Bending forsinker gode losninger for at tillade netvaerksdaekkende plotscanning
- Assignment-system: hvis plot tildelt, skal wallet have forging-adressenogle
- Kompressionsgraenser justeres dynamisk baseret pa blokhojde

**Implementering**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Assignment-RPC'er

### get_assignment

**Kategori**: mining
**Kraever wallet**: Nej

**Formal**: Foresporsel om forging assignment-status for en plotadresse. Skrivebeskyttet, ingen wallet kraevet.

**Parametre**:
1. `plot_address` (streng, kraevet) - Plotadresse (bech32 P2WPKH-format)
2. `height` (numerisk, valgfrit) - Blokhojde at foresporge (standard: nuvaerende tip)

**Returvaerdier** (ingen assignment):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Returvaerdier** (aktiv assignment):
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

**Returvaerdier** (tilbagekalder):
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

**Returvaerdier** (afventende operation i mempoolen, tilfojes til en hvilken som helst af ovenstaende):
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

`pending` vises kun, nar der ikke er angivet nogen `height`, og mempoolen indeholder en ubekraeftet assignment eller tilbagekaldelse for plottet. `type` er `"assignment"` eller `"revocation"`; `forging_address` er kun til stede for en assignment. Alle ovrige felter forbliver den bekraeftede visning.

**Assignment-tilstande**:
- `UNASSIGNED`: Ingen assignment eksisterer
- `ASSIGNING`: Assignment-tx bekraeftet, aktiveringsforsinkelse i gang
- `ASSIGNED`: Assignment aktiv, forging-rettigheder delegeret
- `REVOKING`: Tilbagekaldelses-tx bekraeftet, stadig aktiv indtil forsinkelse udlober
- `REVOKED`: Tilbagekaldelse faerdig, forging-rettigheder returneret til plotejer

**Fejlkoder**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Ugyldig adresse eller ikke P2WPKH (bech32)

**Eksempel**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementering**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategori**: wallet
**Kraever wallet**: Ja (skal vaere indlaest og oplast)

**Formal**: Opret forging assignment-transaktion for at delegere forging-rettigheder til en anden adresse (f.eks. miningpool).

**Parametre**:
1. `plot_address` (streng, kraevet) - Plotejeradresse (skal eje privat nogle, P2WPKH bech32)
2. `forging_address` (streng, kraevet) - Adresse at tildele forging-rettigheder til (P2WPKH bech32)
3. `fee_rate` (numerisk, valgfrit) - Gebyrsats i BTCX/kvB (standard: `0` → wallettens standard minimumsgebyr-estimat; standarden 10x minRelayFee gaelder kun for Qt GUI-dialogen, ikke for denne RPC)

**Returvaerdier**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Krav**:
- Wallet indlaest og oplast
- Privat nogle til plot_address i wallet
- Begge adresser skal vaere P2WPKH (bech32-format: pocx1q... mainnet, tpocx1q... testnet)
- Plotadresse skal have bekraeftede UTXO'er (beviser ejerskab)
- Plot ma ikke have aktiv assignment (brug tilbagekald forst)

**Transaktionsstruktur**:
- Input: UTXO fra plotadresse (beviser ejerskab)
- Output: OP_RETURN-script (46 bytes) = `OP_RETURN`-opcode + 1-byte push-laengde + 44-byte datapayload (`POCX`-markor 4 + plot_address 20 + forging_address 20)
- Output: Byttepenge returneret til wallet

**Aktivering**:
- Assignment bliver ASSIGNING ved bekraeftelse
- Bliver AKTIV efter `nForgingAssignmentDelay` blokke
- Forsinkelse forebygger hurtig omtildeling under kaedegafler

**Fejlkoder**:
- `RPC_WALLET_NOT_FOUND`: Ingen wallet tilgaengelig
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet krypteret og last
- `RPC_WALLET_ERROR`: Transaktionsoprettelse fejlede (ikke-P2WPKH-adresse, ingen coins pa plotadressen, utilstraekkelige midler, gebyrestimering, signering)
- `RPC_TRANSACTION_REJECTED`: Den lokale mempool afviste transaktionen (f.eks. `plot-not-available-for-assignment`, `assignment-conflict`); walleten opgiver den, sa plottets coin igen kan forbruges

Med `-walletbroadcast=0` registreres transaktionen kun i walleten, den indsendes ikke, og der foretages ingen mempool-kontrol.

**Eksempel**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementering**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategori**: wallet
**Kraever wallet**: Ja (skal vaere indlaest og oplast)

**Formal**: Tilbagekald eksisterende forging assignment, returnerer forging-rettigheder til plotejer.

**Parametre**:
1. `plot_address` (streng, kraevet) - Plotadresse (skal eje privat nogle, P2WPKH bech32)
2. `fee_rate` (numerisk, valgfrit) - Gebyrsats i BTCX/kvB (standard: `0` → wallettens standard minimumsgebyr-estimat; standarden 10x minRelayFee gaelder kun for Qt GUI-dialogen, ikke for denne RPC)

**Returvaerdier**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Krav**:
- Wallet indlaest og oplast
- Privat nogle til plot_address i wallet
- Plotadresse skal vaere P2WPKH (bech32-format)
- Plotadresse skal have bekraeftede UTXO'er

**Transaktionsstruktur**:
- Input: UTXO fra plotadresse (beviser ejerskab)
- Output: OP_RETURN-script (26 bytes) = `OP_RETURN`-opcode + 1-byte push-laengde + 24-byte datapayload (`XCOP`-markor 4 + plot_address 20)
- Output: Byttepenge returneret til wallet

**Effekt**:
- Tilstand overgår til REVOKING, nar tilbagekaldelsen er bekraeftet (indtil da rapporterer `get_assignment` den som `pending`)
- Forging-adresse kan stadig forge i forsinkelsesperiode
- Bliver REVOKED efter `nForgingRevocationDelay` blokke
- Plotejer kan forge efter tilbagekaldelse traeder i kraft
- Kan oprette ny assignment efter tilbagekaldelse er faerdig

**Fejlkoder**:
- `RPC_WALLET_NOT_FOUND`: Ingen wallet tilgaengelig
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet krypteret og last
- `RPC_WALLET_ERROR`: Transaktionsoprettelse fejlede (ikke-P2WPKH-adresse, ingen coins pa plotadressen, utilstraekkelige midler, gebyrestimering, signering)
- `RPC_TRANSACTION_REJECTED`: Den lokale mempool afviste transaktionen (f.eks. `cannot-revoke-inactive`, `revocation-conflict`); walleten opgiver den, sa plottets coin igen kan forbruges

Med `-walletbroadcast=0` registreres transaktionen kun i walleten, den indsendes ikke, og der foretages ingen mempool-kontrol.

**Eksempel**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Bemaaerkninger**:
- Kun et ASSIGNED-plot kan tilbagekaldes; i enhver anden tilstand fejler kaldet med `RPC_TRANSACTION_REJECTED`, og transaktionen opgives
- Kan ikke annullere tilbagekaldelse, nar den er indsendt

**Implementering**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Modificerede Blockchain-RPC'er

### getdifficulty

**PoCX-modifikationer**:
- **Beregning**: `reference_base_target / current_base_target`
- **Reference**: 1 TiB netvaerkskapacitet (base_target = 36650387592)
- **Fortolkning**: Estimeret netvaerkslagringskapacitet i TiB
  - Eksempel: `1.0` = ~1 TiB
  - Eksempel: `1024.0` = ~1 PiB
- **Forskel fra PoW**: Repraesenterer kapacitet, ikke hashkraft

**Eksempel**:
```bash
bitcoin-cli getdifficulty
# Returnerer: 2048.5 (netvaerk ~2 PiB)
```

**Implementering**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX-tilojede felter**:
- `time_since_last_block` (numerisk) - Sekunder siden forrige blok (tilfojet ved siden af mediantime)
- `poc_time` (numerisk) - Time-bendet forgetid i sekunder
- `base_target` (numerisk) - PoCX-svaerhed base target
- `generation_signature` (streng hex) - Generationssignatur
- `pocx_proof` (objekt):
  - `account_id` (string) - Plot account as bech32 address
  - `seed` (streng hex) - Plotseed (32 bytes)
  - `nonce` (numerisk) - Miningnonce
  - `compression` (numerisk) - Skaleringsniveau brugt
  - `quality` (numerisk) - Pastaet kvalitetsvaerdi
- `pubkey` (streng hex) - Blokunderskrivers offentlige nogle (33 bytes)
- `signer_address` (streng, valgfrit) - Blokunderskrivers adresse (kun til stede, hvis pubkey er gyldig)
- `signature` (streng hex) - Bloksignatur (65 bytes)

**PoCX-fjernede felter**:
- `nonce`, `bits`, `target` - Fjernet (PoW-specifikke; `mediantime` bevares)

**Eksempel**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementering**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX-modifikationer**: Samme som getblockheader, plus fulde transaktionsdata

**Eksempel**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose med tx-detaljer
```

**Implementering**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX-tilojede felter**:
- `base_target` (numerisk) - Nuvaerende base target
- `generation_signature` (streng hex) - Nuvaerende generationssignatur

**PoCX-modificerede felter**:
- `difficulty` - Bruger PoCX-beregning (kapacitetsbaseret)

**PoCX-fjernede felter**:
- `bits`, `target` - Fjernet (PoW-specifikke; `mediantime` bevares)

**Eksempel**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementering**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX-tilojede felter** (pr. chainstate):
- `base_target` (numerisk) - PoCX-svaerhed base target
- `generation_signature` (streng hex) - PoCX-generationssignatur

**PoCX-fjernede felter**:
- `bits`, `target` - Fjernet (PoW-specifikke)

**Implementering**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX-tilojede felter**:
- `pocx_type` (streng, valgfrit) - `assignment` eller `revocation`, hvis transaktionen baerer en PoCX OP_RETURN-markor; ellers fravaerende

**Implementering**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX-tilojede felter**:
- `generation_signature` (streng hex) - Til pool-mining
- `base_target` (numerisk) - Til pool-mining

**PoCX-fjernede felter**:
- `target` - Removed (replaced by `base_target`)
- `noncerange` - Fjernet (PoW-specifik)
- `bits` - Fjernet (PoW-specifik)

**Bemaaerkninger**:
- Inkluderer stadig fulde transaktionsdata til blokkonstruktion
- Brugt af pool-servere til koordineret mining

**Eksempel**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementering**: `src/rpc/mining.cpp`

---

## Deaktiverede RPC'er

Folgende PoW-specifikke RPC'er er **deaktiveret** i PoCX-tilstand:

### getnetworkhashps
- **Arsag**: Hashrate ikke relevant for Proof of Capacity
- **Alternativ**: Brug `getdifficulty` til netvaerkskapacitetsestimat

### getmininginfo
- **Arsag**: Returnerer PoW-specifik information
- **Alternativ**: Brug `get_mining_info` (PoCX-specifik)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Status**: Tilgaengelige som skjulte kommandoer (`generatetoaddress`, `generatetodescriptor`, `generateblock` fungerer i regtest til test; `generate` er en stub, der altid returnerer `RPC_METHOD_NOT_FOUND`, som i Bitcoin Core)
- **Note**: In regtest PoCX mode, these commands scan for valid PoCX proofs on-the-fly
- **Production**: Use external plotter + miner + `submit_nonce`

**Implementation**: `src/rpc/mining.cpp`

---

## Integrationseksempler

### Ekstern minerintegration

**Grundlaeggende miningsloeje**:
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
    response = requests.post(RPC_URL, json=payload)
    return response.json()["result"]

# Miningsloeje
while True:
    # 1. Hent miningparametre
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]
    compression_bounds.nPoCXMinCompression = info["minimum_compression_level"]
    target_compression = info["target_compression_level"]

    # 2. Scan plotfiler (ekstern implementering)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Indsend bedste losning (kaster JSONRPCError ved afvisning)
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
        print(f"Losning accepteret! Kvalitet: {result['raw_quality']}, "
              f"Forgetid: {result['poc_time']}s")
    except JSONRPCError as e:
        print(f"Afvist: {e}")

    # 4. Vent pa naeste blok
    time.sleep(10)  # Pollinginterval
```

---

### Pool-integrationsmoenster

**Pool-serverworkflow**:
1. Minere opretter forging assignments til pooladresse
2. Pool korer wallet med forging-adressenogler
3. Pool kalder `get_mining_info` og distribuerer til minere
4. Minere indsender losninger via pool (ikke direkte til kaede)
5. Pool validerer og kalder `submit_nonce` med pools nogler
6. Pool distribuerer beloninger ifolge poolpolitik

**Assignment-styring**:
```bash
# Miner opretter assignment (fra miners wallet)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Vent pa aktivering (30 blokke mainnet)

# Pool kontrollerer assignment-status
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pool kan nu indsende nonces for dette plot
# (pool-wallet skal have pocx1qpool... privat nogle)
```

---

### Blokudforskerforesporgsler

**Foresporsel om PoCX-blokdata**:
```bash
# Hent seneste blok
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Hent blokdetaljer med PoCX-bevis
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Udtræk PoCX-specifikke felter
echo $BLOCK | jq '{
  height: .height,
  time_since_last: .time_since_last_block,
  poc_time: .poc_time,
  base_target: .base_target,
  generation_signature: .generation_signature,
  pocx_proof: .pocx_proof,
  miner_address: .tx[0].vout[0].scriptPubKey.address
}'
```

**Detektering af assignment-transaktioner**:
```bash
# Scan transaktion for OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Kontroller for assignment-markor (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Fejlhandtering

### Almindelige fejlmonstre

**Hojdemismatch** (kastet `RPC_INVALID_PARAMETER`, kode -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Losning**: Hent mininginfo igen, kaede rykkede frem

**Generationssignaturmismatch** (kastet `RPC_VERIFY_REJECTED`, kode -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Losning**: Hent mininginfo igen, ny blok ankom

**Ingen privat nogle**:
```json
{
  "code": -5,
  "message": "Ingen privat nogle tilgaengelig for effektiv underskriver"
}
```
**Losning**: Importer nogle til plot- eller forging-adresse

**Assignment-aktivering afventer**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Losning**: Vent pa at aktiveringsforsinkelse udlober

---

## Kodereferencer

**Mining-RPC'er**: `src/pocx/rpc/mining.cpp`
**Assignment-RPC'er**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
**Blockchain-RPC'er**: `src/rpc/blockchain.cpp`
**Bevisvalidering**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
**Assignment-tilstand**: `src/pocx/assignments/assignment_state.cpp`
**Transaktionsoprettelse**: `src/pocx/assignments/transactions.cpp`

---

## Krydsreferencer

Relaterede kapitler:
- [Kapitel 3: Konsensus og mining](3-consensus-and-mining.md) - Miningprocesdetaljer
- [Kapitel 4: Forging Assignments](4-forging-assignments.md) - Assignment-systemarkitektur
- [Kapitel 6: Netvaerksparametre](6-network-parameters.md) - Assignment-forsinkelsesvaerdier
- [Kapitel 8: Wallet-guide](8-wallet-guide.md) - GUI til assignment-styring

---

[<- Forrige: Netvaerksparametre](6-network-parameters.md) | [Indholdsfortegnelse](index.md) | [Naeste: Wallet-guide ->](8-wallet-guide.md)
