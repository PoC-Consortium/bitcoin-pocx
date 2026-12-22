[← Poprzedni: Konsensus i wydobycie](3-consensus-and-mining.md) | [Spis treści](index.md) | [Dalej: Synchronizacja czasu →](5-timing-security.md)

---

# Rozdział 4: System przydziału kucia PoCX

## Streszczenie wykonawcze

Ten dokument opisuje **zaimplementowany** system przydziału kucia PoCX wykorzystujący architekturę opartą wyłącznie na OP_RETURN. System umożliwia właścicielom plotów delegowanie praw kucia na oddzielne adresy poprzez transakcje on-chain, z pełnym bezpieczeństwem wobec reorganizacji i atomowymi operacjami bazodanowymi.

**Status:** W pełni zaimplementowany i działający

## Podstawowa filozofia projektowa

**Kluczowa zasada:** Przydziały są uprawnieniami, nie aktywami

- Brak specjalnych UTXO do śledzenia lub wydawania
- Stan przydziału przechowywany oddzielnie od zbioru UTXO
- Własność udowadniana przez sygnaturę transakcji, nie przez wydawanie UTXO
- Pełne śledzenie historii dla kompletnej ścieżki audytu
- Atomowe aktualizacje bazy danych poprzez zapisy wsadowe LevelDB

## Struktura transakcji

### Format transakcji przydziału

```
Wejścia:
  Co najmniej jedno wejście musi wydawać wyjście P2WPKH adresu plotu,
  podpisane zwykłym SIGHASH_ALL (dowodzi własności + płaci opłaty).
  Portfel umieszcza to wejście jako pierwsze; kolejne wejścia mogą pokrywać opłaty.

Wyjścia:
  [0]: OP_RETURN (znacznik POCX + adres plotu + adres kucia)
       Format: OP_RETURN <0x2c> "POCX" <adres_plotu_20> <adres_kucia_20>
       Rozmiar: 46 bajtów łącznie (1 bajt OP_RETURN + 1 bajt długość + 44 bajty dane)
       Wartość: 0 BTC (niewydawalne, niedodawane do zbioru UTXO)

  [1]: Reszta zwracana użytkownikowi (opcjonalne, standardowe P2WPKH)
```

**Implementacja:** `src/pocx/assignments/opcodes.cpp`

### Format transakcji cofnięcia

```
Wejścia:
  Co najmniej jedno wejście musi wydawać wyjście P2WPKH adresu plotu,
  podpisane zwykłym SIGHASH_ALL (dowodzi własności + płaci opłaty).
  Portfel umieszcza to wejście jako pierwsze; kolejne wejścia mogą pokrywać opłaty.

Wyjścia:
  [0]: OP_RETURN (znacznik XCOP + adres plotu)
       Format: OP_RETURN <0x18> "XCOP" <adres_plotu_20>
       Rozmiar: 26 bajtów łącznie (1 bajt OP_RETURN + 1 bajt długość + 24 bajty dane)
       Wartość: 0 BTC (niewydawalne, niedodawane do zbioru UTXO)

  [1]: Reszta zwracana użytkownikowi (opcjonalne, standardowe P2WPKH)
```

**Implementacja:** `src/pocx/assignments/opcodes.cpp`

### Znaczniki

- **Znacznik przydziału:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Znacznik cofnięcia:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Implementacja:** `src/pocx/assignments/opcodes.cpp`

### Kluczowe cechy transakcji

- Standardowe transakcje Bitcoina (brak zmian protokołu)
- Wyjścia OP_RETURN są niewydawalne z definicji (nigdy niedodawane do zbioru UTXO)
- Własność plotu udowodniona przez sygnaturę SIGHASH_ALL na dowolnym wejściu wydającym z adresu plotu
- Niski koszt (~200 bajtów, typowo <0.0001 BTC opłaty)
- Portfel automatycznie wybiera największe UTXO z adresu plotu, aby udowodnić własność

## Architektura bazy danych

### Struktura przechowywania

Wszystkie dane przydziałów są przechowywane w tej samej bazie danych LevelDB co zbiór UTXO (`chainstate/`), ale z oddzielnymi prefiksami kluczy:

