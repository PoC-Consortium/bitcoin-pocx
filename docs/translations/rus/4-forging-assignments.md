[<- Назад: Консенсус и майнинг](3-consensus-and-mining.md) | [Содержание](index.md) | [Далее: Синхронизация времени ->](5-timing-security.md)

---

# Глава 4: Система делегирования форджинга PoCX

## Краткое изложение

Этот документ описывает **реализованную** систему делегирования форджинга PoCX с использованием архитектуры только на основе OP_RETURN. Система позволяет владельцам графиков делегировать права форджинга отдельным адресам через транзакции в блокчейне, с полной безопасностью при реорганизациях и атомарными операциями с базой данных.

**Статус:** Полностью реализовано и работоспособно

## Основная философия проектирования

**Ключевой принцип:** Делегирования — это разрешения, а не активы

- Нет специальных UTXO для отслеживания или расходования
- Состояние делегирования хранится отдельно от набора UTXO
- Владение подтверждается подписью транзакции, а не расходованием UTXO
- Полное отслеживание истории для полного аудиторского следа
- Атомарные обновления базы данных через пакетные записи LevelDB

## Структура транзакции

### Формат транзакции делегирования

```
Входы:
  Хотя бы один вход должен тратить выход P2WPKH адреса графика,
  подписанный простым SIGHASH_ALL (подтверждает владение + оплачивает комиссии).
  Кошелёк ставит этот вход первым; остальные входы могут покрывать комиссии.

Выходы:
  [0]: OP_RETURN (маркер POCX + адрес графика + адрес форджинга)
       Формат: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Размер: 46 байт всего (1 байт OP_RETURN + 1 байт длина + 44 байта данные)
       Значение: 0 BTC (нерасходуемый, не добавляется в набор UTXO)

  [1]: Сдача пользователю (опционально, стандартный P2WPKH)
```

**Реализация:** `src/pocx/assignments/opcodes.cpp`

### Формат транзакции отзыва

```
Входы:
  Хотя бы один вход должен тратить выход P2WPKH адреса графика,
  подписанный простым SIGHASH_ALL (подтверждает владение + оплачивает комиссии).
  Кошелёк ставит этот вход первым; остальные входы могут покрывать комиссии.

Выходы:
  [0]: OP_RETURN (маркер XCOP + адрес графика)
       Формат: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Размер: 26 байт всего (1 байт OP_RETURN + 1 байт длина + 24 байта данные)
       Значение: 0 BTC (нерасходуемый, не добавляется в набор UTXO)

  [1]: Сдача пользователю (опционально, стандартный P2WPKH)
```

**Реализация:** `src/pocx/assignments/opcodes.cpp`

### Маркеры

- **Маркер делегирования:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Маркер отзыва:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Реализация:** `src/pocx/assignments/opcodes.cpp`

### Ключевые характеристики транзакций

- Стандартные транзакции Bitcoin (без изменений протокола)
- Выходы OP_RETURN доказуемо нерасходуемы (никогда не добавляются в набор UTXO)
- Владение графиком подтверждается подписью SIGHASH_ALL на любом входе, тратящем средства с адреса графика
- Низкая стоимость (~200 байт, обычно <0.0001 BTC комиссии)
- Кошелёк автоматически выбирает наибольший UTXO от адреса графика для подтверждения владения

## Архитектура базы данных

### Структура хранения

Все данные делегирования хранятся в той же базе данных LevelDB, что и набор UTXO (`chainstate/`), но с отдельными префиксами ключей:

```
chainstate/ LevelDB:
├─ Набор UTXO (стандартный Bitcoin Core)
│  └─ Префикс 'C': COutPoint -> Coin
│
└─ Состояние делегирования (дополнения PoCX)
   └─ Префикс 'A': (plot_address, assignment_height, assignment_txid) -> ForgingAssignment
       └─ Полная история: все делегирования по графику за всё время
```

**Реализация:** `src/txdb.cpp`

### Структура ForgingAssignment

