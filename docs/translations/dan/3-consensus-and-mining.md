[<- Forrige: Plotformat](2-plot-format.md) | [Indholdsfortegnelse](index.md) | [Naeste: Forging Assignments ->](4-forging-assignments.md)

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
6. [Netvaerkspropagering](#netvaerkspropagering)
7. [Tekniske detaljer](#tekniske-detaljer)

---

## Oversigt

Bitcoin-PoCX implementerer en ren Proof of Capacity-konsensusmekanisme som en komplet erstatning for Bitcoins Proof of Work. Dette er en ny kaede uden bagudkompatibilitetskrav.

**Nogleegenskaber:**
- **Energieffektiv:** Mining bruger forgenererede plotfiler i stedet for beregningsmaessig hashing
- **Time-bendede deadlines:** Fordelingstransformation (eksponentiel->Weibull (shape k=3)) reducerer lange blokke, forbedrer gennemsnitlige bloktider
- **Assignment-understottelse:** Plotejere kan delegere forging-rettigheder til andre adresser
- **Nativ C++-integration:** Kryptografiske algoritmer implementeret i C++ til konsensusvalidering

**Mining-flow:**
```
Ekstern miner -> get_mining_info -> Beregn nonce -> submit_nonce ->
Forger-ko -> Deadline-ventetid -> Blokforging -> Netvaerkspropagering ->
Blokvalidering -> Kaedeudvidelse
```

---

## Konsensusarkitektur

### Blokstruktur

PoCX-blokke udvider Bitcoins blokstruktur med yderligere konsensusfelter:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plotseed (32 bytes)
    std::array<uint8_t, 20> account_id;       // Plotadresse (20-byte hash160)
    uint32_t compression;                     // Skaleringsniveau (1-6)
    uint64_t nonce;                           // Miningnonce (64-bit)
    uint64_t quality;                         // Pastaet kvalitet (PoC-hashoutput)
};

class CBlockHeader {
    // Standard Bitcoin-felter
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX-konsensusfelter (erstatter nBits og nNonce)
    int nHeight;                              // Blokhojde (kontekstfri validering)
    uint256 generationSignature;              // Generationssignatur (miningentropy)
    uint64_t nBaseTarget;                     // Svaerhedsparameter (omvendt svaerhed)
    PoCXProof pocxProof;                      // Miningbevis

    // Bloksignaturfelter
    std::array<uint8_t, 33> vchPubKey;        // Komprimeret offentlig nogle (33 bytes)
    std::array<uint8_t, 65> vchSignature;     // Kompakt signatur (65 bytes)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transaktioner
};
```

**Bemaaerkning:** Signaturen (`vchSignature`) er ekskluderet fra blokhash-beregning for at forebygge formbarhed.

**Implementering:** `src/primitives/block.h`

### Generationssignatur

Generationssignaturen skaber miningentropy og forebygger forberegningsangreb.

**Beregning:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesis-blok:** Bruger en hardkodet initial generationssignatur

**Implementering:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (kaldes fra `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base target (svaerhed)

Base target er det omvendte af svaerhed - hojere vaerdier betyder lettere mining.

**Justeringsalgoritme:**
- Malbloktid: 120 sekunder (alle netvaerk)
- Justeringsinterval: Hver blok
- Bruger glidende gennemsnit af nylige base targets
- Begraenset for at forebygge ekstreme svaerhedsudsving

**Implementering:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (beregnes i `src/node/blockstorage.cpp`, nar en blokindekspost oprettes, og caches som `CBlockIndex::nNextBaseTarget`); vinduesstorrelse i `src/consensus/params.h`

### Skaleringsniveauer

PoCX understotter skalerbar proof-of-work i plotfiler gennem skaleringsniveauer (Xn).

**Dynamiske graenser:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimum accepteret niveau
    uint32_t nPoCXTargetCompression;  // Anbefalet niveau
};
```

**Tidsplan for skaleringsforøgelse:**
- Eksponentielle intervaller: Ar 4, 12, 28, 60, 124 (halveringer 1, 3, 7, 15, 31)
- Minimum skaleringsniveau stiger med 1
- Malkaleringsniveau stiger med 1
- Opretholder sikkerhedsmargin mellem plotoprettelses- og opslagsomkostninger
- Maksimalt skaleringsniveau: 255

**Implementering:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Miningproces

### 1. Hentning af mininginformation

**RPC-kommando:** `get_mining_info`

**Proces:**
1. Kald `GetNewBlockContext(chainman)` for at hente nuvaerende blockchain-tilstand
2. Beregn dynamiske kompressionsgraenser for nuvaerende hojde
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

Kun de PoCX-specifikke felter er vist. Svaret indeholder ogsa standardfelterne fra `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` og eventuelt `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementering:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Bemaaerkninger:**
- `cs_main` holdes under hele kaldet
- `target_quality` er altid uint64-maksimum (ubrugt)
- `block_hash` er tip-hashen; den skal sendes tilbage i `submit_nonce` og er foraeldelsesindikatoren