```
chainstate/ LevelDB:
├─ Zbiór UTXO (standard Bitcoin Core)
│  └─ Prefiks 'C': COutPoint → Coin
│
└─ Stan przydziałów (dodatki PoCX)
   └─ Prefiks 'A': (adres_plotu, wysokość_przydziału, txid_przydziału) → ForgingAssignment
       └─ Pełna historia: wszystkie przydziały na plot w czasie
```

**Implementacja:** `src/txdb.cpp`

### Struktura ForgingAssignment

```cpp
struct ForgingAssignment {
    // Tożsamość
    std::array<uint8_t, 20> plotAddress;      // Właściciel plotu (20-bajtowy hash P2WPKH)
    std::array<uint8_t, 20> forgingAddress;   // Posiadacz praw kucia (20-bajtowy hash P2WPKH)

    // Cykl życia przydziału
    uint256 assignment_txid;                   // Transakcja tworząca przydział
    int assignment_height;                     // Wysokość bloku utworzenia
    int assignment_effective_height;           // Kiedy staje się aktywny (height + delay)

    // Cykl życia cofnięcia
    bool revoked;                              // Czy został cofnięty?
    uint256 revocation_txid;                   // Transakcja cofająca
    int revocation_height;                     // Wysokość bloku cofnięcia
    int revocation_effective_height;           // Kiedy cofnięcie wchodzi w życie (height + delay)

    // Metody zapytań o stan
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Implementacja:** `src/coins.h`

### Stany przydziałów

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Brak przydziału
    ASSIGNING = 1,   // Przydział utworzony, czeka na opóźnienie aktywacji
    ASSIGNED = 2,    // Przydział aktywny, kucie dozwolone
    REVOKING = 3,    // Cofnięty, ale nadal aktywny podczas okresu opóźnienia
    REVOKED = 4      // W pełni cofnięty, nieaktywny
};
```

**Implementacja:** `src/coins.h`

### Klucze bazy danych

```cpp
// Klucz historii: przechowuje pełny rekord przydziału
// Format klucza: (prefiks, adresPlotu, wysokość_przydziału, txid_przydziału)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Adres plotu (20 bajtów)
    int assignment_height;                // Wysokość do optymalizacji sortowania
    uint256 assignment_txid;              // ID transakcji
};
```

**Implementacja:** `src/txdb.cpp`

### Śledzenie historii

- Każdy przydział przechowywany trwale (nigdy nieusuwany chyba że reorg)
- Wiele przydziałów na plot śledzonych w czasie
- Umożliwia pełną ścieżkę audytu i zapytania o stan historyczny
- Cofnięte przydziały pozostają w bazie z `revoked=true`

## Przetwarzanie bloków

### Integracja ConnectBlock

OP_RETURN przydziałów i cofnięć są przetwarzane podczas łączenia bloku w `validation.cpp`:

```cpp
// Lokalizacja: Po walidacji skryptu, przed UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Parsuj dane OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Zweryfikuj własność (tx musi być podpisane przez właściciela plotu)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Sprawdź stan plotu (musi być UNASSIGNED lub REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Najwyżej jeden przydział na plot na blok
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Utwórz nowy przydział
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Zapisz dane cofania
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Parsuj dane OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Zweryfikuj własność
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Pobierz aktualny przydział — musi być w stanie ASSIGNED, aby odwołać
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Najwyżej jedno cofnięcie na plot na blok i żadnego dla
            // plotu przydzielonego w tym samym bloku
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Zapisz stary stan do cofania
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Oznacz jako cofnięty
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

// UpdateCoins kontynuuje normalnie (automatycznie pomija wyjścia OP_RETURN)
```

**Implementacja:** `src/validation.cpp:ConnectBlock()`