```cpp
struct ForgingAssignment {
    // Идентификация
    std::array<uint8_t, 20> plotAddress;      // Владелец графика (20-байтный P2WPKH хеш)
    std::array<uint8_t, 20> forgingAddress;   // Держатель прав форджинга (20-байтный P2WPKH хеш)

    // Жизненный цикл делегирования
    uint256 assignment_txid;                   // Транзакция, создавшая делегирование
    int assignment_height;                     // Высота блока создания
    int assignment_effective_height;           // Когда становится активным (высота + задержка)

    // Жизненный цикл отзыва
    bool revoked;                              // Был ли отозван?
    uint256 revocation_txid;                   // Транзакция отзыва
    int revocation_height;                     // Высота блока отзыва
    int revocation_effective_height;           // Когда отзыв вступает в силу (высота + задержка)

    // Методы запроса состояния
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Реализация:** `src/coins.h`

### Состояния делегирования

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Делегирование не существует
    ASSIGNING = 1,   // Делегирование создано, ожидание задержки активации
    ASSIGNED = 2,    // Делегирование активно, форджинг разрешён
    REVOKING = 3,    // Отозвано, но всё ещё активно в период задержки
    REVOKED = 4      // Полностью отозвано, больше не активно
};
```

**Реализация:** `src/coins.h`

### Ключи базы данных

```cpp
// Ключ истории: хранит полную запись делегирования
// Формат ключа: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Адрес графика (20 байт)
    int assignment_height;                // Высота для оптимизации сортировки
    uint256 assignment_txid;              // ID транзакции
};
```

**Реализация:** `src/txdb.cpp`

### Отслеживание истории

- Каждое делегирование хранится постоянно (никогда не удаляется, кроме реорга)
- Несколько делегирований на график отслеживаются во времени
- Обеспечивает полный аудиторский след и исторические запросы состояния
- Отозванные делегирования остаются в базе данных с `revoked=true`

## Обработка блоков

### Интеграция ConnectBlock

OP_RETURN делегирования и отзыва обрабатываются при подключении блока в `validation.cpp`:

```cpp
// Расположение: После валидации скриптов, перед UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Разбор данных OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Проверка владения (tx должна быть подписана владельцем графика)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Проверка состояния графика (должен быть UNASSIGNED или REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Не более одного делегирования на график в блоке
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Создание нового делегирования
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Сохранение данных отмены
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Разбор данных OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Проверка владения
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Получение текущего делегирования — должно быть в состоянии ASSIGNED для отзыва
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Не более одного отзыва на график в блоке и ни одного для
            // графика, делегированного в том же блоке
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Сохранение старого состояния для отмены
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Пометка как отозванного
            ForgingAssignment revoked = *existing;
            revoked.revoked = true;
            revoked.revocation_txid = tx.GetHash();
            revoked.revocation_height = height;
            revoked.revocation_effective_height = height + consensus.nForgingRevocationDelay;

            view.UpdateForgingAssignment(revoked);
        }
    }
}
#endif

// UpdateCoins продолжается нормально (автоматически пропускает выходы OP_RETURN)
```

**Реализация:** `src/validation.cpp:ConnectBlock()`

### Проверка владения

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Проверка, что хотя бы один вход подписан владельцем графика простым SIGHASH_ALL
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // Check if P2WPKH witness program matches plot address
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // Witness P2WPKH — это <signature> <pubkey>; последний байт подписи —
            // тип хеша. Саму подпись проверяет валидация скриптов.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Маркер авторизует только простой `SIGHASH_ALL`: `NONE` и `SINGLE` не фиксируют выход OP_RETURN, а `ALL|ANYONECANPAY` исключён как намеренно более строгое правило.

**Реализация:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Задержки активации

Делегирования и отзывы имеют настраиваемые задержки активации для предотвращения атак реорганизации:

```cpp
// Параметры консенсуса (настраиваемые для каждой сети)
// Значения mainnet/testnet (2-минутное время блока); regtest использует 4 и 8
consensus.nForgingAssignmentDelay = 30;    // Задержка активации делегирования (~1 час)
consensus.nForgingRevocationDelay = 720;   // Задержка активации отзыва (~1 день)
```

**Переходы состояний:**
- Делегирование: `UNASSIGNED -> ASSIGNING (задержка) -> ASSIGNED`
- Отзыв: `ASSIGNED -> REVOKING (задержка) -> REVOKED`

**Реализация:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Валидация мемпула

Транзакции делегирования и отзыва валидируются при принятии в мемпул для отклонения невалидных транзакций до распространения по сети.

