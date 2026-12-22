[← Назад: Консенсус і майнінг](3-consensus-and-mining.md) | [📘 Зміст](index.md) | [Далі: Синхронізація часу →](5-timing-security.md)

---

# Розділ 4: Система призначення кування PoCX

## Виконавче резюме

Цей документ описує **реалізовану** систему призначення кування PoCX з використанням архітектури тільки на OP_RETURN. Система дозволяє власникам плотів делегувати права кування окремим адресам через транзакції в ланцюзі, з повною безпекою реорганізацій та атомарними операціями бази даних.

**Статус:** ✅ Повністю реалізовано та функціонує

## Основна філософія проектування

**Ключовий принцип:** Призначення — це дозволи, а не активи

- Без спеціальних UTXO для відстеження або витрачання
- Стан призначень зберігається окремо від набору UTXO
- Володіння доводиться підписом транзакції, а не витрачанням UTXO
- Повне відстеження історії для повного аудиторського сліду
- Атомарні оновлення бази даних через пакетний запис LevelDB

## Структура транзакцій

### Формат транзакції призначення

```
Входи:
  Принаймні один вхід повинен витрачати вихід P2WPKH адреси плоту,
  підписаний простим SIGHASH_ALL (доводить володіння + сплачує комісії).
  Гаманець ставить цей вхід першим; подальші входи можуть покривати комісії.

Виходи:
  [0]: OP_RETURN (маркер POCX + адреса плоту + адреса кування)
       Формат: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Розмір: 46 байтів загалом (1 байт OP_RETURN + 1 байт довжини + 44 байти даних)
       Значення: 0 BTC (невитрачуваний, не додається до набору UTXO)

  [1]: Решта повертається користувачу (опціонально, стандартний P2WPKH)
```

**Реалізація:** `src/pocx/assignments/opcodes.cpp`

### Формат транзакції скасування

```
Входи:
  Принаймні один вхід повинен витрачати вихід P2WPKH адреси плоту,
  підписаний простим SIGHASH_ALL (доводить володіння + сплачує комісії).
  Гаманець ставить цей вхід першим; подальші входи можуть покривати комісії.

Виходи:
  [0]: OP_RETURN (маркер XCOP + адреса плоту)
       Формат: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Розмір: 26 байтів загалом (1 байт OP_RETURN + 1 байт довжини + 24 байти даних)
       Значення: 0 BTC (невитрачуваний, не додається до набору UTXO)

  [1]: Решта повертається користувачу (опціонально, стандартний P2WPKH)
```

**Реалізація:** `src/pocx/assignments/opcodes.cpp`

### Маркери

- **Маркер призначення:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Маркер скасування:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Реалізація:** `src/pocx/assignments/opcodes.cpp`

### Ключові характеристики транзакцій

- Стандартні транзакції Bitcoin (без змін протоколу)
- Виходи OP_RETURN доказово невитрачувані (ніколи не додаються до набору UTXO)
- Володіння плотом доводиться підписом SIGHASH_ALL на будь-якому вході, що витрачає з адреси плоту
- Низька вартість (~200 байтів, зазвичай <0.0001 BTC комісії)
- Гаманець автоматично вибирає найбільший UTXO з адреси плоту для доведення володіння

## Архітектура бази даних

### Структура зберігання

Усі дані призначень зберігаються в тій самій базі даних LevelDB, що й набір UTXO (`chainstate/`), але з окремими префіксами ключів:

```
chainstate/ LevelDB:
├─ Набір UTXO (стандарт Bitcoin Core)
│  └─ Префікс 'C': COutPoint → Coin
│
└─ Стан призначень (доповнення PoCX)
   └─ Префікс 'A': (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Повна історія: всі призначення для плоту з часом
```

**Реалізація:** `src/txdb.cpp`

### Структура ForgingAssignment

