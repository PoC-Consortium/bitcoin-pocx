[← Előző: Hálózati Paraméterek](6-network-parameters.md) | [📘 Tartalomjegyzék](index.md) | [Következő: Tárca Útmutató →](8-wallet-guide.md)

---

# 7. Fejezet: RPC Interfész Referencia

Teljes referencia a Bitcoin-PoCX RPC parancsokhoz, beleértve a bányászati RPC-ket, megbízás kezelést és módosított blokklánc RPC-ket.

---

## Tartalomjegyzék

1. [Konfiguráció](#konfiguráció)
2. [PoCX Bányászati RPC-k](#pocx-bányászati-rpc-k)
3. [Megbízás RPC-k](#megbízás-rpc-k)
4. [Módosított Blokklánc RPC-k](#módosított-blokklánc-rpc-k)
5. [Letiltott és Korlátozott RPC-k](#letiltott-és-korlátozott-rpc-k)
6. [Integrációs Példák](#integrációs-példák)
7. [Hibakezelés](#hibakezelés)

---

## Konfiguráció

### Bányászati RPC-k

A `get_mining_info` mindig elérhető, ha a fordítás `ENABLE_POCX=ON` beállítással történt; a `submit_nonce` ezen felül tárca-támogatással fordított buildet igényel (`ENABLE_WALLET`). Szabványos RPC hitelesítés szükséges. A `submit_nonce`-t csak a beküldési sor (1000 bejegyzés) korlátozza; ha a sor megtelt, a hívás meghiúsul, és a bányásznak újra kell próbálkoznia.

**Implementáció**: `src/pocx/rpc/mining.cpp`

---

## PoCX Bányászati RPC-k

### get_mining_info

**Kategória**: bányászat

**Tárca Szükséges**: Nem

**Cél**: Visszaadja az aktuális bányászati paramétereket, amelyekre a külső bányászoknak szükségük van a plotfájlok átnézéséhez és a határidők számításához.

**Paraméterek**: Nincs

**Visszatérési Értékek**:
```jsonc
{
  "blocks": 12344,                           // numerikus, aktuális blokk magasság
  "currentblockweight": 4000,                // numerikus, opcionális (utoljára összeállított blokk)
  "currentblocktx": 0,                       // numerikus, opcionális (utoljára összeállított blokk)
  "pooledtx": 3,                             // numerikus, mempool tranzakciók
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // hálózat neve
  "signet_challenge": "5121...",             // hex, csak signet
  "generation_signature": "abc123...",       // hex, 64 karakter
  "base_target": 36650387592,                // numerikus
  "height": 12345,                           // numerikus, következő blokk magasság
  "block_hash": "def456...",                 // hex, aktuális lánccsúcs
  "target_quality": 18446744073709551615,    // uint64_max (minden megoldás elfogadott)
  "minimum_compression_level": 1,            // numerikus
  "target_compression_level": 2,             // numerikus
  "warnings": []                             // stringek tömbje (hálózati és blokklánc figyelmeztetések)
}
```

**Mező Leírások**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Általános csomópont mezők, mint a Bitcoin Core `getmininginfo` hívásában
- `generation_signature`: Determinisztikus bányászati entrópia ehhez a blokk magassághoz
- `base_target`: Aktuális nehézség (magasabb = könnyebb)
- `height`: Blokk magasság, amit a bányászoknak célozniuk kell
- `block_hash`: Az aktuális lánccsúcs hash-e (a bányászott blokk szülője). Változatlanul vissza kell adni a `submit_nonce`-nak; eltérés esetén a beküldés elavultként elutasításra kerül
- `target_quality`: Minőség küszöb (jelenleg uint64_max, nincs szűrés)
- `minimum_compression_level`: A legalacsonyabb elfogadott skálázási szint
- `target_compression_level`: Ajánlott skálázási szint

**Hibakódok**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: A csomópont blokkokat importál vagy újraindexel (normál hálózati szinkronizálás közben nem lép fel)

**Példa**:
```bash
bitcoin-cli get_mining_info
```

**Implementáció**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategória**: bányászat

**Tárca Szükséges**: Igen (privát kulcsokhoz)

**Cél**: PoCX bányászati megoldás beküldése. Validálja a bizonyítékot, sorba állítja time-bended kovácsoláshoz, és automatikusan létrehozza a blokkot az ütemezett időben.

**Paraméterek**:
1. `block_hash` (string hex, kötelező) - Az aktuális lánccsúcs hash-e (a `get_mining_info` `block_hash` mezője)
2. `height` (numerikus, kötelező) - A bányászott blokk magassága (a `get_mining_info` `height` mezője)
3. `generation_signature` (string hex, kötelező) - Generációs aláírás (64 karakter)
4. `base_target` (numerikus, kötelező) - Alap célérték ehhez a blokkhoz
5. `account_id` (string hex, kötelező) - Account ID (pontosan 40 hex karakter = 20 bájt; cím nem fogadható el)
6. `seed` (string hex, kötelező) - Plot seed (64 hex karakter = 32 bájt)
7. `nonce` (numerikus, kötelező) - Bányászati nonce
8. `compression` (numerikus, kötelező) - A plot skálázási szintje; a `get_mining_info` `minimum_compression_level`..`target_compression_level` tartományába kell esnie (jelenleg 1-2)
9. `raw_quality` (numerikus, kötelező) - A bányász által számított minőség (tájékoztató; a csomópont újraszámítja)
10. `coinbase_outputs` (tömb, opcionális) - Pool kifizetési felosztás `[{"address": "...", "amount_sat": n}, ...]`; a maradék (a ki nem osztott jutalom plusz az összes díj) az effektív aláírónak megy. Elhagyva = egyetlen kimenet az effektív aláírónak

**Visszatérési Értékek** (sikeres):
```jsonc
{
  "raw_quality": 120,       // nyers minőség a bizonyíték validációból
  "poc_time": 45            // time-bended kovácsolási idő másodpercben
}
```

Nincs `accepted` mező. Elutasításkor az RPC **nem** ad vissza JSON objektumot — `JSONRPCError`-t dob (lásd Hibakódok alább).

**Validációs Lépések**:
1. **Formátum Validáció** (gyors-hiba):
   - Account ID: pontosan 40 hex karakter
   - Seed: pontosan 64 hex karakter
2. **Kontextus Validáció**:
   - Blokk hash-nek egyeznie kell az aktuális csúccsal
   - Magasságnak egyeznie kell az aktuális csúcs + 1-gyel
   - Generációs aláírásnak egyeznie kell az aktuálissal
   - Alap célértéknek egyeznie kell az aktuálissal
3. **Tárca Ellenőrzés**:
   - Effektív aláíró meghatározása (aktív megbízások ellenőrzése)
   - Ellenőrzés, hogy a tárca rendelkezik-e privát kulccsal az effektív aláíróhoz
4. **Bizonyíték Validáció** (költséges):
   - PoCX bizonyíték validálása tömörítési határokkal
   - Nyers minőség számítása
5. **Ütemező Beküldés**:
   - Nonce sorba állítása time-bended kovácsoláshoz
   - Blokk automatikusan létrehozva a forge_time időpontban

**Hibakódok** (`JSONRPCError`-ként dobva):
- `RPC_INVALID_PARAMETER`: Érvénytelen formátum (account_id, seed), magasság eltérés (`"Invalid height: expected X, got Y"`), a [minimum, cél] tartományon kívüli tömörítési szint vagy hibás formátumú `coinbase_outputs` bejegyzés
- `RPC_VERIFY_REJECTED`: Blokk hash eltérés, generációs aláírás eltérés, alap célérték eltérés vagy bizonyíték validáció sikertelen
- `RPC_INVALID_ADDRESS_OR_KEY`: Nincs privát kulcs az effektív aláíróhoz, vagy érvénytelen cím a `coinbase_outputs`-ban
- `RPC_TYPE_ERROR`: Tartományon kívüli `amount_sat` a `coinbase_outputs`-ban
- `RPC_WALLET_UNLOCK_NEEDED`: Az effektív aláíró kulcsát tartó tárca zárolva van (oldd fel a `walletpassphrase`-szel)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Beküldési sor megtelt
- `RPC_INTERNAL_ERROR`: PoCX ütemező inicializálása sikertelen

**Bizonyíték Validációs Hibakódok** (`error_code` az `RPC_VERIFY_REJECTED` hiba `PoCX validation failed: ...` üzenetében; a `-2`, `-107` és `-108` csak blokk validációban fordul elő, a `submit_nonce`-ból soha):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Példa**:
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

**Megjegyzések**:
- Beküldés aszinkron - RPC azonnal visszatér, blokk később kovácsolva
- Time Bending késlelteti a jó megoldásokat, hogy a hálózat-szerte megtörténhessen a plot átnézés
- Megbízási rendszer: ha a plot megbízott, a tárcának a kovácsolási cím kulcsával kell rendelkeznie
- Tömörítési határok dinamikusan állítottak a blokk magasság alapján

**Implementáció**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Megbízás RPC-k

### get_assignment

**Kategória**: bányászat

**Tárca Szükséges**: Nem

**Cél**: Kovácsolási megbízás állapot lekérdezése plot címhez. Csak olvasható, nincs szükség tárcára.

**Paraméterek**:
1. `plot_address` (string, kötelező) - Plot cím (bech32 P2WPKH formátum)
2. `height` (numerikus, opcionális) - Blokk magasság lekérdezéshez (alapértelmezett: aktuális csúcs)

**Visszatérési Értékek** (nincs megbízás):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Visszatérési Értékek** (aktív megbízás):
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

**Visszatérési Értékek** (visszavonás alatt):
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

**Visszatérési Értékek** (függőben lévő művelet a mempool-ban, a fentiek bármelyikéhez hozzáadva):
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

A `pending` csak akkor jelenik meg, ha nincs `height` megadva, és a mempool-ban megerősítetlen megbízás vagy visszavonás van a plothoz. A `type` értéke `"assignment"` vagy `"revocation"`; a `forging_address` csak megbízásnál van jelen. Minden más mező továbbra is a megerősített állapotot mutatja.

**Megbízás Állapotok**:
- `UNASSIGNED`: Nincs megbízás
- `ASSIGNING`: Megbízás tx megerősítve, aktiválási késleltetés folyamatban
- `ASSIGNED`: Megbízás aktív, kovácsolási jogok delegálva
- `REVOKING`: Visszavonás tx megerősítve, még aktív a késleltetés lejártáig
- `REVOKED`: Visszavonás befejezve, kovácsolási jogok visszaadva a plot tulajdonosnak

**Hibakódok**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Érvénytelen cím vagy nem P2WPKH (bech32)

**Példa**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementáció**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategória**: tárca

**Tárca Szükséges**: Igen (betöltve és feloldva kell legyen)

**Cél**: Kovácsolási megbízás tranzakció létrehozása kovácsolási jogok delegálásához másik címre (pl. bányász pool).

**Paraméterek**:
1. `plot_address` (string, kötelező) - Plot tulajdonos címe (privát kulccsal kell rendelkeznie, P2WPKH bech32)
2. `forging_address` (string, kötelező) - Cím, ahova a kovácsolási jogok delegálva lesznek (P2WPKH bech32)
3. `fee_rate` (numerikus, opcionális) - Díj ráta BTCX/kvB-ben (alapértelmezett: `0` → a tárca standard minimum-díj becslése; a 10× minRelayFee alapértelmezés csak a Qt GUI párbeszédpanelre vonatkozik, erre az RPC-re nem)

**Visszatérési Értékek**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Követelmények**:
- Tárca betöltve és feloldva
- Privát kulcs a plot_address-hez a tárcában
- Mindkét címnek P2WPKH-nak kell lennie (bech32 formátum: pocx1q... mainnet, tpocx1q... testnet)
- Plot címnek megerősített UTXO-kkal kell rendelkeznie (tulajdonjog bizonyítása)
- A plotnak UNASSIGNED vagy REVOKED állapotban kell lennie (ASSIGNING, ASSIGNED vagy REVOKING állapotú plot elutasításra kerül; előbb vonja vissza, és várja meg a visszavonási késleltetést)

**Tranzakció Szerkezet**:
- Bemenet: UTXO a plot címről (tulajdonjog bizonyítása)
- Kimenet: OP_RETURN szkript (46 bájt) = `OP_RETURN` opcode + 1 bájtos push hossz + 44 bájtos adatcsomag (`POCX` jelölő 4 + plot_address 20 + forging_address 20)
- Kimenet: Visszajáró visszaadva a tárcának

**Aktiválás**:
- Megbízás ASSIGNING-gá válik megerősítéskor
- ASSIGNED lesz `nForgingAssignmentDelay` blokk után
- Késleltetés megakadályozza a megbízások gyors váltogatását lánc elágazások során

**Hibakódok**:
- `RPC_WALLET_NOT_FOUND`: Nincs elérhető tárca
- `RPC_WALLET_UNLOCK_NEEDED`: Tárca titkosítva és zárolva
- `RPC_WALLET_ERROR`: Tranzakció létrehozás sikertelen (nem P2WPKH cím, nincs érme a plot címen, elégtelen fedezet, díjbecslés, aláírás)
- `RPC_TRANSACTION_REJECTED`: A helyi mempool elutasította a tranzakciót (pl. `plot-not-available-for-assignment`, `assignment-conflict`); a tárca elveti (abandon), így a plot érme újra elkölthető

`-walletbroadcast=0` esetén a tranzakció csak a tárcában kerül rögzítésre, beküldésre nem, és nem történik mempool ellenőrzés.

**Példa**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementáció**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategória**: tárca

**Tárca Szükséges**: Igen (betöltve és feloldva kell legyen)

**Cél**: Meglévő kovácsolási megbízás visszavonása, kovácsolási jogok visszaadása a plot tulajdonosnak.

**Paraméterek**:
1. `plot_address` (string, kötelező) - Plot cím (privát kulccsal kell rendelkeznie, P2WPKH bech32)
2. `fee_rate` (numerikus, opcionális) - Díj ráta BTCX/kvB-ben (alapértelmezett: `0` → a tárca standard minimum-díj becslése; a 10× minRelayFee alapértelmezés csak a Qt GUI párbeszédpanelre vonatkozik, erre az RPC-re nem)

**Visszatérési Értékek**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Követelmények**:
- Tárca betöltve és feloldva
- Privát kulcs a plot_address-hez a tárcában
- Plot címnek P2WPKH-nak kell lennie (bech32 formátum)
- Plot címnek megerősített UTXO-kkal kell rendelkeznie

**Tranzakció Szerkezet**:
- Bemenet: UTXO a plot címről (tulajdonjog bizonyítása)
- Kimenet: OP_RETURN szkript (26 bájt) = `OP_RETURN` opcode + 1 bájtos push hossz + 24 bájtos adatcsomag (`XCOP` jelölő 4 + plot_address 20)
- Kimenet: Visszajáró visszaadva a tárcának

**Hatás**:
- Állapot REVOKING-ra változik, amint a visszavonás megerősítést kap (addig a `get_assignment` `pending`-ként jelzi)
- Kovácsolási cím továbbra is kovácsolhat a késleltetési időszakban
- REVOKED lesz `nForgingRevocationDelay` blokk után
- Plot tulajdonos kovácsolhat a visszavonás hatályossá válása után
- Új megbízás létrehozható a visszavonás befejezése után

**Hibakódok**:
- `RPC_WALLET_NOT_FOUND`: Nincs elérhető tárca
- `RPC_WALLET_UNLOCK_NEEDED`: Tárca titkosítva és zárolva
- `RPC_WALLET_ERROR`: Tranzakció létrehozás sikertelen (nem P2WPKH cím, nincs érme a plot címen, elégtelen fedezet, díjbecslés, aláírás)
- `RPC_TRANSACTION_REJECTED`: A helyi mempool elutasította a tranzakciót (pl. `cannot-revoke-inactive`, `revocation-conflict`); a tárca elveti (abandon), így a plot érme újra elkölthető

`-walletbroadcast=0` esetén a tranzakció csak a tárcában kerül rögzítésre, beküldésre nem, és nem történik mempool ellenőrzés.

**Példa**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Megjegyzések**:
- Csak ASSIGNED állapotú plot vonható vissza; minden más állapotban a hívás `RPC_TRANSACTION_REJECTED` hibával meghiúsul, és a tranzakció elvetésre kerül
- Nem lehet törölni a visszavonást beküldés után

**Implementáció**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Módosított Blokklánc RPC-k

### getdifficulty

**PoCX Módosítások**:
- **Számítás**: `reference_base_target / current_base_target`
- **Referencia**: 1 TiB hálózati kapacitás (base_target = 36650387592)
- **Értelmezés**: Becsült hálózati tárolókapacitás TiB-ben
  - Példa: `1.0` = ~1 TiB
  - Példa: `1024.0` = ~1 PiB
- **Különbség a PoW-tól**: Kapacitást képvisel, nem hash teljesítményt

**Példa**:
```bash
bitcoin-cli getdifficulty
# Visszaad: 2048.5 (hálózat ~2 PiB)
```

**Implementáció**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX Hozzáadott Mezők**:
- `time_since_last_block` (numerikus) - Másodpercek az előző blokk óta (a mediantime mellett hozzáadva)
- `poc_time` (numerikus) - Time-bended kovácsolási idő másodpercben
- `base_target` (numerikus) - PoCX nehézség alap célérték
- `generation_signature` (string hex) - Generációs aláírás
- `pocx_proof` (objektum):
  - `account_id` (string) - Plot account bech32 címként
  - `seed` (string hex) - Plot seed (32 bájt)
  - `nonce` (numerikus) - Bányászati nonce
  - `compression` (numerikus) - Használt skálázási szint
  - `quality` (numerikus) - Igényelt minőség érték
- `pubkey` (string hex) - Blokk aláíró publikus kulcsa (33 bájt)
- `signer_address` (string, opcionális) - Blokk aláíró címe (csak akkor van jelen, ha a pubkey érvényes)
- `signature` (string hex) - Blokk aláírás (65 bájt)

**PoCX Eltávolított Mezők**:
- `nonce`, `bits`, `target` - Eltávolítva (PoW-specifikus; a `mediantime` megmarad)

**Példa**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementáció**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX Módosítások**: Ugyanaz, mint getblockheader, plusz teljes tranzakció adatok

**Példa**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # bőbeszédű tx részletekkel
```

**Implementáció**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX Hozzáadott Mezők**:
- `base_target` (numerikus) - Aktuális alap célérték
- `generation_signature` (string hex) - Aktuális generációs aláírás

**PoCX Módosított Mezők**:
- `difficulty` - PoCX számítást használ (kapacitás-alapú)

**PoCX Eltávolított Mezők**:
- `bits`, `target` - Eltávolítva (PoW-specifikus; a `mediantime` megmarad)

**Példa**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementáció**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX Hozzáadott Mezők** (chainstate-enként):
- `base_target` (numerikus) - PoCX nehézség alap célérték
- `generation_signature` (string hex) - PoCX generációs aláírás

**PoCX Eltávolított Mezők**:
- `bits`, `target` - Eltávolítva (PoW-specifikus)

**Implementáció**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX Hozzáadott Mezők**:
- `pocx_type` (string, opcionális) - `assignment` vagy `revocation`, ha a tranzakció PoCX OP_RETURN jelölőt hordoz; egyébként hiányzik

**Implementáció**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX Hozzáadott Mezők**:
- `generation_signature` (string hex) - Pool bányászathoz
- `base_target` (numerikus) - Pool bányászathoz

**PoCX Eltávolított Mezők**:
- `target` - Eltávolítva (helyette `base_target`)
- `noncerange` - Eltávolítva (PoW-specifikus)
- `bits` - Eltávolítva (PoW-specifikus)

**Megjegyzések**:
- Továbbra is tartalmazza a teljes tranzakció adatokat blokk konstrukcióhoz
- Pool szerverek használják koordinált bányászathoz

**Példa**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementáció**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX Módosítások**:
- Ha a beküldött blokk nem tartalmaz aláírást, a csomópont helyben aláírja az effektív aláíró tárcakulcsával (a kulcsot tartó tárcának betöltve és feloldva kell lennie)
- A már aláírt blokk változatlanul kerül feldolgozásra
- `RPC_INVALID_ADDRESS_OR_KEY` hibát dob, ha a blokk nem írható alá

**Implementáció**: `src/rpc/mining.cpp`

---

## Letiltott és Korlátozott RPC-k

A következő PoW-specifikus RPC-k le vannak tiltva vagy korlátozottak PoCX módban:

### getnetworkhashps
- **Ok**: Hash ráta nem alkalmazható Proof of Capacity-re
- **Alternatíva**: Használja a `getdifficulty`-t hálózati kapacitás becsléshez

### getmininginfo
- **Ok**: PoW-specifikus információkat ad vissza
- **Alternatíva**: Használja a `get_mining_info`-t (PoCX-specifikus)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Állapot**: Rejtett parancsként elérhető (a `generatetoaddress`, `generatetodescriptor`, `generateblock` regtesten tesztelési célra működik; a `generate` csonk, amely mindig `RPC_METHOD_NOT_FOUND`-ot ad vissza, mint a Bitcoin Core-ban)
- **Megjegyzés**: Regtesten ezek a parancsok determinisztikus szintetikus bizonyítékkal kovácsolnak blokkokat, amelyet a beépített regtest account ír alá; sem plotfájlok, sem tárca nem szükséges hozzá. Beállított mocktime (`-mocktime` / `setmocktime`) esetén az óra a kovácsolási időre ugrik előre; egyébként a hívás "block not yet forgeable" hibával meghiúsul, amíg a határidő le nem telt. Lásd [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Éles üzem**: Használjon külső plottert + bányászt + `submit_nonce`-t

**Implementáció**: `src/rpc/mining.cpp`

---

## Integrációs Példák

### Külső Bányász Integráció

**Alapvető Bányász Ciklus**:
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

# Bányász ciklus
while True:
    # 1. Bányászati paraméterek lekérése
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Plotfájlok átnézése (külső implementáció)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Legjobb megoldás beküldése (elutasításkor az rpc_call RuntimeError-t dob)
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

    # 4. Várakozás a következő blokkra
    time.sleep(10)  # Lekérdezési intervallum
```

---

### Pool Integrációs Minta

**Pool Szerver Munkafolyamat**:
1. Bányászok kovácsolási megbízásokat hoznak létre a pool címre
2. Pool tárcát futtat kovácsolási cím kulcsokkal
3. Pool hívja a `get_mining_info`-t és szétosztja a bányászoknak
4. Bányászok megoldásokat küldenek be a pool-on keresztül (nem közvetlenül a láncra)
5. Pool validálja és hívja a `submit_nonce`-t a pool kulcsaival
6. Pool elosztja a jutalmakat a pool szabályzat szerint

**Megbízás Kezelés**:
```bash
# Bányász létrehozza a megbízást (bányász tárcájából)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Várakozás aktiválásra (30 blokk mainnet)

# Pool ellenőrzi a megbízás állapotot
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pool most már küldhet be nonce-okat ehhez a plothoz
# (pool tárcának rendelkeznie kell pocx1qpool... privát kulccsal)
```

---

### Blokk Felfedező Lekérdezések

**PoCX Blokk Adatok Lekérdezése**:
```bash
# Legújabb blokk lekérése
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Blokk részletek lekérése PoCX bizonyítékkal
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# PoCX-specifikus mezők kinyerése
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

**Megbízás Tranzakciók Észlelése**:
```bash
# Tranzakció átnézése OP_RETURN-ra
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Megbízás jelölő ellenőrzése (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Hibakezelés

### Gyakori Hiba Minták

**Magasság Eltérés** (dobott `RPC_INVALID_PARAMETER`, kód -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Megoldás**: Kérje le újra a bányászati információkat, a lánc előrehaladt

**Generációs Aláírás Eltérés** (dobott `RPC_VERIFY_REJECTED`, kód -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Megoldás**: Kérje le újra a bányászati információkat, új blokk érkezett

**Nincs Privát Kulcs**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Megoldás**: Importálja a kulcsot a plot vagy kovácsolási címhez

**Megbízás Aktiválás Folyamatban**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Megoldás**: Várjon az aktiválási késleltetés lejártáig

---

## Kód Hivatkozások

- **Bányászati RPC-k**: `src/pocx/rpc/mining.cpp`
- **Megbízás RPC-k**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Blokklánc RPC-k**: `src/rpc/blockchain.cpp`
- **Bizonyíték Validáció**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Megbízás Állapot**: `src/pocx/assignments/assignment_state.cpp`
- **Tranzakció Létrehozás**: `src/pocx/assignments/transactions.cpp`

---

## Kereszthivatkozások

Kapcsolódó fejezetek:
- [3. Fejezet: Konszenzus és Bányászat](3-consensus-and-mining.md) - Bányászati folyamat részletei
- [4. Fejezet: Kovácsolási Megbízások](4-forging-assignments.md) - Megbízási rendszer architektúra
- [6. Fejezet: Hálózati Paraméterek](6-network-parameters.md) - Megbízás késleltetés értékek
- [8. Fejezet: Tárca Útmutató](8-wallet-guide.md) - GUI megbízás kezeléshez

---

[← Előző: Hálózati Paraméterek](6-network-parameters.md) | [📘 Tartalomjegyzék](index.md) | [Következő: Tárca Útmutató →](8-wallet-guide.md)
