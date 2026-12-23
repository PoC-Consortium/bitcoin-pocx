[← Forrige: Netværksparametre](6-network-parameters.md) | [📘 Indholdsfortegnelse](index.md) | [Næste: Wallet-guide →](8-wallet-guide.md)

---

# Kapitel 7: RPC-grænsefladereference

Komplet reference til Bitcoin-PoCX RPC-kommandoer, inklusive mining-RPC'er, assignment-styring og modificerede blockchain-RPC'er.

---

## Indholdsfortegnelse

1. [Konfiguration](#konfiguration)
2. [PoCX Mining-RPC'er](#pocx-mining-rpcer)
3. [Assignment-RPC'er](#assignment-rpcer)
4. [Modificerede Blockchain-RPC'er](#modificerede-blockchain-rpcer)
5. [Deaktiverede og begrænsede RPC'er](#deaktiverede-og-begrænsede-rpcer)
6. [Integrationseksempler](#integrationseksempler)
7. [Fejlhåndtering](#fejlhåndtering)

---

## Konfiguration

### Mining-RPC'er

`get_mining_info` er altid tilgængelig, når der er kompileret med `ENABLE_POCX=ON`; `submit_nonce` kræver desuden et build med wallet-understøttelse (`ENABLE_WALLET`). Standard RPC-godkendelse kræves. `submit_nonce` begrænses kun af indsendelseskøen (1000 poster); når køen er fuld, fejler kaldet, og mineren bør prøve igen.

**Implementering**: `src/pocx/rpc/mining.cpp`

---

## PoCX Mining-RPC'er

### get_mining_info

**Kategori**: mining

**Kræver wallet**: Nej

**Formål**: Returnerer nuværende miningparametre, der er nødvendige for, at eksterne minere kan scanne plotfiler og beregne deadlines.

**Parametre**: Ingen

**Returværdier**:
```jsonc
{
  "blocks": 12344,                           // numerisk, nuværende blokhøjde
  "currentblockweight": 4000,                // numerisk, valgfrit (senest samlede blok)
  "currentblocktx": 0,                       // numerisk, valgfrit (senest samlede blok)
  "pooledtx": 3,                             // numerisk, mempool-transaktioner
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // netværksnavn
  "signet_challenge": "5121...",             // hex, kun signet
  "generation_signature": "abc123...",       // hex, 64 tegn
  "base_target": 36650387592,                // numerisk
  "height": 12345,                           // numerisk, næste blokhøjde
  "block_hash": "def456...",                 // hex, aktuelt kæde-tip
  "target_quality": 18446744073709551615,    // uint64_max (alle løsninger accepteres)
  "minimum_compression_level": 1,            // numerisk
  "target_compression_level": 2,             // numerisk
  "warnings": []                             // array af strenge (netværks- og blockchain-advarsler)
}
```

**Feltbeskrivelser**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Generelle node-felter, som i Bitcoin Cores `getmininginfo`
- `generation_signature`: Deterministisk mining-entropi for denne blokhøjde
- `base_target`: Nuværende sværhedsgrad (højere = lettere)
- `height`: Blokhøjde minere bør sigte efter
- `block_hash`: Hash af det aktuelle kæde-tip (forælderen til den blok, der mines). Skal sendes uændret tilbage til `submit_nonce`; et mismatch afvises som forældet
- `target_quality`: Kvalitetsgrænseværdi (i øjeblikket uint64_max, ingen filtrering)
- `minimum_compression_level`: Laveste accepterede skaleringsniveau
- `target_compression_level`: Anbefalet skaleringsniveau

**Fejlkoder**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Noden importerer eller genindekserer blokke (udløses ikke under normal netværkssynkronisering)

**Eksempel**:
```bash
bitcoin-cli get_mining_info
```

**Implementering**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategori**: mining

**Kræver wallet**: Ja (til private nøgler)

**Formål**: Indsend en PoCX-miningløsning. Validerer bevis, sætter i kø til time-bendet forging og opretter automatisk blok på planlagt tidspunkt.

**Parametre**:
1. `block_hash` (streng hex, krævet) - Hash af det aktuelle kæde-tip (`block_hash` fra `get_mining_info`)
2. `height` (numerisk, krævet) - Højden af den blok, der mines (`height` fra `get_mining_info`)
3. `generation_signature` (streng hex, krævet) - Generationssignatur (64 tegn)
4. `base_target` (numerisk, krævet) - Base target for denne blok
5. `account_id` (streng hex, krævet) - Konto-ID (præcis 40 hex-tegn = 20 bytes; en adresse accepteres ikke)
6. `seed` (streng hex, krævet) - Plot-seed (64 hex-tegn = 32 bytes)
7. `nonce` (numerisk, krævet) - Mining-nonce
8. `compression` (numerisk, krævet) - Plottets skaleringsniveau; skal ligge inden for `minimum_compression_level`..`target_compression_level` fra `get_mining_info` (i øjeblikket 1-2)
9. `raw_quality` (numerisk, krævet) - Kvalitet beregnet af mineren (vejledende; noden genberegner den)
10. `coinbase_outputs` (array, valgfrit) - Pool-udbetalingsfordeling `[{"address": "...", "amount_sat": n}, ...]`; resten (ikke-fordelt belønning plus alle gebyrer) går til den effektive underskriver. Udeladt = et enkelt output til den effektive underskriver

**Returværdier** (succes):
```jsonc
{
  "raw_quality": 120,       // rå kvalitet fra bevisvalidering
  "poc_time": 45            // time-bendet forgetid i sekunder
}
```

Der er intet `accepted`-felt. Ved afvisning returnerer RPC'en **ikke** et JSON-objekt – den kaster en `JSONRPCError` (se Fejlkoder nedenfor).

**Valideringstrin**:
1. **Formatvalidering** (hurtig-fejl):
   - Konto-ID: præcis 40 hex-tegn
   - Seed: præcis 64 hex-tegn
2. **Kontekstvalidering**:
   - Blokhash skal matche nuværende tip
   - Højde skal matche nuværende tip + 1
   - Generationssignatur skal matche nuværende
   - Base target skal matche nuværende
3. **Wallet-verifikation**:
   - Bestem effektiv underskriver (kontroller for aktive assignments)
   - Bekræft wallet har privat nøgle til effektiv underskriver
4. **Bevisvalidering** (dyr):
   - Valider PoCX-bevis med kompressionsgrænser
   - Beregn rå kvalitet
5. **Scheduler-indsendelse**:
   - Sæt nonce i kø til time-bendet forging
   - Blok vil blive oprettet automatisk ved forge_time

**Fejlkoder** (kastet som `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Ugyldigt format (account_id, seed), højdemismatch (`"Invalid height: expected X, got Y"`), kompressionsniveau uden for [minimum, mål] eller fejlformateret `coinbase_outputs`-post
- `RPC_VERIFY_REJECTED`: Blokhash-mismatch, generationssignaturmismatch, base target-mismatch eller bevisvalidering fejlede
- `RPC_INVALID_ADDRESS_OR_KEY`: Ingen privat nøgle til effektiv underskriver eller ugyldig adresse i `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` uden for gyldigt interval i `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Walleten, der holder den effektive underskrivers nøgle, er låst (lås op med `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Indsendelseskø fuld
- `RPC_INTERNAL_ERROR`: Kunne ikke initialisere PoCX-scheduler

**Bevisvalideringsfejlkoder** (`error_code` i meddelelsen `PoCX validation failed: ...` i en `RPC_VERIFY_REJECTED`-fejl; `-2`, `-107` og `-108` forekommer kun i blokvalidering, aldrig fra `submit_nonce`):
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

**Bemærkninger**:
- Indsendelse er asynkron - RPC returnerer med det samme, blok forges senere
- Time Bending forsinker gode løsninger for at tillade netværksdækkende plotscanning
- Assignment-system: hvis plot tildelt, skal wallet have forging-adressenøgle
- Kompressionsgrænser justeres dynamisk baseret på blokhøjde

**Implementering**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Assignment-RPC'er

### get_assignment

**Kategori**: mining

**Kræver wallet**: Nej

**Formål**: Forespørgsel om forging assignment-status for en plotadresse. Skrivebeskyttet, ingen wallet krævet.

**Parametre**:
1. `plot_address` (streng, krævet) - Plotadresse (bech32 P2WPKH-format)
2. `height` (numerisk, valgfrit) - Blokhøjde at forespørge (standard: nuværende tip)

**Returværdier** (ingen assignment):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Returværdier** (aktiv assignment):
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

**Returværdier** (under tilbagekaldelse):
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

**Returværdier** (afventende operation i mempoolen, tilføjes til en hvilken som helst af ovenstående):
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

`pending` vises kun, når der ikke er angivet nogen `height`, og mempoolen indeholder en ubekræftet assignment eller tilbagekaldelse for plottet. `type` er `"assignment"` eller `"revocation"`; `forging_address` er kun til stede for en assignment. Alle øvrige felter forbliver den bekræftede visning.

**Assignment-tilstande**:
- `UNASSIGNED`: Ingen assignment eksisterer
- `ASSIGNING`: Assignment-tx bekræftet, aktiveringsforsinkelse i gang
- `ASSIGNED`: Assignment aktiv, forging-rettigheder delegeret
- `REVOKING`: Tilbagekaldelses-tx bekræftet, stadig aktiv indtil forsinkelse udløber
- `REVOKED`: Tilbagekaldelse færdig, forging-rettigheder returneret til plotejer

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

**Kræver wallet**: Ja (skal være indlæst og oplåst)

**Formål**: Opret forging assignment-transaktion for at delegere forging-rettigheder til en anden adresse (f.eks. miningpool).

**Parametre**:
1. `plot_address` (streng, krævet) - Plotejeradresse (skal eje privat nøgle, P2WPKH bech32)
2. `forging_address` (streng, krævet) - Adresse at tildele forging-rettigheder til (P2WPKH bech32)
3. `fee_rate` (numerisk, valgfrit) - Gebyrsats i BTCX/kvB (standard: `0` → walletens standard minimumsgebyr-estimat; standarden 10× minRelayFee gælder kun for Qt GUI-dialogen, ikke for denne RPC)

**Returværdier**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Krav**:
- Wallet indlæst og oplåst
- Privat nøgle til plot_address i wallet
- Begge adresser skal være P2WPKH (bech32-format: pocx1q... mainnet, tpocx1q... testnet)
- Plotadresse skal have bekræftede UTXO'er (beviser ejerskab)
- Plot skal være UNASSIGNED eller REVOKED (et plot i tilstanden ASSIGNING, ASSIGNED eller REVOKING afvises; tilbagekald først, og vent til tilbagekaldelsesforsinkelsen er udløbet)

**Transaktionsstruktur**:
- Input: UTXO fra plotadresse (beviser ejerskab)
- Output: OP_RETURN-script (46 bytes) = `OP_RETURN`-opcode + 1-byte push-længde + 44-byte datapayload (`POCX`-markør 4 + plot_address 20 + forging_address 20)
- Output: Byttepenge returneret til wallet

**Aktivering**:
- Assignment bliver ASSIGNING ved bekræftelse
- Bliver ASSIGNED efter `nForgingAssignmentDelay` blokke
- Forsinkelse forebygger hurtig omtildeling under forks

**Fejlkoder**:
- `RPC_WALLET_NOT_FOUND`: Ingen wallet tilgængelig
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet krypteret og låst
- `RPC_WALLET_ERROR`: Transaktionsoprettelse fejlede (ikke-P2WPKH-adresse, ingen coins på plotadressen, utilstrækkelige midler, gebyrestimering, signering)
- `RPC_TRANSACTION_REJECTED`: Den lokale mempool afviste transaktionen (f.eks. `plot-not-available-for-assignment`, `assignment-conflict`); walleten opgiver den, så plottets coin igen kan forbruges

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

**Kræver wallet**: Ja (skal være indlæst og oplåst)

**Formål**: Tilbagekald eksisterende forging assignment, returnerer forging-rettigheder til plotejer.

**Parametre**:
1. `plot_address` (streng, krævet) - Plotadresse (skal eje privat nøgle, P2WPKH bech32)
2. `fee_rate` (numerisk, valgfrit) - Gebyrsats i BTCX/kvB (standard: `0` → walletens standard minimumsgebyr-estimat; standarden 10× minRelayFee gælder kun for Qt GUI-dialogen, ikke for denne RPC)

**Returværdier**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Krav**:
- Wallet indlæst og oplåst
- Privat nøgle til plot_address i wallet
- Plotadresse skal være P2WPKH (bech32-format)
- Plotadresse skal have bekræftede UTXO'er

**Transaktionsstruktur**:
- Input: UTXO fra plotadresse (beviser ejerskab)
- Output: OP_RETURN-script (26 bytes) = `OP_RETURN`-opcode + 1-byte push-længde + 24-byte datapayload (`XCOP`-markør 4 + plot_address 20)
- Output: Byttepenge returneret til wallet

**Effekt**:
- Tilstand overgår til REVOKING, når tilbagekaldelsen er bekræftet (indtil da rapporterer `get_assignment` den som `pending`)
- Forging-adresse kan stadig forge i forsinkelsesperiode
- Bliver REVOKED efter `nForgingRevocationDelay` blokke
- Plotejer kan forge, når tilbagekaldelsen er trådt i kraft
- Kan oprette ny assignment, når tilbagekaldelsen er færdig

**Fejlkoder**:
- `RPC_WALLET_NOT_FOUND`: Ingen wallet tilgængelig
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet krypteret og låst
- `RPC_WALLET_ERROR`: Transaktionsoprettelse fejlede (ikke-P2WPKH-adresse, ingen coins på plotadressen, utilstrækkelige midler, gebyrestimering, signering)
- `RPC_TRANSACTION_REJECTED`: Den lokale mempool afviste transaktionen (f.eks. `cannot-revoke-inactive`, `revocation-conflict`); walleten opgiver den, så plottets coin igen kan forbruges

Med `-walletbroadcast=0` registreres transaktionen kun i walleten, den indsendes ikke, og der foretages ingen mempool-kontrol.

**Eksempel**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Bemærkninger**:
- Kun et ASSIGNED-plot kan tilbagekaldes; i enhver anden tilstand fejler kaldet med `RPC_TRANSACTION_REJECTED`, og transaktionen opgives
- Kan ikke annullere tilbagekaldelse, når den er indsendt

**Implementering**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Modificerede Blockchain-RPC'er

### getdifficulty

**PoCX-modifikationer**:
- **Beregning**: `reference_base_target / current_base_target`
- **Reference**: 1 TiB netværkskapacitet (base_target = 36650387592)
- **Fortolkning**: Estimeret netværkslagringskapacitet i TiB
  - Eksempel: `1.0` = ~1 TiB
  - Eksempel: `1024.0` = ~1 PiB
- **Forskel fra PoW**: Repræsenterer kapacitet, ikke hashkraft

**Eksempel**:
```bash
bitcoin-cli getdifficulty
# Returnerer: 2048.5 (netværk ~2 PiB)
```

**Implementering**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX-tilføjede felter**:
- `time_since_last_block` (numerisk) - Sekunder siden forrige blok (tilføjet ved siden af mediantime)
- `poc_time` (numerisk) - Time-bendet forgetid i sekunder
- `base_target` (numerisk) - PoCX-sværhedsgradens base target
- `generation_signature` (streng hex) - Generationssignatur
- `pocx_proof` (objekt):
  - `account_id` (streng) - Plotkonto som bech32-adresse
  - `seed` (streng hex) - Plotseed (32 bytes)
  - `nonce` (numerisk) - Miningnonce
  - `compression` (numerisk) - Skaleringsniveau brugt
  - `quality` (numerisk) - Påstået kvalitetsværdi
- `pubkey` (streng hex) - Blokunderskrivers offentlige nøgle (33 bytes)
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

**PoCX-tilføjede felter**:
- `base_target` (numerisk) - Nuværende base target
- `generation_signature` (streng hex) - Nuværende generationssignatur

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

**PoCX-tilføjede felter** (pr. chainstate):
- `base_target` (numerisk) - PoCX-sværhedsgradens base target
- `generation_signature` (streng hex) - PoCX-generationssignatur

**PoCX-fjernede felter**:
- `bits`, `target` - Fjernet (PoW-specifikke)

**Implementering**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX-tilføjede felter**:
- `pocx_type` (streng, valgfrit) - `assignment` eller `revocation`, hvis transaktionen bærer en PoCX OP_RETURN-markør; ellers fraværende

**Implementering**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX-tilføjede felter**:
- `generation_signature` (streng hex) - Til pool-mining
- `base_target` (numerisk) - Til pool-mining

**PoCX-fjernede felter**:
- `target` - Fjernet (erstattet af `base_target`)
- `noncerange` - Fjernet (PoW-specifik)
- `bits` - Fjernet (PoW-specifik)

**Bemærkninger**:
- Inkluderer stadig fulde transaktionsdata til blokkonstruktion
- Brugt af pool-servere til koordineret mining

**Eksempel**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementering**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX-modifikationer**:
- Hvis den indsendte blok ikke har nogen signatur, signerer noden den på stedet med den effektive underskrivers wallet-nøgle (den wallet, der holder nøglen, skal være indlæst og oplåst)
- En blok, der allerede er signeret, behandles uændret
- `RPC_INVALID_ADDRESS_OR_KEY` kastes, hvis blokken ikke kan signeres

**Implementering**: `src/rpc/mining.cpp`

---

## Deaktiverede og begrænsede RPC'er

Følgende PoW-specifikke RPC'er er deaktiveret eller begrænset i PoCX-tilstand:

### getnetworkhashps
- **Årsag**: Hashrate ikke relevant for Proof of Capacity
- **Alternativ**: Brug `getdifficulty` til netværkskapacitetsestimat

### getmininginfo
- **Årsag**: Returnerer PoW-specifik information
- **Alternativ**: Brug `get_mining_info` (PoCX-specifik)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Status**: Tilgængelige som skjulte kommandoer (`generatetoaddress`, `generatetodescriptor`, `generateblock` fungerer i regtest til test; `generate` er en stub, der altid returnerer `RPC_METHOD_NOT_FOUND`, som i Bitcoin Core)
- **Bemærkning**: På regtest forger disse kommandoer blokke med et deterministisk syntetisk bevis, signeret af den indbyggede regtest-konto; hverken plotfiler eller wallet er involveret. Når mocktime er sat (`-mocktime` / `setmocktime`), stilles uret frem til forgetiden; ellers fejler kaldet med "block not yet forgeable", indtil deadlinen er udløbet. Se [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Produktion**: Brug ekstern plotter + miner + `submit_nonce`

**Implementering**: `src/rpc/mining.cpp`

---

## Integrationseksempler

### Ekstern minerintegration

**Grundlæggende miningsløjfe**:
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

# Miningsløjfe
while True:
    # 1. Hent miningparametre
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Scan plotfiler (ekstern implementering)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Indsend bedste løsning (rpc_call kaster RuntimeError ved afvisning)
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

    # 4. Vent på næste blok
    time.sleep(10)  # Pollinginterval
```

---

### Pool-integrationsmønster

**Pool-serverworkflow**:
1. Minere opretter forging assignments til pooladresse
2. Pool kører wallet med forging-adressenøgler
3. Pool kalder `get_mining_info` og distribuerer til minere
4. Minere indsender løsninger via pool (ikke direkte til kæde)
5. Pool validerer og kalder `submit_nonce` med pools nøgler
6. Pool distribuerer belønninger ifølge poolpolitik

**Assignment-styring**:
```bash
# Miner opretter assignment (fra miners wallet)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Vent på aktivering (30 blokke mainnet)

# Pool kontrollerer assignment-status
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pool kan nu indsende nonces for dette plot
# (pool-wallet skal have pocx1qpool... privat nøgle)
```

---

### Blokudforskerforespørgsler

**Forespørgsel om PoCX-blokdata**:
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
  signer_address: .signer_address,
  plot_address: .pocx_proof.account_id
}'
```

**Detektering af assignment-transaktioner**:
```bash
# Scan transaktion for OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Kontroller for assignment-markør (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Fejlhåndtering

### Almindelige fejlmønstre

**Højdemismatch** (kastet `RPC_INVALID_PARAMETER`, kode -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Løsning**: Hent mininginfo igen, kæde rykkede frem

**Generationssignaturmismatch** (kastet `RPC_VERIFY_REJECTED`, kode -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Løsning**: Hent mininginfo igen, ny blok ankom

**Ingen privat nøgle**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Løsning**: Importer nøgle til plot- eller forging-adresse

**Assignment-aktivering afventer**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Løsning**: Vent på at aktiveringsforsinkelse udløber

---

## Kodereferencer

- **Mining-RPC'er**: `src/pocx/rpc/mining.cpp`
- **Assignment-RPC'er**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Blockchain-RPC'er**: `src/rpc/blockchain.cpp`
- **Bevisvalidering**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Assignment-tilstand**: `src/pocx/assignments/assignment_state.cpp`
- **Transaktionsoprettelse**: `src/pocx/assignments/transactions.cpp`

---

## Krydsreferencer

Relaterede kapitler:
- [Kapitel 3: Konsensus og mining](3-consensus-and-mining.md) - Miningprocesdetaljer
- [Kapitel 4: Forging Assignments](4-forging-assignments.md) - Assignment-systemarkitektur
- [Kapitel 6: Netværksparametre](6-network-parameters.md) - Assignment-forsinkelsesværdier
- [Kapitel 8: Wallet-guide](8-wallet-guide.md) - GUI til assignment-styring

---

[← Forrige: Netværksparametre](6-network-parameters.md) | [📘 Indholdsfortegnelse](index.md) | [Næste: Wallet-guide →](8-wallet-guide.md)
