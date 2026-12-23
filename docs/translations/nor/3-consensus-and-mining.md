[← Forrige: Plotformat](2-plot-format.md) | [Innholdsfortegnelse](index.md) | [Neste: Forging-tildelinger →](4-forging-assignments.md)

---

# Kapittel 3: Bitcoin-PoCX konsensus og miningprosess

Fullstendig teknisk spesifikasjon av PoCX (Proof of Capacity neXt generation)-konsensusmekanismen og miningprosessen integrert i Bitcoin Core.

---

## Innholdsfortegnelse

1. [Oversikt](#oversikt)
2. [Konsensusarkitektur](#konsensusarkitektur)
3. [Miningprosess](#miningprosess)
4. [Blokkvalidering](#blokkvalidering)
5. [Tildelingssystem](#tildelingssystem)
6. [Nettverkspropagering](#nettverkspropagering)
7. [Tekniske detaljer](#tekniske-detaljer)
8. [Tillegg: Algoritmespesifikasjoner](#tillegg-algoritmespesifikasjoner)

---

## Oversikt

Bitcoin-PoCX implementerer en ren Proof of Capacity-konsensusmekanisme som fullstendig erstatning for Bitcoins Proof of Work. Dette er en ny kjede uten bakoverkompatibilitetskrav.

**Nøkkelegenskaper:**
- **Energieffektiv:** Mining bruker forhåndsgenererte plotfiler i stedet for beregningsmessig hashing
- **Time-bended deadlines:** Fordelingstransformasjon (eksponentiell→Weibull, formparameter k=3) reduserer variansen i blokktid og bevarer gjennomsnittet på 120 sekunder
- **Tildelingsstøtte:** Ploteiere kan delegere forging-rettigheter til andre adresser
- **Native C++-integrasjon:** Kryptografiske algoritmer implementert i C++ for konsensusvalidering

**Miningflyt:**
```
Ekstern miner → get_mining_info → Beregn nonce → submit_nonce →
Forger-kø → Deadline-venting → Blokkforging → Nettverkspropagering →
Blokkvalidering → Kjedeutvidelse
```

---

## Konsensusarkitektur

### Blokkstruktur

PoCX-blokker utvider Bitcoins blokkstruktur med ekstra konsensusfelt:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plot-seed (32 bytes)
    std::array<uint8_t, 20> account_id;       // Plotadresse (20-byte hash160)
    uint32_t compression;                     // Skaleringsnivå; må ligge innenfor [min, mål] for blokkhøyden (1-2 i dag, høyst 7)
    uint64_t nonce;                           // Mining-nonce (64-bit)
    uint64_t quality;                         // Påstått kvalitet (PoC-hashutdata)
};

class CBlockHeader {
    // Standard Bitcoin-felt
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX-konsensusfelt (erstatter nBits og nNonce)
    int nHeight;                              // Blokkhøyde (kontekstfri validering)
    uint256 generationSignature;              // Generasjonssignatur (mining-entropi)
    uint64_t nBaseTarget;                     // Vanskelighetsparameter (invers vanskelighetsgrad)
    PoCXProof pocxProof;                      // Miningbevis

    // Blokksignaturfelt
    std::array<uint8_t, 33> vchPubKey;        // Komprimert offentlig nøkkel (33 bytes)
    std::array<uint8_t, 65> vchSignature;     // Kompakt signatur (65 bytes)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transaksjoner
};
```

**Merk:** Signaturen (`vchSignature`) er ekskludert fra blokkhash-beregningen for å forhindre formbarhet.

**Implementasjon:** `src/primitives/block.h`

### Generasjonssignatur

Generasjonssignaturen skaper mining-entropi og forhindrer forhåndsberegningsangrep.

**Beregning:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesis-blokk:** Bruker en hardkodet initial generasjonssignatur

**Implementasjon:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (kalt fra `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base target (vanskelighetsgrad)

Base target er det inverse av vanskelighetsgrad - høyere verdier betyr enklere mining.

**Justeringsalgoritme:**
- Målblokktid: 120 sekunder (alle nettverk)
- Justeringsintervall: Hver blokk
- Bruker glidende gjennomsnitt av nylige base targets
- Begrenset for å forhindre ekstreme vanskelighetsvingninger

**Implementasjon:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (beregnes i `src/node/blockstorage.cpp` når en blokkindeksoppføring opprettes, og caches som `CBlockIndex::nNextBaseTarget`); vindusstørrelse i `src/consensus/params.h`

### Skaleringsnivåer

PoCX støtter skalerbar proof-of-work i plotfiler gjennom skaleringsnivåer (Xn).

I kode, RPC-felt og feilnavn kalles skaleringsnivået *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). De to ordene betyr det samme.

**Dynamiske grenser:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimum akseptert nivå
    uint32_t nPoCXTargetCompression;  // Anbefalt nivå
};
```

**Skaleringsøkningsplan:**
- Ved halvering 1, 3, 7, 15 og 31 (omtrent år 4, 12, 28, 60 og 124) øker minimums- og målnivået med 1 hver
- Opprettholder sikkerhetsmargin mellom plotoppretting og oppslagskostnader
- Maksimum skaleringsnivå: 7 (mål = min + 1, der min har et tak på 6)

**Implementasjon:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Miningprosess

### 1. Henting av mininginformasjon

**RPC-kommando:** `get_mining_info`

**Prosess:**
1. Kall `GetNewBlockContext(chainman)` for å hente nåværende blockchain-tilstand
2. Beregn dynamiske komprimeringsbegrensninger for gjeldende høyde
3. Returner miningparametere

**Respons:**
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

Kun de PoCX-spesifikke feltene vises. Responsen inneholder også standardfeltene fra `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` og eventuelt `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementasjon:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Merknader:**
- `cs_main` holdes under hele kallet
- `target_quality` er alltid uint64-maksimum (ubrukt)
- `block_hash` er tipp-hashen; den må sendes tilbake i `submit_nonce` og er foreldelsesindikatoren

### 2. Ekstern mining

**Ekstern miner-ansvar:**
1. Les plotfiler fra disk
2. Beregn scoop basert på generasjonssignatur og høyde
3. Finn nonce med best deadline
4. Send til node via `submit_nonce`

**Plotfilformat:**
- Basert på POC2-format (Burstcoin)
- Forbedret med sikkerhetsfiks og skaleringsforbedringer

**Miner-implementasjon:** Ekstern (f.eks. basert på Scavenger)

### 3. Nonce-innsending og validering

**RPC-kommando:** `submit_nonce`

**Parametere:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (valgfritt)
```

- `raw_quality` er veiledende: noden beregner kvaliteten på nytt og bruker ikke den innsendte verdien
- `coinbase_outputs` er en valgfri fordeling av pool-utbetaling, en liste med `{address, amount_sat}`

**Resultat:** `{ "raw_quality": ..., "poc_time": ... }` (beregnet kvalitet og time-bended forgetid i sekunder)

**Valideringsflyt (optimalisert rekkefølge):**

#### Trinn 1: Rask formatvalidering
```cpp
// Konto-ID: 40 hex-tegn = 20 bytes
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex-tegn = 32 bytes
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Trinn 2: Kontekstanskaffelse
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Returnerer: height, generation_signature, base_target, block_hash
```

**Låsing:** `cs_main` tas kortvarig under kontekstanskaffelse og lommebokverifisering

#### Trinn 3: Kontekstvalidering
```cpp
// Høydesjekk
if (height != context.height) reject;

// Blokkhash-sjekk
if (block_hash != context.block_hash) reject;

// Generasjonssignatursjekk
if (submitted_gen_sig != context.generation_signature) reject;

// Base target-sjekk
if (base_target != context.base_target) reject;
```

#### Trinn 4: Lommebokverifisering
```cpp
// Bestem effektiv signerer (med tanke på tildelinger)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Sjekk alle lastede lommebøker for den effektive signererens private nøkkel
// haveAccountKey() returnerer Available, Locked eller Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Tildelingsstøtte:** Ploteier kan tildele forging-rettigheter til en annen adresse. Lommeboken må ha nøkkel for den effektive signereren, ikke nødvendigvis ploteieren. Én lommebok med tilgjengelig nøkkel er nok; en låst lommebok rapporteres separat slik at operatøren kan låse den opp.

#### Trinn 5: Komprimeringsvalidering
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Trinn 6: Bevisvalidering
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
1. Dekod generasjonssignatur fra hex
2. Beregn kvalitet på det angitte skaleringsnivået
3. Beregn rå deadline = quality / base_target (ingen terskelsjekk)
4. Returner rå kvalitetsverdi

**Implementasjon:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Trinn 7: Time Bending-beregning
```cpp
// Rå vanskelighetsjustert deadline (sekunder)
uint64_t raw_deadline = quality / base_target;

// Time-bended deadline (sekunder), returneres til mineren som poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Time Bending-formel:**
```
Y = scale * (X^(1/3))
der:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Formål:** Transformerer eksponentiell til Weibull-fordeling (formparameter k=3). Veldig gode løsninger forger senere (nettverket får tid til å skanne diskene sine), og dårlige løsninger forger tidligere. Dette forkorter lange blokker og bevarer gjennomsnittet på 120 sekunder.

**Implementasjon:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Trinn 8: Forger-innsending
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // eneste foreldelsesindikator
    coinbase_outputs  // valgfri fordeling av pool-utbetaling (tom = én utdata)
);
```

**Kø-basert design:**
- Innsending legges til i kø (avvises hvis køen er full — `MAX_QUEUE_SIZE` = 1000, feil `"Submission queue is full, please try again later"`)
- RPC returnerer umiddelbart
- Arbeidertråd prosesserer asynkront

**Implementasjon:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Forger-køprosessering

**Arkitektur:**
- Enkelt vedvarende arbeidertråd
- FIFO-innsendingskø
- Forging-tilstand beskyttet av `m_forging_mutex` (skrives av arbeidertråden, leses av callbacken for defensiv forging fra valideringen)
- `cs_main` tas kun kortvarig og holdes aldri under venting

**Arbeidertråd hovedløkke:**
```cpp
while (!shutdown) {
    // 1. Forespørsel om defensiv forging (høyeste prioritet)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Sjekk for køede innsendinger
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Vent på deadline eller ny innsending
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // våkner minst hvert 30. sekund
    }
}
```

**Defensiv forging:** Når en konkurrerende blokk for samme tipp ankommer, kaller valideringen `TryDefensiveForge()` gjennom en registrert callback. Hvis den lokale løsningen har bedre (lavere) kvalitet, forger arbeidertråden umiddelbart i stedet for å vente på sin deadline, og den innkommende blokken avvises med `"pocx-defensive-forge"`. Se [Kapittel 5: Tidssynkronisering og sikkerhet](5-timing-security.md#defensiv-forging-mekanisme).

**ProcessSubmission-logikk:**
```
1. Hent fersk kontekst: GetNewBlockContext(*chainman)

2. Foreldelsessjekk (stille forkasting):
   - block_hash-mismatch → forkast (dekker høyde, gen_sig og reorgs)

3. Beregn time-bended deadline:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Kvalitetssammenligning (lavere = bedre):
   - Hvis quality >= current_best for samme tipp → forkast

5. Oppdater forging-tilstand:
   - Kanseller eksisterende forging (hvis bedre funnet)
   - Lagre: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Beregn: forge_time = tip_block_time + deadline
   - Lagre tipp-hash for reorg-deteksjon
```

**Implementasjon:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Deadline-venting og blokkforging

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

**Når deadline nås - fersk kontekstvalidering:**
```
1. Hent gjeldende kontekst: GetNewBlockContext(*chainman)

2. Tipp-hash-validering (dekker høyde, gen_sig og reorgs):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Base target-grensetilfelle:
   if (forging_base_target != current_base_target) {
       // Beregn deadline på nytt med ny base target
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Vent igjen
   }

4. Alt gyldig → ForgeBlock()
```

**ForgeBlock-prosess:**

```
1. Bestem effektiv signerer (tildelingsstøtte):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Opprett coinbase-skript:
   coinbase_script = P2WPKH(effective_signer);  // Betaler effektiv signerer

3. Opprett blokkmal:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Valgfri fordeling av pool-utbetaling:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // resten til effektiv signerer

5. Legg til PoCX-bevis:
   block.pocxProof.account_id = plot_address;    // Opprinnelig plotadresse
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Beregn merkle-rot på nytt:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Kun defensiv forging: flytt nTime frem til den opprinnelige deadlinen (før signering)

8. Signer blokk (wallet->signPoCXBlock):
   // Bruk effektiv signerers nøkkel (kan være forskjellig fra ploteier)
   block.vchPubKey = effective_signer_pubkey;    // settes først, blokkhashen dekker den
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Send til kjede:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Resultathåndtering:
   if (accepted) {
       log_success();
       reset_forging_state();  // Klar for neste blokk
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementasjon:**
- Orkestrering: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Trinn 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Signering: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Viktige designbeslutninger:**
- Coinbase betaler som standard den effektive signereren (én utdata, respekterer tildelinger); en valgfri `coinbase_outputs`-fordeling betaler de oppførte utdataene og sender resten til den effektive signereren. Coinbase-destinasjonen håndheves ikke av konsensus
- Bevis inneholder opprinnelig plotadresse (for validering)
- Signatur fra effektiv signerers nøkkel (eierskapsbevis)
- Maloppretting inkluderer mempool-transaksjoner automatisk

---

## Blokkvalidering

### Innkommende blokkvalideringsflyt

Når en blokk mottas fra nettverket eller sendes inn lokalt, gjennomgår den validering i flere trinn:

### Trinn 1: Header-validering (CheckBlockHeader)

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

**PoCX-validering (når ENABLE_POCX er definert, fCheckPOW er satt og høyde > 0):**

1. **Signaturvalidering**: Verifiser blokksignatur via `VerifyPoCXBlockCompactSignature()` (feil: `"bad-pocx-sig"`)
2. **Sjekk av komprimeringsområde**: Verifiser at `compression` er innenfor grensene fra `GetPoCXCompressionBounds()` (feil: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Full PoC-bevisvalidering via `ValidateProofOfCapacity()` (feil: `"bad-pocx-proof"`)
4. **Kvalitetssamsvar**: Innsendt kvalitet må samsvare med beregnet kvalitet (feil: `"bad-pocx-quality-mismatch"`)

Trinn 3 og 4 hoppes over når `skip_pocx_proof` er satt, dvs. når headerens bevis allerede er validert (batchvalidering under header-synkronisering, `src/pocx/consensus/batch_validation.cpp`). På regtest aksepteres et deterministisk syntetisk bevis i stedet (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementasjon:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Trinn 2: Blokkvalidering (CheckBlock)

**Validerer:**
- Merkle-rot-korrekthet
- Transaksjonsgyldighet
- Coinbase-krav
- Blokkstørrelsesbegrensninger
- Standard Bitcoin-konsensusregler

**Implementasjon:** `src/validation.cpp:CheckBlock()`

### Trinn 3: Kontekstuell header-validering (ContextualCheckBlockHeader)

**PoCX-spesifikk validering:**

```cpp
#ifdef ENABLE_POCX
    // Trinn 1: Valider blokkhøyde
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Trinn 2: Valider generasjonssignatur
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Trinn 3: Valider base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Trinn 4: Tidsstempel ikke for langt inn i fremtiden (MAX_FUTURE_BLOCK_TIME = 15 sekunder)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Trinn 5: Tidsstempel går ikke bakover
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Trinn 6: Verifiser deadline-timing (time-bended deadline <= medgått tid)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Trinn 7: Defensiv forging (ingen gyldighetsregel, peer straffes ikke)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Valideringstrinn:**
1. **Høyde:** Må være forrige høyde + 1
2. **Generasjonssignatur:** Må samsvare med verdien beregnet fra forrige blokk
3. **Base target:** Må samsvare med den forhåndsberegnede verdien fra forrige blokk
4. **Fremtidsgrense:** Tidsstempel høyst 15 sekunder foran den lokale klokken
5. **Monoton tid:** Tidsstempel ikke tidligere enn forrige blokks
6. **Deadline-timing:** Time-bended deadline må være ≤ medgått tid
7. **Defensiv forging:** Blokken avslås hvis den lokale forgeren har en bedre løsning for samme tipp (se [Kapittel 5](5-timing-security.md#defensiv-forging-mekanisme))

**Implementasjon:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Trinn 4: Blokkforbindelse (ConnectBlock)

**Full kontekstuell validering:**

```cpp
#ifdef ENABLE_POCX
    // Utvidet signaturvalidering med tildelingsstøtte
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Utvidet signaturvalidering:**
1. Utfør grunnleggende signaturvalidering
2. Trekk ut konto-ID fra gjenopprettet pubkey
3. Hent effektiv signerer for plotadresse: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verifiser at pubkey-konto samsvarer med effektiv signerer

**Tildelingslogikk:**
```cpp
// Ren funksjon: kalleren slår opp tildelingen via
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) og sender den inn
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Returner tildelt signerer
    }

    return plotAddress;  // Ingen tildeling - ploteier signerer
}
```

**Implementasjon:**
- Forbindelse: `src/validation.cpp:ConnectBlock()`
- Utvidet validering: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Tildelingslogikk: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Trinn 5: Kjedeaktivering

**ProcessNewBlock-flyt:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Valider og lagre til disk
    2. ActivateBestChain → Oppdater kjedetipp hvis dette er beste kjede
    3. Varsle nettverk om ny blokk
```

**Implementasjon:** `src/validation.cpp:ProcessNewBlock()`

### Valideringsoversikt

**Fullstendig valideringsbane:**
```
Motta blokk
    ↓
CheckBlockHeader (signatur, komprimering, PoC-bevis, kvalitetssamsvar)
    ↓
CheckBlock (transaksjoner, merkle)
    ↓
ContextualCheckBlockHeader (høyde, gen sig, base target, deadline)
    ↓
ConnectBlock (utvidet signatur med tildelinger, tilstandsoverganger)
    ↓
ActivateBestChain (reorg-håndtering, kjedeutvidelse)
    ↓
Nettverkspropagering
```

---

## Tildelingssystem

### Oversikt

Tildelinger lar ploteiere delegere forging-rettigheter til andre adresser mens de beholder ploteierskap.

**Bruksområder:**
- Pool-mining (plotter tildeler til pool-adresse)
- Kald lagring (mining-nøkkel atskilt fra ploteierskap)
- Flerparts-mining (delt infrastruktur)

### Tildelingsarkitektur

**OP_RETURN-kun design:**
- Tildelinger lagret i OP_RETURN-utdata (ingen UTXO)
- Ingen brukskrav (ingen støv, ingen gebyrer for å holde)
- Sporet i CCoinsViewCache utvidet tilstand
- Aktivert etter forsinkelsesperiode (standard: 30 blokker; 4 på regtest)

**Tildelingstilstander:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Ingen tildeling eksisterer
    ASSIGNING = 1,   // Tildeling venter på aktivering (forsinkelsesperiode)
    ASSIGNED = 2,    // Tildeling aktiv, forging tillatt
    REVOKING = 3,    // Oppheving ventende (forsinkelsesperiode, fortsatt aktiv)
    REVOKED = 4      // Oppheving fullført, tildeling ikke lenger aktiv
};
```

### Opprette tildelinger

**Transaksjonsformat:**
```cpp
Transaction {
    inputs: [...]  // minst én P2WPKH-input fra plotadressen (beviser eierskap)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // én 44-byte push (ASSIGNMENT_MARKER)
    ]
}
```

**Valideringsregler:**
1. Input må være signert av ploteier (beviser eierskap): en P2WPKH-input fra plotadressen signert med ren SIGHASH_ALL
2. OP_RETURN inneholder gyldige tildelingsdata
3. Plot må være UNASSIGNED eller REVOKED
4. Ingen dupliserte ventende tildelinger i mempool, og høyst én tildeling per plot i en blokk
5. Minimumstransaksjonsgebyr betalt

**Aktivering:**
- Tildeling blir ASSIGNING ved bekreftelseshøyde
- Blir ASSIGNED etter forsinkelsesperiode (4 blokker regtest, 30 blokker mainnet)
- Forsinkelse forhindrer raske omtildelinger under blokkras

**Implementasjon:** `src/pocx/assignments/opcodes.h`, validering i ConnectBlock

### Oppheve tildelinger

**Transaksjonsformat:**
```cpp
Transaction {
    inputs: [...]  // minst én P2WPKH-input fra plotadressen (beviser eierskap)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // én 24-byte push (REVOCATION_MARKER)
    ]
}
```

**Valideringsregler:**
1. Samme eierskapsbevis som for tildelinger
2. Plot må være ASSIGNED (feil: `"cannot-revoke-inactive"`); en tildeling som fortsatt er i aktiveringsforsinkelsen, kan ikke oppheves
3. Høyst én oppheving per plot i en blokk, og ikke i samme blokk som en tildeling for det plottet

**Effekt:**
- Tilstanden går over til REVOKING
- Etter `nForgingRevocationDelay` blokker (720 mainnet, 8 regtest) går den over til REVOKED
- Ploteier kan forge igjen etter at opphevingen har trådt i kraft
- Kan opprette ny tildeling etterpå

### Tildelingsvalidering under mining

**Bestemmelse av effektiv signerer:**
```cpp
// I submit_nonce-validering
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// I blokkforging
coinbase_script = P2WPKH(effective_signer);  // Belønning går hit som standard

// I blokksignatur
signature = effective_signer_key.SignCompact(hash);  // Må signere med effektiv signerer
```

**Blokkvalidering:**
```cpp
// I VerifyPoCXBlockCompactSignature (utvidet)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Nøkkelegenskaper:**
- Bevis inneholder alltid opprinnelig plotadresse
- Signatur må være fra effektiv signerer
- Coinbase betaler effektiv signerer som standard (valgfri `coinbase_outputs`-fordeling, resten til effektiv signerer; håndheves ikke av konsensus)
- Validering bruker tildelingstilstand ved blokkhøyde

---

## Nettverkspropagering

### Blokkannonsering

**Standard Bitcoin P2P-protokoll:**
1. Den forgede blokken sendes via `ProcessNewBlock()`
2. Blokk valideres og legges til kjede
3. Nettverksvarsling: `m_options.signals->BlockConnected()`
4. P2P-lag kringkaster blokk til peers

**Implementasjon:** Standard Bitcoin Core net_processing

### Blokkrele

**Kompakte blokker (BIP 152):**
- Brukes for effektiv blokkpropagering
- Kun transaksjons-ID-er sendes initialt
- Peers ber om manglende transaksjoner

**Full blokkrele:**
- Fallback når kompakte blokker feiler
- Fullstendige blokkdata overføres

### Kjede-reorganiseringer

**Reorg-håndtering:**
```cpp
// I forger-arbeidertråd
if (current_tip_hash != stored_tip_hash) {
    // Kjede-reorganisering oppdaget
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Blockchain-nivå:**
- Standard Bitcoin Core reorg-håndtering
- Beste kjede bestemt av kjedearbeid
- Frakoblede blokker returneres til mempool

---

## Tekniske detaljer

### Deadlock-forebygging

**ABBA-deadlock-mønster (forhindret):**
```
Tråd A: cs_main → cs_wallet
Tråd B: cs_wallet → cs_main
```

**Løsning:**
1. **submit_nonce:** `cs_main` tas kortvarig to ganger og holdes aldri under bevisvalidering
   - `GetNewBlockContext()` håndterer låsing internt
   - Andre korte anskaffelse for tildelingsoppslaget
   - All validering før forger-innsending

2. **Forger:** Kø-basert arkitektur
   - Enkelt arbeidertråd (joines ved avslutning)
   - Fersk kontekst ved hver tilgang
   - `cs_main` tas kun for korte tipp-oppslag, aldri mens `cs_wallet` holdes

3. **Lommeboksjekker:** Utført før dyre operasjoner
   - Tidlig avvisning hvis ingen nøkkel tilgjengelig
   - Atskilt fra blockchain-tilstandstilgang

### Ytelsesoptimaliseringer

**Rask-feil-validering:**
```
1. Formatsjekker (umiddelbart)
2. Kontekstvalidering (lettvekt)
3. Lommebokverifisering (lokal)
4. Bevisvalidering (dyr SIMD)
```

**Enkelt konteksthenting:**
- Én `GetNewBlockContext()`-kall per innsending
- Cache-resultater for flere sjekker
- Én ytterligere kort cs_main-anskaffelse (tildelingsoppslag i RPC-en, tipp-tid i forgeren)

**Kø-effektivitet:**
- Lettvekt-innsendingsstruktur
- Ingen base_target/deadline i kø (beregnes fersk)
- Minimalt minnefotavtrykk

### Foreldelseshåndtering

**«Dum» forger-design:**
- Ingen abonnementer på hendelser fra valideringsgrensesnittet (den eneste koblingen er callbacken for defensiv forging som kalles fra header-valideringen)
- Lat validering når nødvendig
- Stille forkasting av foreldede innsendinger

**Fordeler:**
- Enkel arkitektur
- Ingen kompleks synkronisering
- Robust mot grensetilfeller

**Grensetilfeller håndtert:**
- Tipp-hash-endringer (ny blokk, ny høyde, ny generasjonssignatur) → forkast
- Base target-endringer → beregn deadline på nytt
- Reorgs → nullstill forging-tilstand

### Kryptografiske detaljer

**Generasjonssignatur:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Blokksignaturhash:**
```cpp
// Bruker HashWriter (dobbel SHA256) med Bitcoin-serialisering (lengdeprefiksede strenger)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // dobbel SHA256
```

**Kompakt signaturformat:**
- 65 bytes: [recovery_id][r][s]
- Tillater gjenoppretting av offentlig nøkkel
- Brukes for plasseffektivitet

**Konto-ID:**
- 20-byte HASH160 av komprimert offentlig nøkkel
- Samme 20-byte nøkkelhash som et P2WPKH-witness-program; PoCX aksepterer kun P2WPKH-adresser (bech32)

### Kjente begrensninger

1. Ingen ytelsesmålinger (innsendingsrater, deadline-fordelinger)
2. Ingen detaljert feilkategorisering for minere
3. Begrenset forger-statusspørring (gjeldende deadline, kødybde)

---

## Kodereferanser

**Kjerneimplementasjoner:**
- RPC-grensesnitt: `src/pocx/rpc/mining.cpp`
- Forger-kø: `src/pocx/mining/scheduler.cpp`
- Bevisvalidering: `src/pocx/consensus/proof.cpp`
- Signaturvalidering: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Blokkvalidering: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Tildelingslogikk: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Konteksthåndtering: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Datastrukturer:**
- Blokkformat: `src/primitives/block.h`
- Konsensusparametere: `src/consensus/params.h`
- Tildelingssporing: `src/coins.h` (CCoinsViewCache-utvidelser)

---

## Tillegg: Algoritmespesifikasjoner

### Time Bending-formel

**Matematisk definisjon:**
```
raw_deadline = quality / base_target  (rå)

time_bended_deadline = scale * (raw_deadline)^(1/3)

der:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementasjon:**
- Fastpunktaritmetikk (Q42-format)
- Kun heltallskubikkrot-beregning
- Optimalisert for 256-bit aritmetikk

### Kvalitetsberegning

**Prosess:**
1. Utled scoop-indeksen (0–4095) fra generasjonssignaturen og høyden
2. Skaff denne scoopen av noncen på det oppgitte skaleringsnivået: en miner leser den fra plottet, en validator regenererer den (XOR av 2^nivå base-nonces)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Resultatet er kvaliteten (lavere er bedre)

**Skalering:**
- Nivå X0: POC2-grunnlinje (teoretisk)
- Nivå X1: XOR-transpose-grunnlinje
- Nivå Xn: 2^(n-1) × X1-arbeid innebygd
- Høyere skalering = mer plotgenereringsarbeid

### Base target-justering

**Justering ved hver blokk:**
1. Beregn glidende gjennomsnitt av nylige base targets
2. Beregn faktisk tidsrom vs. måltidsrom for rullende vindu
3. Juster base target proporsjonalt
4. Begrens for å forhindre ekstreme svingninger

**Formel:**
```
avg_base_target = moving_average(nylige base targets)

// Hybridkorreksjon: veggklokketid justert med bended deadlines
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target for hver blokk i vinduet (dens rå deadline, uten Time Bending)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // aldri lettere enn genesis
new_base_target = max(new_base_target, 1)
```

Blokken som følger genesis, bruker genesis base target uendret.

---

*Denne dokumentasjonen reflekterer PoCX-konsensusimplementasjonen per v31.3.1-pocx (desember 2026).*

---

[← Forrige: Plotformat](2-plot-format.md) | [Innholdsfortegnelse](index.md) | [Neste: Forging-tildelinger →](4-forging-assignments.md)