### 2. Ekstern mining

**Ansvar for ekstern miner:**
1. Laes plotfiler fra disk
2. Beregn scoop baseret pa generationssignatur og hojde
3. Find nonce med bedste deadline
4. Indsend til node via `submit_nonce`

**Plotfilformat:**
- Baseret pa POC2-format (Burstcoin)
- Forbedret med sikkerhedsrettelser og skalerbarhedsforbedringer

**Minerimplementering:** Ekstern (f.eks. baseret pa Scavenger)

### 3. Nonce-indsendelse og validering

**RPC-kommando:** `submit_nonce`

**Parametre:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (valgfri)
```

- `raw_quality` er vejledende: noden genberegner kvaliteten og bruger ikke den indsendte vaerdi
- `coinbase_outputs` er en valgfri pool-udbetalingsfordeling, et array af `{address, amount_sat}`

**Resultat:** `{ "raw_quality": ..., "poc_time": ... }` (beregnet kvalitet og Time-bendet forgetid i sekunder)

**Valideringsflow (optimeret raekkefolge):**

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

**Lasning:** `cs_main` handteret internt, ingen lase holdt i RPC-trad

#### Trin 3: Kontekstvalidering
```cpp
// Hojdekontrol
if (height != context.height) reject;

// Blokhash-kontrol
if (block_hash != context.block_hash) reject;

// Generationssignaturkontrol
if (submitted_gen_sig != context.generation_signature) reject;
```

#### Trin 4: Wallet-verifikation
```cpp
// Bestem effektiv underskriver (under hensyntagen til assignments)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Kontroller hver indlaest wallet for den effektive underskrivers private nogle
// haveAccountKey() returnerer Available, Locked eller Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Assignment-understottelse:** Plotejer kan tildele forging-rettigheder til en anden adresse. Wallet skal have nogle til den effektive underskriver, ikke nodvendigvis plotejeren. En enkelt wallet med en tilgaengelig nogle er tilstraekkeligt; en last wallet rapporteres saerskilt, sa operatoren kan lase den op.

#### Step 5: Compression Validation
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Step 6: Proof Validation
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    account_id_hex,
    base_target,
    block_height,
    nonce,
    seed,                // 32 bytes
    compression,
    &result             // Output: quality
);
```

**Algorithm:**
1. Decode generation signature from hex
2. Calculate quality at specified compression level
3. Beregn ra deadline = quality / base_target (ingen taerskelkontrol)
4. Return raw quality value

**Implementation:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Step 7: Time Bending Bending-beregning
```cpp
// Ra svaerhedsjusteret deadline (sekunder)
uint64_t deadline_seconds = quality / base_target;

// Time-bendet forgetid (sekunder)
uint64_t forge_time = CalculateTimeBendedDeadline(
    quality, base_target, block_time
);
```

**Time Bending-formel:**
```
Y = scale * (X^(1/3))
hvor:
  X = quality / base_target
  scale = block_time / (cbrt(block_time) * Gamma(4/3))
  Gamma(4/3) ca. 0,892979511