### Weryfikacja własności

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Sprawdź czy co najmniej jedno wejście jest podpisane przez właściciela plotu zwykłym SIGHASH_ALL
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
            // Witness P2WPKH to <signature> <pubkey>; ostatni bajt sygnatury
            // to typ hasha. Samą sygnaturę sprawdza walidacja skryptu.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Tylko zwykły `SIGHASH_ALL` autoryzuje znacznik: `NONE` i `SINGLE` nie zobowiązują się do wyjścia OP_RETURN, a `ALL|ANYONECANPAY` jest wykluczony jako celowo surowsza reguła.

**Implementacja:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Opóźnienia aktywacji

Przydziały i cofnięcia mają konfigurowalne opóźnienia aktywacji, aby zapobiec atakom reorganizacyjnym:

```cpp
// Parametry konsensusu (konfigurowalne na sieć)
// Wartości mainnet/testnet (2-minutowy czas bloku); regtest używa 4 i 8
consensus.nForgingAssignmentDelay = 30;    // Opóźnienie aktywacji przydziału (~1 godzina)
consensus.nForgingRevocationDelay = 720;   // Opóźnienie aktywacji cofnięcia (~1 dzień)
```

**Przejścia stanów:**
- Przydział: `UNASSIGNED → ASSIGNING (opóźnienie) → ASSIGNED`
- Cofnięcie: `ASSIGNED → REVOKING (opóźnienie) → REVOKED`

**Implementacja:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Walidacja mempoola

Transakcje przydziałów i cofnięć są walidowane przy akceptacji do mempoola, aby odrzucić nieprawidłowe transakcje przed propagacją sieciową.

### Sprawdzenia na poziomie transakcji (CheckTransaction)

Wykonywane w `src/consensus/tx_check.cpp` bez dostępu do stanu łańcucha:

1. **Maksymalnie jeden OP_RETURN POCX:** Transakcja nie może zawierać wielu znaczników POCX/XCOP

**Implementacja:** `src/consensus/tx_check.cpp`

### Sprawdzenia akceptacji mempoola (PreChecks)

Wykonywane w `src/validation.cpp` z pełnym dostępem do stanu łańcucha i mempoola:

#### Walidacja przydziału

1. **Własność plotu:** Transakcja musi być podpisana przez właściciela plotu (zwykły SIGHASH_ALL)
2. **Stan plotu:** Plot musi być UNASSIGNED (0) lub REVOKED (4)
3. **Konflikty mempoola:** Brak innego przydziału dla tego plotu w mempoolu (`assignment-conflict`), chyba że ta transakcja zastępuje go przez RBF

#### Walidacja cofnięcia

1. **Własność plotu:** Transakcja musi być podpisana przez właściciela plotu (zwykły SIGHASH_ALL)
2. **Aktywny przydział:** Plot musi być tylko w stanie ASSIGNED (2)
3. **Konflikty mempoola:** Brak innego cofnięcia dla tego plotu w mempoolu (`revocation-conflict`), chyba że ta transakcja zastępuje je przez RBF

Transakcje przydziału i cofnięcia zbudowane przez portfel sygnalizują RBF, więc zablokowaną transakcję można przyspieszyć, podnosząc opłatę. Pakiety są sprawdzane w ten sam sposób: dwie transakcje w jednym pakiecie nie mogą dotyczyć tego samego plotu (`package-assignment-conflict`).

**Implementacja:** `src/validation.cpp:PreChecks()`

### Usuwanie z mempoola

Po połączeniu bloku lub zakończeniu reorganizacji `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` usuwa z mempoola transakcje przydziału i cofnięcia, na które stan plotu nie pozwala już przy następnej wysokości (na przykład drugi przydział dla plotu, który właśnie został przydzielony w bloku).

**Implementacja:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Przepływ walidacji

```
Rozgłoszenie transakcji
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Maksymalnie jeden OP_RETURN POCX
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Weryfikacja własności plotu
  ✓ Sprawdzenie stanu przydziału
  ✓ Sprawdzenie konfliktów mempoola
       ↓
   Prawidłowy → Akceptuj do mempoola
   Nieprawidłowy → Odrzuć (nie propaguj)
       ↓
Wydobycie bloku
       ↓
ConnectBlock() [validation.cpp]
  ✓ Ponowna walidacja wszystkich sprawdzeń (obrona w głąb)
  ✓ Zastosuj zmiany stanu
  ✓ Zapisz informacje cofania
```