```cpp
struct ForgingAssignment {
    // Ідентичність
    std::array<uint8_t, 20> plotAddress;      // Власник плоту (20-байтовий хеш P2WPKH)
    std::array<uint8_t, 20> forgingAddress;   // Власник прав кування (20-байтовий хеш P2WPKH)

    // Життєвий цикл призначення
    uint256 assignment_txid;                   // Транзакція, що створила призначення
    int assignment_height;                     // Висота блоку створення
    int assignment_effective_height;           // Коли стає активним (висота + затримка)

    // Життєвий цикл скасування
    bool revoked;                              // Чи було це скасовано?
    uint256 revocation_txid;                   // Транзакція, що скасувала
    int revocation_height;                     // Висота блоку скасування
    int revocation_effective_height;           // Коли скасування ефективне (висота + затримка)

    // Методи запиту стану
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Реалізація:** `src/coins.h`

### Стани призначень

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Призначення не існує
    ASSIGNING = 1,   // Призначення створено, очікування затримки активації
    ASSIGNED = 2,    // Призначення активне, кування дозволено
    REVOKING = 3,    // Скасовано, але ще активне під час періоду затримки
    REVOKED = 4      // Повністю скасовано, більше не активне
};
```

**Реалізація:** `src/coins.h`

### Ключі бази даних

```cpp
// Ключ історії: зберігає повний запис призначення
// Формат ключа: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Адреса плоту (20 байтів)
    int assignment_height;                // Висота для оптимізації сортування
    uint256 assignment_txid;              // ID транзакції
};
```

**Реалізація:** `src/txdb.cpp`

### Відстеження історії

- Кожне призначення зберігається постійно (не видаляється якщо немає реорганізації)
- Кілька призначень для плоту відстежуються з часом
- Дозволяє повний аудиторський слід та запити історичного стану
- Скасовані призначення залишаються в базі даних з `revoked=true`

## Обробка блоків

### Інтеграція ConnectBlock

OP_RETURN призначень та скасувань обробляються під час підключення блоку в `validation.cpp`:

```cpp
// Розташування: Після валідації скриптів, перед UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Парсинг даних OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Перевірка володіння (tx повинна бути підписана власником плоту)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Перевірка стану плоту (повинен бути UNASSIGNED або REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Щонайбільше одне призначення на плот у блоці
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Створення нового призначення
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Збереження даних скасування
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Парсинг даних OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Перевірка володіння
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Отримання поточного призначення - має бути у стані ASSIGNED для скасування
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Щонайбільше одне скасування на плот у блоці, і жодного для
            // плоту, призначеного в тому самому блоці
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Збереження старого стану для скасування
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Позначення як скасованого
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

// UpdateCoins продовжується нормально (автоматично пропускає виходи OP_RETURN)
```

**Реалізація:** `src/validation.cpp:ConnectBlock()`

### Перевірка володіння

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Перевірка, що принаймні один вхід підписаний власником плоту простим SIGHASH_ALL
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
            // Witness P2WPKH — це <signature> <pubkey>; останній байт підпису —
            // тип хешу. Сам підпис перевіряє валідація скриптів.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Маркер авторизує лише простий `SIGHASH_ALL`: `NONE` і `SINGLE` не фіксують вихід OP_RETURN, а `ALL|ANYONECANPAY` виключено як навмисно суворіше правило.

**Реалізація:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Затримки активації

Призначення та скасування мають настроювані затримки активації для запобігання атак реорганізації:

```cpp
// Параметри консенсусу (настроювані для кожної мережі)
// Значення mainnet/testnet (2-хвилинний час блоку); regtest використовує 4 та 8
consensus.nForgingAssignmentDelay = 30;    // Затримка активації призначення (~1 година)
consensus.nForgingRevocationDelay = 720;   // Затримка активації скасування (~1 день)
```

**Переходи стану:**
- Призначення: `UNASSIGNED → ASSIGNING (затримка) → ASSIGNED`
- Скасування: `ASSIGNED → REVOKING (затримка) → REVOKED`

**Реалізація:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Валідація mempool

Транзакції призначень та скасувань валідуються при прийнятті в mempool для відхилення невалідних транзакцій до розповсюдження в мережі.

### Перевірки рівня транзакції (CheckTransaction)

Виконуються в `src/consensus/tx_check.cpp` без доступу до стану ланцюга:

