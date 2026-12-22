[← Претходно: Консензус и рударење](3-consensus-and-mining.md) | [📘 Садржај](index.md) | [Следеће: Синхронизација времена →](5-timing-security.md)

---

# Поглавље 4: PoCX систем додељивања ковања

## Извршни резиме

Овај документ описује **имплементирани** PoCX систем додељивања ковања који користи архитектуру искључиво на OP_RETURN. Систем омогућава власницима плотова да делегирају права ковања одвојеним адресама кроз трансакције на ланцу, са пуном безбедношћу реорганизације и атомским операцијама базе података.

**Статус:** ✅ Потпуно имплементирано и оперативно

## Основна филозофија дизајна

**Кључни принцип:** Додељивања су дозволе, не средства

- Нема специјалних UTXO-а за праћење или трошење
- Стање додељивања складиштено одвојено од UTXO скупа
- Власништво доказано потписом трансакције, не трошењем UTXO-а
- Комплетно праћење историје за потпуну ревизијску траг
- Атомска ажурирања базе података кроз LevelDB групне записе

## Структура трансакције

### Формат трансакције додељивања

```
Улази:
  Барем један улаз мора трошити P2WPKH излаз адресе плота,
  потписан обичним SIGHASH_ALL (доказује власништво + плаћа накнаде).
  Новчаник ставља овај улаз на прво место; додатни улази могу покрити накнаде.

Излази:
  [0]: OP_RETURN (POCX маркер + адреса плота + адреса ковања)
       Формат: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Величина: укупно 46 бајтова (1 бајт OP_RETURN + 1 бајт дужина + 44 бајта подаци)
       Вредност: 0 BTC (није потрошиво, не додаје се у UTXO скуп)

  [1]: Кусур назад кориснику (опционо, стандардни P2WPKH)
```

**Имплементација:** `src/pocx/assignments/opcodes.cpp`

### Формат трансакције опозива

```
Улази:
  Барем један улаз мора трошити P2WPKH излаз адресе плота,
  потписан обичним SIGHASH_ALL (доказује власништво + плаћа накнаде).
  Новчаник ставља овај улаз на прво место; додатни улази могу покрити накнаде.

Излази:
  [0]: OP_RETURN (XCOP маркер + адреса плота)
       Формат: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Величина: укупно 26 бајтова (1 бајт OP_RETURN + 1 бајт дужина + 24 бајта подаци)
       Вредност: 0 BTC (није потрошиво, не додаје се у UTXO скуп)

  [1]: Кусур назад кориснику (опционо, стандардни P2WPKH)
```

**Имплементација:** `src/pocx/assignments/opcodes.cpp`

### Маркери

- **Маркер додељивања:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Маркер опозива:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Имплементација:** `src/pocx/assignments/opcodes.cpp`

### Кључне карактеристике трансакција

- Стандардне Bitcoin трансакције (без промена протокола)
- OP_RETURN излази су доказиво непотрошиви (никада се не додају у UTXO скуп)
- Власништво над плотом доказано SIGHASH_ALL потписом на било ком улазу који троши са адресе плота
- Ниска цена (~200 бајтова, типично <0.0001 BTC накнада)
- Новчаник аутоматски бира највећи UTXO од адресе плота да докаже власништво

## Архитектура базе података

### Структура складиштења

Сви подаци о додељивањима се чувају у истој LevelDB бази података као UTXO скуп (`chainstate/`), али са одвојеним префиксима кључева:

```
chainstate/ LevelDB:
├─ UTXO скуп (Bitcoin Core стандард)
│  └─ 'C' префикс: COutPoint → Coin
│
└─ Стање додељивања (PoCX додаци)
   └─ 'A' префикс: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Комплетна историја: сва додељивања по плоту током времена
```

**Имплементација:** `src/txdb.cpp`

### Структура ForgingAssignment

