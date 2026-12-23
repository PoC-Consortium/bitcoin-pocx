[← Föregående: Plotformat](2-plot-format.md) | [📘 Innehållsförteckning](index.md) | [Nästa: Forgningstilldelningar →](4-forging-assignments.md)

---

# Kapitel 3: Bitcoin-PoCX konsensus och miningprocess

Fullständig teknisk specifikation av PoCX (Proof of Capacity neXt generation)-konsensusmekanismen och miningprocessen integrerad i Bitcoin Core.

---

## Innehållsförteckning

1. [Översikt](#översikt)
2. [Konsensusarkitektur](#konsensusarkitektur)
3. [Miningprocess](#miningprocess)
4. [Blockvalidering](#blockvalidering)
5. [Tilldelningssystem](#tilldelningssystem)
6. [Nätverkspropagering](#nätverkspropagering)
7. [Tekniska detaljer](#tekniska-detaljer)
8. [Appendix: Algoritmspecifikationer](#appendix-algoritmspecifikationer)

---

## Översikt

Bitcoin-PoCX implementerar en ren Proof of Capacity-konsensusmekanism som fullständig ersättning för Bitcoins Proof of Work. Detta är en ny kedja utan krav på bakåtkompatibilitet.

**Nyckelegenskaper:**
- **Energieffektiv:** Mining använder förgenererade plotfiler istället för beräkningshashning
- **Tidsböjda deadlines:** Fördelningsomvandling (exponentiell→Weibull, formparameter k=3) minskar blocktidens varians och behåller genomsnittet på 120 sekunder
- **Tilldelningsstöd:** Plotägare kan delegera forgningsrättigheter till andra adresser
- **Native C++-integration:** Kryptografiska algoritmer implementerade i C++ för konsensusvalidering

**Miningflöde:**
```
Extern miner → get_mining_info → Beräkna nonce → submit_nonce ->
Forger-kö → Deadline-väntan → Blockforgning → Nätverkspropagering ->
Blockvalidering → Kedjeutökning
```

---

## Konsensusarkitektur

### Blockstruktur

PoCX-block utökar Bitcoins blockstruktur med ytterligare konsensusfält:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plot-seed (32 bytes)
    std::array<uint8_t, 20> account_id;       // Plotadress (20-byte hash160)
    uint32_t compression;                     // Skalningsnivå; måste ligga inom [min, mål] för blockhöjden (i dag 1-2, högst 7)
    uint64_t nonce;                           // Miningnonce (64-bit)
    uint64_t quality;                         // Hävdad kvalitet (PoC-hashutdata)
};

class CBlockHeader {
    // Standard Bitcoin-fält
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX-konsensusfält (ersätter nBits och nNonce)
    int nHeight;                              // Blockhöjd (kontextfri validering)
    uint256 generationSignature;              // Generationssignatur (miningentropi)
    uint64_t nBaseTarget;                     // Svårighetsparameter (inverterad svårighet)
    PoCXProof pocxProof;                      // Miningbevis

    // Blocksignaturfält
    std::array<uint8_t, 33> vchPubKey;        // Komprimerad publik nyckel (33 bytes)
    std::array<uint8_t, 65> vchSignature;     // Kompakt signatur (65 bytes)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transaktioner
};
```

**Notera:** Signaturen (`vchSignature`) exkluderas från blockhashberäkning för att förhindra formbarhet.

**Implementation:** `src/primitives/block.h`

### Generationssignatur

Generationssignaturen skapar miningentropi och förhindrar förberäkningsattacker.

**Beräkning:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesisblock:** Använder en hårdkodad initial generationssignatur

**Implementation:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (anropas från `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Basmål (svårighet)

Basmål är det inverterade av svårighet - högre värden betyder enklare mining.

**Justeringsalgoritm:**
- Målblocktid: 120 sekunder (alla nätverk)
- Justeringsintervall: Varje block
- Använder glidande medelvärde av senaste basmål
- Begränsad för att förhindra extrema svårighetssvängningar

**Implementation:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (beräknas i `src/node/blockstorage.cpp` när en blockindexpost skapas och cachas som `CBlockIndex::nNextBaseTarget`); fönsterstorlek i `src/consensus/params.h`

### Skalningsnivåer

PoCX stöder skalbart proof-of-work i plotfiler genom skalningsnivåer (Xn).

I kod, RPC-fält och felnamn kallas skalningsnivån *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). De två orden betyder samma sak.

**Dynamiska gränser:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minsta accepterade nivå
    uint32_t nPoCXTargetCompression;  // Rekommenderad nivå
};
```

**Schema för skalningsökning:**
- Vid halveringarna 1, 3, 7, 15 och 31 (ungefär år 4, 12, 28, 60 och 124) höjs minimi- och målnivån med 1 vardera
- Bibehåller säkerhetsmarginal mellan plotskapande och uppslagskostnader
- Maximal skalningsnivå: 7 (mål = min + 1, där min som högst blir 6)

**Implementation:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Miningprocess

### 1. Hämtning av mininginformation

**RPC-kommando:** `get_mining_info`

**Process:**
1. Anropa `GetNewBlockContext(chainman)` för att hämta aktuellt blockchainstillstånd
2. Beräkna dynamiska kompressionsgränser för aktuell höjd
3. Returnera miningparametrar

**Svar:**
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

Endast de PoCX-specifika fälten visas. Svaret innehåller även standardfälten från `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` samt eventuellt `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementation:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Noteringar:**
- `cs_main` hålls under hela anropet
- `target_quality` är alltid uint64-maximum (används inte)
- `block_hash` är tippens hash; den måste skickas tillbaka i `submit_nonce` och är inaktualitetsindikatorn

### 2. Extern mining

**Externa miners ansvar:**
1. Läs plotfiler från disk
2. Beräkna scoop baserat på generationssignatur och höjd
3. Hitta nonce med bästa deadline
4. Skicka till nod via `submit_nonce`

**Plotfilformat:**
- Baserat på POC2-format (Burstcoin)
- Förbättrat med säkerhetsfixar och skalbarhetförbättringar

**Minerimplementation:** Extern (t.ex. baserad på Scavenger)

### 3. Nonce-inlämning och validering

**RPC-kommando:** `submit_nonce`

**Parametrar:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (valfritt)
```

- `raw_quality` är rådgivande: noden beräknar om kvaliteten och använder inte det inskickade värdet
- `coinbase_outputs` är en valfri uppdelning av poolutbetalningen, en array av `{address, amount_sat}`

**Resultat:** `{ "raw_quality": ..., "poc_time": ... }` (beräknad kvalitet och tidsböjd forgningstid i sekunder)

**Valideringsflöde (optimerad ordning):**

#### Steg 1: Snabb formatvalidering
```cpp
// Konto-ID: 40 hex-tecken = 20 bytes
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex-tecken = 32 bytes
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Steg 2: Kontextinhämtning
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Returnerar: height, generation_signature, base_target, block_hash
```

**Låsning:** `cs_main` tas kortvarigt under kontextinhämtningen och plånboksverifieringen

#### Steg 3: Kontextvalidering
```cpp
// Höjdkontroll
if (height != context.height) reject;

// Blockhashkontroll
if (block_hash != context.block_hash) reject;

// Generationssignaturkontroll
if (submitted_gen_sig != context.generation_signature) reject;

// Basmålskontroll
if (base_target != context.base_target) reject;
```

#### Steg 4: Plånboksverifiering
```cpp
// Bestäm effektiv signerare (med hänsyn till tilldelningar)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Kontrollera varje laddad plånbok efter den effektiva signerarens privata nyckel
// haveAccountKey() returnerar Available, Locked eller Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Tilldelningsstöd:** Plotägare kan tilldela forgningsrättigheter till annan adress. Plånboken måste ha nyckel för den effektiva signeraren, inte nödvändigtvis plotägaren. Det räcker med en plånbok som har en tillgänglig nyckel; en låst plånbok rapporteras separat så att operatören kan låsa upp den.

#### Steg 5: Kompressionsvalidering
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Steg 6: Bevisvalidering
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 bytes
    block_height,
    nonce,
    seed,                // 32 bytes
    compression,
    &result             // Utdata: quality
);
```

**Algoritm:**
1. Avkoda generationssignaturen från hex
2. Beräkna kvaliteten på den angivna kompressionsnivån
3. Beräkna rå deadline = quality / base_target (ingen tröskelkontroll)
4. Returnera det råa kvalitetsvärdet

**Implementation:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Steg 7: Time Bending-beräkning
```cpp
// Rå svårighetsjusterad deadline (sekunder)
uint64_t raw_deadline = quality / base_target;

// Tidsböjd deadline (sekunder), returneras till minern som poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Time Bending-formel:**
```
Y = scale * (X^(1/3))
där:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Syfte:** Omvandlar exponentiell till Weibull-fördelning (formparameter k=3). Mycket bra lösningar forgas senare (nätverket har tid att skanna sina diskar) och dåliga lösningar forgas tidigare. Detta kortar långa block samtidigt som genomsnittet på 120 sekunder behålls.

**Implementation:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Steg 8: Inlämning till forgern
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // enda inaktualitetsindikatorn
    coinbase_outputs  // valfri uppdelning av poolutbetalningen (tom = en enda utdata)
);
```

**Köbaserad design:**
- Inlämning läggs till i kö (avvisas om kön är full — `MAX_QUEUE_SIZE` = 1000, fel `"Submission queue is full, please try again later"`)
- RPC returnerar omedelbart
- Arbetartråd bearbetar asynkront

**Implementation:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Forger-köbearbetning

**Arkitektur:**
- Enskild persistent arbetartråd
- FIFO-inlämningskö
- Forgningstillståndet skyddas av `m_forging_mutex` (skrivs av arbetartråden, läses av callbacken för defensiv forgning från valideringen)
- `cs_main` tas bara kortvarigt och hålls aldrig under väntan

**Arbetartrådens huvudloop:**
```cpp
while (!shutdown) {
    // 1. Begäran om defensiv forgning (högsta prioritet)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Kontrollera efter köade inlämningar
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Vänta på deadline eller ny inlämning
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // vaknar minst var 30:e sekund
    }
}
```

**Defensiv forgning:** När ett konkurrerande block för samma tipp anländer anropar valideringen `TryDefensiveForge()` via en registrerad callback. Om den lokala lösningen har bättre (lägre) kvalitet forgar arbetartråden omedelbart i stället för att vänta på sin deadline, och det inkommande blocket avvisas med `"pocx-defensive-forge"`. Se [Kapitel 5: Tidssynkronisering och säkerhet](5-timing-security.md#defensiv-forgningsmekanism).

**ProcessSubmission-logik:**
```
1. Hämta färsk kontext: GetNewBlockContext(*chainman)

2. Inaktualitetskontroll (tyst kassering):
   - block_hash stämmer inte → kassera (täcker höjd, gen_sig och reorgar)

3. Beräkna tidsböjd deadline:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Kvalitetsjämförelse (lägre = bättre):
   - Om kvalitet >= current_best för samma tipp → kassera

5. Uppdatera forgningstillstånd:
   - Avbryt befintlig forgning (om bättre hittad)
   - Lagra: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Beräkna: forge_time = tip_block_time + deadline
   - Lagra tipphash för reorg-detektering
```

**Implementation:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Deadline-väntan och blockforgning

**WaitForDeadlineOrNewSubmission:**

**Väntevillkor:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**När deadline nåtts - färsk kontextvalidering:**
```
1. Hämta aktuell kontext: GetNewBlockContext(*chainman)

2. Tipphashvalidering (täcker höjd, gen_sig och reorgar):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Basmål-kantfall:
   if (forging_base_target != current_base_target) {
       // Omberäkna deadline med nytt basmål
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Vänta igen
   }

4. Allt giltigt → ForgeBlock()
```

**ForgeBlock-process:**

```
1. Bestäm effektiv signerare (tilldelningsstöd):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Skapa coinbase-skript:
   coinbase_script = P2WPKH(effective_signer);  // Betalar effektiv signerare

3. Skapa blockmall:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Valfri uppdelning av poolutbetalningen:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // resten till effektiv signerare

5. Lägg till PoCX-bevis:
   block.pocxProof.account_id = plot_address;    // Original plotadress
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Omberäkna merkle root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Endast defensiv forgning: flytta fram nTime till den ursprungliga deadlinen (före signering)

8. Signera block (wallet->signPoCXBlock):
   // Använd effektiv signerares nyckel (kan skilja sig från plotägare)
   block.vchPubKey = effective_signer_pubkey;    // sätts först, blockhashen omfattar den
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Skicka till kedja:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Resultathantering:
   if (accepted) {
       log_success();
       reset_forging_state();  // Redo för nästa block
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementation:**
- Orkestrering: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Steg 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Signering: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Viktiga designbeslut:**
- Coinbase betalar som standard den effektiva signeraren (en utdata, respekterar tilldelningar); en valfri `coinbase_outputs`-uppdelning betalar de angivna utdata och skickar resten till den effektiva signeraren. Coinbase-destinationen upprätthålls inte av konsensus
- Bevis innehåller original plotadress (för validering)
- Signatur från effektiv signerares nyckel (ägarskapsbevis)
- Mallskapande inkluderar mempooltransaktioner automatiskt

---

## Blockvalidering

### Valideringsflöde för inkommande block

När ett block tas emot från nätverket eller skickas lokalt genomgår det validering i flera steg:

### Steg 1: Headervalidering (CheckBlockHeader)

**Kontextfri validering:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX-validering (när ENABLE_POCX är definierat, fCheckPOW är satt och höjd > 0):**

1. **Signaturvalidering**: Verifiera blocksignaturen via `VerifyPoCXBlockCompactSignature()` (fel: `"bad-pocx-sig"`)
2. **Kontroll av kompressionsintervall**: Verifiera att `compression` ligger inom gränserna från `GetPoCXCompressionBounds()` (fel: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Fullständig validering av PoC-beviset via `ValidateProofOfCapacity()` (fel: `"bad-pocx-proof"`)
4. **Kvalitetsmatchning**: Den inskickade kvaliteten måste stämma med den beräknade kvaliteten (fel: `"bad-pocx-quality-mismatch"`)

Steg 3 och 4 hoppas över när `skip_pocx_proof` är satt, dvs. när headerns bevis redan har validerats (batchvalidering under headersynkronisering, `src/pocx/consensus/batch_validation.cpp`). På regtest accepteras ett deterministiskt syntetiskt bevis i deras ställe (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementation:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Steg 2: Blockvalidering (CheckBlock)

**Validerar:**
- Merkle root-korrekthet
- Transaktionsgiltighet
- Coinbase-krav
- Blockstorleksgränser
- Standard Bitcoin-konsensusregler

**Implementation:** `src/validation.cpp:CheckBlock()`

### Steg 3: Kontextuell headervalidering (ContextualCheckBlockHeader)

**PoCX-specifik validering:**

```cpp
#ifdef ENABLE_POCX
    // Steg 1: Validera blockhöjd
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Steg 2: Validera generationssignatur
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Steg 3: Validera basmål
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Steg 4: Tidsstämpeln ligger inte för långt in i framtiden (MAX_FUTURE_BLOCK_TIME = 15 sekunder)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Steg 5: Tidsstämpeln går inte bakåt
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Steg 6: Verifiera deadline-timing (tidsböjd deadline <= förfluten tid)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Steg 7: Defensiv forgning (ingen giltighetsregel, peeren bestraffas inte)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Valideringssteg:**
1. **Höjd:** Måste vara föregående höjd + 1
2. **Generationssignatur:** Måste stämma med det värde som beräknats från föregående block
3. **Basmål:** Måste stämma med det förberäknade värdet från föregående block
4. **Framtidsgräns:** Tidsstämpeln får ligga högst 15 sekunder framför den lokala klockan
5. **Monoton tid:** Tidsstämpeln får inte vara tidigare än föregående blocks
6. **Deadline-timing:** Tidsböjd deadline måste vara ≤ förfluten tid
7. **Defensiv forgning:** Blocket avvisas om den lokala forgern har en bättre lösning för samma tipp (se [Kapitel 5](5-timing-security.md#defensiv-forgningsmekanism))

**Implementation:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Steg 4: Blockanslutning (ConnectBlock)

**Fullständig kontextuell validering:**

```cpp
#ifdef ENABLE_POCX
    // Utökad signaturvalidering med tilldelningsstöd
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Utökad signaturvalidering:**
1. Utför grundläggande signaturvalidering
2. Extrahera konto-ID från återställd pubkey
3. Hämta effektiv signerare för plotadress: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verifiera att pubkey-konto matchar effektiv signerare

**Tilldelningslogik:**
```cpp
// Ren funktion: anroparen slår upp tilldelningen via
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) och skickar in den
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Returnera tilldelad signerare
    }

    return plotAddress;  // Ingen tilldelning - plotägare signerar
}
```

**Implementation:**
- Anslutning: `src/validation.cpp:ConnectBlock()`
- Utökad validering: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Tilldelningslogik: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Steg 5: Kedjeaktivering

**ProcessNewBlock-flöde:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validera och lagra på disk
    2. ActivateBestChain → Uppdatera kedjetipp om detta är bästa kedja
    3. Meddela nätverk om nytt block
```

**Implementation:** `src/validation.cpp:ProcessNewBlock()`

### Valideringssammanfattning

**Komplett valideringsväg:**
```
Ta emot block
    ↓
CheckBlockHeader (signatur, kompression, PoC-bevis, kvalitetsmatchning)
    ↓
CheckBlock (transaktioner, merkle)
    ↓
ContextualCheckBlockHeader (höjd, gen sig, basmål, deadline)
    ↓
ConnectBlock (utökad signatur med tilldelningar, tillståndsövergångar)
    ↓
ActivateBestChain (reorg-hantering, kedjeutökning)
    ↓
Nätverkspropagering
```

---

## Tilldelningssystem

### Översikt

Tilldelningar tillåter plotägare att delegera forgningsrättigheter till andra adresser samtidigt som plotägarskapet bibehålls.

**Användningsfall:**
- Poolmining (plottar tilldelar till pooladress)
- Kall lagring (miningnyckel separat från plotägarskap)
- Flerpartsmining (delad infrastruktur)

### Tilldelningsarkitektur

**OP_RETURN-baserad design:**
- Tilldelningar lagrade i OP_RETURN-utdata (ingen UTXO)
- Inga utgiftskrav (ingen dust, inga avgifter för att hålla)
- Spårade i CCoinsViewCache-utökat tillstånd
- Aktiverade efter fördröjningsperiod (standard: 30 block; 4 på regtest)

**Tilldelningsstatus:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Ingen tilldelning existerar
    ASSIGNING = 1,   // Tilldelning väntar på aktivering (fördröjningsperiod)
    ASSIGNED = 2,    // Tilldelning aktiv, forgning tillåten
    REVOKING = 3,    // Återkallelse väntar (fördröjningsperiod, fortfarande aktiv)
    REVOKED = 4      // Återkallelse slutförd, tilldelning inte längre aktiv
};
```

### Skapa tilldelningar

**Transaktionsformat:**
```cpp
Transaction {
    inputs: [...]  // minst en P2WPKH-input från plotadressen (bevisar ägarskap)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // en enda 44-byte push (ASSIGNMENT_MARKER)
    ]
}
```

**Valideringsregler:**
1. Input måste vara signerad av plotägare (bevisar ägarskap): en P2WPKH-input från plotadressen signerad med ren SIGHASH_ALL
2. OP_RETURN innehåller giltig tilldelningsdata
3. Plot måste vara UNASSIGNED eller REVOKED
4. Inga dubbletter av väntande tilldelningar i mempool, och högst en tilldelning per plot i ett block
5. Minsta transaktionsavgift betald

**Aktivering:**
- Tilldelning blir ASSIGNING vid bekräftelsehöjd
- Blir ASSIGNED efter fördröjningsperiod (4 block regtest, 30 block mainnet)
- Fördröjning förhindrar snabba omtilldelningar under blockrace

**Implementation:** `src/pocx/assignments/opcodes.h`, validering i ConnectBlock

### Återkalla tilldelningar

**Transaktionsformat:**
```cpp
Transaction {
    inputs: [...]  // minst en P2WPKH-input från plotadressen (bevisar ägarskap)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // en enda 24-byte push (REVOCATION_MARKER)
    ]
}
```

**Valideringsregler:**
1. Samma ägarskapsbevis som för tilldelningar
2. Plot måste vara ASSIGNED (fel: `"cannot-revoke-inactive"`); en tilldelning som fortfarande befinner sig i sin aktiveringsfördröjning kan inte återkallas
3. Högst en återkallelse per plot i ett block, och inte i samma block som en tilldelning för den ploten

**Effekt:**
- Tillståndet övergår till REVOKING
- Efter `nForgingRevocationDelay` block (720 mainnet, 8 regtest) övergår det till REVOKED
- Plotägaren kan forga igen när återkallelsen har trätt i kraft
- Kan skapa ny tilldelning efteråt

### Tilldelningsvalidering under mining

**Bestämning av effektiv signerare:**
```cpp
// I submit_nonce-validering
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// I blockforgning
coinbase_script = P2WPKH(effective_signer);  // Belöning går hit som standard

// I blocksignatur
signature = effective_signer_key.SignCompact(hash);  // Måste signera med effektiv signerare
```

**Blockvalidering:**
```cpp
// I VerifyPoCXBlockCompactSignature (utökad)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Nyckelegenskaper:**
- Bevis innehåller alltid original plotadress
- Signatur måste vara från effektiv signerare
- Coinbase betalar som standard effektiv signerare (valfri `coinbase_outputs`-uppdelning, resten till effektiv signerare; upprätthålls inte av konsensus)
- Validering använder tilldelningsstatus vid blockhöjd

---

## Nätverkspropagering

### Blockannonsering

**Standard Bitcoin P2P-protokoll:**
1. Forgat block skickas via `ProcessNewBlock()`
2. Block valideras och läggs till kedja
3. Nätverksnotifiering: `m_options.signals->BlockConnected()`
4. P2P-lagret sänder block till peers

**Implementation:** Standard Bitcoin Core net_processing

### Blockrelä

**Compact Blocks (BIP 152):**
- Används för effektiv blockpropagering
- Endast transaktions-ID:n skickas initialt
- Peers begär saknade transaktioner

**Full blockrelä:**
- Fallback när compact blocks misslyckas
- Fullständig blockdata överförs

### Kedjereorganiseringar

**Reorg-hantering:**
```cpp
// I forger-arbetartråd
if (current_tip_hash != stored_tip_hash) {
    // Kedjereorganisering detekterad
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Blockchainnivå:**
- Standard Bitcoin Core reorg-hantering
- Bästa kedja bestäms av chainwork
- Frånkopplade block returneras till mempool

---

## Tekniska detaljer

### Deadlock-förebyggande

**ABBA-deadlock-mönster (förhindrat):**
```
Tråd A: cs_main → cs_wallet
Tråd B: cs_wallet → cs_main
```

**Lösning:**
1. **submit_nonce:** `cs_main` tas kortvarigt två gånger och hålls aldrig under bevisvalidering
   - `GetNewBlockContext()` hanterar låsning internt
   - Ett andra kort förvärv för tilldelningsuppslaget
   - All validering före forger-inlämning

2. **Forger:** Köbaserad arkitektur
   - Enskild arbetartråd (joinas vid avstängning)
   - Färsk kontext vid varje åtkomst
   - `cs_main` tas bara för korta tippuppslag, aldrig medan `cs_wallet` hålls

3. **Plånbokskontroller:** Utförs före dyra operationer
   - Tidig avvisning om ingen nyckel tillgänglig
   - Separerad från blockchain-tillståndsåtkomst

### Prestandaoptimeringar

**Fail-fast-validering:**
```
1. Formatkontroller (omedelbart)
2. Kontextvalidering (lättviktig)
3. Plånboksverifiering (lokal)
4. Bevisvalidering (dyr SIMD)
```

**Enskild kontextinhämtning:**
- Ett `GetNewBlockContext()`-anrop per inlämning
- Cacheresultat för flera kontroller
- Ytterligare ett kort cs_main-förvärv (tilldelningsuppslag i RPC:n, tipptid i forgern)

**Köeffektivitet:**
- Lättviktig inlämningsstruktur
- Inget basmål/deadline i kö (omberäknas färskt)
- Minimalt minnesavtryck

### Inaktualitetshantering

**"Dum" forger-design:**
- Inga händelseprenumerationer på valideringsgränssnittet (den enda kroken är callbacken för defensiv forgning, som anropas från headervalideringen)
- Lat validering vid behov
- Tyst kassering av inaktuella inlämningar

**Fördelar:**
- Enkel arkitektur
- Ingen komplex synkronisering
- Robust mot kantfall

**Kantfall som hanteras:**
- Tipphashändringar (nytt block, ny höjd, ny generationssignatur) → kassera
- Basmåländringar → omberäkna deadline
- Reorgar → återställ forgningstillstånd

### Kryptografiska detaljer

**Generationssignatur:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Blocksignaturhash:**
```cpp
// Använder HashWriter (dubbel SHA256) med Bitcoin-serialisering (längdprefixade strängar)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // dubbel SHA256
```

**Kompakt signaturformat:**
- 65 bytes: [recovery_id][r][s]
- Möjliggör återställning av publik nyckel
- Används för utrymmeseffektivitet

**Konto-ID:**
- 20-byte HASH160 av komprimerad publik nyckel
- Samma 20-byte nyckelhash som ett P2WPKH-witnessprogram; PoCX accepterar endast P2WPKH-adresser (bech32)

### Kända begränsningar

1. Inga prestandamått (inlämningsfrekvenser, deadline-fördelningar)
2. Ingen detaljerad felkategorisering för miners
3. Begränsad forger-statusförfrågning (aktuell deadline, ködjup)

---

## Kodreferenser

**Kärnimplementationer:**
- RPC-gränssnitt: `src/pocx/rpc/mining.cpp`
- Forger-kö: `src/pocx/mining/scheduler.cpp`
- Bevisvalidering: `src/pocx/consensus/proof.cpp`
- Signaturvalidering: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Blockvalidering: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Tilldelningslogik: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Kontexthantering: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Datastrukturer:**
- Blockformat: `src/primitives/block.h`
- Konsensusparametrar: `src/consensus/params.h`
- Tilldelningsspårning: `src/coins.h` (CCoinsViewCache-utökningar)

---

## Appendix: Algoritmspecifikationer

### Time Bending-formel

**Matematisk definition:**
```
raw_deadline = quality / base_target  (rå)

time_bended_deadline = scale * (raw_deadline)^(1/3)

där:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementation:**
- Fastpunktsaritmetik (Q42-format)
- Endast heltals-kubikrotsberäkning
- Optimerad för 256-bitars aritmetik

### Kvalitetsberäkning

**Process:**
1. Härled scoop-index (0–4095) från generationssignaturen och höjden
2. Hämta den scoopen för noncen på den hävdade skalningsnivån: en miner läser den från ploten, en validerare genererar den på nytt (XOR av 2^nivå basnonces)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Resultatet är kvaliteten (lägre är bättre)

**Skalning:**
- Nivå X0: POC2-baslinje (teoretisk)
- Nivå X1: XOR-transponeringsbaslinje
- Nivå Xn: 2^(n-1) × X1-arbete inbäddat
- Högre skalning = mer plotgenereringsarbete

### Basmåljustering

**Justering varje block:**
1. Beräkna glidande medelvärde av senaste basmål
2. Beräkna faktisk tidsrymd vs måltidsrymd för rullande fönster
3. Justera basmål proportionellt
4. Begränsa för att förhindra extrema svängningar

**Formel:**
```
avg_base_target = moving_average(senaste basmål)

// Hybridkorrigering: väggklockstid justerad med böjda deadlines
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target för varje block i fönstret (dess råa, oböjda deadline)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% av prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // aldrig lättare än genesis
new_base_target = max(new_base_target, 1)
```

Blocket efter genesis använder genesis-basmålet oförändrat.

---

*Denna dokumentation återspeglar PoCX-konsensusimplementationen per v31.3.1-pocx (december 2026).*

---

[← Föregående: Plotformat](2-plot-format.md) | [📘 Innehållsförteckning](index.md) | [Nästa: Forgningstilldelningar →](4-forging-assignments.md)