1. **Максимум один POCX OP_RETURN:** Транзакція не може містити кілька маркерів POCX/XCOP

**Реалізація:** `src/consensus/tx_check.cpp`

### Перевірки прийняття в mempool (PreChecks)

Виконуються в `src/validation.cpp` з повним доступом до стану ланцюга та mempool:

#### Валідація призначення

1. **Володіння плотом:** Транзакція повинна бути підписана власником плоту (простий SIGHASH_ALL)
2. **Стан плоту:** Плот повинен бути UNASSIGNED (0) або REVOKED (4)
3. **Конфлікти mempool:** Немає іншого призначення для цього плоту в mempool (`assignment-conflict`), якщо тільки ця транзакція не замінює його через RBF

#### Валідація скасування

1. **Володіння плотом:** Транзакція повинна бути підписана власником плоту (простий SIGHASH_ALL)
2. **Активне призначення:** Плот повинен бути лише в стані ASSIGNED (2)
3. **Конфлікти mempool:** Немає іншого скасування для цього плоту в mempool (`revocation-conflict`), якщо тільки ця транзакція не замінює його через RBF

Транзакції призначень і скасувань, створені гаманцем, сигналізують RBF, тож для завислої транзакції можна підвищити комісію. Пакети перевіряються так само: дві транзакції в одному пакеті не можуть стосуватися одного плоту (`package-assignment-conflict`).

**Реалізація:** `src/validation.cpp:PreChecks()`

### Витіснення з mempool

Після підключення блоку або завершення реорганізації `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` витісняє транзакції призначень і скасувань, які стан плоту більше не дозволяє на наступній висоті (наприклад, друге призначення для плоту, щойно призначеного в блоці).

**Реалізація:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Потік валідації

```
Трансляція транзакції
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Максимум один POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Перевірка володіння плотом
  ✓ Перевірка стану призначення
  ✓ Перевірка конфліктів mempool
       ↓
   Валідно → Прийняття в mempool
   Невалідно → Відхилення (не розповсюджувати)
       ↓
Майнінг блоку
       ↓
ConnectBlock() [validation.cpp]
  ✓ Повторна валідація всіх перевірок (глибина захисту)
  ✓ Застосування змін стану
  ✓ Запис інформації скасування
```

### Глибина захисту

Усі перевірки валідації mempool повторно виконуються під час `ConnectBlock()` для захисту від:
- Атак обходу mempool
- Невалідних блоків від зловмисних майнерів
- Крайніх випадків під час сценаріїв реорганізації

Валідація блоку залишається авторитетною для консенсусу.

## Атомарні оновлення бази даних

### Трирівнева архітектура

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Кеш пам'яті)         │  ← Зміни призначень відстежуються в пам'яті
│   - Coins: cacheCoins                   │
│   - Assignments: pendingAssignments     │
│   - Відстеження dirty: dirtyPlots      │
│   - Видалення: deletedAssignments       │
│   - Відстеження пам'яті: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Рівень бази даних)      │  ← Один атомарний запис
│   - BatchWrite(): UTXO + Assignments    │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Дискове сховище)             │  ← ACID гарантії
│   - Атомарна транзакція                 │
└─────────────────────────────────────────┘
```

### Процес Flush

Коли `view.Flush()` викликається під час підключення блоку:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Збір рядків призначень усіх dirty плотів
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Один виклик передає базовому view coins, записи призначень і позначки видалення (tombstones)
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite кидає виняток при збої, тож якщо дійшли сюди — запис зафіксовано
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Реалізація:** `src/coins.cpp:Flush()`

### Пакетний запис бази даних

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Позначення стану переходу
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Запис усіх змін coins (великі скидання розбиваються на кілька пакетів)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Додавання змін призначень до фінального пакета
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Позначення консистентного стану
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. КОМІТ (кидає виняток при збої)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // набір ключів рядків (plot, height, txid)
{
    // Запис рядків історії з пропуском рядків, які зараз буде стерто
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Стирання рядків із позначкою видалення; кожна позначка вказує свій фізичний рядок
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Реалізація:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Гарантії атомарності

- Записи та стирання призначень потрапляють у фінальний пакет coins і фіксуються атомарно разом із маркером `DB_BEST_BLOCK`
- Coins та призначення ніколи не записуються окремими операціями
- Якщо скидання перервано, відновлення після збоїв Bitcoin Core за `DB_HEAD_BLOCKS` відтворює зачеплені блоки, відбудовуючи і coins, і призначення з даних блоків (`ApplyAssignmentEffectsForReplay` у `src/pocx/assignments/replay.cpp`)

## Обробка реорганізацій

### Структура даних скасування

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Призначення було додано (видалити при скасуванні)
        MODIFIED = 1,   // Призначення було змінено (відновити при скасуванні)
        REVOKED = 2     // Призначення було скасовано (скасувати скасування при undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Повний стан до зміни
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Дані скасування UTXO
    std::vector<ForgingUndo> vforgingundo;  // Дані скасування призначень
};
```

