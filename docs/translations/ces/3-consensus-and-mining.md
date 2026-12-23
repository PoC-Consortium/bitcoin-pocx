[← Předchozí: Formát plotů](2-plot-format.md) | [📘 Obsah](index.md) | [Další: Forging přiřazení →](4-forging-assignments.md)

---

# Kapitola 3: Konsenzus a proces těžby Bitcoin-PoCX

Kompletní technická specifikace konsensuálního mechanismu a procesu těžby PoCX (Proof of Capacity neXt generation) integrovaného do Bitcoin Core.

---

## Obsah

1. [Přehled](#přehled)
2. [Architektura konsenzu](#architektura-konsenzu)
3. [Proces těžby](#proces-těžby)
4. [Validace bloků](#validace-bloků)
5. [Systém přiřazení](#systém-přiřazení)
6. [Šíření po síti](#šíření-po-síti)
7. [Technické podrobnosti](#technické-podrobnosti)
8. [Příloha: Specifikace algoritmů](#příloha-specifikace-algoritmů)

---

## Přehled

Bitcoin-PoCX implementuje čistý konsensuální mechanismus Proof of Capacity jako kompletní náhradu za Proof of Work Bitcoinu. Jedná se o nový řetězec bez požadavků na zpětnou kompatibilitu.

**Klíčové vlastnosti:**
- **Energeticky účinný:** Těžba používá předgenerované plot soubory místo výpočetního hashování
- **Time-bended deadliny:** Transformace distribuce (exponenciální→Weibull, shape k=3) redukuje varianci času bloků při zachování průměru 120 sekund
- **Podpora přiřazení:** Vlastníci plotů mohou delegovat práva na forging na jiné adresy
- **Nativní C++ integrace:** Kryptografické algoritmy implementovány v C++ pro validaci konsenzu

**Tok těžby:**
```
Externí těžař → get_mining_info → Výpočet nonce → submit_nonce →
Fronta forgeru → Čekání na deadline → Forging bloku → Šíření po síti →
Validace bloku → Rozšíření řetězce
```

---

## Architektura konsenzu

### Struktura bloku

PoCX bloky rozšiřují strukturu bloku Bitcoinu o další konsensuální pole:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed plotu (32 bajtů)
    std::array<uint8_t, 20> account_id;       // Adresa plotu (20bajtový hash160)
    uint32_t compression;                     // Úroveň škálování; pro danou výšku bloku musí ležet v [min, cíl] (dnes 1-2, nejvýše 7)
    uint64_t nonce;                           // Těžební nonce (64bitová)
    uint64_t quality;                         // Deklarovaná kvalita (výstup PoC hashe)
};

class CBlockHeader {
    // Standardní pole Bitcoinu
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Konsensuální pole PoCX (nahrazují nBits a nNonce)
    int nHeight;                              // Výška bloku (validace bez kontextu)
    uint256 generationSignature;              // Generační podpis (entropie těžby)
    uint64_t nBaseTarget;                     // Parametr obtížnosti (inverzní obtížnost)
    PoCXProof pocxProof;                      // Těžební důkaz

    // Pole podpisu bloku
    std::array<uint8_t, 33> vchPubKey;        // Komprimovaný veřejný klíč (33 bajtů)
    std::array<uint8_t, 65> vchSignature;     // Kompaktní podpis (65 bajtů)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transakce
};
```

**Poznámka:** Podpis (`vchSignature`) je vyloučen z výpočtu hashe bloku, aby se zabránilo maleabilitě.

**Implementace:** `src/primitives/block.h`

### Generační podpis

Generační podpis vytváří entropii těžby a zabraňuje útokům předpočítáním.

**Výpočet:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesis blok:** Používá hardkódovaný počáteční generační podpis

**Implementace:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (voláno z `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base Target (obtížnost)

Base target je inverzí obtížnosti - vyšší hodnoty znamenají jednodušší těžbu.

**Algoritmus úpravy:**
- Cílový čas bloku: 120 sekund (všechny sítě)
- Interval úpravy: Každý blok
- Používá klouzavý průměr nedávných base targetů
- Omezeno pro prevenci extrémních výkyvů obtížnosti

**Implementace:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (vypočítáno v `src/node/blockstorage.cpp` při vytvoření záznamu indexu bloku a uloženo v cache jako `CBlockIndex::nNextBaseTarget`); velikost okna v `src/consensus/params.h`

### Úrovně škálování

PoCX podporuje škálovatelný proof-of-work v plot souborech prostřednictvím úrovní škálování (Xn).

V kódu, RPC polích a názvech chyb se úroveň škálování nazývá *compression*, česky komprese (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Oba výrazy znamenají totéž.

**Dynamické hranice:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimální přijatá úroveň
    uint32_t nPoCXTargetCompression;  // Doporučená úroveň
};
```

**Harmonogram zvyšování škálování:**
- S halvingy 1, 3, 7, 15 a 31 (přibližně roky 4, 12, 28, 60 a 124) se minimální i cílová úroveň zvýší vždy o 1
- Udržuje bezpečnostní marži mezi náklady na vytvoření plotu a vyhledávání
- Maximální úroveň škálování: 7 (cíl = min + 1, přičemž min končí na 6)

**Implementace:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Proces těžby

### 1. Získání informací o těžbě

**RPC příkaz:** `get_mining_info`

**Proces:**
1. Zavolat `GetNewBlockContext(chainman)` pro získání aktuálního stavu blockchainu
2. Vypočítat dynamické hranice komprese pro aktuální výšku
3. Vrátit parametry těžby

**Odpověď:**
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

Zobrazena jsou pouze pole specifická pro PoCX. Odpověď obsahuje také standardní pole `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` a volitelně `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementace:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Poznámky:**
- `cs_main` je držen po celou dobu volání
- `target_quality` je vždy maximum uint64 (nepoužívá se)
- `block_hash` je hash tipu; musí být zopakován v `submit_nonce` a slouží jako indikátor zastarání

### 2. Externí těžba

**Odpovědnosti externího těžaře:**
1. Číst plot soubory z disku
2. Vypočítat scoop na základě generačního podpisu a výšky
3. Najít nonce s nejlepším deadline
4. Odeslat do uzlu přes `submit_nonce`

**Formát plot souboru:**
- Založeno na formátu POC2 (Burstcoin)
- Vylepšeno o bezpečnostní opravy a vylepšení škálovatelnosti

**Implementace těžaře:** Externí (např. založeno na Scavenger)

### 3. Odeslání a validace nonce

**RPC příkaz:** `submit_nonce`

**Parametry:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (volitelné)
```

- `raw_quality` je pouze informativní: uzel kvalitu přepočítá a odeslanou hodnotu nepoužívá
- `coinbase_outputs` je volitelné rozdělení výplaty poolu, pole položek `{address, amount_sat}`

**Výsledek:** `{ "raw_quality": ..., "poc_time": ... }` (vypočítaná kvalita a Time Bended čas forgingu v sekundách)

**Tok validace (optimalizované pořadí):**

#### Krok 1: Rychlá validace formátu
```cpp
// Account ID: 40 hex znaků = 20 bajtů
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex znaků = 32 bajtů
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Krok 2: Získání kontextu
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Vrací: height, generation_signature, base_target, block_hash
```

**Zamykání:** `cs_main` se zamyká krátce během získání kontextu a ověření peněženky

#### Krok 3: Validace kontextu
```cpp
// Kontrola výšky
if (height != context.height) reject;

// Kontrola hashe bloku
if (block_hash != context.block_hash) reject;

// Kontrola generačního podpisu
if (submitted_gen_sig != context.generation_signature) reject;

// Kontrola base target
if (base_target != context.base_target) reject;
```

#### Krok 4: Ověření peněženky
```cpp
// Určit efektivního podpisujícího (s ohledem na přiřazení)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Zkontrolovat v každé načtené peněžence privátní klíč efektivního podpisujícího
// haveAccountKey() vrací Available, Locked nebo Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Podpora přiřazení:** Vlastník plotu může přiřadit práva na forging jiné adrese. Peněženka musí mít klíč pro efektivního podpisujícího, ne nutně vlastníka plotu. Stačí jedna peněženka s dostupným klíčem; zamčená peněženka se hlásí zvlášť, aby ji provozovatel mohl odemknout.

#### Krok 5: Validace komprese
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Krok 6: Validace důkazu
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 bajtů
    block_height,
    nonce,
    seed,                // 32 bajtů
    compression,
    &result             // Výstup: kvalita
);
```

**Algoritmus:**
1. Dekódovat generační podpis z hex
2. Vypočítat kvalitu na zadané úrovni komprese
3. Vypočítat surový deadline = quality / base_target (bez kontroly prahu)
4. Vrátit surovou hodnotu kvality

**Implementace:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Krok 7: Výpočet Time Bending
```cpp
// Surový deadline upravený na obtížnost (sekundy)
uint64_t raw_deadline = quality / base_target;

// Time-bended deadline (sekundy), vrácený těžaři jako poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Vzorec Time Bending:**
```
Y = scale * (X^(1/3))
kde:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Účel:** Transformuje exponenciální na Weibull distribuci (shape k=3). Velmi dobrá řešení se forgují později (síť má čas prohledat své disky) a špatná řešení dříve. Tím se zkracují dlouhé bloky při zachování průměru 120 sekund.

**Implementace:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Krok 8: Odeslání do forgeru
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // jediný indikátor zastarání
    coinbase_outputs  // volitelné rozdělení výplaty poolu (prázdné = jediný výstup)
);
```

**Design založený na frontě:**
- Odeslání přidáno do fronty (odmítnuto, pokud je fronta plná — `MAX_QUEUE_SIZE` = 1000, chyba `"Submission queue is full, please try again later"`)
- RPC vrací okamžitě
- Pracovní vlákno zpracovává asynchronně

**Implementace:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Zpracování fronty forgeru

**Architektura:**
- Jedno perzistentní pracovní vlákno
- FIFO fronta odesílání
- Stav forgingu chráněn mutexem `m_forging_mutex` (zapisuje jej pracovní vlákno, čte jej callback obranného forgingu volaný z validace)
- `cs_main` se zamyká jen krátce, nikdy není držen během čekání

**Hlavní smyčka pracovního vlákna:**
```cpp
while (!shutdown) {
    // 1. Požadavek na obranný forging (nejvyšší priorita)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Zkontrolovat zda jsou ve frontě odesílání
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Čekat na deadline nebo nové odesílání
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // probudí se nejméně každých 30 sekund
    }
}
```

**Obranný forging:** Když dorazí konkurenční blok pro stejný tip, validace zavolá `TryDefensiveForge()` prostřednictvím registrovaného callbacku. Pokud má lokální řešení lepší (nižší) kvalitu, pracovní vlákno forguje okamžitě, místo aby čekalo na svůj deadline, a příchozí blok je odmítnut s `"pocx-defensive-forge"`. Viz [Kapitola 5: Časová synchronizace a bezpečnost](5-timing-security.md#mechanismus-obranného-forgingu).

**Logika ProcessSubmission:**
```
1. Získat čerstvý kontext: GetNewBlockContext(*chainman)

2. Kontrola zastarání (tiché zahození):
   - Nesoulad block_hash → zahodit (pokrývá výšku, gen_sig i reorgy)

3. Vypočítat Time Bended deadline:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Porovnání kvality (nižší = lepší):
   - Pokud quality >= current_best pro stejný tip → zahodit

5. Aktualizovat stav forgingu:
   - Zrušit existující forging (pokud nalezeno lepší)
   - Uložit: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Vypočítat: forge_time = tip_block_time + deadline
   - Uložit hash tipu pro detekci reorgu
```

**Implementace:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Čekání na deadline a forging bloku

**WaitForDeadlineOrNewSubmission:**

**Podmínky čekání:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Když je dosaženo deadline - validace čerstvého kontextu:**
```
1. Získat aktuální kontext: GetNewBlockContext(*chainman)

2. Validace hashe tipu (pokrývá výšku, gen_sig i reorgy):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Hraniční případ base target:
   if (forging_base_target != current_base_target) {
       // Přepočítat deadline s novým base target
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Čekat znovu
   }

4. Vše platné → ForgeBlock()
```

**Proces ForgeBlock:**

```
1. Určit efektivního podpisujícího (podpora přiřazení):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Vytvořit coinbase skript:
   coinbase_script = P2WPKH(effective_signer);  // Platí efektivnímu podpisujícímu

3. Vytvořit šablonu bloku:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Volitelné rozdělení výplaty poolu:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // zbytek efektivnímu podpisujícímu

5. Přidat PoCX důkaz:
   block.pocxProof.account_id = plot_address;    // Původní adresa plotu
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Přepočítat merkle root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Pouze obranný forging: posunout nTime vpřed na původní deadline (před podepsáním)

8. Podepsat blok (wallet->signPoCXBlock):
   // Použít klíč efektivního podpisujícího (může být jiný než vlastník plotu)
   block.vchPubKey = effective_signer_pubkey;    // nastavit jako první, hash bloku jej zahrnuje
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Odeslat do řetězce:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Zpracování výsledku:
   if (accepted) {
       log_success();
       reset_forging_state();  // Připraven na další blok
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementace:**
- Orchestrace: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Kroky 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Podepisování: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Klíčová designová rozhodnutí:**
- Coinbase ve výchozím nastavení platí efektivnímu podpisujícímu (jeden výstup, respektuje přiřazení); volitelné rozdělení `coinbase_outputs` vyplatí uvedené výstupy a zbytek pošle efektivnímu podpisujícímu. Cíl coinbase není vynucován konsenzem
- Důkaz obsahuje původní adresu plotu (pro validaci)
- Podpis od klíče efektivního podpisujícího (důkaz vlastnictví)
- Vytvoření šablony automaticky zahrnuje transakce z mempoolu

---

## Validace bloků

### Tok validace příchozích bloků

Když je blok přijat ze sítě nebo odeslán lokálně, prochází validací v několika fázích:

### Fáze 1: Validace hlavičky (CheckBlockHeader)

**Validace bez kontextu:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX validace (když je definováno ENABLE_POCX, nastaveno fCheckPOW a výška > 0):**

1. **Validace podpisu**: Ověřit podpis bloku pomocí `VerifyPoCXBlockCompactSignature()` (chyba: `"bad-pocx-sig"`)
2. **Kontrola rozsahu komprese**: Ověřit, že `compression` leží v mezích z `GetPoCXCompressionBounds()` (chyba: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Úplná validace PoC důkazu pomocí `ValidateProofOfCapacity()` (chyba: `"bad-pocx-proof"`)
4. **Shoda kvality**: Odeslaná kvalita musí odpovídat vypočítané kvalitě (chyba: `"bad-pocx-quality-mismatch"`)

Kroky 3 a 4 se přeskočí, když je nastaveno `skip_pocx_proof`, tj. důkaz hlavičky již byl validován (dávková validace během synchronizace hlaviček, `src/pocx/consensus/batch_validation.cpp`). Na regtestu je místo nich přijímán deterministický syntetický důkaz (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementace:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Fáze 2: Validace bloku (CheckBlock)

**Validuje:**
- Správnost merkle root
- Platnost transakcí
- Požadavky coinbase
- Limity velikosti bloku
- Standardní konsensuální pravidla Bitcoinu

**Implementace:** `src/validation.cpp:CheckBlock()`

### Fáze 3: Kontextová validace hlavičky (ContextualCheckBlockHeader)

**PoCX-specifická validace:**

```cpp
#ifdef ENABLE_POCX
    // Krok 1: Validovat výšku bloku
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Krok 2: Validovat generační podpis
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Krok 3: Validovat base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Krok 4: Časové razítko není příliš daleko v budoucnosti (MAX_FUTURE_BLOCK_TIME = 15 sekund)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Krok 5: Časové razítko se nevrací zpět
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Krok 6: Ověřit časování deadline (time-bended deadline <= uplynulý čas)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Krok 7: Obranný forging (není pravidlem platnosti, peer není penalizován)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Kroky validace:**
1. **Výška:** Musí být předchozí výška + 1
2. **Generační podpis:** Musí odpovídat hodnotě vypočítané z předchozího bloku
3. **Base target:** Musí odpovídat předpočítané hodnotě z předchozího bloku
4. **Limit budoucnosti:** Časové razítko nejvýše 15 sekund před lokálními hodinami
5. **Monotónní čas:** Časové razítko není dřívější než u předchozího bloku
6. **Časování deadline:** Time-bended deadline musí být ≤ uplynulý čas
7. **Obranný forging:** Blok je odmítnut, pokud má lokální forger lepší řešení pro stejný tip (viz [Kapitola 5](5-timing-security.md#mechanismus-obranného-forgingu))

**Implementace:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Fáze 4: Připojení bloku (ConnectBlock)

**Úplná kontextová validace:**

```cpp
#ifdef ENABLE_POCX
    // Rozšířená validace podpisu s podporou přiřazení
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Rozšířená validace podpisu:**
1. Provést základní validaci podpisu
2. Extrahovat account ID z obnoveného pubkey
3. Získat efektivního podpisujícího pro adresu plotu: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Ověřit, že pubkey účet odpovídá efektivnímu podpisujícímu

**Logika přiřazení:**
```cpp
// Čistá funkce: volající zjistí přiřazení pomocí
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) a předá jej
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Vrátit přiřazeného podpisujícího
    }

    return plotAddress;  // Žádné přiřazení - podepisuje vlastník plotu
}
```

**Implementace:**
- Připojení: `src/validation.cpp:ConnectBlock()`
- Rozšířená validace: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Logika přiřazení: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Fáze 5: Aktivace řetězce

**Tok ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validovat a uložit na disk
    2. ActivateBestChain → Aktualizovat tip řetězce, pokud je to nejlepší řetězec
    3. Oznámit síti nový blok
```

**Implementace:** `src/validation.cpp:ProcessNewBlock()`

### Souhrn validace

**Kompletní validační cesta:**
```
Přijetí bloku
    ↓
CheckBlockHeader (podpis, komprese, PoC důkaz, shoda kvality)
    ↓
CheckBlock (transakce, merkle)
    ↓
ContextualCheckBlockHeader (výška, gen sig, base target, deadline)
    ↓
ConnectBlock (rozšířený podpis s přiřazeními, přechody stavů)
    ↓
ActivateBestChain (zpracování reorgů, rozšíření řetězce)
    ↓
Šíření po síti
```

---

## Systém přiřazení

### Přehled

Přiřazení umožňují vlastníkům plotů delegovat práva na forging na jiné adresy při zachování vlastnictví plotů.

**Případy použití:**
- Poolová těžba (ploty přiřazeny k adrese poolu)
- Studené úložiště (těžební klíč oddělený od vlastnictví plotu)
- Vícestranná těžba (sdílená infrastruktura)

### Architektura přiřazení

**Design pouze s OP_RETURN:**
- Přiřazení uložena ve výstupech OP_RETURN (žádné UTXO)
- Žádné požadavky na utracení (žádný dust, žádné poplatky za držení)
- Sledováno v rozšířeném stavu CCoinsViewCache
- Aktivováno po období zpoždění (výchozí: 30 bloků; 4 na regtestu)

**Stavy přiřazení:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Přiřazení neexistuje
    ASSIGNING = 1,   // Přiřazení čeká na aktivaci (období zpoždění)
    ASSIGNED = 2,    // Přiřazení aktivní, forging povolen
    REVOKING = 3,    // Revokace čeká (období zpoždění, stále aktivní)
    REVOKED = 4      // Revokace dokončena, přiřazení již není aktivní
};
```

### Vytváření přiřazení

**Formát transakce:**
```cpp
Transaction {
    inputs: [...]  // alespoň jeden P2WPKH vstup z adresy plotu (prokazuje vlastnictví)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // jeden 44bajtový push (ASSIGNMENT_MARKER)
    ]
}
```

**Pravidla validace:**
1. Vstup musí být podepsán vlastníkem plotu (prokazuje vlastnictví): P2WPKH vstup z adresy plotu podepsaný prostým SIGHASH_ALL
2. OP_RETURN obsahuje platná data přiřazení
3. Plot musí být UNASSIGNED nebo REVOKED
4. Žádná duplicitní čekající přiřazení v mempoolu a nejvýše jedno přiřazení na plot v bloku
5. Zaplacen minimální transakční poplatek

**Aktivace:**
- Přiřazení se stává ASSIGNING při výšce potvrzení
- Stává se ASSIGNED po období zpoždění (4 bloky regtest, 30 bloků mainnet)
- Zpoždění zabraňuje rychlým přeřazením během závodů o bloky

**Implementace:** `src/pocx/assignments/opcodes.h`, validace v ConnectBlock

### Revokace přiřazení

**Formát transakce:**
```cpp
Transaction {
    inputs: [...]  // alespoň jeden P2WPKH vstup z adresy plotu (prokazuje vlastnictví)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // jeden 24bajtový push (REVOCATION_MARKER)
    ]
}
```

**Pravidla validace:**
1. Stejný důkaz vlastnictví jako u přiřazení
2. Plot musí být ASSIGNED (chyba: `"cannot-revoke-inactive"`); přiřazení, které je ještě ve zpoždění aktivace, nelze revokovat
3. Nejvýše jedna revokace na plot v bloku, a to ne ve stejném bloku jako přiřazení pro tento plot

**Efekt:**
- Stav přechází na REVOKING
- Po `nForgingRevocationDelay` blocích (720 mainnet, 8 regtest) přechází na REVOKED
- Vlastník plotu může znovu forgovat poté, co revokace nabude účinnosti
- Poté může vytvořit nové přiřazení

### Validace přiřazení během těžby

**Určení efektivního podpisujícího:**
```cpp
// Ve validaci submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Ve forgingu bloku
coinbase_script = P2WPKH(effective_signer);  // Odměna jde ve výchozím nastavení sem

// V podpisu bloku
signature = effective_signer_key.SignCompact(hash);  // Musí podepsat efektivním podpisujícím
```

**Validace bloku:**
```cpp
// Ve VerifyPoCXBlockCompactSignature (rozšířená)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Klíčové vlastnosti:**
- Důkaz vždy obsahuje původní adresu plotu
- Podpis musí být od efektivního podpisujícího
- Coinbase ve výchozím nastavení platí efektivnímu podpisujícímu (volitelné rozdělení `coinbase_outputs`, zbytek efektivnímu podpisujícímu; není vynucováno konsenzem)
- Validace používá stav přiřazení při výšce bloku

---

## Šíření po síti

### Oznámení bloku

**Standardní P2P protokol Bitcoinu:**
1. Vyforgovaný blok odeslán přes `ProcessNewBlock()`
2. Blok validován a přidán do řetězce
3. Síťová notifikace: `m_options.signals->BlockConnected()`
4. P2P vrstva vysílá blok peerům

**Implementace:** Standardní Bitcoin Core net_processing

### Přenos bloků

**Kompaktní bloky (BIP 152):**
- Použity pro efektivní šíření bloků
- Zpočátku se odesílají pouze ID transakcí
- Peeři požadují chybějící transakce

**Přenos plných bloků:**
- Záložní metoda, když kompaktní bloky selžou
- Přenášena kompletní data bloku

### Reorganizace řetězce

**Zpracování reorgů:**
```cpp
// V pracovním vláknu forgeru
if (current_tip_hash != stored_tip_hash) {
    // Detekována reorganizace řetězce
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Na úrovni blockchainu:**
- Standardní zpracování reorgů Bitcoin Core
- Nejlepší řetězec určen chainwork
- Odpojené bloky vráceny do mempoolu

---

## Technické podrobnosti

### Prevence deadlocků

**Vzor ABBA deadlocku (zamezeno):**
```
Vlákno A: cs_main → cs_wallet
Vlákno B: cs_wallet → cs_main
```

**Řešení:**
1. **submit_nonce:** `cs_main` se zamyká krátce dvakrát, nikdy není držen během validace důkazu
   - `GetNewBlockContext()` zpracovává zamykání interně
   - Druhé krátké zamčení pro vyhledání přiřazení
   - Veškerá validace před odesláním do forgeru

2. **Forger:** Architektura založená na frontě
   - Jedno pracovní vlákno (při ukončení se čeká na jeho doběhnutí, join)
   - Čerstvý kontext při každém přístupu
   - `cs_main` se zamyká jen pro krátká vyhledání tipu, nikdy při držení `cs_wallet`

3. **Kontroly peněženky:** Prováděny před drahými operacemi
   - Brzké odmítnutí, pokud není k dispozici klíč
   - Odděleno od přístupu ke stavu blockchainu

### Optimalizace výkonu

**Validace s rychlým selháním:**
```
1. Kontroly formátu (okamžité)
2. Validace kontextu (lehká)
3. Ověření peněženky (lokální)
4. Validace důkazu (drahý SIMD)
```

**Jedno získání kontextu:**
- Jedno volání `GetNewBlockContext()` na odeslání
- Cachování výsledků pro více kontrol
- Jedno další krátké zamčení cs_main (vyhledání přiřazení v RPC, čas tipu ve forgeru)

**Efektivita fronty:**
- Lehká struktura odesílání
- Žádný base_target/deadline ve frontě (přepočítáno čerstvě)
- Minimální paměťová stopa

### Zpracování zastarání

**"Hloupý" design forgeru:**
- Žádné odběry událostí validačního rozhraní (jediným napojením je callback obranného forgingu volaný z validace hlavičky)
- Líná validace, když je potřeba
- Tiché zahazování zastaralých odesílání

**Výhody:**
- Jednoduchá architektura
- Žádná složitá synchronizace
- Robustní vůči hraničním případům

**Zpracované hraniční případy:**
- Změny hashe tipu (nový blok, nová výška, nový generační podpis) → zahodit
- Změny base target → přepočítat deadline
- Reorgy → reset stavu forgingu

### Kryptografické detaily

**Generační podpis:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hash podpisu bloku:**
```cpp
// Používá HashWriter (double-SHA256) se serializací Bitcoinu (řetězce s prefixem délky)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Formát kompaktního podpisu:**
- 65 bajtů: [recovery_id][r][s]
- Umožňuje obnovu veřejného klíče
- Použito pro úsporu místa

**Account ID:**
- 20bajtový HASH160 komprimovaného veřejného klíče
- Stejný 20bajtový hash klíče jako witness program P2WPKH; PoCX přijímá pouze P2WPKH (bech32) adresy

### Známá omezení

1. Žádné metriky výkonu (míry odesílání, distribuce deadlinů)
2. Žádná detailní kategorizace chyb pro těžaře
3. Omezené dotazování stavu forgeru (aktuální deadline, hloubka fronty)

---

## Reference kódu

**Hlavní implementace:**
- RPC rozhraní: `src/pocx/rpc/mining.cpp`
- Fronta forgeru: `src/pocx/mining/scheduler.cpp`
- Validace důkazu: `src/pocx/consensus/proof.cpp`
- Validace podpisu: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Validace bloků: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Logika přiřazení: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Správa kontextu: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Datové struktury:**
- Formát bloku: `src/primitives/block.h`
- Konsensuální parametry: `src/consensus/params.h`
- Sledování přiřazení: `src/coins.h` (rozšíření CCoinsViewCache)

---

## Příloha: Specifikace algoritmů

### Vzorec Time Bending

**Matematická definice:**
```
raw_deadline = quality / base_target  (surový)

time_bended_deadline = scale * (raw_deadline)^(1/3)

kde:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementace:**
- Aritmetika s pevnou řádovou čárkou (formát Q42)
- Výpočet třetí odmocniny pouze s celými čísly
- Optimalizováno pro 256bitovou aritmetiku

### Výpočet kvality

**Proces:**
1. Odvodit index scoopu (0–4095) z generačního podpisu a výšky
2. Získat tento scoop dané nonce na deklarované úrovni škálování: těžař jej čte z plotu, validátor jej znovu generuje (XOR 2^level základních nonce)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Výsledkem je kvalita (nižší je lepší)

**Škálování:**
- Úroveň X0: POC2 baseline (teoretická)
- Úroveň X1: XOR-transpose baseline
- Úroveň Xn: 2^(n-1) × práce X1 vloženo
- Vyšší škálování = více práce při generování plotu

### Úprava base target

**Úprava při každém bloku:**
1. Vypočítat klouzavý průměr nedávných base targetů
2. Vypočítat skutečný časový rozsah vs cílový časový rozsah pro klouzavé okno
3. Upravit base target proporcionálně
4. Omezit pro prevenci extrémních výkyvů

**Vzorec:**
```
avg_base_target = moving_average(nedávné base targety)

// Hybridní korekce: reálný čas upravený o bended deadliny
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target každého bloku v okně (jeho surový deadline bez Time Bending)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // nikdy snazší než genesis
new_base_target = max(new_base_target, 1)
```

Blok následující po genesis používá base target genesis beze změny.

---

*Tato dokumentace odráží implementaci konsenzu PoCX k verzi v31.3.1-pocx (prosinec 2026).*

---

[← Předchozí: Formát plotů](2-plot-format.md) | [📘 Obsah](index.md) | [Další: Forging přiřazení →](4-forging-assignments.md)
