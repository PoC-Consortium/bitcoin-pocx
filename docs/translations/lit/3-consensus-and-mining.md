[← Ankstesnis: Ploto formatas](2-plot-format.md) | [📘 Turinys](index.md) | [Toliau: Kalimo priskyrimai →](4-forging-assignments.md)

---

# 3 skyrius: Bitcoin-PoCX konsensusas ir kasimo procesas

Išsami PoCX (Proof of Capacity neXt generation) konsensuso mechanizmo ir kasimo proceso, integruoto į Bitcoin Core, techninė specifikacija.

---

## Turinys

1. [Apžvalga](#apžvalga)
2. [Konsensuso architektūra](#konsensuso-architektūra)
3. [Kasimo procesas](#kasimo-procesas)
4. [Bloko validacija](#bloko-validacija)
5. [Priskyrimo sistema](#priskyrimo-sistema)
6. [Tinklo sklaida](#tinklo-sklaida)
7. [Techninės detalės](#techninės-detalės)
8. [Priedas: Algoritmų specifikacijos](#priedas-algoritmų-specifikacijos)

---

## Apžvalga

Bitcoin-PoCX įgyvendina grynąjį Proof of Capacity konsensuso mechanizmą kaip visišką Bitcoin Proof of Work pakaitą. Tai nauja grandinė be atgalinio suderinamumo reikalavimų.

**Pagrindinės savybės:**
- **Energijos efektyvumas:** Kasimas naudoja iš anksto sugeneruotus ploto failus vietoj skaičiavimo maišymo
- **Laiko lenkimo terminai:** Pasiskirstymo transformacija (eksponentinis→Weibull, formos parametras k=3) sumažina bloko laiko dispersiją ir išlaiko 120 sekundžių vidurkį
- **Priskyrimo palaikymas:** Ploto savininkai gali deleguoti kalimo teises kitiems adresams
- **Natūrali C++ integracija:** Kriptografiniai algoritmai įgyvendinti C++ konsensuso validacijai

**Kasimo srautas:**
```
Išorinis kasėjas → get_mining_info → Skaičiuoti Nonce → submit_nonce →
Kalėjo eilė → Termino laukimas → Bloko kalimas → Tinklo sklaida →
Bloko validacija → Grandinės išplėtimas
```

---

## Konsensuso architektūra

### Bloko struktūra

PoCX blokai išplečia Bitcoin bloko struktūrą papildomais konsensuso laukais:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Ploto sėkla (32 baitai)
    std::array<uint8_t, 20> account_id;       // Ploto adresas (20 baitų hash160)
    uint32_t compression;                     // Mastelio lygis; turi patekti į bloko aukščio [min, tikslinis] intervalą (šiuo metu 1-2, daugiausia 7)
    uint64_t nonce;                           // Kasimo nonce (64 bitai)
    uint64_t quality;                         // Deklaruota kokybė (PoC maišos išvestis)
};

class CBlockHeader {
    // Standartiniai Bitcoin laukai
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX konsensuso laukai (pakeičia nBits ir nNonce)
    int nHeight;                              // Bloko aukštis (be konteksto validacija)
    uint256 generationSignature;              // Generavimo parašas (kasimo entropija)
    uint64_t nBaseTarget;                     // Sudėtingumo parametras (atvirkštinis sudėtingumas)
    PoCXProof pocxProof;                      // Kasimo įrodymas

    // Bloko parašo laukai
    std::array<uint8_t, 33> vchPubKey;        // Suspaustas viešasis raktas (33 baitai)
    std::array<uint8_t, 65> vchSignature;     // Kompaktiškas parašas (65 baitai)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transakcijos
};
```

**Pastaba:** Parašas (`vchSignature`) neįtrauktas į bloko maišos skaičiavimą, kad būtų išvengta kintamumo.

**Įgyvendinimas:** `src/primitives/block.h`

### Generavimo parašas

Generavimo parašas sukuria kasimo entropiją ir apsaugo nuo išankstinio skaičiavimo atakų.

**Skaičiavimas:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Pradinis blokas:** Naudoja užkoduotą pradinį generavimo parašą

**Įgyvendinimas:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (iškviečiama iš `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Bazinis tikslas (sudėtingumas)

Bazinis tikslas yra sudėtingumo atvirkštinė reikšmė - didesnės reikšmės reiškia lengvesnį kasimą.

**Koregavimo algoritmas:**
- Tikslinis bloko laikas: 120 sekundžių (visuose tinkluose)
- Koregavimo intervalas: Kiekvienas blokas
- Naudoja paskutinių bazinių tikslų slenkantį vidurkį
- Apribota, kad būtų išvengta ekstremalių sudėtingumo šuolių

**Įgyvendinimas:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (apskaičiuojama `src/node/blockstorage.cpp`, kai sukuriamas bloko indekso įrašas, ir išsaugoma podėlyje kaip `CBlockIndex::nNextBaseTarget`); lango dydis nurodytas `src/consensus/params.h`

### Mastelio lygiai

PoCX palaiko keičiamą darbo įrodymą ploto failuose per mastelio lygius (Xn).

Kode, RPC laukuose ir klaidų pavadinimuose mastelio lygis vadinamas *compression* (suspaudimas): `compression`, `minimum_compression_level`, `nPoCXMinCompression`. Abu žodžiai reiškia tą patį.

**Dinaminės ribos:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimalus priimamas lygis
    uint32_t nPoCXTargetCompression;  // Rekomenduojamas lygis
};
```

**Mastelio didinimo grafikas:**
- Per pusėjimus 1, 3, 7, 15 ir 31 (maždaug 4, 12, 28, 60 ir 124 metais) minimalus ir tikslinis lygis padidėja po 1
- Išlaiko saugumo ribą tarp ploto kūrimo ir paieškos kaštų
- Maksimalus mastelio lygis: 7 (tikslinis = min + 1, o min neviršija 6)

**Įgyvendinimas:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Kasimo procesas

### 1. Kasimo informacijos gavimas

**RPC komanda:** `get_mining_info`

**Procesas:**
1. Iškviesti `GetNewBlockContext(chainman)` dabartinei blockchain būsenai gauti
2. Apskaičiuoti dinamines suspaudimo ribas dabartiniam aukščiui
3. Grąžinti kasimo parametrus

**Atsakymas:**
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

Parodyti tik PoCX specifiniai laukai. Atsakyme taip pat yra standartiniai `getmininginfo` laukai: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` ir, pasirinktinai, `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Įgyvendinimas:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Pastabos:**
- `cs_main` laikomas viso iškvietimo metu
- `target_quality` visada yra uint64 maksimumas (nenaudojamas)
- `block_hash` yra viršūnės maiša; ji turi būti pakartota `submit_nonce` iškvietime ir yra pasenimo indikatorius

### 2. Išorinis kasimas

**Išorinio kasėjo atsakomybės:**
1. Skaityti ploto failus iš disko
2. Apskaičiuoti scoop pagal generavimo parašą ir aukštį
3. Rasti nonce su geriausiu terminu
4. Pateikti mazgui per `submit_nonce`

**Ploto failo formatas:**
- Paremtas POC2 formatu (Burstcoin)
- Patobulintas saugumo pataisymais ir keičiamumo patobulinimais

**Kasėjo įgyvendinimas:** Išorinis (pvz., paremtas Scavenger)

### 3. Nonce pateikimas ir validacija

**RPC komanda:** `submit_nonce`

**Parametrai:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (neprivaloma)
```

- `raw_quality` yra tik informacinė: mazgas kokybę perskaičiuoja pats ir pateiktos reikšmės nenaudoja
- `coinbase_outputs` yra neprivalomas baseino išmokų paskirstymas - `{address, amount_sat}` masyvas

**Rezultatas:** `{ "raw_quality": ..., "poc_time": ... }` (apskaičiuota kokybė ir laiko lenktas kalimo laikas sekundėmis)

**Validacijos srautas (optimizuota tvarka):**

#### 1 žingsnis: Greita formato validacija
```cpp
// Paskyros ID: 40 šešioliktainių simbolių = 20 baitų
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Sėkla: 64 šešioliktainių simbolių = 32 baitai
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### 2 žingsnis: Konteksto gavimas
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Grąžina: height, generation_signature, base_target, block_hash
```

**Užrakinimas:** `cs_main` trumpam paimamas gaunant kontekstą ir tikrinant piniginę

#### 3 žingsnis: Konteksto validacija
```cpp
// Aukščio tikrinimas
if (height != context.height) reject;

// Bloko maišos tikrinimas
if (block_hash != context.block_hash) reject;

// Generavimo parašo tikrinimas
if (submitted_gen_sig != context.generation_signature) reject;

// Bazinio tikslo tikrinimas
if (base_target != context.base_target) reject;
```

#### 4 žingsnis: Piniginės verifikacija
```cpp
// Nustatyti efektyvųjį pasirašytoją (atsižvelgiant į priskyrimus)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Kiekvienoje įkeltoje piniginėje ieškoti efektyviojo pasirašytojo privataus rakto
// haveAccountKey() grąžina Available, Locked arba Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Priskyrimo palaikymas:** Ploto savininkas gali priskirti kalimo teises kitam adresui. Piniginė turi turėti raktą efektyviajam pasirašytojui, nebūtinai ploto savininkui. Pakanka vienos piniginės su prieinamu raktu; apie užrakintą piniginę pranešama atskirai, kad operatorius galėtų ją atrakinti.

#### 5 žingsnis: Suspaudimo validacija
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### 6 žingsnis: Įrodymo validacija
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 baitų
    block_height,
    nonce,
    seed,                // 32 baitai
    compression,
    &result             // Išvestis: kokybė
);
```

**Algoritmas:**
1. Dekoduoti generavimo parašą iš šešioliktainės
2. Apskaičiuoti kokybę nurodytame suspaudimo lygyje
3. Apskaičiuoti neapdorotą terminą = quality / base_target (slenksčio tikrinimo nėra)
4. Grąžinti neapdorotą kokybės reikšmę

**Įgyvendinimas:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### 7 žingsnis: Laiko lenkimo skaičiavimas
```cpp
// Neapdorotas sudėtingumo koreguotas terminas (sekundėmis)
uint64_t raw_deadline = quality / base_target;

// Laiko lenktas terminas (sekundėmis), grąžinamas kasėjui kaip poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Laiko lenkimo formulė:**
```
Y = scale * (X^(1/3))
kur:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Paskirtis:** Transformuoja eksponentinį į Weibull (formos parametras k=3) pasiskirstymą. Labai geri sprendimai kalami vėliau (tinklas turi laiko nuskaityti savo diskus), o blogi sprendimai - anksčiau. Tai sutrumpina ilgus blokus ir išlaiko 120 sekundžių vidurkį.

**Įgyvendinimas:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### 8 žingsnis: Kalėjo pateikimas
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // vienintelis pasenimo indikatorius
    coinbase_outputs  // neprivalomas baseino išmokų paskirstymas (tuščias = viena išvestis)
);
```

**Eilės pagrįstas dizainas:**
- Pateikimas pridedamas į eilę (atmetamas, jei eilė pilna - `MAX_QUEUE_SIZE` = 1000, klaida `"Submission queue is full, please try again later"`)
- RPC grąžina iš karto
- Darbuotojo gija apdoroja asinchroniškai

**Įgyvendinimas:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Kalėjo eilės apdorojimas

**Architektūra:**
- Viena pastovi darbuotojo gija
- FIFO pateikimo eilė
- Kalimo būseną saugo `m_forging_mutex` (ją rašo darbuotojo gija, o skaito iš validacijos iškviečiama gynybinio kalimo atgalinio iškvietimo funkcija)
- `cs_main` paimamas tik trumpam ir niekada nelaikomas laukiant

**Darbuotojo gijos pagrindinis ciklas:**
```cpp
while (!shutdown) {
    // 1. Gynybinio kalimo užklausa (aukščiausias prioritetas)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Tikrinti eilėje esančius pateikimus
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Laukti termino arba naujo pateikimo
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // pabunda bent kas 30 sekundžių
    }
}
```

**Gynybinis kalimas:** Kai gaunamas konkuruojantis blokas tai pačiai viršūnei, validacija per užregistruotą atgalinio iškvietimo funkciją iškviečia `TryDefensiveForge()`. Jei vietinio sprendimo kokybė geresnė (mažesnė), darbuotojo gija nukala bloką iš karto, nelaukdama savo termino, o gaunamas blokas atmetamas su `"pocx-defensive-forge"`. Žr. [5 skyrius: Laiko sinchronizacija ir saugumas](5-timing-security.md#gynybinio-kalimo-mechanizmas).

**ProcessSubmission logika:**
```
1. Gauti šviežią kontekstą: GetNewBlockContext(*chainman)

2. Pasenimo tikrinimas (tylus atmetimas):
   - block_hash neatitikimas → atmesti (apima aukštį, gen_sig ir reorganizacijas)

3. Apskaičiuoti laiko lenktą terminą:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Kokybės palyginimas (mažesnė = geresnė):
   - Jei quality >= current_best tai pačiai viršūnei → atmesti

5. Atnaujinti kalimo būseną:
   - Nutraukti esamą kalimą (jei rastas geresnis)
   - Saugoti: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Apskaičiuoti: forge_time = tip_block_time + deadline
   - Saugoti viršūnės maišą reorg aptikimui
```

**Įgyvendinimas:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Termino laukimas ir bloko kalimas

**WaitForDeadlineOrNewSubmission:**

**Laukimo sąlygos:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Kai terminas pasiektas - šviežio konteksto validacija:**
```
1. Gauti dabartinį kontekstą: GetNewBlockContext(*chainman)

2. Viršūnės maišos validacija (apima aukštį, gen_sig ir reorganizacijas):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Bazinio tikslo ribinis atvejis:
   if (forging_base_target != current_base_target) {
       // Perskaičiuoti terminą su nauju baziniu tikslu
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Laukti vėl
   }

4. Viskas galioja → ForgeBlock()
```

**ForgeBlock procesas:**

```
1. Nustatyti efektyvųjį pasirašytoją (priskyrimo palaikymas):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Sukurti coinbase scenarijų:
   coinbase_script = P2WPKH(effective_signer);  // Moka efektyviajam pasirašytojui

3. Sukurti bloko šabloną:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Neprivalomas baseino išmokų paskirstymas:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // likutis efektyviajam pasirašytojui

5. Pridėti PoCX įrodymą:
   block.pocxProof.account_id = plot_address;    // Originalus ploto adresas
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Perskaičiuoti merkle šaknį:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Tik gynybinio kalimo atveju: nTime pastumiamas į priekį iki pradinio termino (prieš pasirašant)

8. Pasirašyti bloką (wallet->signPoCXBlock):
   // Naudoti efektyviojo pasirašytojo raktą (gali skirtis nuo ploto savininko)
   block.vchPubKey = effective_signer_pubkey;    // nustatomas pirmiausia, nes bloko maiša jį apima
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Pateikti grandinei:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Rezultato tvarkymas:
   if (accepted) {
       log_success();
       reset_forging_state();  // Paruošta kitam blokui
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Įgyvendinimas:**
- Orkestravimas: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- 1-6 žingsniai: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Pasirašymas: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Pagrindiniai projektavimo sprendimai:**
- Coinbase pagal numatytuosius nustatymus moka efektyviajam pasirašytojui (viena išvestis, gerbia priskyrimus); neprivalomas `coinbase_outputs` paskirstymas apmoka išvardytas išvestis, o likutį siunčia efektyviajam pasirašytojui. Coinbase gavėjo konsensusas netikrina
- Įrodymas turi originalų ploto adresą (validacijai)
- Parašas nuo efektyviojo pasirašytojo rakto (nuosavybės įrodymas)
- Šablono kūrimas automatiškai įtraukia mempool transakcijas

---

## Bloko validacija

### Gaunamo bloko validacijos srautas

Kai blokas gaunamas iš tinklo arba pateikiamas lokaliai, jis pereina validaciją keliais etapais:

### 1 etapas: Antraštės validacija (CheckBlockHeader)

**Be konteksto validacija:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX validacija (kai ENABLE_POCX apibrėžta, fCheckPOW nustatyta ir aukštis > 0):**

1. **Parašo validacija**: Patikrinti bloko parašą per `VerifyPoCXBlockCompactSignature()` (klaida: `"bad-pocx-sig"`)
2. **Suspaudimo intervalo tikrinimas**: Patikrinti, kad `compression` patenka į `GetPoCXCompressionBounds()` ribas (klaida: `"bad-pocx-compression"`)
3. **Talpos įrodymas**: Pilna PoC įrodymo validacija per `ValidateProofOfCapacity()` (klaida: `"bad-pocx-proof"`)
4. **Kokybės atitikimas**: Pateikta kokybė turi sutapti su apskaičiuota kokybe (klaida: `"bad-pocx-quality-mismatch"`)

3 ir 4 žingsniai praleidžiami, kai nustatyta `skip_pocx_proof`, t. y. kai antraštės įrodymas jau buvo validuotas (paketinė validacija antraščių sinchronizavimo metu, `src/pocx/consensus/batch_validation.cpp`). Regtest tinkle vietoj jų priimamas deterministinis sintetinis įrodymas (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Įgyvendinimas:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### 2 etapas: Bloko validacija (CheckBlock)

**Validuoja:**
- Merkle šaknies teisingumą
- Transakcijų galiojimą
- Coinbase reikalavimus
- Bloko dydžio ribas
- Standartines Bitcoin konsensuso taisykles

**Įgyvendinimas:** `src/validation.cpp:CheckBlock()`

### 3 etapas: Kontekstinė antraštės validacija (ContextualCheckBlockHeader)

**PoCX specifinė validacija:**

```cpp
#ifdef ENABLE_POCX
    // 1 žingsnis: Validuoti bloko aukštį
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // 2 žingsnis: Validuoti generavimo parašą
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // 3 žingsnis: Validuoti bazinį tikslą
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // 4 žingsnis: Laiko žyma ne per toli ateityje (MAX_FUTURE_BLOCK_TIME = 15 sekundžių)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // 5 žingsnis: Laiko žyma neina atgal
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // 6 žingsnis: Patikrinti termino laiką (laiko lenktas terminas <= praėjęs laikas)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // 7 žingsnis: Gynybinis kalimas (ne galiojimo taisyklė, mazgas nebaudžiamas)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Validacijos žingsniai:**
1. **Aukštis:** Turi būti ankstesnis aukštis + 1
2. **Generavimo parašas:** Turi sutapti su reikšme, apskaičiuota iš ankstesnio bloko
3. **Bazinis tikslas:** Turi sutapti su iš anksto apskaičiuota ankstesnio bloko reikšme
4. **Ateities riba:** Laiko žyma gali lenkti vietinį laikrodį ne daugiau kaip 15 sekundžių
5. **Monotoniškas laikas:** Laiko žyma negali būti ankstesnė už ankstesnio bloko laiko žymą
6. **Termino laikas:** Laiko lenktas terminas turi būti ≤ praėjusio laiko
7. **Gynybinis kalimas:** Blokas atmetamas, jei vietinis kalėjas tai pačiai viršūnei turi geresnį sprendimą (žr. [5 skyrių](5-timing-security.md#gynybinio-kalimo-mechanizmas))

**Įgyvendinimas:** `src/validation.cpp:ContextualCheckBlockHeader()`

### 4 etapas: Bloko prijungimas (ConnectBlock)

**Pilna kontekstinė validacija:**

```cpp
#ifdef ENABLE_POCX
    // Išplėstinė parašo validacija su priskyrimo palaikymu
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Išplėstinė parašo validacija:**
1. Atlikti bazinę parašo validaciją
2. Išgauti paskyros ID iš atkurto pubkey
3. Gauti efektyvųjį pasirašytoją ploto adresui: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Patikrinti, kad pubkey paskyra atitinka efektyvųjį pasirašytoją

**Priskyrimo logika:**
```cpp
// Gryna funkcija: iškvietėjas gauna priskyrimą per
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) ir perduoda jį kaip argumentą
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Grąžinti priskirtą pasirašytoją
    }

    return plotAddress;  // Nėra priskyrimo - ploto savininkas pasirašo
}
```

**Įgyvendinimas:**
- Prijungimas: `src/validation.cpp:ConnectBlock()`
- Išplėstinė validacija: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Priskyrimo logika: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### 5 etapas: Grandinės aktyvacija

**ProcessNewBlock srautas:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validuoti ir saugoti į diską
    2. ActivateBestChain → Atnaujinti grandinės viršūnę jei tai geriausia grandinė
    3. Informuoti tinklą apie naują bloką
```

**Įgyvendinimas:** `src/validation.cpp:ProcessNewBlock()`

### Validacijos santrauka

**Pilnas validacijos kelias:**
```
Gauti bloką
    ↓
CheckBlockHeader (parašas, suspaudimas, PoC įrodymas, kokybės atitikimas)
    ↓
CheckBlock (transakcijos, merkle)
    ↓
ContextualCheckBlockHeader (aukštis, gen sig, bazinis tikslas, terminas)
    ↓
ConnectBlock (išplėstinis parašas su priskyrimais, būsenos perėjimai)
    ↓
ActivateBestChain (reorg tvarkymas, grandinės išplėtimas)
    ↓
Tinklo sklaida
```

---

## Priskyrimo sistema

### Apžvalga

Priskyrimai leidžia ploto savininkams deleguoti kalimo teises kitiems adresams, išlaikant ploto nuosavybę.

**Naudojimo atvejai:**
- Baseinų kasimas (plotai priskirti baseino adresui)
- Šaltoji saugykla (kasimo raktas atskirtas nuo ploto nuosavybės)
- Daugiašalis kasimas (bendra infrastruktūra)

### Priskyrimo architektūra

**Tik OP_RETURN dizainas:**
- Priskyrimai saugomi OP_RETURN išvestyse (ne UTXO)
- Nėra išleidimo reikalavimų (nėra dulkių, nėra mokesčių už laikymą)
- Sekamas CCoinsViewCache išplėstoje būsenoje
- Aktyvuojamas po atidėjimo periodo (numatytas: 30 blokų; 4 regtest tinkle)

**Priskyrimo būsenos:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Nėra priskyrimo
    ASSIGNING = 1,   // Priskyrimas laukia aktyvacijos (atidėjimo periodas)
    ASSIGNED = 2,    // Priskyrimas aktyvus, kalimas leidžiamas
    REVOKING = 3,    // Atšaukimas laukia (atidėjimo periodas, vis dar aktyvus)
    REVOKED = 4      // Atšaukimas užbaigtas, priskyrimas nebegalioja
};
```

### Priskyrimo kūrimas

**Transakcijos formatas:**
```cpp
Transaction {
    inputs: [...]  // bent viena P2WPKH įvestis iš ploto adreso (įrodo nuosavybę)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // vienas 44 baitų push (ASSIGNMENT_MARKER)
    ]
}
```

**Validacijos taisyklės:**
1. Įvestis turi būti pasirašyta ploto savininko (įrodo nuosavybę): P2WPKH įvestis iš ploto adreso, pasirašyta paprastu SIGHASH_ALL
2. OP_RETURN turi galiojančius priskyrimo duomenis
3. Plotas turi būti UNASSIGNED arba REVOKED
4. Jokių dubliuotų laukiančių priskyrimų mempool ir ne daugiau kaip vienas priskyrimas vienam plotui bloke
5. Sumokėtas minimalus transakcijos mokestis

**Aktyvacija:**
- Priskyrimas tampa ASSIGNING patvirtinimo aukštyje
- Tampa ASSIGNED po atidėjimo periodo (4 blokai regtest, 30 blokų pagrindiniame tinkle)
- Atidėjimas apsaugo nuo greitų perpriskyrimų blokų lenktynių metu

**Įgyvendinimas:** `src/pocx/assignments/opcodes.h`, validacija ConnectBlock

### Priskyrimo atšaukimas

**Transakcijos formatas:**
```cpp
Transaction {
    inputs: [...]  // bent viena P2WPKH įvestis iš ploto adreso (įrodo nuosavybę)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // vienas 24 baitų push (REVOCATION_MARKER)
    ]
}
```

**Validacijos taisyklės:**
1. Toks pat nuosavybės įrodymas kaip ir priskyrimams
2. Plotas turi būti ASSIGNED (klaida: `"cannot-revoke-inactive"`); priskyrimo, kurio aktyvacijos atidėjimas dar nesibaigė, atšaukti negalima
3. Ne daugiau kaip vienas atšaukimas vienam plotui bloke ir ne tame pačiame bloke kaip to ploto priskyrimas

**Poveikis:**
- Būsena pereina į REVOKING
- Po `nForgingRevocationDelay` blokų (720 pagrindiniame tinkle, 8 regtest) pereina į REVOKED
- Ploto savininkas vėl gali kalti, kai atšaukimas įsigalioja
- Po to galima sukurti naują priskyrimą

### Priskyrimo validacija kasimo metu

**Efektyviojo pasirašytojo nustatymas:**
```cpp
// submit_nonce validacijoje
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Bloko kalime
coinbase_script = P2WPKH(effective_signer);  // Pagal numatytuosius nustatymus atlyginimas eina čia

// Bloko parašo
signature = effective_signer_key.SignCompact(hash);  // Turi pasirašyti efektyviuoju pasirašytoju
```

**Bloko validacija:**
```cpp
// VerifyPoCXBlockCompactSignature (išplėstinė)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Pagrindinės savybės:**
- Įrodymas visada turi originalų ploto adresą
- Parašas turi būti nuo efektyviojo pasirašytojo
- Coinbase pagal numatytuosius nustatymus moka efektyviajam pasirašytojui (neprivalomas `coinbase_outputs` paskirstymas, likutis efektyviajam pasirašytojui; konsensusas to netikrina)
- Validacija naudoja priskyrimo būseną bloko aukštyje

---

## Tinklo sklaida

### Bloko paskelbimas

**Standartinis Bitcoin P2P protokolas:**
1. Nukaltas blokas pateiktas per `ProcessNewBlock()`
2. Blokas validuotas ir pridėtas į grandinę
3. Tinklo pranešimas: `m_options.signals->BlockConnected()`
4. P2P sluoksnis transliuoja bloką kolegoms

**Įgyvendinimas:** Standartinis Bitcoin Core net_processing

### Bloko perdavimas

**Kompaktiški blokai (BIP 152):**
- Naudojami efektyviam bloko sklaidai
- Iš pradžių siunčiami tik transakcijų ID
- Kolegos prašo trūkstamų transakcijų

**Pilno bloko perdavimas:**
- Atsarginis variantas kai kompaktiški blokai nepavyksta
- Perduodami pilni bloko duomenys

### Grandinės reorganizacijos

**Reorg tvarkymas:**
```cpp
// Kalėjo darbuotojo gijoje
if (current_tip_hash != stored_tip_hash) {
    // Aptikta grandinės reorganizacija
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Blockchain lygyje:**
- Standartinis Bitcoin Core reorg tvarkymas
- Geriausia grandinė nustatoma pagal chainwork
- Atjungti blokai grąžinami į mempool

---

## Techninės detalės

### Aklavietės prevencija

**ABBA aklavietės šablonas (išvengta):**
```
Gija A: cs_main → cs_wallet
Gija B: cs_wallet → cs_main
```

**Sprendimas:**
1. **submit_nonce:** `cs_main` trumpam paimamas du kartus ir niekada nelaikomas įrodymo validacijos metu
   - `GetNewBlockContext()` tvarko užrakinimą viduje
   - Antras trumpas paėmimas priskyrimo paieškai
   - Visa validacija prieš kalėjo pateikimą

2. **Kalėjas:** Eilės pagrįsta architektūra
   - Viena darbuotojo gija (sujungiama išsijungiant)
   - Šviežias kontekstas kiekvienai prieigai
   - `cs_main` paimamas tik trumpoms viršūnės užklausoms ir niekada, kol laikomas `cs_wallet`

3. **Piniginės tikrinimai:** Atliekami prieš brangias operacijas
   - Ankstyvasis atmetimas jei nėra rakto
   - Atskirta nuo blockchain būsenos prieigos

### Našumo optimizacijos

**Greito atmetimo validacija:**
```
1. Formato tikrinimai (iš karto)
2. Konteksto validacija (lengvasvorė)
3. Piniginės verifikacija (lokalinė)
4. Įrodymo validacija (brangi SIMD)
```

**Vienas konteksto gavimas:**
- Vienas `GetNewBlockContext()` iškvietimas kiekvienam pateikimui
- Rezultatų podėlis keliems tikrinimams
- Dar vienas trumpas cs_main paėmimas (priskyrimo paieška RPC, viršūnės laikas kalėjuje)

**Eilės efektyvumas:**
- Lengvasvorė pateikimo struktūra
- Jokio base_target/deadline eilėje (perskaičiuojama šviežiai)
- Minimalus atminties pėdsakas

### Pasenimo tvarkymas

**"Paprastas" kalėjo dizainas:**
- Jokių validacijos sąsajos įvykių prenumeratų (vienintelis kabliukas - gynybinio kalimo atgalinio iškvietimo funkcija, iškviečiama iš antraštės validacijos)
- Tingus validavimas kai reikia
- Tylus pasenusių pateikimų atmetimas

**Privalumai:**
- Paprasta architektūra
- Jokios sudėtingos sinchronizacijos
- Atsparus ribiniams atvejams

**Tvarkomi ribiniai atvejai:**
- Viršūnės maišos pasikeitimai (naujas blokas, naujas aukštis, naujas generavimo parašas) → atmesti
- Bazinio tikslo pasikeitimai → perskaičiuoti terminą
- Reorganizacijos → atstatyti kalimo būseną

### Kriptografinės detalės

**Generavimo parašas:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Bloko parašo maiša:**
```cpp
// Naudoja HashWriter (dvigubas SHA256) su Bitcoin serializacija (eilutės su ilgio prefiksu)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // dvigubas SHA256
```

**Kompaktiško parašo formatas:**
- 65 baitai: [recovery_id][r][s]
- Leidžia viešojo rakto atkūrimą
- Naudojamas vietos efektyvumui

**Paskyros ID:**
- 20 baitų HASH160 suspausto viešojo rakto
- Ta pati 20 baitų rakto maiša kaip P2WPKH liudytojo programoje; PoCX priima tik P2WPKH (bech32) adresus

### Žinomi apribojimai

1. Jokių našumo metrikų (pateikimo dažniai, terminų pasiskirstymai)
2. Jokios detalios klaidų kategorizacijos kasėjams
3. Ribota kalėjo būsenos užklausa (dabartinis terminas, eilės gylis)

---

## Kodo nuorodos

**Pagrindiniai įgyvendinimai:**
- RPC sąsaja: `src/pocx/rpc/mining.cpp`
- Kalėjo eilė: `src/pocx/mining/scheduler.cpp`
- Įrodymo validacija: `src/pocx/consensus/proof.cpp`
- Parašo validacija: `src/pocx/consensus/signature.cpp`
- Laiko lenkimas: `src/pocx/algorithms/time_bending.cpp`
- Bloko validacija: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Priskyrimo logika: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Konteksto valdymas: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Duomenų struktūros:**
- Bloko formatas: `src/primitives/block.h`
- Konsensuso parametrai: `src/consensus/params.h`
- Priskyrimo sekimas: `src/coins.h` (CCoinsViewCache išplėtimai)

---

## Priedas: Algoritmų specifikacijos

### Laiko lenkimo formulė

**Matematinis apibrėžimas:**
```
raw_deadline = quality / base_target  (neapdorotas)

time_bended_deadline = scale * (raw_deadline)^(1/3)

kur:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Įgyvendinimas:**
- Fiksuoto taško aritmetika (Q42 formatas)
- Tik sveikųjų skaičių kubinės šaknies skaičiavimas
- Optimizuota 256 bitų aritmetikai

### Kokybės skaičiavimas

**Procesas:**
1. Išvesti scoop indeksą (0–4095) iš generavimo parašo ir aukščio
2. Gauti tą nonce scoop deklaruotame mastelio lygyje: kasėjas jį perskaito iš ploto, validatorius sugeneruoja iš naujo (2^lygis bazinių nonce XOR)
3. Maišyti: `Shabal256Lite(scoop_data, generation_signature)`
4. Rezultatas yra kokybė (mažesnė yra geresnė)

**Mastelio keitimas:**
- Lygis X0: POC2 bazinė linija (teorinis)
- Lygis X1: XOR-transpozicijos bazinė linija
- Lygis Xn: 2^(n-1) × X1 darbas įterptas
- Aukštesnis mastelis = daugiau ploto generavimo darbo

### Bazinio tikslo koregavimas

**Kiekvieno bloko koregavimas:**
1. Apskaičiuoti paskutinių bazinių tikslų slenkantį vidurkį
2. Apskaičiuoti faktinį laiko tarpą prieš tikslinį slenkančio lango laiko tarpą
3. Koreguoti bazinį tikslą proporcingai
4. Apriboti, kad būtų išvengta ekstremalių šuolių

**Formulė:**
```
avg_base_target = moving_average(recent base targets)

// Hibridinė korekcija: sieninio laikrodžio laikas, pakoreguotas lenktais terminais
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = kiekvieno lango bloko quality / base_target (jo neapdorotas, nelenktas terminas)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // niekada lengviau nei pradiniame bloke
new_base_target = max(new_base_target, 1)
```

Blokas, einantis iškart po pradinio bloko, naudoja nepakeistą pradinio bloko bazinį tikslą.

---

*Ši dokumentacija atspindi PoCX konsensuso įgyvendinimą pagal versiją v31.3.1-pocx (2026 m. gruodis).*

---

[← Ankstesnis: Ploto formatas](2-plot-format.md) | [📘 Turinys](index.md) | [Toliau: Kalimo priskyrimai →](4-forging-assignments.md)
