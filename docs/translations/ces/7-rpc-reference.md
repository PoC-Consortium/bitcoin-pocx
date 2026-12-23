[← Předchozí: Síťové parametry](6-network-parameters.md) | [📘 Obsah](index.md) | [Další: Průvodce peněženkou →](8-wallet-guide.md)

---

# Kapitola 7: Reference RPC rozhraní

Kompletní reference RPC příkazů Bitcoin-PoCX včetně těžebních RPC, správy přiřazení a modifikovaných blockchain RPC.

---

## Obsah

1. [Konfigurace](#konfigurace)
2. [PoCX těžební RPC](#pocx-těžební-rpc)
3. [RPC přiřazení](#rpc-přiřazení)
4. [Modifikovaná blockchain RPC](#modifikovaná-blockchain-rpc)
5. [Zakázaná a omezená RPC](#zakázaná-a-omezená-rpc)
6. [Příklady integrace](#příklady-integrace)
7. [Zpracování chyb](#zpracování-chyb)

---

## Konfigurace

### Těžební RPC

`get_mining_info` je vždy dostupné při kompilaci s `ENABLE_POCX=ON`; `submit_nonce` navíc vyžaduje sestavení s podporou peněženky (`ENABLE_WALLET`). Vyžadována je standardní RPC autentizace. `submit_nonce` je omezeno pouze frontou odesílání (1000 položek); když je fronta plná, volání selže a těžař by je měl zopakovat.

**Implementace**: `src/pocx/rpc/mining.cpp`

---

## PoCX těžební RPC

### get_mining_info

**Kategorie**: mining

**Vyžaduje peněženku**: Ne

**Účel**: Vrací aktuální těžební parametry potřebné pro externí těžaře ke skenování plot souborů a výpočtu deadlinů.

**Parametry**: Žádné

**Návratové hodnoty**:
```jsonc
{
  "blocks": 12344,                           // číselný, aktuální výška bloku
  "currentblockweight": 4000,                // číselný, volitelný (poslední sestavený blok)
  "currentblocktx": 0,                       // číselný, volitelný (poslední sestavený blok)
  "pooledtx": 3,                             // číselný, transakce v mempoolu
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // název sítě
  "signet_challenge": "5121...",             // hex, pouze signet
  "generation_signature": "abc123...",       // hex, 64 znaků
  "base_target": 36650387592,                // číselný
  "height": 12345,                           // číselný, výška dalšího bloku
  "block_hash": "def456...",                 // hex, aktuální tip řetězce
  "target_quality": 18446744073709551615,    // uint64_max (všechna řešení přijata)
  "minimum_compression_level": 1,            // číselný
  "target_compression_level": 2,             // číselný
  "warnings": []                             // pole řetězců (varování sítě a blockchainu)
}
```

**Popisy polí**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Obecná pole uzlu, stejně jako v `getmininginfo` Bitcoin Core
- `generation_signature`: Deterministická těžební entropie pro tuto výšku bloku
- `base_target`: Aktuální obtížnost (vyšší = jednodušší)
- `height`: Výška bloku, kterou by těžaři měli cílit
- `block_hash`: Hash aktuálního tipu řetězce (rodič těženého bloku). Musí být beze změny předán zpět do `submit_nonce`; nesoulad je odmítnut jako zastaralý
- `target_quality`: Práh kvality (aktuálně uint64_max, žádné filtrování)
- `minimum_compression_level`: Minimální přijímaná úroveň škálování
- `target_compression_level`: Doporučená úroveň škálování

**Chybové kódy**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Uzel importuje nebo reindexuje bloky (při běžné síťové synchronizaci se nevyvolá)

**Příklad**:
```bash
bitcoin-cli get_mining_info
```

**Implementace**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategorie**: mining

**Vyžaduje peněženku**: Ano (pro privátní klíče)

**Účel**: Odeslat těžební řešení PoCX. Validuje důkaz, zařadí do fronty pro time-bended forging a automaticky vytvoří blok v naplánovaném čase.

**Parametry**:
1. `block_hash` (string hex, povinný) - Hash aktuálního tipu řetězce (`block_hash` z `get_mining_info`)
2. `height` (číselný, povinný) - Výška těženého bloku (`height` z `get_mining_info`)
3. `generation_signature` (string hex, povinný) - Generační podpis (64 znaků)
4. `base_target` (číselný, povinný) - Base target pro tento blok
5. `account_id` (string hex, povinný) - Account ID (přesně 40 hex znaků = 20 bajtů; adresa není přijímána)
6. `seed` (string hex, povinný) - Seed plotu (64 hex znaků = 32 bajtů)
7. `nonce` (číselný, povinný) - Těžební nonce
8. `compression` (číselný, povinný) - Úroveň škálování plotu; musí ležet v rozsahu `minimum_compression_level`..`target_compression_level` z `get_mining_info` (aktuálně 1-2)
9. `raw_quality` (číselný, povinný) - Kvalita vypočítaná těžařem (pouze informativní; uzel ji přepočítá)
10. `coinbase_outputs` (pole, volitelný) - Rozdělení výplaty poolu `[{"address": "...", "amount_sat": n}, ...]`; zbytek (nepřidělená odměna plus všechny poplatky) jde efektivnímu podpisujícímu. Vynecháno = jediný výstup efektivnímu podpisujícímu

**Návratové hodnoty** (úspěch):
```jsonc
{
  "raw_quality": 120,       // surová kvalita z validace důkazu
  "poc_time": 45            // time-bended čas forgingu v sekundách
}
```

Pole `accepted` neexistuje. Při odmítnutí RPC **nevrací** JSON objekt — vyhodí `JSONRPCError` (viz Chybové kódy níže).

**Kroky validace**:
1. **Validace formátu** (fail-fast):
   - Account ID: přesně 40 hex znaků
   - Seed: přesně 64 hex znaků
2. **Validace kontextu**:
   - Hash bloku musí odpovídat aktuálnímu tipu
   - Výška musí odpovídat aktuálnímu tipu + 1
   - Generační podpis musí odpovídat aktuálnímu
   - Base target musí odpovídat aktuálnímu
3. **Ověření peněženky**:
   - Určit efektivního podpisujícího (zkontrolovat aktivní přiřazení)
   - Ověřit, že peněženka má privátní klíč pro efektivního podpisujícího
4. **Validace důkazu** (drahá):
   - Validovat PoCX důkaz s hranicemi komprese
   - Vypočítat surovou kvalitu
5. **Odeslání do plánovače**:
   - Zařadit nonce do fronty pro time-bended forging
   - Blok bude vyforgován automaticky v čase forge_time

**Chybové kódy** (vyhozené jako `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Neplatný formát (account_id, seed), nesoulad výšky (`"Invalid height: expected X, got Y"`), úroveň komprese mimo [minimum, cíl] nebo chybně utvořená položka `coinbase_outputs`
- `RPC_VERIFY_REJECTED`: Nesoulad hashe bloku, nesoulad generačního podpisu, nesoulad base target nebo selhání validace důkazu
- `RPC_INVALID_ADDRESS_OR_KEY`: Žádný privátní klíč pro efektivního podpisujícího nebo neplatná adresa v `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` mimo rozsah v `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Peněženka držící klíč efektivního podpisujícího je uzamčena (odemkněte pomocí `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Fronta odesílání plná
- `RPC_INTERNAL_ERROR`: Selhání inicializace plánovače PoCX

**Chybové kódy validace důkazu** (`error_code` ve zprávě `PoCX validation failed: ...` chyby `RPC_VERIFY_REJECTED`; `-2`, `-107` a `-108` se vyskytují pouze při validaci bloku, nikdy u `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Příklad**:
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

**Poznámky**:
- Odeslání je asynchronní - RPC vrací okamžitě, blok je vyforgován později
- Time Bending zpožďuje dobrá řešení, aby síť mohla prohledat všechny disky
- Systém přiřazení: pokud je plot přiřazen, peněženka musí mít klíč forging adresy
- Hranice komprese dynamicky upraveny na základě výšky bloku

**Implementace**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## RPC přiřazení

### get_assignment

**Kategorie**: mining

**Vyžaduje peněženku**: Ne

**Účel**: Dotaz na stav forging přiřazení pro adresu plotu. Pouze pro čtení, nevyžaduje peněženku.

**Parametry**:
1. `plot_address` (string, povinný) - Adresa plotu (bech32 P2WPKH formát)
2. `height` (číselný, volitelný) - Výška bloku pro dotaz (výchozí: aktuální tip)

**Návratové hodnoty** (bez přiřazení):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Návratové hodnoty** (aktivní přiřazení):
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

**Návratové hodnoty** (revokace):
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

**Návratové hodnoty** (čekající operace v mempoolu, přidáno ke kterékoliv z výše uvedených):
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

`pending` se objeví pouze tehdy, když není zadáno `height` a mempool obsahuje nepotvrzené přiřazení nebo revokaci pro daný plot. `type` je `"assignment"` nebo `"revocation"`; `forging_address` je přítomno pouze u přiřazení. Všechna ostatní pole nadále odpovídají potvrzenému stavu.

**Stavy přiřazení**:
- `UNASSIGNED`: Přiřazení neexistuje
- `ASSIGNING`: Transakce přiřazení potvrzena, probíhá zpoždění aktivace
- `ASSIGNED`: Přiřazení aktivní, práva na forging delegována
- `REVOKING`: Transakce revokace potvrzena, stále aktivní do uplynutí zpoždění
- `REVOKED`: Revokace dokončena, práva na forging vrácena vlastníkovi plotu

**Chybové kódy**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Neplatná adresa nebo není P2WPKH (bech32)

**Příklad**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementace**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategorie**: wallet

**Vyžaduje peněženku**: Ano (musí být načtena a odemčena)

**Účel**: Vytvořit transakci forging přiřazení pro delegování práv na forging na jinou adresu (např. těžební pool).

**Parametry**:
1. `plot_address` (string, povinný) - Adresa vlastníka plotu (musí vlastnit privátní klíč, P2WPKH bech32)
2. `forging_address` (string, povinný) - Adresa pro přiřazení práv na forging (P2WPKH bech32)
3. `fee_rate` (číselný, volitelný) - Sazba poplatku v BTCX/kvB (výchozí: `0` → standardní odhad minimálního poplatku peněženky; výchozí 10× minRelayFee platí pouze pro dialog Qt GUI, nikoli pro toto RPC)

**Návratové hodnoty**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Požadavky**:
- Peněženka načtena a odemčena
- Privátní klíč pro plot_address v peněžence
- Obě adresy musí být P2WPKH (bech32 formát: pocx1q... mainnet, tpocx1q... testnet)
- Adresa plotu musí mít potvrzená UTXO (prokazuje vlastnictví)
- Plot musí být UNASSIGNED nebo REVOKED (plot ve stavu ASSIGNING, ASSIGNED nebo REVOKING je odmítnut; nejprve revokujte a vyčkejte na zpoždění revokace)

**Struktura transakce**:
- Vstup: UTXO z adresy plotu (prokazuje vlastnictví)
- Výstup: OP_RETURN skript (46 bajtů) = opkód `OP_RETURN` + 1bajtová délka push + 44bajtová datová část (marker `POCX` 4 + plot_address 20 + forging_address 20)
- Výstup: Zbytek vrácen do peněženky

**Aktivace**:
- Přiřazení se stává ASSIGNING při potvrzení
- Stává se ASSIGNED po `nForgingAssignmentDelay` blocích
- Zpoždění zabraňuje rychlému přeřazení během forků řetězce

**Chybové kódy**:
- `RPC_WALLET_NOT_FOUND`: Peněženka není dostupná
- `RPC_WALLET_UNLOCK_NEEDED`: Peněženka zašifrována a uzamčena
- `RPC_WALLET_ERROR`: Vytváření transakce selhalo (adresa není P2WPKH, žádné coiny na adrese plotu, nedostatek prostředků, odhad poplatku, podepisování)
- `RPC_TRANSACTION_REJECTED`: Lokální mempool transakci odmítl (např. `plot-not-available-for-assignment`, `assignment-conflict`); peněženka ji opustí (abandon), takže coin plotu je opět utratitelný

S `-walletbroadcast=0` je transakce pouze zaznamenána v peněžence, není odeslána a žádná kontrola mempoolu se neprovádí.

**Příklad**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementace**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategorie**: wallet

**Vyžaduje peněženku**: Ano (musí být načtena a odemčena)

**Účel**: Revokovat existující forging přiřazení, vrátit práva na forging vlastníkovi plotu.

**Parametry**:
1. `plot_address` (string, povinný) - Adresa plotu (musí vlastnit privátní klíč, P2WPKH bech32)
2. `fee_rate` (číselný, volitelný) - Sazba poplatku v BTCX/kvB (výchozí: `0` → standardní odhad minimálního poplatku peněženky; výchozí 10× minRelayFee platí pouze pro dialog Qt GUI, nikoli pro toto RPC)

**Návratové hodnoty**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Požadavky**:
- Peněženka načtena a odemčena
- Privátní klíč pro plot_address v peněžence
- Adresa plotu musí být P2WPKH (bech32 formát)
- Adresa plotu musí mít potvrzená UTXO

**Struktura transakce**:
- Vstup: UTXO z adresy plotu (prokazuje vlastnictví)
- Výstup: OP_RETURN skript (26 bajtů) = opkód `OP_RETURN` + 1bajtová délka push + 24bajtová datová část (marker `XCOP` 4 + plot_address 20)
- Výstup: Zbytek vrácen do peněženky

**Efekt**:
- Stav přechází na REVOKING, jakmile je revokace potvrzena (do té doby ji `get_assignment` uvádí jako `pending`)
- Forging adresa může stále forgovat během období zpoždění
- Stává se REVOKED po `nForgingRevocationDelay` blocích
- Vlastník plotu může forgovat po nabytí účinnosti revokace
- Může vytvořit nové přiřazení po dokončení revokace

**Chybové kódy**:
- `RPC_WALLET_NOT_FOUND`: Peněženka není dostupná
- `RPC_WALLET_UNLOCK_NEEDED`: Peněženka zašifrována a uzamčena
- `RPC_WALLET_ERROR`: Vytváření transakce selhalo (adresa není P2WPKH, žádné coiny na adrese plotu, nedostatek prostředků, odhad poplatku, podepisování)
- `RPC_TRANSACTION_REJECTED`: Lokální mempool transakci odmítl (např. `cannot-revoke-inactive`, `revocation-conflict`); peněženka ji opustí (abandon), takže coin plotu je opět utratitelný

S `-walletbroadcast=0` je transakce pouze zaznamenána v peněžence, není odeslána a žádná kontrola mempoolu se neprovádí.

**Příklad**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Poznámky**:
- Revokovat lze pouze plot ve stavu ASSIGNED; v jakémkoliv jiném stavu volání selže s `RPC_TRANSACTION_REJECTED` a transakce je opuštěna
- Nelze zrušit revokaci po odeslání

**Implementace**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Modifikovaná blockchain RPC

### getdifficulty

**Modifikace PoCX**:
- **Výpočet**: `reference_base_target / current_base_target`
- **Reference**: Síťová kapacita 1 TiB (base_target = 36650387592)
- **Interpretace**: Odhadovaná síťová úložná kapacita v TiB
  - Příklad: `1.0` = ~1 TiB
  - Příklad: `1024.0` = ~1 PiB
- **Rozdíl od PoW**: Reprezentuje kapacitu, ne hash power

**Příklad**:
```bash
bitcoin-cli getdifficulty
# Vrací: 2048.5 (síť ~2 PiB)
```

**Implementace**: `src/rpc/blockchain.cpp`

---

### getblockheader

**Přidaná pole PoCX**:
- `time_since_last_block` (číselný) - Sekundy od předchozího bloku (přidáno vedle mediantime)
- `poc_time` (číselný) - Time-bended čas forgingu v sekundách
- `base_target` (číselný) - Base target obtížnosti PoCX
- `generation_signature` (string hex) - Generační podpis
- `pocx_proof` (objekt):
  - `account_id` (string) - Účet plotu jako bech32 adresa
  - `seed` (string hex) - Seed plotu (32 bajtů)
  - `nonce` (číselný) - Těžební nonce
  - `compression` (číselný) - Použitá úroveň škálování
  - `quality` (číselný) - Deklarovaná hodnota kvality
- `pubkey` (string hex) - Veřejný klíč podpisujícího blok (33 bajtů)
- `signer_address` (string, volitelný) - Adresa podpisujícího blok (přítomno pouze při platném pubkey)
- `signature` (string hex) - Podpis bloku (65 bajtů)

**Odebraná pole PoCX**:
- `nonce`, `bits`, `target` - Odebráno (specifické pro PoW; `mediantime` je zachováno)

**Příklad**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementace**: `src/rpc/blockchain.cpp`

---

### getblock

**Modifikace PoCX**: Stejné jako getblockheader, plus kompletní data transakcí

**Příklad**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose s detaily tx
```

**Implementace**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**Přidaná pole PoCX**:
- `base_target` (číselný) - Aktuální base target
- `generation_signature` (string hex) - Aktuální generační podpis

**Modifikovaná pole PoCX**:
- `difficulty` - Používá výpočet PoCX (založeno na kapacitě)

**Odebraná pole PoCX**:
- `bits`, `target` - Odebráno (specifické pro PoW; `mediantime` je zachováno)

**Příklad**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementace**: `src/rpc/blockchain.cpp`

---

### getchainstates

**Přidaná pole PoCX** (pro každý chainstate):
- `base_target` (číselný) - Base target obtížnosti PoCX
- `generation_signature` (string hex) - Generační podpis PoCX

**Odebraná pole PoCX**:
- `bits`, `target` - Odebráno (specifické pro PoW)

**Implementace**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**Přidaná pole PoCX**:
- `pocx_type` (string, volitelný) - `assignment` nebo `revocation`, pokud transakce nese PoCX marker OP_RETURN; jinak chybí

**Implementace**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**Přidaná pole PoCX**:
- `generation_signature` (string hex) - Pro poolovou těžbu
- `base_target` (číselný) - Pro poolovou těžbu

**Odebraná pole PoCX**:
- `target` - Odebráno (nahrazeno `base_target`)
- `noncerange` - Odebráno (specifické pro PoW)
- `bits` - Odebráno (specifické pro PoW)

**Poznámky**:
- Stále obsahuje kompletní data transakcí pro konstrukci bloku
- Používáno servery poolů pro koordinovanou těžbu

**Příklad**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementace**: `src/rpc/mining.cpp`

---

### submitblock

**Modifikace PoCX**:
- Pokud odeslaný blok nenese podpis, uzel jej na místě podepíše klíčem efektivního podpisujícího z peněženky (peněženka s tímto klíčem musí být načtena a odemčena)
- Blok, který je již podepsán, se zpracuje beze změny
- Pokud blok nelze podepsat, je vyhozena chyba `RPC_INVALID_ADDRESS_OR_KEY`

**Implementace**: `src/rpc/mining.cpp`

---

## Zakázaná a omezená RPC

Následující PoW-specifická RPC jsou v režimu PoCX zakázána nebo omezena:

### getnetworkhashps
- **Důvod**: Hash rate není aplikovatelný na Proof of Capacity
- **Alternativa**: Použijte `getdifficulty` pro odhad síťové kapacity

### getmininginfo
- **Důvod**: Vrací PoW-specifické informace
- **Alternativa**: Použijte `get_mining_info` (specifické pro PoCX)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Stav**: Dostupné jako skryté příkazy (`generatetoaddress`, `generatetodescriptor`, `generateblock` funkční v regtestu pro testování; `generate` je stub, který vždy vrací `RPC_METHOD_NOT_FOUND`, stejně jako v Bitcoin Core)
- **Poznámka**: Na regtestu tyto příkazy forgují bloky s deterministickým syntetickým důkazem podepsaným vestavěným regtest účtem; nejsou k tomu potřeba plot soubory ani peněženka. Je-li nastaven mocktime (`-mocktime` / `setmocktime`), hodiny se posunou na čas forgingu; jinak volání selhává s "block not yet forgeable", dokud deadline neuplyne. Viz [Přestavba regtestu](../../rebuilding-regtest.md)
- **Produkce**: Použijte externí plotter + těžební software + `submit_nonce`

**Implementace**: `src/rpc/mining.cpp`

---

## Příklady integrace

### Integrace externího těžaře

**Základní těžební smyčka**:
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

# Těžební smyčka
while True:
    # 1. Získat těžební parametry
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Skenovat plot soubory (externí implementace)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Odeslat nejlepší řešení (rpc_call při odmítnutí vyhodí RuntimeError)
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

    # 4. Čekat na další blok
    time.sleep(10)  # Interval dotazování
```

---

### Vzor integrace poolu

**Workflow serveru poolu**:
1. Těžaři vytvářejí forging přiřazení na adresu poolu
2. Pool provozuje peněženku s klíči forging adresy
3. Pool volá `get_mining_info` a distribuuje těžařům
4. Těžaři odesílají řešení přes pool (ne přímo do řetězce)
5. Pool validuje a volá `submit_nonce` s klíči poolu
6. Pool distribuuje odměny podle politiky poolu

**Správa přiřazení**:
```bash
# Těžař vytváří přiřazení (z peněženky těžaře)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Čekat na aktivaci (30 bloků mainnet)

# Pool kontroluje stav přiřazení
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pool nyní může odesílat nonce pro tento plot
# (peněženka poolu musí mít privátní klíč pocx1qpool...)
```

---

### Dotazy block exploreru

**Dotazování dat bloku PoCX**:
```bash
# Získat nejnovější blok
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Získat detaily bloku s PoCX důkazem
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Extrahovat PoCX-specifická pole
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

**Detekce transakcí přiřazení**:
```bash
# Skenovat transakci na OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Zkontrolovat marker přiřazení (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Zpracování chyb

### Běžné vzory chyb

**Nesoulad výšky** (vyhozeno `RPC_INVALID_PARAMETER`, kód -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Řešení**: Znovu načíst těžební info, řetězec se posunul dopředu

**Nesoulad generačního podpisu** (vyhozeno `RPC_VERIFY_REJECTED`, kód -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Řešení**: Znovu načíst těžební info, přišel nový blok

**Žádný privátní klíč**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Řešení**: Importovat klíč pro plot nebo forging adresu

**Aktivace přiřazení čeká**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Řešení**: Čekat na uplynutí zpoždění aktivace

---

## Reference kódu

- **Těžební RPC**: `src/pocx/rpc/mining.cpp`
- **RPC přiřazení**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Blockchain RPC**: `src/rpc/blockchain.cpp`
- **Validace důkazu**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Stav přiřazení**: `src/pocx/assignments/assignment_state.cpp`
- **Vytváření transakcí**: `src/pocx/assignments/transactions.cpp`

---

## Křížové odkazy

Související kapitoly:
- [Kapitola 3: Konsenzus a těžba](3-consensus-and-mining.md) - Podrobnosti procesu těžby
- [Kapitola 4: Forging přiřazení](4-forging-assignments.md) - Architektura systému přiřazení
- [Kapitola 6: Síťové parametry](6-network-parameters.md) - Hodnoty zpoždění přiřazení
- [Kapitola 8: Průvodce peněženkou](8-wallet-guide.md) - GUI pro správu přiřazení

---

[← Předchozí: Síťové parametry](6-network-parameters.md) | [📘 Obsah](index.md) | [Další: Průvodce peněženkou →](8-wallet-guide.md)
