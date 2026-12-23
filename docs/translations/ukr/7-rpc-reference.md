[← Назад: Параметри мережі](6-network-parameters.md) | [📘 Зміст](index.md) | [Далі: Посібник з гаманця →](8-wallet-guide.md)

---

# Розділ 7: Довідник інтерфейсу RPC

Повний довідник команд RPC Bitcoin-PoCX, включаючи RPC майнінгу, управління призначеннями та модифіковані RPC блокчейну.

---

## Зміст

1. [Конфігурація](#конфігурація)
2. [RPC майнінгу PoCX](#rpc-майнінгу-pocx)
3. [RPC призначень](#rpc-призначень)
4. [Модифіковані RPC блокчейну](#модифіковані-rpc-блокчейну)
5. [Вимкнені та обмежені RPC](#вимкнені-та-обмежені-rpc)
6. [Приклади інтеграції](#приклади-інтеграції)
7. [Обробка помилок](#обробка-помилок)

---

## Конфігурація

### RPC майнінгу

`get_mining_info` завжди доступний при компіляції з `ENABLE_POCX=ON`; `submit_nonce` додатково потребує збірки з підтримкою гаманця (`ENABLE_WALLET`). Потрібна стандартна автентифікація RPC. `submit_nonce` обмежений лише чергою подань (1000 записів); коли черга заповнена, виклик завершується помилкою, і майнер повинен повторити спробу.

**Реалізація**: `src/pocx/rpc/mining.cpp`

---

## RPC майнінгу PoCX

### get_mining_info

**Категорія**: mining

**Потрібен гаманець**: Ні

**Призначення**: Повертає поточні параметри майнінгу, необхідні зовнішнім майнерам для сканування файлів плотів та обчислення дедлайнів.

**Параметри**: Немає

**Повертані значення**:
```jsonc
{
  "blocks": 12344,                           // числове, поточна висота блоку
  "currentblockweight": 4000,                // числове, опціонально (останній зібраний блок)
  "currentblocktx": 0,                       // числове, опціонально (останній зібраний блок)
  "pooledtx": 3,                             // числове, транзакції mempool
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // назва мережі
  "signet_challenge": "5121...",             // hex, лише signet
  "generation_signature": "abc123...",       // hex, 64 символи
  "base_target": 36650387592,                // числове
  "height": 12345,                           // числове, висота наступного блоку
  "block_hash": "def456...",                 // hex, поточна верхівка ланцюга
  "target_quality": 18446744073709551615,    // uint64_max (усі рішення приймаються)
  "minimum_compression_level": 1,            // числове
  "target_compression_level": 2,             // числове
  "warnings": []                             // масив рядків (попередження мережі та блокчейну)
}
```

**Опис полів**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Загальні поля вузла, як у `getmininginfo` Bitcoin Core
- `generation_signature`: Детермінована ентропія майнінгу для цієї висоти блоку
- `base_target`: Поточна складність (вище = легше)
- `height`: Висота блоку, на яку повинні орієнтуватися майнери
- `block_hash`: Хеш поточної верхівки ланцюга (батьківського блоку для блоку, що майниться). Його потрібно передати без змін у `submit_nonce`; невідповідність відхиляється як застаріле подання
- `target_quality`: Поріг якості (наразі uint64_max, без фільтрації)
- `minimum_compression_level`: Мінімальний прийнятний рівень масштабування
- `target_compression_level`: Рекомендований рівень масштабування

**Коди помилок**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Вузол імпортує або переіндексовує блоки (не виникає під час звичайної синхронізації з мережею)

**Приклад**:
```bash
bitcoin-cli get_mining_info
```

**Реалізація**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Категорія**: mining

**Потрібен гаманець**: Так (для приватних ключів)

**Призначення**: Подання рішення майнінгу PoCX. Валідує доказ, ставить у чергу для time-bended кування та автоматично створює блок у запланований час.

**Параметри**:
1. `block_hash` (рядок hex, обов'язково) - Хеш поточної верхівки ланцюга (`block_hash` з `get_mining_info`)
2. `height` (числове, обов'язково) - Висота блоку, що майниться (`height` з `get_mining_info`)
3. `generation_signature` (рядок hex, обов'язково) - Сигнатура генерації (64 символи)
4. `base_target` (числове, обов'язково) - Базова ціль для цього блоку
5. `account_id` (рядок hex, обов'язково) - ID облікового запису (рівно 40 hex символів = 20 байтів; адреса не приймається)
6. `seed` (рядок hex, обов'язково) - Seed плоту (64 hex символи = 32 байти)
7. `nonce` (числове, обов'язково) - Nonce майнінгу
8. `compression` (числове, обов'язково) - Рівень масштабування плоту; має лежати в межах `minimum_compression_level`..`target_compression_level` з `get_mining_info` (наразі 1-2)
9. `raw_quality` (числове, обов'язково) - Якість, обчислена майнером (довідкове значення; вузол обчислює її заново)
10. `coinbase_outputs` (масив, опціонально) - Розподіл виплат пулу `[{"address": "...", "amount_sat": n}, ...]`; залишок (нерозподілена винагорода плюс усі комісії) іде ефективному підписанту. Якщо не вказано = один вихід ефективному підписанту

**Повертані значення** (успіх):
```jsonc
{
  "raw_quality": 120,       // сира якість з валідації доказу
  "poc_time": 45            // time-bended час кування в секундах
}
```

Поля `accepted` немає. У разі відхилення RPC **не** повертає JSON-об'єкт — він кидає `JSONRPCError` (див. Коди помилок нижче).

**Кроки валідації**:
1. **Валідація формату** (швидкий провал):
   - ID облікового запису: рівно 40 hex символів
   - Seed: рівно 64 hex символи
2. **Валідація контексту**:
   - Хеш блоку повинен відповідати поточній верхівці
   - Висота повинна відповідати поточній верхівці + 1
   - Сигнатура генерації повинна відповідати поточній
   - Базова ціль повинна відповідати поточній
3. **Перевірка гаманця**:
   - Визначення ефективного підписанта (перевірка на активні призначення)
   - Перевірка наявності приватного ключа гаманця для ефективного підписанта
4. **Валідація доказу** (дорога):
   - Валідація доказу PoCX з межами стиснення
   - Обчислення сирої якості
5. **Подання планувальнику**:
   - Ставить nonce в чергу для time-bended кування
   - Блок буде створено автоматично в forge_time

**Коди помилок** (кидаються як `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Невалідний формат (account_id, seed), невідповідність висоти (`"Invalid height: expected X, got Y"`), рівень стиснення поза межами [мінімум, ціль] або некоректний запис `coinbase_outputs`
- `RPC_VERIFY_REJECTED`: Невідповідність хешу блоку, невідповідність сигнатури генерації, невідповідність базової цілі або провал валідації доказу
- `RPC_INVALID_ADDRESS_OR_KEY`: Немає приватного ключа для ефективного підписанта або невалідна адреса в `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` поза допустимим діапазоном у `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Гаманець, що містить ключ ефективного підписанта, заблокований (розблокуйте за допомогою `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Черга подань заповнена
- `RPC_INTERNAL_ERROR`: Не вдалося ініціалізувати планувальник PoCX

**Коди помилок валідації доказу** (`error_code` у повідомленні `PoCX validation failed: ...` помилки `RPC_VERIFY_REJECTED`; `-2`, `-107` і `-108` трапляються лише під час валідації блоків, але ніколи в `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Приклад**:
```bash
bitcoin-cli submit_nonce \
  "blockhash..." \
  12345 \
  "gensig..." \
  18325193796 \
  "1234567890abcdef1234567890abcdef12345678" \
  "seed..." \
  999888777 \
  1 \
  123456789
```

**Примітки**:
- Подання асинхронне - RPC повертається негайно, блок кується пізніше
- Time Bending затримує хороші рішення, щоб дозволити мережеве сканування плотів
- Система призначень: якщо плот призначено, гаманець повинен мати ключ адреси кування
- Межі стиснення динамічно налаштовуються на основі висоти блоку

**Реалізація**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## RPC призначень

### get_assignment

**Категорія**: mining

**Потрібен гаманець**: Ні

**Призначення**: Запит статусу призначення кування для адреси плоту. Тільки для читання, гаманець не потрібен.

**Параметри**:
1. `plot_address` (рядок, обов'язково) - Адреса плоту (формат bech32 P2WPKH)
2. `height` (числове, опціонально) - Висота блоку для запиту (за замовчуванням: поточна верхівка)

**Повертані значення** (без призначення):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Повертані значення** (активне призначення):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": false
}
```

**Повертані значення** (скасування):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "REVOKING",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": true,
  "revocation_txid": "def456...",
  "revocation_height": 12300,
  "revocation_effective_height": 13020
}
```

**Повертані значення** (очікувана операція в mempool, додається до будь-якого з наведених вище):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": "",
  "pending": {
    "type": "assignment",
    "txid": "abc123...",
    "forging_address": "pocx1qforger..."
  }
}
```

`pending` з'являється лише тоді, коли `height` не вказано і mempool містить непідтверджене призначення або скасування для плоту. `type` — це `"assignment"` або `"revocation"`; `forging_address` присутній лише для призначення. Усі інші поля залишаються підтвердженим поданням.

**Стани призначень**:
- `UNASSIGNED`: Призначення не існує
- `ASSIGNING`: Транзакція призначення підтверджена, затримка активації в процесі
- `ASSIGNED`: Призначення активне, права кування делеговані
- `REVOKING`: Транзакція скасування підтверджена, ще активне до закінчення затримки
- `REVOKED`: Скасування завершено, права кування повернуті власнику плоту

**Коди помилок**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Невалідна адреса або не P2WPKH (bech32)

**Приклад**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Реалізація**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Категорія**: wallet

**Потрібен гаманець**: Так (повинен бути завантажений та розблокований)

**Призначення**: Створення транзакції призначення кування для делегування прав кування іншій адресі (напр., пулу майнінгу).

**Параметри**:
1. `plot_address` (рядок, обов'язково) - Адреса власника плоту (повинен володіти приватним ключем, P2WPKH bech32)
2. `forging_address` (рядок, обов'язково) - Адреса для призначення прав кування (P2WPKH bech32)
3. `fee_rate` (числове, опціонально) - Ставка комісії в BTCX/kvB (за замовчуванням: `0` → стандартна оцінка мінімальної комісії гаманця; типове значення 10× minRelayFee застосовується лише в діалозі Qt GUI, а не в цьому RPC)

**Повертані значення**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Вимоги**:
- Гаманець завантажений та розблокований
- Приватний ключ для plot_address в гаманці
- Обидві адреси повинні бути P2WPKH (формат bech32: pocx1q... mainnet, tpocx1q... testnet)
- Адреса плоту повинна мати підтверджені UTXO (доводить володіння)
- Плот повинен бути у стані UNASSIGNED або REVOKED (плот у стані ASSIGNING, ASSIGNED чи REVOKING відхиляється; спочатку скасуйте призначення й дочекайтеся завершення затримки скасування)

**Структура транзакції**:
- Вхід: UTXO з адреси плоту (доводить володіння)
- Вихід: OP_RETURN скрипт (46 байтів) = опкод `OP_RETURN` + 1-байтова довжина push + 44-байтовий блок даних (маркер `POCX` 4 + plot_address 20 + forging_address 20)
- Вихід: Решта повертається до гаманця

**Активація**:
- Призначення стає ASSIGNING при підтвердженні
- Стає ASSIGNED після `nForgingAssignmentDelay` блоків
- Затримка запобігає швидкому перепризначенню під час форків ланцюга

**Коди помилок**:
- `RPC_WALLET_NOT_FOUND`: Гаманець недоступний
- `RPC_WALLET_UNLOCK_NEEDED`: Гаманець зашифрований та заблокований
- `RPC_WALLET_ERROR`: Створення транзакції не вдалося (адреса не P2WPKH, немає coins на адресі плоту, недостатньо коштів, оцінка комісії, підписання)
- `RPC_TRANSACTION_REJECTED`: Локальний mempool відхилив транзакцію (напр., `plot-not-available-for-assignment`, `assignment-conflict`); гаманець відмовляється від неї (abandon), тож coin плоту знову можна витрачати

З `-walletbroadcast=0` транзакція лише записується в гаманці, не подається, і перевірка mempool не виконується.

**Приклад**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Реалізація**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Категорія**: wallet

**Потрібен гаманець**: Так (повинен бути завантажений та розблокований)

**Призначення**: Скасування існуючого призначення кування, повернення прав кування власнику плоту.

**Параметри**:
1. `plot_address` (рядок, обов'язково) - Адреса плоту (повинен володіти приватним ключем, P2WPKH bech32)
2. `fee_rate` (числове, опціонально) - Ставка комісії в BTCX/kvB (за замовчуванням: `0` → стандартна оцінка мінімальної комісії гаманця; типове значення 10× minRelayFee застосовується лише в діалозі Qt GUI, а не в цьому RPC)

**Повертані значення**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Вимоги**:
- Гаманець завантажений та розблокований
- Приватний ключ для plot_address в гаманці
- Адреса плоту повинна бути P2WPKH (формат bech32)
- Адреса плоту повинна мати підтверджені UTXO

**Структура транзакції**:
- Вхід: UTXO з адреси плоту (доводить володіння)
- Вихід: OP_RETURN скрипт (26 байтів) = опкод `OP_RETURN` + 1-байтова довжина push + 24-байтовий блок даних (маркер `XCOP` 4 + plot_address 20)
- Вихід: Решта повертається до гаманця

**Ефект**:
- Стан переходить у REVOKING, щойно скасування підтверджено (до того `get_assignment` повідомляє про нього як про `pending`)
- Адреса кування все ще може кувати під час періоду затримки
- Стає REVOKED після `nForgingRevocationDelay` блоків
- Власник плоту може кувати після завершення скасування
- Можна створити нове призначення після завершення скасування

**Коди помилок**:
- `RPC_WALLET_NOT_FOUND`: Гаманець недоступний
- `RPC_WALLET_UNLOCK_NEEDED`: Гаманець зашифрований та заблокований
- `RPC_WALLET_ERROR`: Створення транзакції не вдалося (адреса не P2WPKH, немає coins на адресі плоту, недостатньо коштів, оцінка комісії, підписання)
- `RPC_TRANSACTION_REJECTED`: Локальний mempool відхилив транзакцію (напр., `cannot-revoke-inactive`, `revocation-conflict`); гаманець відмовляється від неї (abandon), тож coin плоту знову можна витрачати

З `-walletbroadcast=0` транзакція лише записується в гаманці, не подається, і перевірка mempool не виконується.

**Приклад**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Примітки**:
- Скасувати можна лише плот у стані ASSIGNED; у будь-якому іншому стані виклик завершується помилкою `RPC_TRANSACTION_REJECTED`, а від транзакції гаманець відмовляється
- Не можна скасувати скасування після подання

**Реалізація**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Модифіковані RPC блокчейну

### getdifficulty

**Модифікації PoCX**:
- **Обчислення**: `reference_base_target / current_base_target`
- **Референс**: Мережева ємність 1 TiB (base_target = 36650387592)
- **Інтерпретація**: Приблизна ємність сховища мережі в TiB
  - Приклад: `1.0` = ~1 TiB
  - Приклад: `1024.0` = ~1 PiB
- **Відмінність від PoW**: Представляє ємність, а не хешрейт

**Приклад**:
```bash
bitcoin-cli getdifficulty
# Повертає: 2048.5 (мережа ~2 PiB)
```

**Реалізація**: `src/rpc/blockchain.cpp`

---

### getblockheader

**Додані поля PoCX**:
- `time_since_last_block` (числове) - Секунди з попереднього блоку (додано поряд із mediantime)
- `poc_time` (числове) - Time-bended час кування в секундах
- `base_target` (числове) - Базова ціль складності PoCX
- `generation_signature` (рядок hex) - Сигнатура генерації
- `pocx_proof` (об'єкт):
  - `account_id` (рядок) - Обліковий запис плоту як адреса bech32
  - `seed` (рядок hex) - Seed плоту (32 байти)
  - `nonce` (числове) - Nonce майнінгу
  - `compression` (числове) - Використаний рівень масштабування
  - `quality` (числове) - Заявлене значення якості
- `pubkey` (рядок hex) - Публічний ключ підписанта блоку (33 байти)
- `signer_address` (рядок, опціонально) - Адреса підписанта блоку (присутня лише якщо pubkey валідний)
- `signature` (рядок hex) - Підпис блоку (65 байтів)

**Видалені поля PoCX**:
- `nonce`, `bits`, `target` - Видалено (специфічні для PoW; `mediantime` збережено)

**Приклад**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Реалізація**: `src/rpc/blockchain.cpp`

---

### getblock

**Модифікації PoCX**: Такі ж як getblockheader, плюс повні дані транзакцій

**Приклад**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose з деталями tx
```

**Реалізація**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**Додані поля PoCX**:
- `base_target` (числове) - Поточна базова ціль
- `generation_signature` (рядок hex) - Поточна сигнатура генерації

**Модифіковані поля PoCX**:
- `difficulty` - Використовує обчислення PoCX (на основі ємності)

**Видалені поля PoCX**:
- `bits`, `target` - Видалено (специфічні для PoW; `mediantime` збережено)

**Приклад**:
```bash
bitcoin-cli getblockchaininfo
```

**Реалізація**: `src/rpc/blockchain.cpp`

---

### getchainstates

**Додані поля PoCX** (для кожного chainstate):
- `base_target` (числове) - Базова ціль складності PoCX
- `generation_signature` (рядок hex) - Сигнатура генерації PoCX

**Видалені поля PoCX**:
- `bits`, `target` - Видалено (специфічні для PoW)

**Реалізація**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**Додані поля PoCX**:
- `pocx_type` (рядок, опціонально) - `assignment` або `revocation`, якщо транзакція містить маркер PoCX OP_RETURN; інакше відсутнє

**Реалізація**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**Додані поля PoCX**:
- `generation_signature` (рядок hex) - Для пул-майнінгу
- `base_target` (числове) - Для пул-майнінгу

**Видалені поля PoCX**:
- `target` - Видалено (замінено на `base_target`)
- `noncerange` - Видалено (специфічне для PoW)
- `bits` - Видалено (специфічне для PoW)

**Примітки**:
- Все ще включає повні дані транзакцій для побудови блоку
- Використовується серверами пулів для координованого майнінгу

**Приклад**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Реалізація**: `src/rpc/mining.cpp`

---

### submitblock

**Модифікації PoCX**:
- Якщо поданий блок не містить підпису, вузол підписує його на місці ключем ефективного підписанта з гаманця (гаманець, що містить цей ключ, має бути завантажений і розблокований)
- Уже підписаний блок обробляється як є
- Якщо блок не вдається підписати, кидається `RPC_INVALID_ADDRESS_OR_KEY`

**Реалізація**: `src/rpc/mining.cpp`

---

## Вимкнені та обмежені RPC

Наступні специфічні для PoW RPC вимкнені або обмежені в режимі PoCX:

### getnetworkhashps
- **Причина**: Хешрейт не застосовується до Proof of Capacity
- **Альтернатива**: Використовуйте `getdifficulty` для оцінки ємності мережі

### getmininginfo
- **Причина**: Повертає інформацію, специфічну для PoW
- **Альтернатива**: Використовуйте `get_mining_info` (специфічний для PoCX)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Статус**: Доступні як приховані команди (`generatetoaddress`, `generatetodescriptor`, `generateblock` працюють у regtest для тестування; `generate` — заглушка, яка завжди повертає `RPC_METHOD_NOT_FOUND`, як у Bitcoin Core)
- **Примітка**: На regtest ці команди кують блоки з детермінованим синтетичним доказом, підписаним вбудованим обліковим записом regtest; ні файли плотів, ні гаманець не задіяні. Якщо задано mocktime (`-mocktime` / `setmocktime`), годинник переводиться вперед до часу кування; інакше виклик завершується помилкою "block not yet forgeable" (блок ще не можна скувати), доки не мине дедлайн. Див. [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Продакшен**: Використовуйте зовнішній плотер + майнер + `submit_nonce`

**Реалізація**: `src/rpc/mining.cpp`

---

## Приклади інтеграції

### Інтеграція зовнішнього майнера

**Базовий цикл майнінгу**:
```python
import requests
import time

RPC_URL = "http://user:pass@localhost:8332"

def rpc_call(method, params=[]):
    payload = {
        "jsonrpc": "2.0",
        "id": "miner",
        "method": method,
        "params": params
    }
    response = requests.post(RPC_URL, json=payload).json()
    if response.get("error"):
        raise RuntimeError(f"{response['error']['code']}: {response['error']['message']}")
    return response["result"]

# Цикл майнінгу
while True:
    # 1. Отримання параметрів майнінгу
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Сканування файлів плотів (зовнішня реалізація)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Подання найкращого рішення (rpc_call кидає RuntimeError при відхиленні)
    try:
        result = rpc_call("submit_nonce", [
            info["block_hash"],
            height,
            gen_sig,
            base_target,
            best_nonce["account_id"],
            best_nonce["seed"],
            best_nonce["nonce"],
            best_nonce["compression"],
            best_nonce["raw_quality"]
        ])
        print(f"Solution accepted! Quality: {result['raw_quality']}, "
              f"Forge time: {result['poc_time']}s")
    except RuntimeError as e:
        print(f"Rejected: {e}")

    # 4. Очікування наступного блоку
    time.sleep(10)  # Інтервал опитування
```

---

### Патерн інтеграції пулу

**Робочий процес сервера пулу**:
1. Майнери створюють призначення кування на адресу пулу
2. Пул запускає гаманець з ключами адреси кування
3. Пул викликає `get_mining_info` та розподіляє майнерам
4. Майнери подають рішення через пул (не напряму в ланцюг)
5. Пул валідує та викликає `submit_nonce` з ключами пулу
6. Пул розподіляє винагороди згідно політики пулу

**Управління призначеннями**:
```bash
# Майнер створює призначення (з гаманця майнера)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Очікування активації (30 блоків mainnet)

# Пул перевіряє статус призначення
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Пул тепер може подавати nonces для цього плоту
# (гаманець пулу повинен мати приватний ключ pocx1qpool...)
```

---

### Запити оглядача блоків

**Запит даних блоку PoCX**:
```bash
# Отримання останнього блоку
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Отримання деталей блоку з доказом PoCX
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Витягування специфічних для PoCX полів
echo $BLOCK | jq '{
  height: .height,
  time_since_last: .time_since_last_block,
  poc_time: .poc_time,
  base_target: .base_target,
  generation_signature: .generation_signature,
  pocx_proof: .pocx_proof,
  signer_address: .signer_address,
  plot_address: .pocx_proof.account_id
}'
```

**Виявлення транзакцій призначень**:
```bash
# Сканування транзакції на OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Перевірка на маркер призначення (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Обробка помилок

### Типові патерни помилок

**Невідповідність висоти** (кидається `RPC_INVALID_PARAMETER`, код -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Рішення**: Повторно отримайте інформацію майнінгу, ланцюг просунувся вперед

**Невідповідність сигнатури генерації** (кидається `RPC_VERIFY_REJECTED`, код -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Рішення**: Повторно отримайте інформацію майнінгу, надійшов новий блок

**Немає приватного ключа**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Рішення**: Імпортуйте ключ для адреси плоту або кування

**Активація призначення очікує**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Рішення**: Дочекайтеся закінчення затримки активації

---

## Посилання на код

- **RPC майнінгу**: `src/pocx/rpc/mining.cpp`
- **RPC призначень**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **RPC блокчейну**: `src/rpc/blockchain.cpp`
- **Валідація доказу**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Стан призначень**: `src/pocx/assignments/assignment_state.cpp`
- **Створення транзакцій**: `src/pocx/assignments/transactions.cpp`

---

## Перехресні посилання

Пов'язані розділи:
- [Розділ 3: Консенсус і майнінг](3-consensus-and-mining.md) - Деталі процесу майнінгу
- [Розділ 4: Призначення кування](4-forging-assignments.md) - Архітектура системи призначень
- [Розділ 6: Параметри мережі](6-network-parameters.md) - Значення затримок призначень
- [Розділ 8: Посібник з гаманця](8-wallet-guide.md) - GUI для управління призначеннями

---

[← Назад: Параметри мережі](6-network-parameters.md) | [📘 Зміст](index.md) | [Далі: Посібник з гаманця →](8-wallet-guide.md)