**Реалізація:** `src/undo.h`

### Процес DisconnectBlock

Коли блок від'єднується під час реорганізації:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... стандартне від'єднання UTXO ...

    // Читання даних скасування з диска
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Скасування змін призначень (обробка у зворотному порядку)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Призначення було додано - видалити його
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Призначення було скасовано - відновити нескасований стан
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Призначення було змінено - відновити попередній стан
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Реалізація:** `src/validation.cpp:DisconnectBlock()`

### Управління кешем під час реорганізації

```cpp
class CCoinsViewCache {
private:
    // Кеші призначень
    mutable PendingAssignmentsMap pendingAssignments;      // плот → очікувані рядки призначень
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Відстеження змінених плотів
    mutable DeletedAssignmentsSet deletedAssignments;      // Позначки видалення: рядки (plot, height, txid), які буде стерто при скиданні
    mutable size_t cachedAssignmentsUsage{0};              // Відстеження пам'яті

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Зняття позначки видалення з того самого фізичного рядка (tx повторно включено на тій самій висоті)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Вилучення рядка з pendingAssignments, якщо він там є
        // 2. Позначення на видалення кожного скинутого рядка з цим txid за його фізичним ключем
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Попередження в журналі, якщо призначення не знайдено в жодному з місць
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Заміна наявного очікуваного рядка для цього txid на місці (зберігає один
        // рядок на плот і txid); додавання лише якщо такого немає
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Реалізація:** `src/coins.cpp`

## Інтерфейс RPC

### Команди вузла (без гаманця)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Повертає підтверджений статус призначення для адреси плоту — на поточній верхівці або на опціональній висоті `height`:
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

- Скасоване призначення додатково повідомляє `revocation_txid`, `revocation_height` та `revocation_effective_height`
- Плот без призначення повертає `has_assignment: false`, `state: "UNASSIGNED"` і порожній `forging_address`
- Коли `height` не вказано і mempool містить непідтверджене призначення або скасування для плоту, додається об'єкт `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` лише для призначень). Усі інші поля залишаються підтвердженим поданням.

**Реалізація:** `src/pocx/rpc/assignments.cpp`

### Команди гаманця (потрібен гаманець)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Створює транзакцію призначення:
- Автоматично вибирає найбільший UTXO з адреси плоту для доведення володіння
- Будує транзакцію з OP_RETURN + вихід решти (решта опускається, якщо вона була б dust)
- Підписує ключем власника плоту
- Транслює в мережу

Повертає `txid`, `hex`, `plot_address` та `forging_address`. Опціональний `fee_rate` задається в BTCX/kvB.

**Реалізація:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Створює транзакцію скасування:
- Автоматично вибирає найбільший UTXO з адреси плоту для доведення володіння
- Будує транзакцію з OP_RETURN + вихід решти (решта опускається, якщо вона була б dust)
- Підписує ключем власника плоту
- Транслює в мережу

Повертає `txid`, `hex` та `plot_address`.

**Реалізація:** `src/pocx/rpc/assignments_wallet.cpp`

#### Відхилені транзакції

Якщо локальний mempool не приймає транзакцію (наприклад, `plot-not-available-for-assignment`, `cannot-revoke-inactive` або конфлікт у mempool), обидві команди завершуються помилкою `RPC_TRANSACTION_REJECTED`, а гаманець відмовляється від транзакції (abandon), тож її входи знову можна витрачати і вона не подається повторно пізніше. З `-walletbroadcast=0` транзакція лише записується в гаманці, і перевірка не виконується.

### Створення транзакцій гаманцем

Процес створення транзакції гаманцем:

```cpp
1. Парсинг та валідація адрес (повинні бути P2WPKH bech32)
2. Побудова виходу OP_RETURN
3. Визначення ставки комісії; використовуються лише підтверджені coins
4. Початок із найбільшого UTXO з адреси плоту (доводить володіння)
5. Додавання подальших входів плоту, потім інших входів гаманця, доки комісію не буде покрито
6. Додавання виходу решти або робота без решти, якщо решта була б dust
7. Один підпис із SIGHASH_ALL
8. RPC фіксує та транслює транзакцію
```

**Ключове розуміння:** Гаманець повинен витратити з адреси плоту для доведення володіння, тому він автоматично примушує вибір coins з цієї адреси.

**Реалізація:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Структура файлів

### Основні файли реалізації

```
src/
├── coins.h                        # Структура ForgingAssignment, методи CCoinsViewCache [710 рядків]
├── coins.cpp                      # Управління кешем, пакетні записи [603 рядки]
│
├── txdb.h                         # Методи CCoinsViewDB для призначень [90 рядків]
├── txdb.cpp                       # Читання/запис бази даних [349 рядків]
│
├── undo.h                         # Структура ForgingUndo для реорганізацій
│
├── validation.cpp                 # Інтеграція ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Формат OP_RETURN, парсинг, верифікація
    │   ├── opcodes.cpp            # [259 рядків] Визначення маркерів, операції OP_RETURN, перевірка володіння
    │   ├── assignment_state.h     # Хелпери GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Функції запиту стану призначення
    │   ├── replay.h               # Реорганізація/повтор ефектів призначень
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (шлях реоргу)
    │   ├── transactions.h         # API створення транзакцій гаманця
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Команди RPC вузла (без гаманця)
    │   ├── assignments.cpp        # RPC get_assignment, list_assignments
    │   ├── assignments_wallet.h   # Команди RPC гаманця
    │   └── assignments_wallet.cpp # RPC create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, базова ціль генезису, графік компресії