### Obrona w głąb

Wszystkie sprawdzenia walidacji mempoola są ponownie wykonywane podczas `ConnectBlock()`, aby chronić przed:
- Atakami omijającymi mempool
- Nieprawidłowymi blokami od złośliwych górników
- Przypadkami brzegowymi podczas scenariuszy reorganizacji

Walidacja bloku pozostaje autorytatywna dla konsensusu.

## Atomowe aktualizacje bazy danych

### Architektura trójwarstwowa

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (pamięć podręczna)    │  ← Zmiany przydziałów śledzone w pamięci
│   - Monety: cacheCoins                  │
│   - Przydziały: pendingAssignments      │
│   - Śledzenie zmian: dirtyPlots         │
│   - Usunięcia: deletedAssignments       │
│   - Śledzenie pamięci: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (warstwa bazy danych)    │  ← Pojedynczy atomowy zapis
│   - BatchWrite(): UTXOs + Przydziały    │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (pamięć dyskowa)              │  ← Gwarancje ACID
│   - Transakcja atomowa                  │
└─────────────────────────────────────────┘
```

### Proces Flush

Gdy `view.Flush()` jest wywoływane podczas łączenia bloku:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Zbierz wiersze przydziałów wszystkich brudnych plotów
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Jedno wywołanie przekazuje monety, zapisy przydziałów i nagrobki do widoku bazowego
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite rzuca wyjątek przy niepowodzeniu, więc dotarcie tutaj oznacza, że zapis został zatwierdzony
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Implementacja:** `src/coins.cpp:Flush()`

### Zapis wsadowy do bazy

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Oznacz stan przejściowy
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Zapisz wszystkie zmiany monet (duże flushe są dzielone na kilka wsadów)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Dodaj zmiany przydziałów do końcowego wsadu
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Oznacz spójny stan
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (rzuca wyjątek przy niepowodzeniu)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // zbiór kluczy wierszy (plot, height, txid)
{
    // Zapisz wiersze historii, pomijając wiersze, które zaraz zostaną usunięte
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Usuń wiersze oznaczone nagrobkami; każdy nagrobek wskazuje swój fizyczny wiersz
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Implementacja:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Gwarancje atomowości

- Zapisy i usunięcia przydziałów trafiają do końcowego wsadu monet i są zatwierdzane atomowo razem ze znacznikiem `DB_BEST_BLOCK`
- Monety i przydziały nigdy nie są zapisywane w oddzielnych operacjach
- Jeśli flush zostanie przerwany, odzyskiwanie po awarii Bitcoin Core oparte na `DB_HEAD_BLOCKS` odtwarza dotknięte bloki, odbudowując zarówno monety, jak i przydziały z danych bloków (`ApplyAssignmentEffectsForReplay` w `src/pocx/assignments/replay.cpp`)

## Obsługa reorganizacji

### Struktura danych cofania

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Przydział został dodany (usuń przy cofnięciu)
        MODIFIED = 1,   // Przydział został zmodyfikowany (przywróć przy cofnięciu)
        REVOKED = 2     // Przydział został cofnięty (od-cofnij przy cofnięciu)
    };

    UndoType type;
    ForgingAssignment assignment;  // Pełny stan przed zmianą
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Dane cofania UTXO
    std::vector<ForgingUndo> vforgingundo;  // Dane cofania przydziałów
};
```

**Implementacja:** `src/undo.h`

### Proces DisconnectBlock

Gdy blok jest odłączany podczas reorganizacji:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... standardowe odłączanie UTXO ...

    // Przeczytaj dane cofania z dysku
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Cofnij zmiany przydziałów (przetwarzaj w odwrotnej kolejności)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Przydział został dodany - usuń go
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Przydział został cofnięty - przywróć stan niecofnięty
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Przydział został zmodyfikowany - przywróć poprzedni stan
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Implementacja:** `src/validation.cpp:DisconnectBlock()`

### Zarządzanie cache podczas reorganizacji

