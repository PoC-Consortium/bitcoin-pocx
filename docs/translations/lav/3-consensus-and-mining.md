[← Iepriekšējā: Plota formāts](2-plot-format.md) | [📘 Satura rādītājs](index.md) | [Nākamā: Kalšanas piešķīrumi →](4-forging-assignments.md)

---

# 3. nodaļa: Bitcoin-PoCX konsensa un rakšanas process

Pilnīga PoCX (jaunās paaudzes ietilpības pierādījums) konsensa mehānisma un rakšanas procesa tehniskā specifikācija, kas integrēta Bitcoin Core.

---

## Satura rādītājs

1. [Pārskats](#pārskats)
2. [Konsensa arhitektūra](#konsensa-arhitektūra)
3. [Rakšanas process](#rakšanas-process)
4. [Bloku validācija](#bloku-validācija)
5. [Piešķīrumu sistēma](#piešķīrumu-sistēma)
6. [Tīkla izplatīšana](#tīkla-izplatīšana)
7. [Tehniskās detaļas](#tehniskās-detaļas)
8. [Pielikums: Algoritmu specifikācijas](#pielikums-algoritmu-specifikācijas)

---

## Pārskats

Bitcoin-PoCX implementē tīru ietilpības pierādījuma konsensa mehānismu kā pilnīgu Bitcoin darba pierādījuma aizstājēju. Šī ir jauna ķēde bez atpakaļejošas saderības prasībām.

**Galvenās īpašības:**
- **Energoefektīvs:** Rakšana izmanto iepriekš ģenerētus plotfailus, nevis skaitļošanas jaukšanu
- **Liektie termiņi (Time Bending):** Sadalījuma transformācija (eksponenciālais→Weibull, forma k=3) samazina bloku laika dispersiju, saglabājot 120 sekunžu vidējo
- **Piešķīrumu atbalsts:** Plotu īpašnieki var deleģēt kalšanas tiesības citām adresēm
- **Vietēja C++ integrācija:** Kriptogrāfiskie algoritmi implementēti C++ konsensa validācijai

**Rakšanas plūsma:**
```
Ārējais racējs → get_mining_info → Aprēķināt nonci → submit_nonce →
Kalšanas rinda → Termiņa gaidīšana → Bloka kalšana → Tīkla izplatīšana →
Bloka validācija → Ķēdes paplašināšana
```

---

## Konsensa arhitektūra

### Bloka struktūra

PoCX bloki paplašina Bitcoin bloka struktūru ar papildu konsensa laukiem:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plota sēkla (32 baiti)
    std::array<uint8_t, 20> account_id;       // Plota adrese (20 baitu hash160)
    uint32_t compression;                     // Mērogošanas līmenis; jābūt bloka augstumam noteiktajās robežās [min, mērķis] (šobrīd 1-2, ne vairāk kā 7)
    uint64_t nonce;                           // Rakšanas nonce (64 biti)
    uint64_t quality;                         // Deklarētā kvalitāte (PoC jaucējvērtības izvade)
};

class CBlockHeader {
    // Standarta Bitcoin lauki
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX konsensa lauki (aizstāj nBits un nNonce)
    int nHeight;                              // Bloka augstums (konteksta brīva validācija)
    uint256 generationSignature;              // Ģenerēšanas paraksts (rakšanas entropija)
    uint64_t nBaseTarget;                     // Grūtības parametrs (apgrieztā grūtība)
    PoCXProof pocxProof;                      // Rakšanas pierādījums

    // Bloka paraksta lauki
    std::array<uint8_t, 33> vchPubKey;        // Kompresēta publiskā atslēga (33 baiti)
    std::array<uint8_t, 65> vchSignature;     // Kompakts paraksts (65 baiti)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Darījumi
};
```

**Piezīme:** Paraksts (`vchSignature`) ir izslēgts no bloka jaucējvērtības aprēķina, lai novērstu maināmību.

**Implementācija:** `src/primitives/block.h`

### Ģenerēšanas paraksts

Ģenerēšanas paraksts rada rakšanas entropiju un novērš iepriekšaprēķina uzbrukumus.

**Aprēķins:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Ģenēzes bloks:** Izmanto cieti kodētu sākotnējo ģenerēšanas parakstu

**Implementācija:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (izsaukts no `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Bāzes mērķis (grūtība)

Bāzes mērķis ir grūtības apgrieztā vērtība — augstākas vērtības nozīmē vieglāku rakšanu.

**Pielāgošanas algoritms:**
- Mērķa bloka laiks: 120 sekundes (visi tīkli)
- Pielāgošanas intervāls: Katru bloku
- Izmanto neseno bāzes mērķu mainīgo vidējo
- Ierobežots, lai novērstu ekstrēmas grūtības svārstības

**Implementācija:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (aprēķināts `src/node/blockstorage.cpp`, kad tiek izveidots bloka indeksa ieraksts, un kešots kā `CBlockIndex::nNextBaseTarget`); loga izmērs atrodas `src/consensus/params.h`

### Mērogošanas līmeņi

PoCX atbalsta mērogojamu darba pierādījumu plotfailos caur mērogošanas līmeņiem (Xn).

Kodā, RPC laukos un kļūdu nosaukumos mērogošanas līmeni sauc par *compression* (kompresija; `compression`, `minimum_compression_level`, `nPoCXMinCompression`). Abi vārdi nozīmē vienu un to pašu.

**Dinamiskas robežas:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimālais pieņemtais līmenis
    uint32_t nPoCXTargetCompression;  // Ieteicamais līmenis
};
```

**Mērogošanas palielināšanas grafiks:**
- 1., 3., 7., 15. un 31. halvingā (aptuveni 4., 12., 28., 60. un 124. gadā) minimālais un mērķa līmenis katrs palielinās par 1
- Uztur drošības rezervi starp plotu izveides un meklēšanas izmaksām
- Maksimālais mērogošanas līmenis: 7 (mērķis = min + 1, kur min nepārsniedz 6)

**Implementācija:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Rakšanas process

### 1. Rakšanas informācijas iegūšana

**RPC komanda:** `get_mining_info`

**Process:**
1. Izsaukt `GetNewBlockContext(chainman)`, lai iegūtu pašreizējo blokķēdes stāvokli
2. Aprēķināt dinamiskas kompresijas robežas pašreizējam augstumam
3. Atgriezt rakšanas parametrus

**Atbilde:**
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

Parādīti tikai PoCX specifiskie lauki. Atbilde satur arī standarta `getmininginfo` laukus: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` un neobligāti `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementācija:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Piezīmes:**
- `cs_main` tiek turēts visu izsaukuma laiku
- `target_quality` vienmēr ir uint64 maksimālā vērtība (netiek izmantots)
- `block_hash` ir virsotnes jaucējvērtība; tā jāatkārto `submit_nonce` izsaukumā un kalpo kā novecojušuma indikators

### 2. Ārējā rakšana

**Ārējā racēja pienākumi:**
1. Lasīt plotfailus no diska
2. Aprēķināt scoopu, balstoties uz ģenerēšanas parakstu un augstumu
3. Atrast nonci ar labāko termiņu
4. Iesniegt mezglam caur `submit_nonce`

**Plotfaila formāts:**
- Balstīts uz POC2 formātu (Burstcoin)
- Uzlabots ar drošības labojumiem un mērogojamības uzlabojumiem

**Racēju implementācija:** Ārēja (piem., balstīta uz Scavenger)

### 3. Nonces iesniegšana un validācija

**RPC komanda:** `submit_nonce`

**Parametri:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (neobligāti)
```

- `raw_quality` ir informatīvs: mezgls kvalitāti pārrēķina pats un iesniegto vērtību neizmanto
- `coinbase_outputs` ir neobligāts pūla izmaksu sadalījums — masīvs ar `{address, amount_sat}`

**Rezultāts:** `{ "raw_quality": ..., "poc_time": ... }` (aprēķinātā kvalitāte un liektais kalšanas laiks sekundēs)

**Validācijas plūsma (optimizēta secība):**

#### 1. solis: Ātrā formāta validācija
```cpp
// Konta ID: 40 heksadecimālie simboli = 20 baiti
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Sēkla: 64 heksadecimālie simboli = 32 baiti
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### 2. solis: Konteksta iegūšana
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Atgriež: height, generation_signature, base_target, block_hash
```

**Bloķēšana:** `cs_main` tiek īslaicīgi iegūts konteksta iegūšanas un maciņa verifikācijas laikā

#### 3. solis: Konteksta validācija
```cpp
// Augstuma pārbaude
if (height != context.height) reject;

// Bloka jaucējvērtības pārbaude
if (block_hash != context.block_hash) reject;

// Ģenerēšanas paraksta pārbaude
if (submitted_gen_sig != context.generation_signature) reject;

// Bāzes mērķa pārbaude
if (base_target != context.base_target) reject;
```

#### 4. solis: Maciņa verifikācija
```cpp
// Noteikt efektīvo parakstītāju (ņemot vērā piešķīrumus)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Pārbaudīt katrā ielādētajā maciņā, vai tajā ir efektīvā parakstītāja privātā atslēga
// haveAccountKey() atgriež Available, Locked vai Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Piešķīrumu atbalsts:** Plota īpašnieks var piešķirt kalšanas tiesības citai adresei. Maciņam jābūt atslēgai efektīvajam parakstītājam, ne obligāti plota īpašniekam. Pietiek ar vienu maciņu, kurā atslēga ir pieejama; bloķēts maciņš tiek ziņots atsevišķi, lai operators varētu to atbloķēt.

#### 5. solis: Kompresijas validācija
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### 6. solis: Pierādījuma validācija
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 baiti
    block_height,
    nonce,
    seed,                // 32 baiti
    compression,
    &result             // Izvade: kvalitāte
);
```

**Algoritms:**
1. Dekodēt ģenerēšanas parakstu no heksadecimālā
2. Aprēķināt kvalitāti norādītajā kompresijas līmenī
3. Aprēķināt neapstrādāto termiņu = quality / base_target (bez sliekšņa pārbaudes)
4. Atgriezt neapstrādātu kvalitātes vērtību

**Implementācija:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### 7. solis: Time Bending aprēķins
```cpp
// Neapstrādāts grūtībai pielāgots termiņš (sekundēs)
uint64_t raw_deadline = quality / base_target;

// Liektais termiņš (sekundēs), ko racējam atgriež kā poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Time Bending formula:**
```
Y = scale * (X^(1/3))
kur:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Mērķis:** Transformē eksponenciālo uz Weibull (forma k=3) sadalījumu. Ļoti labi risinājumi tiek kalti vēlāk (tīklam ir laiks skenēt savus diskus), bet slikti risinājumi — ātrāk. Tas saīsina garus blokus, saglabājot 120 sekunžu vidējo.

**Implementācija:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### 8. solis: Kalšanas iesniegšana
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // vienīgais novecojušuma indikators
    coinbase_outputs  // neobligāts pūla izmaksu sadalījums (tukšs = viena izvade)
);
```

**Rindas balstīts dizains:**
- Iesniegums pievienots rindai (noraidīts, ja rinda ir pilna — `MAX_QUEUE_SIZE` = 1000, kļūda `"Submission queue is full, please try again later"`)
- RPC atgriežas nekavējoties
- Darba pavediens apstrādā asinhroni

**Implementācija:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Kalšanas rindas apstrāde

**Arhitektūra:**
- Viens pastāvīgs darba pavediens
- FIFO iesniegumu rinda
- Kalšanas stāvokli aizsargā `m_forging_mutex` (raksta darba pavediens, lasa aizsardzības kalšanas atzvans no validācijas)
- `cs_main` tiek iegūts tikai īslaicīgi un nekad netiek turēts gaidīšanas laikā

**Darba pavediena galvenā cilpa:**
```cpp
while (!shutdown) {
    // 1. Aizsardzības kalšanas pieprasījums (augstākā prioritāte)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Pārbaudīt rindā esošos iesniegumus
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Gaidīt termiņu vai jaunu iesniegumu
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // pamostas vismaz ik pēc 30 sekundēm
    }
}
```

**Aizsardzības kalšana:** Kad pienāk konkurējošs bloks tai pašai virsotnei, validācija caur reģistrētu atzvanu izsauc `TryDefensiveForge()`. Ja lokālajam risinājumam ir labāka (zemāka) kvalitāte, darba pavediens kaļ nekavējoties, negaidot savu termiņu, un ienākošais bloks tiek noraidīts ar `"pocx-defensive-forge"`. Skatiet [5. nodaļu: Laika sinhronizācija un drošība](5-timing-security.md#aizsardzības-kalšanas-mehānisms).

**ProcessSubmission loģika:**
```
1. Iegūt svaigu kontekstu: GetNewBlockContext(*chainman)

2. Novecojušuma pārbaude (klusa atmešana):
   - block_hash nesakritība → atmest (aptver augstumu, gen_sig un reorganizācijas)

3. Aprēķināt liekto termiņu:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Kvalitātes salīdzināšana (zemāka = labāka):
   - Ja quality >= current_best tai pašai virsotnei → atmest

5. Atjaunināt kalšanas stāvokli:
   - Atcelt esošo kalšanu (ja atrasts labāks)
   - Saglabāt: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Aprēķināt: forge_time = tip_block_time + deadline
   - Saglabāt virsotnes jaucējvērtību reorganizāciju noteikšanai
```

**Implementācija:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Termiņa gaidīšana un bloka kalšana

**WaitForDeadlineOrNewSubmission:**

**Gaidīšanas nosacījumi:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Kad termiņš sasniegts - svaiga konteksta validācija:**
```
1. Iegūt pašreizējo kontekstu: GetNewBlockContext(*chainman)

2. Virsotnes jaucējvērtības validācija (aptver augstumu, gen_sig un reorganizācijas):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Bāzes mērķa robežgadījums:
   if (forging_base_target != current_base_target) {
       // Pārrēķināt termiņu ar jauno bāzes mērķi
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Gaidīt vēlreiz
   }

4. Viss derīgs → ForgeBlock()
```

**ForgeBlock process:**

```
1. Noteikt efektīvo parakstītāju (piešķīrumu atbalsts):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Izveidot coinbase skriptu:
   coinbase_script = P2WPKH(effective_signer);  // Maksā efektīvajam parakstītājam

3. Izveidot bloka veidni:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Neobligāts pūla izmaksu sadalījums:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // atlikums efektīvajam parakstītājam

5. Pievienot PoCX pierādījumu:
   block.pocxProof.account_id = plot_address;    // Oriģinālā plota adrese
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Pārrēķināt merkle sakni:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Tikai aizsardzības kalšanā: pārbīdīt nTime uz priekšu līdz sākotnējam termiņam (pirms parakstīšanas)

8. Parakstīt bloku (wallet->signPoCXBlock):
   // Izmantot efektīvā parakstītāja atslēgu (var atšķirties no plota īpašnieka)
   block.vchPubKey = effective_signer_pubkey;    // iestatīts vispirms, bloka jaucējvērtība to aptver
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Iesniegt ķēdei:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Rezultāta apstrāde:
   if (accepted) {
       log_success();
       reset_forging_state();  // Gatavs nākamajam blokam
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementācija:**
- Orķestrēšana: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- 1.–6. solis: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Parakstīšana: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Galvenie dizaina lēmumi:**
- Coinbase pēc noklusējuma maksā efektīvajam parakstītājam (viena izvade, respektē piešķīrumus); neobligāts `coinbase_outputs` sadalījums maksā uzskaitītajām izvadēm un atlikumu nosūta efektīvajam parakstītājam. Coinbase saņēmējs konsensa līmenī netiek pārbaudīts
- Pierādījums satur oriģinālo plota adresi (validācijai)
- Paraksts no efektīvā parakstītāja atslēgas (īpašumtiesību pierādījums)
- Veidnes izveidē automātiski iekļauj mempool darījumus

---

## Bloku validācija

### Ienākošā bloka validācijas plūsma

Kad bloks tiek saņemts no tīkla vai iesniegts lokāli, tas iziet validāciju vairākos posmos:

### 1. posms: Galvenes validācija (CheckBlockHeader)

**Konteksta brīva validācija:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX validācija (kad definēts ENABLE_POCX, iestatīts fCheckPOW un augstums > 0):**

1. **Paraksta validācija**: Verificēt bloka parakstu ar `VerifyPoCXBlockCompactSignature()` (kļūda: `"bad-pocx-sig"`)
2. **Kompresijas diapazona pārbaude**: Verificēt, ka `compression` ir robežās, ko atgriež `GetPoCXCompressionBounds()` (kļūda: `"bad-pocx-compression"`)
3. **Ietilpības pierādījums**: Pilna PoC pierādījuma validācija ar `ValidateProofOfCapacity()` (kļūda: `"bad-pocx-proof"`)
4. **Kvalitātes atbilstība**: Iesniegtajai kvalitātei jāsakrīt ar aprēķināto kvalitāti (kļūda: `"bad-pocx-quality-mismatch"`)

3. un 4. solis tiek izlaists, ja ir iestatīts `skip_pocx_proof`, t. i., galvenes pierādījums jau ir validēts (pakešu validācija galveņu sinhronizācijas laikā, `src/pocx/consensus/batch_validation.cpp`). Regtest tīklā to vietā tiek pieņemts deterministisks sintētisks pierādījums (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementācija:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### 2. posms: Bloka validācija (CheckBlock)

**Validē:**
- Merkle saknes pareizību
- Darījumu derīgumu
- Coinbase prasības
- Bloka izmēra ierobežojumus
- Standarta Bitcoin konsensa noteikumus

**Implementācija:** `src/validation.cpp:CheckBlock()`

### 3. posms: Kontekstuāla galvenes validācija (ContextualCheckBlockHeader)

**PoCX specifiska validācija:**

```cpp
#ifdef ENABLE_POCX
    // 1. solis: Validēt bloka augstumu
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // 2. solis: Validēt ģenerēšanas parakstu
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // 3. solis: Validēt bāzes mērķi
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // 4. solis: Laika zīmogs nav pārāk tālu nākotnē (MAX_FUTURE_BLOCK_TIME = 15 sekundes)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // 5. solis: Laika zīmogs neiet atpakaļ
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // 6. solis: Verificēt termiņa laiku (liektais termiņš <= pagājušais laiks)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // 7. solis: Aizsardzības kalšana (nav derīguma noteikums, vienaudzis netiek sodīts)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Validācijas soļi:**
1. **Augstums:** Jābūt iepriekšējam augstumam + 1
2. **Ģenerēšanas paraksts:** Jāsakrīt ar vērtību, kas aprēķināta no iepriekšējā bloka
3. **Bāzes mērķis:** Jāsakrīt ar iepriekš aprēķināto vērtību no iepriekšējā bloka
4. **Nākotnes ierobežojums:** Laika zīmogs ne vairāk kā 15 sekundes priekšā lokālajam pulkstenim
5. **Monotons laiks:** Laika zīmogs nav agrāks par iepriekšējā bloka laika zīmogu
6. **Termiņa laiks:** Liektajam termiņam jābūt ≤ pagājušajam laikam
7. **Aizsardzības kalšana:** Bloks tiek noraidīts, ja lokālajam kalšanas plānotājam ir labāks risinājums tai pašai virsotnei (skatiet [5. nodaļu](5-timing-security.md#aizsardzības-kalšanas-mehānisms))

**Implementācija:** `src/validation.cpp:ContextualCheckBlockHeader()`

### 4. posms: Bloka savienošana (ConnectBlock)

**Pilna kontekstuāla validācija:**

```cpp
#ifdef ENABLE_POCX
    // Paplašināta paraksta validācija ar piešķīrumu atbalstu
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Paplašināta paraksta validācija:**
1. Veikt pamata paraksta validāciju
2. Iegūt konta ID no atgūtās publiskās atslēgas
3. Iegūt efektīvo parakstītāju plota adresei: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verificēt, ka publiskās atslēgas konts sakrīt ar efektīvo parakstītāju

**Piešķīrumu loģika:**
```cpp
// Tīra funkcija: izsaucējs noskaidro piešķīrumu ar
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) un nodod to šeit
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Atgriezt piešķirto parakstītāju
    }

    return plotAddress;  // Nav piešķīruma - plota īpašnieks paraksta
}
```

**Implementācija:**
- Savienošana: `src/validation.cpp:ConnectBlock()`
- Paplašināta validācija: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Piešķīrumu loģika: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### 5. posms: Ķēdes aktivizācija

**ProcessNewBlock plūsma:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validēt un saglabāt diskā
    2. ActivateBestChain → Atjaunināt ķēdes virsotni, ja šī ir labākā ķēde
    3. Paziņot tīklam par jauno bloku
```

**Implementācija:** `src/validation.cpp:ProcessNewBlock()`

### Validācijas kopsavilkums

**Pilns validācijas ceļš:**
```
Saņemt bloku
    ↓
CheckBlockHeader (paraksts, kompresija, PoC pierādījums, kvalitātes atbilstība)
    ↓
CheckBlock (darījumi, merkle)
    ↓
ContextualCheckBlockHeader (augstums, ģen. paraksts, bāzes mērķis, termiņš)
    ↓
ConnectBlock (paplašināts paraksts ar piešķīrumiem, stāvokļa pārejas)
    ↓
ActivateBestChain (reorganizāciju apstrāde, ķēdes paplašināšana)
    ↓
Tīkla izplatīšana
```

---

## Piešķīrumu sistēma

### Pārskats

Piešķīrumi ļauj plotu īpašniekiem deleģēt kalšanas tiesības citām adresēm, saglabājot plotu īpašumtiesības.

**Lietošanas gadījumi:**
- Pūla rakšana (ploti piešķir pūla adresei)
- Aukstā glabāšana (rakšanas atslēga atdalīta no plotu īpašumtiesībām)
- Daudzpušu rakšana (dalīta infrastruktūra)

### Piešķīrumu arhitektūra

**Tikai OP_RETURN dizains:**
- Piešķīrumi glabāti OP_RETURN izvadēs (nav UTXO)
- Nav tēriņu prasību (nav putekļu, nav maksu turēšanai)
- Izsekoti CCoinsViewCache paplašinātajā stāvoklī
- Aktivizēti pēc aizkaves perioda (noklusējums: 30 bloki; 4 regtest)

**Piešķīrumu stāvokļi:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Piešķīrums neeksistē
    ASSIGNING = 1,   // Piešķīrums gaida aktivizāciju (aizkaves periods)
    ASSIGNED = 2,    // Piešķīrums aktīvs, kalšana atļauta
    REVOKING = 3,    // Atsaukšana gaida (aizkaves periods, joprojām aktīvs)
    REVOKED = 4      // Atsaukšana pabeigta, piešķīrums vairs nav aktīvs
};
```

### Piešķīrumu izveidošana

**Darījuma formāts:**
```cpp
Transaction {
    inputs: [...]  // vismaz viena P2WPKH ievade no plota adreses (pierāda īpašumtiesības)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // viens 44 baitu push (ASSIGNMENT_MARKER)
    ]
}
```

**Validācijas noteikumi:**
1. Ievadei jābūt parakstītai ar plota īpašnieku (pierāda īpašumtiesības): P2WPKH ievade no plota adreses, parakstīta ar vienkāršu SIGHASH_ALL
2. OP_RETURN satur derīgus piešķīruma datus
3. Plotam jābūt UNASSIGNED vai REVOKED
4. Nav dublikātu gaida piešķīrumu mempool, un ne vairāk kā viens piešķīrums uz plotu blokā
5. Samaksāta minimālā darījuma maksa

**Aktivizācija:**
- Piešķīrums kļūst ASSIGNING apstiprinājuma augstumā
- Kļūst ASSIGNED pēc aizkaves perioda (4 bloki regtest, 30 bloki mainnet)
- Aizkave novērš ātru pārpiešķiršanu bloku sacensību laikā

**Implementācija:** `src/pocx/assignments/opcodes.h`, validācija ConnectBlock

### Piešķīrumu atsaukšana

**Darījuma formāts:**
```cpp
Transaction {
    inputs: [...]  // vismaz viena P2WPKH ievade no plota adreses (pierāda īpašumtiesības)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // viens 24 baitu push (REVOCATION_MARKER)
    ]
}
```

**Validācijas noteikumi:**
1. Tāds pats īpašumtiesību pierādījums kā piešķīrumiem
2. Plotam jābūt ASSIGNED (kļūda: `"cannot-revoke-inactive"`); piešķīrumu, kas vēl atrodas aktivizācijas aizkaves periodā, nevar atsaukt
3. Ne vairāk kā viena atsaukšana uz plotu blokā, un ne tajā pašā blokā, kurā ir piešķīrums šim plotam

**Efekts:**
- Stāvoklis pāriet uz REVOKING
- Pēc `nForgingRevocationDelay` blokiem (720 mainnet, 8 regtest) pāriet uz REVOKED
- Plota īpašnieks var atkal kalt, kad atsaukšana stājusies spēkā
- Pēc tam var izveidot jaunu piešķīrumu

### Piešķīrumu validācija rakšanas laikā

**Efektīvā parakstītāja noteikšana:**
```cpp
// submit_nonce validācijā
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Bloka kalšanā
coinbase_script = P2WPKH(effective_signer);  // Atlīdzība pēc noklusējuma iet šeit

// Bloka parakstā
signature = effective_signer_key.SignCompact(hash);  // Jāparaksta ar efektīvo parakstītāju
```

**Bloka validācija:**
```cpp
// VerifyPoCXBlockCompactSignature (paplašinātajā)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Galvenās īpašības:**
- Pierādījums vienmēr satur oriģinālo plota adresi
- Parakstam jābūt no efektīvā parakstītāja
- Coinbase pēc noklusējuma maksā efektīvajam parakstītājam (neobligāts `coinbase_outputs` sadalījums, atlikums efektīvajam parakstītājam; konsensa līmenī netiek pārbaudīts)
- Validācija izmanto piešķīruma stāvokli bloka augstumā

---

## Tīkla izplatīšana

### Bloka paziņošana

**Standarta Bitcoin P2P protokols:**
1. Kalts bloks iesniegts caur `ProcessNewBlock()`
2. Bloks validēts un pievienots ķēdei
3. Tīkla paziņojums: `m_options.signals->BlockConnected()`
4. P2P slānis pārraida bloku vienaudžiem

**Implementācija:** Standarta Bitcoin Core net_processing

### Bloku retranslācija

**Kompaktie bloki (BIP 152):**
- Izmantoti efektīvai bloku izplatīšanai
- Sākotnēji nosūtīti tikai darījumu ID
- Vienaudži pieprasa trūkstošos darījumus

**Pilna bloka retranslācija:**
- Rezerves variants, kad kompaktie bloki neizdodas
- Pilni bloka dati tiek pārsūtīti

### Ķēdes reorganizācijas

**Reorganizāciju apstrāde:**
```cpp
// Kalšanas darba pavedienā
if (current_tip_hash != stored_tip_hash) {
    // Ķēdes reorganizācija noteikta
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Blokķēdes līmenī:**
- Standarta Bitcoin Core reorganizāciju apstrāde
- Labākā ķēde noteikta pēc ķēdes darba
- Atvienotie bloki atgriezti mempool

---

## Tehniskās detaļas

### Strupceļu novēršana

**ABBA strupceļa modelis (novērsts):**
```
Pavediens A: cs_main → cs_wallet
Pavediens B: cs_wallet → cs_main
```

**Risinājums:**
1. **submit_nonce:** `cs_main` tiek īslaicīgi iegūts divas reizes un nekad netiek turēts pierādījuma validācijas laikā
   - `GetNewBlockContext()` apstrādā bloķēšanu iekšēji
   - Otra īsa iegūšana piešķīruma uzmeklēšanai
   - Visa validācija pirms kalšanas iesniegšanas

2. **Kalšana:** Rindas balstīta arhitektūra
   - Viens darba pavediens (izslēgšanas laikā tiek sagaidīta tā pabeigšana ar join)
   - Svaigs konteksts katrā piekļuvē
   - `cs_main` tiek iegūts tikai īsiem virsotnes vaicājumiem, nekad neturot `cs_wallet`

3. **Maciņa pārbaudes:** Veiktas pirms dārgām operācijām
   - Agrīna noraidīšana, ja nav pieejama atslēga
   - Atdalīts no blokķēdes stāvokļa piekļuves

### Veiktspējas optimizācijas

**Ātrās neveiksmes validācija:**
```
1. Formāta pārbaudes (tūlītējas)
2. Konteksta validācija (viegla)
3. Maciņa verifikācija (lokāla)
4. Pierādījuma validācija (dārga SIMD)
```

**Viena konteksta ielāde:**
- Viens `GetNewBlockContext()` izsaukums uz iesniegumu
- Rezultātu kešošana vairākām pārbaudēm
- Vēl viena īsa cs_main iegūšana (piešķīruma uzmeklēšana RPC, virsotnes laiks kalšanā)

**Rindas efektivitāte:**
- Viegla iesnieguma struktūra
- Nav base_target/deadline rindā (pārrēķināts svaigi)
- Minimāls atmiņas pēdas nospiedums

### Novecojušuma apstrāde

**"Vienkāršais" kalšanas dizains:**
- Nav validācijas saskarnes notikumu abonementu (vienīgais āķis ir aizsardzības kalšanas atzvans, ko izsauc galvenes validācija)
- Slinka validācija, kad nepieciešams
- Klusa novecojušu iesniegumu atmešana

**Ieguvumi:**
- Vienkārša arhitektūra
- Nav sarežģītas sinhronizācijas
- Izturīgs pret robežgadījumiem

**Apstrādātie robežgadījumi:**
- Virsotnes jaucējvērtības izmaiņas (jauns bloks, jauns augstums, jauns ģenerēšanas paraksts) → atmest
- Bāzes mērķa izmaiņas → pārrēķināt termiņu
- Reorganizācijas → atiestatīt kalšanas stāvokli

### Kriptogrāfiskās detaļas

**Ģenerēšanas paraksts:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Bloka paraksta jaucējvērtība:**
```cpp
// Izmanto HashWriter (dubultais SHA256) ar Bitcoin serializāciju (virknes ar garuma prefiksu)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // dubultais SHA256
```

**Kompakta paraksta formāts:**
- 65 baiti: [recovery_id][r][s]
- Ļauj publiskās atslēgas atgūšanu
- Izmantots vietas efektivitātei

**Konta ID:**
- 20 baitu HASH160 no kompresētās publiskās atslēgas
- Tā pati 20 baitu atslēgas jaucējvērtība, kas P2WPKH liecības programmā; PoCX pieņem tikai P2WPKH (bech32) adreses

### Zināmie ierobežojumi

1. Nav veiktspējas metrikas (iesniegumu ātrumi, termiņu sadalījumi)
2. Nav detalizētas kļūdu kategorizācijas racējiem
3. Ierobežota kalšanas statusa vaicāšana (pašreizējais termiņš, rindas dziļums)

---

## Koda atsauces

**Pamata implementācijas:**
- RPC saskarne: `src/pocx/rpc/mining.cpp`
- Kalšanas rinda: `src/pocx/mining/scheduler.cpp`
- Pierādījuma validācija: `src/pocx/consensus/proof.cpp`
- Paraksta validācija: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Bloka validācija: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Piešķīrumu loģika: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Konteksta pārvaldība: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Datu struktūras:**
- Bloka formāts: `src/primitives/block.h`
- Konsensa parametri: `src/consensus/params.h`
- Piešķīrumu izsekošana: `src/coins.h` (CCoinsViewCache paplašinājumi)

---

## Pielikums: Algoritmu specifikācijas

### Time Bending formula

**Matemātiskā definīcija:**
```
raw_deadline = quality / base_target  (neapstrādāts)

time_bended_deadline = scale * (raw_deadline)^(1/3)

kur:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementācija:**
- Fiksēta punkta aritmētika (Q42 formāts)
- Tikai veselo skaitļu kubsaknes aprēķins
- Optimizēts 256 bitu aritmētikai

### Kvalitātes aprēķins

**Process:**
1. Atvasināt scoopa indeksu (0–4095) no ģenerēšanas paraksta un augstuma
2. Iegūt šo nonces scoopu deklarētajā mērogošanas līmenī: racējs to nolasa no plota, validators to ģenerē no jauna (XOR no 2^līmenis bāzes noncēm)
3. Jaukšana: `Shabal256Lite(scoop_data, generation_signature)`
4. Rezultāts ir kvalitāte (zemāka ir labāka)

**Mērogošana:**
- Līmenis X0: POC2 bāzlīnija (teorētisks)
- Līmenis X1: XOR-transpozīcijas bāzlīnija
- Līmenis Xn: 2^(n-1) × X1 darbs iegults
- Augstāka mērogošana = vairāk plotu ģenerēšanas darba

### Bāzes mērķa pielāgošana

**Pielāgošana katru bloku:**
1. Aprēķināt neseno bāzes mērķu mainīgo vidējo
2. Aprēķināt faktisko laika posmu pret mērķa laika posmu ritošā logā
3. Proporcionāli pielāgot bāzes mērķi
4. Ierobežot, lai novērstu ekstrēmas svārstības

**Formula:**
```
avg_base_target = moving_average(nesenie bāzes mērķi)

// Hibrīda korekcija: sienas pulksteņa laiks, koriģēts ar liektajiem termiņiem
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = katra loga bloka quality / base_target (tā neapstrādātais, neliektais termiņš)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // nekad nav vieglāks par ģenēzi
new_base_target = max(new_base_target, 1)
```

Blokam, kas seko ģenēzes blokam, tiek izmantots nemainīts ģenēzes bāzes mērķis.

---

*Šī dokumentācija atspoguļo PoCX konsensa implementāciju versijā v31.3.1-pocx (2026. gada decembris).*

---

[← Iepriekšējā: Plota formāts](2-plot-format.md) | [📘 Satura rādītājs](index.md) | [Nākamā: Kalšanas piešķīrumi →](4-forging-assignments.md)