```

**Formal:** Transformerer eksponentiel til Weibull-fordeling (shape k=3). Meget gode losninger forger senere (netvaerket har tid til at scanne diske), darlige losninger forbedres. Reducerer lange blokke, opretholder 120s gennemsnit.

**Implementering:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Step 8: Forger Submission-indsendelse
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // sole staleness indicator
    coinbase_outputs  // valgfri pool-udbetalingsfordeling (tom = enkelt output)
);
```

**Ko-baseret design:**
- Indsendelse tilfojes til ko (afvises, hvis koen er fuld - `MAX_QUEUE_SIZE` = 1000, fejl `"Submission queue is full, please try again later"`)
- RPC returnerer med det samme
- Arbejdstrad behandler asynkront

**Implementering:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Forger-kobehandling

**Arkitektur:**
- Enkelt persistent arbejdstrad
- FIFO-indsendelsesenko
- Forging-tilstand beskyttet af `m_forging_mutex` (skrives af arbejdstraden, laeses af defensive-forge-callbacket fra valideringen)
- `cs_main` tages kun kortvarigt og holdes aldrig, mens der ventes

**Hovedsloefe for arbejdstrad:**
```cpp
while (!shutdown) {
    // 1. Anmodning om defensiv forging (hojeste prioritet)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Kontroller for koede indsendelser
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Vent pa deadline eller ny indsendelse
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // vagner mindst hvert 30. sekund
    }
}
```

**Defensiv forging:** Nar en konkurrerende blok for samme tip ankommer, kalder valideringen `TryDefensiveForge()` gennem et registreret callback. Hvis den lokale losning har bedre (lavere) kvalitet, forger arbejdstraden med det samme i stedet for at vente pa sin deadline, og den indkommende blok afvises med `"pocx-defensive-forge"`. Se [Kapitel 5: Tidssynkronisering og sikkerhed](5-timing-security.md#defensiv-forging-mekanisme).

**ProcessSubmission-logik:**
```cpp
1. Hent frisk kontekst: GetNewBlockContext(*chainman)

2. Foraeldelseskontroller (tavs kassering):
   - Hojdemismatch -> kasser
   - Generationssignaturmismatch -> kasser
   - Tip-blokhash aendret (reorg) -> nulstil forging-tilstand

3. Beregn Time-bendet deadline:
   deadline = CalculateTimeBendedDeadline(quality, base_target, block_time)

4. Kvalitetssammenligning (lavere = bedre):
   - Hvis kvalitet >= current_best for samme tip -> kasser

5. Opdater forging-tilstand:
   - Annuller eksisterende forging (hvis bedre fundet)
   - Gem: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Beregn: forge_time = block_time + deadline_seconds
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

**Nar deadline nas - validering af frisk kontekst:**
```cpp
1. Hent nuvaerende kontekst: GetNewBlockContext(*chainman)

2. Tip-hash-validering (daekker hojde, gen_sig og reorgs):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Base target-kanttilfeelde:
   if (forging_base_target != current_base_target) {
       // Genberegn deadline med ny base target
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, block_time);
       update_forge_time(new_deadline);
       return; // Vent igen
   }

4. Alt gyldigt -> ForgeBlock()
```

**ForgeBlock-proces:**

```cpp
1. Bestem effektiv underskriver (assignment-understottelse):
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

5. Tiloj PoCX-bevis:
   block.pocxProof.account_id = plot_address;    // Original plotadresse
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Genberegn merkle-rod:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Kun defensiv forging: flyt nTime frem til den oprindelige deadline (for signering)

