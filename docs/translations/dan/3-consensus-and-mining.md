[← Forrige: Plotformat](2-plot-format.md) | [📘 Indholdsfortegnelse](index.md) | [Næste: Forging Assignments →](4-forging-assignments.md)

---

# Kapitel 3: Bitcoin-PoCX konsensus og miningproces

Komplet teknisk specifikation af PoCX (Proof of Capacity neXt generation) konsensusmekanismen og miningprocessen integreret i Bitcoin Core.

---

## Indholdsfortegnelse

1. [Oversigt](#oversigt)
2. [Konsensusarkitektur](#konsensusarkitektur)
3. [Miningproces](#miningproces)
4. [Blokvalidering](#blokvalidering)
5. [Assignment-system](#assignment-system)
6. [Netværkspropagering](#netværkspropagering)
7. [Tekniske detaljer](#tekniske-detaljer)
8. [Appendiks: Algoritmespecifikationer](#appendiks-algoritmespecifikationer)

---

## Oversigt

Bitcoin-PoCX implementerer en ren Proof of Capacity-konsensusmekanisme som en komplet erstatning for Bitcoins Proof of Work. Dette er en ny kæde uden bagudkompatibilitetskrav.

**Nøgleegenskaber:**
- **Energieffektiv:** Mining bruger forgenererede plotfiler i stedet for beregningsmæssig hashing
- **Time-bendede deadlines:** Fordelingstransformation (eksponentiel→Weibull, shape k=3) reducerer bloktidsvariansen og bevarer gennemsnittet på 120 sekunder
- **Assignment-understøttelse:** Plotejere kan delegere forging-rettigheder til andre adresser
- **Nativ C++-integration:** Kryptografiske algoritmer implementeret i C++ til konsensusvalidering

**Mining-flow:**
```
Ekstern miner → get_mining_info → Beregn nonce → submit_nonce →
Forger-kø → Deadline-ventetid → Blokforging → Netværkspropagering →
Blokvalidering → Kædeudvidelse
```

---

## Konsensusarkitektur

### Blokstruktur

PoCX-blokke udvider Bitcoins blokstruktur med yderligere konsensusfelter:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plot seed (32 bytes)
    std::array<uint8_t, 20> account_id;       // Plotadresse (20-byte hash160)
    uint32_t compression;                     // Skaleringsniveau; skal ligge inden for [min, mål] for blokhøjden (1-2 i dag, højst 7)
    uint64_t nonce;                           // Mining nonce (64-bit)
    uint64_t quality;                         // Påstået kvalitet (PoC-hashoutput)
};

class CBlockHeader {
    // Standard Bitcoin-felter
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX-konsensusfelter (erstatter nBits og nNonce)
    int nHeight;                              // Blokhøjde (kontekstfri validering)
    uint256 generationSignature;              // Generationssignatur (mining-entropi)
    uint64_t nBaseTarget;                     // Sværhedsparameter (omvendt sværhedsgrad)
    PoCXProof pocxProof;                      // Miningbevis

    // Bloksignaturfelter
    std::array<uint8_t, 33> vchPubKey;        // Komprimeret offentlig nøgle (33 bytes)
    std::array<uint8_t, 65> vchSignature;     // Kompakt signatur (65 bytes)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transaktioner
};
```

**Bemærkning:** Signaturen (`vchSignature`) er ekskluderet fra blokhash-beregning for at forebygge formbarhed.

**Implementering:** `src/primitives/block.h`

### Generationssignatur

Generationssignaturen skaber mining-entropi og forebygger forberegningsangreb.

**Beregning:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesis-blok:** Bruger en hardkodet initial generationssignatur

**Implementering:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (kaldes fra `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base target (sværhedsgrad)

Base target er det omvendte af sværhedsgraden - højere værdier betyder lettere mining.

**Justeringsalgoritme:**
- Målbloktid: 120 sekunder (alle netværk)
- Justeringsinterval: Hver blok
- Bruger glidende gennemsnit af nylige base targets
- Begrænset for at forebygge ekstreme sværhedsudsving

**Implementering:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (beregnes i `src/node/blockstorage.cpp`, når en blokindekspost oprettes, og caches som `CBlockIndex::nNextBaseTarget`); vinduesstørrelse i `src/consensus/params.h`

### Skaleringsniveauer

PoCX understøtter skalerbar proof-of-work i plotfiler gennem skaleringsniveauer (Xn).

I kode, RPC-felter og fejlnavne hedder skaleringsniveauet *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). De to ord betyder det samme.

**Dynamiske grænser:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimum accepteret niveau
    uint32_t nPoCXTargetCompression;  // Anbefalet niveau
};
```

**Tidsplan for skaleringsforøgelse:**
- Ved halvering 1, 3, 7, 15 og 31 (omkring år 4, 12, 28, 60 og 124) stiger både minimums- og målniveauet med 1
- Opretholder sikkerhedsmargin mellem plotoprettelses- og opslagsomkostninger
- Maksimalt skaleringsniveau: 7 (target = min + 1, hvor min højst bliver 6)

**Implementering:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Miningproces

### 1. Hentning af mininginformation

**RPC-kommando:** `get_mining_info`

**Proces:**
1. Kald `GetNewBlockContext(chainman)` for at hente nuværende blockchain-tilstand
2. Beregn dynamiske kompressionsgrænser for nuværende højde
3. Returner miningparametre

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

Kun de PoCX-specifikke felter er vist. Svaret indeholder også standardfelterne fra `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` og eventuelt `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementering:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Bemærkninger:**
- `cs_main` holdes under hele kaldet
- `target_quality` er altid uint64-maksimum (ubrugt)
- `block_hash` er tip-hashen; den skal sendes tilbage i `submit_nonce` og er forældelsesindikatoren

### 2. Ekstern mining

**Ansvar for ekstern miner:**
1. Læs plotfiler fra disk
2. Beregn scoop baseret på generationssignatur og højde
3. Find nonce med bedste deadline
4. Indsend til node via `submit_nonce`

**Plotfilformat:**
- Baseret på POC2-format (Burstcoin)
- Forbedret med sikkerhedsrettelser og skalerbarhedsforbedringer

**Minerimplementering:** Ekstern (f.eks. baseret på Scavenger)

### 3. Nonce-indsendelse og validering

**RPC-kommando:** `submit_nonce`

**Parametre:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (valgfri)
```

- `raw_quality` er vejledende: noden genberegner kvaliteten og bruger ikke den indsendte værdi
- `coinbase_outputs` er en valgfri pool-udbetalingsfordeling, et array af `{address, amount_sat}`

**Resultat:** `{ "raw_quality": ..., "poc_time": ... }` (beregnet kvalitet og time-bendet forgetid i sekunder)

**Valideringsflow (optimeret rækkefølge):**

#### Trin 1: Hurtig formatvalidering
```cpp
// Konto-ID: 40 hex-tegn = 20 bytes
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex-tegn = 32 bytes
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Trin 2: Kontekstanskaffelse
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Returnerer: height, generation_signature, base_target, block_hash
```

**Låsning:** `cs_main` tages kortvarigt under kontekstanskaffelse og wallet-verifikation

#### Trin 3: Kontekstvalidering
```cpp
// Højdekontrol
if (height != context.height) reject;

// Blokhash-kontrol
if (block_hash != context.block_hash) reject;

// Generationssignaturkontrol
if (submitted_gen_sig != context.generation_signature) reject;

// Base target-kontrol
if (base_target != context.base_target) reject;
```

#### Trin 4: Wallet-verifikation
```cpp
// Bestem effektiv underskriver (under hensyntagen til assignments)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Kontroller hver indlæst wallet for den effektive underskrivers private nøgle
// haveAccountKey() returnerer Available, Locked eller Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Assignment-understøttelse:** Plotejer kan tildele forging-rettigheder til en anden adresse. Wallet skal have nøgle til den effektive underskriver, ikke nødvendigvis plotejeren. En enkelt wallet med en tilgængelig nøgle er tilstrækkelig; en låst wallet rapporteres særskilt, så operatøren kan låse den op.

#### Trin 5: Kompressionsvalidering
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Trin 6: Bevisvalidering
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 bytes
    block_height,
    nonce,
    seed,                // 32 bytes
    compression,
    &result             // Output: quality
);
```

**Algoritme:**
1. Afkod generationssignatur fra hex
2. Beregn kvalitet på det angivne kompressionsniveau
3. Beregn rå deadline = quality / base_target (ingen tærskelkontrol)
4. Returner rå kvalitetsværdi

**Implementering:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Trin 7: Time Bending-beregning
```cpp
// Rå sværhedsjusteret deadline (sekunder)
uint64_t raw_deadline = quality / base_target;

// Time-bendet deadline (sekunder), returneres til mineren som poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Time Bending-formel:**
```
Y = scale * (X^(1/3))
hvor:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Formål:** Transformerer eksponentiel til Weibull-fordeling (shape k=3). Meget gode løsninger forger senere (netværket har tid til at scanne sine diske), og dårlige løsninger forger tidligere. Det forkorter lange blokke og bevarer gennemsnittet på 120 sekunder.

**Implementering:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Trin 8: Indsendelse til forger
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // eneste forældelsesindikator
    coinbase_outputs  // valgfri pool-udbetalingsfordeling (tom = enkelt output)
);
```

**Kø-baseret design:**
- Indsendelse tilføjes til kø (afvises, hvis køen er fuld – `MAX_QUEUE_SIZE` = 1000, fejl `"Submission queue is full, please try again later"`)
- RPC returnerer med det samme
- Arbejdstråd behandler asynkront

**Implementering:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Forger-købehandling

**Arkitektur:**
- Enkelt persistent arbejdstråd
- FIFO-indsendelseskø
- Forging-tilstand beskyttet af `m_forging_mutex` (skrives af arbejdstråden, læses af defensive-forge-callbacket fra valideringen)
- `cs_main` tages kun kortvarigt og holdes aldrig, mens der ventes

**Hovedsløjfe for arbejdstråd:**
```cpp
while (!shutdown) {
    // 1. Anmodning om defensiv forging (højeste prioritet)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Kontroller for køede indsendelser
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Vent på deadline eller ny indsendelse
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // vågner mindst hvert 30. sekund
    }
}
```

**Defensiv forging:** Når en konkurrerende blok for samme tip ankommer, kalder valideringen `TryDefensiveForge()` gennem et registreret callback. Hvis den lokale løsning har bedre (lavere) kvalitet, forger arbejdstråden med det samme i stedet for at vente på sin deadline, og den indkommende blok afvises med `"pocx-defensive-forge"`. Se [Kapitel 5: Tidssynkronisering og sikkerhed](5-timing-security.md#defensiv-forging-mekanisme).

**ProcessSubmission-logik:**
```
1. Hent frisk kontekst: GetNewBlockContext(*chainman)

2. Forældelseskontrol (tavs kassering):
   - block_hash-mismatch → kasser (dækker højde, gen_sig og reorgs)

3. Beregn time-bendet deadline:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Kvalitetssammenligning (lavere = bedre):
   - Hvis kvalitet >= current_best for samme tip → kasser

5. Opdater forging-tilstand:
   - Annuller eksisterende forging (hvis bedre fundet)
   - Gem: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Beregn: forge_time = tip_block_time + deadline
   - Gem tip-hash til reorg-detektion
```

**Implementering:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Deadline-ventetid og blokforging

**WaitForDeadlineOrNewSubmission:**

**Ventebetingelser:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Når deadline nås - validering af frisk kontekst:**
```
1. Hent nuværende kontekst: GetNewBlockContext(*chainman)

2. Tip-hash-validering (dækker højde, gen_sig og reorgs):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Base target-kanttilfælde:
   if (forging_base_target != current_base_target) {
       // Genberegn deadline med ny base target
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Vent igen
   }

4. Alt gyldigt → ForgeBlock()
```

**ForgeBlock-proces:**

```
1. Bestem effektiv underskriver (assignment-understøttelse):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Opret coinbase-script:
   coinbase_script = P2WPKH(effective_signer);  // Betaler effektiv underskriver

3. Opret blokskabelon:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Valgfri pool-udbetalingsfordeling:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // resten til effektiv underskriver

5. Tilføj PoCX-bevis:
   block.pocxProof.account_id = plot_address;    // Original plotadresse
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Genberegn merkle-rod:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Kun defensiv forging: flyt nTime frem til den oprindelige deadline (før signering)

8. Signer blok (wallet->signPoCXBlock):
   // Brug den effektive underskrivers nøgle (kan være forskellig fra plotejer)
   block.vchPubKey = effective_signer_pubkey;    // sættes først, blokhashen dækker den
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Indsend til kæde:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Resultathåndtering:
   if (accepted) {
       log_success();
       reset_forging_state();  // Klar til næste blok
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementering:**
- Orkestrering: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Trin 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Signering: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Vigtige designbeslutninger:**
- Coinbase betaler som standard den effektive underskriver (et output, respekterer assignments); en valgfri `coinbase_outputs`-fordeling betaler de angivne outputs og sender resten til den effektive underskriver. Coinbase-destinationen håndhæves ikke af konsensus
- Bevis indeholder original plotadresse (til validering)
- Signatur fra den effektive underskrivers nøgle (ejerskabsbevis)
- Skabelonoprettelse inkluderer mempool-transaktioner automatisk

---

## Blokvalidering

### Valideringsflow for indgående blokke

Når en blok modtages fra netværket eller indsendes lokalt, gennemgår den validering i flere faser:

### Fase 1: Header-validering (CheckBlockHeader)

**Kontekstfri validering:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX-validering (når ENABLE_POCX er defineret, fCheckPOW er sat og højde > 0):**

1. **Signaturvalidering**: Verificer bloksignatur via `VerifyPoCXBlockCompactSignature()` (fejl: `"bad-pocx-sig"`)
2. **Kontrol af kompressionsinterval**: Verificer at `compression` er inden for grænserne fra `GetPoCXCompressionBounds()` (fejl: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Fuld PoC-bevisvalidering via `ValidateProofOfCapacity()` (fejl: `"bad-pocx-proof"`)
4. **Kvalitetsmatch**: Indsendt kvalitet skal matche beregnet kvalitet (fejl: `"bad-pocx-quality-mismatch"`)

Trin 3 og 4 springes over, når `skip_pocx_proof` er sat, dvs. når headerens bevis allerede er valideret (batchvalidering under header-synkronisering, `src/pocx/consensus/batch_validation.cpp`). På regtest accepteres et deterministisk syntetisk bevis i deres sted (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementering:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Fase 2: Blokvalidering (CheckBlock)

**Validerer:**
- Merkle-rod-korrekthed
- Transaktionsgyldighed
- Coinbase-krav
- Blokstørrelsesgrænser
- Standard Bitcoin-konsensusregler

**Implementering:** `src/validation.cpp:CheckBlock()`

### Fase 3: Kontekstuel header-validering (ContextualCheckBlockHeader)

**PoCX-specifik validering:**

```cpp
#ifdef ENABLE_POCX
    // Trin 1: Valider blokhøjde
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Trin 2: Valider generationssignatur
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Trin 3: Valider base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Trin 4: Tidsstempel ikke for langt ude i fremtiden (MAX_FUTURE_BLOCK_TIME = 15 sekunder)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Trin 5: Tidsstempel går ikke baglæns
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Trin 6: Verificer deadline-timing (time-bendet deadline <= forløbet tid)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Trin 7: Defensiv forging (ikke en gyldighedsregel, peer straffes ikke)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Valideringstrin:**
1. **Højde:** Skal være forrige højde + 1
2. **Generationssignatur:** Skal matche den beregnede værdi fra forrige blok
3. **Base target:** Skal matche den forberegnede værdi fra forrige blok
4. **Fremtidsgrænse:** Tidsstempel højst 15 sekunder foran det lokale ur
5. **Monoton tid:** Tidsstempel ikke tidligere end den forrige bloks
6. **Deadline-timing:** time-bendet deadline skal være ≤ forløbet tid
7. **Defensiv forging:** Blokken afvises, hvis den lokale forger har en bedre løsning for samme tip (se [Kapitel 5](5-timing-security.md#defensiv-forging-mekanisme))

**Implementering:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Fase 4: Blokforbindelse (ConnectBlock)

**Fuld kontekstuel validering:**

```cpp
#ifdef ENABLE_POCX
    // Udvidet signaturvalidering med assignment-understøttelse
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Udvidet signaturvalidering:**
1. Udfør grundlæggende signaturvalidering
2. Udtræk konto-ID fra gendannet pubkey
3. Hent effektiv underskriver for plotadresse: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Bekræft at pubkey-konto matcher effektiv underskriver

**Assignment-logik:**
```cpp
// Ren funktion: kalderen slår assignmenten op via
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) og sender det med
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Returner tildelt underskriver
    }

    return plotAddress;  // Ingen assignment - plotejer signerer
}
```

**Implementering:**
- Forbindelse: `src/validation.cpp:ConnectBlock()`
- Udvidet validering: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Assignment-logik: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Fase 5: Kæde-aktivering

**ProcessNewBlock-flow:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Valider og gem på disk
    2. ActivateBestChain → Opdater kæde-tip, hvis dette er bedste kæde
    3. Notificer netværk om ny blok
```

**Implementering:** `src/validation.cpp:ProcessNewBlock()`

### Valideringsoversigt

**Komplet valideringssti:**
```
Modtag blok
    ↓
CheckBlockHeader (signatur, kompression, PoC-bevis, kvalitetsmatch)
    ↓
CheckBlock (transaktioner, merkle)
    ↓
ContextualCheckBlockHeader (højde, gen sig, base target, deadline)
    ↓
ConnectBlock (udvidet signatur med assignments, tilstandsovergange)
    ↓
ActivateBestChain (reorg-håndtering, kædeudvidelse)
    ↓
Netværkspropagering
```

---

## Assignment-system

### Oversigt

Assignments tillader plotejere at delegere forging-rettigheder til andre adresser, mens de bevarer plotejerskabet.

**Anvendelsestilfælde:**
- Pool-mining (plots tildeles pooladresse)
- Cold storage (miningnøgle adskilt fra plotejerskab)
- Multi-party mining (delt infrastruktur)

### Assignment-arkitektur

**Rent OP_RETURN-design:**
- Assignments gemt i OP_RETURN-outputs (ingen UTXO)
- Ingen forbrugskrav (ingen dust, ingen gebyrer for opbevaring)
- Sporet i CCoinsViewCache udvidet tilstand
- Aktiveret efter forsinkelsesperiode (standard: 30 blokke; 4 på regtest)

**Assignment-tilstande:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Ingen assignment eksisterer
    ASSIGNING = 1,   // Assignment afventer aktivering (forsinkelsesperiode)
    ASSIGNED = 2,    // Assignment aktiv, forging tilladt
    REVOKING = 3,    // Tilbagekaldelse afventer (forsinkelsesperiode, stadig aktiv)
    REVOKED = 4      // Tilbagekaldelse færdig, assignment ikke længere aktiv
};
```

### Oprettelse af assignments

**Transaktionsformat:**
```cpp
Transaction {
    inputs: [...]  // mindst et P2WPKH-input fra plotadressen (beviser ejerskab)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // et enkelt 44-byte push (ASSIGNMENT_MARKER)
    ]
}
```

**Valideringsregler:**
1. Input skal være signeret af plotejer (beviser ejerskab): et P2WPKH-input fra plotadressen signeret med ren SIGHASH_ALL
2. OP_RETURN indeholder gyldige assignment-data
3. Plot skal være UNASSIGNED eller REVOKED
4. Ingen duplikerede afventende assignments i mempool og højst én assignment pr. plot i en blok
5. Minimum transaktionsgebyr betalt

**Aktivering:**
- Assignment bliver ASSIGNING ved bekræftelseshøjde
- Bliver ASSIGNED efter forsinkelsesperiode (4 blokke regtest, 30 blokke mainnet)
- Forsinkelse forebygger hurtige omtildelinger under blokvæddeløb

**Implementering:** `src/pocx/assignments/opcodes.h`, validering i ConnectBlock

### Tilbagekaldelse af assignments

**Transaktionsformat:**
```cpp
Transaction {
    inputs: [...]  // mindst et P2WPKH-input fra plotadressen (beviser ejerskab)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // et enkelt 24-byte push (REVOCATION_MARKER)
    ]
}
```

**Valideringsregler:**
1. Samme ejerskabsbevis som for assignments
2. Plot skal være ASSIGNED (fejl: `"cannot-revoke-inactive"`); en assignment, der stadig er i sin aktiveringsforsinkelse, kan ikke tilbagekaldes
3. Højst én tilbagekaldelse pr. plot i en blok, og ikke i samme blok som en assignment for det pågældende plot

**Effekt:**
- Tilstanden overgår til REVOKING
- Efter `nForgingRevocationDelay` blokke (720 mainnet, 8 regtest) overgår den til REVOKED
- Plotejer kan forge igen, når tilbagekaldelsen er trådt i kraft
- Kan oprette ny assignment bagefter

### Assignment-validering under mining

**Bestemmelse af effektiv underskriver:**
```cpp
// I submit_nonce-validering
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// I blokforging
coinbase_script = P2WPKH(effective_signer);  // Belønning går som standard hertil

// I bloksignatur
signature = effective_signer_key.SignCompact(hash);  // Skal signere med effektiv underskriver
```

**Blokvalidering:**
```cpp
// I VerifyPoCXBlockCompactSignature (udvidet)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Nøgleegenskaber:**
- Bevis indeholder altid original plotadresse
- Signatur skal være fra effektiv underskriver
- Coinbase betaler som standard effektiv underskriver (valgfri `coinbase_outputs`-fordeling, resten til effektiv underskriver; håndhæves ikke af konsensus)
- Validering bruger assignment-tilstand ved blokhøjde

---

## Netværkspropagering

### Blokannoncering

**Standard Bitcoin P2P-protokol:**
1. Forget blok indsendt via `ProcessNewBlock()`
2. Blok valideret og tilføjet til kæde
3. Netværksnotifikation: `m_options.signals->BlockConnected()`
4. P2P-lag udsender blok til peers

**Implementering:** Standard Bitcoin Core net_processing

### Blokrelay

**Kompakte blokke (BIP 152):**
- Brugt til effektiv blokpropagering
- Kun transaktions-ID'er sendt indledningsvis
- Peers anmoder om manglende transaktioner

**Fuld blokrelay:**
- Fallback når kompakte blokke fejler
- Komplette blokdata transmitteres

### Kædereorganiseringer

**Reorg-håndtering:**
```cpp
// I forger-arbejdstråd
if (current_tip_hash != stored_tip_hash) {
    // Kædereorganisering detekteret
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Blockchain-niveau:**
- Standard Bitcoin Core reorg-håndtering
- Bedste kæde bestemt af chainwork
- Afkoblede blokke returneres til mempool

---

## Tekniske detaljer

### Deadlock-forebyggelse

**ABBA-deadlock-mønster (forebygget):**
```
Tråd A: cs_main → cs_wallet
Tråd B: cs_wallet → cs_main
```

**Løsning:**
1. **submit_nonce:** `cs_main` tages kortvarigt to gange og holdes aldrig under bevisvalidering
   - `GetNewBlockContext()` håndterer låsning internt
   - Anden korte anskaffelse til assignment-opslaget
   - Al validering før forger-indsendelse

2. **Forger:** Kø-baseret arkitektur
   - Enkelt arbejdstråd (joines ved nedlukning)
   - Frisk kontekst ved hver adgang
   - `cs_main` tages kun til korte tip-opslag, aldrig mens `cs_wallet` holdes

3. **Wallet-kontroller:** Udført før dyre operationer
   - Tidlig afvisning, hvis ingen nøgle tilgængelig
   - Adskilt fra blockchain-tilstandsadgang

### Ydelsesoptimeringer

**Hurtig-fejl-validering:**
```
1. Formatkontroller (øjeblikkelig)
2. Kontekstvalidering (letvægts)
3. Wallet-verifikation (lokal)
4. Bevisvalidering (dyr SIMD)
```

**Enkelt konteksthentning:**
- Et `GetNewBlockContext()`-kald pr. indsendelse
- Cache resultater til flere kontroller
- En yderligere kort cs_main-anskaffelse (assignment-opslag i RPC'en, tip-tid i forgeren)

**Kø-effektivitet:**
- Letvægts indsendelsesstruktur
- Ingen base_target/deadline i kø (genberegnes frisk)
- Minimalt hukommelsesaftryk

### Forældelseshåndtering

**"Dum" forger-design:**
- Ingen abonnementer på validation-interface-hændelser (den eneste hook er defensive-forge-callbacket, der kaldes fra header-valideringen)
- Doven validering når nødvendigt
- Tavs kassering af forældede indsendelser

**Fordele:**
- Simpel arkitektur
- Ingen kompleks synkronisering
- Robust mod kanttilfælde

**Kanttilfælde håndteret:**
- Tip-hash-ændringer (ny blok, ny højde, ny generationssignatur) → kasser
- Base target-ændringer → genberegn deadline
- Reorgs → nulstil forging-tilstand

### Kryptografiske detaljer

**Generationssignatur:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Bloksignaturhash:**
```cpp
// Bruger HashWriter (dobbelt SHA256) med Bitcoin-serialisering (længdepræfiksede strenge)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // dobbelt SHA256
```

**Kompakt signaturformat:**
- 65 bytes: [recovery_id][r][s]
- Tillader gendannelse af offentlig nøgle
- Brugt til pladseffektivitet

**Konto-ID:**
- 20-byte HASH160 af komprimeret offentlig nøgle
- Samme 20-byte nøglehash som et P2WPKH-witness-program; PoCX accepterer kun P2WPKH-adresser (bech32)

### Kendte begrænsninger

1. Ingen ydelsesmetrikker (indsendelsesrater, deadline-fordelinger)
2. Ingen detaljeret fejlkategorisering for minere
3. Begrænset forger-statusforespørgsel (nuværende deadline, kødybde)

---

## Kodereferencer

**Kerneimplementeringer:**
- RPC-grænseflade: `src/pocx/rpc/mining.cpp`
- Forger-kø: `src/pocx/mining/scheduler.cpp`
- Bevisvalidering: `src/pocx/consensus/proof.cpp`
- Signaturvalidering: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Blokvalidering: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Assignment-logik: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Kontekststyring: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Datastrukturer:**
- Blokformat: `src/primitives/block.h`
- Konsensusparametre: `src/consensus/params.h`
- Assignment-sporing: `src/coins.h` (CCoinsViewCache-udvidelser)

---

## Appendiks: Algoritmespecifikationer

### Time Bending-formel

**Matematisk definition:**
```
raw_deadline = quality / base_target  (rå)

time_bended_deadline = scale * (raw_deadline)^(1/3)

hvor:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementering:**
- Fikspunkt-aritmetik (Q42-format)
- Kun heltalskubikrodsberegning
- Optimeret til 256-bit aritmetik

### Kvalitetsberegning

**Proces:**
1. Udled scoop-indekset (0–4095) fra generationssignaturen og højden
2. Fremskaf denne scoop af noncen på det angivne skaleringsniveau: en miner læser den fra plottet, en validator regenererer den (XOR af 2^niveau base-nonces)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Resultatet er kvaliteten (lavere er bedre)

**Skalering:**
- Niveau X0: POC2-baseline (teoretisk)
- Niveau X1: XOR-transpose-baseline
- Niveau Xn: 2^(n-1) × X1-arbejde indlejret
- Højere skalering = mere plotgenereringsarbejde

### Base target-justering

**Justering ved hver blok:**
1. Beregn glidende gennemsnit af nylige base targets
2. Beregn faktisk tidsrum vs. måltidsrum for rullende vindue
3. Juster base target proportionalt
4. Begræns for at forebygge ekstreme udsving

**Formel:**
```
avg_base_target = moving_average(recent base targets)

// Hybridkorrektion: vægurstid justeret med bendede deadlines
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target for hver blok i vinduet (dens rå, ikke-bendede deadline)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // aldrig lettere end genesis
new_base_target = max(new_base_target, 1)
```

Blokken efter genesis bruger genesis-base target uændret.

---

*Denne dokumentation afspejler PoCX-konsensusimplementeringen pr. v31.3.1-pocx (december 2026).*

---

[← Forrige: Plotformat](2-plot-format.md) | [📘 Indholdsfortegnelse](index.md) | [Næste: Forging Assignments →](4-forging-assignments.md)
