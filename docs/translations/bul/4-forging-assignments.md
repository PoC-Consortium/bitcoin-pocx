[← Назад: Консенсус и копаене](3-consensus-and-mining.md) | [📘 Съдържание](index.md) | [Напред: Синхронизация на време →](5-timing-security.md)

---

# Глава 4: Система за делегиране на подписване в PoCX

## Резюме

Този документ описва **имплементираната** система за делегиране на подписване в PoCX, използваща архитектура само с OP_RETURN. Системата позволява на собствениците на plot файлове да делегират права за подписване на отделни адреси чрез транзакции във веригата, с пълна безопасност при реорганизации и атомарни операции с база данни.

**Статус:** ✅ Напълно имплементирана и функционираща

## Основна философия на дизайна

**Ключов принцип:** Делегиранията са разрешения, не активи

- Без специални UTXO за проследяване или харчене
- Състоянието на делегиране се съхранява отделно от UTXO сета
- Собствеността се доказва с подпис на транзакция, не с харчене на UTXO
- Пълно проследяване на историята за пълна одитна следа
- Атомарни актуализации на база данни чрез LevelDB batch записи

## Структура на транзакции

### Формат на транзакция за делегиране

```
Inputs:
  Поне един вход трябва да харчи P2WPKH изход на адреса на plot,
  подписан с обикновен SIGHASH_ALL (доказва собственост + плаща такси).
  Портфейлът поставя този вход първи; допълнителни входове могат да покриват таксите.

Outputs:
  [0]: OP_RETURN (POCX маркер + адрес на plot + адрес за подписване)
       Формат: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Размер: 46 байта общо (1 байт OP_RETURN + 1 байт дължина + 44 байта данни)
       Стойност: 0 BTC (нехарчими, не се добавят към UTXO сета)

  [1]: Ресто обратно към потребителя (незадължително, стандартен P2WPKH)
```

**Имплементация:** `src/pocx/assignments/opcodes.cpp`

### Формат на транзакция за отмяна

```
Inputs:
  Поне един вход трябва да харчи P2WPKH изход на адреса на plot,
  подписан с обикновен SIGHASH_ALL (доказва собственост + плаща такси).
  Портфейлът поставя този вход първи; допълнителни входове могат да покриват таксите.

Outputs:
  [0]: OP_RETURN (XCOP маркер + адрес на plot)
       Формат: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Размер: 26 байта общо (1 байт OP_RETURN + 1 байт дължина + 24 байта данни)
       Стойност: 0 BTC (нехарчими, не се добавят към UTXO сета)

  [1]: Ресто обратно към потребителя (незадължително, стандартен P2WPKH)
```

**Имплементация:** `src/pocx/assignments/opcodes.cpp`

### Маркери

- **Маркер за делегиране:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Маркер за отмяна:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Имплементация:** `src/pocx/assignments/opcodes.cpp`

### Ключови характеристики на транзакции

- Стандартни Bitcoin транзакции (без промени в протокола)
- OP_RETURN изходите са доказуемо нехарчими (никога не се добавят към UTXO сета)
- Собствеността върху plot се доказва със SIGHASH_ALL подпис на който и да е вход, харчещ от адреса на plot
- Ниска цена (~200 байта, обикновено <0.0001 BTC такса)
- Портфейлът автоматично избира най-голямото UTXO от адреса на plot за доказване на собственост

## Архитектура на база данни

### Структура на съхранение

Всички данни за делегиране се съхраняват в същата LevelDB база данни като UTXO сета (`chainstate/`), но с отделни ключови префикси:

```
chainstate/ LevelDB:
├─ UTXO Set (стандартен Bitcoin Core)
│  └─ 'C' префикс: COutPoint → Coin
│
└─ Assignment State (PoCX добавки)
   └─ 'A' префикс: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Пълна история: всички делегирания за plot във времето
```

**Имплементация:** `src/txdb.cpp`

### Структура ForgingAssignment

