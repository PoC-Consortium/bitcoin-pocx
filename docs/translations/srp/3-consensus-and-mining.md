[← Претходно: Формат плотова](2-plot-format.md) | [📘 Садржај](index.md) | [Следеће: Додељивања ковања →](4-forging-assignments.md)

---

# Поглавље 3: Bitcoin-PoCX консензус и процес рударења

Комплетна техничка спецификација PoCX (Proof of Capacity нове генерације) механизма консензуса и процеса рударења интегрисаног у Bitcoin Core.

---

## Садржај

1. [Преглед](#преглед)
2. [Архитектура консензуса](#архитектура-консензуса)
3. [Процес рударења](#процес-рударења)
4. [Валидација блока](#валидација-блока)
5. [Систем додељивања](#систем-додељивања)
6. [Мрежно ширење](#мрежно-ширење)
7. [Технички детаљи](#технички-детаљи)
8. [Додатак: Спецификације алгоритама](#додатак-спецификације-алгоритама)

---

## Преглед

Bitcoin-PoCX имплементира чист механизам консензуса заснован на Proof of Capacity као комплетну замену за Bitcoin-ов Proof of Work. Ово је нови ланац без захтева за компатибилношћу уназад.

**Кључне особине:**
- **Енергетски ефикасан:** Рударење користи унапред генерисане плот датотеке уместо рачунарског хеширања
- **Рокови савијени временом:** Трансформација дистрибуције (експоненцијална→Вејбулова, параметар облика k=3) смањује варијансу времена блока уз очување просека од 120 секунди
- **Подршка за додељивање:** Власници плотова могу делегирати права ковања другим адресама
- **Нативна C++ интеграција:** Криптографски алгоритми имплементирани у C++ за валидацију консензуса

**Ток рударења:**
```
Спољни рудар → get_mining_info → Израчунај nonce → submit_nonce →
Ред чекања ковача → Чекање рока → Ковање блока → Мрежно ширење →
Валидација блока → Продужење ланца
```

---

## Архитектура консензуса

### Структура блока

PoCX блокови проширују Bitcoin-ову структуру блока са додатним пољима консензуса:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed плота (32 бајта)
    std::array<uint8_t, 20> account_id;       // Адреса плота (20-бајтни hash160)
    uint32_t compression;                     // Ниво скалирања; мора бити унутар [min, target] за висину блока (данас 1-2, највише 7)
    uint64_t nonce;                           // Nonce рударења (64-бит)
    uint64_t quality;                         // Пријављени квалитет (излаз PoC хеша)
};

class CBlockHeader {
    // Стандардна Bitcoin поља
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX поља консензуса (замењују nBits и nNonce)
    int nHeight;                              // Висина блока (валидација без контекста)
    uint256 generationSignature;              // Генерацијски потпис (ентропија рударења)
    uint64_t nBaseTarget;                     // Параметар тежине (инверзна тежина)
    PoCXProof pocxProof;                      // Доказ рударења

    // Поља потписа блока
    std::array<uint8_t, 33> vchPubKey;        // Компресован јавни кључ (33 бајта)
    std::array<uint8_t, 65> vchSignature;     // Компактни потпис (65 бајтова)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Трансакције
};
```

**Напомена:** Потпис (`vchSignature`) је искључен из израчунавања хеша блока да би се спречила малеабилност.

**Имплементација:** `src/primitives/block.h`

### Генерацијски потпис

Генерацијски потпис креира ентропију за рударење и спречава нападе израчунавањем унапред.

**Израчунавање:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Генезис блок:** Користи хардкодирани иницијални генерацијски потпис

**Имплементација:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (позива се из `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Базни циљ (тежина)

Базни циљ је инверзија тежине — више вредности значе лакше рударење.

**Алгоритам подешавања:**
- Циљано време блока: 120 секунди (све мреже)
- Интервал подешавања: Сваки блок
- Користи покретни просек недавних базних циљева
- Ограничен да спречи екстремне промене тежине

**Имплементација:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (израчунава се у `src/node/blockstorage.cpp` када се креира унос индекса блока и кешира као `CBlockIndex::nNextBaseTarget`); величина прозора у `src/consensus/params.h`

### Нивои скалирања

PoCX подржава скалабилни доказ рада у плот датотекама кроз нивое скалирања (Xn).

У коду, RPC пољима и називима грешака ниво скалирања се зове *compression* (компресија) (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Обе речи значе исто.

**Динамичке границе:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Минимални прихваћен ниво
    uint32_t nPoCXTargetCompression;  // Препоручени ниво
};
```

**Распоред повећања скалирања:**
- На преполовљавањима 1, 3, 7, 15 и 31 (приближно године 4, 12, 28, 60 и 124) минимални и циљани ниво се повећавају за по 1
- Одржава сигурносну маргину између трошкова креирања плота и претраживања
- Максимални ниво скалирања: 7 (циљани = минимални + 1, при чему минимални достиже највише 6)

**Имплементација:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Процес рударења

### 1. Преузимање информација о рударењу

**RPC команда:** `get_mining_info`

**Процес:**
1. Позови `GetNewBlockContext(chainman)` да преузмеш тренутно стање блокчејна
2. Израчунај динамичке границе компресије за тренутну висину
3. Врати параметре рударења

**Одговор:**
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

Приказана су само PoCX-специфична поља. Одговор садржи и стандардна поља `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` и опционо `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Имплементација:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Напомене:**
- `cs_main` се држи током целог позива
- `target_quality` је увек максимум uint64 (не користи се)
- `block_hash` је хеш врха; мора се поновити у `submit_nonce` и представља индикатор застарелости

### 2. Спољно рударење

**Одговорности спољног рудара:**
1. Читај плот датотеке са диска
2. Израчунај scoop на основу генерацијског потписа и висине
3. Пронађи nonce са најбољим роком
4. Пошаљи на чвор преко `submit_nonce`

**Формат плот датотеке:**
- Заснован на POC2 формату (Burstcoin)
- Побољшан са безбедносним исправкама и побољшањима скалабилности

**Имплементација рудара:** Спољна (нпр. заснована на Scavenger)

### 3. Слање nonce-а и валидација

**RPC команда:** `submit_nonce`

**Параметри:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (опционо)
```

- `raw_quality` је саветодаван: чвор поново израчунава квалитет и не користи послату вредност
- `coinbase_outputs` је опциона подела исплате пула, низ елемената `{address, amount_sat}`

**Резултат:** `{ "raw_quality": ..., "poc_time": ... }` (израчунати квалитет и време ковања савијено временом у секундама)

**Ток валидације (оптимизован редослед):**

#### Корак 1: Брза валидација формата
```cpp
// ID налога: 40 хекс карактера = 20 бајтова
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 хекс карактера = 32 бајта
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Корак 2: Преузимање контекста
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Враћа: height, generation_signature, base_target, block_hash
```

**Закључавање:** `cs_main` се узима накратко током преузимања контекста и верификације новчаника

#### Корак 3: Валидација контекста
```cpp
// Провера висине
if (height != context.height) reject;

// Провера хеша блока
if (block_hash != context.block_hash) reject;

// Провера генерацијског потписа
if (submitted_gen_sig != context.generation_signature) reject;

// Провера базног циља
if (base_target != context.base_target) reject;
```

#### Корак 4: Верификација новчаника
```cpp
// Одреди ефективног потписника (узимајући у обзир додељивања)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Провери у сваком учитаном новчанику приватни кључ ефективног потписника
// haveAccountKey() враћа Available, Locked или Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Подршка за додељивање:** Власник плота може доделити права ковања другој адреси. Новчаник мора имати кључ за ефективног потписника, не обавезно за власника плота. Довољан је један новчаник са доступним кључем; закључан новчаник се пријављује посебно како би га оператер могао откључати.

#### Корак 5: Валидација компресије
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Корак 6: Валидација доказа
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 бајтова
    block_height,
    nonce,
    seed,                // 32 бајта
    compression,
    &result             // Излаз: quality
);
```

**Алгоритам:**
1. Декодирај генерацијски потпис из хекса
2. Израчунај квалитет на наведеном нивоу компресије
3. Израчунај сирови рок = quality / base_target (без провере прага)
4. Врати сирову вредност квалитета

**Имплементација:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Корак 7: Израчунавање савијања времена
```cpp
// Сирови рок подешен тежином (секунде)
uint64_t raw_deadline = quality / base_target;

// Рок савијен временом (секунде), враћа се рудару као poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Формула савијања времена:**
```
Y = scale * (X^(1/3))
где:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Сврха:** Трансформише експоненцијалну у Вејбулову (параметар облика k=3) дистрибуцију. Веома добра решења се кују касније (мрежа има времена да скенира своје дискове), а лоша решења се кују раније. Тиме се скраћују дуги блокови уз очување просека од 120 секунди.

**Имплементација:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Корак 8: Слање ковачу
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // једини индикатор застарелости
    coinbase_outputs  // опциона подела исплате пула (празно = један излаз)
);
```

**Дизајн заснован на реду чекања:**
- Слање се додаје у ред чекања (одбија се ако је ред пун — `MAX_QUEUE_SIZE` = 1000, грешка `"Submission queue is full, please try again later"`)
- RPC се одмах враћа
- Радна нит обрађује асинхроно

**Имплементација:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Обрада реда чекања ковача

**Архитектура:**
- Једна трајна радна нит
- FIFO ред чекања за слање
- Стање ковања заштићено са `m_forging_mutex` (уписује га радна нит, чита га callback дефанзивног ковања из валидације)
- `cs_main` се узима само накратко, никада се не држи током чекања

**Главна петља радне нити:**
```cpp
while (!shutdown) {
    // 1. Захтев за дефанзивно ковање (највиши приоритет)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Провери за слања у реду чекања
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Чекај рок или ново слање
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // буди се најмање сваких 30 секунди
    }
}
```

**Дефанзивно ковање:** Када стигне конкурентски блок за исти врх, валидација позива `TryDefensiveForge()` преко регистрованог callback-а. Ако локално решење има бољи (нижи) квалитет, радна нит кује одмах уместо да чека свој рок, а долазећи блок се одбија са `"pocx-defensive-forge"`. Видети [Поглавље 5: Синхронизација времена и безбедност](5-timing-security.md#механизам-дефанзивног-ковања).

**Логика ProcessSubmission:**
```
1. Добави свеж контекст: GetNewBlockContext(*chainman)

2. Провера застарелости (тихо одбацивање):
   - неподударање block_hash → одбаци (покрива висину, gen_sig и реорге)

3. Израчунај рок савијен временом:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Поређење квалитета (ниже = боље):
   - Ако је quality >= current_best за исти врх → одбаци

5. Ажурирај стање ковања:
   - Откажи постојеће ковање (ако је пронађено боље)
   - Складишти: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Израчунај: forge_time = tip_block_time + deadline
   - Складишти хеш врха за детекцију реорга
```

**Имплементација:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Чекање рока и ковање блока

**WaitForDeadlineOrNewSubmission:**

**Услови чекања:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Када је рок достигнут - валидација свежег контекста:**
```
1. Добави тренутни контекст: GetNewBlockContext(*chainman)

2. Валидација хеша врха (покрива висину, gen_sig и реорге):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Гранични случај базног циља:
   if (forging_base_target != current_base_target) {
       // Прерачунај рок са новим базним циљем
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Чекај поново
   }

4. Све важи → ForgeBlock()
```

**Процес ForgeBlock:**

```
1. Одреди ефективног потписника (подршка за додељивање):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Креирај coinbase скрипту:
   coinbase_script = P2WPKH(effective_signer);  // Плаћа ефективном потписнику

3. Креирај шаблон блока:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Опциона подела исплате пула:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // остатак ефективном потписнику

5. Додај PoCX доказ:
   block.pocxProof.account_id = plot_address;    // Оригинална адреса плота
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Прерачунај merkle корен:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Само дефанзивно ковање: помери nTime унапред на оригинални рок (пре потписивања)

8. Потпиши блок (wallet->signPoCXBlock):
   // Користи кључ ефективног потписника (може бити другачији од власника плота)
   block.vchPubKey = effective_signer_pubkey;    // поставља се прво, хеш блока га покрива
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Пошаљи у ланац:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Руковање резултатом:
   if (accepted) {
       log_success();
       reset_forging_state();  // Спремно за следећи блок
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Имплементација:**
- Оркестрација: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Кораци 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Потписивање: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Кључне дизајнерске одлуке:**
- Coinbase подразумевано плаћа ефективном потписнику (један излаз, поштује додељивања); опциона подела `coinbase_outputs` плаћа наведене излазе и шаље остатак ефективном потписнику. Одредиште coinbase-а није наметнуто консензусом
- Доказ садржи оригиналну адресу плота (за валидацију)
- Потпис од кључа ефективног потписника (доказ власништва)
- Креирање шаблона укључује mempool трансакције аутоматски

---

## Валидација блока

### Ток валидације долазећег блока

Када се блок прими од мреже или пошаље локално, пролази кроз валидацију у више фаза:

### Фаза 1: Валидација заглавља (CheckBlockHeader)

**Валидација без контекста:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX валидација (када је ENABLE_POCX дефинисан, fCheckPOW постављен и висина > 0):**

1. **Валидација потписа**: Верификуј потпис блока преко `VerifyPoCXBlockCompactSignature()` (грешка: `"bad-pocx-sig"`)
2. **Провера опсега компресије**: Верификуј да је `compression` унутар граница из `GetPoCXCompressionBounds()` (грешка: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Потпуна валидација PoC доказа преко `ValidateProofOfCapacity()` (грешка: `"bad-pocx-proof"`)
4. **Подударање квалитета**: Послати квалитет мора одговарати израчунатом квалитету (грешка: `"bad-pocx-quality-mismatch"`)

Кораци 3 и 4 се прескачу када је постављен `skip_pocx_proof`, тј. када је доказ заглавља већ валидиран (групна валидација током синхронизације заглавља, `src/pocx/consensus/batch_validation.cpp`). На regtest-у се уместо њих прихвата детерминистички синтетички доказ (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Имплементација:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Фаза 2: Валидација блока (CheckBlock)

**Валидира:**
- Тачност merkle корена
- Валидност трансакција
- Захтеви coinbase-а
- Ограничења величине блока
- Стандардна Bitcoin правила консензуса

**Имплементација:** `src/validation.cpp:CheckBlock()`

### Фаза 3: Контекстуална валидација заглавља (ContextualCheckBlockHeader)

**PoCX-специфична валидација:**

```cpp
#ifdef ENABLE_POCX
    // Корак 1: Валидирај висину блока
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Корак 2: Валидирај генерацијски потпис
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Корак 3: Валидирај базни циљ
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Корак 4: Временска ознака није предалеко у будућности (MAX_FUTURE_BLOCK_TIME = 15 секунди)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Корак 5: Временска ознака не иде уназад
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Корак 6: Верификуј тајминг рока (рок савијен временом <= протекло време)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Корак 7: Дефанзивно ковање (није правило валидности, пир се не кажњава)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Кораци валидације:**
1. **Висина:** Мора бити претходна висина + 1
2. **Генерацијски потпис:** Мора одговарати вредности израчунатој из претходног блока
3. **Базни циљ:** Мора одговарати унапред израчунатој вредности из претходног блока
4. **Ограничење будућности:** Временска ознака највише 15 секунди испред локалног сата
5. **Монотоно време:** Временска ознака није ранија од оне претходног блока
6. **Тајминг рока:** Рок савијен временом мора бити ≤ протеклог времена
7. **Дефанзивно ковање:** Блок се одбија ако локални ковач има боље решење за исти врх (видети [Поглавље 5](5-timing-security.md#механизам-дефанзивног-ковања))

**Имплементација:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Фаза 4: Повезивање блока (ConnectBlock)

**Потпуна контекстуална валидација:**

```cpp
#ifdef ENABLE_POCX
    // Проширена валидација потписа са подршком за додељивање
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Проширена валидација потписа:**
1. Изврши основну валидацију потписа
2. Извуци ID налога из повраћеног pubkey-а
3. Добави ефективног потписника за адресу плота: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Верификуј да налог pubkey-а одговара ефективном потписнику

**Логика додељивања:**
```cpp
// Чиста функција: позивалац разрешава додељивање преко
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) и прослеђује га
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Врати додељеног потписника
    }

    return plotAddress;  // Нема додељивања - власник плота потписује
}
```

**Имплементација:**
- Повезивање: `src/validation.cpp:ConnectBlock()`
- Проширена валидација: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Логика додељивања: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Фаза 5: Активација ланца

**Ток ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Валидирај и сачувај на диск
    2. ActivateBestChain → Ажурирај врх ланца ако је ово најбољи ланац
    3. Обавести мрежу о новом блоку
```

**Имплементација:** `src/validation.cpp:ProcessNewBlock()`

### Резиме валидације

**Комплетна путања валидације:**
```
Прими блок
    ↓
CheckBlockHeader (потпис, компресија, PoC доказ, подударање квалитета)
    ↓
CheckBlock (трансакције, merkle)
    ↓
ContextualCheckBlockHeader (висина, gen sig, базни циљ, рок)
    ↓
ConnectBlock (проширени потпис са додељивањима, прелази стања)
    ↓
ActivateBestChain (руковање реоргом, продужење ланца)
    ↓
Мрежно ширење
```

---

## Систем додељивања

### Преглед

Додељивања омогућавају власницима плотова да делегирају права ковања другим адресама док задржавају власништво над плотом.

**Случајеви употребе:**
- Рударење у пулу (плотови се додељују адреси пула)
- Хладно складиштење (кључ за рударење одвојен од власништва над плотом)
- Вишестраначко рударење (дељена инфраструктура)

### Архитектура додељивања

**Дизајн искључиво на OP_RETURN:**
- Додељивања складиштена у OP_RETURN излазима (без UTXO)
- Без захтева за трошење (без прашине, без накнада за држање)
- Праћено у проширеном стању CCoinsViewCache
- Активирано након периода кашњења (подразумевано: 30 блокова; 4 на regtest-у)

**Стања додељивања:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Нема додељивања
    ASSIGNING = 1,   // Додељивање чека активацију (период кашњења)
    ASSIGNED = 2,    // Додељивање активно, ковање дозвољено
    REVOKING = 3,    // Опозив у току (период кашњења, још увек активно)
    REVOKED = 4      // Опозив завршен, додељивање више није активно
};
```

### Креирање додељивања

**Формат трансакције:**
```cpp
Transaction {
    inputs: [...]  // барем један P2WPKH улаз са адресе плота (доказује власништво)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // један push од 44 бајта (ASSIGNMENT_MARKER)
    ]
}
```

**Правила валидације:**
1. Улаз мора бити потписан од стране власника плота (доказује власништво): P2WPKH улаз са адресе плота потписан обичним SIGHASH_ALL
2. OP_RETURN садржи валидне податке о додељивању
3. Плот мора бити UNASSIGNED или REVOKED
4. Без дуплираних додељивања у mempool-у која чекају, и највише једно додељивање по плоту у блоку
5. Минимална накнада за трансакцију плаћена

**Активација:**
- Додељивање постаје ASSIGNING на висини потврде
- Постаје ASSIGNED након периода кашњења (4 блока regtest, 30 блокова mainnet)
- Кашњење спречава брзо поновно додељивање током трка блокова

**Имплементација:** `src/pocx/assignments/opcodes.h`, валидација у ConnectBlock

### Опозивање додељивања

**Формат трансакције:**
```cpp
Transaction {
    inputs: [...]  // барем један P2WPKH улаз са адресе плота (доказује власништво)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // један push од 24 бајта (REVOCATION_MARKER)
    ]
}
```

**Правила валидације:**
1. Исти доказ власништва као за додељивања
2. Плот мора бити ASSIGNED (грешка: `"cannot-revoke-inactive"`); додељивање које је још у кашњењу активације не може се опозвати
3. Највише један опозив по плоту у блоку, и не у истом блоку са додељивањем за тај плот

**Ефекат:**
- Стање прелази у REVOKING
- Након `nForgingRevocationDelay` блокова (720 mainnet, 8 regtest) прелази у REVOKED
- Власник плота може поново ковати када опозив ступи на снагу
- После тога може креирати ново додељивање

### Валидација додељивања током рударења

**Одређивање ефективног потписника:**
```cpp
// У валидацији submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// У ковању блока
coinbase_script = P2WPKH(effective_signer);  // Награда подразумевано иде овде

// У потпису блока
signature = effective_signer_key.SignCompact(hash);  // Мора потписати ефективни потписник
```

**Валидација блока:**
```cpp
// У VerifyPoCXBlockCompactSignature (проширено)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Кључне особине:**
- Доказ увек садржи оригиналну адресу плота
- Потпис мора бити од ефективног потписника
- Coinbase подразумевано плаћа ефективном потписнику (опциона подела `coinbase_outputs`, остатак ефективном потписнику; није наметнуто консензусом)
- Валидација користи стање додељивања на висини блока

---

## Мрежно ширење

### Објављивање блока

**Стандардни Bitcoin P2P протокол:**
1. Исковани блок послат преко `ProcessNewBlock()`
2. Блок валидиран и додат у ланац
3. Мрежно обавештење: `m_options.signals->BlockConnected()`
4. P2P слој емитује блок пировима

**Имплементација:** Стандардна Bitcoin Core net_processing

### Релеј блокова

**Компактни блокови (BIP 152):**
- Користе се за ефикасно ширење блокова
- Само ID-ови трансакција се шаљу иницијално
- Пирови захтевају трансакције које недостају

**Релеј пуних блокова:**
- Резервна опција када компактни блокови не успеју
- Преносе се комплетни подаци блока

### Реорганизације ланца

**Руковање реорганизацијом:**
```cpp
// У радној нити ковача
if (current_tip_hash != stored_tip_hash) {
    // Детектована реорганизација ланца
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**На нивоу блокчејна:**
- Стандардно Bitcoin Core руковање реорганизацијом
- Најбољи ланац одређен chainwork-ом
- Искључени блокови враћени у mempool

---

## Технички детаљи

### Превенција мртве петље

**ABBA образац мртве петље (спречен):**
```
Нит A: cs_main → cs_wallet
Нит B: cs_wallet → cs_main
```

**Решење:**
1. **submit_nonce:** `cs_main` се узима накратко два пута, никада се не држи током валидације доказа
   - `GetNewBlockContext()` рукује закључавањем интерно
   - Друго кратко преузимање за претрагу додељивања
   - Сва валидација пре слања ковачу

2. **Ковач:** Архитектура заснована на реду чекања
   - Једна радна нит (спаја се при гашењу)
   - Свеж контекст при сваком приступу
   - `cs_main` се узима само за кратке претраге врха, никада док се држи `cs_wallet`

3. **Провере новчаника:** Извршавају се пре скупих операција
   - Рано одбацивање ако кључ није доступан
   - Одвојено од приступа стању блокчејна

### Оптимизације перформанси

**Валидација са брзим неуспехом:**
```
1. Провере формата (тренутно)
2. Валидација контекста (лагана)
3. Верификација новчаника (локална)
4. Валидација доказа (скупа SIMD)
```

**Једно преузимање контекста:**
- Један позив `GetNewBlockContext()` по слању
- Кеширање резултата за више провера
- Још једно кратко преузимање cs_main (претрага додељивања у RPC-у, време врха у ковачу)

**Ефикасност реда чекања:**
- Лагана структура слања
- Без base_target/deadline у реду чекања (прерачунава се свеже)
- Минимални меморијски отисак

### Руковање застарелошћу

**„Глуп" дизајн ковача:**
- Без претплата на догађаје интерфејса валидације (једини hook је callback дефанзивног ковања који се позива из валидације заглавља)
- Лења валидација када је потребна
- Тиха одбацивања застарелих слања

**Предности:**
- Једноставна архитектура
- Без сложене синхронизације
- Робустно против граничних случајева

**Руковање граничним случајевима:**
- Промене хеша врха (нови блок, нова висина, нови генерацијски потпис) → одбаци
- Промене базног циља → прерачунај рок
- Реорганизације → ресетуј стање ковања

### Криптографски детаљи

**Генерацијски потпис:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Хеш потписа блока:**
```cpp
// Користи HashWriter (double-SHA256) са Bitcoin серијализацијом (стрингови са префиксом дужине)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Формат компактног потписа:**
- 65 бајтова: [recovery_id][r][s]
- Омогућава поврат јавног кључа
- Користи се ради ефикасности простора

**ID налога:**
- 20-бајтни HASH160 компресованог јавног кључа
- Исти 20-бајтни хеш кључа као P2WPKH witness програм; PoCX прихвата само P2WPKH (bech32) адресе

### Позната ограничења

1. Без метрика перформанси (стопе слања, дистрибуције рокова)
2. Без детаљне категоризације грешака за рударе
3. Ограничено упитивање статуса ковача (тренутни рок, дубина реда чекања)

---

## Референце кода

**Основне имплементације:**
- RPC интерфејс: `src/pocx/rpc/mining.cpp`
- Ред чекања ковача: `src/pocx/mining/scheduler.cpp`
- Валидација доказа: `src/pocx/consensus/proof.cpp`
- Валидација потписа: `src/pocx/consensus/signature.cpp`
- Савијање времена: `src/pocx/algorithms/time_bending.cpp`
- Валидација блока: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Логика додељивања: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Управљање контекстом: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Структуре података:**
- Формат блока: `src/primitives/block.h`
- Параметри консензуса: `src/consensus/params.h`
- Праћење додељивања: `src/coins.h` (проширења CCoinsViewCache)

---

## Додатак: Спецификације алгоритама

### Формула савијања времена

**Математичка дефиниција:**
```
raw_deadline = quality / base_target  (сирово)

time_bended_deadline = scale * (raw_deadline)^(1/3)

где:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Имплементација:**
- Аритметика са фиксном тачком (Q42 формат)
- Израчунавање кубног корена само целим бројевима
- Оптимизовано за 256-битну аритметику

### Израчунавање квалитета

**Процес:**
1. Изведи индекс scoop-а (0–4095) из генерацијског потписа и висине
2. Прибави тај scoop nonce-а на пријављеном нивоу скалирања: рудар га чита из плота, валидатор га поново генерише (XOR од 2^level базних nonce-ова)
3. Хеш: `Shabal256Lite(scoop_data, generation_signature)`
4. Резултат је квалитет (нижи је бољи)

**Скалирање:**
- Ниво X0: POC2 основа (теоријски)
- Ниво X1: XOR-transpose основа
- Ниво Xn: 2^(n-1) × X1 рад уграђен
- Веће скалирање = више рада генерисања плота

### Подешавање базног циља

**Подешавање на сваком блоку:**
1. Израчунај покретни просек недавних базних циљева
2. Израчунај стварни временски распон у односу на циљани за клизни прозор
3. Подеси базни циљ пропорционално
4. Ограничи да спречи екстремне промене

**Формула:**
```
avg_base_target = moving_average(недавни базни циљеви)

// Хибридна корекција: стварно протекло време кориговано савијеним роковима
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target сваког блока у прозору (његов сирови, несавијени рок)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // никада лакше од генезиса
new_base_target = max(new_base_target, 1)
```

Блок који следи након генезиса користи генезис базни циљ непромењен.

---

*Ова документација одражава имплементацију PoCX консензуса закључно са v31.3.1-pocx (децембар 2026).*

---

[← Претходно: Формат плотова](2-plot-format.md) | [📘 Садржај](index.md) | [Следеће: Додељивања ковања →](4-forging-assignments.md)