8. Signer blok (wallet->signPoCXBlock):
   // Brug effektiv underskriverens nogle (kan vaere forskellig fra plotejer)
   block.vchPubKey = effective_signer_pubkey;    // saettes forst, blokhashen daekker den
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Indsend til kaede:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Resultathandtering:
   if (accepted) {
       log_success();
       reset_forging_state();  // Klar til naeste blok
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
- Coinbase betaler som standard den effektive underskriver (et output, respekterer assignments); en valgfri `coinbase_outputs`-fordeling betaler de angivne outputs og sender resten til den effektive underskriver. Coinbase-destinationen handhaeves ikke af konsensus
- Bevis indeholder original plotadresse (til validering)
- Signatur fra effektiv underskriverens nogle (ejerskabsbevis)
- Skabelonoprettelse inkluderer mempool-transaktioner automatisk

---

## Blokvalidering

### Valideringsflow for indgaende blokke

Nar en blok modtages fra netvaerket eller indsendes lokalt, gennemgar den validering i flere faser:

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

**PoCX-validering (nar ENABLE_POCX er defineret, fCheckPOW er sat og hojde > 0):**

1. **Signature Validation**: Verify block signature via `VerifyPoCXBlockCompactSignature()` (error: `"bad-pocx-sig"`)
2. **Compression Range Check**: Verify `compression` within bounds from `GetPoCXCompressionBounds()` (error: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Full PoC proof validation via `ValidateProofOfCapacity()` (error: `"bad-pocx-proof"`)
4. **Quality Match**: Submitted quality must match computed quality (error: `"bad-pocx-quality-mismatch"`)

Trin 3 og 4 springes over, nar `skip_pocx_proof` er sat, dvs. nar headerens bevis allerede er valideret (batchvalidering under header-synkronisering, `src/pocx/consensus/batch_validation.cpp`). Pa regtest accepteres et deterministisk syntetisk bevis i deres sted (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementation:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Fase 2: Blokvalidering (CheckBlock)

**Validerer:**
- Merkle-rod-korrekthed
- Transaktionsgyldighed
- Coinbase-krav
- Blokstorrelsesgraenser
- Standard Bitcoin-konsensusregler

**Implementering:** `src/consensus/validation.cpp:CheckBlock()`

### Fase 3: Kontekstuel header-validering (ContextualCheckBlockHeader)

**PoCX-specifik validering:**

```cpp
#ifdef ENABLE_POCX
    // Step 1: Validate block height
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Step 2: Validate generation signature
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Step 3: Validate base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Trin 4: Tidsstempel ikke for langt ude i fremtiden (MAX_FUTURE_BLOCK_TIME = 15 sekunder)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Trin 5: Tidsstempel gar ikke baglaens
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Trin 6: Verificer deadline-timing (time-bendet deadline <= forlobet tid)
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

**Validation Steps:**
1. **Height:** Must be previous height + 1
2. **Generation Signature:** Must match calculated value from previous block
3. **Base Target:** Must match pre-computed value from previous block
4. **Fremtidsgraense:** Tidsstempel hojst 15 sekunder foran det lokale ur
5. **Monoton tid:** Tidsstempel ikke tidligere end den forrige bloks
6. **Deadline-timing:** Time-bendet deadline skal vaere ≤ forlobet tid
7. **Defensiv forging:** Blokken afvises, hvis den lokale forger har en bedre losning for samme tip (se [Kapitel 5](5-timing-security.md#defensiv-forging-mekanisme))

**Implementering:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Fase 4: Blokforbindelse (ConnectBlock)

**Fuld kontekstuel validering:**

```cpp
#ifdef ENABLE_POCX
    // Udvidet signaturvalidering med assignment-understottelse
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Udvidet signaturvalidering:**
1. Udfr grundlaeggende signaturvalidering
2. Udtræk konto-ID fra gendannet pubkey
3. Hent effektiv underskriver for plotadresse: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Bekraeft at pubkey-konto matcher effektiv underskriver

**Assignment-logik:**
```cpp
// Ren funktion: kalderen slar assignmentet op via
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) og sender det med
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Returner tildelt underskriver
    }

    return plotAddress;  // Ingen assignment - plotejer underskriver
}
```

**Implementering:**
- Forbindelse: `src/validation.cpp:ConnectBlock()`
- Udvidet validering: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Assignment-logik: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Fase 5: Kaede-aktivering

**ProcessNewBlock-flow:**
```cpp
bool ProcessNewBlock(const std::shared_ptr<const CBlock>& block,
                    bool force_processing,
                    bool min_pow_checked,
                    bool* new_block)
{
    1. AcceptBlock -> Valider og gem pa disk
    2. ActivateBestChain -> Opdater kaede-tip, hvis dette er bedste kaede
    3. Notificer netvaerk om ny blok
}
```

**Implementering:** `src/validation.cpp:ProcessNewBlock()`

### Valideringsoversigt

**Komplet valideringssti:**
```
Modtag blok
    |
CheckBlockHeader (signature, compression, PoC proof, quality match)
    |
CheckBlock (transaktioner, merkle)
    |
ContextualCheckBlockHeader (gen sig, base target, PoC-bevis, deadline)
    |
ConnectBlock (udvidet signatur med assignments, tilstandsovergange)
    |
ActivateBestChain (reorg-handtering, kaedeudvidelse)
    |
Netvaerkspropagering
```

---

## Assignment-system

### Oversigt

Assignments tillader plotejere at delegere forging-rettigheder til andre adresser, mens de bevarer plotejerskabet.

**Anvendelsestilfaelde:**
- Pool-mining (plots tildeler til pooladresse)
- Cold storage (miningnogle adskilt fra plotejerskab)
- Multi-party mining (delt infrastruktur)

### Assignment-arkitektur

**OP_RETURN-baseret design:**
- Assignments gemt i OP_RETURN-outputs (ingen UTXO)
- Ingen forbrugskrav (ingen dust, ingen gebyrer for opbevaring)
- Sporet i CCoinsViewCache udvidet tilstand
- Aktiveret efter forsinkelsesperiode (standard: 30 blokke; 4 pa regtest)

**Assignment-tilstande:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Ingen assignment eksisterer
    ASSIGNING = 1,   // Assignment afventer aktivering (forsinkelsesperiode)
    ASSIGNED = 2,    // Assignment aktiv, forging tilladt
    REVOKING = 3,    // Tilbagekaldelse afventer (forsinkelsesperiode, stadig aktiv)
    REVOKED = 4      // Tilbagekaldelse faerdig, assignment ikke laengere aktiv
};
```

### Oprettelse af assignments

**Transaktionsformat:**
```cpp
Transaction {
    inputs: [any]  // Beviser ejerskab af plotadresse
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // et enkelt 44-byte push (ASSIGNMENT_MARKER)
    ]
}
```

**Valideringsregler:**
1. Input skal vaere underskrevet af plotejer (beviser ejerskab): et P2WPKH-input fra plotadressen underskrevet med ren SIGHASH_ALL
2. OP_RETURN indeholder gyldige assignment-data
3. Plot skal vaere UNASSIGNED eller REVOKED
4. Ingen duplikerede afventende assignments i mempool og hojst en assignment pr. plot i en blok
5. Minimum transaktionsgebyr betalt

**Aktivering:**
- Assignment bliver ASSIGNING ved bekraeftelseshojde
- Bliver ASSIGNED efter forsinkelsesperiode (4 blokke regtest, 30 blokke mainnet)
- Forsinkelse forebygger hurtige omtildelinger under blokveddeloeb

**Implementering:** `src/pocx/assignments/opcodes.h`, validering i ConnectBlock

### Tilbagekaldelse af assignments

**Transaktionsformat:**
```cpp
Transaction {
    inputs: [any]  // Beviser ejerskab af plotadresse
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // et enkelt 24-byte push (REVOCATION_MARKER)
    ]
}
```

**Valideringsregler:**
1. Samme ejerskabsbevis som for assignments
2. Plot skal vaere ASSIGNED (fejl: `"cannot-revoke-inactive"`); en assignment, der stadig er i sin aktiveringsforsinkelse, kan ikke tilbagekaldes
3. Hojst en tilbagekaldelse pr. plot i en blok, og ikke i samme blok som en assignment for det pagaeldende plot

**Effekt:**
- Ojeblikkelig tilstandsovergang til REVOKED
- Plotejer kan forge med det samme
- Kan oprette ny assignment bagefter

### Assignment-validering under mining

**Bestemmelse af effektiv underskriver:**
```cpp
// I submit_nonce-validering
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// I blokforging
coinbase_script = P2WPKH(effective_signer);  // Belonning gar som standard hertil

