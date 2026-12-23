[← Назад: Формат на Plot файловете](2-plot-format.md) | [📘 Съдържание](index.md) | [Напред: Делегиране на коване →](4-forging-assignments.md)

---

# Глава 3: Bitcoin-PoCX консенсус и процес на копаене

Пълна техническа спецификация на консенсусния механизъм PoCX (Proof of Capacity от ново поколение) и процеса на копаене, интегрирани в Bitcoin Core.

---

## Съдържание

1. [Преглед](#преглед)
2. [Архитектура на консенсуса](#архитектура-на-консенсуса)
3. [Процес на копаене](#процес-на-копаене)
4. [Валидация на блокове](#валидация-на-блокове)
5. [Система за делегиране](#система-за-делегиране)
6. [Мрежово разпространение](#мрежово-разпространение)
7. [Технически детайли](#технически-детайли)
8. [Приложение: Спецификации на алгоритми](#приложение-спецификации-на-алгоритми)

---

## Преглед

Bitcoin-PoCX имплементира чист Proof of Capacity консенсусен механизъм като пълна замяна на Bitcoin Proof of Work. Това е нова верига без изисквания за обратна съвместимост.

**Ключови свойства:**
- **Енергийно ефективен:** Копаенето използва предварително генерирани plot файлове вместо изчислително хеширане
- **Time-Bended крайни срокове:** Трансформация на разпределението (експоненциално→Weibull, shape k=3) намалява вариацията на времето между блоковете, като запазва средната стойност от 120 секунди
- **Поддръжка на делегиране:** Собствениците на plot файлове могат да делегират правата за коване на други адреси
- **Нативна C++ интеграция:** Криптографски алгоритми, имплементирани в C++ за консенсусна валидация

**Поток на копаене:**
```
Външен миньор → get_mining_info → Изчисляване на Nonce → submit_nonce →
Опашка на ковача → Изчакване на краен срок → Изковаване на блок → Мрежово разпространение →
Валидация на блок → Разширяване на веригата
```

---

## Архитектура на консенсуса

### Структура на блок

PoCX блоковете разширяват структурата на Bitcoin блок с допълнителни консенсусни полета:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed на plot (32 байта)
    std::array<uint8_t, 20> account_id;       // Адрес на plot (20-байтов hash160)
    uint32_t compression;                     // Ниво на мащабиране; трябва да е в [min, target] за височината на блока (днес 1-2, най-много 7)
    uint64_t nonce;                           // Nonce за копаене (64-бит)
    uint64_t quality;                         // Декларирано качество (изход на PoC хеш)
};

class CBlockHeader {
    // Стандартни Bitcoin полета
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX консенсусни полета (заместват nBits и nNonce)
    int nHeight;                              // Височина на блок (валидация без контекст)
    uint256 generationSignature;              // Генерационен подпис (ентропия за копаене)
    uint64_t nBaseTarget;                     // Параметър за трудност (обратна трудност)
    PoCXProof pocxProof;                      // Доказателство за копаене

    // Полета за подпис на блок
    std::array<uint8_t, 33> vchPubKey;        // Компресиран публичен ключ (33 байта)
    std::array<uint8_t, 65> vchSignature;     // Компактен подпис (65 байта)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Транзакции
};
```

**Забележка:** Подписът (`vchSignature`) е изключен от изчисляването на хеша на блока, за да се предотврати податливост.

**Имплементация:** `src/primitives/block.h`

### Генерационен подпис

Генерационният подпис създава ентропия за копаене и предотвратява атаки с предварително изчисляване.

**Изчисляване:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Генезис блок:** Използва твърдо кодиран начален генерационен подпис

**Имплементация:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (извиква се от `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Базова цел (трудност)

Базовата цел е обратната на трудността — по-високи стойности означават по-лесно копаене.

**Алгоритъм за корекция:**
- Целево време на блок: 120 секунди (всички мрежи)
- Интервал на корекция: Всеки блок
- Използва плаваща средна на последните базови цели
- Ограничена, за да предотврати екстремни промени в трудността

**Имплементация:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (изчислява се в `src/node/blockstorage.cpp` при създаване на запис в индекса на блоковете и се кешира като `CBlockIndex::nNextBaseTarget`); размер на прозореца в `src/consensus/params.h`

### Нива на мащабиране

PoCX поддържа мащабируем proof-of-work в plot файлове чрез нива на мащабиране (Xn).

В кода, RPC полетата и имената на грешките нивото на мащабиране се нарича *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Двете думи означават едно и също.

**Динамични граници:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Минимално приемано ниво
    uint32_t nPoCXTargetCompression;  // Препоръчително ниво
};
```

**График за увеличаване на мащабирането:**
- При halvings 1, 3, 7, 15 и 31 (приблизително години 4, 12, 28, 60 и 124) минималното и целевото ниво се повишават с по 1
- Поддържа предпазен марж между разходите за създаване и търсене на plot файлове
- Максимално ниво на мащабиране: 7 (целево = минимално + 1, като минималното спира на 6)

**Имплементация:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Процес на копаене

### 1. Извличане на информация за копаене

**RPC команда:** `get_mining_info`

**Процес:**
1. Извикване на `GetNewBlockContext(chainman)` за извличане на текущото състояние на блокчейна
2. Изчисляване на динамични граници на компресия за текущата височина
3. Връщане на параметри за копаене

**Отговор:**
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

Показани са само специфичните за PoCX полета. Отговорът съдържа и стандартните полета на `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` и по избор `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Имплементация:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Забележки:**
- `cs_main` се държи през цялото време на извикването
- `target_quality` винаги е максималната стойност на uint64 (не се използва)
- `block_hash` е хешът на върха; той трябва да бъде върнат в `submit_nonce` и е индикаторът за остарялост

### 2. Външно копаене

**Отговорности на външния миньор:**
1. Четене на plot файлове от диска
2. Изчисляване на scoop на базата на генерационен подпис и височина
3. Намиране на nonce с най-добър краен срок
4. Подаване към възела чрез `submit_nonce`

**Формат на Plot файл:**
- Базиран на POC2 формат (Burstcoin)
- Подобрен с поправки за сигурност и подобрения за мащабируемост

**Имплементация на миньор:** Външна (напр. базирана на Scavenger)

### 3. Подаване и валидация на Nonce

**RPC команда:** `submit_nonce`

**Параметри:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (optional)
```

- `raw_quality` е само информативен: възелът преизчислява качеството и не използва подадената стойност
- `coinbase_outputs` е незадължително разпределение на изплащанията на пула — масив от `{address, amount_sat}`

**Резултат:** `{ "raw_quality": ..., "poc_time": ... }` (изчислено качество и time-bended време за коване в секунди)

**Поток на валидация (оптимизиран ред):**

#### Стъпка 1: Бърза валидация на формат
```cpp
// Account ID: 40 hex символа = 20 байта
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex символа = 32 байта
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Стъпка 2: Придобиване на контекст
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Връща: height, generation_signature, base_target, block_hash
```

**Заключване:** `cs_main` се взема за кратко при придобиването на контекста и при верификацията на портфейла

#### Стъпка 3: Валидация на контекст
```cpp
// Проверка на височина
if (height != context.height) reject;

// Проверка на хеш на блок
if (block_hash != context.block_hash) reject;

// Проверка на генерационен подпис
if (submitted_gen_sig != context.generation_signature) reject;

// Проверка на базова цел
if (base_target != context.base_target) reject;
```

#### Стъпка 4: Верификация на портфейл
```cpp
// Определяне на ефективен подписващ (с отчитане на делегирания)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Проверка на всеки зареден портфейл за частния ключ на ефективния подписващ
// haveAccountKey() връща Available, Locked или Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Поддръжка на делегиране:** Собственикът на plot може да делегира правата за коване на друг адрес. Портфейлът трябва да има ключ за ефективния подписващ, не непременно за собственика на plot. Достатъчен е един портфейл с наличен ключ; заключен портфейл се докладва отделно, за да може операторът да го отключи.

#### Стъпка 5: Валидация на компресия
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Стъпка 6: Валидация на доказателство
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 байта
    block_height,
    nonce,
    seed,                // 32 байта
    compression,
    &result             // Изход: quality
);
```

**Алгоритъм:**
1. Декодиране на генерационен подпис от hex
2. Изчисляване на качеството на зададеното ниво на компресия
3. Изчисляване на суров краен срок = quality / base_target (без проверка на праг)
4. Връщане на сурова стойност на качество

**Имплементация:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Стъпка 7: Изчисляване на Time Bending
```cpp
// Суров краен срок, коригиран за трудност (секунди)
uint64_t raw_deadline = quality / base_target;

// Time-bended краен срок (секунди), връща се на миньора като poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Формула на Time Bending:**
```
Y = scale * (X^(1/3))
където:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Цел:** Трансформира експоненциално в Weibull разпределение (shape k=3). Много добрите решения се изковават по-късно (мрежата има време да сканира дисковете си), а лошите решения се изковават по-рано. Това скъсява дългите блокове, като запазва средната стойност от 120 секунди.

**Имплементация:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Стъпка 8: Подаване към ковача
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // единствен индикатор за остарялост
    coinbase_outputs  // незадължително разпределение на изплащанията на пула (празно = един изход)
);
```

**Дизайн, базиран на опашка:**
- Подаването се добавя към опашката (отхвърля се, ако опашката е пълна — `MAX_QUEUE_SIZE` = 1000, грешка `"Submission queue is full, please try again later"`)
- RPC връща незабавно
- Работническа нишка обработва асинхронно

**Имплементация:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Обработка на опашката на ковача

**Архитектура:**
- Една постоянна работническа нишка
- FIFO опашка за подаване
- Състоянието на коване е защитено от `m_forging_mutex` (записва се от работническата нишка, чете се от callback-а за защитно коване, извикван от валидацията)
- `cs_main` се взема само за кратко и никога не се държи по време на изчакване

**Главен цикъл на работническа нишка:**
```cpp
while (!shutdown) {
    // 1. Заявка за защитно коване (най-висок приоритет)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Проверка за подадени в опашката
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Изчакване на краен срок или ново подаване
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // събужда се поне на всеки 30 секунди
    }
}
```

**Защитно коване:** Когато пристигне конкурентен блок за същия връх, валидацията извиква `TryDefensiveForge()` чрез регистриран callback. Ако локалното решение има по-добро (по-ниско) качество, работническата нишка изковава блока незабавно, вместо да чака крайния си срок, а входящият блок се отхвърля с `"pocx-defensive-forge"`. Вижте [Глава 5: Синхронизация на време и сигурност](5-timing-security.md#механизъм-за-защитно-коване).

**Логика на ProcessSubmission:**
```
1. Получаване на свеж контекст: GetNewBlockContext(*chainman)

2. Проверка за остарялост (тихо отхвърляне):
   - Несъответствие на block_hash → отхвърляне (покрива височина, gen_sig и реорганизации)

3. Изчисляване на Time Bended краен срок:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Сравнение на качество (по-ниско = по-добро):
   - Ако quality >= current_best за същия връх → отхвърляне

5. Актуализация на състоянието на коване:
   - Прекратяване на текущото коване (ако е намерено по-добро)
   - Съхраняване: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Изчисляване: forge_time = tip_block_time + deadline
   - Съхраняване на хеш на върха за откриване на реорганизации
```

**Имплементация:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Изчакване на краен срок и изковаване на блок

**WaitForDeadlineOrNewSubmission:**

**Условия за изчакване:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**При достигане на краен срок — валидация на свеж контекст:**
```
1. Получаване на текущ контекст: GetNewBlockContext(*chainman)

2. Валидация на хеша на върха (покрива височина, gen_sig и реорганизации):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Граничен случай с базова цел:
   if (forging_base_target != current_base_target) {
       // Преизчисляване на краен срок с нова базова цел
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Изчакване отново
   }

4. Всичко валидно → ForgeBlock()
```

**Процес на ForgeBlock:**

```
1. Определяне на ефективен подписващ (поддръжка на делегиране):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Създаване на coinbase скрипт:
   coinbase_script = P2WPKH(effective_signer);  // Плаща на ефективния подписващ

3. Създаване на шаблон за блок:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Незадължително разпределение на изплащанията на пула:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // остатъкът отива при ефективния подписващ

5. Добавяне на PoCX доказателство:
   block.pocxProof.account_id = plot_address;    // Оригинален адрес на plot
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Преизчисляване на merkle root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Само при защитно коване: преместване на nTime напред до оригиналния краен срок (преди подписване)

8. Подписване на блок (wallet->signPoCXBlock):
   // Използване на ключа на ефективния подписващ (може да е различен от собственика на plot)
   block.vchPubKey = effective_signer_pubkey;    // задава се първо, хешът на блока го обхваща
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Подаване към веригата:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Обработка на резултат:
   if (accepted) {
       log_success();
       reset_forging_state();  // Готов за следващ блок
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Имплементация:**
- Оркестрация: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Стъпки 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Подписване: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Ключови дизайнерски решения:**
- Coinbase по подразбиране плаща на ефективния подписващ (един изход, уважава делегиранията); незадължителното разпределение `coinbase_outputs` плаща на изброените изходи и изпраща остатъка на ефективния подписващ. Получателят на coinbase не се налага от консенсуса
- Доказателството съдържа оригиналния адрес на plot (за валидация)
- Подпис от ключа на ефективния подписващ (доказателство за собственост)
- Създаването на шаблон включва транзакции от mempool автоматично

---

## Валидация на блокове

### Поток на валидация на входящ блок

Когато блок се получи от мрежата или се подаде локално, той преминава валидация на множество етапи:

### Етап 1: Валидация на заглавие (CheckBlockHeader)

**Валидация без контекст:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX валидация (когато ENABLE_POCX е дефиниран, fCheckPOW е зададен и височината е > 0):**

1. **Валидация на подпис**: Проверка на подписа на блока чрез `VerifyPoCXBlockCompactSignature()` (грешка: `"bad-pocx-sig"`)
2. **Проверка на диапазона на компресия**: Проверка дали `compression` е в границите от `GetPoCXCompressionBounds()` (грешка: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Пълна валидация на PoC доказателството чрез `ValidateProofOfCapacity()` (грешка: `"bad-pocx-proof"`)
4. **Съвпадение на качество**: Подаденото качество трябва да съвпада с изчисленото качество (грешка: `"bad-pocx-quality-mismatch"`)

Стъпки 3 и 4 се пропускат, когато е зададен `skip_pocx_proof`, т.е. доказателството на заглавието вече е валидирано (пакетна валидация по време на синхронизация на заглавията, `src/pocx/consensus/batch_validation.cpp`). На regtest вместо тях се приема детерминистично синтетично доказателство (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Имплементация:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Етап 2: Валидация на блок (CheckBlock)

**Валидира:**
- Коректност на Merkle root
- Валидност на транзакции
- Изисквания за coinbase
- Лимити за размер на блок
- Стандартни Bitcoin консенсусни правила

**Имплементация:** `src/validation.cpp:CheckBlock()`

### Етап 3: Контекстуална валидация на заглавие (ContextualCheckBlockHeader)

**PoCX-специфична валидация:**

```cpp
#ifdef ENABLE_POCX
    // Стъпка 1: Валидация на височината на блока
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Стъпка 2: Валидация на генерационния подпис
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Стъпка 3: Валидация на базовата цел
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Стъпка 4: Времевата марка не е твърде далеч в бъдещето (MAX_FUTURE_BLOCK_TIME = 15 секунди)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Стъпка 5: Времевата марка не се връща назад
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Стъпка 6: Проверка на времето на крайния срок (time-bended краен срок <= изминало време)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Стъпка 7: Защитно коване (не е правило за валидност, пиърът не се наказва)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Стъпки на валидация:**
1. **Височина:** Трябва да бъде предишната височина + 1
2. **Генерационен подпис:** Трябва да съвпада с изчислената стойност от предишния блок
3. **Базова цел:** Трябва да съвпада с предварително изчислената стойност от предишния блок
4. **Лимит за бъдещето:** Времевата марка е най-много 15 секунди пред локалния часовник
5. **Монотонно време:** Времевата марка не е по-ранна от тази на предишния блок
6. **Време на крайния срок:** Time-bended крайният срок трябва да бъде ≤ изминалото време
7. **Защитно коване:** Блокът се отклонява, ако локалният ковач държи по-добро решение за същия връх (вижте [Глава 5](5-timing-security.md#механизъм-за-защитно-коване))

**Имплементация:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Етап 4: Свързване на блок (ConnectBlock)

**Пълна контекстуална валидация:**

```cpp
#ifdef ENABLE_POCX
    // Разширена валидация на подпис с поддръжка на делегиране
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Разширена валидация на подпис:**
1. Извършване на базова валидация на подпис
2. Извличане на account ID от възстановен публичен ключ
3. Получаване на ефективен подписващ за адрес на plot: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Проверка дали акаунтът на публичния ключ съвпада с ефективния подписващ

**Логика на делегиране:**
```cpp
// Чиста функция: извикващият намира делегирането чрез
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) и го подава
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Връщане на делегиран подписващ
    }

    return plotAddress;  // Без делегиране — собственикът на plot подписва
}
```

**Имплементация:**
- Свързване: `src/validation.cpp:ConnectBlock()`
- Разширена валидация: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Логика на делегиране: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Етап 5: Активиране на верига

**Поток на ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Валидиране и съхраняване на диск
    2. ActivateBestChain → Актуализация на върха на веригата, ако това е най-добрата верига
    3. Уведомяване на мрежата за нов блок
```

**Имплементация:** `src/validation.cpp:ProcessNewBlock()`

### Обобщение на валидацията

**Пълен път на валидация:**
```
Получаване на блок
    ↓
CheckBlockHeader (подпис, компресия, PoC доказателство, съвпадение на качество)
    ↓
CheckBlock (транзакции, merkle)
    ↓
ContextualCheckBlockHeader (височина, генерационен подпис, базова цел, краен срок)
    ↓
ConnectBlock (разширен подпис с делегиране, преходи на състояние)
    ↓
ActivateBestChain (обработка на реорганизации, разширяване на верига)
    ↓
Мрежово разпространение
```

---

## Система за делегиране

### Преглед

Делегиранията позволяват на собствениците на plot файлове да делегират правата за коване на други адреси, като запазват собствеността върху plot файловете.

**Случаи на употреба:**
- Копаене в пул (plot файловете се делегират на адрес на пула)
- Студено съхранение (ключът за копаене е отделен от собствеността върху plot)
- Многостранно копаене (споделена инфраструктура)

### Архитектура на делегиране

**Дизайн само с OP_RETURN:**
- Делегиранията се съхраняват в OP_RETURN изходи (без UTXO)
- Без изисквания за харчене (без прах, без такси за държане)
- Проследяват се в разширено състояние на CCoinsViewCache
- Активират се след период на забавяне (по подразбиране: 30 блока; 4 на regtest)

**Състояния на делегиране:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Не съществува делегиране
    ASSIGNING = 1,   // Делегиране в очакване на активиране (период на забавяне)
    ASSIGNED = 2,    // Делегиране активно, коване разрешено
    REVOKING = 3,    // Отмяна в очакване (период на забавяне, все още активно)
    REVOKED = 4      // Отмяна завършена, делегирането вече не е активно
};
```

### Създаване на делегирания

**Формат на транзакция:**
```cpp
Transaction {
    inputs: [...]  // поне един P2WPKH вход от адреса на plot (доказва собственост)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // един 44-байтов push (ASSIGNMENT_MARKER)
    ]
}
```

**Правила за валидация:**
1. Входът трябва да бъде подписан от собственика на plot (доказва собственост): P2WPKH вход от адреса на plot, подписан с обикновен SIGHASH_ALL
2. OP_RETURN съдържа валидни данни за делегиране
3. Plot трябва да бъде UNASSIGNED или REVOKED
4. Без дублиращи се чакащи делегирания в mempool и най-много едно делегиране на plot в един блок
5. Платена минимална такса за транзакция

**Активиране:**
- Делегирането става ASSIGNING при височина на потвърждение
- Става ASSIGNED след период на забавяне (4 блока regtest, 30 блока mainnet)
- Забавянето предотвратява бързи пределегирания по време на надпревари за блокове

**Имплементация:** `src/pocx/assignments/opcodes.h`, валидация в ConnectBlock

### Отмяна на делегирания

**Формат на транзакция:**
```cpp
Transaction {
    inputs: [...]  // поне един P2WPKH вход от адреса на plot (доказва собственост)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // един 24-байтов push (REVOCATION_MARKER)
    ]
}
```

**Правила за валидация:**
1. Същото доказателство за собственост като при делегиранията
2. Plot трябва да бъде ASSIGNED (грешка: `"cannot-revoke-inactive"`); делегиране, което все още е в периода си на забавяне на активирането, не може да бъде отменено
3. Най-много една отмяна на plot в един блок и не в същия блок с делегиране за този plot

**Ефект:**
- Състоянието преминава към REVOKING
- След `nForgingRevocationDelay` блока (720 mainnet, 8 regtest) преминава към REVOKED
- Собственикът на plot може отново да кове, след като отмяната влезе в сила
- Може да създаде ново делегиране след това

### Валидация на делегиране при копаене

**Определяне на ефективен подписващ:**
```cpp
// При валидация на submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// При изковаване на блок
coinbase_script = P2WPKH(effective_signer);  // Наградата по подразбиране отива тук

// При подпис на блок
signature = effective_signer_key.SignCompact(hash);  // Трябва да подпише с ефективен подписващ
```

**Валидация на блок:**
```cpp
// В VerifyPoCXBlockCompactSignature (разширена)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Ключови свойства:**
- Доказателството винаги съдържа оригиналния адрес на plot
- Подписът трябва да бъде от ефективния подписващ
- Coinbase по подразбиране плаща на ефективния подписващ (незадължително разпределение `coinbase_outputs`, остатъкът отива при ефективния подписващ; не се налага от консенсуса)
- Валидацията използва състояние на делегиране при височина на блока

---

## Мрежово разпространение

### Обявяване на блок

**Стандартен Bitcoin P2P протокол:**
1. Изкованият блок се подава чрез `ProcessNewBlock()`
2. Блокът се валидира и добавя към веригата
3. Мрежово уведомяване: `m_options.signals->BlockConnected()`
4. P2P слоят разпространява блока към пиъри

**Имплементация:** Стандартен Bitcoin Core net_processing

### Препредаване на блок

**Компактни блокове (BIP 152):**
- Използват се за ефективно разпространение на блокове
- Първоначално се изпращат само ID на транзакции
- Пиърите заявяват липсващи транзакции

**Препредаване на пълен блок:**
- Резерва когато компактните блокове се провалят
- Предават се пълни данни на блок

### Реорганизации на верига

**Обработка на реорганизации:**
```cpp
// В работническата нишка на ковача
if (current_tip_hash != stored_tip_hash) {
    // Открита реорганизация на верига
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**На ниво блокчейн:**
- Стандартна обработка на реорганизации от Bitcoin Core
- Най-добрата верига се определя от chainwork
- Отвързаните блокове се връщат в mempool

---

## Технически детайли

### Предотвратяване на Deadlock

**ABBA Deadlock модел (предотвратен):**
```
Нишка A: cs_main → cs_wallet
Нишка B: cs_wallet → cs_main
```

**Решение:**
1. **submit_nonce:** `cs_main` се взема за кратко два пъти и никога не се държи по време на валидацията на доказателството
   - `GetNewBlockContext()` обработва заключването вътрешно
   - Второ кратко заключване за търсенето на делегирането
   - Цялата валидация преди подаване към ковача

2. **Ковач:** Архитектура, базирана на опашка
   - Една работническа нишка (присъединява се при спиране)
   - Свеж контекст при всеки достъп
   - `cs_main` се взема само за кратки справки за върха, никога докато се държи `cs_wallet`

3. **Проверки на портфейл:** Извършват се преди скъпи операции
   - Ранно отхвърляне ако няма наличен ключ
   - Отделено от достъп до състояние на блокчейн

### Оптимизации на производителност

**Бърз отказ при валидация:**
```
1. Проверки на формат (незабавни)
2. Валидация на контекст (лека)
3. Верификация на портфейл (локална)
4. Валидация на доказателство (скъпа SIMD)
```

**Единично извличане на контекст:**
- Едно извикване на `GetNewBlockContext()` на подаване
- Кеширане на резултати за множество проверки
- Още едно кратко заключване на cs_main (търсене на делегирането в RPC, време на върха в ковача)

**Ефективност на опашка:**
- Лека структура за подаване
- Без base_target/deadline в опашката (преизчисляват се свежи)
- Минимален отпечатък в паметта

### Обработка на остарялост

**"Прост" дизайн на ковача:**
- Без абонаменти за събития на validation interface (единствената кука е callback-ът за защитно коване, извикван от валидацията на заглавия)
- Мързелива валидация когато е необходима
- Тихо отхвърляне на остарели подавания

**Предимства:**
- Проста архитектура
- Без сложна синхронизация
- Устойчивост към гранични случаи

**Обработени гранични случаи:**
- Промени на хеша на върха (нов блок, нова височина, нов генерационен подпис) → отхвърляне
- Промени на базова цел → преизчисляване на краен срок
- Реорганизации → нулиране на състоянието на коване

### Криптографски детайли

**Генерационен подпис:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Хеш за подпис на блок:**
```cpp
// Използва HashWriter (double-SHA256) с Bitcoin сериализация (низове с префикс за дължина)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Компактен формат на подпис:**
- 65 байта: [recovery_id][r][s]
- Позволява възстановяване на публичен ключ
- Използва се за ефективност на пространството

**Account ID:**
- 20-байтов HASH160 на компресиран публичен ключ
- Същият 20-байтов хеш на ключа като witness програмата на P2WPKH; PoCX приема само P2WPKH (bech32) адреси

### Известни ограничения

1. Без метрики за производителност (честота на подаване, разпределения на крайни срокове)
2. Без детайлна категоризация на грешки за миньори
3. Ограничено заявяване на статус на ковача (текущ краен срок, дълбочина на опашка)

---

## Препратки към код

**Основни имплементации:**
- RPC интерфейс: `src/pocx/rpc/mining.cpp`
- Опашка на ковача: `src/pocx/mining/scheduler.cpp`
- Валидация на доказателство: `src/pocx/consensus/proof.cpp`
- Валидация на подпис: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Валидация на блок: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Логика на делегиране: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Управление на контекст: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Структури от данни:**
- Формат на блок: `src/primitives/block.h`
- Консенсусни параметри: `src/consensus/params.h`
- Проследяване на делегиране: `src/coins.h` (разширения на CCoinsViewCache)

---

## Приложение: Спецификации на алгоритми

### Формула на Time Bending

**Математическа дефиниция:**
```
raw_deadline = quality / base_target  (суров)

time_bended_deadline = scale * (raw_deadline)^(1/3)

където:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Имплементация:**
- Аритметика с фиксирана точка (Q42 формат)
- Изчисляване на кубичен корен само с цели числа
- Оптимизирана за 256-битова аритметика

### Изчисляване на качество

**Процес:**
1. Извеждане на индекса на scoop (0–4095) от генерационния подпис и височината
2. Получаване на този scoop от nonce на декларираното ниво на мащабиране: миньорът го чете от plot файла, валидаторът го генерира наново (XOR на 2^level базови nonces)
3. Хеш: `Shabal256Lite(scoop_data, generation_signature)`
4. Резултатът е качеството (по-ниското е по-добро)

**Мащабиране:**
- Ниво X0: POC2 базова линия (теоретично)
- Ниво X1: XOR-transpose базова линия
- Ниво Xn: 2^(n-1) × X1 работа вградена
- По-високо мащабиране = повече работа при генериране на plot

### Корекция на базова цел

**Корекция при всеки блок:**
1. Изчисляване на плаваща средна на последните базови цели
2. Изчисляване на действителен период спрямо целеви период за плаващ прозорец
3. Пропорционална корекция на базова цел
4. Ограничаване за предотвратяване на екстремни промени

**Формула:**
```
avg_base_target = moving_average(последни базови цели)

// Хибридна корекция: реалното време, коригирано с bended крайните срокове
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target на всеки блок в прозореца (суровият му краен срок, без Time Bending)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // никога по-лесно от генезиса
new_base_target = max(new_base_target, 1)
```

Блокът, следващ генезиса, използва базовата цел на генезиса без промяна.

---

*Тази документация отразява имплементацията на PoCX консенсуса към v31.3.1-pocx (декември 2026).*

---

[← Назад: Формат на Plot файловете](2-plot-format.md) | [📘 Съдържание](index.md) | [Напред: Делегиране на коване →](4-forging-assignments.md)
