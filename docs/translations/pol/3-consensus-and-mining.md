[← Poprzedni: Format plot](2-plot-format.md) | [📘 Spis treści](index.md) | [Dalej: Przydziały kucia →](4-forging-assignments.md)

---

# Rozdział 3: Konsensus i proces wydobycia Bitcoin-PoCX

Pełna specyfikacja techniczna mechanizmu konsensusu PoCX (Proof of Capacity neXt generation) i procesu wydobycia zintegrowanego z Bitcoin Core.

---

## Spis treści

1. [Przegląd](#przegląd)
2. [Architektura konsensusu](#architektura-konsensusu)
3. [Proces wydobycia](#proces-wydobycia)
4. [Walidacja bloku](#walidacja-bloku)
5. [System przydziałów](#system-przydziałów)
6. [Propagacja sieciowa](#propagacja-sieciowa)
7. [Szczegóły techniczne](#szczegóły-techniczne)
8. [Dodatek: Specyfikacje algorytmów](#dodatek-specyfikacje-algorytmów)

---

## Przegląd

Bitcoin-PoCX implementuje czysty mechanizm konsensusu Proof of Capacity jako całkowite zastąpienie Proof of Work Bitcoina. Jest to nowy łańcuch bez wymagań kompatybilności wstecznej.

**Kluczowe właściwości:**
- **Energooszczędny:** Wydobycie używa wstępnie wygenerowanych plików plot zamiast hashowania obliczeniowego
- **Deadline'y zgięte czasowo:** Transformacja rozkładu (wykładniczy→Weibull, parametr kształtu k=3) zmniejsza wariancję czasu bloku przy zachowaniu średniej 120 sekund
- **Wsparcie przydziałów:** Właściciele plotów mogą delegować prawa kucia na inne adresy
- **Natywna integracja C++:** Algorytmy kryptograficzne zaimplementowane w C++ do walidacji konsensusu

**Przepływ wydobycia:**
```
Zewnętrzny górnik → get_mining_info → Oblicz nonce → submit_nonce →
Kolejka kucia → Oczekiwanie na deadline → Kucie bloku → Propagacja sieciowa →
Walidacja bloku → Rozszerzenie łańcucha
```

---

## Architektura konsensusu

### Struktura bloku

Bloki PoCX rozszerzają strukturę bloku Bitcoina o dodatkowe pola konsensusu:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed plotu (32 bajty)
    std::array<uint8_t, 20> account_id;       // Adres plotu (20-bajtowy hash160)
    uint32_t compression;                     // Poziom skalowania; musi mieścić się w [min, docelowy] dla wysokości bloku (dziś 1-2, najwyżej 7)
    uint64_t nonce;                           // Nonce wydobywczy (64-bit)
    uint64_t quality;                         // Zadeklarowana jakość (wyjście hasha PoC)
};

class CBlockHeader {
    // Standardowe pola Bitcoina
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Pola konsensusu PoCX (zastępują nBits i nNonce)
    int nHeight;                              // Wysokość bloku (walidacja bez kontekstu)
    uint256 generationSignature;              // Sygnatura generacji (entropia wydobycia)
    uint64_t nBaseTarget;                     // Parametr trudności (odwrotność trudności)
    PoCXProof pocxProof;                      // Dowód wydobycia

    // Pola podpisu bloku
    std::array<uint8_t, 33> vchPubKey;        // Skompresowany klucz publiczny (33 bajty)
    std::array<uint8_t, 65> vchSignature;     // Kompaktowy podpis (65 bajtów)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transakcje
};
```

**Uwaga:** Podpis (`vchSignature`) jest wyłączony z obliczenia hasha bloku, aby zapobiec plastyczności.

**Implementacja:** `src/primitives/block.h`

### Sygnatura generacji

Sygnatura generacji tworzy entropię wydobycia i zapobiega atakom opartym na wstępnych obliczeniach.

**Obliczenie:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Blok genesis:** Używa zahardkodowanej początkowej sygnatury generacji

**Implementacja:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (wywoływane z `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base target (trudność)

Base target to odwrotność trudności — wyższe wartości oznaczają łatwiejsze wydobycie.

**Algorytm dostosowania:**
- Docelowy czas bloku: 120 sekund (wszystkie sieci)
- Interwał dostosowania: Każdy blok
- Używa średniej kroczącej ostatnich base targetów
- Ograniczony, aby zapobiec ekstremalnym wahaniom trudności

**Implementacja:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (obliczane w `src/node/blockstorage.cpp` przy tworzeniu wpisu indeksu bloku i cachowane jako `CBlockIndex::nNextBaseTarget`); rozmiar okna w `src/consensus/params.h`

### Poziomy skalowania

PoCX obsługuje skalowalny proof-of-work w plikach plot poprzez poziomy skalowania (Xn).

W kodzie, polach RPC i nazwach błędów poziom skalowania nazywa się *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Oba słowa oznaczają to samo.

**Dynamiczne granice:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimalny akceptowany poziom
    uint32_t nPoCXTargetCompression;  // Zalecany poziom
};
```

**Harmonogram zwiększania skalowania:**
- Przy halvingach 1, 3, 7, 15 i 31 (mniej więcej lata 4, 12, 28, 60 i 124) poziom minimalny i docelowy rosną każdy o 1
- Utrzymuje margines bezpieczeństwa między kosztami tworzenia plotu a kosztami wyszukiwania
- Maksymalny poziom skalowania: 7 (docelowy = min + 1, przy czym min jest ograniczony do 6)

**Implementacja:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Proces wydobycia

### 1. Pobieranie informacji wydobywczych

**Polecenie RPC:** `get_mining_info`

**Proces:**
1. Wywołaj `GetNewBlockContext(chainman)`, aby pobrać aktualny stan blockchainu
2. Oblicz dynamiczne granice kompresji dla bieżącej wysokości
3. Zwróć parametry wydobycia

**Odpowiedź:**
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

Pokazano tylko pola specyficzne dla PoCX. Odpowiedź zawiera również standardowe pola `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` oraz opcjonalnie `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementacja:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Uwagi:**
- `cs_main` jest trzymany przez cały czas trwania wywołania
- `target_quality` to zawsze maksimum uint64 (nieużywane)
- `block_hash` to hash końcówki; musi zostać odesłany w `submit_nonce` i jest wskaźnikiem nieaktualności

### 2. Zewnętrzne wydobycie

**Obowiązki zewnętrznego górnika:**
1. Czytaj pliki plot z dysku
2. Oblicz scoop na podstawie sygnatury generacji i wysokości
3. Znajdź nonce z najlepszym deadline'em
4. Zgłoś do węzła przez `submit_nonce`

**Format pliku plot:**
- Oparty na formacie POC2 (Burstcoin)
- Ulepszony o poprawki bezpieczeństwa i ulepszenia skalowalności

**Implementacja górnika:** Zewnętrzna (np. oparta na Scavenger)

### 3. Zgłoszenie i walidacja nonce'a

**Polecenie RPC:** `submit_nonce`

**Parametry:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (opcjonalnie)
```

- `raw_quality` ma charakter informacyjny: węzeł przelicza jakość samodzielnie i nie używa zgłoszonej wartości
- `coinbase_outputs` to opcjonalny podział wypłaty puli, tablica obiektów `{address, amount_sat}`

**Wynik:** `{ "raw_quality": ..., "poc_time": ... }` (obliczona jakość i zgięty czasowo czas kucia w sekundach)

**Przepływ walidacji (zoptymalizowana kolejność):**

#### Krok 1: Szybka walidacja formatu
```cpp
// ID konta: 40 znaków hex = 20 bajtów
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 znaki hex = 32 bajty
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Krok 2: Pozyskanie kontekstu
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Zwraca: height, generation_signature, base_target, block_hash
```

**Blokowanie:** `cs_main` pobierany na krótko podczas pozyskiwania kontekstu i weryfikacji portfela

#### Krok 3: Walidacja kontekstu
```cpp
// Sprawdzenie wysokości
if (height != context.height) reject;

// Sprawdzenie hasha bloku
if (block_hash != context.block_hash) reject;

// Sprawdzenie sygnatury generacji
if (submitted_gen_sig != context.generation_signature) reject;

// Sprawdzenie base target
if (base_target != context.base_target) reject;
```

#### Krok 4: Weryfikacja portfela
```cpp
// Określ efektywnego podpisującego (uwzględniając przydziały)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Sprawdź każdy załadowany portfel pod kątem klucza prywatnego efektywnego podpisującego
// haveAccountKey() zwraca Available, Locked lub Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Wsparcie przydziałów:** Właściciel plotu może przydzielić prawa kucia innemu adresowi. Portfel musi mieć klucz dla efektywnego podpisującego, niekoniecznie właściciela plotu. Wystarczy jeden portfel z dostępnym kluczem; zablokowany portfel jest zgłaszany osobno, aby operator mógł go odblokować.

#### Krok 5: Walidacja kompresji
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Krok 6: Walidacja dowodu
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 bajtów
    block_height,
    nonce,
    seed,                // 32 bajty
    compression,
    &result             // Wyjście: jakość
);
```

**Algorytm:**
1. Dekoduj sygnaturę generacji z hex
2. Oblicz jakość na wskazanym poziomie kompresji
3. Oblicz surowy deadline = quality / base_target (bez sprawdzania progu)
4. Zwróć surową wartość jakości

**Implementacja:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Krok 7: Obliczenie Time Bending
```cpp
// Surowy deadline dostosowany do trudności (sekundy)
uint64_t raw_deadline = quality / base_target;

// Deadline zgięty czasowo (sekundy), zwracany górnikowi jako poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Formuła Time Bending:**
```
Y = scale * (X^(1/3))
gdzie:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Cel:** Transformuje rozkład wykładniczy do Weibulla (parametr kształtu k=3). Bardzo dobre rozwiązania są kute później (sieć ma czas przeskanować swoje dyski), a słabe wcześniej. Skraca to długie bloki przy zachowaniu średniej 120 sekund.

**Implementacja:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Krok 8: Zgłoszenie do schedulera kucia
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // jedyny wskaźnik nieaktualności
    coinbase_outputs  // opcjonalny podział wypłaty puli (pusty = jedno wyjście)
);
```

**Projekt oparty na kolejce:**
- Zgłoszenie dodawane do kolejki (odrzucane, jeśli kolejka jest pełna — `MAX_QUEUE_SIZE` = 1000, błąd `"Submission queue is full, please try again later"`)
- RPC zwraca natychmiast
- Wątek roboczy przetwarza asynchronicznie

**Implementacja:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Przetwarzanie kolejki kucia

**Architektura:**
- Pojedynczy trwały wątek roboczy
- Kolejka zgłoszeń FIFO
- Stan kucia chroniony przez `m_forging_mutex` (zapisywany przez wątek roboczy, odczytywany przez callback kucia obronnego wywoływany z walidacji)
- `cs_main` pobierany tylko na krótko, nigdy nie trzymany podczas oczekiwania

**Główna pętla wątku roboczego:**
```cpp
while (!shutdown) {
    // 1. Żądanie kucia obronnego (najwyższy priorytet)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Sprawdź kolejkowane zgłoszenia
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Czekaj na deadline lub nowe zgłoszenie
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // budzi się co najmniej raz na 30 sekund
    }
}
```

**Kucie obronne:** Gdy nadchodzi konkurencyjny blok dla tej samej końcówki, walidacja wywołuje `TryDefensiveForge()` przez zarejestrowany callback. Jeśli lokalne rozwiązanie ma lepszą (niższą) jakość, wątek roboczy kuje natychmiast, zamiast czekać na swój deadline, a przychodzący blok jest odrzucany z `"pocx-defensive-forge"`. Zobacz [Rozdział 5: Synchronizacja czasu i bezpieczeństwo](5-timing-security.md#mechanizm-kucia-obronnego).

**Logika ProcessSubmission:**
```
1. Pobierz świeży kontekst: GetNewBlockContext(*chainman)

2. Sprawdzenie nieaktualności (ciche odrzucenie):
   - niezgodność block_hash → odrzuć (obejmuje wysokość, gen_sig i reorgi)

3. Oblicz zgięty czasowo deadline:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Porównanie jakości (niższa = lepsza):
   - Jeśli quality >= current_best dla tej samej końcówki → odrzuć

5. Zaktualizuj stan kucia:
   - Anuluj istniejące kucie (jeśli znaleziono lepsze)
   - Zapisz: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Oblicz: forge_time = tip_block_time + deadline
   - Zapisz hash końcówki do wykrywania reorgów
```

**Implementacja:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Oczekiwanie na deadline i kucie bloku

**WaitForDeadlineOrNewSubmission:**

**Warunki oczekiwania:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Po osiągnięciu deadline'u — walidacja świeżego kontekstu:**
```
1. Pobierz aktualny kontekst: GetNewBlockContext(*chainman)

2. Walidacja hasha końcówki (obejmuje wysokość, gen_sig i reorgi):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Przypadek brzegowy base target:
   if (forging_base_target != current_base_target) {
       // Przelicz deadline z nowym base target
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Czekaj ponownie
   }

4. Wszystko prawidłowe → ForgeBlock()
```

**Proces ForgeBlock:**

```
1. Określ efektywnego podpisującego (wsparcie przydziałów):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Utwórz skrypt coinbase:
   coinbase_script = P2WPKH(effective_signer);  // Płaci efektywnemu podpisującemu

3. Utwórz szablon bloku:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Opcjonalny podział wypłaty puli:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // reszta dla efektywnego podpisującego

5. Dodaj dowód PoCX:
   block.pocxProof.account_id = plot_address;    // Oryginalny adres plotu
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Przelicz merkle root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Tylko kucie obronne: przesuń nTime do przodu, do pierwotnego deadline'u (przed podpisaniem)

8. Podpisz blok (wallet->signPoCXBlock):
   // Użyj klucza efektywnego podpisującego (może być inny niż właściciel plotu)
   block.vchPubKey = effective_signer_pubkey;    // ustawiane najpierw, hash bloku go obejmuje
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Zgłoś do łańcucha:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Obsługa wyniku:
   if (accepted) {
       log_success();
       reset_forging_state();  // Gotowy na następny blok
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementacja:**
- Orkiestracja: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Kroki 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Podpisywanie: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Kluczowe decyzje projektowe:**
- Coinbase domyślnie płaci efektywnemu podpisującemu (jedno wyjście, respektuje przydziały); opcjonalny podział `coinbase_outputs` opłaca wymienione wyjścia, a resztę przekazuje efektywnemu podpisującemu. Miejsce docelowe coinbase nie jest wymuszane przez konsensus
- Dowód zawiera oryginalny adres plotu (do walidacji)
- Podpis kluczem efektywnego podpisującego (dowód własności)
- Tworzenie szablonu automatycznie zawiera transakcje z mempoola

---

## Walidacja bloku

### Przepływ walidacji przychodzącego bloku

Gdy blok jest otrzymywany z sieci lub zgłaszany lokalnie, przechodzi walidację w wielu etapach:

### Etap 1: Walidacja nagłówka (CheckBlockHeader)

**Walidacja bez kontekstu:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Walidacja PoCX (gdy zdefiniowane ENABLE_POCX, ustawione fCheckPOW i wysokość > 0):**

1. **Walidacja podpisu**: Zweryfikuj podpis bloku przez `VerifyPoCXBlockCompactSignature()` (błąd: `"bad-pocx-sig"`)
2. **Sprawdzenie zakresu kompresji**: Zweryfikuj, czy `compression` mieści się w granicach z `GetPoCXCompressionBounds()` (błąd: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Pełna walidacja dowodu PoC przez `ValidateProofOfCapacity()` (błąd: `"bad-pocx-proof"`)
4. **Zgodność jakości**: Zgłoszona jakość musi być zgodna z obliczoną jakością (błąd: `"bad-pocx-quality-mismatch"`)

Kroki 3 i 4 są pomijane, gdy ustawiono `skip_pocx_proof`, tj. gdy dowód nagłówka został już zwalidowany (walidacja wsadowa podczas synchronizacji nagłówków, `src/pocx/consensus/batch_validation.cpp`). Na regtest w ich miejsce akceptowany jest deterministyczny dowód syntetyczny (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementacja:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Etap 2: Walidacja bloku (CheckBlock)

**Waliduje:**
- Poprawność merkle root
- Ważność transakcji
- Wymagania coinbase
- Limity rozmiaru bloku
- Standardowe reguły konsensusu Bitcoina

**Implementacja:** `src/validation.cpp:CheckBlock()`

### Etap 3: Kontekstowa walidacja nagłówka (ContextualCheckBlockHeader)

**Walidacja specyficzna dla PoCX:**

```cpp
#ifdef ENABLE_POCX
    // Krok 1: Zwaliduj wysokość bloku
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Krok 2: Zwaliduj sygnaturę generacji
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Krok 3: Zwaliduj base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Krok 4: Znacznik czasu niezbyt daleko w przyszłości (MAX_FUTURE_BLOCK_TIME = 15 sekund)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Krok 5: Znacznik czasu nie cofa się
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Krok 6: Zweryfikuj czas deadline'u (zgięty czasowo deadline <= czas, który upłynął)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Krok 7: Kucie obronne (nie jest regułą ważności, peer nie jest karany)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Kroki walidacji:**
1. **Wysokość:** Musi być równa poprzedniej wysokości + 1
2. **Sygnatura generacji:** Musi być zgodna z wartością obliczoną z poprzedniego bloku
3. **Base target:** Musi być zgodny z wartością wstępnie obliczoną z poprzedniego bloku
4. **Limit przyszłości:** Znacznik czasu najwyżej 15 sekund przed zegarem lokalnym
5. **Czas monotoniczny:** Znacznik czasu nie wcześniejszy niż w poprzednim bloku
6. **Czas deadline'u:** Zgięty czasowo deadline musi być ≤ czasowi, który upłynął
7. **Kucie obronne:** Blok jest odrzucany, jeśli lokalny scheduler kucia ma lepsze rozwiązanie dla tej samej końcówki (zobacz [Rozdział 5](5-timing-security.md#mechanizm-kucia-obronnego))

**Implementacja:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Etap 4: Połączenie bloku (ConnectBlock)

**Pełna walidacja kontekstowa:**

```cpp
#ifdef ENABLE_POCX
    // Rozszerzona walidacja podpisu ze wsparciem przydziałów
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Rozszerzona walidacja podpisu:**
1. Wykonaj podstawową walidację podpisu
2. Wyodrębnij ID konta z odzyskanego pubkey
3. Pobierz efektywnego podpisującego dla adresu plotu: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Zweryfikuj czy konto pubkey pasuje do efektywnego podpisującego

**Logika przydziałów:**
```cpp
// Czysta funkcja: wywołujący ustala przydział przez
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) i przekazuje go
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Zwróć przydzielonego podpisującego
    }

    return plotAddress;  // Brak przydziału — właściciel plotu podpisuje
}
```

**Implementacja:**
- Połączenie: `src/validation.cpp:ConnectBlock()`
- Rozszerzona walidacja: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Logika przydziałów: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Etap 5: Aktywacja łańcucha

**Przepływ ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Zwaliduj i zapisz na dysk
    2. ActivateBestChain → Zaktualizuj końcówkę łańcucha jeśli to najlepszy łańcuch
    3. Powiadom sieć o nowym bloku
```

**Implementacja:** `src/validation.cpp:ProcessNewBlock()`

### Podsumowanie walidacji

**Pełna ścieżka walidacji:**
```
Otrzymanie bloku
    ↓
CheckBlockHeader (podpis, kompresja, dowód PoC, zgodność jakości)
    ↓
CheckBlock (transakcje, merkle)
    ↓
ContextualCheckBlockHeader (wysokość, gen sig, base target, deadline)
    ↓
ConnectBlock (rozszerzony podpis z przydziałami, przejścia stanów)
    ↓
ActivateBestChain (obsługa reorgów, rozszerzenie łańcucha)
    ↓
Propagacja sieciowa
```

---

## System przydziałów

### Przegląd

Przydziały pozwalają właścicielom plotów delegować prawa kucia na inne adresy, zachowując własność plotów.

**Przypadki użycia:**
- Wydobycie w puli (ploty przydzielone do adresu puli)
- Zimne przechowywanie (klucz wydobywczy oddzielony od własności plotu)
- Wydobycie wielostronowe (współdzielona infrastruktura)

### Architektura przydziałów

**Projekt oparty wyłącznie na OP_RETURN:**
- Przydziały przechowywane w wyjściach OP_RETURN (brak UTXO)
- Brak wymagań wydawania (brak kurzu, brak opłat za trzymanie)
- Śledzone w rozszerzonym stanie CCoinsViewCache
- Aktywowane po okresie opóźnienia (domyślnie: 30 bloków; 4 na regtest)

**Stany przydziałów:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Brak przydziału
    ASSIGNING = 1,   // Przydział oczekuje na aktywację (okres opóźnienia)
    ASSIGNED = 2,    // Przydział aktywny, kucie dozwolone
    REVOKING = 3,    // Cofnięcie oczekuje (okres opóźnienia, nadal aktywny)
    REVOKED = 4      // Cofnięcie zakończone, przydział nieaktywny
};
```

### Tworzenie przydziałów

**Format transakcji:**
```cpp
Transaction {
    inputs: [...]  // co najmniej jedno wejście P2WPKH z adresu plotu (dowodzi własności)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // jeden 44-bajtowy push (ASSIGNMENT_MARKER)
    ]
}
```

**Reguły walidacji:**
1. Wejście musi być podpisane przez właściciela plotu (dowodzi własności): wejście P2WPKH z adresu plotu podpisane zwykłym SIGHASH_ALL
2. OP_RETURN zawiera prawidłowe dane przydziału
3. Plot musi być UNASSIGNED lub REVOKED
4. Brak zduplikowanych oczekujących przydziałów w mempoolu i najwyżej jeden przydział na plot w bloku
5. Opłacona minimalna opłata transakcyjna

**Aktywacja:**
- Przydział staje się ASSIGNING przy wysokości potwierdzenia
- Staje się ASSIGNED po okresie opóźnienia (4 bloki regtest, 30 bloków mainnet)
- Opóźnienie zapobiega szybkim zmianom przydziałów podczas wyścigów bloków

**Implementacja:** `src/pocx/assignments/opcodes.h`, walidacja w ConnectBlock

### Cofanie przydziałów

**Format transakcji:**
```cpp
Transaction {
    inputs: [...]  // co najmniej jedno wejście P2WPKH z adresu plotu (dowodzi własności)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // jeden 24-bajtowy push (REVOCATION_MARKER)
    ]
}
```

**Reguły walidacji:**
1. Taki sam dowód własności jak dla przydziałów
2. Plot musi być ASSIGNED (błąd: `"cannot-revoke-inactive"`); przydziału będącego jeszcze w okresie opóźnienia aktywacji nie można cofnąć
3. Najwyżej jedno cofnięcie na plot w bloku i nie w tym samym bloku co przydział dla tego plotu

**Efekt:**
- Stan przechodzi do REVOKING
- Po `nForgingRevocationDelay` blokach (720 mainnet, 8 regtest) przechodzi do REVOKED
- Właściciel plotu może ponownie kuć, gdy cofnięcie stanie się skuteczne
- Później można utworzyć nowy przydział

### Walidacja przydziałów podczas wydobycia

**Określanie efektywnego podpisującego:**
```cpp
// W walidacji submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// W kuciu bloku
coinbase_script = P2WPKH(effective_signer);  // Nagroda domyślnie idzie tutaj

// W podpisie bloku
signature = effective_signer_key.SignCompact(hash);  // Musi podpisać efektywnym podpisującym
```

**Walidacja bloku:**
```cpp
// W VerifyPoCXBlockCompactSignature (rozszerzona)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Kluczowe właściwości:**
- Dowód zawsze zawiera oryginalny adres plotu
- Podpis musi pochodzić od efektywnego podpisującego
- Coinbase domyślnie płaci efektywnemu podpisującemu (opcjonalny podział `coinbase_outputs`, reszta dla efektywnego podpisującego; niewymuszane przez konsensus)
- Walidacja używa stanu przydziałów przy wysokości bloku

---

## Propagacja sieciowa

### Ogłaszanie bloków

**Standardowy protokół P2P Bitcoina:**
1. Wykuty blok zgłoszony przez `ProcessNewBlock()`
2. Blok zwalidowany i dodany do łańcucha
3. Powiadomienie sieciowe: `m_options.signals->BlockConnected()`
4. Warstwa P2P rozgłasza blok do peerów

**Implementacja:** Standardowe net_processing Bitcoin Core

### Przekazywanie bloków

**Compact Blocks (BIP 152):**
- Używane do efektywnej propagacji bloków
- Początkowo wysyłane tylko ID transakcji
- Peerzy żądają brakujących transakcji

**Przekazywanie pełnych bloków:**
- Fallback gdy compact blocks zawodzą
- Przesyłane kompletne dane bloku

### Reorganizacje łańcucha

**Obsługa reorgów:**
```cpp
// W wątku roboczym schedulera kucia
if (current_tip_hash != stored_tip_hash) {
    // Wykryto reorganizację łańcucha
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Na poziomie blockchainu:**
- Standardowa obsługa reorgów Bitcoin Core
- Najlepszy łańcuch określony przez chainwork
- Odłączone bloki zwracane do mempoola

---

## Szczegóły techniczne

### Zapobieganie zakleszczeniom

**Wzorzec zakleszczenia ABBA (zapobieżony):**
```
Wątek A: cs_main → cs_wallet
Wątek B: cs_wallet → cs_main
```

**Rozwiązanie:**
1. **submit_nonce:** `cs_main` pobierany na krótko dwukrotnie, nigdy nie trzymany podczas walidacji dowodu
   - `GetNewBlockContext()` obsługuje blokowanie wewnętrznie
   - Drugie krótkie pobranie na potrzeby wyszukania przydziału
   - Cała walidacja przed zgłoszeniem do schedulera

2. **Scheduler kucia:** Architektura oparta na kolejce
   - Pojedynczy wątek roboczy (dołączany przy zamykaniu)
   - Świeży kontekst przy każdym dostępie
   - `cs_main` pobierany tylko na czas krótkich odczytów końcówki, nigdy podczas trzymania `cs_wallet`

3. **Sprawdzenia portfela:** Wykonywane przed kosztownymi operacjami
   - Wczesne odrzucenie jeśli brak klucza
   - Oddzielone od dostępu do stanu blockchainu

### Optymalizacje wydajności

**Walidacja z szybkim niepowodzeniem:**
```
1. Sprawdzenia formatu (natychmiastowe)
2. Walidacja kontekstu (lekka)
3. Weryfikacja portfela (lokalna)
4. Walidacja dowodu (kosztowna SIMD)
```

**Pojedyncze pobranie kontekstu:**
- Jedno wywołanie `GetNewBlockContext()` na zgłoszenie
- Cachuj wyniki dla wielu sprawdzeń
- Jedno dodatkowe krótkie pobranie cs_main (wyszukanie przydziału w RPC, czas końcówki w schedulerze kucia)

**Wydajność kolejki:**
- Lekka struktura zgłoszenia
- Brak base_target/deadline w kolejce (przeliczane na świeżo)
- Minimalny footprint pamięci

### Obsługa nieaktualności

**"Głupi" projekt schedulera:**
- Brak subskrypcji zdarzeń interfejsu walidacji (jedynym punktem zaczepienia jest callback kucia obronnego wywoływany z walidacji nagłówka)
- Leniwa walidacja gdy potrzebna
- Ciche odrzucanie nieaktualnych zgłoszeń

**Korzyści:**
- Prosta architektura
- Brak złożonej synchronizacji
- Odporny na przypadki brzegowe

**Obsługiwane przypadki brzegowe:**
- Zmiany hasha końcówki (nowy blok, nowa wysokość, nowa sygnatura generacji) → odrzuć
- Zmiany base target → przelicz deadline
- Reorgi → zresetuj stan kucia

### Szczegóły kryptograficzne

**Sygnatura generacji:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hash podpisu bloku:**
```cpp
// Używa HashWriter (podwójny SHA256) z serializacją Bitcoina (ciągi z prefiksem długości)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // podwójny SHA256
```

**Format kompaktowego podpisu:**
- 65 bajtów: [recovery_id][r][s]
- Pozwala na odzyskanie klucza publicznego
- Używany dla wydajności przestrzennej

**ID konta:**
- 20-bajtowy HASH160 skompresowanego klucza publicznego
- Ten sam 20-bajtowy hash klucza co program witness P2WPKH; PoCX akceptuje wyłącznie adresy P2WPKH (bech32)

### Znane ograniczenia

1. Brak metryk wydajności (częstotliwości zgłoszeń, rozkłady deadline'ów)
2. Brak szczegółowej kategoryzacji błędów dla górników
3. Ograniczone zapytania o stan schedulera kucia (aktualny deadline, głębokość kolejki)

---

## Odniesienia do kodu

**Główne implementacje:**
- Interfejs RPC: `src/pocx/rpc/mining.cpp`
- Kolejka kucia: `src/pocx/mining/scheduler.cpp`
- Walidacja dowodu: `src/pocx/consensus/proof.cpp`
- Walidacja podpisu: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Walidacja bloku: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Logika przydziałów: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Zarządzanie kontekstem: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Struktury danych:**
- Format bloku: `src/primitives/block.h`
- Parametry konsensusu: `src/consensus/params.h`
- Śledzenie przydziałów: `src/coins.h` (rozszerzenia CCoinsViewCache)

---

## Dodatek: Specyfikacje algorytmów

### Formuła Time Bending

**Definicja matematyczna:**
```
raw_deadline = quality / base_target  (surowy)

time_bended_deadline = scale * (raw_deadline)^(1/3)

gdzie:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementacja:**
- Arytmetyka stałoprzecinkowa (format Q42)
- Obliczenie pierwiastka sześciennego tylko na liczbach całkowitych
- Zoptymalizowana dla arytmetyki 256-bitowej

### Obliczanie jakości

**Proces:**
1. Wyznacz indeks scoopa (0–4095) z sygnatury generacji i wysokości
2. Uzyskaj ten scoop nonce'a na zadeklarowanym poziomie skalowania: górnik odczytuje go z plotu, walidator generuje go ponownie (XOR 2^poziom bazowych nonce'ów)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Wynikiem jest jakość (niższa jest lepsza)

**Skalowanie:**
- Poziom X0: Bazowy POC2 (teoretyczny)
- Poziom X1: Bazowy XOR-transpose
- Poziom Xn: 2^(n-1) × osadzona praca X1
- Wyższe skalowanie = więcej pracy przy generowaniu plotu

### Dostosowanie base target

**Dostosowanie przy każdym bloku:**
1. Oblicz średnią kroczącą ostatnich base targetów
2. Oblicz faktyczny czas vs docelowy czas dla okna kroczącego
3. Dostosuj base target proporcjonalnie
4. Ogranicz aby zapobiec ekstremalnym wahaniom

**Formuła:**
```
avg_base_target = moving_average(recent base targets)

// Korekta hybrydowa: czas zegarowy skorygowany o zgięte deadline'y
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target każdego bloku w oknie (jego surowy, niezgięty deadline)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // nigdy łatwiej niż w genesis
new_base_target = max(new_base_target, 1)
```

Blok następujący po genesis używa base targetu genesis bez zmian.

---

*Ta dokumentacja odzwierciedla implementację konsensusu PoCX według stanu z v31.3.1-pocx (grudzień 2026).*

---

[← Poprzedni: Format plot](2-plot-format.md) | [📘 Spis treści](index.md) | [Dalej: Przydziały kucia →](4-forging-assignments.md)