// I bloksignatur
signature = effective_signer_key.SignCompact(hash);  // Skal underskrive med effektiv underskriver
```

**Blokvalidering:**
```cpp
// I VerifyPoCXBlockCompactSignature (udvidet)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Nogleegenskaber:**
- Bevis indeholder altid original plotadresse
- Signatur skal vaere fra effektiv underskriver
- Coinbase betaler som standard effektiv underskriver (valgfri `coinbase_outputs`-fordeling, resten til effektiv underskriver; handhaeves ikke af konsensus)
- Validering bruger assignment-tilstand ved blokhojde

---

## Netvaerkspropagering

### Blokannoncering

**Standard Bitcoin P2P-protokol:**
1. Forged blok indsendt via `ProcessNewBlock()`
2. Blok valideret og tilfojet til kaede
3. Netvaerksnotifikation: `m_options.signals->BlockConnected()`
4. P2P-lag udsender blok til peers

**Implementering:** Standard Bitcoin Core net_processing

### Blokrelay

**Kompakte blokke (BIP 152):**
- Brugt til effektiv blokpropagering
- Kun transaktions-ID'er sendt indledningsvis
- Peers anmoder om manglende transaktioner

**Fuld blokrelay:**
- Fallback nar kompakte blokke fejler
- Komplette blokdata transmitteres