```cpp
class CCoinsViewCache {
private:
    // Cache przydziałów
    mutable PendingAssignmentsMap pendingAssignments;      // plot → oczekujące wiersze przydziałów
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Śledź zmodyfikowane ploty
    mutable DeletedAssignmentsSet deletedAssignments;      // Nagrobki: wiersze (plot, height, txid) do usunięcia przy flushu
    mutable size_t cachedAssignmentsUsage{0};              // Śledzenie pamięci

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Anuluj nagrobek dla tego samego fizycznego wiersza (tx ponownie wydobyta na tej samej wysokości)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Usuń wiersz z pendingAssignments, jeśli jest obecny
        // 2. Oznacz nagrobkiem każdy zapisany na dysk wiersz z tym txid, według jego fizycznego klucza
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Zaloguj ostrzeżenie, jeśli przydziału nie znaleziono w żadnym z tych miejsc
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Zastąp w miejscu istniejący oczekujący wiersz dla tego txid (zachowuje jeden
        // wiersz na plot i txid); dopisz tylko wtedy, gdy takiego nie ma
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Implementacja:** `src/coins.cpp`

## Interfejs RPC

### Polecenia węzła (nie wymagają portfela)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Zwraca potwierdzony status przydziału dla adresu plotu, przy bieżącej końcówce łańcucha lub przy opcjonalnej wysokości `height`:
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

- Cofnięty przydział zgłasza dodatkowo `revocation_txid`, `revocation_height` i `revocation_effective_height`
- Plot bez przydziału zwraca `has_assignment: false`, `state: "UNASSIGNED"` i puste `forging_address`
- Gdy `height` jest pominięte, a mempool zawiera niepotwierdzony przydział lub cofnięcie dla tego plotu, dodawany jest obiekt `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` tylko dla przydziałów). Wszystkie pozostałe pola nadal przedstawiają stan potwierdzony.

**Implementacja:** `src/pocx/rpc/assignments.cpp`

### Polecenia portfela (wymagają portfela)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Tworzy transakcję przydziału:
- Automatycznie wybiera największe UTXO z adresu plotu do udowodnienia własności
- Buduje transakcję z wyjściem OP_RETURN + reszta (reszta jest pomijana, jeśli byłaby kurzem)
- Podpisuje kluczem właściciela plotu
- Rozgłasza do sieci

Zwraca `txid`, `hex`, `plot_address` i `forging_address`. Opcjonalny `fee_rate` jest podawany w BTCX/kvB.

**Implementacja:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Tworzy transakcję cofnięcia:
- Automatycznie wybiera największe UTXO z adresu plotu do udowodnienia własności
- Buduje transakcję z wyjściem OP_RETURN + reszta (reszta jest pomijana, jeśli byłaby kurzem)
- Podpisuje kluczem właściciela plotu
- Rozgłasza do sieci

Zwraca `txid`, `hex` i `plot_address`.

**Implementacja:** `src/pocx/rpc/assignments_wallet.cpp`

#### Odrzucone transakcje

Jeśli lokalny mempool nie zaakceptuje transakcji (na przykład `plot-not-available-for-assignment`, `cannot-revoke-inactive` lub konflikt w mempoolu), oba polecenia kończą się błędem `RPC_TRANSACTION_REJECTED`, a portfel porzuca transakcję, dzięki czemu jej wejścia są znów wydawalne i nie jest ona później zgłaszana ponownie. Przy `-walletbroadcast=0` transakcja jest jedynie zapisywana w portfelu i żadne sprawdzenie nie jest wykonywane.

### Tworzenie transakcji przez portfel

Proces tworzenia transakcji przez portfel:

```cpp
1. Parsuj i waliduj adresy (muszą być P2WPKH bech32)
2. Zbuduj wyjście OP_RETURN
3. Ustal stawkę opłaty; używane są tylko potwierdzone monety
4. Zacznij od największego UTXO z adresu plotu (dowodzi własności)
5. Dodawaj kolejne wejścia z adresu plotu, a potem inne wejścia portfela, aż opłata zostanie pokryta
6. Dodaj wyjście reszty albo zrezygnuj z reszty, jeśli byłaby kurzem
7. Podpisz jednokrotnie z SIGHASH_ALL
8. RPC zatwierdza i rozgłasza transakcję
```

**Kluczowy wniosek:** Portfel musi wydać z adresu plotu, aby udowodnić własność, więc automatycznie wymusza wybór monet z tego adresu.

**Implementacja:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Struktura plików

### Główne pliki implementacji

```
src/
├── coins.h                        # Struktura ForgingAssignment, metody CCoinsViewCache [710 linii]
├── coins.cpp                      # Zarządzanie cache, zapisy wsadowe [603 linie]
│
├── txdb.h                         # Metody CCoinsViewDB dla przydziałów [90 linii]
├── txdb.cpp                       # Odczyt/zapis bazy danych [349 linii]
│
├── undo.h                         # Struktura ForgingUndo dla reorgów
│
├── validation.cpp                 # Integracja ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Format OP_RETURN, parsowanie, weryfikacja
    │   ├── opcodes.cpp            # [259 linii] Definicje znaczników, operacje OP_RETURN, sprawdzenie własności
    │   ├── assignment_state.h     # Helpery GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Funkcje zapytań o stan przydziału
    │   ├── replay.h               # Reorg/odtwarzanie efektów przydziałów
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (ścieżka reorg)
    │   ├── transactions.h         # API tworzenia transakcji portfela
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Polecenia RPC węzła (bez portfela)
    │   ├── assignments.cpp        # RPC get_assignment, list_assignments
    │   ├── assignments_wallet.h   # Polecenia RPC portfela
    │   └── assignments_wallet.cpp # RPC create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis base target, harmonogram kompresji