```cpp
struct ForgingAssignment {
    // Идентитет
    std::array<uint8_t, 20> plotAddress;      // Власник плота (20-бајтни P2WPKH хеш)
    std::array<uint8_t, 20> forgingAddress;   // Носилац права ковања (20-бајтни P2WPKH хеш)

    // Животни циклус додељивања
    uint256 assignment_txid;                   // Трансакција која је креирала додељивање
    int assignment_height;                     // Висина блока креирања
    int assignment_effective_height;           // Када постаје активно (height + delay)

    // Животни циклус опозива
    bool revoked;                              // Да ли је ово опозвано?
    uint256 revocation_txid;                   // Трансакција која је опозвала
    int revocation_height;                     // Висина блока опозива
    int revocation_effective_height;           // Када опозив постаје ефективан (height + delay)

    // Методе упита стања
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Имплементација:** `src/coins.h`

### Стања додељивања

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Нема додељивања
    ASSIGNING = 1,   // Додељивање креирано, чека кашњење активације
    ASSIGNED = 2,    // Додељивање активно, ковање дозвољено
    REVOKING = 3,    // Опозвано, али још увек активно током периода кашњења
    REVOKED = 4      // Потпуно опозвано, више није активно
};
```

**Имплементација:** `src/coins.h`

### Кључеви базе података

```cpp
// Кључ историје: чува комплетан запис додељивања
// Формат кључа: (prefix, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Адреса плота (20 бајтова)
    int assignment_height;                // Висина за оптимизацију сортирања
    uint256 assignment_txid;              // ID трансакције
};
```

**Имплементација:** `src/txdb.cpp`

### Праћење историје

- Свако додељивање трајно складиштено (никада се не брише осим реорга)
- Више додељивања по плоту праћено током времена
- Омогућава потпуну ревизијску траг и упите историјског стања
- Опозвана додељивања остају у бази података са `revoked=true`

## Обрада блока

### ConnectBlock интеграција

OP_RETURN-ови додељивања и опозива се обрађују током повезивања блока у `validation.cpp`:

```cpp
// Локација: После валидације скрипте, пре UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Парсирај OP_RETURN податке
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Верификуј власништво (tx мора бити потписан од власника плота)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Провери стање плота (мора бити UNASSIGNED или REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Највише једно додељивање по плоту по блоку
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Креирај ново додељивање
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Складишти податке за поништавање
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Парсирај OP_RETURN податке
            auto plot_addr = ParseRevocationOpReturn(output);

            // Верификуј власништво
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Добави тренутно додељивање - мора бити у стању ASSIGNED за опозив
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Највише један опозив по плоту по блоку, и ниједан за
            // плот додељен у истом блоку
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Складишти старо стање за поништавање
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Означи као опозвано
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

// UpdateCoins наставља нормално (аутоматски прескаче OP_RETURN излазе)
```

**Имплементација:** `src/validation.cpp:ConnectBlock()`

### Верификација власништва

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Провери да је барем један улаз потписан од власника плота обичним SIGHASH_ALL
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
            // P2WPKH witness је <signature> <pubkey>; последњи бајт потписа
            // је тип хеша. Сам потпис проверава валидација скрипте.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Само обичан `SIGHASH_ALL` ауторизује маркер: `NONE` и `SINGLE` се не обавезују на OP_RETURN излаз, а `ALL|ANYONECANPAY` је искључен као намерно строже правило.

**Имплементација:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Кашњења активације

Додељивања и опозиви имају подесива кашњења активације да би спречили нападе реорганизације:

```cpp
// Параметри консензуса (подесиви по мрежи)
// Вредности за mainnet/testnet (2-минутно време блока); regtest користи 4 и 8
consensus.nForgingAssignmentDelay = 30;    // Кашњење активације додељивања (~1 сат)
consensus.nForgingRevocationDelay = 720;   // Кашњење активације опозива (~1 дан)
```

**Прелази стања:**
- Додељивање: `UNASSIGNED → ASSIGNING (кашњење) → ASSIGNED`
- Опозив: `ASSIGNED → REVOKING (кашњење) → REVOKED`

**Имплементација:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Валидација mempool-а

Трансакције додељивања и опозива се валидирају при прихватању у mempool да би се одбиле неважеће трансакције пре мрежног ширења.

