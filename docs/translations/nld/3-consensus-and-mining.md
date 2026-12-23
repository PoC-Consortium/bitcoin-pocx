[← Vorige: Plotformaat](2-plot-format.md) | [📘 Inhoudsopgave](index.md) | [Volgende: Forging-toewijzingen →](4-forging-assignments.md)

---

# Hoofdstuk 3: Bitcoin-PoCX Consensus- en miningproces

Volledige technische specificatie van het PoCX (Proof of Capacity neXt generation) consensusmechanisme en miningproces geïntegreerd in Bitcoin Core.

---

## Inhoudsopgave

1. [Overzicht](#overzicht)
2. [Consensusarchitectuur](#consensusarchitectuur)
3. [Miningproces](#miningproces)
4. [Blokvalidatie](#blokvalidatie)
5. [Toewijzingssysteem](#toewijzingssysteem)
6. [Netwerkpropagatie](#netwerkpropagatie)
7. [Technische details](#technische-details)
8. [Bijlage: Algoritmespecificaties](#bijlage-algoritmespecificaties)

---

## Overzicht

Bitcoin-PoCX implementeert een puur Proof of Capacity-consensusmechanisme als volledige vervanging voor Bitcoin's Proof of Work. Dit is een nieuwe keten zonder achterwaartse compatibiliteitsvereisten.

**Belangrijkste eigenschappen:**
- **Energie-efficiënt:** Mining gebruikt vooraf gegenereerde plotbestanden in plaats van computationeel hashen
- **Time-bended deadlines:** Distributietransformatie (exponentieel→Weibull, vormparameter k=3) vermindert de bloktijdvariantie met behoud van het gemiddelde van 120 seconden
- **Toewijzingsondersteuning:** Ploteigenaren kunnen forgingrechten delegeren aan andere adressen
- **Native C++-integratie:** Cryptografische algoritmen geïmplementeerd in C++ voor consensusvalidatie

**Miningflow:**
```
Externe miner → get_mining_info → Bereken nonce → submit_nonce →
Forgerwachtrij → Deadline-wachten → Blok forgen → Netwerkpropagatie →
Blokvalidatie → Ketenuitbreiding
```

---

## Consensusarchitectuur

### Blokstructuur

PoCX-blokken breiden de blokstructuur van Bitcoin uit met aanvullende consensusvelden:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plotseed (32 bytes)
    std::array<uint8_t, 20> account_id;       // Plotadres (20-byte hash160)
    uint32_t compression;                     // Schaalniveau; moet voor de blokhoogte binnen [min, doel] liggen (nu 1-2, hoogstens 7)
    uint64_t nonce;                           // Mining-nonce (64-bit)
    uint64_t quality;                         // Geclaimde kwaliteit (PoC-hash-uitvoer)
};

class CBlockHeader {
    // Standaard Bitcoin-velden
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX-consensusvelden (vervangen nBits en nNonce)
    int nHeight;                              // Blokhoogte (contextvrije validatie)
    uint256 generationSignature;              // Generatiehandtekening (mining-entropie)
    uint64_t nBaseTarget;                     // Moeilijkheidsparameter (inverse moeilijkheid)
    PoCXProof pocxProof;                      // Miningbewijs

    // Blokhandtekeningvelden
    std::array<uint8_t, 33> vchPubKey;        // Gecomprimeerde publieke sleutel (33 bytes)
    std::array<uint8_t, 65> vchSignature;     // Compacte handtekening (65 bytes)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transacties
};
```

**Opmerking:** De handtekening (`vchSignature`) is uitgesloten van blokhash-berekening om malleability te voorkomen.

**Implementatie:** `src/primitives/block.h`

### Generatiehandtekening

De generatiehandtekening creëert mining-entropie en voorkomt precomputatie-aanvallen.

**Berekening:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesisblok:** Gebruikt een hardcoded initiële generatiehandtekening

**Implementatie:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (aangeroepen vanuit `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base Target (moeilijkheid)

Base target is de inverse van moeilijkheid - hogere waarden betekenen eenvoudiger minen.

**Aanpassingsalgoritme:**
- Doelbloktijd: 120 seconden (alle netwerken)
- Aanpassingsinterval: Elk blok
- Gebruikt voortschrijdend gemiddelde van recente base targets
- Begrensd om extreme moeilijkheidsschommelingen te voorkomen

**Implementatie:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (berekend in `src/node/blockstorage.cpp` wanneer een blokindex-item wordt aangemaakt en gecachet als `CBlockIndex::nNextBaseTarget`); venstergrootte in `src/consensus/params.h`

### Schaalniveaus

PoCX ondersteunt schaalbare proof-of-work in plotbestanden via schaalniveaus (Xn).

In code, RPC-velden en foutnamen heet het schaalniveau *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Beide woorden betekenen hetzelfde.

**Dynamische grenzen:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimum geaccepteerd niveau
    uint32_t nPoCXTargetCompression;  // Aanbevolen niveau
};
```

**Schema voor schaalverhoging:**
- Bij halveringen 1, 3, 7, 15 en 31 (ongeveer jaar 4, 12, 28, 60 en 124) stijgen het minimum- en het doelniveau elk met 1
- Behoudt veiligheidsmarge tussen plotcreatie- en opzoekkosten
- Maximaal schaalniveau: 7 (doel = min + 1, waarbij min maximaal 6 wordt)

**Implementatie:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Miningproces

### 1. Mininginformatie ophalen

**RPC-opdracht:** `get_mining_info`

**Proces:**
1. Roep `GetNewBlockContext(chainman)` aan om huidige blockchainstatus op te halen
2. Bereken dynamische compressiegrenzen voor huidige hoogte
3. Retourneer miningparameters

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

Alleen de PoCX-specifieke velden worden getoond. De respons bevat ook de standaardvelden van `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` en optioneel `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementatie:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Opmerkingen:**
- `cs_main` wordt gedurende de hele aanroep vastgehouden
- `target_quality` is altijd het uint64-maximum (ongebruikt)
- `block_hash` is de tip-hash; deze moet in `submit_nonce` worden teruggestuurd en is de verouderingsindicator

### 2. Externe mining

**Verantwoordelijkheden externe miner:**
1. Lees plotbestanden van schijf
2. Bereken scoop op basis van generatiehandtekening en hoogte
3. Vind nonce met beste deadline
4. Verstuur naar node via `submit_nonce`

**Plotbestandsformaat:**
- Gebaseerd op POC2-formaat (Burstcoin)
- Verbeterd met beveiligingsreparaties en schaalbaarheidsverbeteringen

**Miner-implementatie:** Extern (bijv. gebaseerd op Scavenger)

### 3. Nonce-indiening en validatie

**RPC-opdracht:** `submit_nonce`

**Parameters:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (optional)
```

- `raw_quality` is adviserend: de node herberekent de kwaliteit en gebruikt de ingediende waarde niet
- `coinbase_outputs` is een optionele uitbetalingsverdeling voor pools, een array van `{address, amount_sat}`

**Resultaat:** `{ "raw_quality": ..., "poc_time": ... }` (berekende kwaliteit en time-bended forgetijd in seconden)

**Validatieflow (geoptimaliseerde volgorde):**

#### Stap 1: Snelle formaatvalidatie
```cpp
// Account-ID: 40 hex-tekens = 20 bytes
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex-tekens = 32 bytes
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Stap 2: Contextacquisitie
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Retourneert: height, generation_signature, base_target, block_hash
```

**Locking:** `cs_main` wordt kort verkregen tijdens contextacquisitie en walletverificatie

#### Stap 3: Contextvalidatie
```cpp
// Hoogtecontrole
if (height != context.height) reject;

// Blokhashcontrole
if (block_hash != context.block_hash) reject;

// Generatiehandtekeningcontrole
if (submitted_gen_sig != context.generation_signature) reject;

// Base target-controle
if (base_target != context.base_target) reject;
```

#### Stap 4: Walletverificatie
```cpp
// Bepaal effectieve ondertekenaar (rekening houdend met toewijzingen)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Controleer elke geladen wallet op de privésleutel van de effectieve ondertekenaar
// haveAccountKey() retourneert Available, Locked of Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Toewijzingsondersteuning:** Ploteigenaar kan forgingrechten toewijzen aan een ander adres. Wallet moet sleutel hebben voor de effectieve ondertekenaar, niet noodzakelijk de ploteigenaar. Eén wallet met een beschikbare sleutel is voldoende; een vergrendelde wallet wordt afzonderlijk gemeld, zodat de operator deze kan ontgrendelen.

#### Stap 5: Compressievalidatie
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Stap 6: Bewijsvalidatie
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
1. Decodeer generatiehandtekening uit hex
2. Bereken kwaliteit op het opgegeven schaalniveau
3. Bereken ruwe deadline = quality / base_target (geen drempelcontrole)
4. Retourneer ruwe kwaliteitswaarde

**Implementatie:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Stap 7: Time Bending-berekening
```cpp
// Ruwe moeilijkheidsaangepaste deadline (seconden)
uint64_t raw_deadline = quality / base_target;

// Time-bended deadline (seconden), aan de miner teruggegeven als poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Time Bending-formule:**
```
Y = scale * (X^(1/3))
waarbij:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Doel:** Transformeert exponentiële naar Weibull-verdeling (vormparameter k=3). Zeer goede oplossingen forgen later (het netwerk heeft tijd om zijn schijven te scannen) en slechte oplossingen forgen eerder. Dit verkort lange blokken met behoud van het gemiddelde van 120 seconden.

**Implementatie:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Stap 8: Forger-indiening
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // enige verouderingsindicator
    coinbase_outputs  // optionele uitbetalingsverdeling voor pools (leeg = enkele uitvoer)
);
```

**Wachtrij-gebaseerd ontwerp:**
- Indiening toegevoegd aan wachtrij (geweigerd als de wachtrij vol is — `MAX_QUEUE_SIZE` = 1000, fout `"Submission queue is full, please try again later"`)
- RPC keert onmiddellijk terug
- Werkthread verwerkt asynchroon

**Implementatie:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Forger-wachtrijverwerking

**Architectuur:**
- Enkele persistente werkthread
- FIFO-indieningswachtrij
- Forging-status beschermd door `m_forging_mutex` (geschreven door de werkthread, gelezen door de defensive-forge-callback vanuit validatie)
- `cs_main` slechts kort genomen, nooit vastgehouden tijdens het wachten

**Werkthread-hoofdlus:**
```cpp
while (!shutdown) {
    // 1. Verzoek om defensief te forgen (hoogste prioriteit)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Controleer op wachtende indieningen
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Wacht op deadline of nieuwe indiening
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // wordt minstens elke 30 seconden wakker
    }
}
```

**Defensief forgen:** Wanneer een concurrerend blok voor dezelfde tip binnenkomt, roept validatie `TryDefensiveForge()` aan via een geregistreerde callback. Als de lokale oplossing een betere (lagere) kwaliteit heeft, forgt de werkthread onmiddellijk in plaats van op zijn deadline te wachten, en wordt het binnenkomende blok geweigerd met `"pocx-defensive-forge"`. Zie [Hoofdstuk 5: Tijdsynchronisatie en beveiliging](5-timing-security.md#defensief-forgingmechanisme).

**ProcessSubmission-logica:**
```
1. Haal verse context op: GetNewBlockContext(*chainman)

2. Verouderingscontrole (stille verwijdering):
   - block_hash komt niet overeen → verwijder (dekt hoogte, gen_sig en reorgs)

3. Bereken time-bended deadline:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Kwaliteitsvergelijking (lager = beter):
   - Als quality >= current_best voor dezelfde tip → verwijder

5. Update forging-status:
   - Annuleer bestaande forging (indien beter gevonden)
   - Sla op: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Bereken: forge_time = tip_block_time + deadline
   - Sla tip-hash op voor reorg-detectie
```

**Implementatie:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Deadline-wachten en blok forgen

**WaitForDeadlineOrNewSubmission:**

**Wachtcondities:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Wanneer deadline bereikt - verse contextvalidatie:**
```
1. Haal huidige context op: GetNewBlockContext(*chainman)

2. Tip-hashvalidatie (dekt hoogte, gen_sig en reorgs):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Base target-randgeval:
   if (forging_base_target != current_base_target) {
       // Herbereken deadline met nieuwe base target
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Wacht opnieuw
   }

4. Alles geldig → ForgeBlock()
```

**ForgeBlock-proces:**

```
1. Bepaal effectieve ondertekenaar (toewijzingsondersteuning):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Creëer coinbase-script:
   coinbase_script = P2WPKH(effective_signer);  // Betaalt effectieve ondertekenaar

3. Creëer bloktemplate:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Optionele uitbetalingsverdeling voor pools:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // restant naar effectieve ondertekenaar

5. Voeg PoCX-bewijs toe:
   block.pocxProof.account_id = plot_address;    // Oorspronkelijk plotadres
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Herbereken merkle-root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Alleen bij defensief forgen: zet nTime vooruit naar de oorspronkelijke deadline (voor het ondertekenen)

8. Onderteken blok (wallet->signPoCXBlock):
   // Gebruik sleutel van effectieve ondertekenaar (kan verschillen van ploteigenaar)
   block.vchPubKey = effective_signer_pubkey;    // eerst instellen, de blokhash omvat dit veld
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Dien in bij keten:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Resultaatafhandeling:
   if (accepted) {
       log_success();
       reset_forging_state();  // Klaar voor volgend blok
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementatie:**
- Orkestratie: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Stappen 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Ondertekening: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Belangrijke ontwerpbeslissingen:**
- Coinbase betaalt standaard de effectieve ondertekenaar (één uitvoer, respecteert toewijzingen); een optionele `coinbase_outputs`-verdeling betaalt de opgegeven uitvoeren en stuurt het restant naar de effectieve ondertekenaar. De coinbase-bestemming wordt niet door consensus afgedwongen
- Bewijs bevat het oorspronkelijke plotadres (voor validatie)
- Handtekening van sleutel effectieve ondertekenaar (eigenaarschapsbewijs)
- Templatecreatie omvat mempool-transacties automatisch

---

## Blokvalidatie

### Inkomende blokvalidatieflow

Wanneer een blok wordt ontvangen van het netwerk of lokaal wordt ingediend, ondergaat het validatie in meerdere fasen:

### Fase 1: Headervalidatie (CheckBlockHeader)

**Contextvrije validatie:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX-validatie (wanneer ENABLE_POCX gedefinieerd is, fCheckPOW gezet is en hoogte > 0):**

1. **Handtekeningvalidatie**: Verifieer blokhandtekening via `VerifyPoCXBlockCompactSignature()` (fout: `"bad-pocx-sig"`)
2. **Controle van compressiebereik**: Verifieer dat `compression` binnen de grenzen van `GetPoCXCompressionBounds()` ligt (fout: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Volledige PoC-bewijsvalidatie via `ValidateProofOfCapacity()` (fout: `"bad-pocx-proof"`)
4. **Kwaliteitsovereenkomst**: Ingediende kwaliteit moet overeenkomen met de berekende kwaliteit (fout: `"bad-pocx-quality-mismatch"`)

Stap 3 en 4 worden overgeslagen wanneer `skip_pocx_proof` gezet is, d.w.z. wanneer het bewijs van de header al gevalideerd is (batchvalidatie tijdens header-synchronisatie, `src/pocx/consensus/batch_validation.cpp`). Op regtest wordt in hun plaats een deterministisch synthetisch bewijs geaccepteerd (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementatie:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Fase 2: Blokvalidatie (CheckBlock)

**Valideert:**
- Merkle-root-correctheid
- Transactiegeldigheid
- Coinbase-vereisten
- Blokgroottelimieten
- Standaard Bitcoin-consensusregels

**Implementatie:** `src/validation.cpp:CheckBlock()`

### Fase 3: Contextuele headervalidatie (ContextualCheckBlockHeader)

**PoCX-specifieke validatie:**

```cpp
#ifdef ENABLE_POCX
    // Stap 1: Valideer blokhoogte
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Stap 2: Valideer generatiehandtekening
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Stap 3: Valideer base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Stap 4: Tijdstempel niet te ver in de toekomst (MAX_FUTURE_BLOCK_TIME = 15 seconden)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Stap 5: Tijdstempel gaat niet terug in de tijd
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Stap 6: Verifieer deadline-timing (time-bended deadline <= verstreken tijd)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Stap 7: Defensief forgen (geen geldigheidsregel, peer wordt niet bestraft)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Validatiestappen:**
1. **Hoogte:** Moet vorige hoogte + 1 zijn
2. **Generatiehandtekening:** Moet overeenkomen met de uit het vorige blok berekende waarde
3. **Base target:** Moet overeenkomen met de vooraf berekende waarde uit het vorige blok
4. **Toekomstlimiet:** Tijdstempel loopt maximaal 15 seconden voor op de lokale klok
5. **Monotone tijd:** Tijdstempel niet eerder dan dat van het vorige blok
6. **Deadline-timing:** Time-bended deadline moet ≤ verstreken tijd zijn
7. **Defensief forgen:** Blok wordt geweigerd als de lokale forger een betere oplossing voor dezelfde tip heeft (zie [Hoofdstuk 5](5-timing-security.md#defensief-forgingmechanisme))

**Implementatie:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Fase 4: Blokverbinding (ConnectBlock)

**Volledige contextuele validatie:**

```cpp
#ifdef ENABLE_POCX
    // Uitgebreide handtekeningvalidatie met toewijzingsondersteuning
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Uitgebreide handtekeningvalidatie:**
1. Voer basishandtekeningvalidatie uit
2. Extraheer account-ID uit herstelde pubkey
3. Haal effectieve ondertekenaar op voor plotadres: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verifieer dat pubkey-account overeenkomt met effectieve ondertekenaar

**Toewijzingslogica:**
```cpp
// Pure functie: de aanroeper bepaalt de toewijzing via
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) en geeft deze door
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Retourneer toegewezen ondertekenaar
    }

    return plotAddress;  // Geen toewijzing - ploteigenaar ondertekent
}
```

**Implementatie:**
- Verbinding: `src/validation.cpp:ConnectBlock()`
- Uitgebreide validatie: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Toewijzingslogica: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Fase 5: Ketenactivering

**ProcessNewBlock-flow:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Valideer en sla op schijf op
    2. ActivateBestChain → Update ketentip als dit de beste keten is
    3. Informeer netwerk over nieuw blok
```

**Implementatie:** `src/validation.cpp:ProcessNewBlock()`

### Validatiesamenvatting

**Volledig validatiepad:**
```
Ontvang blok
    ↓
CheckBlockHeader (handtekening, compressie, PoC-bewijs, kwaliteitsovereenkomst)
    ↓
CheckBlock (transacties, merkle)
    ↓
ContextualCheckBlockHeader (hoogte, gen sig, base target, deadline)
    ↓
ConnectBlock (uitgebreide handtekening met toewijzingen, statusovergangen)
    ↓
ActivateBestChain (reorg-afhandeling, ketenuitbreiding)
    ↓
Netwerkpropagatie
```

---

## Toewijzingssysteem

### Overzicht

Toewijzingen stellen ploteigenaren in staat om forgingrechten te delegeren aan andere adressen terwijl ze ploteigenaarschap behouden.

**Gebruiksscenario's:**
- Pool-mining (plots worden toegewezen aan pooladres)
- Cold storage (mining-sleutel gescheiden van ploteigenaarschap)
- Multi-party mining (gedeelde infrastructuur)

### Toewijzingsarchitectuur

**Alleen-OP_RETURN-ontwerp:**
- Toewijzingen opgeslagen in OP_RETURN-uitvoer (geen UTXO)
- Geen bestedingsvereisten (geen dust, geen kosten voor houden)
- Bijgehouden in CCoinsViewCache uitgebreide status
- Geactiveerd na vertragingsperiode (standaard: 30 blokken; 4 op regtest)

**Toewijzingsstatussen:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Geen toewijzing bestaat
    ASSIGNING = 1,   // Toewijzing wacht op activering (vertragingsperiode)
    ASSIGNED = 2,    // Toewijzing actief, forgen toegestaan
    REVOKING = 3,    // Intrekking wachtend (vertragingsperiode, nog actief)
    REVOKED = 4      // Intrekking voltooid, toewijzing niet langer actief
};
```

### Toewijzingen maken

**Transactieformaat:**
```cpp
Transaction {
    inputs: [...]  // minstens één P2WPKH-invoer vanaf het plotadres (bewijst eigenaarschap)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // één push van 44 bytes (ASSIGNMENT_MARKER)
    ]
}
```

**Validatieregels:**
1. Invoer moet ondertekend zijn door ploteigenaar (bewijst eigenaarschap): een P2WPKH-invoer vanaf het plotadres, ondertekend met gewone SIGHASH_ALL
2. OP_RETURN bevat geldige toewijzingsgegevens
3. Plot moet UNASSIGNED of REVOKED zijn
4. Geen dubbele wachtende toewijzingen in mempool, en maximaal één toewijzing per plot in een blok
5. Minimale transactiekosten betaald

**Activering:**
- Toewijzing wordt ASSIGNING op bevestigingshoogte
- Wordt ASSIGNED na vertragingsperiode (4 blokken regtest, 30 blokken mainnet)
- Vertraging voorkomt snelle hertoewijzingen tijdens blokraces

**Implementatie:** `src/pocx/assignments/opcodes.h`, validatie in ConnectBlock

### Toewijzingen intrekken

**Transactieformaat:**
```cpp
Transaction {
    inputs: [...]  // minstens één P2WPKH-invoer vanaf het plotadres (bewijst eigenaarschap)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // één push van 24 bytes (REVOCATION_MARKER)
    ]
}
```

**Validatieregels:**
1. Hetzelfde eigenaarschapsbewijs als bij toewijzingen
2. Plot moet ASSIGNED zijn (fout: `"cannot-revoke-inactive"`); een toewijzing die zich nog in haar activeringsvertraging bevindt, kan niet worden ingetrokken
3. Maximaal één intrekking per plot in een blok, en niet in hetzelfde blok als een toewijzing voor dat plot

**Effect:**
- Status gaat over naar REVOKING
- Na `nForgingRevocationDelay` blokken (720 mainnet, 8 regtest) volgt de overgang naar REVOKED
- Ploteigenaar kan weer forgen zodra de intrekking van kracht is
- Kan daarna nieuwe toewijzing maken

### Toewijzingsvalidatie tijdens mining

**Bepaling effectieve ondertekenaar:**
```cpp
// In submit_nonce-validatie
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// In blok forgen
coinbase_script = P2WPKH(effective_signer);  // Beloning gaat standaard hierheen

// In blokhandtekening
signature = effective_signer_key.SignCompact(hash);  // Moet ondertekenen met effectieve ondertekenaar
```

**Blokvalidatie:**
```cpp
// In VerifyPoCXBlockCompactSignature (uitgebreid)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Belangrijke eigenschappen:**
- Bewijs bevat altijd het oorspronkelijke plotadres
- Handtekening moet van effectieve ondertekenaar zijn
- Coinbase betaalt standaard de effectieve ondertekenaar (optionele `coinbase_outputs`-verdeling, restant naar effectieve ondertekenaar; niet door consensus afgedwongen)
- Validatie gebruikt toewijzingsstatus op blokhoogte

---

## Netwerkpropagatie

### Blokaankondiging

**Standaard Bitcoin P2P-protocol:**
1. Geforged blok ingediend via `ProcessNewBlock()`
2. Blok gevalideerd en toegevoegd aan keten
3. Netwerknotificatie: `m_options.signals->BlockConnected()`
4. P2P-laag zendt blok uit naar peers

**Implementatie:** Standaard Bitcoin Core net_processing

### Blokrelay

**Compacte blokken (BIP 152):**
- Gebruikt voor efficiënte blokpropagatie
- Alleen transactie-ID's initieel verzonden
- Peers vragen ontbrekende transacties op

**Volledige blokrelay:**
- Terugval wanneer compacte blokken falen
- Volledige blokgegevens verzonden

### Ketenherschikkingen

**Reorg-afhandeling:**
```cpp
// In forger-werkthread
if (current_tip_hash != stored_tip_hash) {
    // Ketenherschikking gedetecteerd
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Blockchain-niveau:**
- Standaard Bitcoin Core reorg-afhandeling
- Beste keten bepaald door chainwork
- Losgekoppelde blokken terug naar mempool

---

## Technische details

### Deadlock-preventie

**ABBA-deadlock-patroon (voorkomen):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Oplossing:**
1. **submit_nonce:** `cs_main` tweemaal kort genomen, nooit vastgehouden tijdens bewijsvalidatie
   - `GetNewBlockContext()` handelt locking intern af
   - Tweede korte acquisitie voor het opzoeken van de toewijzing
   - Alle validatie vóór forger-indiening

2. **Forger:** Wachtrij-gebaseerde architectuur
   - Enkele werkthread (gejoind bij afsluiten)
   - Verse context bij elke toegang
   - `cs_main` alleen genomen voor korte tip-opvragingen, nooit terwijl `cs_wallet` wordt vastgehouden

3. **Walletcontroles:** Uitgevoerd vóór dure operaties
   - Vroege afwijzing als geen sleutel beschikbaar
   - Gescheiden van blockchain-statustoegang

### Prestatie-optimalisaties

**Fast-fail validatie:**
```
1. Formaatcontroles (onmiddellijk)
2. Contextvalidatie (lichtgewicht)
3. Walletverificatie (lokaal)
4. Bewijsvalidatie (dure SIMD)
```

**Enkele contextophaling:**
- Eén `GetNewBlockContext()`-aanroep per indiening
- Cache resultaten voor meerdere controles
- Nog een korte cs_main-acquisitie (opzoeken van de toewijzing in de RPC, tip-tijd in de forger)

**Wachtrij-efficiëntie:**
- Lichtgewicht indieningsstructuur
- Geen base_target/deadline in wachtrij (vers herberekend)
- Minimale geheugenvoetafdruk

### Verouderingsafhandeling

**"Simpel" forger-ontwerp:**
- Geen event-abonnementen op de validatie-interface (de enige hook is de defensive-forge-callback die vanuit headervalidatie wordt aangeroepen)
- Luie validatie wanneer nodig
- Stille verwijdering van verouderde indieningen

**Voordelen:**
- Eenvoudige architectuur
- Geen complexe synchronisatie
- Robuust tegen randgevallen

**Randgevallen afgehandeld:**
- Tip-hashwijzigingen (nieuw blok, nieuwe hoogte, nieuwe generatiehandtekening) → verwijder
- Base target-wijzigingen → herbereken deadline
- Reorgs → reset forging-status

### Cryptografische details

**Generatiehandtekening:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Blokhandtekening-hash:**
```cpp
// Gebruikt HashWriter (dubbele SHA256) met Bitcoin-serialisatie (strings met lengteprefix)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // dubbele SHA256
```

**Compact handtekeningformaat:**
- 65 bytes: [recovery_id][r][s]
- Staat publieke sleutelherstel toe
- Gebruikt voor ruimte-efficiëntie

**Account-ID:**
- 20-byte HASH160 van gecomprimeerde publieke sleutel
- Dezelfde 20-byte sleutelhash als een P2WPKH-witnessprogramma; PoCX accepteert uitsluitend P2WPKH-adressen (bech32)

### Bekende beperkingen

1. Geen prestatiemetrieken (indieningssnelheden, deadline-distributies)
2. Geen gedetailleerde foutcategorisatie voor miners
3. Beperkte forger-statusbevraging (huidige deadline, wachtrijdiepte)

---

## Codereferenties

**Kernimplementaties:**
- RPC-interface: `src/pocx/rpc/mining.cpp`
- Forger-wachtrij: `src/pocx/mining/scheduler.cpp`
- Bewijsvalidatie: `src/pocx/consensus/proof.cpp`
- Handtekeningvalidatie: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Blokvalidatie: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Toewijzingslogica: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Contextbeheer: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Gegevensstructuren:**
- Blokformaat: `src/primitives/block.h`
- Consensusparameters: `src/consensus/params.h`
- Toewijzingsbijhouding: `src/coins.h` (CCoinsViewCache-extensies)

---

## Bijlage: Algoritmespecificaties

### Time Bending-formule

**Wiskundige definitie:**
```
raw_deadline = quality / base_target  (raw)

time_bended_deadline = scale * (raw_deadline)^(1/3)

waarbij:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementatie:**
- Fixed-point rekenkunde (Q42-formaat)
- Alleen-integer kubuswortelberekening
- Geoptimaliseerd voor 256-bit rekenkunde

### Kwaliteitsberekening

**Proces:**
1. Leid de scoop-index (0–4095) af uit de generatiehandtekening en de hoogte
2. Verkrijg die scoop van de nonce op het geclaimde schaalniveau: een miner leest hem uit het plot, een validator genereert hem opnieuw (XOR van 2^niveau basis-nonces)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Het resultaat is de kwaliteit (lager is beter)

**Schaling:**
- Niveau X0: POC2-basislijn (theoretisch)
- Niveau X1: XOR-transpose-basislijn
- Niveau Xn: 2^(n-1) × X1-werk ingebed
- Hogere schaling = meer plotgeneratiewerk

### Base target-aanpassing

**Aanpassing elk blok:**
1. Bereken voortschrijdend gemiddelde van recente base targets
2. Bereken werkelijke tijdsduur vs. doeltijdsduur voor rollend venster
3. Pas base target proportioneel aan
4. Begrens om extreme schommelingen te voorkomen

**Formule:**
```
avg_base_target = moving_average(recent base targets)

// Hybride correctie: kloktijd gecorrigeerd met de gebogen deadlines
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target van elk blok in het venster (de ruwe, niet-gebogen deadline)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // nooit eenvoudiger dan genesis
new_base_target = max(new_base_target, 1)
```

Het blok na genesis gebruikt de genesis-base target ongewijzigd.

---

*Deze documentatie weerspiegelt de PoCX-consensusimplementatie per v31.3.1-pocx (december 2026).*

---

[← Vorige: Plotformaat](2-plot-format.md) | [📘 Inhoudsopgave](index.md) | [Volgende: Forging-toewijzingen →](4-forging-assignments.md)