### Проверки на уровне транзакции (CheckTransaction)

Выполняются в `src/consensus/tx_check.cpp` без доступа к состоянию цепочки:

1. **Максимум один POCX OP_RETURN:** Транзакция не может содержать несколько маркеров POCX/XCOP

**Реализация:** `src/consensus/tx_check.cpp`

### Проверки принятия в мемпул (PreChecks)

Выполняются в `src/validation.cpp` с полным доступом к состоянию цепочки и мемпулу:

#### Валидация делегирования

1. **Владение графиком:** Транзакция должна быть подписана владельцем графика (простой SIGHASH_ALL)
2. **Состояние графика:** Графику должен быть в состоянии UNASSIGNED (0) или REVOKED (4)
3. **Конфликты мемпула:** Нет другого делегирования для этого графика в мемпуле (`assignment-conflict`), если только эта транзакция не заменяет его через RBF

#### Валидация отзыва

1. **Владение графиком:** Транзакция должна быть подписана владельцем графика (простой SIGHASH_ALL)
2. **Активное делегирование:** Графику должен быть только в состоянии ASSIGNED (2)
3. **Конфликты мемпула:** Нет другого отзыва для этого графика в мемпуле (`revocation-conflict`), если только эта транзакция не заменяет его через RBF

Транзакции делегирования и отзыва, созданные кошельком, сигнализируют RBF, поэтому застрявшей транзакции можно повысить комиссию. Пакеты проверяются так же: две транзакции в одном пакете не могут относиться к одному и тому же графику (`package-assignment-conflict`).

**Реализация:** `src/validation.cpp:PreChecks()`

### Вытеснение из мемпула

После подключения блока или завершения реорга `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` вытесняет транзакции делегирования и отзыва, которые состояние графика больше не допускает на следующей высоте (например, второе делегирование для графика, только что делегированного в блоке).

**Реализация:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Поток валидации

```
Трансляция транзакции
       |
CheckTransaction() [tx_check.cpp]
  Максимум один POCX OP_RETURN
       |
MemPoolAccept::PreChecks() [validation.cpp]
  Проверка владения графиком
  Проверка состояния делегирования
  Проверка конфликтов мемпула
       |
   Валидно -> Принять в мемпул
   Невалидно -> Отклонить (не распространять)
       |
Майнинг блока
       |
ConnectBlock() [validation.cpp]
  Повторная валидация всех проверок (защита в глубину)
  Применение изменений состояния
  Запись информации для отмены
```

### Защита в глубину

Все проверки валидации мемпула повторно выполняются во время `ConnectBlock()` для защиты от:
- Атак обхода мемпула
- Невалидных блоков от вредоносных майнеров
- Краевых случаев во время сценариев реорганизации

Валидация блока остаётся авторитетной для консенсуса.

## Атомарные обновления базы данных

### Трёхуровневая архитектура

```
+-------------------------------------------+
|   CCoinsViewCache (Кеш в памяти)          |  <- Изменения делегирования отслеживаются в памяти
|   - Coins: cacheCoins                     |
|   - Assignments: pendingAssignments       |
|   - Отслеживание грязных: dirtyPlots      |
|   - Удаления: deletedAssignments          |
|   - Отслеживание памяти: cachedAssignmentsUsage |
+-------------------------------------------+
                    | Flush()
+-------------------------------------------+
|   CCoinsViewDB (Уровень базы данных)      |  <- Единая атомарная запись
|   - BatchWrite(): UTXOs + Assignments     |
+-------------------------------------------+
                    | WriteBatch()
+-------------------------------------------+
|   LevelDB (Дисковое хранилище)            |  <- Гарантии ACID
|   - Атомарная транзакция                  |
+-------------------------------------------+
```

### Процесс сброса

Когда вызывается `view.Flush()` при подключении блока:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Сбор строк делегирования всех грязных графиков
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Один вызов передаёт монеты, записи делегирований и метки удаления в базовое представление
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite при сбое выбрасывает исключение, поэтому достижение этой точки означает, что запись зафиксирована
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Реализация:** `src/coins.cpp:Flush()`