```cpp
struct ForgingAssignment {
    // Идентичност
    std::array<uint8_t, 20> plotAddress;      // Собственик на plot (20-байтов P2WPKH хеш)
    std::array<uint8_t, 20> forgingAddress;   // Притежател на права за подписване (20-байтов P2WPKH хеш)

    // Жизнен цикъл на делегиране
    uint256 assignment_txid;                   // Транзакция, създала делегирането
    int assignment_height;                     // Височина на блок при създаване
    int assignment_effective_height;           // Кога става активно (height + забавяне)

    // Жизнен цикъл на отмяна
    bool revoked;                              // Отменено ли е това?
    uint256 revocation_txid;                   // Транзакция, отменила го
    int revocation_height;                     // Височина на блок при отмяна
    int revocation_effective_height;           // Кога отмяната влиза в сила (height + забавяне)

    // Методи за заявка на състояние
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Имплементация:** `src/coins.h`

### Състояния на делегиране

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Не съществува делегиране
    ASSIGNING = 1,   // Делегиране създадено, изчаква забавяне за активиране
    ASSIGNED = 2,    // Делегиране активно, подписване разрешено
    REVOKING = 3,    // Отменено, но все още активно през периода на забавяне
    REVOKED = 4      // Напълно отменено, вече не е активно
};
```

**Имплементация:** `src/coins.h`

### Ключове на база данни

```cpp
// Ключ за история: съхранява пълен запис на делегиране
// Формат на ключ: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Адрес на plot (20 байта)
    int assignment_height;                // Височина за оптимизация на сортиране
    uint256 assignment_txid;              // ID на транзакция
};
```

**Имплементация:** `src/txdb.cpp`

### Проследяване на история

- Всяко делегиране се съхранява постоянно (никога не се изтрива освен при реорг)
- Множество делегирания за plot се проследяват във времето
- Позволява пълна одитна следа и исторически заявки на състояние
- Отменените делегирания остават в базата данни с `revoked=true`

## Обработка на блокове

### Интеграция с ConnectBlock

OP_RETURN за делегиране и отмяна се обработват по време на свързване на блок в `validation.cpp`:

```cpp
// Местоположение: След валидация на скрипт, преди UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Парсване на OP_RETURN данни
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Проверка на собственост (tx трябва да бъде подписана от собственик на plot)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Проверка на състояние на plot (трябва да бъде UNASSIGNED или REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Най-много едно делегиране на plot в един блок
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Създаване на ново делегиране
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Съхраняване на undo данни
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Парсване на OP_RETURN данни
            auto plot_addr = ParseRevocationOpReturn(output);

            // Проверка на собственост
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Получаване на текущо делегиране - трябва да е в състояние ASSIGNED за отмяна
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Най-много една отмяна на plot в един блок и нито една за
            // plot, делегиран в същия блок
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Съхраняване на старо състояние за undo
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Маркиране като отменено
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

// UpdateCoins продължава нормално (автоматично пропуска OP_RETURN изходи)
```

**Имплементация:** `src/validation.cpp:ConnectBlock()`

### Проверка на собственост

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Проверка дали поне един вход е подписан от собственика на plot с обикновен SIGHASH_ALL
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
            // P2WPKH witness е <signature> <pubkey>; последният байт на подписа
            // е hash type. Самият подпис се проверява от валидацията на скрипта.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Само обикновен `SIGHASH_ALL` оторизира маркера: `NONE` и `SINGLE` не обвързват OP_RETURN изхода, а `ALL|ANYONECANPAY` е изключен като умишлено по-строго правило.

**Имплементация:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Забавяния на активиране

Делегиранията и отмяните имат конфигурируеми забавяния за активиране за предотвратяване на атаки при реорганизация:

```cpp
// Консенсусни параметри (конфигурируеми за мрежа)
// Стойности за mainnet/testnet (2-минутно време на блок); regtest използва 4 и 8
consensus.nForgingAssignmentDelay = 30;    // Забавяне на активиране на делегиране (~1 час)
consensus.nForgingRevocationDelay = 720;   // Забавяне на активиране на отмяна (~1 ден)
```

**Преходи на състояние:**
- Делегиране: `UNASSIGNED → ASSIGNING (забавяне) → ASSIGNED`
- Отмяна: `ASSIGNED → REVOKING (забавяне) → REVOKED`

**Имплементация:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Валидация в Mempool

Транзакциите за делегиране и отмяна се валидират при приемане в mempool, за да се отхвърлят невалидни транзакции преди мрежово разпространение.