### Провере на нивоу трансакције (CheckTransaction)

Изведене у `src/consensus/tx_check.cpp` без приступа стању ланца:

1. **Максимум један POCX OP_RETURN:** Трансакција не може садржати више POCX/XCOP маркера

**Имплементација:** `src/consensus/tx_check.cpp`

### Провере прихватања у mempool (PreChecks)

Изведене у `src/validation.cpp` са потпуним приступом стању ланца и mempool-а:

#### Валидација додељивања

1. **Власништво над плотом:** Трансакција мора бити потписана од власника плота (обичан SIGHASH_ALL)
2. **Стање плота:** Плот мора бити UNASSIGNED (0) или REVOKED (4)
3. **Конфликти у mempool-у:** Нема другог додељивања за овај плот у mempool-у (`assignment-conflict`), осим ако га ова трансакција замењује преко RBF-а

#### Валидација опозива

1. **Власништво над плотом:** Трансакција мора бити потписана од власника плота (обичан SIGHASH_ALL)
2. **Активно додељивање:** Плот мора бити само у ASSIGNED (2) стању
3. **Конфликти у mempool-у:** Нема другог опозива за овај плот у mempool-у (`revocation-conflict`), осим ако га ова трансакција замењује преко RBF-а

Трансакције додељивања и опозива које гради новчаник сигнализирају RBF, тако да се заглављеној трансакцији може повећати накнада. Пакети се проверавају на исти начин: две трансакције у једном пакету не смеју циљати исти плот (`package-assignment-conflict`).

**Имплементација:** `src/validation.cpp:PreChecks()`

### Избацивање из mempool-а

Након што се блок повеже или реорганизација заврши, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` избацује трансакције додељивања и опозива које стање плота више не дозвољава на следећој висини (на пример, друго додељивање за плот који је управо додељен у блоку).

**Имплементација:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Ток валидације

```
Емитовање трансакције
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Максимум један POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Верификуј власништво над плотом
  ✓ Провери стање додељивања
  ✓ Провери конфликте у mempool-у
       ↓
   Важеће → Прихвати у mempool
   Неважеће → Одбиј (не шири)
       ↓
Рударење блока
       ↓
ConnectBlock() [validation.cpp]
  ✓ Поново валидирај све провере (дубинска одбрана)
  ✓ Примени промене стања
  ✓ Забележи информације за поништавање
```

### Дубинска одбрана

Све провере валидације mempool-а се поново извршавају током `ConnectBlock()` за заштиту од:
- Напада заобилажења mempool-а
- Неважећих блокова од злонамерних рудара
- Граничних случајева током сценарија реорганизације

Валидација блока остаје ауторитативна за консензус.

## Атомска ажурирања базе података

### Трослојна архитектура

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (меморијски кеш)      │  ← Промене додељивања праћене у меморији
│   - Coins: cacheCoins                   │
│   - Assignments: pendingAssignments     │
│   - Праћење измена: dirtyPlots          │
│   - Брисања: deletedAssignments         │
│   - Праћење меморије: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (слој базе података)     │  ← Један атомски запис
│   - BatchWrite(): UTXO + додељивања     │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (дисковно складиштење)        │  ← ACID гаранције
│   - Атомска трансакција                 │
└─────────────────────────────────────────┘
```

### Процес испирања

Када се позове `view.Flush()` током повезивања блока:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Прикупи редове додељивања свих измењених плотова
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Један позив предаје монете, уписе додељивања и tombstone-ове базном приказу
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite баца изузетак при неуспеху, па долазак довде значи да је упис комитован
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Имплементација:** `src/coins.cpp:Flush()`

