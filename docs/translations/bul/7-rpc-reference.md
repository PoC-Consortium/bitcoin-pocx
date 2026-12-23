[← Назад: Мрежови параметри](6-network-parameters.md) | [📘 Съдържание](index.md) | [Напред: Ръководство за портфейл →](8-wallet-guide.md)

---

# Глава 7: Справочник за RPC интерфейса

Пълен справочник за RPC командите на Bitcoin-PoCX, включително RPC за копаене, управление на делегирания и модифицирани RPC за блокчейн.

---

## Съдържание

1. [Конфигурация](#конфигурация)
2. [PoCX RPC за копаене](#pocx-rpc-за-копаене)
3. [RPC за делегиране](#rpc-за-делегиране)
4. [Модифицирани RPC за блокчейн](#модифицирани-rpc-за-блокчейн)
5. [Деактивирани и ограничени RPC](#деактивирани-и-ограничени-rpc)
6. [Примери за интеграция](#примери-за-интеграция)
7. [Обработка на грешки](#обработка-на-грешки)

---

## Конфигурация

### RPC за копаене

`get_mining_info` е винаги достъпен при компилиране с `ENABLE_POCX=ON`; `submit_nonce` допълнително изисква компилация с поддръжка на портфейл (`ENABLE_WALLET`). Изисква се стандартно RPC удостоверяване. `submit_nonce` се ограничава единствено от опашката за подаване (1000 записа); когато опашката е пълна, извикването се проваля и миньорът трябва да опита отново.

**Имплементация**: `src/pocx/rpc/mining.cpp`

---

## PoCX RPC за копаене

### get_mining_info

**Категория**: mining

**Изисква портфейл**: Не

**Цел**: Връща текущи параметри за копаене, необходими на външни миньори за сканиране на plot файлове и изчисляване на крайни срокове.

**Параметри**: Няма

**Върнати стойности**:
```jsonc
{
  "blocks": 12344,                           // числово, текуща височина на блок
  "currentblockweight": 4000,                // числово, незадължително (последно сглобен блок)
  "currentblocktx": 0,                       // числово, незадължително (последно сглобен блок)
  "pooledtx": 3,                             // числово, транзакции в mempool
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // име на мрежата
  "signet_challenge": "5121...",             // hex, само за signet
  "generation_signature": "abc123...",       // hex, 64 символа
  "base_target": 36650387592,                // числово
  "height": 12345,                           // числово, височина на следващия блок
  "block_hash": "def456...",                 // hex, текущ връх на веригата
  "target_quality": 18446744073709551615,    // uint64_max (всички решения се приемат)
  "minimum_compression_level": 1,            // числово
  "target_compression_level": 2,             // числово
  "warnings": []                             // масив от низове (предупреждения за мрежата и блокчейна)
}
```

**Описание на полетата**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Общи полета на възела, както в `getmininginfo` на Bitcoin Core
- `generation_signature`: Детерминистична ентропия за копаене за тази височина на блок
- `base_target`: Текуща трудност (по-високо = по-лесно)
- `height`: Височина на блок, към която миньорите трябва да се насочат
- `block_hash`: Хеш на текущия връх на веригата (родителят на блока, който се копае). Трябва да бъде върнат непроменен в `submit_nonce`; при несъответствие подаването се отхвърля като остаряло
- `target_quality`: Праг за качество (понастоящем uint64_max, без филтриране)
- `minimum_compression_level`: Минимално приемано ниво на мащабиране
- `target_compression_level`: Препоръчително ниво на мащабиране

**Кодове за грешка**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Възелът импортира или реиндексира блокове (не се връща по време на нормална мрежова синхронизация)

**Пример**:
```bash
bitcoin-cli get_mining_info
```

**Имплементация**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Категория**: mining

**Изисква портфейл**: Да (за частни ключове)

**Цел**: Подаване на PoCX решение за копаене. Валидира доказателство, поставя на опашка за time-bended коване и автоматично създава блок в планираното време.

**Параметри**:
1. `block_hash` (string hex, задължителен) — Хеш на текущия връх на веригата (`block_hash` от `get_mining_info`)
2. `height` (числово, задължителен) — Височина на блока, който се копае (`height` от `get_mining_info`)
3. `generation_signature` (string hex, задължителен) — Генерационен подпис (64 символа)
4. `base_target` (числово, задължителен) — Базова цел за този блок
5. `account_id` (string hex, задължителен) — Account ID (точно 40 hex символа = 20 байта; адрес не се приема)
6. `seed` (string hex, задължителен) — Seed на plot (64 hex символа = 32 байта)
7. `nonce` (числово, задължителен) — Nonce за копаене
8. `compression` (числово, задължителен) — Ниво на мащабиране на plot файла; трябва да е в диапазона `minimum_compression_level`..`target_compression_level` от `get_mining_info` (понастоящем 1-2)
9. `raw_quality` (числово, задължителен) — Качество, изчислено от миньора (само информативно; възелът го преизчислява)
10. `coinbase_outputs` (масив, незадължителен) — Разпределение на изплащанията на пула `[{"address": "...", "amount_sat": n}, ...]`; остатъкът (неразпределената награда плюс всички такси) отива при ефективния подписващ. Ако е пропуснат = един изход към ефективния подписващ

**Върнати стойности** (успех):
```jsonc
{
  "raw_quality": 120,       // сурово качество от валидация на доказателство
  "poc_time": 45            // time-bended време за коване в секунди
}
```

Няма поле `accepted`. При отхвърляне RPC **не** връща JSON обект — хвърля `JSONRPCError` (вижте Кодове за грешка по-долу).

**Стъпки на валидация**:
1. **Валидация на формат** (бърз отказ):
   - Account ID: точно 40 hex символа
   - Seed: точно 64 hex символа
2. **Валидация на контекст**:
   - Хешът на блока трябва да съвпада с текущия връх
   - Височината трябва да съвпада с текущ връх + 1
   - Генерационният подпис трябва да съвпада с текущия
   - Базовата цел трябва да съвпада с текущата
3. **Верификация на портфейл**:
   - Определяне на ефективен подписващ (проверка за активни делегирания)
   - Проверка дали портфейлът има частен ключ за ефективния подписващ
4. **Валидация на доказателство** (скъпа):
   - Валидиране на PoCX доказателство с граници на компресия
   - Изчисляване на сурово качество
5. **Подаване към планировчик**:
   - Поставяне на nonce на опашка за time-bended коване
   - Блокът ще бъде създаден автоматично в forge_time

**Кодове за грешка** (хвърлят се като `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Невалиден формат (account_id, seed), несъответствие на височина (`"Invalid height: expected X, got Y"`), ниво на компресия извън [минимум, target] или некоректен запис в `coinbase_outputs`
- `RPC_VERIFY_REJECTED`: Несъответствие на хеш на блок, несъответствие на генерационен подпис, несъответствие на базова цел или провал на валидация на доказателство
- `RPC_INVALID_ADDRESS_OR_KEY`: Няма частен ключ за ефективен подписващ или невалиден адрес в `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` извън допустимия диапазон в `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Портфейлът, който държи ключа на ефективния подписващ, е заключен (отключете с `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Опашката за подаване е пълна
- `RPC_INTERNAL_ERROR`: Неуспешна инициализация на PoCX планировчик

**Кодове за грешка при валидация на доказателство** (`error_code` в съобщението `PoCX validation failed: ...` на грешка `RPC_VERIFY_REJECTED`; `-2`, `-107` и `-108` възникват само при валидация на блок, никога от `submit_nonce`):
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

**Забележки**:
- Подаването е асинхронно — RPC връща незабавно, блокът се изковава по-късно
- Time Bending забавя добрите решения, за да позволи сканиране на plot файлове в цялата мрежа
- Система за делегиране: ако plot е делегиран, портфейлът трябва да има ключ за адреса за коване
- Граници на компресия се коригират динамично на база височина на блок

**Имплементация**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## RPC за делегиране

### get_assignment

**Категория**: mining

**Изисква портфейл**: Не

**Цел**: Заявка за статус на делегиране за адрес на plot. Само за четене, не изисква портфейл.

**Параметри**:
1. `plot_address` (string, задължителен) — Адрес на plot (bech32 P2WPKH формат)
2. `height` (числово, незадължителен) — Височина на блок за заявка (по подразбиране: текущ връх)

**Върнати стойности** (без делегиране):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Върнати стойности** (активно делегиране):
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

**Върнати стойности** (в процес на отмяна):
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

**Върнати стойности** (чакаща операция в mempool, добавя се към всяко от горните):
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

`pending` се появява само когато не е подадена `height` и в mempool има непотвърдено делегиране или отмяна за този plot. `type` е `"assignment"` или `"revocation"`; `forging_address` присъства само при делегиране. Всички останали полета остават потвърденият изглед.

**Състояния на делегиране**:
- `UNASSIGNED`: Не съществува делегиране
- `ASSIGNING`: Tx за делегиране потвърдена, забавяне на активиране в процес
- `ASSIGNED`: Делегиране активно, правата за коване са делегирани
- `REVOKING`: Tx за отмяна потвърдена, все още активно до изтичане на забавяне
- `REVOKED`: Отмяна завършена, правата за коване са върнати на собственика на plot

**Кодове за грешка**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Невалиден адрес или не е P2WPKH (bech32)

**Пример**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Имплементация**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Категория**: wallet

**Изисква портфейл**: Да (трябва да е зареден и отключен)

**Цел**: Създаване на транзакция за делегиране, която делегира правата за коване на друг адрес (напр. пул за копаене).

**Параметри**:
1. `plot_address` (string, задължителен) — Адрес на собственик на plot (трябва да притежава частен ключ, P2WPKH bech32)
2. `forging_address` (string, задължителен) — Адрес, на който се делегират правата за коване (P2WPKH bech32)
3. `fee_rate` (числово, незадължителен) — Такса в BTCX/kvB (по подразбиране: `0` → стандартната оценка за минимална такса на портфейла; стандартът 10× minRelayFee важи само за диалога на Qt GUI, не за този RPC)

**Върнати стойности**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Изисквания**:
- Портфейл зареден и отключен
- Частен ключ за plot_address в портфейла
- И двата адреса трябва да са P2WPKH (bech32 формат: pocx1q... mainnet, tpocx1q... testnet)
- Адресът на plot трябва да има потвърдени UTXO (доказва собственост)
- Plot трябва да бъде UNASSIGNED или REVOKED (plot в състояние ASSIGNING, ASSIGNED или REVOKING се отхвърля; първо отменете делегирането и изчакайте забавянето на отмяната)

**Структура на транзакция**:
- Вход: UTXO от адрес на plot (доказва собственост)
- Изход: OP_RETURN скрипт (46 байта) = опкод `OP_RETURN` + 1 байт дължина на push + 44 байта полезен товар (`POCX` маркер 4 + plot_address 20 + forging_address 20)
- Изход: Ресто, върнато в портфейла

**Активиране**:
- Делегирането става ASSIGNING при потвърждение
- Става ASSIGNED след `nForgingAssignmentDelay` блока
- Забавянето предотвратява бързо пределегиране при разклонения на веригата

**Кодове за грешка**:
- `RPC_WALLET_NOT_FOUND`: Няма наличен портфейл
- `RPC_WALLET_UNLOCK_NEEDED`: Портфейлът е криптиран и заключен
- `RPC_WALLET_ERROR`: Неуспешно създаване на транзакция (адрес, който не е P2WPKH, няма coins на адреса на plot, недостатъчни средства, оценка на таксата, подписване)
- `RPC_TRANSACTION_REJECTED`: Локалният mempool е отхвърлил транзакцията (напр. `plot-not-available-for-assignment`, `assignment-conflict`); портфейлът я изоставя, така че coin-ът на plot отново може да се харчи

С `-walletbroadcast=0` транзакцията само се записва в портфейла, не се подава и не се прави проверка в mempool.

**Пример**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Имплементация**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Категория**: wallet

**Изисква портфейл**: Да (трябва да е зареден и отключен)

**Цел**: Отмяна на съществуващо делегиране, връщане на правата за коване на собственика на plot.

**Параметри**:
1. `plot_address` (string, задължителен) — Адрес на plot (трябва да притежава частен ключ, P2WPKH bech32)
2. `fee_rate` (числово, незадължителен) — Такса в BTCX/kvB (по подразбиране: `0` → стандартната оценка за минимална такса на портфейла; стандартът 10× minRelayFee важи само за диалога на Qt GUI, не за този RPC)

**Върнати стойности**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Изисквания**:
- Портфейл зареден и отключен
- Частен ключ за plot_address в портфейла
- Адресът на plot трябва да е P2WPKH (bech32 формат)
- Адресът на plot трябва да има потвърдени UTXO

**Структура на транзакция**:
- Вход: UTXO от адрес на plot (доказва собственост)
- Изход: OP_RETURN скрипт (26 байта) = опкод `OP_RETURN` + 1 байт дължина на push + 24 байта полезен товар (`XCOP` маркер 4 + plot_address 20)
- Изход: Ресто, върнато в портфейла

**Ефект**:
- Състоянието преминава в REVOKING, след като отмяната бъде потвърдена (дотогава `get_assignment` я показва като `pending`)
- Адресът за коване може все още да кове по време на периода на забавяне
- Става REVOKED след `nForgingRevocationDelay` блока
- Собственикът на plot може да кове след влизане в сила на отмяната
- Може да създаде ново делегиране след завършване на отмяната

**Кодове за грешка**:
- `RPC_WALLET_NOT_FOUND`: Няма наличен портфейл
- `RPC_WALLET_UNLOCK_NEEDED`: Портфейлът е криптиран и заключен
- `RPC_WALLET_ERROR`: Неуспешно създаване на транзакция (адрес, който не е P2WPKH, няма coins на адреса на plot, недостатъчни средства, оценка на таксата, подписване)
- `RPC_TRANSACTION_REJECTED`: Локалният mempool е отхвърлил транзакцията (напр. `cannot-revoke-inactive`, `revocation-conflict`); портфейлът я изоставя, така че coin-ът на plot отново може да се харчи

С `-walletbroadcast=0` транзакцията само се записва в портфейла, не се подава и не се прави проверка в mempool.

**Пример**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Забележки**:
- Само plot в състояние ASSIGNED може да бъде отменен; във всяко друго състояние извикването се проваля с `RPC_TRANSACTION_REJECTED` и транзакцията се изоставя
- Не може да отмени отмяна след подаване

**Имплементация**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Модифицирани RPC за блокчейн

### getdifficulty

**PoCX модификации**:
- **Изчисляване**: `reference_base_target / current_base_target`
- **Референция**: Мрежов капацитет от 1 TiB (base_target = 36650387592)
- **Интерпретация**: Оценен капацитет на мрежово съхранение в TiB
  - Пример: `1.0` = ~1 TiB
  - Пример: `1024.0` = ~1 PiB
- **Разлика от PoW**: Представлява капацитет, не хеш мощност

**Пример**:
```bash
bitcoin-cli getdifficulty
# Връща: 2048.5 (мрежа ~2 PiB)
```

**Имплементация**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX добавени полета**:
- `time_since_last_block` (числово) — Секунди от предишния блок (добавено наред с mediantime)
- `poc_time` (числово) — Time-bended време за коване в секунди
- `base_target` (числово) — PoCX базова цел за трудност
- `generation_signature` (string hex) — Генерационен подпис
- `pocx_proof` (обект):
  - `account_id` (string) — Акаунт на plot като bech32 адрес
  - `seed` (string hex) — Seed на plot (32 байта)
  - `nonce` (числово) — Nonce за копаене
  - `compression` (числово) — Използвано ниво на мащабиране
  - `quality` (числово) — Декларирана стойност на качество
- `pubkey` (string hex) — Публичен ключ на подписващия блок (33 байта)
- `signer_address` (string, незадължителен) — Адрес на подписващия блок (присъства само ако pubkey е валиден)
- `signature` (string hex) — Подпис на блок (65 байта)

**PoCX премахнати полета**:
- `nonce`, `bits`, `target` — Премахнати (специфични за PoW; `mediantime` се запазва)

**Пример**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Имплементация**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX модификации**: Същите като getblockheader, плюс пълни данни за транзакции

**Пример**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose с детайли за tx
```

**Имплементация**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX добавени полета**:
- `base_target` (числово) — Текуща базова цел
- `generation_signature` (string hex) — Текущ генерационен подпис

**PoCX модифицирани полета**:
- `difficulty` — Използва PoCX изчисляване (базирано на капацитет)

**PoCX премахнати полета**:
- `bits`, `target` — Премахнати (специфични за PoW; `mediantime` се запазва)

**Пример**:
```bash
bitcoin-cli getblockchaininfo
```

**Имплементация**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX добавени полета** (за всеки chainstate):
- `base_target` (числово) — PoCX базова цел за трудност
- `generation_signature` (string hex) — PoCX генерационен подпис

**PoCX премахнати полета**:
- `bits`, `target` — Премахнати (специфични за PoW)

**Имплементация**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX добавени полета**:
- `pocx_type` (string, незадължителен) — `assignment` или `revocation`, ако транзакцията носи PoCX OP_RETURN маркер; в противен случай липсва

**Имплементация**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX добавени полета**:
- `generation_signature` (string hex) — За копаене в пул
- `base_target` (числово) — За копаене в пул

**PoCX премахнати полета**:
- `target` — Премахнат (заменен от `base_target`)
- `noncerange` — Премахнат (специфично за PoW)
- `bits` — Премахнат (специфично за PoW)

**Забележки**:
- Все още включва пълни данни за транзакции за конструиране на блок
- Използва се от сървъри на пулове за координирано копаене

**Пример**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Имплементация**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX модификации**:
- Ако подаденият блок няма подпис, възелът го подписва на място с ключа на ефективния подписващ от портфейла (портфейлът, който държи този ключ, трябва да е зареден и отключен)
- Блок, който вече е подписан, се обработва без промяна
- Хвърля се `RPC_INVALID_ADDRESS_OR_KEY`, ако блокът не може да бъде подписан

**Имплементация**: `src/rpc/mining.cpp`

---

## Деактивирани и ограничени RPC

Следните PoW-специфични RPC са деактивирани или ограничени в PoCX режим:

### getnetworkhashps
- **Причина**: Hash rate не е приложим за Proof of Capacity
- **Алтернатива**: Използвайте `getdifficulty` за оценка на мрежов капацитет

### getmininginfo
- **Причина**: Връща PoW-специфична информация
- **Алтернатива**: Използвайте `get_mining_info` (PoCX-специфично)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Статус**: Достъпни като скрити команди (`generatetoaddress`, `generatetodescriptor`, `generateblock` функционират в regtest за тестване; `generate` е заглушка, която винаги връща `RPC_METHOD_NOT_FOUND`, както в Bitcoin Core)
- **Забележка**: На regtest тези команди изковават блокове с детерминистично синтетично доказателство, подписано от вградения regtest акаунт; не участват нито plot файлове, нито портфейл. При зададен mocktime (`-mocktime` / `setmocktime`) часовникът се премества напред до времето за коване; в противен случай извикването се проваля с "block not yet forgeable", докато крайният срок не изтече. Вижте [Rebuilding Regtest](../../rebuilding-regtest.md)
- **В продукция**: Използвайте външен plotter + миньор + `submit_nonce`

**Имплементация**: `src/rpc/mining.cpp`

---

## Примери за интеграция

### Интеграция на външен миньор

**Основен цикъл за копаене**:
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

# Цикъл за копаене
while True:
    # 1. Получаване на параметри за копаене
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Сканиране на plot файлове (външна имплементация)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Подаване на най-доброто решение (rpc_call хвърля RuntimeError при отхвърляне)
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

    # 4. Изчакване на следващ блок
    time.sleep(10)  # Интервал на polling
```

---

### Модел за интеграция на пул

**Работен поток на сървър на пул**:
1. Миньорите създават делегирания към адрес на пула
2. Пулът работи с портфейл с ключовете за адреса за коване
3. Пулът извиква `get_mining_info` и разпределя към миньорите
4. Миньорите подават решения чрез пула (не директно към веригата)
5. Пулът валидира и извиква `submit_nonce` с ключовете на пула
6. Пулът разпределя награди според политиката на пула

**Управление на делегирания**:
```bash
# Миньорът създава делегиране (от портфейла на миньора)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Изчакване на активиране (30 блока mainnet)

# Пулът проверява статус на делегиране
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Пулът вече може да подава nonces за този plot
# (портфейлът на пула трябва да има частен ключ pocx1qpool...)
```

---

### Заявки за Block Explorer

**Заявка за PoCX данни на блок**:
```bash
# Получаване на последен блок
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Получаване на детайли на блок с PoCX доказателство
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Извличане на PoCX-специфични полета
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

**Откриване на транзакции за делегиране**:
```bash
# Сканиране на транзакция за OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Проверка за маркер на делегиране (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Обработка на грешки

### Често срещани модели на грешки

**Несъответствие на височина** (хвърля се `RPC_INVALID_PARAMETER`, код -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Решение**: Извлечете отново mining info, веригата се е придвижила напред

**Несъответствие на генерационен подпис** (хвърля се `RPC_VERIFY_REJECTED`, код -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Решение**: Извлечете отново mining info, пристигнал е нов блок

**Няма частен ключ**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Решение**: Импортирайте ключа за адреса на plot или за адреса за коване

**Чакащо активиране на делегиране**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Решение**: Изчакайте забавянето на активиране да изтече

---

## Препратки към код

- **RPC за копаене**: `src/pocx/rpc/mining.cpp`
- **RPC за делегиране**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **RPC за блокчейн**: `src/rpc/blockchain.cpp`
- **Валидация на доказателство**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Състояние на делегиране**: `src/pocx/assignments/assignment_state.cpp`
- **Създаване на транзакции**: `src/pocx/assignments/transactions.cpp`

---

## Препратки

Свързани глави:
- [Глава 3: Консенсус и копаене](3-consensus-and-mining.md) — Детайли на процеса на копаене
- [Глава 4: Делегиране на коване](4-forging-assignments.md) — Архитектура на системата за делегиране
- [Глава 6: Мрежови параметри](6-network-parameters.md) — Стойности на забавяне на делегиране
- [Глава 8: Ръководство за портфейл](8-wallet-guide.md) — GUI за управление на делегирания

---

[← Назад: Мрежови параметри](6-network-parameters.md) | [📘 Съдържание](index.md) | [Напред: Ръководство за портфейл →](8-wallet-guide.md)
