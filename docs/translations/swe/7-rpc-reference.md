[← Föregående: Nätverksparametrar](6-network-parameters.md) | [📘 Innehållsförteckning](index.md) | [Nästa: Plånboksguide →](8-wallet-guide.md)

---

# Kapitel 7: RPC-gränssnittsreferens

Fullständig referens för Bitcoin-PoCX RPC-kommandon, inklusive mining-RPC:er, tilldelningshantering och modifierade blockchain-RPC:er.

---

## Innehållsförteckning

1. [Konfiguration](#konfiguration)
2. [PoCX mining-RPC:er](#pocx-mining-rpcer)
3. [Tilldelnings-RPC:er](#tilldelnings-rpcer)
4. [Modifierade blockchain-RPC:er](#modifierade-blockchain-rpcer)
5. [Inaktiverade och begränsade RPC:er](#inaktiverade-och-begränsade-rpcer)
6. [Integrationsexempel](#integrationsexempel)
7. [Felhantering](#felhantering)

---

## Konfiguration

### Mining-RPC:er

`get_mining_info` är alltid tillgänglig vid kompilering med `ENABLE_POCX=ON`; `submit_nonce` kräver dessutom ett bygge med plånboksstöd (`ENABLE_WALLET`). Standard RPC-autentisering krävs. `submit_nonce` begränsas endast av inlämningskön (1000 poster); när kön är full misslyckas anropet och minern bör försöka igen.

**Implementation**: `src/pocx/rpc/mining.cpp`

---

## PoCX mining-RPC:er

### get_mining_info

**Kategori**: mining

**Kräver plånbok**: Nej

**Syfte**: Returnerar aktuella miningparametrar som behövs för externa miners att skanna plotfiler och beräkna deadlines.

**Parametrar**: Inga

**Returvärden**:
```jsonc
{
  "blocks": 12344,                           // numerisk, aktuell blockhöjd
  "currentblockweight": 4000,                // numerisk, valfri (senast sammansatta block)
  "currentblocktx": 0,                       // numerisk, valfri (senast sammansatta block)
  "pooledtx": 3,                             // numerisk, mempooltransaktioner
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // nätverksnamn
  "signet_challenge": "5121...",             // hex, endast signet
  "generation_signature": "abc123...",       // hex, 64 tecken
  "base_target": 36650387592,                // numerisk
  "height": 12345,                           // numerisk, nästa blockhöjd
  "block_hash": "def456...",                 // hex, aktuell kedjetipp
  "target_quality": 18446744073709551615,    // uint64_max (alla lösningar accepteras)
  "minimum_compression_level": 1,            // numerisk
  "target_compression_level": 2,             // numerisk
  "warnings": []                             // array av strängar (nätverks- och blockchainvarningar)
}
```

**Fältbeskrivningar**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Allmänna nodfält, som i Bitcoin Cores `getmininginfo`
- `generation_signature`: Deterministisk miningentropi för denna blockhöjd
- `base_target`: Aktuell svårighet (högre = enklare)
- `height`: Blockhöjd miners ska sikta på
- `block_hash`: Hash för den aktuella kedjetippen (föräldern till det block som minas). Måste skickas tillbaka oförändrad till `submit_nonce`; en avvikelse avvisas som inaktuell
- `target_quality`: Kvalitetströskel (för närvarande uint64_max, ingen filtrering)
- `minimum_compression_level`: Minsta accepterade skalningsnivå
- `target_compression_level`: Rekommenderad skalningsnivå

**Felkoder**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Noden importerar eller omindexerar block (utlöses inte under normal nätverkssynkronisering)

**Exempel**:
```bash
bitcoin-cli get_mining_info
```

**Implementation**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategori**: mining

**Kräver plånbok**: Ja (för privata nycklar)

**Syfte**: Skicka en PoCX-mininglösning. Validerar bevis, köar för tidsböjd forgning och skapar automatiskt block vid schemalagd tid.

**Parametrar**:
1. `block_hash` (sträng hex, obligatorisk) - Hash för den aktuella kedjetippen (`block_hash` från `get_mining_info`)
2. `height` (numerisk, obligatorisk) - Höjd för det block som minas (`height` från `get_mining_info`)
3. `generation_signature` (sträng hex, obligatorisk) - Generationssignatur (64 tecken)
4. `base_target` (numerisk, obligatorisk) - Basmål för detta block
5. `account_id` (sträng hex, obligatorisk) - Konto-ID (exakt 40 hextecken = 20 bytes; en adress accepteras inte)
6. `seed` (sträng hex, obligatorisk) - Plot-seed (64 hextecken = 32 bytes)
7. `nonce` (numerisk, obligatorisk) - Miningnonce
8. `compression` (numerisk, obligatorisk) - Plotens skalningsnivå; måste ligga inom `minimum_compression_level`..`target_compression_level` från `get_mining_info` (för närvarande 1-2)
9. `raw_quality` (numerisk, obligatorisk) - Kvalitet beräknad av minern (rådgivande; noden beräknar om den)
10. `coinbase_outputs` (array, valfri) - Uppdelning av poolutbetalningen `[{"address": "...", "amount_sat": n}, ...]`; resten (ofördelad belöning plus alla avgifter) går till den effektiva signeraren. Utelämnad = en enda utdata till den effektiva signeraren

**Returvärden** (framgång):
```jsonc
{
  "raw_quality": 120,       // råkvalitet från bevisvalideringen
  "poc_time": 45            // tidsböjd forgningstid i sekunder
}
```

Det finns inget `accepted`-fält. Vid avvisning returnerar RPC:n **inte** ett JSON-objekt — den kastar ett `JSONRPCError` (se Felkoder nedan).

**Valideringssteg**:
1. **Formatvalidering** (fail-fast):
   - Konto-ID: exakt 40 hextecken
   - Seed: exakt 64 hextecken
2. **Kontextvalidering**:
   - Blockhash måste matcha aktuell tipp
   - Höjd måste matcha aktuell tipp + 1
   - Generationssignatur måste matcha aktuell
   - Basmål måste matcha aktuellt
3. **Plånboksverifiering**:
   - Bestäm effektiv signerare (kontrollera aktiva tilldelningar)
   - Verifiera att plånbok har privat nyckel för effektiv signerare
4. **Bevisvalidering** (dyr):
   - Validera PoCX-bevis med kompressionsgränser
   - Beräkna råkvalitet
5. **Schemaläggarinlämning**:
   - Köa nonce för tidsböjd forgning
   - Block skapas automatiskt vid forge_time

**Felkoder** (kastas som `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Ogiltigt format (account_id, seed), höjdmismatch (`"Invalid height: expected X, got Y"`), kompressionsnivå utanför [minimum, mål] eller felaktigt utformad `coinbase_outputs`-post
- `RPC_VERIFY_REJECTED`: Blockhashmismatch, generationssignaturmismatch, basmålsmismatch eller bevisvalidering misslyckades
- `RPC_INVALID_ADDRESS_OR_KEY`: Ingen privat nyckel för effektiv signerare, eller ogiltig adress i `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` utanför tillåtet intervall i `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Plånboken som håller den effektiva signerarens nyckel är låst (lås upp med `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Inlämningskö full
- `RPC_INTERNAL_ERROR`: Misslyckades med att initiera PoCX-schemaläggare

**Bevisvalideringsfelkoder** (`error_code` i meddelandet `PoCX validation failed: ...` i ett `RPC_VERIFY_REJECTED`-fel; `-2`, `-107` och `-108` förekommer endast vid blockvalidering, aldrig från `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Exempel**:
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

**Noteringar**:
- Inlämning är asynkron - RPC returnerar omedelbart, block forgas senare
- Time Bending fördröjer bra lösningar för att tillåta nätverksomfattande plotskanning
- Tilldelningssystem: om plot tilldelad, måste plånbok ha forgningsadressnyckel
- Kompressionsgränser justeras dynamiskt baserat på blockhöjd

**Implementation**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Tilldelnings-RPC:er

### get_assignment

**Kategori**: mining

**Kräver plånbok**: Nej

**Syfte**: Fråga forgningstilldelningsstatus för en plotadress. Skrivskyddad, ingen plånbok krävs.

**Parametrar**:
1. `plot_address` (sträng, obligatorisk) - Plotadress (bech32 P2WPKH-format)
2. `height` (numerisk, valfri) - Blockhöjd att fråga (standard: aktuell tipp)

**Returvärden** (ingen tilldelning):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Returvärden** (aktiv tilldelning):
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

**Returvärden** (återkallar):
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

**Returvärden** (väntande operation i mempoolen, läggs till i något av ovanstående):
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

`pending` visas endast när ingen `height` anges och mempoolen innehåller en obekräftad tilldelning eller återkallelse för ploten. `type` är `"assignment"` eller `"revocation"`; `forging_address` finns endast för en tilldelning. Alla övriga fält förblir den bekräftade vyn.

**Tilldelningsstatus**:
- `UNASSIGNED`: Ingen tilldelning existerar
- `ASSIGNING`: Tilldelnings-tx bekräftad, aktiveringsfördröjning pågår
- `ASSIGNED`: Tilldelning aktiv, forgningsrättigheter delegerade
- `REVOKING`: Återkallelse-tx bekräftad, fortfarande aktiv tills fördröjning löper ut
- `REVOKED`: Återkallelse slutförd, forgningsrättigheter återlämnade till plotägare

**Felkoder**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Ogiltig adress eller inte P2WPKH (bech32)

**Exempel**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementation**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategori**: wallet

**Kräver plånbok**: Ja (måste vara laddad och upplåst)

**Syfte**: Skapa forgningstilldelningstransaktion för att delegera forgningsrättigheter till annan adress (t.ex. miningpool).

**Parametrar**:
1. `plot_address` (sträng, obligatorisk) - Plotägaradress (måste äga privat nyckel, P2WPKH bech32)
2. `forging_address` (sträng, obligatorisk) - Adress att tilldela forgningsrättigheter till (P2WPKH bech32)
3. `fee_rate` (numerisk, valfri) - Avgiftsgrad i BTCX/kvB (standard: `0` → plånbokens standarduppskattning av minimiavgift; standarden 10× minRelayFee gäller endast Qt GUI-dialogen, inte denna RPC)

**Returvärden**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Krav**:
- Plånbok laddad och upplåst
- Privat nyckel för plot_address i plånbok
- Båda adresserna måste vara P2WPKH (bech32-format: pocx1q... mainnet, tpocx1q... testnet)
- Plotadress måste ha bekräftade UTXO:er (bevisar ägarskap)
- Ploten måste vara UNASSIGNED eller REVOKED (en plot i ASSIGNING, ASSIGNED eller REVOKING avvisas; återkalla först och vänta ut återkallelsefördröjningen)

**Transaktionsstruktur**:
- Input: UTXO från plotadress (bevisar ägarskap)
- Utdata: OP_RETURN-skript (46 bytes) = `OP_RETURN`-opcode + 1-byte push-längd + 44-byte datanyttolast (`POCX`-markör 4 + plot_address 20 + forging_address 20)
- Utdata: Växel returneras till plånbok

**Aktivering**:
- Tilldelning blir ASSIGNING vid bekräftelse
- Blir ASSIGNED efter `nForgingAssignmentDelay` block
- Fördröjning förhindrar snabb omtilldelning under kedjeforks

**Felkoder**:
- `RPC_WALLET_NOT_FOUND`: Ingen plånbok tillgänglig
- `RPC_WALLET_UNLOCK_NEEDED`: Plånbok krypterad och låst
- `RPC_WALLET_ERROR`: Transaktionsskapande misslyckades (adress som inte är P2WPKH, inga coins på plotadressen, otillräckliga medel, avgiftsuppskattning, signering)
- `RPC_TRANSACTION_REJECTED`: Den lokala mempoolen avvisade transaktionen (t.ex. `plot-not-available-for-assignment`, `assignment-conflict`); plånboken överger den, så att plotens coin blir spenderbar igen

Med `-walletbroadcast=0` registreras transaktionen bara i plånboken, den skickas inte in och ingen mempoolkontroll görs.

**Exempel**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementation**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategori**: wallet

**Kräver plånbok**: Ja (måste vara laddad och upplåst)

**Syfte**: Återkalla befintlig forgningstilldelning och returnera forgningsrättigheter till plotägare.

**Parametrar**:
1. `plot_address` (sträng, obligatorisk) - Plotadress (måste äga privat nyckel, P2WPKH bech32)
2. `fee_rate` (numerisk, valfri) - Avgiftsgrad i BTCX/kvB (standard: `0` → plånbokens standarduppskattning av minimiavgift; standarden 10× minRelayFee gäller endast Qt GUI-dialogen, inte denna RPC)

**Returvärden**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Krav**:
- Plånbok laddad och upplåst
- Privat nyckel för plot_address i plånbok
- Plotadress måste vara P2WPKH (bech32-format)
- Plotadress måste ha bekräftade UTXO:er

**Transaktionsstruktur**:
- Input: UTXO från plotadress (bevisar ägarskap)
- Utdata: OP_RETURN-skript (26 bytes) = `OP_RETURN`-opcode + 1-byte push-längd + 24-byte datanyttolast (`XCOP`-markör 4 + plot_address 20)
- Utdata: Växel returneras till plånbok

**Effekt**:
- Status övergår till REVOKING när återkallelsen bekräftas (fram till dess rapporterar `get_assignment` den som `pending`)
- Forgningsadress kan fortfarande forga under fördröjningsperiod
- Blir REVOKED efter `nForgingRevocationDelay` block
- Plotägare kan forga efter att återkallelse är effektiv
- Kan skapa ny tilldelning efter slutförd återkallelse

**Felkoder**:
- `RPC_WALLET_NOT_FOUND`: Ingen plånbok tillgänglig
- `RPC_WALLET_UNLOCK_NEEDED`: Plånbok krypterad och låst
- `RPC_WALLET_ERROR`: Transaktionsskapande misslyckades (adress som inte är P2WPKH, inga coins på plotadressen, otillräckliga medel, avgiftsuppskattning, signering)
- `RPC_TRANSACTION_REJECTED`: Den lokala mempoolen avvisade transaktionen (t.ex. `cannot-revoke-inactive`, `revocation-conflict`); plånboken överger den, så att plotens coin blir spenderbar igen

Med `-walletbroadcast=0` registreras transaktionen bara i plånboken, den skickas inte in och ingen mempoolkontroll görs.

**Exempel**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Noteringar**:
- Endast en plot i ASSIGNED-status kan återkallas; i alla andra tillstånd misslyckas anropet med `RPC_TRANSACTION_REJECTED` och transaktionen överges
- Kan inte avbryta återkallelse när skickad

**Implementation**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Modifierade blockchain-RPC:er

### getdifficulty

**PoCX-modifieringar**:
- **Beräkning**: `reference_base_target / current_base_target`
- **Referens**: 1 TiB nätverkskapacitet (base_target = 36650387592)
- **Tolkning**: Uppskattad nätverkslagringskapacitet i TiB
  - Exempel: `1.0` = ~1 TiB
  - Exempel: `1024.0` = ~1 PiB
- **Skillnad från PoW**: Representerar kapacitet, inte hashkraft

**Exempel**:
```bash
bitcoin-cli getdifficulty
# Returnerar: 2048.5 (nätverk ~2 PiB)
```

**Implementation**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX-tillagda fält**:
- `time_since_last_block` (numerisk) - Sekunder sedan föregående block (läggs till vid sidan av mediantime)
- `poc_time` (numerisk) - Tidsböjd forgningstid i sekunder
- `base_target` (numerisk) - PoCX-svårighet basmål
- `generation_signature` (sträng hex) - Generationssignatur
- `pocx_proof` (objekt):
  - `account_id` (sträng) - Plotkonto som bech32-adress
  - `seed` (sträng hex) - Plot-seed (32 bytes)
  - `nonce` (numerisk) - Miningnonce
  - `compression` (numerisk) - Skalningsnivå använd
  - `quality` (numerisk) - Hävdat kvalitetsvärde
- `pubkey` (sträng hex) - Blocksignerarens publika nyckel (33 bytes)
- `signer_address` (sträng, valfri) - Blocksignerarens adress (finns endast om pubkey är giltig)
- `signature` (sträng hex) - Blocksignatur (65 bytes)

**PoCX-borttagna fält**:
- `nonce`, `bits`, `target` - Borttagna (PoW-specifika; `mediantime` behålls)

**Exempel**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementation**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX-modifieringar**: Samma som getblockheader, plus fullständig transaktionsdata

**Exempel**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose med tx-detaljer
```

**Implementation**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX-tillagda fält**:
- `base_target` (numerisk) - Aktuellt basmål
- `generation_signature` (sträng hex) - Aktuell generationssignatur

**PoCX-modifierade fält**:
- `difficulty` - Använder PoCX-beräkning (kapacitetsbaserad)

**PoCX-borttagna fält**:
- `bits`, `target` - Borttagna (PoW-specifika; `mediantime` behålls)

**Exempel**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementation**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX-tillagda fält** (per chainstate):
- `base_target` (numerisk) - PoCX-svårighet basmål
- `generation_signature` (sträng hex) - PoCX-generationssignatur

**PoCX-borttagna fält**:
- `bits`, `target` - Borttagna (PoW-specifika)

**Implementation**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX-tillagda fält**:
- `pocx_type` (sträng, valfri) - `assignment` eller `revocation` om transaktionen bär en PoCX OP_RETURN-markör; saknas annars

**Implementation**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX-tillagda fält**:
- `generation_signature` (sträng hex) - För poolmining
- `base_target` (numerisk) - För poolmining

**PoCX-borttagna fält**:
- `target` - Borttagen (ersatt av `base_target`)
- `noncerange` - Borttagen (PoW-specifik)
- `bits` - Borttagen (PoW-specifik)

**Noteringar**:
- Inkluderar fortfarande fullständig transaktionsdata för blockkonstruktion
- Används av poolservrar för koordinerad mining

**Exempel**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementation**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX-modifieringar**:
- Om det inskickade blocket saknar signatur signerar noden det på plats med den effektiva signerarens plånboksnyckel (plånboken som håller nyckeln måste vara laddad och upplåst)
- Ett block som redan är signerat bearbetas som det är
- `RPC_INVALID_ADDRESS_OR_KEY` kastas om blocket inte kan signeras

**Implementation**: `src/rpc/mining.cpp`

---

## Inaktiverade och begränsade RPC:er

Följande PoW-specifika RPC:er är inaktiverade eller begränsade i PoCX-läge:

### getnetworkhashps
- **Orsak**: Hashrate inte tillämpligt för Proof of Capacity
- **Alternativ**: Använd `getdifficulty` för nätverkskapacitetsuppskattning

### getmininginfo
- **Orsak**: Returnerar PoW-specifik information
- **Alternativ**: Använd `get_mining_info` (PoCX-specifik)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Status**: Tillgängliga som dolda kommandon (`generatetoaddress`, `generatetodescriptor`, `generateblock` fungerar i regtest för testning; `generate` är en stubbe som alltid returnerar `RPC_METHOD_NOT_FOUND`, som i Bitcoin Core)
- **Notera**: På regtest forgar dessa kommandon block med ett deterministiskt syntetiskt bevis signerat av det inbyggda regtest-kontot; varken plotfiler eller plånbok är inblandade. Med mocktime satt (`-mocktime` / `setmocktime`) flyttas klockan fram till forgningstiden; annars misslyckas anropet med "block not yet forgeable" tills deadlinen har förflutit. Se [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Produktion**: Använd extern plotter + miner + `submit_nonce`

**Implementation**: `src/rpc/mining.cpp`

---

## Integrationsexempel

### Integration av extern miner

**Grundläggande miningloop**:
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

# Miningloop
while True:
    # 1. Hämta miningparametrar
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Skanna plotfiler (extern implementation)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Skicka bästa lösning (rpc_call kastar RuntimeError vid avvisning)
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

    # 4. Vänta på nästa block
    time.sleep(10)  # Pollningsintervall
```

---

### Poolintegrationsmönster

**Poolserver-arbetsflöde**:
1. Miners skapar forgningstilldelningar till pooladress
2. Pool kör plånbok med forgningsadressnycklar
3. Pool anropar `get_mining_info` och distribuerar till miners
4. Miners skickar lösningar via pool (inte direkt till kedja)
5. Pool validerar och anropar `submit_nonce` med poolens nycklar
6. Pool distribuerar belöningar enligt poolpolicy

**Tilldelningshantering**:
```bash
# Miner skapar tilldelning (från minerns plånbok)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Vänta på aktivering (30 block mainnet)

# Pool kontrollerar tilldelningsstatus
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pool kan nu skicka nonces för denna plot
# (poolplånbok måste ha pocx1qpool... privat nyckel)
```

---

### Blockutforskarförfrågningar

**Fråga PoCX-blockdata**:
```bash
# Hämta senaste block
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Hämta blockdetaljer med PoCX-bevis
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Extrahera PoCX-specifika fält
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

**Detektera tilldelningstransaktioner**:
```bash
# Skanna transaktion för OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Kontrollera efter tilldelningsmarkör (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Felhantering

### Vanliga felmönster

**Höjdmismatch** (kastas `RPC_INVALID_PARAMETER`, kod -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Lösning**: Hämta om mininginfo, kedjan har flyttat framåt

**Generationssignaturmismatch** (kastas `RPC_VERIFY_REJECTED`, kod -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Lösning**: Hämta om mininginfo, nytt block anlänt

**Ingen privat nyckel**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Lösning**: Importera nyckel för plot- eller forgningsadress

**Tilldelningsaktivering väntar**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Lösning**: Vänta tills aktiveringsfördröjning löper ut

---

## Kodreferenser

- **Mining-RPC:er**: `src/pocx/rpc/mining.cpp`
- **Tilldelnings-RPC:er**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Blockchain-RPC:er**: `src/rpc/blockchain.cpp`
- **Bevisvalidering**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Tilldelningsstatus**: `src/pocx/assignments/assignment_state.cpp`
- **Transaktionsskapande**: `src/pocx/assignments/transactions.cpp`

---

## Korsreferenser

Relaterade kapitel:
- [Kapitel 3: Konsensus och mining](3-consensus-and-mining.md) - Miningprocessdetaljer
- [Kapitel 4: Forgningstilldelningar](4-forging-assignments.md) - Tilldelningssystemarkitektur
- [Kapitel 6: Nätverksparametrar](6-network-parameters.md) - Tilldelningsfördröjningsvärden
- [Kapitel 8: Plånboksguide](8-wallet-guide.md) - GUI för tilldelningshantering

---

[← Föregående: Nätverksparametrar](6-network-parameters.md) | [📘 Innehållsförteckning](index.md) | [Nästa: Plånboksguide →](8-wallet-guide.md)
