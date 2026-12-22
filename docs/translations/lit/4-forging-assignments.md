[← Ankstesnis: Konsensusas ir kasimas](3-consensus-and-mining.md) | [📘 Turinys](index.md) | [Toliau: Laiko sinchronizacija →](5-timing-security.md)

---

# 4 skyrius: PoCX kalimo priskyrimo sistema

## Vykdomoji santrauka

Šis dokumentas aprašo **įgyvendintą** PoCX kalimo priskyrimo sistemą, naudojančią tik OP_RETURN architektūrą. Sistema įgalina grafiko savininkus deleguoti kalimo teises atskiram adresui per grandinėje esančias transakcijas su pilnu reorganizacijos saugumu ir atominėmis duomenų bazės operacijomis.

**Būsena:** ✅ Pilnai įgyvendinta ir veikianti

## Pagrindinio projektavimo filosofija

**Pagrindinis principas:** Priskyrimai yra leidimai, ne turtas

- Jokių specialių UTXO sekamai ar išleisti
- Priskyrimo būsena saugoma atskirai nuo UTXO rinkinio
- Nuosavybė įrodoma transakcijos parašu, ne UTXO išleidimu
- Pilnas istorijos sekimas išsamiam audito pėdsakui
- Atominiai duomenų bazės atnaujinimai per LevelDB paketų įrašus

## Transakcijos struktūra

### Priskyrimo transakcijos formatas

```
Įvestys:
  Bent viena įvestis turi išleisti grafiko adreso P2WPKH išvestį ir būti
  pasirašyta paprastu SIGHASH_ALL (įrodo nuosavybę + moka mokesčius).
  Piniginė šią įvestį deda pirmą; kitos įvestys gali padengti mokesčius.

Išvestys:
  [0]: OP_RETURN (POCX žymeklis + grafiko adresas + kalimo adresas)
       Formatas: OP_RETURN <0x2c> "POCX" <grafiko_adr_20> <kalimo_adr_20>
       Dydis: 46 baitai iš viso (1 baitas OP_RETURN + 1 baitas ilgis + 44 baitai duomenų)
       Reikšmė: 0 BTC (neišleidžiamas, nepridedamas į UTXO rinkinį)

  [1]: Grąža naudotojui (neprivaloma, standartinis P2WPKH)
```

**Įgyvendinimas:** `src/pocx/assignments/opcodes.cpp`

### Atšaukimo transakcijos formatas

```
Įvestys:
  Bent viena įvestis turi išleisti grafiko adreso P2WPKH išvestį ir būti
  pasirašyta paprastu SIGHASH_ALL (įrodo nuosavybę + moka mokesčius).
  Piniginė šią įvestį deda pirmą; kitos įvestys gali padengti mokesčius.

Išvestys:
  [0]: OP_RETURN (XCOP žymeklis + grafiko adresas)
       Formatas: OP_RETURN <0x18> "XCOP" <grafiko_adr_20>
       Dydis: 26 baitai iš viso (1 baitas OP_RETURN + 1 baitas ilgis + 24 baitai duomenų)
       Reikšmė: 0 BTC (neišleidžiamas, nepridedamas į UTXO rinkinį)

  [1]: Grąža naudotojui (neprivaloma, standartinis P2WPKH)
```

**Įgyvendinimas:** `src/pocx/assignments/opcodes.cpp`

### Žymekliai

- **Priskyrimo žymeklis:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Atšaukimo žymeklis:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Įgyvendinimas:** `src/pocx/assignments/opcodes.cpp`

### Pagrindinės transakcijos charakteristikos

- Standartinės Bitcoin transakcijos (jokių protokolo pakeitimų)
- OP_RETURN išvestys yra įrodytinai neišleidžiamos (niekada nepridedamos į UTXO rinkinį)
- Grafiko nuosavybė įrodoma SIGHASH_ALL parašu ant bet kurios įvesties, išleidžiančios iš grafiko adreso
- Maža kaina (~200 baitų, paprastai <0.0001 BTC mokestis)
- Piniginė automatiškai pasirenka didžiausią UTXO iš grafiko adreso nuosavybei įrodyti

## Duomenų bazės architektūra

### Saugojimo struktūra

Visi priskyrimo duomenys saugomi toje pačioje LevelDB duomenų bazėje kaip UTXO rinkinys (`chainstate/`), bet su atskirais raktų prefiksais:

```
chainstate/ LevelDB:
├─ UTXO rinkinys (Bitcoin Core standartinis)
│  └─ 'C' prefiksas: COutPoint → Coin
│
└─ Priskyrimo būsena (PoCX papildymai)
   └─ 'A' prefiksas: (grafiko_adresas, priskyrimo_aukštis, priskyrimo_txid) → ForgingAssignment
       └─ Pilna istorija: visi priskyrimai kiekvienam grafikui per laiką
```

**Įgyvendinimas:** `src/txdb.cpp`

### ForgingAssignment struktūra

```cpp
struct ForgingAssignment {
    // Tapatybė
    std::array<uint8_t, 20> plotAddress;      // Grafiko savininkas (20 baitų P2WPKH maiša)
    std::array<uint8_t, 20> forgingAddress;   // Kalimo teisių turėtojas (20 baitų P2WPKH maiša)

    // Priskyrimo gyvavimo ciklas
    uint256 assignment_txid;                   // Transakcija sukūrusi priskyrimą
    int assignment_height;                     // Bloko aukštis sukūrimo metu
    int assignment_effective_height;           // Kada tampa aktyvus (aukštis + atidėjimas)

    // Atšaukimo gyvavimo ciklas
    bool revoked;                              // Ar tai buvo atšaukta?
    uint256 revocation_txid;                   // Transakcija atšaukusi tai
    int revocation_height;                     // Bloko aukštis atšaukimo metu
    int revocation_effective_height;           // Kada atšaukimas įsigalioja (aukštis + atidėjimas)

    // Būsenos užklausų metodai
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Įgyvendinimas:** `src/coins.h`

### Priskyrimo būsenos

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Nėra priskyrimo
    ASSIGNING = 1,   // Priskyrimas sukurtas, laukia aktyvacijos atidėjimo
    ASSIGNED = 2,    // Priskyrimas aktyvus, kalimas leidžiamas
    REVOKING = 3,    // Atšaukta, bet vis dar aktyvus atidėjimo periodo metu
    REVOKED = 4      // Pilnai atšaukta, nebegalioja
};
```

**Įgyvendinimas:** `src/coins.h`

### Duomenų bazės raktai

```cpp
// Istorijos raktas: saugo pilną priskyrimo įrašą
// Rakto formatas: (prefiksas, grafiko_adresas, priskyrimo_aukštis, priskyrimo_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Grafiko adresas (20 baitų)
    int assignment_height;                // Aukštis rikiavimo optimizacijai
    uint256 assignment_txid;              // Transakcijos ID
};
```

**Įgyvendinimas:** `src/txdb.cpp`

### Istorijos sekimas

- Kiekvienas priskyrimas saugomas nuolat (niekada neištrinamas, nebent reorg)
- Keli priskyrimai kiekvienam grafikui sekami per laiką
- Įgalina pilną audito pėdsaką ir istorines būsenos užklausas
- Atšaukti priskyrimai lieka duomenų bazėje su `revoked=true`

## Bloko apdorojimas

### ConnectBlock integracija

Priskyrimo ir atšaukimo OP_RETURN apdorojami bloko prijungimo metu `validation.cpp`:

```cpp
// Vieta: Po scenarijaus validacijos, prieš UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Analizuoti OP_RETURN duomenis
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Patikrinti nuosavybę (tx turi būti pasirašytas grafiko savininko)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Patikrinti grafiko būseną (turi būti UNASSIGNED arba REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Ne daugiau kaip vienas priskyrimas vienam grafikui bloke
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Sukurti naują priskyrimą
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Saugoti atšaukimo duomenis
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Analizuoti OP_RETURN duomenis
            auto plot_addr = ParseRevocationOpReturn(output);

            // Patikrinti nuosavybę
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Gauti dabartinį priskyrimą - atšaukti galima tik ASSIGNED būsenoje
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Ne daugiau kaip vienas atšaukimas vienam grafikui bloke ir nė vieno
            // grafikui, priskirtam tame pačiame bloke
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Saugoti seną būseną atšaukimui
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Pažymėti kaip atšauktą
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

// UpdateCoins tęsiasi normaliai (automatiškai praleidžia OP_RETURN išvestis)
```

**Įgyvendinimas:** `src/validation.cpp:ConnectBlock()`