### Пакетная запись в базу данных

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Пометка состояния перехода
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Запись всех изменений монет (большие сбросы разбиваются на несколько пакетов)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Добавление изменений делегирования в финальный пакет
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Пометка согласованного состояния
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. КОММИТ (при сбое выбрасывает исключение)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // множество ключей строк (plot, height, txid)
{
    // Запись строк истории с пропуском строк, которые будут удалены
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Удаление помеченных строк; каждая метка удаления указывает свою физическую строку
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Реализация:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Гарантии атомарности

- Записи и удаления делегирований попадают в финальный пакет монет и фиксируются атомарно вместе с маркером `DB_BEST_BLOCK`
- Монеты и делегирования никогда не записываются отдельными операциями
- Если сброс прерван, механизм восстановления после сбоя Bitcoin Core на основе `DB_HEAD_BLOCKS` воспроизводит затронутые блоки, восстанавливая и монеты, и делегирования из данных блоков (`ApplyAssignmentEffectsForReplay` в `src/pocx/assignments/replay.cpp`)

## Обработка реорганизаций

### Структура данных отмены

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Делегирование было добавлено (удалить при отмене)
        MODIFIED = 1,   // Делегирование было изменено (восстановить при отмене)
        REVOKED = 2     // Делегирование было отозвано (отменить отзыв при отмене)
    };

    UndoType type;
    ForgingAssignment assignment;  // Полное состояние до изменения
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Данные отмены UTXO
    std::vector<ForgingUndo> vforgingundo;  // Данные отмены делегирования
};
```

**Реализация:** `src/undo.h`

### Процесс DisconnectBlock

Когда блок отключается во время реорганизации:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... стандартное отключение UTXO ...

    // Чтение данных отмены с диска
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Отмена изменений делегирования (обработка в обратном порядке)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Делегирование было добавлено - удалить его
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Делегирование было отозвано - восстановить неотозванное состояние
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Делегирование было изменено - восстановить предыдущее состояние
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Реализация:** `src/validation.cpp:DisconnectBlock()`

### Управление кешем при реорганизации

```cpp
class CCoinsViewCache {
private:
    // Кеши делегирования
    mutable PendingAssignmentsMap pendingAssignments;      // график -> ожидающие строки делегирования
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Отслеживание изменённых графиков
    mutable DeletedAssignmentsSet deletedAssignments;      // Метки удаления: строки (plot, height, txid), удаляемые при сбросе
    mutable size_t cachedAssignmentsUsage{0};              // Отслеживание памяти

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Снятие метки удаления для той же физической строки (tx повторно включена в блок на той же высоте)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Удалить строку из pendingAssignments, если она там есть
        // 2. Пометить на удаление каждую сброшенную на диск строку с этим txid по её физическому ключу
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Записать предупреждение в лог, если делегирование не найдено ни в одном из мест
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Заменить существующую ожидающую строку для этого txid на месте (сохраняется одна
        // строка на график и txid); добавить, только если такой нет
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Реализация:** `src/coins.cpp`

## RPC-интерфейс

### Команды узла (кошелёк не требуется)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Возвращает подтверждённый статус делегирования для адреса графика на текущей вершине или на опциональной высоте `height`:
```json
{
  "plot_address": "pocx1qplot...",
  "height": 130,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 100,
  "activation_height": 130,
  "revoked": false
}
```

- Отозванное делегирование дополнительно сообщает `revocation_txid`, `revocation_height` и `revocation_effective_height`
- График без делегирования возвращает `has_assignment: false`, `state: "UNASSIGNED"` и пустой `forging_address`
- Когда `height` опущен и в мемпуле есть неподтверждённое делегирование или отзыв для графика, добавляется объект `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` только для делегирований). Все остальные поля по-прежнему отражают подтверждённое состояние.

**Реализация:** `src/pocx/rpc/assignments.cpp`

### Команды кошелька (требуется кошелёк)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Создаёт транзакцию делегирования:
- Автоматически выбирает наибольший UTXO от адреса графика для подтверждения владения
- Строит транзакцию с OP_RETURN + выход сдачи (сдача опускается, если она была бы пылью)
- Подписывает ключом владельца графика
- Транслирует в сеть

Возвращает `txid`, `hex`, `plot_address` и `forging_address`. Опциональный `fee_rate` указывается в BTCX/kvB.

**Реализация:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Создаёт транзакцию отзыва:
- Автоматически выбирает наибольший UTXO от адреса графика для подтверждения владения
- Строит транзакцию с OP_RETURN + выход сдачи (сдача опускается, если она была бы пылью)
- Подписывает ключом владельца графика
- Транслирует в сеть

Возвращает `txid`, `hex` и `plot_address`.

**Реализация:** `src/pocx/rpc/assignments_wallet.cpp`

#### Отклонённые транзакции

Если локальный мемпул не принимает транзакцию (например, `plot-not-available-for-assignment`, `cannot-revoke-inactive` или конфликт в мемпуле), обе команды завершаются ошибкой `RPC_TRANSACTION_REJECTED`, а кошелёк отказывается от транзакции (abandon), так что её входы снова доступны для расходования и она не отправляется повторно позже. При `-walletbroadcast=0` транзакция только записывается в кошелёк, и проверка не выполняется.

### Создание транзакции кошельком

Процесс создания транзакции кошельком:

```cpp
1. Разбор и валидация адресов (должны быть P2WPKH bech32)
2. Построение выхода OP_RETURN
3. Определение ставки комиссии; используются только подтверждённые монеты
4. Начало с наибольшего UTXO от адреса графика (подтверждает владение)
5. Добавление других входов графика, затем прочих входов кошелька, пока комиссия не будет покрыта
6. Добавление выхода сдачи либо транзакция без сдачи, если сдача была бы пылью
7. Однократная подпись с SIGHASH_ALL
8. RPC фиксирует и транслирует транзакцию
```

**Ключевой момент:** Кошелёк должен тратить с адреса графика для подтверждения владения, поэтому он автоматически принуждает выбор монет с этого адреса.

**Реализация:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Структура файлов

### Основные файлы реализации

```
src/
├── coins.h                        # Структура ForgingAssignment, методы CCoinsViewCache
├── coins.cpp                      # Управление кешем, пакетные записи [603 строки]
│
├── txdb.h                         # Методы делегирования CCoinsViewDB
├── txdb.cpp                       # Чтение/запись базы данных
│
├── undo.h                         # Структура ForgingUndo для реоргов
│
├── validation.cpp                 # Интеграция ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Формат OP_RETURN, разбор, проверка
    │   ├── opcodes.cpp            # Определения маркеров, операции OP_RETURN, проверка владения
    │   ├── assignment_state.h     # Хелперы GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Функции запроса состояния делегирования
    │   ├── replay.h               # Реорг/повтор эффектов делегирования
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (путь реорга)
    │   ├── transactions.h         # API создания транзакций кошелька
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # RPC-команды узла (без кошелька)
    │   ├── assignments.cpp        # RPC get_assignment, list_assignments
    │   ├── assignments_wallet.h   # RPC-команды кошелька
    │   └── assignments_wallet.cpp # RPC create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, базовая цель генезиса, расписание компрессии
```

> **Примечание:** Константы задержки делегирования `nForgingAssignmentDelay` / `nForgingRevocationDelay` находятся в `Consensus::Params` Bitcoin Core (`src/consensus/params.h`) и задаются для каждой сети в `src/kernel/chainparams.cpp` — а не в `pocx/consensus/params.h`.

## Характеристики производительности

### Операции с базой данных

- **Получение текущего делегирования:** O(n) - сканирование всех делегирований для адреса графика для поиска последнего
- **Получение истории делегирований:** O(n) - итерация всех делегирований для графика
- **Создание делегирования:** O(1) - одиночная вставка
- **Отзыв делегирования:** O(1) - одиночное обновление
- **Реорг (на делегирование):** O(1) - прямое применение данных отмены

Где n = количество делегирований для графика (обычно мало, < 10)

### Использование памяти

- **На делегирование:** ~160 байт (структура ForgingAssignment)
- **Накладные расходы кеша:** Накладные расходы хеш-таблицы для отслеживания грязных
- **Типичный блок:** <10 делегирований = <2 КБ памяти

### Использование диска

- **На делегирование:** ~200 байт на диске (с накладными расходами LevelDB)
- **10000 делегирований:** ~2 МБ дискового пространства
- **Незначительно по сравнению с набором UTXO:** <0.001% от типичного chainstate

## Текущие ограничения и будущая работа

### Очистка истории делегирований

**Текущее:** Все делегирования хранятся бессрочно

**Влияние:** ~200 байт на делегирование навсегда

**Будущее:** Опциональная очистка полностью отозванных делегирований старше N блоков

**Примечание:** Вряд ли понадобится - даже 1 миллион делегирований = 200 МБ

## Статус тестирования

### Реализованные тесты

- Разбор и валидация OP_RETURN
- Проверка владения
- Создание делегирования в ConnectBlock
- Отзыв в ConnectBlock
- Обработка реоргов в DisconnectBlock
- Операции чтения/записи базы данных
- Переходы состояний (UNASSIGNED -> ASSIGNING -> ASSIGNED -> REVOKING -> REVOKED)
- RPC-команды (get_assignment, create_assignment, revoke_assignment)
- Создание транзакций кошельком

### Области покрытия тестами

- Модульные тесты: `src/pocx/test/pocx_*_tests.cpp`
- Интеграционные тесты: `test/pocx/functional/feature_pocx_*.py`

## Правила консенсуса

### Правила создания делегирования

1. **Владение:** Транзакция должна быть подписана владельцем графика (вход P2WPKH с адреса графика, простой SIGHASH_ALL)
2. **Состояние:** Графику должен быть в состоянии UNASSIGNED или REVOKED
3. **Формат:** Валидный OP_RETURN с маркером POCX + 2x 20-байтных адреса
4. **Уникальность:** Одно активное делегирование на график за раз и не более одного делегирования на график в блоке

### Правила отзыва

1. **Владение:** Транзакция должна быть подписана владельцем графика (вход P2WPKH с адреса графика, простой SIGHASH_ALL)
2. **Состояние:** График должен быть в состоянии ASSIGNED (не ASSIGNING, REVOKING или REVOKED)
3. **Формат:** Валидный OP_RETURN с маркером XCOP + 20-байтный адрес
4. **Уникальность:** Не более одного отзыва на график в блоке и ни одного для графика, делегированного в том же блоке

### Правила активации

- **Активация делегирования:** `assignment_height + nForgingAssignmentDelay`
- **Активация отзыва:** `revocation_height + nForgingRevocationDelay`
- **Задержки:** Настраиваемые для каждой сети (mainnet/testnet: 30 блоков ≈ 1 час для делегирований, 720 блоков ≈ 1 день для отзывов; regtest: 4 и 8)

### Валидация блока

- Невалидное делегирование/отзыв -> блок отклонён (сбой консенсуса)
- Выходы OP_RETURN автоматически исключаются из набора UTXO (стандартное поведение Bitcoin)
- Обработка делегирований происходит до обновлений UTXO в ConnectBlock

## Заключение

Система делегирования форджинга PoCX в реализованном виде обеспечивает:

- **Простота:** Стандартные транзакции Bitcoin, без специальных UTXO
- **Экономичность:** Без требования пыли, только комиссии за транзакции
- **Безопасность при реоргах:** Всеобъемлющие данные отмены восстанавливают корректное состояние
- **Атомарные обновления:** Согласованность базы данных через пакеты LevelDB
- **Полная история:** Полный аудиторский след всех делегирований за всё время
- **Чистая архитектура:** Минимальные модификации Bitcoin Core, изолированный код PoCX
- **Готовность к продакшену:** Полностью реализовано, протестировано и работоспособно

### Качество реализации

- **Организация кода:** Отличная - чёткое разделение между Bitcoin Core и PoCX
- **Обработка ошибок:** Всеобъемлющая валидация консенсуса
- **Документация:** Код хорошо задокументирован комментариями и структурой
- **Тестирование:** Основная функциональность протестирована, интеграция проверена

### Подтверждённые ключевые проектные решения

1. Подход только на основе OP_RETURN (vs на основе UTXO)
2. Отдельное хранение в базе данных (vs extraData в Coin)
3. Полное отслеживание истории (vs только текущее)
4. Владение по подписи (vs расходование UTXO)
5. Задержки активации (предотвращает атаки реорганизации)

Система успешно достигает всех архитектурных целей с чистой, поддерживаемой реализацией.

---

[<- Назад: Консенсус и майнинг](3-consensus-and-mining.md) | [Содержание](index.md) | [Далее: Синхронизация времени ->](5-timing-security.md)
