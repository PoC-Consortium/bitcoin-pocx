[← Előző: Plotfájl Formátum](2-plot-format.md) | [📘 Tartalomjegyzék](index.md) | [Következő: Kovácsolási Megbízások →](4-forging-assignments.md)

---

# 3. Fejezet: Bitcoin-PoCX Konszenzus és Bányászati Folyamat

A PoCX (Proof of Capacity neXt generation) konszenzus mechanizmus és bányászati folyamat teljes műszaki specifikációja, integrálva a Bitcoin Core-ba.

---

## Tartalomjegyzék

1. [Áttekintés](#áttekintés)
2. [Konszenzus Architektúra](#konszenzus-architektúra)
3. [Bányászati Folyamat](#bányászati-folyamat)
4. [Blokk Validáció](#blokk-validáció)
5. [Megbízási Rendszer](#megbízási-rendszer)
6. [Hálózati Terjesztés](#hálózati-terjesztés)
7. [Műszaki Részletek](#műszaki-részletek)
8. [Függelék: Algoritmus Specifikációk](#függelék-algoritmus-specifikációk)

---

## Áttekintés

A Bitcoin-PoCX egy tiszta Proof of Capacity konszenzus mechanizmust valósít meg a Bitcoin Proof of Work teljes helyettesítéseként. Ez egy új lánc visszafelé kompatibilitási követelmények nélkül.

**Fő Tulajdonságok:**
- **Energiahatékony:** A bányászat előre generált plotfájlokat használ számítási hash-elés helyett
- **Time-Bended Határidők:** Eloszlás transzformáció (exponenciálisról Weibull-ra, alak k=3) csökkenti a blokkidő szórását, miközben megtartja a 120 másodperces átlagot
- **Megbízás Támogatás:** Plot tulajdonosok kovácsolási jogokat delegálhatnak más címekre
- **Natív C++ Integráció:** Kriptográfiai algoritmusok C++-ban implementálva konszenzus validációhoz

**Bányászati Folyamat:**
```
Külső Bányász → get_mining_info → Nonce Számítás → submit_nonce →
Kovácsoló Sor → Határidő Várakozás → Blokk Kovácsolás → Hálózati Terjesztés →
Blokk Validáció → Lánc Bővítés
```

---

## Konszenzus Architektúra

### Blokk Szerkezet

A PoCX blokkok kibővítik a Bitcoin blokk szerkezetét további konszenzus mezőkkel:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plot seed (32 bájt)
    std::array<uint8_t, 20> account_id;       // Plot cím (20 bájtos hash160)
    uint32_t compression;                     // Skálázási szint; a blokk magasságához tartozó [min, cél] tartományban kell lennie (ma 1-2, legfeljebb 7)
    uint64_t nonce;                           // Bányászati nonce (64-bit)
    uint64_t quality;                         // Igényelt minőség (PoC hash kimenet)
};

class CBlockHeader {
    // Szabványos Bitcoin mezők
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX konszenzus mezők (felváltják nBits és nNonce mezőket)
    int nHeight;                              // Blokk magasság (kontextusfüggetlen validáció)
    uint256 generationSignature;              // Generációs aláírás (bányászati entrópia)
    uint64_t nBaseTarget;                     // Nehézség paraméter (inverz nehézség)
    PoCXProof pocxProof;                      // Bányászati bizonyíték

    // Blokk aláírás mezők
    std::array<uint8_t, 33> vchPubKey;        // Tömörített publikus kulcs (33 bájt)
    std::array<uint8_t, 65> vchSignature;     // Kompakt aláírás (65 bájt)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Tranzakciók
};
```

**Megjegyzés:** Az aláírás (`vchSignature`) ki van zárva a blokk hash számításból a módosíthatóság megakadályozása érdekében.

**Implementáció:** `src/primitives/block.h`

### Generációs Aláírás

A generációs aláírás bányászati entrópiát hoz létre és megakadályozza az előszámítási támadásokat.

**Számítás:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genezis Blokk:** Rögzített kezdeti generációs aláírást használ

**Implementáció:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (a `src/pocx/mining/block_context.cpp:GetNewBlockContext()`-ból hívva)

### Alap Célérték (Nehézség)

Az alap célérték a nehézség inverze — magasabb értékek könnyebb bányászatot jelentenek.

**Beállítási Algoritmus:**
- Cél blokkidő: 120 másodperc (minden hálózat)
- Beállítási intervallum: Minden blokk
- Mozgóátlagot használ a legutóbbi alap célértékekből
- Korlátozva a szélsőséges nehézségi kilengések megakadályozására

**Implementáció:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (a `src/node/blockstorage.cpp`-ben számítva, amikor egy blokkindex-bejegyzés létrejön, és `CBlockIndex::nNextBaseTarget`-ként gyorsítótárazva); ablakméret a `src/consensus/params.h`-ban

### Skálázási Szintek

A PoCX támogatja a skálázható proof-of-work-öt a plotfájlokban skálázási szinteken (Xn) keresztül.

A kódban, az RPC mezőkben és a hibanevekben a skálázási szint neve *compression* (tömörítés) (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). A két szó ugyanazt jelenti.

**Dinamikus Határok:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimum elfogadott szint
    uint32_t nPoCXTargetCompression;  // Ajánlott szint
};
```

**Skálázás Növelési Ütemterv:**
- Az 1., 3., 7., 15. és 31. felezésnél (körülbelül a 4., 12., 28., 60. és 124. évben) a minimum és a cél szint egyaránt 1-gyel emelkedik
- Fenntartja a biztonsági határt a plot létrehozási és keresési költségek között
- Maximum skálázási szint: 7 (cél = min + 1, ahol a min legfeljebb 6 lehet)

**Implementáció:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Bányászati Folyamat

### 1. Bányászati Információ Lekérés

**RPC Parancs:** `get_mining_info`

**Folyamat:**
1. `GetNewBlockContext(chainman)` hívása az aktuális blokklánc állapot lekéréséhez
2. Dinamikus tömörítési határok számítása az aktuális magassághoz
3. Bányászati paraméterek visszaadása

**Válasz:**
```json
{
  "generation_signature": "abc123...",
  "base_target": 18325193796,
  "height": 12345,
  "block_hash": "def456...",
  "target_quality": 18446744073709551615,
  "minimum_compression_level": 1,
  "target_compression_level": 2
}
```

Csak a PoCX-specifikus mezők láthatók. A válasz a szabványos `getmininginfo` mezőket is tartalmazza: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings`, valamint opcionálisan `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementáció:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Megjegyzések:**
- A `cs_main` a hívás teljes időtartama alatt tartva van
- A `target_quality` mindig a uint64 maximum (nem használt)
- A `block_hash` a csúcs hash-e; a `submit_nonce`-ban vissza kell küldeni, és ez az elavultság jelzője

### 2. Külső Bányászat

**Külső bányász felelősségei:**
1. Plotfájlok olvasása lemezről
2. Scoop számítása generációs aláírás és magasság alapján
3. Legjobb határidővel rendelkező nonce megtalálása
4. Beküldés a csomópontnak `submit_nonce`-on keresztül

**Plotfájl Formátum:**
- POC2 formátumon alapul (Burstcoin)
- Biztonsági javításokkal és skálázhatósági fejlesztésekkel kibővítve

**Bányász Implementáció:** Külső (pl. Scavenger alapján)

### 3. Nonce Beküldés és Validáció

**RPC Parancs:** `submit_nonce`

**Paraméterek:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (optional)
```

- A `raw_quality` tájékoztató jellegű: a csomópont újraszámítja a minőséget, és nem használja a beküldött értéket
- A `coinbase_outputs` opcionális pool kifizetési felosztás, `{address, amount_sat}` elemek tömbje

**Eredmény:** `{ "raw_quality": ..., "poc_time": ... }` (a számított minőség és a time-bended kovácsolási idő másodpercben)

**Validációs Folyamat (Optimalizált Sorrend):**

#### 1. Lépés: Gyors Formátum Validáció
```cpp
// Account ID: 40 hex karakter = 20 bájt
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex karakter = 32 bájt
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### 2. Lépés: Kontextus Beszerzés
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Visszaad: height, generation_signature, base_target, block_hash
```

**Zárolás:** A `cs_main` rövid időre van lefoglalva a kontextus beszerzése és a tárca ellenőrzése alatt

#### 3. Lépés: Kontextus Validáció
```cpp
// Magasság ellenőrzés
if (height != context.height) reject;

// Blokk hash ellenőrzés
if (block_hash != context.block_hash) reject;

// Generációs aláírás ellenőrzés
if (submitted_gen_sig != context.generation_signature) reject;

// Alap célérték ellenőrzés
if (base_target != context.base_target) reject;
```

#### 4. Lépés: Tárca Ellenőrzés
```cpp
// Effektív aláíró meghatározása (megbízások figyelembevételével)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Minden betöltött tárca ellenőrzése az effektív aláíró privát kulcsára
// A haveAccountKey() Available, Locked vagy Absent értéket ad vissza
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Megbízás Támogatás:** A plot tulajdonos kovácsolási jogokat rendelhet másik címhez. A tárcának az effektív aláíró kulcsával kell rendelkeznie, nem feltétlenül a plot tulajdonoséval. Egyetlen tárca elérhető kulccsal elegendő; a zárolt tárcát a csomópont külön jelzi, hogy az üzemeltető feloldhassa.

#### 5. Lépés: Tömörítés Validáció
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### 6. Lépés: Bizonyíték Validáció
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 bájt
    block_height,
    nonce,
    seed,                // 32 bájt
    compression,
    &result             // Kimenet: quality
);
```

**Algoritmus:**
1. Generációs aláírás dekódolása hex-ből
2. Minőség számítása a megadott tömörítési szinten
3. Nyers határidő számítása = quality / base_target (nincs küszöbérték-ellenőrzés)
4. Nyers minőségérték visszaadása

**Implementáció:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### 7. Lépés: Time Bending Számítás
```cpp
// Nyers nehézség-állított határidő (másodperc)
uint64_t raw_deadline = quality / base_target;

// Time-bended határidő (másodperc), a bányásznak poc_time néven visszaadva
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Time Bending Képlet:**
```
Y = scale * (X^(1/3))
ahol:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Cél:** Exponenciálist Weibull (alak k=3) eloszlássá transzformál. A nagyon jó megoldások később kovácsolódnak (a hálózatnak van ideje átnézni a lemezeit), a gyenge megoldások pedig hamarabb. Ez lerövidíti a hosszú blokkokat, miközben megtartja a 120 másodperces átlagot.

**Implementáció:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### 8. Lépés: Kovácsoló Beküldés
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // az elavultság egyetlen jelzője
    coinbase_outputs  // opcionális pool kifizetési felosztás (üres = egyetlen kimenet)
);
```

**Sor-Alapú Tervezés:**
- Beküldés hozzáadva a sorhoz (elutasítva, ha a sor megtelt — `MAX_QUEUE_SIZE` = 1000, hiba: `"Submission queue is full, please try again later"`)
- RPC azonnal visszatér
- Munkaszál aszinkron módon dolgoz fel

**Implementáció:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Kovácsoló Sor Feldolgozás

**Architektúra:**
- Egyetlen perzisztens munkaszál
- FIFO beküldési sor
- A kovácsolási állapotot az `m_forging_mutex` védi (a munkaszál írja, a validációból hívott védelmi kovácsolási callback olvassa)
- A `cs_main` csak rövid időre van lefoglalva, várakozás közben soha nincs tartva

**Munkaszál Fő Ciklus:**
```cpp
while (!shutdown) {
    // 1. Védelmi kovácsolási kérés (legmagasabb prioritás)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Sorban álló beküldések ellenőrzése
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Várakozás határidőre vagy új beküldésre
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // legalább 30 másodpercenként felébred
    }
}
```

**Védelmi Kovácsolás:** Amikor ugyanarra a csúcsra versengő blokk érkezik, a validáció egy regisztrált callbacken keresztül meghívja a `TryDefensiveForge()` függvényt. Ha a helyi megoldás minősége jobb (alacsonyabb), a munkaszál azonnal kovácsol, ahelyett hogy megvárná a határidejét, a bejövő blokk pedig `"pocx-defensive-forge"` indokkal elutasításra kerül. Lásd [5. Fejezet: Időszinkronizáció és Biztonság](5-timing-security.md#védelmi-kovácsolási-mechanizmus).

**ProcessSubmission Logika:**
```
1. Friss kontextus lekérése: GetNewBlockContext(*chainman)

2. Elavultság ellenőrzés (csendes eldobás):
   - block_hash eltérés → eldobás (lefedi a magasságot, a gen_sig-et és a reorg-okat)

3. Time-bended határidő számítása:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Minőség összehasonlítás (alacsonyabb = jobb):
   - Ha quality >= current_best ugyanarra a csúcsra → eldobás

5. Kovácsolási állapot frissítése:
   - Meglévő kovácsolás törlése (ha jobb találat)
   - Tárolás: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Számítás: forge_time = tip_block_time + deadline
   - Csúcs hash tárolása reorg észleléshez
```

**Implementáció:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Határidő Várakozás és Blokk Kovácsolás

**WaitForDeadlineOrNewSubmission:**

**Várakozási Feltételek:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Amikor a Határidő Lejár - Friss Kontextus Validáció:**
```
1. Aktuális kontextus lekérése: GetNewBlockContext(*chainman)

2. Csúcs hash validáció (lefedi a magasságot, a gen_sig-et és a reorg-okat):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Alap célérték szélső eset:
   if (forging_base_target != current_base_target) {
       // Határidő újraszámítása új alap célértékkel
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Újra várakozás
   }

4. Minden érvényes → ForgeBlock()
```

**ForgeBlock Folyamat:**

```
1. Effektív aláíró meghatározása (megbízás támogatás):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Coinbase script létrehozása:
   coinbase_script = P2WPKH(effective_signer);  // Effektív aláírónak fizet

3. Blokk sablon létrehozása:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Opcionális pool kifizetési felosztás:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // a maradék az effektív aláírónak

5. PoCX bizonyíték hozzáadása:
   block.pocxProof.account_id = plot_address;    // Eredeti plot cím
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Merkle gyökér újraszámítása:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Csak védelmi kovácsolásnál: az nTime előretolása az eredeti határidőre (aláírás előtt)

8. Blokk aláírása (wallet->signPoCXBlock):
   // Effektív aláíró kulcsát használja (eltérhet a plot tulajdonostól)
   block.vchPubKey = effective_signer_pubkey;    // előbb beállítva, a blokk hash lefedi
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Beküldés a láncnak:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Eredmény kezelés:
   if (accepted) {
       log_success();
       reset_forging_state();  // Kész a következő blokkra
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementáció:**
- Vezérlés: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- 1–6. lépés: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Aláírás: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Fő Tervezési Döntések:**
- Coinbase alapértelmezés szerint az effektív aláírónak fizet (egy kimenet, megbízások tiszteletben tartása); az opcionális `coinbase_outputs` felosztás a felsorolt kimeneteket fizeti ki, a maradékot pedig az effektív aláírónak küldi. A coinbase célcímét a konszenzus nem kényszeríti ki
- Bizonyíték az eredeti plot címet tartalmazza (validációhoz)
- Aláírás az effektív aláíró kulcsától (tulajdonjog bizonyítása)
- Sablon létrehozás automatikusan tartalmazza a mempool tranzakciókat

---

## Blokk Validáció

### Bejövő Blokk Validációs Folyamat

Amikor egy blokk érkezik a hálózatról vagy helyben kerül beküldésre, validáción megy keresztül több szakaszban:

### 1. Szakasz: Fejléc Validáció (CheckBlockHeader)

**Kontextusfüggetlen Validáció:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX Validáció (amikor ENABLE_POCX definiálva, fCheckPOW beállítva és magasság > 0):**

1. **Aláírás Validáció**: Blokk aláírás ellenőrzése `VerifyPoCXBlockCompactSignature()`-rel (hiba: `"bad-pocx-sig"`)
2. **Tömörítési Tartomány Ellenőrzés**: A `compression` ellenőrzése a `GetPoCXCompressionBounds()` határain belül (hiba: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Teljes PoC bizonyíték validáció `ValidateProofOfCapacity()`-vel (hiba: `"bad-pocx-proof"`)
4. **Minőség Egyezés**: A beküldött minőségnek egyeznie kell a számított minőséggel (hiba: `"bad-pocx-quality-mismatch"`)

A 3. és 4. lépés kimarad, ha a `skip_pocx_proof` be van állítva, azaz a fejléc bizonyítéka már validálva lett (kötegelt validáció fejléc-szinkronizálás közben, `src/pocx/consensus/batch_validation.cpp`). Regtesten ezek helyett egy determinisztikus szintetikus bizonyíték is elfogadott (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementáció:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### 2. Szakasz: Blokk Validáció (CheckBlock)

**Validál:**
- Merkle gyökér helyesség
- Tranzakció érvényesség
- Coinbase követelmények
- Blokk méret korlátok
- Szabványos Bitcoin konszenzus szabályok

**Implementáció:** `src/validation.cpp:CheckBlock()`

### 3. Szakasz: Kontextuális Fejléc Validáció (ContextualCheckBlockHeader)

**PoCX-Specifikus Validáció:**

```cpp
#ifdef ENABLE_POCX
    // 1. lépés: Blokk magasság validálása
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // 2. lépés: Generációs aláírás validálása
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // 3. lépés: Alap célérték validálása
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // 4. lépés: Az időbélyeg nincs túl messze a jövőben (MAX_FUTURE_BLOCK_TIME = 15 másodperc)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // 5. lépés: Az időbélyeg nem megy visszafelé
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // 6. lépés: Határidő időzítés ellenőrzése (time-bended határidő <= eltelt idő)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // 7. lépés: Védelmi kovácsolás (nem érvényességi szabály, a társ nem kap büntetést)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Validációs Lépések:**
1. **Magasság:** Az előző magasság + 1 kell legyen
2. **Generációs Aláírás:** Egyeznie kell az előző blokkból számított értékkel
3. **Alap Célérték:** Egyeznie kell az előző blokkból előre kiszámított értékkel
4. **Jövőbeli Korlát:** Az időbélyeg legfeljebb 15 másodperccel járhat a helyi óra előtt
5. **Monoton Idő:** Az időbélyeg nem lehet korábbi az előző blokkénál
6. **Határidő Időzítés:** A time-bended határidőnek ≤ kell lennie az eltelt időnél
7. **Védelmi Kovácsolás:** A blokk elutasításra kerül, ha a helyi kovácsoló jobb megoldással rendelkezik ugyanarra a csúcsra (lásd [5. Fejezet](5-timing-security.md#védelmi-kovácsolási-mechanizmus))

**Implementáció:** `src/validation.cpp:ContextualCheckBlockHeader()`

### 4. Szakasz: Blokk Csatlakoztatás (ConnectBlock)

**Teljes Kontextuális Validáció:**

```cpp
#ifdef ENABLE_POCX
    // Kiterjesztett aláírás validáció megbízás támogatással
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Kiterjesztett Aláírás Validáció:**
1. Alapvető aláírás validáció végrehajtása
2. Account ID kinyerése helyreállított pubkey-ből
3. Effektív aláíró lekérése plot címhez: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Pubkey account egyezésének ellenőrzése az effektív aláíróval

**Megbízás Logika:**
```cpp
// Tiszta függvény: a hívó oldja fel a megbízást a
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) hívással, és átadja
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Megbízott aláíró visszaadása
    }

    return plotAddress;  // Nincs megbízás - plot tulajdonos aláír
}
```

**Implementáció:**
- Csatlakoztatás: `src/validation.cpp:ConnectBlock()`
- Kiterjesztett validáció: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Megbízás logika: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### 5. Szakasz: Lánc Aktiválás

**ProcessNewBlock Folyamat:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validálás és lemezre tárolás
    2. ActivateBestChain → Lánccsúcs frissítése, ha ez a legjobb lánc
    3. Hálózat értesítése az új blokkról
```

**Implementáció:** `src/validation.cpp:ProcessNewBlock()`

### Validáció Összefoglaló

**Teljes Validációs Útvonal:**
```
Blokk Fogadás
    ↓
CheckBlockHeader (aláírás, tömörítés, PoC bizonyíték, minőség egyezés)
    ↓
CheckBlock (tranzakciók, merkle)
    ↓
ContextualCheckBlockHeader (magasság, gen sig, alap célérték, határidő)
    ↓
ConnectBlock (kiterjesztett aláírás megbízásokkal, állapot átmenetek)
    ↓
ActivateBestChain (reorg kezelés, lánc bővítés)
    ↓
Hálózati Terjesztés
```

---

## Megbízási Rendszer

### Áttekintés

A megbízások lehetővé teszik a plot tulajdonosoknak, hogy kovácsolási jogokat delegáljanak más címekre, miközben megtartják a plot tulajdonjogát.

**Felhasználási Esetek:**
- Pool bányászat (plotok pool címhez rendelése)
- Hideg tárolás (bányász kulcs elkülönítése a plot tulajdonjogtól)
- Többrésztvevős bányászat (megosztott infrastruktúra)

### Megbízás Architektúra

**Csak OP_RETURN Tervezés:**
- Megbízások OP_RETURN kimenetekben tárolva (nincs UTXO)
- Nincsenek költési követelmények (nincs dust, nincs díj a tartásért)
- CCoinsViewCache kiterjesztett állapotában nyilvántartva
- Késleltetési periódus után aktiválódik (alapértelmezett: 30 blokk; 4 regtesten)

**Megbízás Állapotok:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Nincs megbízás
    ASSIGNING = 1,   // Megbízás aktiválásra vár (késleltetési periódus)
    ASSIGNED = 2,    // Megbízás aktív, kovácsolás engedélyezett
    REVOKING = 3,    // Visszavonás folyamatban (késleltetési periódus, még aktív)
    REVOKED = 4      // Visszavonás befejezve, megbízás már nem aktív
};
```

### Megbízások Létrehozása

**Tranzakció Formátum:**
```cpp
Transaction {
    inputs: [...]  // legalább egy P2WPKH bemenet a plot címről (tulajdonjog bizonyítása)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // egyetlen 44 bájtos push (ASSIGNMENT_MARKER)
    ]
}
```

**Validációs Szabályok:**
1. Bemenetet plot tulajdonosnak kell aláírnia (tulajdonjog bizonyítása): P2WPKH bemenet a plot címről, sima SIGHASH_ALL-lal aláírva
2. OP_RETURN érvényes megbízás adatokat tartalmaz
3. Plot UNASSIGNED vagy REVOKED állapotban kell legyen
4. Nincs duplikált függő megbízás a mempool-ban, és blokkonként plotonként legfeljebb egy megbízás
5. Minimum tranzakciós díj fizetve

**Aktiválás:**
- Megbízás ASSIGNING-gá válik megerősítési magasságnál
- ASSIGNED lesz késleltetési periódus után (4 blokk regtest, 30 blokk mainnet)
- Késleltetés megakadályozza a megbízások gyors váltogatását blokkversenyek során

**Implementáció:** `src/pocx/assignments/opcodes.h`, validáció ConnectBlock-ban

### Megbízások Visszavonása

**Tranzakció Formátum:**
```cpp
Transaction {
    inputs: [...]  // legalább egy P2WPKH bemenet a plot címről (tulajdonjog bizonyítása)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // egyetlen 24 bájtos push (REVOCATION_MARKER)
    ]
}
```

**Validációs Szabályok:**
1. Ugyanaz a tulajdonjog-bizonyítás, mint a megbízásoknál
2. Plot ASSIGNED állapotban kell legyen (hiba: `"cannot-revoke-inactive"`); az aktiválási késleltetésben lévő megbízás nem vonható vissza
3. Blokkonként plotonként legfeljebb egy visszavonás, és nem lehet ugyanabban a blokkban, mint az adott plot megbízása

**Hatás:**
- Az állapot REVOKING-ra vált
- `nForgingRevocationDelay` blokk után (720 mainnet, 8 regtest) REVOKED-ra vált
- A plot tulajdonos újra kovácsolhat, miután a visszavonás hatályba lépett
- Ezután új megbízás hozható létre

### Megbízás Validáció Bányászat Közben

**Effektív Aláíró Meghatározás:**
```cpp
// submit_nonce validációban
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Blokk kovácsolásban
coinbase_script = P2WPKH(effective_signer);  // Jutalom alapértelmezés szerint ide megy

// Blokk aláírásban
signature = effective_signer_key.SignCompact(hash);  // Effektív aláíróval kell aláírni
```

**Blokk Validáció:**
```cpp
// VerifyPoCXBlockCompactSignature-ban (kiterjesztett)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Fő Tulajdonságok:**
- Bizonyíték mindig az eredeti plot címet tartalmazza
- Aláírásnak az effektív aláírótól kell származnia
- Coinbase alapértelmezés szerint az effektív aláírónak fizet (opcionális `coinbase_outputs` felosztás, a maradék az effektív aláírónak; a konszenzus nem kényszeríti ki)
- Validáció a blokk magasságnál érvényes megbízás állapotot használja

---

## Hálózati Terjesztés

### Blokk Bejelentés

**Szabványos Bitcoin P2P Protokoll:**
1. Kovácsolt blokk beküldve `ProcessNewBlock()`-on keresztül
2. Blokk validálva és lánchoz adva
3. Hálózati értesítés: `m_options.signals->BlockConnected()`
4. P2P réteg terjeszti a blokkot társaknak

**Implementáció:** Szabványos Bitcoin Core net_processing

### Blokk Továbbítás

**Kompakt Blokkok (BIP 152):**
- Hatékony blokk terjesztéshez használt
- Csak tranzakció ID-k küldve kezdetben
- Társak kérik a hiányzó tranzakciókat

**Teljes Blokk Továbbítás:**
- Tartalék, amikor a kompakt blokkok sikertelenek
- Teljes blokk adat továbbítva

### Lánc Reorganizációk

**Reorg Kezelés:**
```cpp
// Kovácsoló munkaszálban
if (current_tip_hash != stored_tip_hash) {
    // Lánc reorganizáció észlelve
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Blokklánc-Szintű:**
- Szabványos Bitcoin Core reorg kezelés
- Legjobb lánc chainwork alapján meghatározva
- Leválasztott blokkok visszakerülnek a mempool-ba

---

## Műszaki Részletek

### Holtpont Megelőzés

**ABBA Holtpont Minta (Megelőzve):**
```
A Szál: cs_main → cs_wallet
B Szál: cs_wallet → cs_main
```

**Megoldás:**
1. **submit_nonce:** A `cs_main` kétszer, rövid időre van lefoglalva, a bizonyíték validáció alatt soha nincs tartva
   - `GetNewBlockContext()` belsőleg kezeli a zárolást
   - Második rövid beszerzés a megbízás lekérdezéséhez
   - Minden validáció kovácsoló beküldés előtt

2. **Kovácsoló:** Sor-alapú architektúra
   - Egyetlen munkaszál (leállításkor join-nal bevárva)
   - Friss kontextus minden hozzáférésnél
   - A `cs_main` csak rövid csúcs-lekérdezésekhez van lefoglalva, soha nem a `cs_wallet` tartása közben

3. **Tárca ellenőrzések:** Költséges műveletek előtt végrehajtva
   - Korai elutasítás, ha nincs elérhető kulcs
   - Elkülönítve a blokklánc állapot hozzáféréstől

### Teljesítmény Optimalizációk

**Gyors-Hiba Validáció:**
```
1. Formátum ellenőrzések (azonnali)
2. Kontextus validáció (könnyűsúlyú)
3. Tárca ellenőrzés (helyi)
4. Bizonyíték validáció (költséges SIMD)
```

**Egyetlen Kontextus Lekérés:**
- Egy `GetNewBlockContext()` hívás beküldésenként
- Eredmények gyorsítótárazása többszöri ellenőrzésekhez
- Egy további rövid cs_main beszerzés (megbízás lekérdezés az RPC-ben, csúcs időpontja a kovácsolóban)

**Sor Hatékonyság:**
- Könnyűsúlyú beküldési struktúra
- Nincs base_target/deadline a sorban (frissen újraszámolva)
- Minimális memórialábnyom

### Elavultság Kezelés

**"Buta" Kovácsoló Tervezés:**
- Nincs validációs-interfész esemény feliratkozás (az egyetlen kapcsolódási pont a fejléc validációból hívott védelmi kovácsolási callback)
- Lusta validáció szükség esetén
- Elavult beküldések csendes eldobása

**Előnyök:**
- Egyszerű architektúra
- Nincs komplex szinkronizáció
- Robusztus szélső esetekben

**Kezelt Szélső Esetek:**
- Csúcs hash változások (új blokk, új magasság, új generációs aláírás) → eldobás
- Alap célérték változások → határidő újraszámítása
- Reorg-ok → kovácsolási állapot visszaállítás

### Kriptográfiai Részletek

**Generációs Aláírás:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Blokk Aláírás Hash:**
```cpp
// HashWriter-t használ (dupla SHA256) Bitcoin szerializációval (hossz-előtagos sztringek)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // dupla SHA256
```

**Kompakt Aláírás Formátum:**
- 65 bájt: [recovery_id][r][s]
- Lehetővé teszi a publikus kulcs helyreállítását
- Helytakarékosságra használt

**Account ID:**
- 20 bájtos HASH160 a tömörített publikus kulcsból
- Ugyanaz a 20 bájtos kulcs hash, mint egy P2WPKH witness program; a PoCX csak P2WPKH (bech32) címeket fogad el

### Ismert Korlátozások

1. Nincsenek teljesítménymutatók (beküldési ráták, határidő eloszlások)
2. Nincs részletes hibakategorizáció bányászoknak
3. Korlátozott kovácsoló állapot lekérdezés (aktuális határidő, sormélység)

---

## Kód Hivatkozások

**Központi Implementációk:**
- RPC Interfész: `src/pocx/rpc/mining.cpp`
- Kovácsoló Sor: `src/pocx/mining/scheduler.cpp`
- Bizonyíték Validáció: `src/pocx/consensus/proof.cpp`
- Aláírás Validáció: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Blokk Validáció: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Megbízás Logika: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Kontextus Kezelés: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Adatstruktúrák:**
- Blokk Formátum: `src/primitives/block.h`
- Konszenzus Paraméterek: `src/consensus/params.h`
- Megbízás Nyilvántartás: `src/coins.h` (CCoinsViewCache kiterjesztések)

---

## Függelék: Algoritmus Specifikációk

### Time Bending Képlet

**Matematikai Definíció:**
```
raw_deadline = quality / base_target  (nyers)

time_bended_deadline = scale * (raw_deadline)^(1/3)

ahol:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementáció:**
- Fixpontos aritmetika (Q42 formátum)
- Csak egész köbgyök számítás
- 256-bites aritmetikára optimalizált

### Minőség Számítás

**Folyamat:**
1. A scoop index (0–4095) származtatása a generációs aláírásból és a magasságból
2. A nonce adott scoop-jának megszerzése az állított skálázási szinten: a bányász a plotból olvassa ki, a validátor újragenerálja (2^szint alap nonce XOR-ja)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Az eredmény a minőség (az alacsonyabb a jobb)

**Skálázás:**
- X0 szint: POC2 alapvonal (elméleti)
- X1 szint: XOR-transzponálás alapvonal
- Xn szint: 2^(n-1) × X1 munka beágyazva
- Magasabb skálázás = több plot generálási munka

### Alap Célérték Beállítás

**Minden blokk beállítás:**
1. Mozgóátlag számítása legutóbbi alap célértékekből
2. Tényleges időtartam vs cél időtartam számítása gördülő ablakhoz
3. Alap célérték arányos beállítása
4. Korlátozás szélsőséges kilengések megakadályozására

**Képlet:**
```
avg_base_target = moving_average(legutóbbi alap célértékek)

// Hibrid korrekció: a falióra szerinti idő a time-bended határidőkkel korrigálva
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = az ablak minden blokkjának quality / base_target értéke (a nyers, Time Bending előtti határideje)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, a prev_base_target ±20%-a)
new_base_target = min(new_base_target, genesis_base_target)   // soha nem könnyebb, mint a genezis
new_base_target = max(new_base_target, 1)
```

A genezist követő blokk változatlanul a genezis alap célértékét használja.

---

*Ez a dokumentáció a PoCX konszenzus implementációt tükrözi a v31.3.1-pocx (2026. december) állapot szerint.*

---

[← Előző: Plotfájl Formátum](2-plot-format.md) | [📘 Tartalomjegyzék](index.md) | [Következő: Kovácsolási Megbízások →](4-forging-assignments.md)