### Nuosavybės verifikacija

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Patikrinti, kad bent vienas įėjimas pasirašytas grafiko savininko paprastu SIGHASH_ALL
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
            // P2WPKH liudytojas yra <parašas> <pubkey>; paskutinis parašo
            // baitas yra maišos tipas. Patį parašą tikrina scenarijaus validacija.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Žymeklį autorizuoja tik paprastas `SIGHASH_ALL`: `NONE` ir `SINGLE` parašai neapima OP_RETURN išvesties, o `ALL|ANYONECANPAY` atmestas kaip sąmoningai griežtesnė taisyklė.

**Įgyvendinimas:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Aktyvacijos atidėjimai

Priskyrimai ir atšaukimai turi konfigūruojamus aktyvacijos atidėjimus, kad būtų išvengta reorg atakų:

```cpp
// Konsensuso parametrai (konfigūruojami kiekvienam tinklui)
// Pagrindinio/testinio tinklo reikšmės (2 minučių bloko laikas); regtest naudoja 4 ir 8
consensus.nForgingAssignmentDelay = 30;    // Priskyrimo aktyvacijos atidėjimas (~1 valanda)
consensus.nForgingRevocationDelay = 720;   // Atšaukimo aktyvacijos atidėjimas (~1 diena)
```

**Būsenos perėjimai:**
- Priskyrimas: `UNASSIGNED → ASSIGNING (atidėjimas) → ASSIGNED`
- Atšaukimas: `ASSIGNED → REVOKING (atidėjimas) → REVOKED`

**Įgyvendinimas:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Mempool validacija

Priskyrimo ir atšaukimo transakcijos validuojamos mempool priėmimo metu, kad būtų atmestos negaliojančios transakcijos prieš tinklo platinimą.

### Transakcijos lygio tikrinimai (CheckTransaction)

Atliekami `src/consensus/tx_check.cpp` be grandinės būsenos prieigos:

1. **Maksimaliai vienas POCX OP_RETURN:** Transakcija negali turėti kelių POCX/XCOP žymeklių

**Įgyvendinimas:** `src/consensus/tx_check.cpp`

### Mempool priėmimo tikrinimai (PreChecks)

Atliekami `src/validation.cpp` su pilna grandinės būsenos ir mempool prieiga:

#### Priskyrimo validacija

1. **Grafiko nuosavybė:** Transakcija turi būti pasirašyta grafiko savininko (paprastas SIGHASH_ALL)
2. **Grafiko būsena:** Grafikas turi būti UNASSIGNED (0) arba REVOKED (4)
3. **Mempool konfliktai:** Jokio kito priskyrimo šiam grafikui mempool (`assignment-conflict`), nebent ši transakcija jį pakeičia per RBF

#### Atšaukimo validacija

1. **Grafiko nuosavybė:** Transakcija turi būti pasirašyta grafiko savininko (paprastas SIGHASH_ALL)
2. **Aktyvus priskyrimas:** Grafikas turi būti ASSIGNED (2) būsenoje
3. **Mempool konfliktai:** Jokio kito atšaukimo šiam grafikui mempool (`revocation-conflict`), nebent ši transakcija jį pakeičia per RBF

Piniginės sukurtos priskyrimo ir atšaukimo transakcijos signalizuoja RBF, todėl įstrigusios transakcijos mokestį galima padidinti. Paketai tikrinami taip pat: dvi vieno paketo transakcijos negali būti skirtos tam pačiam grafikui (`package-assignment-conflict`).

**Įgyvendinimas:** `src/validation.cpp:PreChecks()`

### Šalinimas iš mempool

Prijungus bloką arba užbaigus reorganizaciją, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` pašalina priskyrimo ir atšaukimo transakcijas, kurių grafiko būsena kitame aukštyje jų nebeleidžia (pavyzdžiui, antrą priskyrimą grafikui, kuris ką tik buvo priskirtas bloke).

**Įgyvendinimas:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Validacijos srautas

```
Transakcijos transliacija
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Maks. vienas POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Patikrinti grafiko nuosavybę
  ✓ Patikrinti priskyrimo būseną
  ✓ Patikrinti mempool konfliktus
       ↓
   Galioja → Priimti į mempool
   Negalioja → Atmesti (neplatinti)
       ↓
Bloko kasimas
       ↓
