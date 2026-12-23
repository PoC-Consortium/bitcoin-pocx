[← Назад: Сетевые параметры](6-network-parameters.md) | [📘 Содержание](index.md) | [Далее: Руководство по кошельку →](8-wallet-guide.md)

---

# Глава 7: Справочник по RPC-интерфейсу

Полный справочник по RPC-командам Bitcoin-PoCX, включая RPC майнинга, управление делегированием и модифицированные RPC блокчейна.

---

## Содержание

1. [Конфигурация](#конфигурация)
2. [RPC майнинга PoCX](#rpc-майнинга-pocx)
3. [RPC делегирования](#rpc-делегирования)
4. [Модифицированные RPC блокчейна](#модифицированные-rpc-блокчейна)
5. [Отключённые и ограниченные RPC](#отключённые-и-ограниченные-rpc)
6. [Примеры интеграции](#примеры-интеграции)
7. [Обработка ошибок](#обработка-ошибок)

---

## Конфигурация

### RPC майнинга

`get_mining_info` всегда доступен при сборке с `ENABLE_POCX=ON`; для `submit_nonce` дополнительно требуется сборка с поддержкой кошелька (`ENABLE_WALLET`). Требуется стандартная RPC-аутентификация. `submit_nonce` ограничен только очередью отправок (1000 записей); когда очередь заполнена, вызов завершается ошибкой, и майнеру следует повторить попытку.

**Реализация**: `src/pocx/rpc/mining.cpp`

---

## RPC майнинга PoCX

### get_mining_info

**Категория**: mining

**Требует кошелёк**: Нет

**Цель**: Возвращает текущие параметры майнинга, необходимые внешним майнерам для сканирования файлов плотов и вычисления дедлайнов.

**Параметры**: Нет

**Возвращаемые значения**:
```jsonc
{
  "blocks": 12344,                           // числовое, текущая высота блока
  "currentblockweight": 4000,                // числовое, опционально (последний собранный блок)
  "currentblocktx": 0,                       // числовое, опционально (последний собранный блок)
  "pooledtx": 3,                             // числовое, транзакции в мемпуле
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // название сети
  "signet_challenge": "5121...",             // hex, только signet
  "generation_signature": "abc123...",       // hex, 64 символа
  "base_target": 36650387592,                // числовое
  "height": 12345,                           // числовое, высота следующего блока
  "block_hash": "def456...",                 // hex, текущая вершина цепочки
  "target_quality": 18446744073709551615,    // uint64_max (все решения приняты)
  "minimum_compression_level": 1,            // числовое
  "target_compression_level": 2,             // числовое
  "warnings": []                             // массив строк (предупреждения сети и блокчейна)
}
```

**Описание полей**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Общие поля узла, как в `getmininginfo` Bitcoin Core
- `generation_signature`: Детерминированная энтропия майнинга для этой высоты блока
- `base_target`: Текущая сложность (выше = легче)
- `height`: Высота блока, на которую должны целиться майнеры
- `block_hash`: Хеш текущей вершины цепочки (родителя майнящегося блока). Должен быть возвращён без изменений в `submit_nonce`; несовпадение отклоняется как устаревшее
- `target_quality`: Порог качества (в настоящее время uint64_max, без фильтрации)
- `minimum_compression_level`: Минимальный принимаемый уровень масштабирования
- `target_compression_level`: Рекомендуемый уровень масштабирования

**Коды ошибок**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Узел импортирует или переиндексирует блоки (не возникает при обычной синхронизации с сетью)

**Пример**:
```bash
bitcoin-cli get_mining_info
```

**Реализация**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Категория**: mining

**Требует кошелёк**: Да (для приватных ключей)

**Цель**: Отправить решение майнинга PoCX. Валидирует доказательство, ставит в очередь для искривлённого по времени форджинга и автоматически создаёт блок в запланированное время.

**Параметры**:
1. `block_hash` (строка hex, обязательно) — Хеш текущей вершины цепочки (`block_hash` из `get_mining_info`)
2. `height` (числовое, обязательно) — Высота майнящегося блока (`height` из `get_mining_info`)
3. `generation_signature` (строка hex, обязательно) — Сигнатура генерации (64 символа)
4. `base_target` (числовое, обязательно) — Базовая цель для этого блока
5. `account_id` (строка hex, обязательно) — ID аккаунта (ровно 40 hex символов = 20 байт; адрес не принимается)
6. `seed` (строка hex, обязательно) — Seed плота (64 hex символа = 32 байта)
7. `nonce` (числовое, обязательно) — Нонс майнинга
8. `compression` (числовое, обязательно) — Уровень масштабирования плота; должен лежать в пределах `minimum_compression_level`..`target_compression_level` из `get_mining_info` (сейчас 1-2)
9. `raw_quality` (числовое, обязательно) — Качество, вычисленное майнером (справочное; узел пересчитывает его)
10. `coinbase_outputs` (массив, опционально) — Разделение выплаты пула `[{"address": "...", "amount_sat": n}, ...]`; остаток (нераспределённая награда плюс все комиссии) получает эффективный подписант. Если опущен — один выход эффективному подписанту

**Возвращаемые значения** (успех):
```jsonc
{
  "raw_quality": 120,       // сырое качество из валидации доказательства
  "poc_time": 45            // искривлённое время форджинга в секундах
}
```

Поля `accepted` нет. При отклонении RPC **не** возвращает JSON-объект — он выбрасывает `JSONRPCError` (см. Коды ошибок ниже).

**Шаги валидации**:
1. **Валидация формата** (быстрый отказ):
   - ID аккаунта: ровно 40 hex символов
   - Seed: ровно 64 hex символа
2. **Валидация контекста**:
   - Хеш блока должен совпадать с текущей вершиной
   - Высота должна совпадать с текущей вершиной + 1
   - Сигнатура генерации должна совпадать с текущей
   - Базовая цель должна совпадать с текущей
3. **Проверка кошелька**:
   - Определение эффективного подписанта (проверка активных делегирований)
   - Проверка наличия в кошельке приватного ключа для эффективного подписанта
4. **Валидация доказательства** (дорогая):
   - Валидация доказательства PoCX с границами сжатия
   - Вычисление сырого качества
5. **Отправка в планировщик**:
   - Постановка нонса в очередь для искривлённого по времени форджинга
   - Блок будет создан автоматически в момент forge_time

**Коды ошибок** (выбрасываются как `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Неверный формат (account_id, seed), несовпадение высоты (`"Invalid height: expected X, got Y"`), уровень сжатия вне диапазона [минимум, цель] или некорректная запись `coinbase_outputs`
- `RPC_VERIFY_REJECTED`: Несовпадение хеша блока, несовпадение сигнатуры генерации, несовпадение базовой цели или сбой валидации доказательства
- `RPC_INVALID_ADDRESS_OR_KEY`: Нет приватного ключа для эффективного подписанта или неверный адрес в `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` вне допустимого диапазона в `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Кошелёк с ключом эффективного подписанта заблокирован (разблокируйте через `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Очередь отправки полна
- `RPC_INTERNAL_ERROR`: Не удалось инициализировать планировщик PoCX

**Коды ошибок валидации доказательства** (`error_code` в сообщении `PoCX validation failed: ...` ошибки `RPC_VERIFY_REJECTED`; `-2`, `-107` и `-108` возникают только при валидации блока, но не в `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Пример**:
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

**Примечания**:
- Отправка асинхронна — RPC возвращается немедленно, блок форджится позже
- Искривление времени задерживает хорошие решения, чтобы позволить сканирование плотов по всей сети
- Система делегирования: если плот делегирован, кошелёк должен иметь ключ адреса форджинга
- Границы сжатия динамически корректируются на основе высоты блока

**Реализация**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## RPC делегирования

### get_assignment

**Категория**: mining

**Требует кошелёк**: Нет

**Цель**: Запрос статуса делегирования форджинга для адреса плота. Только чтение, кошелёк не требуется.

**Параметры**:
1. `plot_address` (строка, обязательно) — Адрес плота (формат bech32 P2WPKH)
2. `height` (числовое, опционально) — Высота блока для запроса (по умолчанию: текущая вершина)

**Возвращаемые значения** (без делегирования):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Возвращаемые значения** (активное делегирование):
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

**Возвращаемые значения** (отзыв в процессе):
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

**Возвращаемые значения** (ожидающая операция в мемпуле, добавляется к любому из вышеприведённых):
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

`pending` появляется только когда `height` не указан и в мемпуле есть неподтверждённое делегирование или отзыв для плота. `type` — `"assignment"` или `"revocation"`; `forging_address` присутствует только для делегирования. Все остальные поля по-прежнему отражают подтверждённое состояние.

**Состояния делегирования**:
- `UNASSIGNED`: Делегирование не существует
- `ASSIGNING`: Транзакция делегирования подтверждена, идёт период задержки активации
- `ASSIGNED`: Делегирование активно, права форджинга переданы
- `REVOKING`: Транзакция отзыва подтверждена, всё ещё активно до истечения задержки
- `REVOKED`: Отзыв завершён, права форджинга вернулись владельцу плота

**Коды ошибок**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Неверный адрес или не P2WPKH (bech32)

**Пример**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Реализация**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Категория**: wallet

**Требует кошелёк**: Да (должен быть загружен и разблокирован)

**Цель**: Создание транзакции делегирования форджинга для передачи прав форджинга другому адресу (например, пулу майнинга).

**Параметры**:
1. `plot_address` (строка, обязательно) — Адрес владельца плота (должен владеть приватным ключом, P2WPKH bech32)
2. `forging_address` (строка, обязательно) — Адрес для делегирования прав форджинга (P2WPKH bech32)
3. `fee_rate` (числовое, опционально) — Ставка комиссии в BTCX/kvB (по умолчанию: `0` → стандартная оценка минимальной комиссии кошелька; значение по умолчанию 10× minRelayFee применяется только в диалоге Qt GUI, а не в этом RPC)

**Возвращаемые значения**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Требования**:
- Кошелёк загружен и разблокирован
- Приватный ключ для plot_address в кошельке
- Оба адреса должны быть P2WPKH (формат bech32: pocx1q... mainnet, tpocx1q... testnet)
- Адрес плота должен иметь подтверждённые UTXO (подтверждает владение)
- Плот должен быть в состоянии UNASSIGNED или REVOKED (плот в состоянии ASSIGNING, ASSIGNED или REVOKING отклоняется; сначала отзовите делегирование и дождитесь истечения задержки отзыва)

**Структура транзакции**:
- Вход: UTXO от адреса плота (подтверждает владение)
- Выход: OP_RETURN скрипт (46 байт) = опкод `OP_RETURN` + 1-байтовая длина push + 44-байтовая полезная нагрузка данных (маркер `POCX` 4 + plot_address 20 + forging_address 20)
- Выход: Сдача возвращается в кошелёк

**Активация**:
- Делегирование становится ASSIGNING при подтверждении
- Становится ASSIGNED после `nForgingAssignmentDelay` блоков
- Задержка предотвращает быстрое переназначение при форках цепочки

**Коды ошибок**:
- `RPC_WALLET_NOT_FOUND`: Кошелёк недоступен
- `RPC_WALLET_UNLOCK_NEEDED`: Кошелёк зашифрован и заблокирован
- `RPC_WALLET_ERROR`: Сбой создания транзакции (адрес не P2WPKH, нет монет на адресе плота, недостаточно средств, оценка комиссии, подпись)
- `RPC_TRANSACTION_REJECTED`: Локальный мемпул отклонил транзакцию (например, `plot-not-available-for-assignment`, `assignment-conflict`); кошелёк отказывается от неё (abandon), так что монета плота снова доступна для расходования

При `-walletbroadcast=0` транзакция только записывается в кошелёк, но не отправляется, и проверка мемпулом не выполняется.

**Пример**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Реализация**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Категория**: wallet

**Требует кошелёк**: Да (должен быть загружен и разблокирован)

**Цель**: Отзыв существующего делегирования форджинга, возврат прав форджинга владельцу плота.

**Параметры**:
1. `plot_address` (строка, обязательно) — Адрес плота (должен владеть приватным ключом, P2WPKH bech32)
2. `fee_rate` (числовое, опционально) — Ставка комиссии в BTCX/kvB (по умолчанию: `0` → стандартная оценка минимальной комиссии кошелька; значение по умолчанию 10× minRelayFee применяется только в диалоге Qt GUI, а не в этом RPC)

**Возвращаемые значения**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Требования**:
- Кошелёк загружен и разблокирован
- Приватный ключ для plot_address в кошельке
- Адрес плота должен быть P2WPKH (формат bech32)
- Адрес плота должен иметь подтверждённые UTXO

**Структура транзакции**:
- Вход: UTXO от адреса плота (подтверждает владение)
- Выход: OP_RETURN скрипт (26 байт) = опкод `OP_RETURN` + 1-байтовая длина push + 24-байтовая полезная нагрузка данных (маркер `XCOP` 4 + plot_address 20)
- Выход: Сдача возвращается в кошелёк

**Эффект**:
- Состояние переходит в REVOKING, как только отзыв подтверждён (до этого `get_assignment` показывает его как `pending`)
- Адрес форджинга всё ещё может форджить в период задержки
- Становится REVOKED после `nForgingRevocationDelay` блоков
- Владелец плота может форджить после вступления отзыва в силу
- Можно создать новое делегирование после завершения отзыва

**Коды ошибок**:
- `RPC_WALLET_NOT_FOUND`: Кошелёк недоступен
- `RPC_WALLET_UNLOCK_NEEDED`: Кошелёк зашифрован и заблокирован
- `RPC_WALLET_ERROR`: Сбой создания транзакции (адрес не P2WPKH, нет монет на адресе плота, недостаточно средств, оценка комиссии, подпись)
- `RPC_TRANSACTION_REJECTED`: Локальный мемпул отклонил транзакцию (например, `cannot-revoke-inactive`, `revocation-conflict`); кошелёк отказывается от неё (abandon), так что монета плота снова доступна для расходования

При `-walletbroadcast=0` транзакция только записывается в кошелёк, но не отправляется, и проверка мемпулом не выполняется.

**Пример**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Примечания**:
- Отозвать можно только плот в состоянии ASSIGNED; в любом другом состоянии вызов завершается ошибкой `RPC_TRANSACTION_REJECTED`, а кошелёк отказывается от транзакции
- Нельзя отменить отзыв после отправки

**Реализация**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Модифицированные RPC блокчейна

### getdifficulty

**Модификации PoCX**:
- **Вычисление**: `reference_base_target / current_base_target`
- **Эталон**: Ёмкость сети 1 ТиБ (base_target = 36650387592)
- **Интерпретация**: Оценочная ёмкость хранилища сети в ТиБ
  - Пример: `1.0` = ~1 ТиБ
  - Пример: `1024.0` = ~1 ПиБ
- **Отличие от PoW**: Представляет ёмкость, не хешрейт

**Пример**:
```bash
bitcoin-cli getdifficulty
# Возвращает: 2048.5 (сеть ~2 ПиБ)
```

**Реализация**: `src/rpc/blockchain.cpp`

---

### getblockheader

**Добавленные поля PoCX**:
- `time_since_last_block` (числовое) — Секунды с предыдущего блока (добавлено наряду с mediantime)
- `poc_time` (числовое) — Искривлённое время форджинга в секундах
- `base_target` (числовое) — Базовая цель сложности PoCX
- `generation_signature` (строка hex) — Сигнатура генерации
- `pocx_proof` (объект):
  - `account_id` (строка) — Аккаунт плота в виде адреса bech32
  - `seed` (строка hex) — Seed плота (32 байта)
  - `nonce` (числовое) — Нонс майнинга
  - `compression` (числовое) — Использованный уровень масштабирования
  - `quality` (числовое) — Заявленное значение качества
- `pubkey` (строка hex) — Публичный ключ подписанта блока (33 байта)
- `signer_address` (строка, опционально) — Адрес подписанта блока (присутствует только если pubkey валиден)
- `signature` (строка hex) — Подпись блока (65 байт)

**Удалённые поля PoCX**:
- `nonce`, `bits`, `target` — Удалены (специфичны для PoW; `mediantime` сохранён)

**Пример**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Реализация**: `src/rpc/blockchain.cpp`

---

### getblock

**Модификации PoCX**: Такие же, как у getblockheader, плюс полные данные транзакций

**Пример**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # подробно с деталями tx
```

**Реализация**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**Добавленные поля PoCX**:
- `base_target` (числовое) — Текущая базовая цель
- `generation_signature` (строка hex) — Текущая сигнатура генерации

**Модифицированные поля PoCX**:
- `difficulty` — Использует вычисление PoCX (на основе ёмкости)

**Удалённые поля PoCX**:
- `bits`, `target` — Удалены (специфичны для PoW; `mediantime` сохранён)

**Пример**:
```bash
bitcoin-cli getblockchaininfo
```

**Реализация**: `src/rpc/blockchain.cpp`

---

### getchainstates

**Добавленные поля PoCX** (для каждого chainstate):
- `base_target` (числовое) — Базовая цель сложности PoCX
- `generation_signature` (строка hex) — Сигнатура генерации PoCX

**Удалённые поля PoCX**:
- `bits`, `target` — Удалены (специфичны для PoW)

**Реализация**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**Добавленные поля PoCX**:
- `pocx_type` (строка, опционально) — `assignment` или `revocation`, если транзакция содержит маркер PoCX в OP_RETURN; иначе отсутствует

**Реализация**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**Добавленные поля PoCX**:
- `generation_signature` (строка hex) — Для пул-майнинга
- `base_target` (числовое) — Для пул-майнинга

**Удалённые поля PoCX**:
- `target` — Удалено (заменено на `base_target`)
- `noncerange` — Удалено (специфично для PoW)
- `bits` — Удалено (специфично для PoW)

**Примечания**:
- Всё ещё включает полные данные транзакций для построения блока
- Используется серверами пулов для координированного майнинга

**Пример**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Реализация**: `src/rpc/mining.cpp`

---

### submitblock

**Модификации PoCX**:
- Если отправленный блок не содержит подписи, узел подписывает его на месте ключом эффективного подписанта из кошелька (кошелёк с этим ключом должен быть загружен и разблокирован)
- Уже подписанный блок обрабатывается как есть
- Если блок не удаётся подписать, выбрасывается `RPC_INVALID_ADDRESS_OR_KEY`

**Реализация**: `src/rpc/mining.cpp`

---

## Отключённые и ограниченные RPC

Следующие специфичные для PoW RPC отключены или ограничены в режиме PoCX:

### getnetworkhashps
- **Причина**: Хешрейт неприменим к Proof of Capacity
- **Альтернатива**: Используйте `getdifficulty` для оценки ёмкости сети

### getmininginfo
- **Причина**: Возвращает информацию, специфичную для PoW
- **Альтернатива**: Используйте `get_mining_info` (специфично для PoCX)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Статус**: Доступны как скрытые команды (`generatetoaddress`, `generatetodescriptor`, `generateblock` работают в regtest для тестирования; `generate` — заглушка, всегда возвращающая `RPC_METHOD_NOT_FOUND`, как в Bitcoin Core)
- **Примечание**: В regtest эти команды форджат блоки с детерминированным синтетическим доказательством, подписанным встроенным аккаунтом regtest; ни файлы плотов, ни кошелёк не задействованы. Если задано mocktime (`-mocktime` / `setmocktime`), часы переводятся вперёд на время форджинга; иначе вызов завершается ошибкой "block not yet forgeable", пока не истечёт дедлайн. См. [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Продакшен**: Используйте внешний плоттер + майнер + `submit_nonce`

**Реализация**: `src/rpc/mining.cpp`

---

## Примеры интеграции

### Интеграция внешнего майнера

**Базовый цикл майнинга**:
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

# Цикл майнинга
while True:
    # 1. Получить параметры майнинга
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Сканировать файлы плотов (внешняя реализация)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Отправить лучшее решение (при отклонении rpc_call выбрасывает RuntimeError)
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

    # 4. Ждать следующего блока
    time.sleep(10)  # Интервал опроса
```

---

### Паттерн интеграции пула

**Рабочий процесс сервера пула**:
1. Майнеры создают делегирования форджинга на адрес пула
2. Пул запускает кошелёк с ключами адреса форджинга
3. Пул вызывает `get_mining_info` и распределяет майнерам
4. Майнеры отправляют решения через пул (не напрямую в цепочку)
5. Пул валидирует и вызывает `submit_nonce` с ключами пула
6. Пул распределяет награды согласно политике пула

**Управление делегированием**:
```bash
# Майнер создаёт делегирование (из кошелька майнера)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Ждать активации (30 блоков mainnet)

# Пул проверяет статус делегирования
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Пул теперь может отправлять нонсы для этого плота
# (кошелёк пула должен иметь приватный ключ pocx1qpool...)
```

---

### Запросы обозревателя блоков

**Запрос данных блока PoCX**:
```bash
# Получить последний блок
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Получить детали блока с доказательством PoCX
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Извлечь специфичные для PoCX поля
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

**Обнаружение транзакций делегирования**:
```bash
# Сканировать транзакцию на OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Проверить маркер делегирования (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Обработка ошибок

### Типичные паттерны ошибок

**Несовпадение высоты** (выбрасывается `RPC_INVALID_PARAMETER`, код -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Решение**: Повторно запросить информацию о майнинге, цепочка продвинулась вперёд

**Несовпадение сигнатуры генерации** (выбрасывается `RPC_VERIFY_REJECTED`, код -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Решение**: Повторно запросить информацию о майнинге, пришёл новый блок

**Нет приватного ключа**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Решение**: Импортировать ключ для адреса плота или форджинга

**Активация делегирования в ожидании**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Решение**: Дождаться истечения задержки активации

---

## Ссылки на код

- **RPC майнинга**: `src/pocx/rpc/mining.cpp`
- **RPC делегирования**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **RPC блокчейна**: `src/rpc/blockchain.cpp`
- **Валидация доказательства**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Состояние делегирования**: `src/pocx/assignments/assignment_state.cpp`
- **Создание транзакций**: `src/pocx/assignments/transactions.cpp`

---

## Перекрёстные ссылки

Связанные главы:
- [Глава 3: Консенсус и майнинг](3-consensus-and-mining.md) — Детали процесса майнинга
- [Глава 4: Делегирование форджинга](4-forging-assignments.md) — Архитектура системы делегирования
- [Глава 6: Сетевые параметры](6-network-parameters.md) — Значения задержки делегирования
- [Глава 8: Руководство по кошельку](8-wallet-guide.md) — GUI для управления делегированием

---

[← Назад: Сетевые параметры](6-network-parameters.md) | [📘 Содержание](index.md) | [Далее: Руководство по кошельку →](8-wallet-guide.md)