### Kaedereorganiseringer

**Reorg-handtering:**
```cpp
// I forger-arbejdstrad
if (current_tip_hash != stored_tip_hash) {
    // Kaedereorganisering detekteret
    reset_forging_state();
    log("Kaede-tip aendret, nulstiller forging");
}
```

**Blockchain-niveau:**
- Standard Bitcoin Core reorg-handtering
- Bedste kaede bestemt af chainwork
- Afkoblede blokke returneres til mempool

---

## Tekniske detaljer

### Deadlock-forebyggelse

**ABBA-deadlock-monster (forebygget):**
```
Trad A: cs_main -> cs_wallet
Trad B: cs_wallet -> cs_main
```

**Losning:**
1. **submit_nonce:** `cs_main` tages kortvarigt to gange og holdes aldrig under bevisvalidering
   - `GetNewBlockContext()` handterer lasning internt
   - Anden korte anskaffelse til assignment-opslaget
   - Al validering for forger-indsendelse

2. **Forger:** Ko-baseret arkitektur
   - Enkelt arbejdstrad (ingen trad-joins)
   - Frisk kontekst ved hver adgang
   - `cs_main` tages kun til korte tip-opslag, aldrig mens `cs_wallet` holdes

3. **Wallet-kontroller:** Udfort for dyre operationer
   - Tidlig afvisning, hvis ingen nogle tilgaengelig
   - Adskilt fra blockchain-tilstandsadgang

### Ydelsesoptimeringer

**Hurtig-fejl-validering:**
```cpp
1. Formatkontroller (ojeblikkelig)
2. Kontekstvalidering (letvaeegts)
3. Wallet-verifikation (lokal)
4. Bevisvalidering (dyr SIMD)
```