ConnectBlock() [validation.cpp]
  ✓ Pakartotinai validuoti visus tikrinimus (gynyba gilyn)
  ✓ Pritaikyti būsenos pakeitimus
  ✓ Įrašyti atšaukimo informaciją
```

### Gynyba gilyn

Visi mempool validacijos tikrinimai pakartotinai vykdomi `ConnectBlock()` metu apsaugai nuo:
- Mempool apėjimo atakų
- Negaliojančių blokų iš kenkėjiškų kasėjų
- Ribinių atvejų reorg scenarijų metu

Bloko validacija lieka autoritetinga konsensusui.

## Atominiai duomenų bazės atnaujinimai

### Trijų sluoksnių architektūra

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Atminties podėlis)   │  ← Priskyrimo pakeitimai sekomi atmintyje
│   - Coins: cacheCoins                   │
│   - Assignments: pendingAssignments     │
│   - Nešvarumų sekimas: dirtyPlots       │
│   - Ištrynimai: deletedAssignments      │
│   - Atminties sekimas: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Duomenų bazės sluoksnis)│  ← Vienas atominis įrašas
│   - BatchWrite(): UTXOs + Priskyrimai   │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Disko saugykla)              │  ← ACID garantijos
│   - Atominė transakcija                 │
└─────────────────────────────────────────┘
```

### Išplovimo procesas

Kai `view.Flush()` iškviečiamas bloko prijungimo metu:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Surinkti visų nešvarių grafikų priskyrimo eilutes
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Vienas iškvietimas perduoda baziniam vaizdui coins, priskyrimų įrašus ir ištrynimo žymes (tombstones)
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // Nesėkmės atveju BatchWrite meta išimtį, todėl pasiekus šią vietą įrašas jau patvirtintas
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Įgyvendinimas:** `src/coins.cpp:Flush()`

