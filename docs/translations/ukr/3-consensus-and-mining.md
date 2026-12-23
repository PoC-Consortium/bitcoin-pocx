[← Назад: Формат плотів](2-plot-format.md) | [📘 Зміст](index.md) | [Далі: Призначення кування →](4-forging-assignments.md)

---

# Розділ 3: Консенсус і процес майнінгу Bitcoin-PoCX

Повна технічна специфікація механізму консенсусу PoCX (Proof of Capacity наступного покоління) та процесу майнінгу, інтегрованого в Bitcoin Core.

---

## Зміст

1. [Огляд](#огляд)
2. [Архітектура консенсусу](#архітектура-консенсусу)
3. [Процес майнінгу](#процес-майнінгу)
4. [Валідація блоків](#валідація-блоків)
5. [Система призначень](#система-призначень)
6. [Мережеве розповсюдження](#мережеве-розповсюдження)
7. [Технічні деталі](#технічні-деталі)
8. [Додаток: Специфікації алгоритмів](#додаток-специфікації-алгоритмів)

---

## Огляд

Bitcoin-PoCX реалізує чистий механізм консенсусу Proof of Capacity як повну заміну Proof of Work Bitcoin. Це новий ланцюг без вимог зворотної сумісності.

**Ключові властивості:**
- **Енергоефективність:** Майнінг використовує попередньо згенеровані файли плотів замість обчислювального хешування
- **Time-bended дедлайни:** Трансформація розподілу (експоненційний→Вейбулла, форма k=3) зменшує дисперсію часу блоків, зберігаючи середнє значення 120 секунд
- **Підтримка призначень:** Власники плотів можуть делегувати права кування іншим адресам
- **Нативна інтеграція C++:** Криптографічні алгоритми реалізовані на C++ для валідації консенсусу

**Потік майнінгу:**
```
Зовнішній майнер → get_mining_info → Обчислення Nonce → submit_nonce →
Черга кування → Очікування дедлайну → Кування блоку → Мережеве розповсюдження →
Валідація блоку → Розширення ланцюга
```

---

## Архітектура консенсусу

### Структура блоку

Блоки PoCX розширюють структуру блоку Bitcoin додатковими полями консенсусу:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed плоту (32 байти)
    std::array<uint8_t, 20> account_id;       // Адреса плоту (20-байтовий hash160)
    uint32_t compression;                     // Рівень масштабування; має бути в межах [min, target] для висоти блоку (зараз 1-2, щонайбільше 7)
    uint64_t nonce;                           // Nonce майнінгу (64-біт)
    uint64_t quality;                         // Заявлена якість (вивід хешу PoC)
};

class CBlockHeader {
    // Стандартні поля Bitcoin
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Поля консенсусу PoCX (замінюють nBits та nNonce)
    int nHeight;                              // Висота блоку (контекстно-незалежна валідація)
    uint256 generationSignature;              // Сигнатура генерації (ентропія майнінгу)
    uint64_t nBaseTarget;                     // Параметр складності (обернена складність)
    PoCXProof pocxProof;                      // Доказ майнінгу

    // Поля підпису блоку
    std::array<uint8_t, 33> vchPubKey;        // Стиснутий публічний ключ (33 байти)
    std::array<uint8_t, 65> vchSignature;     // Компактний підпис (65 байтів)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Транзакції
};
```

**Примітка:** Підпис (`vchSignature`) виключено з обчислення хешу блоку для запобігання ковкості.

**Реалізація:** `src/primitives/block.h`

### Сигнатура генерації

Сигнатура генерації створює ентропію майнінгу та запобігає атакам попереднього обчислення.

**Обчислення:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Блок генезису:** Використовує жорстко закодовану початкову сигнатуру генерації

**Реалізація:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (викликається з `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Базова ціль (складність)

Базова ціль є оберненою до складності — вищі значення означають легший майнінг.

**Алгоритм налаштування:**
- Цільовий час блоку: 120 секунд (усі мережі)
- Інтервал налаштування: Кожен блок
- Використовує ковзне середнє недавніх базових цілей
- Обмежено для запобігання екстремальним коливанням складності

**Реалізація:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (обчислюється в `src/node/blockstorage.cpp` під час створення запису індексу блоку та кешується як `CBlockIndex::nNextBaseTarget`); розмір вікна в `src/consensus/params.h`

### Рівні масштабування

PoCX підтримує масштабований proof-of-work у файлах плотів через рівні масштабування (Xn).

У коді, полях RPC та назвах помилок рівень масштабування називається *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Обидва слова означають те саме.

**Динамічні межі:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Мінімальний прийнятний рівень
    uint32_t nPoCXTargetCompression;  // Рекомендований рівень
};
```

**Графік збільшення масштабування:**
- На халвінгах 1, 3, 7, 15 і 31 (приблизно роки 4, 12, 28, 60 і 124) мінімальний і цільовий рівні зростають на 1 кожен
- Підтримує запас міцності між витратами на створення плотів і пошуком
- Максимальний рівень масштабування: 7 (цільовий = мінімальний + 1, де мінімальний обмежено значенням 6)

**Реалізація:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Процес майнінгу

### 1. Отримання інформації про майнінг

**Команда RPC:** `get_mining_info`

**Процес:**
1. Виклик `GetNewBlockContext(chainman)` для отримання поточного стану блокчейну
2. Обчислення динамічних меж стиснення для поточної висоти
3. Повернення параметрів майнінгу

**Відповідь:**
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

Показано лише поля, специфічні для PoCX. Відповідь також містить стандартні поля `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` та, опціонально, `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Реалізація:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Примітки:**
- `cs_main` утримується протягом усього виклику
- `target_quality` завжди дорівнює максимуму uint64 (не використовується)
- `block_hash` — це хеш верхівки; його потрібно повернути в `submit_nonce`, і він слугує індикатором застарілості

### 2. Зовнішній майнінг

**Обов'язки зовнішнього майнера:**
1. Читання файлів плотів з диска
2. Обчислення scoop на основі сигнатури генерації та висоти
3. Пошук nonce з найкращим дедлайном
4. Подання до вузла через `submit_nonce`

**Формат файлу плоту:**
- На основі формату POC2 (Burstcoin)
- Покращений виправленнями безпеки та покращеннями масштабованості

**Реалізація майнера:** Зовнішня (напр., на основі Scavenger)

### 3. Подання та валідація Nonce

**Команда RPC:** `submit_nonce`

**Параметри:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (опціонально)
```

- `raw_quality` має довідковий характер: вузол переобчислює якість і не використовує подане значення
- `coinbase_outputs` — опціональний розподіл виплат пулу, масив `{address, amount_sat}`

**Результат:** `{ "raw_quality": ..., "poc_time": ... }` (обчислена якість і time-bended час кування в секундах)

**Потік валідації (оптимізований порядок):**

#### Крок 1: Швидка валідація формату
```cpp
// ID облікового запису: 40 hex символів = 20 байтів
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex символи = 32 байти
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Крок 2: Отримання контексту
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Повертає: height, generation_signature, base_target, block_hash
```

**Блокування:** `cs_main` захоплюється ненадовго під час отримання контексту та перевірки гаманця

#### Крок 3: Валідація контексту
```cpp
// Перевірка висоти
if (height != context.height) reject;

// Перевірка хешу блоку
if (block_hash != context.block_hash) reject;

// Перевірка сигнатури генерації
if (submitted_gen_sig != context.generation_signature) reject;

// Перевірка базової цілі
if (base_target != context.base_target) reject;
```

#### Крок 4: Перевірка гаманця
```cpp
// Визначення ефективного підписанта (з урахуванням призначень)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Перевірка кожного завантаженого гаманця на наявність приватного ключа ефективного підписанта
// haveAccountKey() повертає Available, Locked або Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Підтримка призначень:** Власник плоту може призначити права кування іншій адресі. Гаманець повинен мати ключ для ефективного підписанта, не обов'язково для власника плоту. Достатньо одного гаманця з доступним ключем; про заблокований гаманець повідомляється окремо, щоб оператор міг його розблокувати.

#### Крок 5: Валідація стиснення
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Крок 6: Валідація доказу
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 байтів
    block_height,
    nonce,
    seed,                // 32 байти
    compression,
    &result             // Вивід: quality
);
```

**Алгоритм:**
1. Декодування сигнатури генерації з hex
2. Обчислення якості на вказаному рівні стиснення
3. Обчислення сирого дедлайну = quality / base_target (без перевірки порогу)
4. Повернення сирого значення якості

**Реалізація:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Крок 7: Обчислення Time Bending
```cpp
// Сирий дедлайн з урахуванням складності (секунди)
uint64_t raw_deadline = quality / base_target;

// Time-bended дедлайн (секунди), повертається майнеру як poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Формула Time Bending:**
```
Y = scale * (X^(1/3))
де:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Призначення:** Трансформує експоненційний розподіл у розподіл Вейбулла (форма k=3). Дуже хороші рішення куються пізніше (мережа має час просканувати свої диски), а погані рішення куються раніше. Це скорочує довгі блоки, зберігаючи середнє значення 120 секунд.

**Реалізація:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Крок 8: Подання до кувача
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // єдиний індикатор застарілості
    coinbase_outputs  // опціональний розподіл виплат пулу (порожньо = один вихід)
);
```

**Дизайн на основі черги:**
- Подання додається до черги (відхиляється, якщо черга заповнена — `MAX_QUEUE_SIZE` = 1000, помилка `"Submission queue is full, please try again later"`)
- RPC повертається негайно
- Робочий потік обробляє асинхронно

**Реалізація:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Обробка черги кувача

**Архітектура:**
- Один постійний робочий потік
- FIFO черга подань
- Стан кування захищений `m_forging_mutex` (записується робочим потоком, читається зворотним викликом захисного кування з валідації)
- `cs_main` захоплюється лише ненадовго і ніколи не утримується під час очікування

**Головний цикл робочого потоку:**
```cpp
while (!shutdown) {
    // 1. Запит на захисне кування (найвищий пріоритет)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Перевірка на подання в черзі
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Очікування дедлайну або нового подання
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // прокидається щонайменше кожні 30 секунд
    }
}
```

**Захисне кування:** Коли надходить конкуруючий блок для тієї самої верхівки, валідація викликає `TryDefensiveForge()` через зареєстрований зворотний виклик. Якщо локальне рішення має кращу (нижчу) якість, робочий потік кує негайно, не чекаючи свого дедлайну, а вхідний блок відхиляється з `"pocx-defensive-forge"`. Див. [Розділ 5: Таймінг і безпека](5-timing-security.md#механізм-захисного-кування).

**Логіка ProcessSubmission:**
```
1. Отримання свіжого контексту: GetNewBlockContext(*chainman)

2. Перевірка на застарілість (мовчазне відкидання):
   - Невідповідність block_hash → відкинути (охоплює висоту, gen_sig і реорганізації)

3. Обчислення time-bended дедлайну:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Порівняння якості (нижча = краща):
   - Якщо quality >= current_best для тієї самої верхівки → відкинути

5. Оновлення стану кування:
   - Припинення поточного кування (якщо знайдено краще)
   - Збереження: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Обчислення: forge_time = tip_block_time + deadline
   - Збереження хешу верхівки для виявлення реорганізацій
```

**Реалізація:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Очікування дедлайну та кування блоку

**WaitForDeadlineOrNewSubmission:**

**Умови очікування:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**При досягненні дедлайну — валідація свіжого контексту:**
```
1. Отримання поточного контексту: GetNewBlockContext(*chainman)

2. Валідація хешу верхівки (охоплює висоту, gen_sig і реорганізації):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Крайній випадок базової цілі:
   if (forging_base_target != current_base_target) {
       // Перерахунок дедлайну з новою базовою ціллю
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Очікування знову
   }

4. Все валідно → ForgeBlock()
```

**Процес ForgeBlock:**

```
1. Визначення ефективного підписанта (підтримка призначень):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Створення скрипту coinbase:
   coinbase_script = P2WPKH(effective_signer);  // Платить ефективному підписанту

3. Створення шаблону блоку:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Опціональний розподіл виплат пулу:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // залишок — ефективному підписанту

5. Додавання доказу PoCX:
   block.pocxProof.account_id = plot_address;    // Оригінальна адреса плоту
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Перерахунок кореня Merkle:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Лише для захисного кування: nTime зсувається вперед до початкового дедлайну (до підписання)

8. Підпис блоку (wallet->signPoCXBlock):
   // Використання ключа ефективного підписанта (може відрізнятися від власника плоту)
   block.vchPubKey = effective_signer_pubkey;    // встановлюється першим, хеш блоку його охоплює
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Подання до ланцюга:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Обробка результату:
   if (accepted) {
       log_success();
       reset_forging_state();  // Готовий до наступного блоку
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Реалізація:**
- Оркестрація: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Кроки 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Підписання: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Ключові проектні рішення:**
- Coinbase за замовчуванням платить ефективному підписанту (один вихід, дотримується призначень); опціональний розподіл `coinbase_outputs` оплачує перелічені виходи, а залишок надсилає ефективному підписанту. Одержувач coinbase не забезпечується консенсусом
- Доказ містить оригінальну адресу плоту (для валідації)
- Підпис від ключа ефективного підписанта (доказ володіння)
- Створення шаблону автоматично включає транзакції mempool

---

## Валідація блоків

### Потік валідації вхідного блоку

Коли блок отримано з мережі або подано локально, він проходить валідацію в кількох етапах:

### Етап 1: Валідація заголовка (CheckBlockHeader)

**Контекстно-незалежна валідація:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Валідація PoCX (коли визначено ENABLE_POCX, встановлено fCheckPOW і висота > 0):**

1. **Валідація підпису**: Перевірка підпису блоку через `VerifyPoCXBlockCompactSignature()` (помилка: `"bad-pocx-sig"`)
2. **Перевірка діапазону стиснення**: Перевірка, що `compression` у межах із `GetPoCXCompressionBounds()` (помилка: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Повна валідація доказу PoC через `ValidateProofOfCapacity()` (помилка: `"bad-pocx-proof"`)
4. **Відповідність якості**: Подана якість повинна збігатися з обчисленою (помилка: `"bad-pocx-quality-mismatch"`)

Кроки 3 і 4 пропускаються, коли встановлено `skip_pocx_proof`, тобто коли доказ заголовка вже провалідовано (пакетна валідація під час синхронізації заголовків, `src/pocx/consensus/batch_validation.cpp`). На regtest замість них приймається детермінований синтетичний доказ (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Реалізація:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Етап 2: Валідація блоку (CheckBlock)

**Валідує:**
- Коректність кореня Merkle
- Валідність транзакцій
- Вимоги до coinbase
- Обмеження розміру блоку
- Стандартні правила консенсусу Bitcoin

**Реалізація:** `src/validation.cpp:CheckBlock()`

### Етап 3: Контекстна валідація заголовка (ContextualCheckBlockHeader)

**Валідація специфічна для PoCX:**

```cpp
#ifdef ENABLE_POCX
    // Крок 1: Валідація висоти блоку
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Крок 2: Валідація сигнатури генерації
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Крок 3: Валідація базової цілі
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Крок 4: Мітка часу не надто далеко в майбутньому (MAX_FUTURE_BLOCK_TIME = 15 секунд)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Крок 5: Мітка часу не йде назад
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Крок 6: Перевірка таймінгу дедлайну (time-bended дедлайн <= минулий час)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Крок 7: Захисне кування (не є правилом валідності, пір не карається)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Кроки валідації:**
1. **Висота:** Повинна дорівнювати висоті попереднього блоку + 1
2. **Сигнатура генерації:** Повинна збігатися зі значенням, обчисленим з попереднього блоку
3. **Базова ціль:** Повинна збігатися з попередньо обчисленим значенням з попереднього блоку
4. **Обмеження майбутнього:** Мітка часу щонайбільше на 15 секунд випереджає локальний годинник
5. **Монотонний час:** Мітка часу не раніша за мітку попереднього блоку
6. **Таймінг дедлайну:** Time-bended дедлайн повинен бути ≤ минулого часу
7. **Захисне кування:** Блок відхиляється, якщо локальний кувач має краще рішення для тієї самої верхівки (див. [Розділ 5](5-timing-security.md#механізм-захисного-кування))

**Реалізація:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Етап 4: Підключення блоку (ConnectBlock)

**Повна контекстна валідація:**

```cpp
#ifdef ENABLE_POCX
    // Розширена валідація підпису з підтримкою призначень
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Розширена валідація підпису:**
1. Виконання базової валідації підпису
2. Витягування ID облікового запису з відновленого pubkey
3. Отримання ефективного підписанта для адреси плоту: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Перевірка відповідності облікового запису pubkey ефективному підписанту

**Логіка призначень:**
```cpp
// Чиста функція: викликач визначає призначення через
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) і передає його
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Повернення призначеного підписанта
    }

    return plotAddress;  // Без призначення - підписує власник плоту
}
```

**Реалізація:**
- Підключення: `src/validation.cpp:ConnectBlock()`
- Розширена валідація: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Логіка призначень: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Етап 5: Активація ланцюга

**Потік ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Валідація та збереження на диск
    2. ActivateBestChain → Оновлення верхівки ланцюга, якщо це найкращий ланцюг
    3. Сповіщення мережі про новий блок
```

**Реалізація:** `src/validation.cpp:ProcessNewBlock()`

### Підсумок валідації

**Повний шлях валідації:**
```
Отримання блоку
    ↓
CheckBlockHeader (підпис, стиснення, доказ PoC, відповідність якості)
    ↓
CheckBlock (транзакції, merkle)
    ↓
ContextualCheckBlockHeader (висота, gen sig, base target, дедлайн)
    ↓
ConnectBlock (розширений підпис з призначеннями, переходи стану)
    ↓
ActivateBestChain (обробка реорганізацій, розширення ланцюга)
    ↓
Мережеве розповсюдження
```

---

## Система призначень

### Огляд

Призначення дозволяють власникам плотів делегувати права кування іншим адресам, зберігаючи при цьому володіння плотом.

**Випадки використання:**
- Пул-майнінг (плоти призначаються на адресу пулу)
- Холодне зберігання (ключ майнінгу окремо від володіння плотом)
- Багатосторонній майнінг (спільна інфраструктура)

### Архітектура призначень

**Дизайн тільки на OP_RETURN:**
- Призначення зберігаються у виходах OP_RETURN (без UTXO)
- Без вимог витрачання (без dust, без комісій за утримання)
- Відстежуються в розширеному стані CCoinsViewCache
- Активуються після періоду затримки (за замовчуванням: 30 блоків; 4 на regtest)

**Стани призначень:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Призначення не існує
    ASSIGNING = 1,   // Призначення очікує активації (період затримки)
    ASSIGNED = 2,    // Призначення активне, кування дозволено
    REVOKING = 3,    // Скасування очікує (період затримки, ще активне)
    REVOKED = 4      // Скасування завершено, призначення більше не активне
};
```

### Створення призначень

**Формат транзакції:**
```cpp
Transaction {
    inputs: [...]  // щонайменше один вхід P2WPKH з адреси плоту (доводить володіння)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // один 44-байтовий push (ASSIGNMENT_MARKER)
    ]
}
```

**Правила валідації:**
1. Вхід повинен бути підписаний власником плоту (доводить володіння): вхід P2WPKH з адреси плоту, підписаний простим SIGHASH_ALL
2. OP_RETURN містить валідні дані призначення
3. Плот повинен бути UNASSIGNED або REVOKED
4. Без дублікатів очікуваних призначень у mempool і щонайбільше одне призначення на плот у блоці
5. Мінімальна комісія транзакції сплачена

**Активація:**
- Призначення стає ASSIGNING на висоті підтвердження
- Стає ASSIGNED після періоду затримки (4 блоки regtest, 30 блоків mainnet)
- Затримка запобігає швидким перепризначенням під час гонок блоків

**Реалізація:** `src/pocx/assignments/opcodes.h`, валідація в ConnectBlock

### Скасування призначень

**Формат транзакції:**
```cpp
Transaction {
    inputs: [...]  // щонайменше один вхід P2WPKH з адреси плоту (доводить володіння)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // один 24-байтовий push (REVOCATION_MARKER)
    ]
}
```

**Правила валідації:**
1. Той самий доказ володіння, що й для призначень
2. Плот повинен бути ASSIGNED (помилка: `"cannot-revoke-inactive"`); призначення, яке ще перебуває в затримці активації, скасувати не можна
3. Щонайбільше одне скасування на плот у блоці, і не в тому самому блоці, що й призначення для цього плоту

**Ефект:**
- Стан переходить до REVOKING
- Через `nForgingRevocationDelay` блоків (720 mainnet, 8 regtest) переходить до REVOKED
- Власник плоту може знову кувати після того, як скасування набуде чинності
- Після цього можна створити нове призначення

### Валідація призначень під час майнінгу

**Визначення ефективного підписанта:**
```cpp
// У валідації submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// У куванні блоку
coinbase_script = P2WPKH(effective_signer);  // Винагорода за замовчуванням йде сюди

// У підписі блоку
signature = effective_signer_key.SignCompact(hash);  // Повинен підписати ефективним підписантом
```

**Валідація блоку:**
```cpp
// У VerifyPoCXBlockCompactSignature (розширена)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Ключові властивості:**
- Доказ завжди містить оригінальну адресу плоту
- Підпис повинен бути від ефективного підписанта
- Coinbase за замовчуванням платить ефективному підписанту (опціональний розподіл `coinbase_outputs`, залишок — ефективному підписанту; не забезпечується консенсусом)
- Валідація використовує стан призначення на висоті блоку

---

## Мережеве розповсюдження

### Оголошення блоку

**Стандартний P2P протокол Bitcoin:**
1. Скований блок подається через `ProcessNewBlock()`
2. Блок валідується та додається до ланцюга
3. Мережеве сповіщення: `m_options.signals->BlockConnected()`
4. P2P рівень розсилає блок пірам

**Реалізація:** Стандартна обробка мережі Bitcoin Core

### Ретрансляція блоків

**Компактні блоки (BIP 152):**
- Використовуються для ефективного розповсюдження блоків
- Спочатку надсилаються лише ID транзакцій
- Піри запитують відсутні транзакції

**Ретрансляція повних блоків:**
- Резервний варіант коли компактні блоки не працюють
- Передаються повні дані блоку

### Реорганізації ланцюга

**Обробка реорганізацій:**
```cpp
// У робочому потоці кувача
if (current_tip_hash != stored_tip_hash) {
    // Виявлено реорганізацію ланцюга
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Рівень блокчейну:**
- Стандартна обробка реорганізацій Bitcoin Core
- Найкращий ланцюг визначається за chainwork
- Від'єднані блоки повертаються до mempool

---

## Технічні деталі

### Запобігання взаємним блокуванням

**Патерн взаємного блокування ABBA (запобігається):**
```
Потік A: cs_main → cs_wallet
Потік B: cs_wallet → cs_main
```

**Рішення:**
1. **submit_nonce:** `cs_main` захоплюється ненадовго двічі і ніколи не утримується під час валідації доказу
   - `GetNewBlockContext()` обробляє блокування внутрішньо
   - Друге коротке захоплення для пошуку призначення
   - Уся валідація до подання кувачу

2. **Кувач:** Архітектура на основі черги
   - Один робочий потік (приєднується під час завершення роботи)
   - Свіжий контекст при кожному доступі
   - `cs_main` захоплюється лише для коротких запитів верхівки і ніколи під час утримання `cs_wallet`

3. **Перевірки гаманця:** Виконуються до дорогих операцій
   - Раннє відхилення якщо ключ недоступний
   - Окремо від доступу до стану блокчейну

### Оптимізації продуктивності

**Швидкий провал валідації:**
```
1. Перевірки формату (негайні)
2. Валідація контексту (легка)
3. Перевірка гаманця (локальна)
4. Валідація доказу (дорога SIMD)
```

**Одноразове отримання контексту:**
- Один виклик `GetNewBlockContext()` на подання
- Кешування результатів для кількох перевірок
- Ще одне коротке захоплення cs_main (пошук призначення в RPC, час верхівки в кувачі)

**Ефективність черги:**
- Легка структура подання
- Без base_target/deadline в черзі (перераховуються свіжі)
- Мінімальний відбиток пам'яті

### Обробка застарілості

**Дизайн "простого" кувача:**
- Без підписок на події інтерфейсу валідації (єдиний хук — зворотний виклик захисного кування, що викликається з валідації заголовка)
- Ледача валідація коли потрібно
- Мовчазне відкидання застарілих подань

**Переваги:**
- Проста архітектура
- Без складної синхронізації
- Стійкість до крайніх випадків

**Оброблювані крайні випадки:**
- Зміни хешу верхівки (новий блок, нова висота, нова сигнатура генерації) → відкинути
- Зміни базової цілі → перерахувати дедлайн
- Реорганізації → скинути стан кування

### Криптографічні деталі

**Сигнатура генерації:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Хеш підпису блоку:**
```cpp
// Використовує HashWriter (подвійний SHA256) із серіалізацією Bitcoin (рядки з префіксом довжини)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // подвійний SHA256
```

**Формат компактного підпису:**
- 65 байтів: [recovery_id][r][s]
- Дозволяє відновлення публічного ключа
- Використовується для економії простору

**ID облікового запису:**
- 20-байтовий HASH160 стиснутого публічного ключа
- Той самий 20-байтовий хеш ключа, що й witness-програма P2WPKH; PoCX приймає лише адреси P2WPKH (bech32)

### Відомі обмеження

1. Без метрик продуктивності (частота подань, розподіл дедлайнів)
2. Без детальної категоризації помилок для майнерів
3. Обмежене запитування статусу кувача (поточний дедлайн, глибина черги)

---

## Посилання на код

**Основні реалізації:**
- Інтерфейс RPC: `src/pocx/rpc/mining.cpp`
- Черга кувача: `src/pocx/mining/scheduler.cpp`
- Валідація доказу: `src/pocx/consensus/proof.cpp`
- Валідація підпису: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Валідація блоків: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Логіка призначень: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Управління контекстом: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Структури даних:**
- Формат блоку: `src/primitives/block.h`
- Параметри консенсусу: `src/consensus/params.h`
- Відстеження призначень: `src/coins.h` (розширення CCoinsViewCache)

---

## Додаток: Специфікації алгоритмів

### Формула Time Bending

**Математичне визначення:**
```
raw_deadline = quality / base_target  (сирий)

time_bended_deadline = scale * (raw_deadline)^(1/3)

де:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Реалізація:**
- Арифметика з фіксованою точкою (формат Q42)
- Цілочисельне обчислення кубічного кореня
- Оптимізовано для 256-бітної арифметики

### Обчислення якості

**Процес:**
1. Виведення індексу scoop (0–4095) із сигнатури генерації та висоти
2. Отримання цього scoop відповідного nonce на заявленому рівні масштабування: майнер читає його з плоту, валідатор генерує його заново (XOR 2^level базових nonces)
3. Хеш: `Shabal256Lite(scoop_data, generation_signature)`
4. Результат — це якість (менше — краще)

**Масштабування:**
- Рівень X0: Базовий рівень POC2 (теоретичний)
- Рівень X1: Базовий рівень XOR-transpose
- Рівень Xn: 2^(n-1) × вбудована робота X1
- Вище масштабування = більше роботи генерації плоту

### Налаштування базової цілі

**Налаштування кожного блоку:**
1. Обчислення ковзного середнього недавніх базових цілей
2. Обчислення фактичного часу vs цільового часу для ковзного вікна
3. Пропорційне налаштування базової цілі
4. Обмеження для запобігання екстремальних коливань

**Формула:**
```
avg_base_target = moving_average(недавні базові цілі)

// Гібридна корекція: реальний час, скоригований на time-bended дедлайни
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target кожного блоку у вікні (його сирий, не time-bended дедлайн)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // ніколи не легше, ніж у генезисі
new_base_target = max(new_base_target, 1)
```

Блок, що йде після генезису, використовує базову ціль генезису без змін.

---

*Ця документація відображає реалізацію консенсусу PoCX станом на v31.3.1-pocx (грудень 2026).*

---

[← Назад: Формат плотів](2-plot-format.md) | [📘 Зміст](index.md) | [Далі: Призначення кування →](4-forging-assignments.md)
