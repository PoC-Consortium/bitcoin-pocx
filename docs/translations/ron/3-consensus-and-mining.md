[← Anterior: Formatul plot](2-plot-format.md) | [📘 Cuprins](index.md) | [Următorul: Atribuiri de forjare →](4-forging-assignments.md)

---

# Capitolul 3: Procesul de consens și minerit Bitcoin-PoCX

Specificația tehnică completă a mecanismului de consens PoCX (Proof of Capacity neXt generation) și a procesului de minerit integrat în Bitcoin Core.

---

## Cuprins

1. [Prezentare generală](#prezentare-generală)
2. [Arhitectura consensului](#arhitectura-consensului)
3. [Procesul de minerit](#procesul-de-minerit)
4. [Validarea blocurilor](#validarea-blocurilor)
5. [Sistemul de atribuiri](#sistemul-de-atribuiri)
6. [Propagarea în rețea](#propagarea-în-rețea)
7. [Detalii tehnice](#detalii-tehnice)
8. [Anexă: Specificații algoritmi](#anexă-specificații-algoritmi)

---

## Prezentare generală

Bitcoin-PoCX implementează un mecanism de consens pur Proof of Capacity ca înlocuitor complet pentru Proof of Work al Bitcoin. Acesta este un lanț nou fără cerințe de compatibilitate retroactivă.

**Proprietăți cheie:**
- **Eficient energetic:** Mineritul folosește fișiere plot pre-generate în loc de hashing computațional
- **Deadline-uri Time-Bended:** Transformarea distribuției (exponențială→Weibull, parametru de formă k=3) reduce varianța timpului de bloc, păstrând media de 120 de secunde
- **Suport pentru atribuiri:** Proprietarii de plot-uri pot delega drepturile de forjare către alte adrese
- **Integrare nativă C++:** Algoritmi criptografici implementați în C++ pentru validarea consensului

**Fluxul de minerit:**
```
Miner extern → get_mining_info → Calculare nonce → submit_nonce →
Coadă forjare → Așteptare deadline → Forjare bloc → Propagare în rețea →
Validare bloc → Extindere lanț
```

---

## Arhitectura consensului

### Structura blocului

Blocurile PoCX extind structura blocului Bitcoin cu câmpuri de consens suplimentare:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed plot (32 octeți)
    std::array<uint8_t, 20> account_id;       // Adresa de plot (hash160 de 20 octeți)
    uint32_t compression;                     // Nivel de scalare; trebuie să fie în [min, țintă] pentru înălțimea blocului (în prezent 1-2, cel mult 7)
    uint64_t nonce;                           // Nonce de minerit (64 biți)
    uint64_t quality;                         // Calitate declarată (ieșirea hash-ului PoC)
};

class CBlockHeader {
    // Câmpuri standard Bitcoin
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Câmpuri de consens PoCX (înlocuiesc nBits și nNonce)
    int nHeight;                              // Înălțimea blocului (validare fără context)
    uint256 generationSignature;              // Semnătura de generare (entropie minerit)
    uint64_t nBaseTarget;                     // Parametru dificultate (dificultate inversă)
    PoCXProof pocxProof;                      // Dovada de minerit

    // Câmpuri pentru semnătura blocului
    std::array<uint8_t, 33> vchPubKey;        // Cheie publică comprimată (33 octeți)
    std::array<uint8_t, 65> vchSignature;     // Semnătură compactă (65 octeți)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Tranzacții
};
```

**Notă:** Semnătura (`vchSignature`) este exclusă din calculul hash-ului blocului pentru a preveni maleabilitatea.

**Implementare:** `src/primitives/block.h`

### Semnătura de generare

Semnătura de generare creează entropia pentru minerit și previne atacurile de precalculare.

**Calcul:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Blocul genesis:** Folosește o semnătură de generare inițială codificată static

**Implementare:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (apelat din `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Ținta de bază (Dificultatea)

Ținta de bază este inversul dificultății - valori mai mari înseamnă minerit mai ușor.

**Algoritm de ajustare:**
- Țintă timp bloc: 120 secunde (toate rețelele)
- Interval de ajustare: La fiecare bloc
- Folosește media mobilă a țintelor de bază recente
- Limitată pentru a preveni variații extreme ale dificultății

**Implementare:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (calculată în `src/node/blockstorage.cpp` la crearea unei intrări în indexul de blocuri și păstrată în cache ca `CBlockIndex::nNextBaseTarget`); dimensiunea ferestrei în `src/consensus/params.h`

### Niveluri de scalare

PoCX suportă proof-of-work scalabil în fișierele plot prin niveluri de scalare (Xn).

În cod, în câmpurile RPC și în numele erorilor, nivelul de scalare este numit *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Cei doi termeni înseamnă același lucru.

**Limite dinamice:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Nivel minim acceptat
    uint32_t nPoCXTargetCompression;  // Nivel recomandat
};
```

**Calendarul creșterii scalării:**
- La înjumătățirile 1, 3, 7, 15 și 31 (aproximativ anii 4, 12, 28, 60 și 124), nivelul minim și nivelul țintă cresc fiecare cu 1
- Menține marja de siguranță între costurile de creare și căutare a plot-urilor
- Nivel maxim de scalare: 7 (țintă = minim + 1, minimul fiind plafonat la 6)

**Implementare:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Procesul de minerit

### 1. Obținerea informațiilor de minerit

**Comandă RPC:** `get_mining_info`

**Proces:**
1. Apelează `GetNewBlockContext(chainman)` pentru a obține starea curentă a blockchain-ului
2. Calculează limitele dinamice de compresie pentru înălțimea curentă
3. Returnează parametrii de minerit

**Răspuns:**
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

Sunt afișate doar câmpurile specifice PoCX. Răspunsul conține și câmpurile standard `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` și, opțional, `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementare:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Note:**
- `cs_main` este menținut pe toată durata apelului
- `target_quality` este întotdeauna valoarea maximă uint64 (nefolosit)
- `block_hash` este hash-ul vârfului; trebuie retransmis în `submit_nonce` și este indicatorul de învechire

### 2. Mineritul extern

**Responsabilitățile minerului extern:**
1. Citește fișierele plot de pe disc
2. Calculează scoop-ul bazat pe semnătura de generare și înălțime
3. Găsește nonce-ul cu cel mai bun deadline
4. Trimite la nod prin `submit_nonce`

**Formatul fișierului plot:**
- Bazat pe formatul POC2 (Burstcoin)
- Îmbunătățit cu corecții de securitate și îmbunătățiri de scalabilitate

**Implementare miner:** Extern (ex. bazat pe Scavenger)

### 3. Trimiterea și validarea nonce-ului

**Comandă RPC:** `submit_nonce`

**Parametri:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (opțional)
```

- `raw_quality` este orientativ: nodul recalculează calitatea și nu folosește valoarea trimisă
- `coinbase_outputs` este o împărțire opțională a plăților pentru pool, un tablou de `{address, amount_sat}`

**Rezultat:** `{ "raw_quality": ..., "poc_time": ... }` (calitatea calculată și timpul de forjare time-bended în secunde)

**Fluxul de validare (ordine optimizată):**

#### Pasul 1: Validare rapidă a formatului
```cpp
// ID de cont: 40 caractere hex = 20 octeți
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 caractere hex = 32 octeți
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Pasul 2: Achiziția contextului
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Returnează: height, generation_signature, base_target, block_hash
```

**Blocare:** `cs_main` este achiziționat pentru scurt timp în timpul achiziției contextului și al verificării portofelului

#### Pasul 3: Validarea contextului
```cpp
// Verificare înălțime
if (height != context.height) reject;

// Verificare hash bloc
if (block_hash != context.block_hash) reject;

// Verificare semnătură de generare
if (submitted_gen_sig != context.generation_signature) reject;

// Verificare țintă de bază
if (base_target != context.base_target) reject;
```

#### Pasul 4: Verificarea portofelului
```cpp
// Determină semnatarul efectiv (considerând atribuirile)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Verifică fiecare portofel încărcat pentru cheia privată a semnatarului efectiv
// haveAccountKey() returnează Available, Locked sau Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Suport pentru atribuiri:** Proprietarul plot-ului poate atribui drepturile de forjare unei alte adrese. Portofelul trebuie să aibă cheia pentru semnatarul efectiv, nu neapărat proprietarul plot-ului. Un singur portofel cu o cheie disponibilă este suficient; un portofel blocat este raportat separat, astfel încât operatorul să îl poată debloca.

#### Pasul 5: Validarea compresiei
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Pasul 6: Validarea dovezii
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 octeți
    block_height,
    nonce,
    seed,                // 32 octeți
    compression,
    &result             // Ieșire: quality
);
```

**Algoritm:**
1. Decodează semnătura de generare din hex
2. Calculează calitatea la nivelul de compresie specificat
3. Calculează deadline-ul brut = quality / base_target (fără verificare de prag)
4. Returnează valoarea brută a calității

**Implementare:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Pasul 7: Calculul Time Bending
```cpp
// Deadline brut ajustat la dificultate (secunde)
uint64_t raw_deadline = quality / base_target;

// Deadline time-bended (secunde), returnat minerului ca poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Formula Time Bending:**
```
Y = scale * (X^(1/3))
unde:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Scop:** Transformă distribuția din exponențială în Weibull (parametru de formă k=3). Soluțiile foarte bune sunt forjate mai târziu (rețeaua are timp să își scaneze discurile), iar soluțiile slabe sunt forjate mai devreme. Astfel blocurile lungi sunt scurtate, iar media de 120 de secunde este păstrată.

**Implementare:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Pasul 8: Trimiterea la forger
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // singurul indicator de învechire
    coinbase_outputs  // împărțire opțională a plăților pentru pool (gol = o singură ieșire)
);
```

**Design bazat pe coadă:**
- Trimiterea este adăugată în coadă (respinsă dacă coada este plină — `MAX_QUEUE_SIZE` = 1000, eroare `"Submission queue is full, please try again later"`)
- RPC returnează imediat
- Thread-ul worker procesează asincron

**Implementare:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Procesarea cozii de forjare

**Arhitectură:**
- Un singur thread worker persistent
- Coadă de trimitere FIFO
- Stare de forjare protejată de `m_forging_mutex` (scrisă de thread-ul worker, citită de callback-ul de forjare defensivă apelat din validare)
- `cs_main` este luat doar pentru scurt timp, niciodată menținut în timpul așteptării

**Bucla principală a thread-ului worker:**
```cpp
while (!shutdown) {
    // 1. Cerere de forjare defensivă (prioritate maximă)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Verifică pentru trimiteri în coadă
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Așteaptă deadline sau trimitere nouă
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // se trezește cel puțin la fiecare 30 de secunde
    }
}
```

**Forjare defensivă:** Când sosește un bloc concurent pentru același vârf, validarea apelează `TryDefensiveForge()` printr-un callback înregistrat. Dacă soluția locală are o calitate mai bună (mai mică), worker-ul forjează imediat în loc să își aștepte deadline-ul, iar blocul primit este respins cu `"pocx-defensive-forge"`. Consultați [Capitolul 5: Sincronizare temporală și securitate](5-timing-security.md#mecanismul-de-forjare-defensivă).

**Logica ProcessSubmission:**
```
1. Obține context proaspăt: GetNewBlockContext(*chainman)

2. Verificare de învechire (respingere silențioasă):
   - Nepotrivire block_hash → respinge (acoperă înălțimea, gen_sig și reorg-urile)

3. Calculează deadline-ul time-bended:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Compararea calității (mai mic = mai bun):
   - Dacă quality >= current_best pentru același vârf → respinge

5. Actualizează starea de forjare:
   - Anulează forjarea existentă (dacă s-a găsit una mai bună)
   - Stochează: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Calculează: forge_time = tip_block_time + deadline
   - Stochează hash-ul vârfului pentru detectarea reorg-urilor
```

**Implementare:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Așteptarea deadline-ului și forjarea blocului

**WaitForDeadlineOrNewSubmission:**

**Condiții de așteptare:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Când deadline-ul este atins - validarea contextului proaspăt:**
```
1. Obține contextul curent: GetNewBlockContext(*chainman)

2. Validare hash vârf (acoperă înălțimea, gen_sig și reorg-urile):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Caz marginal țintă de bază:
   if (forging_base_target != current_base_target) {
       // Recalculează deadline-ul cu noua țintă de bază
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Așteaptă din nou
   }

4. Toate valide → ForgeBlock()
```

**Procesul ForgeBlock:**

```
1. Determină semnatarul efectiv (suport pentru atribuiri):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Creează scriptul coinbase:
   coinbase_script = P2WPKH(effective_signer);  // Plătește semnatarului efectiv

3. Creează șablonul de bloc:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Împărțire opțională a plăților pentru pool:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // restul către semnatarul efectiv

5. Adaugă dovada PoCX:
   block.pocxProof.account_id = plot_address;    // Adresa de plot originală
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Recalculează rădăcina Merkle:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Doar la forjarea defensivă: avansează nTime până la deadline-ul original (înainte de semnare)

8. Semnează blocul (wallet->signPoCXBlock):
   // Folosește cheia semnatarului efectiv (poate fi diferit de proprietarul plot-ului)
   block.vchPubKey = effective_signer_pubkey;    // setat mai întâi, hash-ul blocului îl acoperă
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Trimite la lanț:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Gestionarea rezultatului:
   if (accepted) {
       log_success();
       reset_forging_state();  // Gata pentru următorul bloc
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementare:**
- Orchestrare: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Pașii 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Semnare: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Decizii de design cheie:**
- Coinbase plătește implicit semnatarului efectiv (o singură ieșire, respectă atribuirile); o împărțire opțională `coinbase_outputs` plătește ieșirile listate și trimite restul semnatarului efectiv. Destinația coinbase nu este impusă de consens
- Dovada conține adresa de plot originală (pentru validare)
- Semnătura de la cheia semnatarului efectiv (dovada proprietății)
- Crearea șablonului include automat tranzacțiile din mempool

---

## Validarea blocurilor

### Fluxul de validare a blocurilor primite

Când un bloc este primit din rețea sau trimis local, trece prin validare în mai multe etape:

### Etapa 1: Validarea header-ului (CheckBlockHeader)

**Validare fără context:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Validare PoCX (când ENABLE_POCX este definit, fCheckPOW este setat și înălțimea > 0):**

1. **Validarea semnăturii**: Verifică semnătura blocului prin `VerifyPoCXBlockCompactSignature()` (eroare: `"bad-pocx-sig"`)
2. **Verificarea intervalului de compresie**: Verifică că `compression` se încadrează în limitele din `GetPoCXCompressionBounds()` (eroare: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Validarea completă a dovezii PoC prin `ValidateProofOfCapacity()` (eroare: `"bad-pocx-proof"`)
4. **Potrivirea calității**: Calitatea trimisă trebuie să corespundă calității calculate (eroare: `"bad-pocx-quality-mismatch"`)

Pașii 3 și 4 sunt omiși când `skip_pocx_proof` este setat, adică atunci când dovada din header a fost deja validată (validare în loturi în timpul sincronizării header-elor, `src/pocx/consensus/batch_validation.cpp`). Pe regtest, în locul lor este acceptată o dovadă sintetică deterministă (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementare:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Etapa 2: Validarea blocului (CheckBlock)

**Validează:**
- Corectitudinea rădăcinii Merkle
- Validitatea tranzacțiilor
- Cerințele coinbase
- Limitele dimensiunii blocului
- Reguli standard de consens Bitcoin

**Implementare:** `src/validation.cpp:CheckBlock()`

### Etapa 3: Validarea contextuală a header-ului (ContextualCheckBlockHeader)

**Validare specifică PoCX:**

```cpp
#ifdef ENABLE_POCX
    // Pasul 1: Validează înălțimea blocului
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Pasul 2: Validează semnătura de generare
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Pasul 3: Validează ținta de bază
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Pasul 4: Timestamp-ul nu este prea departe în viitor (MAX_FUTURE_BLOCK_TIME = 15 secunde)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Pasul 5: Timestamp-ul nu merge înapoi
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Pasul 6: Verifică sincronizarea deadline-ului (deadline time-bended <= timpul scurs)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Pasul 7: Forjare defensivă (nu este o regulă de validitate, peer-ul nu este penalizat)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Pași de validare:**
1. **Înălțime:** Trebuie să fie înălțimea anterioară + 1
2. **Semnătura de generare:** Trebuie să corespundă valorii calculate din blocul anterior
3. **Ținta de bază:** Trebuie să corespundă valorii precalculate din blocul anterior
4. **Limita în viitor:** Timestamp-ul este cu cel mult 15 secunde înaintea ceasului local
5. **Timp monoton:** Timestamp-ul nu este anterior celui al blocului precedent
6. **Sincronizarea deadline-ului:** Deadline-ul time-bended trebuie să fie ≤ timpul scurs
7. **Forjare defensivă:** Blocul este refuzat dacă forger-ul local deține o soluție mai bună pentru același vârf (consultați [Capitolul 5](5-timing-security.md#mecanismul-de-forjare-defensivă))

**Implementare:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Etapa 4: Conectarea blocului (ConnectBlock)

**Validare contextuală completă:**

```cpp
#ifdef ENABLE_POCX
    // Validare extinsă a semnăturii cu suport pentru atribuiri
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Validarea extinsă a semnăturii:**
1. Efectuează validarea de bază a semnăturii
2. Extrage ID-ul de cont din pubkey-ul recuperat
3. Obține semnatarul efectiv pentru adresa de plot: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verifică că contul pubkey-ului corespunde cu semnatarul efectiv

**Logica atribuirilor:**
```cpp
// Funcție pură: apelantul rezolvă atribuirea prin
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) și o transmite ca argument
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Returnează semnatarul atribuit
    }

    return plotAddress;  // Fără atribuire - proprietarul plot-ului semnează
}
```

**Implementare:**
- Conectare: `src/validation.cpp:ConnectBlock()`
- Validare extinsă: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Logica atribuirilor: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Etapa 5: Activarea lanțului

**Fluxul ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validează și stochează pe disc
    2. ActivateBestChain → Actualizează vârful lanțului dacă acesta este cel mai bun lanț
    3. Notifică rețeaua despre noul bloc
```

**Implementare:** `src/validation.cpp:ProcessNewBlock()`

### Rezumatul validării

**Calea completă de validare:**
```
Primire bloc
    ↓
CheckBlockHeader (semnătură, compresie, dovadă PoC, potrivirea calității)
    ↓
CheckBlock (tranzacții, merkle)
    ↓
ContextualCheckBlockHeader (înălțime, gen sig, țintă de bază, deadline)
    ↓
ConnectBlock (semnătură extinsă cu atribuiri, tranziții de stare)
    ↓
ActivateBestChain (gestionare reorg, extindere lanț)
    ↓
Propagare în rețea
```

---

## Sistemul de atribuiri

### Prezentare generală

Atribuirile permit proprietarilor de plot-uri să delege drepturile de forjare către alte adrese, menținând în același timp proprietatea plot-ului.

**Cazuri de utilizare:**
- Minerit în pool (plot-urile se atribuie adresei pool-ului)
- Stocare la rece (cheia de minerit separată de proprietatea plot-ului)
- Minerit multi-parte (infrastructură partajată)

### Arhitectura atribuirilor

**Design bazat exclusiv pe OP_RETURN:**
- Atribuirile stocate în ieșiri OP_RETURN (fără UTXO)
- Fără cerințe de cheltuire (fără praf, fără taxe pentru păstrare)
- Urmărite în starea extinsă CCoinsViewCache
- Activate după perioada de întârziere (implicit: 30 blocuri; 4 pe regtest)

**Stările atribuirilor:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Nu există atribuire
    ASSIGNING = 1,   // Atribuire în așteptarea activării (perioada de întârziere)
    ASSIGNED = 2,    // Atribuire activă, forjarea permisă
    REVOKING = 3,    // Revocare în așteptare (perioada de întârziere, încă activă)
    REVOKED = 4      // Revocare completă, atribuirea nu mai este activă
};
```

### Crearea atribuirilor

**Formatul tranzacției:**
```cpp
Transaction {
    inputs: [...]  // cel puțin o intrare P2WPKH de la adresa de plot (demonstrează proprietatea)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // un singur push de 44 de octeți (ASSIGNMENT_MARKER)
    ]
}
```

**Reguli de validare:**
1. Intrarea trebuie semnată de proprietarul plot-ului (demonstrează proprietatea): o intrare P2WPKH de la adresa de plot, semnată cu SIGHASH_ALL simplu
2. OP_RETURN conține date de atribuire valide
3. Plot-ul trebuie să fie UNASSIGNED sau REVOKED
4. Fără atribuiri în așteptare duplicate în mempool și cel mult o atribuire per plot într-un bloc
5. Taxa minimă de tranzacție plătită

**Activare:**
- Atribuirea devine ASSIGNING la înălțimea confirmării
- Devine ASSIGNED după perioada de întârziere (4 blocuri regtest, 30 blocuri mainnet)
- Întârzierea previne reatribuirile rapide în timpul curselor de blocuri

**Implementare:** `src/pocx/assignments/opcodes.h`, validare în ConnectBlock

### Revocarea atribuirilor

**Formatul tranzacției:**
```cpp
Transaction {
    inputs: [...]  // cel puțin o intrare P2WPKH de la adresa de plot (demonstrează proprietatea)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // un singur push de 24 de octeți (REVOCATION_MARKER)
    ]
}
```

**Reguli de validare:**
1. Aceeași dovadă a proprietății ca pentru atribuiri
2. Plot-ul trebuie să fie ASSIGNED (eroare: `"cannot-revoke-inactive"`); o atribuire aflată încă în întârzierea de activare nu poate fi revocată
3. Cel mult o revocare per plot într-un bloc și nu în același bloc cu o atribuire pentru acel plot

**Efect:**
- Starea trece în REVOKING
- După `nForgingRevocationDelay` blocuri (720 mainnet, 8 regtest), trece în REVOKED
- Proprietarul plot-ului poate forja din nou după ce revocarea intră în vigoare
- Poate crea o atribuire nouă după aceea

### Validarea atribuirilor în timpul mineritului

**Determinarea semnatarului efectiv:**
```cpp
// În validarea submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// În forjarea blocului
coinbase_script = P2WPKH(effective_signer);  // Recompensa merge implicit aici

// În semnătura blocului
signature = effective_signer_key.SignCompact(hash);  // Trebuie semnat cu semnatarul efectiv
```

**Validarea blocului:**
```cpp
// În VerifyPoCXBlockCompactSignature (extinsă)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Proprietăți cheie:**
- Dovada conține întotdeauna adresa de plot originală
- Semnătura trebuie să fie de la semnatarul efectiv
- Coinbase plătește implicit semnatarului efectiv (împărțire opțională `coinbase_outputs`, restul către semnatarul efectiv; nu este impusă de consens)
- Validarea folosește starea atribuirii la înălțimea blocului

---

## Propagarea în rețea

### Anunțarea blocului

**Protocol P2P standard Bitcoin:**
1. Blocul forjat trimis prin `ProcessNewBlock()`
2. Blocul validat și adăugat la lanț
3. Notificare rețea: `m_options.signals->BlockConnected()`
4. Stratul P2P transmite blocul către peer-i

**Implementare:** Standard Bitcoin Core net_processing

### Retransmiterea blocului

**Blocuri compacte (BIP 152):**
- Folosite pentru propagarea eficientă a blocurilor
- Doar ID-urile tranzacțiilor trimise inițial
- Peer-ii solicită tranzacțiile lipsă

**Retransmitere bloc complet:**
- Alternativă când blocurile compacte eșuează
- Date complete ale blocului transmise

### Reorganizările lanțului

**Gestionarea reorganizărilor:**
```cpp
// În thread-ul worker al forger-ului
if (current_tip_hash != stored_tip_hash) {
    // Reorganizare de lanț detectată
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**La nivel de blockchain:**
- Gestionare standard Bitcoin Core a reorganizărilor
- Cel mai bun lanț determinat de chainwork
- Blocurile deconectate returnate în mempool

---

## Detalii tehnice

### Prevenirea deadlock-urilor

**Modelul de deadlock ABBA (prevenit):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Soluție:**
1. **submit_nonce:** `cs_main` luat de două ori pentru scurt timp, niciodată menținut în timpul validării dovezii
   - `GetNewBlockContext()` gestionează blocarea intern
   - A doua achiziție scurtă pentru căutarea atribuirii
   - Toată validarea înainte de trimiterea la forger

2. **Forger:** Arhitectură bazată pe coadă
   - Un singur thread worker (așteptat prin join la oprire)
   - Context proaspăt la fiecare acces
   - `cs_main` luat doar pentru căutări scurte ale vârfului, niciodată în timp ce `cs_wallet` este deținut

3. **Verificările portofelului:** Efectuate înainte de operațiunile costisitoare
   - Respingere timpurie dacă nu este disponibilă nicio cheie
   - Separate de accesul la starea blockchain

### Optimizări de performanță

**Validare cu eșec rapid:**
```
1. Verificări de format (imediate)
2. Validare context (ușoară)
3. Verificare portofel (locală)
4. Validare dovadă (SIMD costisitor)
```

**O singură achiziție de context:**
- Un singur apel `GetNewBlockContext()` per trimitere
- Rezultatele sunt păstrate în cache pentru verificări multiple
- Încă o achiziție scurtă de cs_main (căutarea atribuirii în RPC, timpul vârfului în forger)

**Eficiența cozii:**
- Structură de trimitere ușoară
- Fără base_target/deadline în coadă (recalculate proaspăt)
- Amprentă de memorie minimă

### Gestionarea învechirilor

**Design de forger "stupid":**
- Fără abonamente la evenimentele interfeței de validare (singurul hook este callback-ul de forjare defensivă apelat din validarea header-ului)
- Validare leneșă când este necesar
- Respingeri silențioase ale trimiterilor învechite

**Beneficii:**
- Arhitectură simplă
- Fără sincronizare complexă
- Robust împotriva cazurilor marginale

**Cazuri marginale gestionate:**
- Schimbări ale hash-ului vârfului (bloc nou, înălțime nouă, semnătură de generare nouă) → respinge
- Schimbări țintă de bază → recalculează deadline
- Reorganizări → resetează starea de forjare

### Detalii criptografice

**Semnătura de generare:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hash-ul semnăturii blocului:**
```cpp
// Folosește HashWriter (double-SHA256) cu serializarea Bitcoin (șiruri prefixate cu lungimea)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Format semnătură compactă:**
- 65 octeți: [recovery_id][r][s]
- Permite recuperarea cheii publice
- Folosit pentru eficiența spațiului

**ID de cont:**
- HASH160 de 20 de octeți al cheii publice comprimate
- Același hash de cheie de 20 de octeți ca un program witness P2WPKH; PoCX acceptă doar adrese P2WPKH (bech32)

### Limitări cunoscute

1. Fără metrici de performanță (rate de trimitere, distribuții deadline)
2. Fără categorizare detaliată a erorilor pentru mineri
3. Interogare limitată a stării forger-ului (deadline curent, adâncime coadă)

---

## Referințe cod

**Implementări de bază:**
- Interfață RPC: `src/pocx/rpc/mining.cpp`
- Coadă forger: `src/pocx/mining/scheduler.cpp`
- Validare dovadă: `src/pocx/consensus/proof.cpp`
- Validare semnătură: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Validare bloc: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Logica atribuirilor: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Gestionare context: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Structuri de date:**
- Format bloc: `src/primitives/block.h`
- Parametri consens: `src/consensus/params.h`
- Urmărire atribuiri: `src/coins.h` (extensii CCoinsViewCache)

---

## Anexă: Specificații algoritmi

### Formula Time Bending

**Definiție matematică:**
```
raw_deadline = quality / base_target  (brut)

time_bended_deadline = scale * (raw_deadline)^(1/3)

unde:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementare:**
- Aritmetică în virgulă fixă (format Q42)
- Calcul rădăcină cubică doar cu numere întregi
- Optimizat pentru aritmetică pe 256 biți

### Calculul calității

**Proces:**
1. Derivă indexul scoop-ului (0–4095) din semnătura de generare și înălțime
2. Obține acel scoop al nonce-ului la nivelul de scalare declarat: un miner îl citește din plot, un validator îl regenerează (XOR a 2^nivel nonce-uri de bază)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Rezultatul este calitatea (mai mică înseamnă mai bună)

**Scalare:**
- Nivel X0: Linie de bază POC2 (teoretic)
- Nivel X1: Linie de bază XOR-transpose
- Nivel Xn: 2^(n-1) × munca X1 încorporată
- Scalare mai mare = mai multă muncă de generare plot

### Ajustarea țintei de bază

**Ajustare la fiecare bloc:**
1. Calculează media mobilă a țintelor de bază recente
2. Calculează intervalul de timp real vs intervalul țintă pentru fereastra rulantă
3. Ajustează ținta de bază proporțional
4. Limitează pentru a preveni variații extreme

**Formulă:**
```
avg_base_target = moving_average(ținte de bază recente)

// Corecție hibridă: timpul real (wall-clock) ajustat cu deadline-urile time-bended
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target al fiecărui bloc din fereastră (deadline-ul său brut, netransformat)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% din prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // niciodată mai ușor decât la genesis
new_base_target = max(new_base_target, 1)
```

Blocul care urmează blocului genesis folosește neschimbată ținta de bază a blocului genesis.

---

*Această documentație reflectă implementarea consensului PoCX la versiunea v31.3.1-pocx (decembrie 2026).*

---

[← Anterior: Formatul plot](2-plot-format.md) | [📘 Cuprins](index.md) | [Următorul: Atribuiri de forjare →](4-forging-assignments.md)