**Enkelt konteksthentning:**
- Et `GetNewBlockContext()`-kald pr. indsendelse
- Cache resultater til flere kontroller
- En yderligere kort cs_main-anskaffelse (assignment-opslag i RPC'en, tip-tid i forgeren)

**Ko-effektivitet:**
- Letvaegts indsendelsesstruktur
- Ingen base_target/deadline i ko (genberegnes frisk)
- Minimalt hukommelsesaftryk

### Foraeldelseshandtering

**"Enkelt" forger-design:**
- Ingen abonnementer pa validation-interface-haendelser (den eneste hook er defensive-forge-callbacket, der kaldes fra header-valideringen)
- Doven validering nar nodvendigt
- Tavs kassering af foraeldede indsendelser

**Fordele:**
- Simpel arkitektur
- Ingen kompleks synkronisering
- Robust mod kanttilfaelde

**Kanttilfaelde handteret:**
- Tip-hash-aendringer (ny blok, ny hojde, ny generationssignatur) -> kasser
- Base target-aendringer -> genberegn deadline
- Reorgs -> nulstil forging-tilstand

### Kryptografiske detaljer

**Generationssignatur:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Bloksignaturhash:**
```cpp
// Uses HashWriter (double-SHA256) with Bitcoin serialization (length-prefixed strings)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Kompakt signaturformat:**
- 65 bytes: [recovery_id][r][s]
- Tillader gendannelse af offentlig nogle
- Brugt til pladseffektivitet

**Konto-ID:**
- 20-byte HASH160 af komprimeret offentlig nogle
- Matcher Bitcoin-adresseformater (P2PKH, P2WPKH)

### Fremtidige forbedringer

**Dokumenterede begraensninger:**
1. Ingen ydelsesmetrikker (indsendelsesrater, deadline-fordelinger)
2. Ingen detaljeret fejlkategorisering for minere
3. Begraenset forger-statusforespoergsel (nuvaerende deadline, kodybde)

**Potentielle forbedringer:**
- RPC til forger-status
- Metrikker til miningeffektivitet
- Forbedret logning til fejlfinding
- Pool-protokolunderstottelse

---

## Kodereferencer

**Kerneimplementeringer:**
- RPC-graenseflade: `src/pocx/rpc/mining.cpp`
- Forger-ko: `src/pocx/mining/scheduler.cpp`
- Konsensusvalidering: `src/pocx/consensus/proof.cpp`
- Bevisvalidering: `src/pocx/consensus/signature.cpp`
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
deadline_seconds = quality / base_target  (ra)

time_bended_deadline = scale * (deadline_seconds)^(1/3)

hvor:
  scale = block_time / (cbrt(block_time) * Gamma(4/3))
  Gamma(4/3) ca. 0,892979511
```

**Implementering:**
- Fikspunkt-aritmetik (Q42-format)
- Kun heltalskubikrodsberegning
- Optimeret til 256-bit aritmetik

### Kvalitetsberegning

**Proces:**
1. Generer scoop fra generationssignatur og hojde
2. Laes plotdata for beregnet scoop
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Generer scoopet pa det angivne skaleringsniveau (XOR af 2^niveau basis-nonces)
5. Returner dets kvalitet

**Skalering:**
- Niveau X0: POC2-baseline (teoretisk)
- Niveau X1: XOR-transpose-baseline
- Niveau Xn: 2^(n-1) x X1-arbejde indlejret
- Hojere skalering = mere plotgenereringsarbejde

### Base target-justering

**Justering ved hver blok:**
1. Beregn glidende gennemsnit af nylige base targets
2. Beregn faktisk tidsrum vs. maltidsrum for rullende vindue
3. Juster base target proportionalt
4. Begraens for at forebygge ekstreme udsving

**Formel:**
```
avg_base_target = moving_average(nylige base targets)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // aldrig lettere end genesis
new_base_target = max(new_base_target, 1)
```

Blokken efter genesis bruger genesis-base target uaendret.

---

*Denne dokumentation afspejler den komplette PoCX-konsensusimplementering pr. oktober 2025.*

---

[<- Forrige: Plotformat](2-plot-format.md) | [Indholdsfortegnelse](index.md) | [Naeste: Forging Assignments ->](4-forging-assignments.md)