### Duomenų bazės paketinis įrašymas

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Pažymėti perėjimo būseną
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Įrašyti visus coin pakeitimus (dideli išplovimai skaidomi į kelis paketus)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Pridėti priskyrimo pakeitimus į paskutinį paketą
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Pažymėti nuoseklią būseną
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. PATVIRTINIMAS (nesėkmės atveju meta išimtį)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // eilučių raktų (grafikas, aukštis, txid) aibė
{
    // Įrašyti istorijos eilutes, praleidžiant tas, kurios netrukus bus ištrintos
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Ištrinti ištrynimo žymėmis pažymėtas eilutes; kiekviena žymė nurodo savo fizinę eilutę
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Įgyvendinimas:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Atomiškumo garantijos

- Priskyrimų įrašymai ir ištrynimai patenka į paskutinį coins paketą ir patvirtinami atomiškai kartu su `DB_BEST_BLOCK` žymekliu
- Coins ir priskyrimai niekada neįrašomi atskiromis operacijomis
- Jei išplovimas nutraukiamas, Bitcoin Core `DB_HEAD_BLOCKS` gedimo atkūrimas pakartoja paveiktus blokus ir iš blokų duomenų atkuria tiek coins, tiek priskyrimus (`ApplyAssignmentEffectsForReplay` faile `src/pocx/assignments/replay.cpp`)

## Reorganizacijos tvarkymas

### Atšaukimo duomenų struktūra

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Priskyrimas buvo pridėtas (ištrinti atšaukiant)
        MODIFIED = 1,   // Priskyrimas buvo modifikuotas (atkurti atšaukiant)
        REVOKED = 2     // Priskyrimas buvo atšauktas (atšaukti atšaukimą)
    };

    UndoType type;
    ForgingAssignment assignment;  // Pilna būsena prieš pakeitimą
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO atšaukimo duomenys
    std::vector<ForgingUndo> vforgingundo;  // Priskyrimo atšaukimo duomenys
};
```

**Įgyvendinimas:** `src/undo.h`

### DisconnectBlock procesas

Kai blokas atjungiamas reorg metu:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... standartinis UTXO atjungimas ...

    // Skaityti atšaukimo duomenis iš disko
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Atšaukti priskyrimo pakeitimus (apdoroti atvirkštine tvarka)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Priskyrimas buvo pridėtas - pašalinti jį
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Priskyrimas buvo atšauktas - atkurti neatšauktą būseną
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Priskyrimas buvo modifikuotas - atkurti ankstesnę būseną
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Įgyvendinimas:** `src/validation.cpp:DisconnectBlock()`

### Podėlio valdymas reorg metu

```cpp
class CCoinsViewCache {
private:
    // Priskyrimo podėliai
    mutable PendingAssignmentsMap pendingAssignments;      // grafikas → laukiančios priskyrimo eilutės
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Sekti modifikuotus grafikus
    mutable DeletedAssignmentsSet deletedAssignments;      // Ištrynimo žymės: eilutės (grafikas, aukštis, txid), kurios bus ištrintos išplovimo metu
    mutable size_t cachedAssignmentsUsage{0};              // Atminties sekimas

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Panaikinti tos pačios fizinės eilutės ištrynimo žymę (tx iš naujo įtraukta tame pačiame aukštyje)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Pašalinti eilutę iš pendingAssignments, jei ji ten yra
        // 2. Kiekvieną jau išplautą eilutę su šiuo txid pažymėti ištrynimo žyme pagal jos fizinį raktą
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Įrašyti įspėjimą į žurnalą, jei priskyrimas nerastas nė vienoje vietoje
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Vietoje pakeisti esamą laukiančią šio txid eilutę (išlaikoma viena
        // eilutė kiekvienam grafikui ir txid); pridėti tik tada, jei tokios nėra
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Įgyvendinimas:** `src/coins.cpp`

## RPC sąsaja

### Mazgo komandos (piniginė nereikalinga)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Grąžina patvirtintą priskyrimo būseną grafiko adresui - dabartinėje viršūnėje arba neprivalomame aukštyje `height`:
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

- Atšauktam priskyrimui papildomai pateikiami `revocation_txid`, `revocation_height` ir `revocation_effective_height`
- Grafikui be priskyrimo grąžinama `has_assignment: false`, `state: "UNASSIGNED"` ir tuščias `forging_address`
- Kai `height` nenurodytas ir mempool yra nepatvirtintas šio grafiko priskyrimas arba atšaukimas, pridedamas `pending` objektas: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` tik priskyrimams). Visi kiti laukai ir toliau rodo patvirtintą būseną.

**Įgyvendinimas:** `src/pocx/rpc/assignments.cpp`

### Piniginės komandos (piniginė reikalinga)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Sukuria priskyrimo transakciją:
- Automatiškai pasirenka didžiausią UTXO iš grafiko adreso nuosavybei įrodyti
- Sukuria transakciją su OP_RETURN + grąžos išvestimi (grąža praleidžiama, jei ji būtų dulkės)
- Pasirašo grafiko savininko raktu
- Transliuoja į tinklą

Grąžina `txid`, `hex`, `plot_address` ir `forging_address`. Neprivalomas `fee_rate` nurodomas BTCX/kvB.

**Įgyvendinimas:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Sukuria atšaukimo transakciją:
- Automatiškai pasirenka didžiausią UTXO iš grafiko adreso nuosavybei įrodyti
- Sukuria transakciją su OP_RETURN + grąžos išvestimi (grąža praleidžiama, jei ji būtų dulkės)
- Pasirašo grafiko savininko raktu
- Transliuoja į tinklą

Grąžina `txid`, `hex` ir `plot_address`.

**Įgyvendinimas:** `src/pocx/rpc/assignments_wallet.cpp`

#### Atmestos transakcijos

Jei vietinis mempool transakcijos nepriima (pavyzdžiui, `plot-not-available-for-assignment`, `cannot-revoke-inactive` arba mempool konfliktas), abi komandos baigiasi klaida `RPC_TRANSACTION_REJECTED`, o piniginė transakcijos atsisako (abandon), todėl jos įvestis vėl galima išleisti ir vėliau ji nebepateikiama iš naujo. Su `-walletbroadcast=0` transakcija tik įrašoma piniginėje ir joks tikrinimas neatliekamas.

### Piniginės transakcijos kūrimas

Piniginės transakcijos kūrimo procesas:

```cpp
1. Analizuoti ir validuoti adresus (turi būti P2WPKH bech32)
2. Sukurti OP_RETURN išvestį
3. Nustatyti mokesčio tarifą; naudojamos tik patvirtintos monetos
4. Pradėti nuo didžiausio UTXO iš grafiko adreso (įrodo nuosavybę)
5. Pridėti kitas grafiko įvestis, tada kitas piniginės įvestis, kol mokestis padengtas
6. Pridėti grąžos išvestį arba apsieiti be grąžos, jei ji būtų dulkės
7. Pasirašyti vieną kartą su SIGHASH_ALL
8. RPC įrašo transakciją į piniginę ir ją transliuoja
```

**Pagrindinė įžvalga:** Piniginė turi išleisti iš grafiko adreso nuosavybei įrodyti, todėl automatiškai priverstinai pasirenka monetas iš to adreso.

**Įgyvendinimas:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Failų struktūra

### Pagrindiniai įgyvendinimo failai

```
src/
├── coins.h                        # ForgingAssignment struktūra, CCoinsViewCache metodai [710 eilučių]
├── coins.cpp                      # Podėlio valdymas, paketiniai įrašai [603 eilutės]
│
├── txdb.h                         # CCoinsViewDB priskyrimo metodai [90 eilučių]
├── txdb.cpp                       # Duomenų bazės skaitymas/rašymas [349 eilutės]
│
├── undo.h                         # ForgingUndo struktūra reorganizacijoms
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock integracija
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN formatas, analizė, verifikacija
    │   ├── opcodes.cpp            # [259 eilutės] Žymeklių apibrėžimai, OP_RETURN ops, nuosavybės tikrinimas
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState pagalbininkai
    │   ├── assignment_state.cpp   # Priskyrimo būsenos užklausų funkcijos
    │   ├── replay.h               # Priskyrimo efektų reorganizacija/pakartojimas
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (reorganizacijos kelias)
    │   ├── transactions.h         # Piniginės transakcijos kūrimo API
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Mazgo RPC komandos (be piniginės)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # Piniginės RPC komandos
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPC
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis bazinis tikslas, suspaudimo grafikas
```

> **Pastaba:** Priskyrimo atidėjimo konstantos `nForgingAssignmentDelay` / `nForgingRevocationDelay` yra Bitcoin Core `Consensus::Params` struktūroje (`src/consensus/params.h`) ir nustatomos pagal tinklą faile `src/kernel/chainparams.cpp` — ne `pocx/consensus/params.h`.

## Našumo charakteristikos

### Duomenų bazės operacijos

- **Gauti dabartinį priskyrimą:** O(n) - nuskaityti visus priskyrimus grafiko adresui rasti naujausią
- **Gauti priskyrimo istoriją:** O(n) - iteruoti visus priskyrimus grafikui
- **Sukurti priskyrimą:** O(1) - vienas įterpimas
- **Atšaukti priskyrimą:** O(1) - vienas atnaujinimas
- **Reorg (kiekvienam priskyrimui):** O(1) - tiesioginis atšaukimo duomenų taikymas

Kur n = priskyrimų skaičius grafikui (paprastai mažas, < 10)

### Atminties naudojimas

- **Kiekvienam priskyrimui:** ~160 baitų (ForgingAssignment struktūra)
- **Podėlio pridėtiniai kaštai:** Maišos žemėlapio pridėtiniai kaštai nešvarumo sekimui
- **Tipinis blokas:** <10 priskyrimų = <2 KB atminties

### Disko naudojimas

- **Kiekvienam priskyrimui:** ~200 baitų diske (su LevelDB pridėtiniais kaštais)
- **10000 priskyrimų:** ~2 MB disko vietos
- **Nereikšminga palyginti su UTXO rinkiniu:** <0.001% tipinio chainstate

## Dabartiniai apribojimai ir ateities darbai

### Priskyrimo istorijos valymas

**Dabartinis:** Visi priskyrimai saugomi neribotą laiką

**Poveikis:** ~200 baitų kiekvienam priskyrimui amžinai

**Ateitis:** Neprivalomas pilnai atšauktų priskyrimų, senesnių nei N blokų, valymas

**Pastaba:** Mažai tikėtina, kad reikės - net 1 milijonas priskyrimų = 200 MB

## Testavimo būsena

### Įgyvendinti testai

✅ OP_RETURN analizė ir validacija
✅ Nuosavybės verifikacija
✅ ConnectBlock priskyrimo kūrimas
✅ ConnectBlock atšaukimas
✅ DisconnectBlock reorg tvarkymas
✅ Duomenų bazės skaitymo/rašymo operacijos
✅ Būsenos perėjimai (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ RPC komandos (get_assignment, create_assignment, revoke_assignment)
✅ Piniginės transakcijos kūrimas

### Testų aprėpties sritys

- Vienetiniai testai: `src/pocx/test/pocx_*_tests.cpp`
- Integraciniai testai: `test/pocx/functional/feature_pocx_*.py`

## Konsensuso taisyklės

### Priskyrimo kūrimo taisyklės

1. **Nuosavybė:** Transakcija turi būti pasirašyta grafiko savininko (P2WPKH įvestis iš grafiko adreso, paprastas SIGHASH_ALL)
2. **Būsena:** Grafikas turi būti UNASSIGNED arba REVOKED būsenoje
3. **Formatas:** Galiojantis OP_RETURN su POCX žymekliu + 2x 20 baitų adresai
4. **Unikalumas:** Vienas aktyvus priskyrimas kiekvienam grafikui vienu metu ir ne daugiau kaip vienas priskyrimas vienam grafikui bloke

### Atšaukimo taisyklės

1. **Nuosavybė:** Transakcija turi būti pasirašyta grafiko savininko (P2WPKH įvestis iš grafiko adreso, paprastas SIGHASH_ALL)
2. **Būsena:** Grafikas turi būti ASSIGNED būsenoje (ne ASSIGNING, REVOKING ar REVOKED)
3. **Formatas:** Galiojantis OP_RETURN su XCOP žymekliu + 20 baitų adresas
4. **Unikalumas:** Ne daugiau kaip vienas atšaukimas vienam grafikui bloke ir nė vieno grafikui, priskirtam tame pačiame bloke

### Aktyvacijos taisyklės

- **Priskyrimo aktyvacija:** `priskyrimo_aukštis + nForgingAssignmentDelay`
- **Atšaukimo aktyvacija:** `atšaukimo_aukštis + nForgingRevocationDelay`
- **Atidėjimai:** Konfigūruojami kiekvienam tinklui (pagrindinis/testinis tinklas: 30 blokų ≈ 1 valanda priskyrimams, 720 blokų ≈ 1 diena atšaukimams; regtest: 4 ir 8)

### Bloko validacija

- Negaliojantis priskyrimas/atšaukimas → blokas atmestas (konsensuso nesėkmė)
- OP_RETURN išvestys automatiškai neįtraukiamos į UTXO rinkinį (standartinis Bitcoin elgesys)
- Priskyrimo apdorojimas vyksta prieš UTXO atnaujinimus ConnectBlock

## Išvada

PoCX kalimo priskyrimo sistema, kaip įgyvendinta, teikia:

✅ **Paprastumas:** Standartinės Bitcoin transakcijos, jokių specialių UTXO
✅ **Ekonomiškumas:** Jokio dulkių reikalavimo, tik transakcijų mokesčiai
✅ **Reorg saugumas:** Išsamūs atšaukimo duomenys atkuria teisingą būseną
✅ **Atominiai atnaujinimai:** Duomenų bazės nuoseklumas per LevelDB paketus
✅ **Pilna istorija:** Išsamus visų priskyrimų audito pėdsakas per laiką
✅ **Švari architektūra:** Minimalūs Bitcoin Core pakeitimai, izoliuotas PoCX kodas
✅ **Gamybos paruošta:** Pilnai įgyvendinta, testuota ir veikianti

### Įgyvendinimo kokybė

- **Kodo organizacija:** Puiki - aiškus atskyrimas tarp Bitcoin Core ir PoCX
- **Klaidų tvarkymas:** Išsami konsensuso validacija
- **Dokumentacija:** Kodo komentarai ir struktūra gerai dokumentuota
- **Testavimas:** Pagrindinė funkcionalumas testuotas, integracija patikrinta

### Pagrindiniai projektavimo sprendimai patvirtinti

1. ✅ Tik OP_RETURN metodas (vs UTXO pagrįstas)
2. ✅ Atskira duomenų bazės saugykla (vs Coin extraData)
3. ✅ Pilnas istorijos sekimas (vs tik dabartinis)
4. ✅ Nuosavybė parašu (vs UTXO išleidimu)
5. ✅ Aktyvacijos atidėjimai (apsauga nuo reorg atakų)

Sistema sėkmingai pasiekia visus architektūrinius tikslus su švariu, prižiūrimu įgyvendinimu.

---

[← Ankstesnis: Konsensusas ir kasimas](3-consensus-and-mining.md) | [📘 Turinys](index.md) | [Toliau: Laiko sinchronizacija →](5-timing-security.md)