### Групни запис базе података

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Означи прелазно стање
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Упиши све промене монета (велика испирања се деле на више група)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Додај промене додељивања у завршну групу
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Означи конзистентно стање
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. КОМИТ (баца изузетак при неуспеху)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // скуп кључева редова (plot, height, txid)
{
    // Упиши редове историје, прескачући редове који ће управо бити обрисани
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Обриши tombstone-оване редове; сваки tombstone именује свој физички ред
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Имплементација:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Гаранције атомичности

- Уписи и брисања додељивања иду у завршну групу монета и комитују се атомски са маркером `DB_BEST_BLOCK`
- Монете и додељивања се никада не уписују у одвојеним операцијама
- Ако се испирање прекине, Bitcoin Core опоравак од пада преко `DB_HEAD_BLOCKS` поново покреће погођене блокове, изнова градећи и монете и додељивања из података блокова (`ApplyAssignmentEffectsForReplay` у `src/pocx/assignments/replay.cpp`)

## Руковање реорганизацијом

### Структура података за поништавање

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Додељивање је додато (обриши при поништавању)
        MODIFIED = 1,   // Додељивање је модификовано (врати при поништавању)
        REVOKED = 2     // Додељивање је опозвано (поништи опозив при поништавању)
    };

    UndoType type;
    ForgingAssignment assignment;  // Пуно стање пре промене
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO подаци за поништавање
    std::vector<ForgingUndo> vforgingundo;  // Подаци за поништавање додељивања
};
```

**Имплементација:** `src/undo.h`

### Процес DisconnectBlock

Када се блок искључује током реорга:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... стандардно искључивање UTXO ...

    // Прочитај податке за поништавање са диска
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Поништи промене додељивања (обради обрнутим редоследом)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Додељивање је додато - уклони га
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Додељивање је опозвано - врати неопозвано стање
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Додељивање је модификовано - врати претходно стање
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Имплементација:** `src/validation.cpp:DisconnectBlock()`

### Управљање кешом током реорга

```cpp
class CCoinsViewCache {
private:
    // Кешеви додељивања
    mutable PendingAssignmentsMap pendingAssignments;      // плот → редови додељивања на чекању
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Прати модификоване плотове
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstone-ови: редови (plot, height, txid) за брисање при испирању
    mutable size_t cachedAssignmentsUsage{0};              // Праћење меморије

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Поништи tombstone за исти физички ред (tx поново изрударен на истој висини)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Уклони ред из pendingAssignments ако постоји
        // 2. Означи tombstone-ом сваки испрани ред са овим txid-ом по његовом физичком кључу
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Забележи упозорење у лог ако додељивање није пронађено ни на једном месту
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Замени постојећи ред на чекању за овај txid на месту (задржава један
        // ред по плоту и txid-у); додај на крај само ако га нема
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Имплементација:** `src/coins.cpp`

## RPC интерфејс

### Команде чвора (није потребан новчаник)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Враћа потврђени статус додељивања за адресу плота, на тренутном врху или на опционој висини `height`:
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

- Опозвано додељивање додатно пријављује `revocation_txid`, `revocation_height` и `revocation_effective_height`
- Плот без додељивања враћа `has_assignment: false`, `state: "UNASSIGNED"` и празан `forging_address`
- Када је `height` изостављен, а mempool садржи непотврђено додељивање или опозив за плот, додаје се објекат `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` само за додељивања). Сва остала поља остају потврђени приказ.

**Имплементација:** `src/pocx/rpc/assignments.cpp`

### Команде новчаника (потребан новчаник)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Креира трансакцију додељивања:
- Аутоматски бира највећи UTXO од адресе плота да докаже власништво
- Гради трансакцију са OP_RETURN + излазом за кусур (кусур се изоставља ако би био прашина)
- Потписује кључем власника плота
- Емитује на мрежу

Враћа `txid`, `hex`, `plot_address` и `forging_address`. Опциони `fee_rate` је у BTCX/kvB.

**Имплементација:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Креира трансакцију опозива:
- Аутоматски бира највећи UTXO од адресе плота да докаже власништво
- Гради трансакцију са OP_RETURN + излазом за кусур (кусур се изоставља ако би био прашина)
- Потписује кључем власника плота
- Емитује на мрежу

Враћа `txid`, `hex` и `plot_address`.

**Имплементација:** `src/pocx/rpc/assignments_wallet.cpp`

#### Одбијене трансакције

Ако локални mempool не прихвати трансакцију (на пример `plot-not-available-for-assignment`, `cannot-revoke-inactive` или конфликт у mempool-у), обе команде не успевају са `RPC_TRANSACTION_REJECTED` и новчаник напушта трансакцију, тако да су њени улази поново потрошиви и она се касније не шаље поново. Са `-walletbroadcast=0` трансакција се само бележи у новчанику и не врши се никаква провера.

### Креирање трансакције новчаника

Процес креирања трансакције новчаника:

```cpp
1. Парсирај и валидирај адресе (морају бити P2WPKH bech32)
2. Изгради OP_RETURN излаз
3. Одреди стопу накнаде; користе се само потврђене монете
4. Почни са највећим UTXO-ом од адресе плота (доказује власништво)
5. Додај даље улазе плота, затим друге улазе новчаника, док накнада не буде покривена
6. Додај излаз за кусур, или иди без кусура ако би кусур био прашина
7. Потпиши једном са SIGHASH_ALL
8. RPC комитује и емитује трансакцију
```

**Кључни увид:** Новчаник мора потрошити од адресе плота да докаже власништво, тако да аутоматски форсира селекцију монета од те адресе.

**Имплементација:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Структура датотека

### Основне датотеке имплементације

```
src/
├── coins.h                        # ForgingAssignment структура, CCoinsViewCache методе [710 линија]
├── coins.cpp                      # Управљање кешом, групни записи [603 линије]
│
├── txdb.h                         # CCoinsViewDB методе додељивања [90 линија]
├── txdb.cpp                       # Читање/писање базе података [349 линија]
│
├── undo.h                         # ForgingUndo структура за реорге
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock интеграција
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN формат, парсирање, верификација
    │   ├── opcodes.cpp            # [259 линија] Дефиниције маркера, OP_RETURN операције, провера власништва
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState помоћници
    │   ├── assignment_state.cpp   # Функције упита стања додељивања
    │   ├── replay.h               # Реорг/понављање ефеката додељивања
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (реорг путања)
    │   ├── transactions.h         # API за креирање трансакција новчаника
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # RPC команде чвора (без новчаника)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # RPC команде новчаника
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPC-ови
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, генезис базни циљ, распоред компресије
```

> **Напомена:** Константе кашњења додељивања `nForgingAssignmentDelay` / `nForgingRevocationDelay` налазе се у `Consensus::Params` Bitcoin Core-а (`src/consensus/params.h`) и постављају се по мрежи у `src/kernel/chainparams.cpp` — а не у `pocx/consensus/params.h`.

## Карактеристике перформанси

### Операције базе података

- **Добави тренутно додељивање:** O(n) - скенирај сва додељивања за адресу плота да пронађеш најновије
- **Добави историју додељивања:** O(n) - итерирај сва додељивања за плот
- **Креирај додељивање:** O(1) - један унос
- **Опозови додељивање:** O(1) - једно ажурирање
- **Реорг (по додељивању):** O(1) - директна примена података за поништавање

Где је n = број додељивања за плот (типично мали, < 10)

### Употреба меморије

- **По додељивању:** ~160 бајтова (ForgingAssignment структура)
- **Overhead кеша:** Overhead хеш мапе за праћење измена
- **Типичан блок:** <10 додељивања = <2 KB меморије

### Употреба диска

- **По додељивању:** ~200 бајтова на диску (са LevelDB overhead-ом)
- **10000 додељивања:** ~2 MB простора на диску
- **Занемарљиво у поређењу са UTXO скупом:** <0.001% типичног chainstate-а

## Тренутна ограничења и будући рад

### Чишћење историје додељивања

**Тренутно:** Сва додељивања трајно складиштена

**Утицај:** ~200 бајтова по додељивању заувек

**Будуће:** Опционо чишћење потпуно опозваних додељивања старијих од N блокова

**Напомена:** Мало вероватно да ће бити потребно - чак и 1 милион додељивања = 200 MB

## Статус тестирања

### Имплементирани тестови

✅ OP_RETURN парсирање и валидација
✅ Верификација власништва
✅ ConnectBlock креирање додељивања
✅ ConnectBlock опозив
✅ DisconnectBlock руковање реоргом
✅ Операције читања/писања базе података
✅ Прелази стања (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ RPC команде (get_assignment, create_assignment, revoke_assignment)
✅ Креирање трансакција новчаника

### Области покривености тестова

- Јединични тестови: `src/pocx/test/pocx_*_tests.cpp`
- Интеграциони тестови: `test/pocx/functional/feature_pocx_*.py`

## Правила консензуса

### Правила креирања додељивања

1. **Власништво:** Трансакција мора бити потписана од власника плота (P2WPKH улаз са адресе плота, обичан SIGHASH_ALL)
2. **Стање:** Плот мора бити у UNASSIGNED или REVOKED стању
3. **Формат:** Важећи OP_RETURN са POCX маркером + 2x 20-бајтне адресе
4. **Јединственост:** Једно активно додељивање по плоту истовремено, и највише једно додељивање по плоту по блоку

### Правила опозива

1. **Власништво:** Трансакција мора бити потписана од власника плота (P2WPKH улаз са адресе плота, обичан SIGHASH_ALL)
2. **Стање:** Плот мора бити у ASSIGNED стању (не ASSIGNING, REVOKING или REVOKED)
3. **Формат:** Важећи OP_RETURN са XCOP маркером + 20-бајтна адреса
4. **Јединственост:** Највише један опозив по плоту по блоку, и ниједан за плот додељен у истом блоку

### Правила активације

- **Активација додељивања:** `assignment_height + nForgingAssignmentDelay`
- **Активација опозива:** `revocation_height + nForgingRevocationDelay`
- **Кашњења:** Подесива по мрежи (mainnet/testnet: 30 блокова ≈ 1 сат за додељивања, 720 блокова ≈ 1 дан за опозиве; regtest: 4 и 8)

### Валидација блока

- Неважеће додељивање/опозив → блок одбијен (неуспех консензуса)
- OP_RETURN излази аутоматски искључени из UTXO скупа (стандардно Bitcoin понашање)
- Обрада додељивања се дешава пре ажурирања UTXO у ConnectBlock

## Закључак

PoCX систем додељивања ковања како је имплементиран обезбеђује:

✅ **Једноставност:** Стандардне Bitcoin трансакције, без специјалних UTXO-а
✅ **Исплативост:** Без захтева за прашину, само накнаде за трансакцију
✅ **Безбедност реорга:** Свеобухватни подаци за поништавање враћају тачно стање
✅ **Атомска ажурирања:** Конзистентност базе података кроз LevelDB групе
✅ **Комплетна историја:** Потпуна ревизијска траг свих додељивања током времена
✅ **Чиста архитектура:** Минималне модификације Bitcoin Core, изолован PoCX код
✅ **Спремно за продукцију:** Потпуно имплементирано, тестирано и оперативно

### Квалитет имплементације

- **Организација кода:** Одлична - чисто раздвајање између Bitcoin Core и PoCX
- **Руковање грешкама:** Свеобухватна валидација консензуса
- **Документација:** Коментари кода и структура добро документовани
- **Тестирање:** Основна функционалност тестирана, интеграција верификована

### Валидиране кључне дизајнерске одлуке

1. ✅ Приступ искључиво на OP_RETURN (у односу на заснован на UTXO)
2. ✅ Одвојено складиштење у бази података (у односу на Coin extraData)
3. ✅ Праћење комплетне историје (у односу на само тренутно)
4. ✅ Власништво путем потписа (у односу на трошење UTXO-а)
5. ✅ Кашњења активације (спречава нападе реорганизације)

Систем успешно постиже све архитектонске циљеве са чистом, одрживом имплементацијом.

---

[← Претходно: Консензус и рударење](3-consensus-and-mining.md) | [📘 Садржај](index.md) | [Следеће: Синхронизација времена →](5-timing-security.md)