### Проверки на ниво транзакция (CheckTransaction)

Извършват се в `src/consensus/tx_check.cpp` без достъп до състояние на веригата:

1. **Максимум един POCX OP_RETURN:** Транзакцията не може да съдържа множество POCX/XCOP маркери

**Имплементация:** `src/consensus/tx_check.cpp`

### Проверки при приемане в Mempool (PreChecks)

Извършват се в `src/validation.cpp` с пълен достъп до състояние на веригата и mempool:

#### Валидация на делегиране

1. **Собственост на plot:** Транзакцията трябва да бъде подписана от собственика на plot (обикновен SIGHASH_ALL)
2. **Състояние на plot:** Plot трябва да бъде UNASSIGNED (0) или REVOKED (4)
3. **Конфликти в mempool:** Няма друго делегиране за този plot в mempool (`assignment-conflict`), освен ако тази транзакция не го замества чрез RBF

#### Валидация на отмяна

1. **Собственост на plot:** Транзакцията трябва да бъде подписана от собственика на plot (обикновен SIGHASH_ALL)
2. **Активно делегиране:** Plot трябва да бъде в състояние ASSIGNED (2) само
3. **Конфликти в mempool:** Няма друга отмяна за този plot в mempool (`revocation-conflict`), освен ако тази транзакция не я замества чрез RBF

Създадените от портфейла транзакции за делегиране и отмяна сигнализират RBF, така че таксата на заседнала транзакция може да бъде увеличена. Пакетите се проверяват по същия начин: две транзакции в един пакет не могат да се отнасят до един и същ plot (`package-assignment-conflict`).

**Имплементация:** `src/validation.cpp:PreChecks()`

### Премахване от Mempool

След свързване на блок или завършване на реорганизация `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` премахва транзакциите за делегиране и отмяна, които състоянието на plot вече не допуска на следващата височина (например второ делегиране за plot, който току-що е бил делегиран в блока).

**Имплементация:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Поток на валидация

```
Разпространение на транзакция
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Максимум един POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Проверка на собственост на plot
  ✓ Проверка на състояние на делегиране
  ✓ Проверка за конфликти в mempool
       ↓
   Валидна → Приемане в Mempool
   Невалидна → Отхвърляне (без разпространение)
       ↓
Копаене на блок
       ↓
ConnectBlock() [validation.cpp]
  ✓ Повторна валидация на всички проверки (защита в дълбочина)
  ✓ Прилагане на промени в състоянието
  ✓ Записване на undo информация
```

### Защита в дълбочина

Всички проверки за валидация на mempool се изпълняват повторно по време на `ConnectBlock()` за защита срещу:
- Атаки за заобикаляне на mempool
- Невалидни блокове от злонамерени миньори
- Гранични случаи при сценарии на реорганизация

Валидацията на блок остава авторитетна за консенсуса.

## Атомарни актуализации на база данни