```

> **Примітка:** Константи затримки призначення `nForgingAssignmentDelay` / `nForgingRevocationDelay` знаходяться в `Consensus::Params` Bitcoin Core (`src/consensus/params.h`) і задаються для кожної мережі в `src/kernel/chainparams.cpp` — а не в `pocx/consensus/params.h`.

## Характеристики продуктивності

### Операції бази даних

- **Отримання поточного призначення:** O(n) - сканування всіх призначень для адреси плоту для пошуку найновішого
- **Отримання історії призначень:** O(n) - ітерація всіх призначень для плоту
- **Створення призначення:** O(1) - одна вставка
- **Скасування призначення:** O(1) - одне оновлення
- **Реорганізація (на призначення):** O(1) - пряме застосування даних скасування

Де n = кількість призначень для плоту (зазвичай мала, < 10)

### Використання пам'яті

- **На призначення:** ~160 байтів (структура ForgingAssignment)
- **Накладні витрати кешу:** Накладні витрати хеш-карти для dirty відстеження
- **Типовий блок:** <10 призначень = <2 KB пам'яті

### Використання диска

- **На призначення:** ~200 байтів на диску (з накладними витратами LevelDB)
- **10000 призначень:** ~2 MB дискового простору
- **Незначно порівняно з набором UTXO:** <0.001% типового chainstate

## Поточні обмеження та майбутня робота

### Обрізання історії призначень

**Поточний стан:** Усі призначення зберігаються необмежено

**Вплив:** ~200 байтів на призначення назавжди

**Майбутнє:** Опціональне обрізання повністю скасованих призначень старших за N блоків

**Примітка:** Малоймовірно, що знадобиться - навіть 1 мільйон призначень = 200 MB

## Статус тестування

### Реалізовані тести

✅ Парсинг та валідація OP_RETURN
✅ Верифікація володіння
✅ Створення призначення ConnectBlock
✅ Скасування ConnectBlock
✅ Обробка реорганізації DisconnectBlock
✅ Операції читання/запису бази даних
✅ Переходи стану (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ Команди RPC (get_assignment, create_assignment, revoke_assignment)
✅ Створення транзакцій гаманцем

### Області покриття тестами

- Модульні тести: `src/pocx/test/pocx_*_tests.cpp`
- Інтеграційні тести: `test/pocx/functional/feature_pocx_*.py`

## Правила консенсусу

### Правила створення призначення

1. **Володіння:** Транзакція повинна бути підписана власником плоту (вхід P2WPKH з адреси плоту, простий SIGHASH_ALL)
2. **Стан:** Плот повинен бути в стані UNASSIGNED або REVOKED
3. **Формат:** Валідний OP_RETURN з маркером POCX + 2x 20-байтові адреси
4. **Унікальність:** Одне активне призначення на плот за раз і щонайбільше одне призначення на плот у блоці

### Правила скасування

1. **Володіння:** Транзакція повинна бути підписана власником плоту (вхід P2WPKH з адреси плоту, простий SIGHASH_ALL)
2. **Стан:** Плот повинен бути в стані ASSIGNED (не ASSIGNING, REVOKING чи REVOKED)
3. **Формат:** Валідний OP_RETURN з маркером XCOP + 20-байтова адреса
4. **Унікальність:** Щонайбільше одне скасування на плот у блоці, і жодного для плоту, призначеного в тому самому блоці

### Правила активації

- **Активація призначення:** `assignment_height + nForgingAssignmentDelay`
- **Активація скасування:** `revocation_height + nForgingRevocationDelay`
- **Затримки:** Настроювані для кожної мережі (mainnet/testnet: 30 блоків ≈ 1 година для призначень, 720 блоків ≈ 1 день для скасувань; regtest: 4 та 8)

### Валідація блоку

- Невалідне призначення/скасування → блок відхилено (провал консенсусу)
- Виходи OP_RETURN автоматично виключаються з набору UTXO (стандартна поведінка Bitcoin)
- Обробка призначень відбувається до оновлень UTXO в ConnectBlock

## Висновок

Система призначення кування PoCX як реалізована забезпечує:

✅ **Простота:** Стандартні транзакції Bitcoin, без спеціальних UTXO
✅ **Економічність:** Без вимоги dust, тільки комісії транзакцій
✅ **Безпека реорганізацій:** Комплексні дані скасування відновлюють правильний стан
✅ **Атомарні оновлення:** Консистентність бази даних через пакети LevelDB
✅ **Повна історія:** Повний аудиторський слід усіх призначень з часом
✅ **Чиста архітектура:** Мінімальні модифікації Bitcoin Core, ізольований код PoCX
✅ **Готовність до продакшену:** Повністю реалізовано, протестовано та функціонує

### Якість реалізації

- **Організація коду:** Відмінна - чітке розділення між Bitcoin Core та PoCX
- **Обробка помилок:** Комплексна валідація консенсусу
- **Документація:** Код добре прокоментований та структурований
- **Тестування:** Основна функціональність протестована, інтеграція перевірена

### Валідовані ключові проектні рішення

1. ✅ Підхід тільки на OP_RETURN (vs на основі UTXO)
2. ✅ Окреме зберігання в базі даних (vs Coin extraData)
3. ✅ Повне відстеження історії (vs тільки поточний стан)
4. ✅ Володіння через підпис (vs витрачання UTXO)
5. ✅ Затримки активації (запобігають атакам реорганізації)

Система успішно досягає всіх архітектурних цілей з чистою, підтримуваною реалізацією.

---

[← Назад: Консенсус і майнінг](3-consensus-and-mining.md) | [📘 Зміст](index.md) | [Далі: Синхронізація часу →](5-timing-security.md)
