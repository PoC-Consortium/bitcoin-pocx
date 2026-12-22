[<- Назад: Формат графиков](2-plot-format.md) | [Содержание](index.md) | [Далее: Делегирование форджинга ->](4-forging-assignments.md)

---

# Глава 3: Консенсус и процесс майнинга Bitcoin-PoCX

Полная техническая спецификация механизма консенсуса PoCX (Proof of Capacity нового поколения) и процесса майнинга, интегрированного в Bitcoin Core.

---

## Содержание

1. [Обзор](#обзор)
2. [Архитектура консенсуса](#архитектура-консенсуса)
3. [Процесс майнинга](#процесс-майнинга)
4. [Валидация блоков](#валидация-блоков)
5. [Система делегирования](#система-делегирования)
6. [Распространение по сети](#распространение-по-сети)
7. [Технические детали](#технические-детали)

---

## Обзор

Bitcoin-PoCX реализует чистый механизм консенсуса Proof of Capacity в качестве полной замены Proof of Work в Bitcoin. Это новая цепочка без требований обратной совместимости.

**Ключевые свойства:**
- **Энергоэффективность:** Майнинг использует предварительно сгенерированные файлы графиков вместо вычислительного хеширования
- **Искривлённые дедлайны:** Преобразование распределения (экспоненциальное->Вейбулл, параметр формы k=3) уменьшает длинные блоки, улучшает среднее время блоков
- **Поддержка делегирования:** Владельцы графиков могут делегировать права форджинга другим адресам
- **Нативная интеграция C++:** Криптографические алгоритмы реализованы на C++ для валидации консенсуса

**Поток майнинга:**
```
Внешний майнер -> get_mining_info -> Вычисление нонса -> submit_nonce ->
Очередь форджера -> Ожидание дедлайна -> Форджинг блока -> Распространение по сети ->
Валидация блока -> Расширение цепочки
```

---

## Архитектура консенсуса

### Структура блока

Блоки PoCX расширяют структуру блока Bitcoin дополнительными полями консенсуса:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed графика (32 байта)
    std::array<uint8_t, 20> account_id;       // Адрес графика (20-байтный hash160)
    uint32_t compression;                     // Уровень масштабирования (1-6)
    uint64_t nonce;                           // Нонс майнинга (64-бит)
    uint64_t quality;                         // Заявленное качество (выход хеша PoC)
};

class CBlockHeader {
    // Стандартные поля Bitcoin
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Поля консенсуса PoCX (заменяют nBits и nNonce)
    int nHeight;                              // Высота блока (валидация без контекста)
    uint256 generationSignature;              // Сигнатура генерации (энтропия майнинга)
    uint64_t nBaseTarget;                     // Параметр сложности (обратная сложность)
    PoCXProof pocxProof;                      // Доказательство майнинга

    // Поля подписи блока
    std::array<uint8_t, 33> vchPubKey;        // Сжатый публичный ключ (33 байта)
    std::array<uint8_t, 65> vchSignature;     // Компактная подпись (65 байт)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Транзакции
};
```

**Примечание:** Подпись (`vchSignature`) исключена из вычисления хеша блока для предотвращения податливости.

**Реализация:** `src/primitives/block.h`

### Сигнатура генерации

Сигнатура генерации создаёт энтропию майнинга и предотвращает атаки предварительного вычисления.

**Вычисление:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Генезис-блок:** Использует жёстко закодированную начальную сигнатуру генерации

**Реализация:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (вызывается из `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Базовая цель (сложность)

Базовая цель — это обратная величина сложности: более высокие значения означают более лёгкий майнинг.

**Алгоритм корректировки:**
- Целевое время блока: 120 секунд (все сети)
- Интервал корректировки: Каждый блок
- Использует скользящее среднее недавних базовых целей
- Ограничено для предотвращения экстремальных скачков сложности

**Реализация:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (вычисляется в `src/node/blockstorage.cpp` при создании записи индекса блока и кешируется как `CBlockIndex::nNextBaseTarget`); размер окна — в `src/consensus/params.h`

### Уровни масштабирования

PoCX поддерживает масштабируемое доказательство работы в файлах графиков через уровни масштабирования (Xn).

**Динамические границы:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Минимальный принимаемый уровень
    uint32_t nPoCXTargetCompression;  // Рекомендуемый уровень
};
```

**График увеличения масштабирования:**
- Экспоненциальные интервалы: годы 4, 12, 28, 60, 124 (халвинги 1, 3, 7, 15, 31)
- Минимальный уровень масштабирования увеличивается на 1
- Целевой уровень масштабирования увеличивается на 1
- Поддерживает запас безопасности между стоимостью создания и поиска в графиках
- Максимальный уровень масштабирования: 7 (target = min + 1, with min capping at 6)

**Реализация:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Процесс майнинга

### 1. Получение информации о майнинге

**RPC-команда:** `get_mining_info`

**Процесс:**
1. Вызов `GetNewBlockContext(chainman)` для получения текущего состояния блокчейна
2. Вычисление динамических границ сжатия для текущей высоты
3. Возврат параметров майнинга

**Ответ:**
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

Показаны только поля, специфичные для PoCX. Ответ также содержит стандартные поля `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` и, опционально, `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Реализация:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Примечания:**
- `cs_main` удерживается на протяжении всего вызова
- `target_quality` всегда равен максимуму uint64 (не используется)
- `block_hash` — хеш вершины; он должен быть возвращён в `submit_nonce` и служит индикатором устаревания

### 2. Внешний майнинг

**Обязанности внешнего майнера:**
1. Чтение файлов графиков с диска
2. Вычисление скупа на основе сигнатуры генерации и высоты
3. Поиск нонса с лучшим дедлайном
4. Отправка на узел через `submit_nonce`

**Формат файла графика:**
- Основан на формате POC2 (Burstcoin)
- Улучшен с исправлениями безопасности и улучшениями масштабируемости

**Реализация майнера:** Внешняя (например, на основе Scavenger)

### 3. Отправка и валидация нонса

**RPC-команда:** `submit_nonce`

**Параметры:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (опционально)
```

- `raw_quality` носит справочный характер: узел пересчитывает качество и не использует отправленное значение
- `coinbase_outputs` — опциональное разделение выплаты пула, массив `{address, amount_sat}`

**Результат:** `{ "raw_quality": ..., "poc_time": ... }` (вычисленное качество и искривлённое время форджинга в секундах)

**Поток валидации (оптимизированный порядок):**

#### Шаг 1: Быстрая валидация формата
```cpp
// Account ID: 40 hex символов = 20 байт
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex символа = 32 байта
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Шаг 2: Получение контекста
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Возвращает: height, generation_signature, base_target, block_hash
```

**Блокировка:** `cs_main` обрабатывается внутренне, блокировки не удерживаются в потоке RPC

#### Шаг 3: Валидация контекста
```cpp
// Проверка высоты
if (height != context.height) reject;

// Проверка хеша блока
if (block_hash != context.block_hash) reject;

// Проверка сигнатуры генерации
if (submitted_gen_sig != context.generation_signature) reject;
```

#### Шаг 4: Проверка кошелька
```cpp
// Определение эффективного подписанта (с учётом делегирования)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Проверка каждого загруженного кошелька на наличие приватного ключа эффективного подписанта
// haveAccountKey() возвращает Available, Locked или Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Поддержка делегирования:** Владелец графика может делегировать права форджинга другому адресу. Кошелёк должен иметь ключ для эффективного подписанта, не обязательно владельца графика. Достаточно одного кошелька с доступным ключом; о заблокированном кошельке сообщается отдельно, чтобы оператор мог его разблокировать.

#### Step 5: Compression Validation
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Step 7: Time Bending: Proof Validation
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 байт
    block_height,
    nonce,
    seed,                // 32 bytes
    compression,
    &result             // Output: quality
);
```

**Алгоритм:**
1. Декодирование сигнатуры генерации из hex
2. Вычисление лучшего качества в диапазоне сжатия с использованием SIMD-оптимизированных алгоритмов
3. Вычисление сырого дедлайна = quality / base_target (без проверки порога)
4. Возврат сырого значения качества

**Реализация:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Шаг 6: Вычисление искривления времени
```cpp
// Сырой дедлайн с корректировкой сложности (секунды)
uint64_t deadline_seconds = quality / base_target;

// Искривлённое время форджинга (секунды)
uint64_t forge_time = CalculateTimeBendedDeadline(
    quality, base_target, block_time
);
```

**Формула искривления времени:**
```
Y = scale * (X^(1/3))
где:
  X = quality / base_target
  scale = block_time / (cbrt(block_time) * Gamma(4/3))
  Gamma(4/3) приблизительно 0.892979511
```

**Цель:** Преобразует экспоненциальное распределение в распределение Вейбулла (параметр формы k=3). Очень хорошие решения форджатся позже (сеть успевает просканировать диски), плохие решения улучшаются. Уменьшает длинные блоки, поддерживает среднее 120с.

**Реализация:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Step 8: Forger Submission: Отправка в форджер
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // единственный индикатор устаревания
    coinbase_outputs  // опциональное разделение выплаты пула (пусто = один выход)
);
```

**Дизайн на основе очереди:**
- Отправка добавляется в очередь (отклоняется, если очередь заполнена — `MAX_QUEUE_SIZE` = 1000, ошибка `"Submission queue is full, please try again later"`)
- RPC возвращается немедленно
- Рабочий поток обрабатывает асинхронно

**Реализация:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Обработка очереди форджера

**Архитектура:**
- Единственный постоянный рабочий поток
- FIFO очередь отправок
- Состояние форджинга защищено `m_forging_mutex` (записывается рабочим потоком, читается колбэком защитного форджинга из валидации)
- `cs_main` захватывается лишь ненадолго и никогда не удерживается во время ожидания

**Основной цикл рабочего потока:**
```cpp
while (!shutdown) {
    // 1. Запрос защитного форджинга (наивысший приоритет)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Проверка отправок в очереди
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Ожидание дедлайна или новой отправки
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // пробуждается не реже чем раз в 30 секунд
    }
}
```

**Защитный форджинг:** Когда приходит конкурирующий блок для той же вершины, валидация вызывает `TryDefensiveForge()` через зарегистрированный колбэк. Если локальное решение имеет лучшее (меньшее) качество, рабочий поток форджит немедленно, не дожидаясь своего дедлайна, а входящий блок отклоняется с `"pocx-defensive-forge"`. См. [Глава 5: Синхронизация времени и безопасность](5-timing-security.md#механизм-защитного-форджинга).

**Логика ProcessSubmission:**
```cpp
1. Получить свежий контекст: GetNewBlockContext(*chainman)

2. Проверки устаревания (тихое отбрасывание):
   - Несовпадение высоты -> отбросить
   - Несовпадение сигнатуры генерации -> отбросить
   - Изменился хеш блока вершины (реорг) -> сбросить состояние форджинга

3. Вычислить искривлённый дедлайн:
   deadline = CalculateTimeBendedDeadline(quality, base_target, block_time)

4. Сравнение качества (меньше = лучше):
   - Если quality >= current_best для той же вершины -> отбросить

5. Обновить состояние форджинга:
   - Отменить существующий форджинг (если найден лучший)
   - Сохранить: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Вычислить: forge_time = block_time + deadline_seconds
   - Сохранить хеш вершины для обнаружения реорга
```

**Реализация:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Ожидание дедлайна и форджинг блока

**WaitForDeadlineOrNewSubmission:**

**Условия ожидания:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**При достижении дедлайна — валидация свежего контекста:**
```cpp
1. Получить текущий контекст: GetNewBlockContext(*chainman)

2. Валидация хеша вершины (охватывает высоту, gen_sig и реорги):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Краевой случай базовой цели:
   if (forging_base_target != current_base_target) {
       // Пересчитать дедлайн с новой базовой целью
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, block_time);
       update_forge_time(new_deadline);
       return; // Ждать снова
   }

4. Всё валидно -> ForgeBlock()
```

**Процесс ForgeBlock:**

```cpp
1. Определить эффективного подписанта (поддержка делегирования):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Создать скрипт coinbase:
   coinbase_script = P2WPKH(effective_signer);  // Платит эффективному подписанту

3. Создать шаблон блока:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Опциональное разделение выплаты пула:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // остаток — эффективному подписанту

5. Добавить доказательство PoCX:
   block.pocxProof.account_id = plot_address;    // Оригинальный адрес графика
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Пересчитать корень Меркла:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Только при защитном форджинге: сдвинуть nTime вперёд до исходного дедлайна (до подписи)

8. Подписать блок (wallet->signPoCXBlock):
   // Использовать ключ эффективного подписанта (может отличаться от владельца графика)
   block.vchPubKey = effective_signer_pubkey;    // задаётся первым, хеш блока его покрывает
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Отправить в цепочку:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Обработка результата:
   if (accepted) {
       log_success();
       reset_forging_state();  // Готов к следующему блоку
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Реализация:**
- Оркестрация: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Шаги 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Подпись: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Ключевые проектные решения:**
- Coinbase по умолчанию платит эффективному подписанту (один выход, уважает делегирование); опциональное разделение `coinbase_outputs` оплачивает перечисленные выходы, а остаток отправляет эффективному подписанту. Получатель coinbase не контролируется консенсусом
- Доказательство содержит оригинальный адрес графика (для валидации)
- Подпись от ключа эффективного подписанта (доказательство владения)
- Создание шаблона автоматически включает транзакции из мемпула

---

## Валидация блоков

### Поток валидации входящего блока

Когда блок получен из сети или отправлен локально, он проходит валидацию в несколько этапов:

### Этап 1: Валидация заголовка (CheckBlockHeader)

**Валидация без контекста:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Валидация PoCX (когда определён ENABLE_POCX, установлен fCheckPOW и высота > 0):**

1. **Валидация подписи**: Проверка подписи блока через `VerifyPoCXBlockCompactSignature()` (ошибка: `"bad-pocx-sig"`)
2. **Проверка диапазона сжатия**: Проверка, что `compression` находится в границах из `GetPoCXCompressionBounds()` (ошибка: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Полная валидация доказательства PoC через `ValidateProofOfCapacity()` (ошибка: `"bad-pocx-proof"`)
4. **Совпадение качества**: Отправленное качество должно совпадать с вычисленным (ошибка: `"bad-pocx-quality-mismatch"`)

Шаги 3 и 4 пропускаются, когда установлен `skip_pocx_proof`, то есть доказательство заголовка уже было проверено (пакетная валидация при синхронизации заголовков, `src/pocx/consensus/batch_validation.cpp`). В regtest вместо них принимается детерминированное синтетическое доказательство (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Базовая валидация подписи:**
1. Проверка наличия полей pubkey и signature
2. Валидация размера pubkey (33 байта сжатый)
3. Валидация размера подписи (65 байт компактная)
4. Восстановление pubkey из подписи: `pubkey.RecoverCompact(hash, signature)`
5. Проверка совпадения восстановленного pubkey с сохранённым

**Реализация:** `src/validation.cpp:CheckBlockHeader()`
**Логика подписи:** `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`

### Этап 2: Валидация блока (CheckBlock)

**Валидирует:**
- Корректность корня Меркла
- Валидность транзакций
- Требования coinbase
- Ограничения размера блока
- Стандартные правила консенсуса Bitcoin

**Реализация:** `src/consensus/validation.cpp:CheckBlock()`

### Этап 3: Контекстная валидация заголовка (ContextualCheckBlockHeader)

**Валидация, специфичная для PoCX:**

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

    // Step 4: Timestamp not too far in the future (MAX_FUTURE_BLOCK_TIME = 15 seconds)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Step 5: Timestamp does not go backwards
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Step 6: Verify deadline timing (time-bended deadline <= elapsed time)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Step 7: Defensive forging (not a validity rule, peer is not punished)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Validation Steps:**
1. **Height:** Must be previous height + 1
2. **Generation Signature:** Must match calculated value from previous block
3. **Base Target:** Must match pre-computed value from previous block
4. **Предел будущего:** Временная метка не более чем на 15 секунд опережает локальные часы
5. **Монотонность времени:** Временная метка не раньше, чем у предыдущего блока
6. **Тайминг дедлайна:** Искривлённый дедлайн должен быть ≤ прошедшего времени
7. **Защитный форджинг:** Блок отклоняется, если у локального форджера есть лучшее решение для той же вершины (см. [Главу 5](5-timing-security.md#механизм-защитного-форджинга))

**Реализация:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Этап 4: Подключение блока (ConnectBlock)

**Полная контекстная валидация:**

```cpp
#ifdef ENABLE_POCX
    // Расширенная валидация подписи с поддержкой делегирования
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Расширенная валидация подписи:**
1. Выполнить базовую валидацию подписи
2. Извлечь ID аккаунта из восстановленного pubkey
3. Получить эффективного подписанта для адреса графика: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Проверить совпадение аккаунта pubkey с эффективным подписантом

**Логика делегирования:**
```cpp
// Чистая функция: вызывающий код получает делегирование через
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) и передаёт его
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Вернуть делегированного подписанта
    }

    return plotAddress;  // Нет делегирования — владелец графика подписывает
}
```

**Реализация:**
- Подключение: `src/validation.cpp:ConnectBlock()`
- Расширенная валидация: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Логика делегирования: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Этап 5: Активация цепочки

**Поток ProcessNewBlock:**
```cpp
bool ProcessNewBlock(const std::shared_ptr<const CBlock>& block,
                    bool force_processing,
                    bool min_pow_checked,
                    bool* new_block)
{
    1. AcceptBlock -> Валидация и сохранение на диск
    2. ActivateBestChain -> Обновление вершины цепочки если это лучшая цепочка
    3. Уведомление сети о новом блоке
}
```

**Реализация:** `src/validation.cpp:ProcessNewBlock()`

### Сводка валидации

**Полный путь валидации:**
```
Получение блока
    |
CheckBlockHeader (signature, compression, PoC proof, quality match)
    |
CheckBlock (транзакции, merkle)
    |
ContextualCheckBlockHeader (gen sig, base target, доказательство PoC, дедлайн)
    |
ConnectBlock (расширенная подпись с делегированием, переходы состояния)
    |
ActivateBestChain (обработка реоргов, расширение цепочки)
    |
Распространение по сети
```

---

## Система делегирования

### Обзор

Делегирование позволяет владельцам графиков делегировать права форджинга другим адресам, сохраняя при этом владение графиком.

**Варианты использования:**
- Пул-майнинг (графики делегируются адресу пула)
- Холодное хранение (ключ майнинга отделён от владения графиком)
- Многосторонний майнинг (общая инфраструктура)

### Архитектура делегирования

**Дизайн только на основе OP_RETURN:**
- Делегирования хранятся в выходах OP_RETURN (без UTXO)
- Без требований расходования (без пыли, без комиссий за хранение)
- Отслеживается в расширенном состоянии CCoinsViewCache
- Активируется после периода задержки (по умолчанию: 30 блоков; 4 в regtest)

**Состояния делегирования:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Делегирование не существует
    ASSIGNING = 1,   // Делегирование ожидает активации (период задержки)
    ASSIGNED = 2,    // Делегирование активно, форджинг разрешён
    REVOKING = 3,    // Отзыв в ожидании (период задержки, всё ещё активно)
    REVOKED = 4      // Отзыв завершён, делегирование больше не активно
};
```

### Создание делегирования

**Формат транзакции:**
```cpp
Transaction {
    inputs: [any]  // Подтверждает владение адресом графика
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // один 44-байтовый push (ASSIGNMENT_MARKER)
    ]
}
```

**Правила валидации:**
1. Вход должен быть подписан владельцем графика (подтверждает владение): вход P2WPKH с адреса графика, подписанный простым SIGHASH_ALL
2. OP_RETURN содержит валидные данные делегирования
3. Графику должен быть в состоянии UNASSIGNED или REVOKED
4. Нет дублирующих ожидающих делегирований в мемпуле и не более одного делегирования на график в блоке
5. Минимальная комиссия за транзакцию оплачена

**Активация:**
- Делегирование становится ASSIGNING на высоте подтверждения
- Становится ASSIGNED после периода задержки (4 блока regtest, 30 блоков mainnet)
- Задержка предотвращает быстрые переназначения во время гонок блоков

**Реализация:** `src/pocx/assignments/opcodes.h`, валидация в ConnectBlock

### Отзыв делегирования

**Формат транзакции:**
```cpp
Transaction {
    inputs: [any]  // Подтверждает владение адресом графика
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // один 24-байтовый push (REVOCATION_MARKER)
    ]
}
```

**Правила валидации:**
1. То же подтверждение владения, что и для делегирований
2. График должен быть в состоянии ASSIGNED (ошибка: `"cannot-revoke-inactive"`); делегирование, ещё находящееся в периоде задержки активации, отозвать нельзя
3. Не более одного отзыва на график в блоке, и не в одном блоке с делегированием для этого графика

**Эффект:**
- Немедленный переход состояния в REVOKED
- Владелец графика может форджить немедленно
- Можно создать новое делегирование после

### Валидация делегирования при майнинге

**Определение эффективного подписанта:**
```cpp
// В валидации submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// При форджинге блока
coinbase_script = P2WPKH(effective_signer);  // По умолчанию награда идёт сюда

// В подписи блока
signature = effective_signer_key.SignCompact(hash);  // Должен подписать эффективным подписантом
```

**Валидация блока:**
```cpp
// В VerifyPoCXBlockCompactSignature (расширенная)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Ключевые свойства:**
- Доказательство всегда содержит оригинальный адрес графика
- Подпись должна быть от эффективного подписанта
- Coinbase по умолчанию платит эффективному подписанту (опциональное разделение `coinbase_outputs`, остаток — эффективному подписанту; не контролируется консенсусом)
- Валидация использует состояние делегирования на высоте блока

---

## Распространение по сети

### Объявление блока

**Стандартный P2P-протокол Bitcoin:**
1. Сформированный блок отправляется через `ProcessNewBlock()`
2. Блок валидируется и добавляется в цепочку
3. Уведомление сети: `m_options.signals->BlockConnected()`
4. P2P-уровень транслирует блок пирам

**Реализация:** Стандартная net_processing Bitcoin Core

### Ретрансляция блока

**Компактные блоки (BIP 152):**
- Используются для эффективного распространения блоков
- Изначально отправляются только ID транзакций
- Пиры запрашивают отсутствующие транзакции

**Полная ретрансляция блока:**
- Резервный вариант при сбое компактных блоков
- Передаются полные данные блока

### Реорганизации цепочки

**Обработка реоргов:**
```cpp
// В рабочем потоке форджера
if (current_tip_hash != stored_tip_hash) {
    // Обнаружена реорганизация цепочки
    reset_forging_state();
    log("Вершина цепочки изменилась, сброс форджинга");
}
```

**На уровне блокчейна:**
- Стандартная обработка реоргов Bitcoin Core
- Лучшая цепочка определяется по chainwork
- Отключённые блоки возвращаются в мемпул

---

## Технические детали

### Предотвращение дедлоков

**Паттерн ABBA дедлока (предотвращён):**
```
Поток A: cs_main -> cs_wallet
Поток B: cs_wallet -> cs_main
```

**Решение:**
1. **submit_nonce:** `cs_main` ненадолго захватывается дважды и никогда не удерживается во время валидации доказательства
   - `GetNewBlockContext()` обрабатывает блокировку внутренне
   - Второй короткий захват — для поиска делегирования
   - Вся валидация до отправки в форджер

2. **Форджер:** Архитектура на основе очереди
   - Единственный рабочий поток (без присоединений потоков)
   - Свежий контекст при каждом доступе
   - `cs_main` захватывается только для коротких запросов вершины и никогда — при удержании `cs_wallet`

3. **Проверки кошелька:** Выполняются до дорогих операций
   - Раннее отклонение если ключ недоступен
   - Отделено от доступа к состоянию блокчейна

### Оптимизации производительности

**Валидация с быстрым отказом:**
```cpp
1. Проверки формата (немедленно)
2. Валидация контекста (легковесная)
3. Проверка кошелька (локальная)
4. Валидация доказательства (дорогая SIMD)
```

**Единственная выборка контекста:**
- Один вызов `GetNewBlockContext()` на отправку
- Кеширование результатов для множественных проверок
- Ещё один короткий захват cs_main (поиск делегирования в RPC, время вершины в форджере)

**Эффективность очереди:**
- Легковесная структура отправки
- Без base_target/deadline в очереди (пересчитываются свежими)
- Минимальный объём памяти

### Обработка устаревания

**«Глупый» дизайн форджера:**
- Без подписок на события интерфейса валидации (единственный хук — колбэк защитного форджинга, вызываемый из валидации заголовка)
- Ленивая валидация когда нужно
- Тихое отбрасывание устаревших отправок

**Преимущества:**
- Простая архитектура
- Без сложной синхронизации
- Устойчивость к краевым случаям

**Обрабатываемые краевые случаи:**
- Изменения хеша вершины (новый блок, новая высота, новая сигнатура генерации) -> отбросить
- Изменения базовой цели -> пересчитать дедлайн
- Реорги -> сбросить состояние форджинга

### Криптографические детали

**Сигнатура генерации:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Хеш подписи блока:**
```cpp
// Uses HashWriter (double-SHA256) with Bitcoin serialization (length-prefixed strings)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Формат компактной подписи:**
- 65 байт: [recovery_id][r][s]
- Позволяет восстановить публичный ключ
- Используется для экономии места

**ID аккаунта:**
- 20-байтный HASH160 сжатого публичного ключа
- Соответствует форматам адресов Bitcoin (P2PKH, P2WPKH)

### Будущие улучшения

**Задокументированные ограничения:**
1. Нет метрик производительности (частота отправок, распределения дедлайнов)
2. Нет детальной категоризации ошибок для майнеров
3. Ограниченный запрос статуса форджера (текущий дедлайн, глубина очереди)

**Потенциальные улучшения:**
- RPC для статуса форджера
- Метрики эффективности майнинга
- Улучшенное логирование для отладки
- Поддержка протокола пулов

---

## Ссылки на код

**Основные реализации:**
- RPC-интерфейс: `src/pocx/rpc/mining.cpp`
- Очередь форджера: `src/pocx/mining/scheduler.cpp`
- Валидация консенсуса: `src/pocx/consensus/proof.cpp`
- Валидация доказательства: `src/pocx/consensus/signature.cpp`
- Искривление времени: `src/pocx/algorithms/time_bending.cpp`
- Валидация блока: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Логика делегирования: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Управление контекстом: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Структуры данных:**
- Формат блока: `src/primitives/block.h`
- Параметры консенсуса: `src/consensus/params.h`
- Отслеживание делегирования: `src/coins.h` (расширения CCoinsViewCache)

---

## Приложение: Спецификации алгоритмов

### Формула искривления времени

**Математическое определение:**
```
deadline_seconds = quality / base_target  (сырое)

time_bended_deadline = scale * (deadline_seconds)^(1/3)

где:
  scale = block_time / (cbrt(block_time) * Gamma(4/3))
  Gamma(4/3) приблизительно 0.892979511
```

**Реализация:**
- Арифметика с фиксированной точкой (формат Q42)
- Вычисление кубического корня только целыми числами
- Оптимизировано для 256-битной арифметики

### Вычисление качества

**Процесс:**
1. Генерация скупа из сигнатуры генерации и высоты
2. Чтение данных графика для вычисленного скупа
3. Хеширование: `Shabal256Lite(scoop_data, generation_signature)`
4. Генерация скупа на заявленном уровне масштабирования (XOR 2^уровень базовых нонсов)
5. Возврат его качества

**Масштабирование:**
- Уровень X0: Базовая линия POC2 (теоретический)
- Уровень X1: Базовая линия XOR-транспонирования
- Уровень Xn: 2^(n-1) × встроенной работы X1
- Более высокое масштабирование = больше работы по генерации графика

### Корректировка базовой цели

**Корректировка каждый блок:**
1. Вычисление скользящего среднего недавних базовых целей
2. Вычисление фактического периода времени vs целевого периода для скользящего окна
3. Пропорциональная корректировка базовой цели
4. Ограничение для предотвращения экстремальных скачков

**Формула:**
```
avg_base_target = moving_average(недавние базовые цели)

// Гибридная коррекция: реальное время, скорректированное на искривлённые дедлайны
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // никогда не легче, чем в генезисе
new_base_target = max(new_base_target, 1)
```

Блок, следующий за генезисом, использует базовую цель генезиса без изменений.

---

*Эта документация отражает полную реализацию консенсуса PoCX по состоянию на октябрь 2025.*

---

[<- Назад: Формат графиков](2-plot-format.md) | [Содержание](index.md) | [Далее: Делегирование форджинга ->](4-forging-assignments.md)