### Трислойна архитектура

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Кеш в паметта)       │  ← Промени в делегирания се проследяват в памет
│   - Coins: cacheCoins                   │
│   - Assignments: pendingAssignments     │
│   - Dirty tracking: dirtyPlots          │
│   - Deletions: deletedAssignments       │
│   - Memory tracking: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Слой за база данни)     │  ← Единичен атомарен запис
│   - BatchWrite(): UTXOs + Assignments   │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Съхранение на диск)          │  ← ACID гаранции
│   - Атомарна транзакция                 │
└─────────────────────────────────────────┘
```

### Процес на Flush

Когато се извика `view.Flush()` по време на свързване на блок:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Събиране на редовете с делегирания на всички dirty plot-ове
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Едно извикване предава coins, записи на делегирания и tombstone-и на базовия изглед
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite хвърля изключение при неуспех, така че стигането дотук означава, че записът е потвърден
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Имплементация:** `src/coins.cpp:Flush()`

### Batch запис в база данни

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Маркиране на преходно състояние
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Запис на всички промени в coins (големите flush-ове се разделят на няколко batch-а)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Добавяне на промените в делегиранията към финалния batch
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Маркиране на консистентно състояние
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (хвърля изключение при неуспех)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // множество от ключове на редове (plot, height, txid)
{
    // Запис на редовете от историята, като се пропускат редовете, които предстои да бъдат изтрити
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Изтриване на редовете с tombstone; всеки tombstone посочва своя физически ред
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Имплементация:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Гаранции за атомарност

- Записите и изтриванията на делегирания влизат във финалния batch на coins и се потвърждават атомарно заедно с маркера `DB_BEST_BLOCK`
- Coins и делегирания никога не се записват в отделни операции
- Ако flush бъде прекъснат, възстановяването от срив на Bitcoin Core чрез `DB_HEAD_BLOCKS` преиграва засегнатите блокове и възстановява както coins, така и делегиранията от данните на блоковете (`ApplyAssignmentEffectsForReplay` в `src/pocx/assignments/replay.cpp`)

## Обработка на реорганизации

### Структура на Undo данни

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Делегиране беше добавено (изтриване при undo)
        MODIFIED = 1,   // Делегиране беше модифицирано (възстановяване при undo)
        REVOKED = 2     // Делегиране беше отменено (отмяна на отмяна при undo)
    };

    UndoType type;
    ForgingAssignment assignment;  // Пълно състояние преди промяната
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO undo данни
    std::vector<ForgingUndo> vforgingundo;  // Undo данни за делегирания
};
```

**Имплементация:** `src/undo.h`

### Процес на DisconnectBlock

Когато блок се отвързва по време на реорганизация:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... стандартно UTXO отвързване ...

    // Четене на undo данни от диска
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Undo на промени в делегирания (обработка в обратен ред)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Делегиране беше добавено - премахване
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Делегиране беше отменено - възстановяване на неотменено състояние
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Делегиране беше модифицирано - възстановяване на предишно състояние
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Имплементация:** `src/validation.cpp:DisconnectBlock()`

### Управление на кеш при реорганизация