```

> **Uwaga:** Stałe opóźnień przydziałów `nForgingAssignmentDelay` / `nForgingRevocationDelay` znajdują się w `Consensus::Params` Bitcoin Core (`src/consensus/params.h`) i są ustawiane per sieć w `src/kernel/chainparams.cpp` — nie w `pocx/consensus/params.h`.

## Charakterystyki wydajności

### Operacje bazodanowe

- **Pobierz aktualny przydział:** O(n) - przeskanuj wszystkie przydziały dla adresu plotu, aby znaleźć najnowszy
- **Pobierz historię przydziałów:** O(n) - iteruj wszystkie przydziały dla plotu
- **Utwórz przydział:** O(1) - pojedyncza wstawka
- **Cofnij przydział:** O(1) - pojedyncza aktualizacja
- **Reorg (na przydział):** O(1) - bezpośrednie zastosowanie danych cofania

Gdzie n = liczba przydziałów dla plotu (typowo mała, < 10)

### Użycie pamięci

- **Na przydział:** ~160 bajtów (struktura ForgingAssignment)
- **Narzut cache:** Narzut mapy hash dla śledzenia zmian
- **Typowy blok:** <10 przydziałów = <2 KB pamięci

### Użycie dysku

- **Na przydział:** ~200 bajtów na dysku (z narzutem LevelDB)
- **10000 przydziałów:** ~2 MB przestrzeni dyskowej
- **Zaniedbywalny w porównaniu ze zbiorem UTXO:** <0.001% typowego chainstate

## Aktualne ograniczenia i przyszłe prace

### Przycinanie historii przydziałów

**Aktualnie:** Wszystkie przydziały przechowywane w nieskończoność

**Wpływ:** ~200 bajtów na przydział na zawsze

**Przyszłość:** Opcjonalne przycinanie w pełni cofniętych przydziałów starszych niż N bloków

**Uwaga:** Mało prawdopodobne, że będzie potrzebne — nawet 1 milion przydziałów = 200 MB

## Status testów

### Zaimplementowane testy

- Parsowanie i walidacja OP_RETURN
- Weryfikacja własności
- Tworzenie przydziału w ConnectBlock
- Cofnięcie w ConnectBlock
- Obsługa reorgów w DisconnectBlock
- Operacje odczytu/zapisu bazy danych
- Przejścia stanów (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
- Polecenia RPC (get_assignment, create_assignment, revoke_assignment)
- Tworzenie transakcji przez portfel

### Obszary pokrycia testami

- Testy jednostkowe: `src/pocx/test/pocx_*_tests.cpp`
- Testy integracyjne: `test/pocx/functional/feature_pocx_*.py`

## Reguły konsensusu

### Reguły tworzenia przydziału

1. **Własność:** Transakcja musi być podpisana przez właściciela plotu (wejście P2WPKH z adresu plotu, zwykły SIGHASH_ALL)
2. **Stan:** Plot musi być w stanie UNASSIGNED lub REVOKED
3. **Format:** Prawidłowy OP_RETURN ze znacznikiem POCX + 2× 20-bajtowe adresy
4. **Unikalność:** Jeden aktywny przydział na plot w danym momencie i najwyżej jeden przydział na plot na blok

### Reguły cofnięcia

1. **Własność:** Transakcja musi być podpisana przez właściciela plotu (wejście P2WPKH z adresu plotu, zwykły SIGHASH_ALL)
2. **Stan:** Plot musi być w stanie ASSIGNED (nie ASSIGNING, REVOKING ani REVOKED)
3. **Format:** Prawidłowy OP_RETURN ze znacznikiem XCOP + 20-bajtowy adres
4. **Unikalność:** Najwyżej jedno cofnięcie na plot na blok i żadnego dla plotu przydzielonego w tym samym bloku

### Reguły aktywacji

- **Aktywacja przydziału:** `assignment_height + nForgingAssignmentDelay`
- **Aktywacja cofnięcia:** `revocation_height + nForgingRevocationDelay`
- **Opóźnienia:** Konfigurowalne na sieć (mainnet/testnet: 30 bloków ≈ 1 godzina dla przydziałów, 720 bloków ≈ 1 dzień dla cofnięć; regtest: 4 i 8)

### Walidacja bloku

- Nieprawidłowy przydział/cofnięcie → blok odrzucony (niepowodzenie konsensusu)
- Wyjścia OP_RETURN automatycznie wyłączone ze zbioru UTXO (standardowe zachowanie Bitcoina)
- Przetwarzanie przydziałów następuje przed aktualizacjami UTXO w ConnectBlock

## Podsumowanie

Zaimplementowany system przydziału kucia PoCX zapewnia:

- **Prostota:** Standardowe transakcje Bitcoina, brak specjalnych UTXO
- **Ekonomiczność:** Brak wymagania kurzu, tylko opłaty transakcyjne
- **Bezpieczeństwo reorgów:** Kompleksowe dane cofania przywracają poprawny stan
- **Atomowe aktualizacje:** Spójność bazy danych poprzez wsady LevelDB
- **Pełna historia:** Kompletna ścieżka audytu wszystkich przydziałów w czasie
- **Czysta architektura:** Minimalne modyfikacje Bitcoin Core, izolowany kod PoCX
- **Gotowość produkcyjna:** W pełni zaimplementowany, przetestowany i działający

### Jakość implementacji

- **Organizacja kodu:** Doskonała - czyste rozdzielenie między Bitcoin Core a PoCX
- **Obsługa błędów:** Kompleksowa walidacja konsensusu
- **Dokumentacja:** Komentarze w kodzie i struktura dobrze udokumentowane
- **Testowanie:** Główna funkcjonalność przetestowana, integracja zweryfikowana

### Zatwierdzone kluczowe decyzje projektowe

1. Podejście oparte wyłącznie na OP_RETURN (vs. oparte na UTXO)
2. Oddzielne przechowywanie w bazie danych (vs. Coin extraData)
3. Pełne śledzenie historii (vs. tylko aktualny stan)
4. Własność przez sygnaturę (vs. wydawanie UTXO)
5. Opóźnienia aktywacji (zapobiega atakom reorganizacyjnym)

System skutecznie osiąga wszystkie cele architektoniczne z czystą, łatwą w utrzymaniu implementacją.

---

[← Poprzedni: Konsensus i wydobycie](3-consensus-and-mining.md) | [Spis treści](index.md) | [Dalej: Synchronizacja czasu →](5-timing-security.md)