```cpp
class CCoinsViewCache {
private:
    // Кешове за делегирания
    mutable PendingAssignmentsMap pendingAssignments;      // plot → чакащи редове с делегирания
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Проследяване на модифицирани plot-ове
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstone-и: редове (plot, height, txid) за изтриване при flush
    mutable size_t cachedAssignmentsUsage{0};              // Проследяване на памет

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Отмяна на tombstone за същия физически ред (tx е включена отново на същата височина)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Премахване на реда от pendingAssignments, ако е там
        // 2. Tombstone за всеки вече записан ред с този txid по неговия физически ключ
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Записване на предупреждение в лога, ако делегирането не е намерено на нито едно от двете места
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Замяна на място на съществуващ чакащ ред за този txid (запазва един
        // ред за plot и txid); добавяне само ако няма такъв
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Имплементация:** `src/coins.cpp`

## RPC интерфейс

### Команди за възел (без изискване за портфейл)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Връща потвърдения статус на делегиране за адрес на plot — при текущия връх или при незадължителната `height`:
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

- Отменено делегиране допълнително връща `revocation_txid`, `revocation_height` и `revocation_effective_height`
- Plot без делегиране връща `has_assignment: false`, `state: "UNASSIGNED"` и празен `forging_address`
- Когато `height` е пропуснат и в mempool има непотвърдено делегиране или отмяна за този plot, се добавя обект `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` само при делегирания). Всички останали полета остават потвърденият изглед.

**Имплементация:** `src/pocx/rpc/assignments.cpp`

### Команди за портфейл (изисква портфейл)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Създава транзакция за делегиране:
- Автоматично избира най-голямото UTXO от адреса на plot за доказване на собственост
- Изгражда транзакция с OP_RETURN + изход за ресто (рестото се пропуска, ако би било прах)
- Подписва с ключа на собственика на plot
- Разпространява в мрежата

Връща `txid`, `hex`, `plot_address` и `forging_address`. Незадължителният `fee_rate` е в BTCX/kvB.

**Имплементация:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Създава транзакция за отмяна:
- Автоматично избира най-голямото UTXO от адреса на plot за доказване на собственост
- Изгражда транзакция с OP_RETURN + изход за ресто (рестото се пропуска, ако би било прах)
- Подписва с ключа на собственика на plot
- Разпространява в мрежата

Връща `txid`, `hex` и `plot_address`.

**Имплементация:** `src/pocx/rpc/assignments_wallet.cpp`

#### Отхвърлени транзакции

Ако локалният mempool не приеме транзакцията (например `plot-not-available-for-assignment`, `cannot-revoke-inactive` или конфликт в mempool), и двете команди се провалят с `RPC_TRANSACTION_REJECTED` и портфейлът изоставя транзакцията, така че входовете ѝ отново могат да се харчат и тя не се подава повторно по-късно. С `-walletbroadcast=0` транзакцията само се записва в портфейла и не се прави никаква проверка.

### Създаване на транзакция от портфейл

Процесът на създаване на транзакция от портфейл:

```cpp
1. Парсване и валидация на адреси (трябва да са P2WPKH bech32)
2. Изграждане на OP_RETURN изхода
3. Определяне на ставката на таксата; използват се само потвърдени coins
4. Започване с най-голямото UTXO от адреса на plot (доказва собственост)
5. Добавяне на още входове от plot, след това на други входове от портфейла, докато таксата бъде покрита
6. Добавяне на изход за ресто или без ресто, ако рестото би било прах
7. Еднократно подписване със SIGHASH_ALL
8. RPC командата записва и разпространява транзакцията
```

**Ключов момент:** Портфейлът трябва да харчи от адреса на plot, за да докаже собственост, така че автоматично принуждава избор на coin от този адрес.

**Имплементация:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Файлова структура

### Основни имплементационни файлове

```
src/
├── coins.h                        # Структура ForgingAssignment, методи на CCoinsViewCache [710 реда]
├── coins.cpp                      # Управление на кеш, batch записи [603 реда]
│
├── txdb.h                         # Методи за делегиране на CCoinsViewDB [90 реда]
├── txdb.cpp                       # Четене/запис в база данни [349 реда]
│
├── undo.h                         # Структура ForgingUndo за реорганизации
│
├── validation.cpp                 # Интеграция на ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN формат, парсване, проверка
    │   ├── opcodes.cpp            # [259 реда] Дефиниции на маркери, OP_RETURN операции, проверка на собственост
    │   ├── assignment_state.h     # Помощници GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Функции за заявка на състояние на делегиране
    │   ├── replay.h               # Реорг/повторно прилагане на ефекти от делегиране
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (път за реорг)
    │   ├── transactions.h         # API за създаване на транзакции от портфейл
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # RPC команди за възел (без портфейл)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # RPC команди за портфейл
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPC
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, базова цел на генезис, график на компресия
```

> **Забележка:** Константите за забавяне на делегиране `nForgingAssignmentDelay` / `nForgingRevocationDelay` се намират в `Consensus::Params` на Bitcoin Core (`src/consensus/params.h`) и се задават за всяка мрежа в `src/kernel/chainparams.cpp` — а не в `pocx/consensus/params.h`.

## Характеристики на производителност

### Операции с база данни

- **Получаване на текущо делегиране:** O(n) — сканиране на всички делегирания за адрес на plot за намиране на най-скорошното
- **Получаване на история на делегирания:** O(n) — итерация на всички делегирания за plot
- **Създаване на делегиране:** O(1) — единично вмъкване
- **Отмяна на делегиране:** O(1) — единична актуализация
- **Реорг (за делегиране):** O(1) — директно прилагане на undo данни

Където n = брой делегирания за plot (обикновено малък, < 10)

### Използване на памет

- **За делегиране:** ~160 байта (структура ForgingAssignment)
- **Overhead на кеш:** Overhead на хеш таблица за dirty проследяване
- **Типичен блок:** <10 делегирания = <2 KB памет

### Използване на диск

- **За делегиране:** ~200 байта на диск (с LevelDB overhead)
- **10000 делегирания:** ~2 MB дисково пространство
- **Незначително спрямо UTXO сет:** <0.001% от типичен chainstate

## Текущи ограничения и бъдеща работа

### Почистване на история на делегирания

**Текущо:** Всички делегирания се съхраняват за неопределено време

**Въздействие:** ~200 байта за делегиране завинаги

**Бъдеще:** Незадължително почистване на напълно отменени делегирания, по-стари от N блока

**Забележка:** Малко вероятно да е необходимо — дори 1 милион делегирания = 200 MB

## Статус на тестване

### Имплементирани тестове

✅ OP_RETURN парсване и валидация
✅ Проверка на собственост
✅ ConnectBlock създаване на делегиране
✅ ConnectBlock отмяна
✅ DisconnectBlock обработка на реорганизация
✅ Операции четене/запис в база данни
✅ Преходи на състояние (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ RPC команди (get_assignment, create_assignment, revoke_assignment)
✅ Създаване на транзакции от портфейл

### Области на тестово покритие

- Unit тестове: `src/pocx/test/pocx_*_tests.cpp`
- Интеграционни тестове: `test/pocx/functional/feature_pocx_*.py`

## Консенсусни правила

### Правила за създаване на делегиране

1. **Собственост:** Транзакцията трябва да бъде подписана от собственика на plot (P2WPKH вход от адреса на plot, обикновен SIGHASH_ALL)
2. **Състояние:** Plot трябва да бъде в състояние UNASSIGNED или REVOKED
3. **Формат:** Валиден OP_RETURN с POCX маркер + 2x 20-байтови адреси
4. **Уникалност:** Едно активно делегиране на plot наведнъж и най-много едно делегиране на plot в един блок

### Правила за отмяна

1. **Собственост:** Транзакцията трябва да бъде подписана от собственика на plot (P2WPKH вход от адреса на plot, обикновен SIGHASH_ALL)
2. **Състояние:** Plot трябва да бъде в състояние ASSIGNED (не ASSIGNING, REVOKING или REVOKED)
3. **Формат:** Валиден OP_RETURN с XCOP маркер + 20-байтов адрес
4. **Уникалност:** Най-много една отмяна на plot в един блок и нито една за plot, делегиран в същия блок

### Правила за активиране

- **Активиране на делегиране:** `assignment_height + nForgingAssignmentDelay`
- **Активиране на отмяна:** `revocation_height + nForgingRevocationDelay`
- **Забавяния:** Конфигурируеми за мрежа (mainnet/testnet: 30 блока ≈ 1 час за делегирания, 720 блока ≈ 1 ден за отмени; regtest: 4 и 8)

### Валидация на блок

- Невалидно делегиране/отмяна → блокът се отхвърля (консенсусен провал)
- OP_RETURN изходите автоматично се изключват от UTXO сета (стандартно Bitcoin поведение)
- Обработката на делегирания се случва преди UTXO актуализации в ConnectBlock

## Заключение

Системата за делегиране на подписване в PoCX, както е имплементирана, предоставя:

✅ **Простота:** Стандартни Bitcoin транзакции, без специални UTXO
✅ **Ефективност на разходите:** Без изискване за прах, само такси за транзакции
✅ **Безопасност при реорганизации:** Изчерпателни undo данни възстановяват правилно състояние
✅ **Атомарни актуализации:** Консистентност на база данни чрез LevelDB batch-ове
✅ **Пълна история:** Пълна одитна следа на всички делегирания във времето
✅ **Чиста архитектура:** Минимални модификации на Bitcoin Core, изолиран PoCX код
✅ **Готова за производство:** Напълно имплементирана, тествана и функционираща

### Качество на имплементацията

- **Организация на код:** Отлична — ясно разделение между Bitcoin Core и PoCX
- **Обработка на грешки:** Изчерпателна консенсусна валидация
- **Документация:** Код с коментари и добре документирана структура
- **Тестване:** Основна функционалност тествана, интеграция проверена

### Валидирани ключови дизайнерски решения

1. ✅ Подход само с OP_RETURN (срещу базиран на UTXO)
2. ✅ Отделно съхранение в база данни (срещу Coin extraData)
3. ✅ Пълно проследяване на история (срещу само текущо)
4. ✅ Собственост чрез подпис (срещу харчене на UTXO)
5. ✅ Забавяния на активиране (предотвратява атаки при реорг)

Системата успешно постига всички архитектурни цели с чиста, поддържаема имплементация.

---

[← Назад: Консенсус и копаене](3-consensus-and-mining.md) | [📘 Съдържание](index.md) | [Напред: Синхронизация на време →](5-timing-security.md)
