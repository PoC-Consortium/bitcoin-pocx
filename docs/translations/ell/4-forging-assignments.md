[← Προηγούμενο: Συναίνεση και Εξόρυξη](3-consensus-and-mining.md) | [Πίνακας Περιεχομένων](index.md) | [Επόμενο: Χρονικός Συγχρονισμός →](5-timing-security.md)

---

# Κεφάλαιο 4: Σύστημα Ανάθεσης Σφυρηλάτησης PoCX

## Εκτελεστική Περίληψη

Αυτό το έγγραφο περιγράφει το **υλοποιημένο** σύστημα ανάθεσης σφυρηλάτησης PoCX χρησιμοποιώντας αρχιτεκτονική αποκλειστικά με OP_RETURN. Το σύστημα επιτρέπει στους ιδιοκτήτες plot να αναθέτουν δικαιώματα σφυρηλάτησης σε ξεχωριστές διευθύνσεις μέσω on-chain συναλλαγών, με πλήρη ασφάλεια reorg και ατομικές λειτουργίες βάσης δεδομένων.

**Κατάσταση:** Πλήρως Υλοποιημένο και Λειτουργικό

## Βασική Φιλοσοφία Σχεδιασμού

**Βασική Αρχή:** Οι αναθέσεις είναι άδειες, όχι περιουσιακά στοιχεία

- Χωρίς ειδικά UTXOs για παρακολούθηση ή δαπάνη
- Η κατάσταση ανάθεσης αποθηκεύεται ξεχωριστά από το σύνολο UTXO
- Η ιδιοκτησία αποδεικνύεται από την υπογραφή συναλλαγής, όχι από δαπάνη UTXO
- Πλήρης παρακολούθηση ιστορικού για πλήρες ίχνος ελέγχου
- Ατομικές ενημερώσεις βάσης δεδομένων μέσω batch writes LevelDB

## Δομή Συναλλαγής

### Μορφή Συναλλαγής Ανάθεσης

```
Είσοδοι:
  Τουλάχιστον μία είσοδος πρέπει να δαπανά μια έξοδο P2WPKH της διεύθυνσης plot,
  υπογεγραμμένη με απλό SIGHASH_ALL (αποδεικνύει ιδιοκτησία + πληρώνει τέλη).
  Το πορτοφόλι τοποθετεί αυτή την είσοδο πρώτη· πρόσθετες είσοδοι μπορούν να καλύψουν τα τέλη.

Έξοδοι:
  [0]: OP_RETURN (δείκτης POCX + διεύθυνση plot + διεύθυνση forge)
       Μορφή: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Μέγεθος: 46 bytes συνολικά (1 byte OP_RETURN + 1 byte μήκος + 44 bytes δεδομένα)
       Αξία: 0 BTC (μη-δαπανήσιμο, δεν προστίθεται στο σύνολο UTXO)

  [1]: Ρέστα πίσω στον χρήστη (προαιρετικά, τυπικό P2WPKH)
```

**Υλοποίηση:** `src/pocx/assignments/opcodes.cpp`

### Μορφή Συναλλαγής Ανάκλησης

```
Είσοδοι:
  Τουλάχιστον μία είσοδος πρέπει να δαπανά μια έξοδο P2WPKH της διεύθυνσης plot,
  υπογεγραμμένη με απλό SIGHASH_ALL (αποδεικνύει ιδιοκτησία + πληρώνει τέλη).
  Το πορτοφόλι τοποθετεί αυτή την είσοδο πρώτη· πρόσθετες είσοδοι μπορούν να καλύψουν τα τέλη.

Έξοδοι:
  [0]: OP_RETURN (δείκτης XCOP + διεύθυνση plot)
       Μορφή: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Μέγεθος: 26 bytes συνολικά (1 byte OP_RETURN + 1 byte μήκος + 24 bytes δεδομένα)
       Αξία: 0 BTC (μη-δαπανήσιμο, δεν προστίθεται στο σύνολο UTXO)

  [1]: Ρέστα πίσω στον χρήστη (προαιρετικά, τυπικό P2WPKH)
```

**Υλοποίηση:** `src/pocx/assignments/opcodes.cpp`

### Δείκτες

- **Δείκτης Ανάθεσης:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Δείκτης Ανάκλησης:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Υλοποίηση:** `src/pocx/assignments/opcodes.cpp`

### Βασικά Χαρακτηριστικά Συναλλαγής

- Τυπικές συναλλαγές Bitcoin (χωρίς αλλαγές πρωτοκόλλου)
- Οι έξοδοι OP_RETURN είναι αποδεδειγμένα μη-δαπανήσιμες (δεν προστίθενται ποτέ στο σύνολο UTXO)
- Η ιδιοκτησία plot αποδεικνύεται από υπογραφή SIGHASH_ALL σε οποιαδήποτε είσοδο που δαπανά από τη διεύθυνση plot
- Χαμηλό κόστος (~200 bytes, τυπικά <0.0001 BTC τέλος)
- Το πορτοφόλι επιλέγει αυτόματα το μεγαλύτερο UTXO από τη διεύθυνση plot για απόδειξη ιδιοκτησίας

## Αρχιτεκτονική Βάσης Δεδομένων

### Δομή Αποθήκευσης

Όλα τα δεδομένα ανάθεσης αποθηκεύονται στην ίδια βάση δεδομένων LevelDB με το σύνολο UTXO (`chainstate/`), αλλά με ξεχωριστά προθέματα κλειδιών:

```
chainstate/ LevelDB:
├─ Σύνολο UTXO (τυπικό Bitcoin Core)
│  └─ Πρόθεμα 'C': COutPoint → Coin
│
└─ Κατάσταση Ανάθεσης (προσθήκες PoCX)
   └─ Πρόθεμα 'A': (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Πλήρες ιστορικό: όλες οι αναθέσεις ανά plot με την πάροδο του χρόνου
```

**Υλοποίηση:** `src/txdb.cpp`

### Δομή ForgingAssignment

```cpp
struct ForgingAssignment {
    // Ταυτότητα
    std::array<uint8_t, 20> plotAddress;      // Ιδιοκτήτης plot (20-byte P2WPKH hash)
    std::array<uint8_t, 20> forgingAddress;   // Κάτοχος δικαιωμάτων σφυρηλάτησης (20-byte P2WPKH hash)

    // Κύκλος ζωής ανάθεσης
    uint256 assignment_txid;                   // Συναλλαγή που δημιούργησε την ανάθεση
    int assignment_height;                     // Ύψος block δημιουργίας
    int assignment_effective_height;           // Πότε γίνεται ενεργή (ύψος + καθυστέρηση)

    // Κύκλος ζωής ανάκλησης
    bool revoked;                              // Έχει ανακληθεί αυτή;
    uint256 revocation_txid;                   // Συναλλαγή που την ανακάλεσε
    int revocation_height;                     // Ύψος block ανάκλησης
    int revocation_effective_height;           // Πότε η ανάκληση είναι ενεργή (ύψος + καθυστέρηση)

    // Μέθοδοι ερωτήματος κατάστασης
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Υλοποίηση:** `src/coins.h`

### Καταστάσεις Ανάθεσης

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Δεν υπάρχει ανάθεση
    ASSIGNING = 1,   // Δημιουργήθηκε ανάθεση, αναμονή για καθυστέρηση ενεργοποίησης
    ASSIGNED = 2,    // Ανάθεση ενεργή, επιτρέπεται σφυρηλάτηση
    REVOKING = 3,    // Ανακλήθηκε, αλλά ακόμα ενεργή κατά τη διάρκεια της περιόδου καθυστέρησης
    REVOKED = 4      // Πλήρως ανακλημένη, δεν είναι πλέον ενεργή
};
```

**Υλοποίηση:** `src/coins.h`

### Κλειδιά Βάσης Δεδομένων

```cpp
// Κλειδί ιστορικού: αποθηκεύει πλήρη εγγραφή ανάθεσης
// Μορφή κλειδιού: (πρόθεμα, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Διεύθυνση plot (20 bytes)
    int assignment_height;                // Ύψος για βελτιστοποίηση ταξινόμησης
    uint256 assignment_txid;              // ID συναλλαγής
};
```

**Υλοποίηση:** `src/txdb.cpp`

### Παρακολούθηση Ιστορικού

- Κάθε ανάθεση αποθηκεύεται μόνιμα (δεν διαγράφεται ποτέ εκτός reorg)
- Παρακολούθηση πολλαπλών αναθέσεων ανά plot με την πάροδο του χρόνου
- Επιτρέπει πλήρες ίχνος ελέγχου και ιστορικά ερωτήματα κατάστασης
- Οι ανακλημένες αναθέσεις παραμένουν στη βάση δεδομένων με `revoked=true`

## Επεξεργασία Block

### Ενσωμάτωση ConnectBlock

Τα OP_RETURNs ανάθεσης και ανάκλησης επεξεργάζονται κατά τη σύνδεση block στο `validation.cpp`:

```cpp
// Τοποθεσία: Μετά την επικύρωση script, πριν το UpdateCoins
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Ανάλυση δεδομένων OP_RETURN
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Επαλήθευση ιδιοκτησίας (η tx πρέπει να είναι υπογεγραμμένη από ιδιοκτήτη plot)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Έλεγχος κατάστασης plot (πρέπει να είναι UNASSIGNED ή REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Το πολύ μία ανάθεση ανά plot ανά block
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Δημιουργία νέας ανάθεσης
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Αποθήκευση δεδομένων αναίρεσης
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Ανάλυση δεδομένων OP_RETURN
            auto plot_addr = ParseRevocationOpReturn(output);

            // Επαλήθευση ιδιοκτησίας
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Λήψη τρέχουσας ανάθεσης - πρέπει να είναι σε κατάσταση ASSIGNED για ανάκληση
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Το πολύ μία ανάκληση ανά plot ανά block, και καμία για
            // plot που ανατέθηκε στο ίδιο block
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Αποθήκευση παλιάς κατάστασης για αναίρεση
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Σήμανση ως ανακλημένη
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

// Το UpdateCoins προχωρά κανονικά (παρακάμπτει αυτόματα τις εξόδους OP_RETURN)
```

**Υλοποίηση:** `src/validation.cpp:ConnectBlock()`

### Επαλήθευση Ιδιοκτησίας

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Έλεγχος ότι τουλάχιστον μία είσοδος είναι υπογεγραμμένη από ιδιοκτήτη plot με απλό SIGHASH_ALL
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
            // Το witness P2WPKH είναι <signature> <pubkey>· το τελευταίο byte της
            // υπογραφής είναι ο τύπος hash. Την ίδια την υπογραφή την ελέγχει η επικύρωση script.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Μόνο το απλό `SIGHASH_ALL` εξουσιοδοτεί τον δείκτη: τα `NONE` και `SINGLE` δεν δεσμεύονται στην έξοδο OP_RETURN, ενώ το `ALL|ANYONECANPAY` αποκλείεται ως σκόπιμα αυστηρότερος κανόνας.

**Υλοποίηση:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Καθυστερήσεις Ενεργοποίησης

Οι αναθέσεις και ανακλήσεις έχουν διαμορφώσιμες καθυστερήσεις ενεργοποίησης για αποτροπή επιθέσεων reorg:

```cpp
// Παράμετροι συναίνεσης (διαμορφώσιμες ανά δίκτυο)
// Τιμές mainnet/testnet (χρόνος block 2 λεπτών)· το regtest χρησιμοποιεί 4 και 8
consensus.nForgingAssignmentDelay = 30;    // Καθυστέρηση ενεργοποίησης ανάθεσης (~1 ώρα)
consensus.nForgingRevocationDelay = 720;   // Καθυστέρηση ενεργοποίησης ανάκλησης (~1 ημέρα)
```

**Μεταβάσεις Κατάστασης:**
- Ανάθεση: `UNASSIGNED → ASSIGNING (καθυστέρηση) → ASSIGNED`
- Ανάκληση: `ASSIGNED → REVOKING (καθυστέρηση) → REVOKED`

**Υλοποίηση:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Επικύρωση Mempool

Οι συναλλαγές ανάθεσης και ανάκλησης επικυρώνονται κατά την αποδοχή στο mempool για απόρριψη μη έγκυρων συναλλαγών πριν τη διάδοση δικτύου.

### Έλεγχοι Επιπέδου Συναλλαγής (CheckTransaction)

Εκτελούνται στο `src/consensus/tx_check.cpp` χωρίς πρόσβαση στην κατάσταση αλυσίδας:

1. **Μέγιστα Ένα POCX OP_RETURN:** Η συναλλαγή δεν μπορεί να περιέχει πολλαπλούς δείκτες POCX/XCOP

**Υλοποίηση:** `src/consensus/tx_check.cpp`

### Έλεγχοι Αποδοχής Mempool (PreChecks)

Εκτελούνται στο `src/validation.cpp` με πλήρη πρόσβαση σε κατάσταση αλυσίδας και mempool:

#### Επικύρωση Ανάθεσης

1. **Ιδιοκτησία Plot:** Η συναλλαγή πρέπει να είναι υπογεγραμμένη από ιδιοκτήτη plot (απλό SIGHASH_ALL)
2. **Κατάσταση Plot:** Το plot πρέπει να είναι UNASSIGNED (0) ή REVOKED (4)
3. **Συγκρούσεις Mempool:** Καμία άλλη ανάθεση για αυτό το plot στο mempool (`assignment-conflict`), εκτός αν αυτή η συναλλαγή την αντικαθιστά μέσω RBF

#### Επικύρωση Ανάκλησης

1. **Ιδιοκτησία Plot:** Η συναλλαγή πρέπει να είναι υπογεγραμμένη από ιδιοκτήτη plot (απλό SIGHASH_ALL)
2. **Ενεργή Ανάθεση:** Το plot πρέπει να είναι σε κατάσταση ASSIGNED (2) μόνο
3. **Συγκρούσεις Mempool:** Καμία άλλη ανάκληση για αυτό το plot στο mempool (`revocation-conflict`), εκτός αν αυτή η συναλλαγή την αντικαθιστά μέσω RBF

Οι συναλλαγές ανάθεσης και ανάκλησης που κατασκευάζει το πορτοφόλι σηματοδοτούν RBF, ώστε σε μια κολλημένη συναλλαγή να μπορεί να αυξηθεί το τέλος (fee bump). Τα packages ελέγχονται με τον ίδιο τρόπο: δύο συναλλαγές στο ίδιο package δεν επιτρέπεται να στοχεύουν το ίδιο plot (`package-assignment-conflict`).

**Υλοποίηση:** `src/validation.cpp:PreChecks()`

### Εκκαθάριση Mempool

Αφού συνδεθεί ένα block ή ολοκληρωθεί ένα reorg, το `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` αφαιρεί από το mempool τις συναλλαγές ανάθεσης και ανάκλησης τις οποίες η κατάσταση του plot τους δεν επιτρέπει πλέον στο επόμενο ύψος (για παράδειγμα, μια δεύτερη ανάθεση για ένα plot που μόλις ανατέθηκε στο block).

**Υλοποίηση:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Ροή Επικύρωσης

```
Μετάδοση Συναλλαγής
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Μέγιστα ένα POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Επαλήθευση ιδιοκτησίας plot
  ✓ Έλεγχος κατάστασης ανάθεσης
  ✓ Έλεγχος συγκρούσεων mempool
       ↓
   Έγκυρο → Αποδοχή στο Mempool
   Μη Έγκυρο → Απόρριψη (χωρίς διάδοση)
       ↓
Εξόρυξη Block
       ↓
ConnectBlock() [validation.cpp]
  ✓ Επανεπικύρωση όλων των ελέγχων (άμυνα σε βάθος)
  ✓ Εφαρμογή αλλαγών κατάστασης
  ✓ Καταγραφή πληροφοριών αναίρεσης
```

### Άμυνα σε Βάθος

Όλοι οι έλεγχοι επικύρωσης mempool επανεκτελούνται κατά τη διάρκεια του `ConnectBlock()` για προστασία έναντι:
- Επιθέσεων παράκαμψης mempool
- Μη έγκυρων blocks από κακόβουλους εξορύκτες
- Ακραίων περιπτώσεων κατά τη διάρκεια σεναρίων reorg

Η επικύρωση block παραμένει αυθεντική για τη συναίνεση.

## Ατομικές Ενημερώσεις Βάσης Δεδομένων

### Αρχιτεκτονική Τριών Επιπέδων

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (Μνήμη Cache)         │  ← Αλλαγές αναθέσεων παρακολουθούνται στη μνήμη
│   - Coins: cacheCoins                   │
│   - Αναθέσεις: pendingAssignments       │
│   - Παρακολούθηση dirty: dirtyPlots     │
│   - Διαγραφές: deletedAssignments       │
│   - Παρακολούθηση μνήμης: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (Επίπεδο Βάσης Δεδομένων)│  ← Μοναδική ατομική εγγραφή
│   - BatchWrite(): UTXOs + Αναθέσεις     │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (Αποθήκευση Δίσκου)           │  ← Εγγυήσεις ACID
│   - Ατομική συναλλαγή                   │
└─────────────────────────────────────────┘
```

### Διαδικασία Flush

Όταν καλείται `view.Flush()` κατά τη σύνδεση block:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Συλλογή των γραμμών ανάθεσης όλων των dirty plots
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Μία κλήση παραδίδει coins, εγγραφές αναθέσεων και tombstones στο base view
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // Το BatchWrite κάνει throw σε αποτυχία, άρα αν φτάσουμε εδώ η εγγραφή έχει δεσμευτεί
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Υλοποίηση:** `src/coins.cpp:Flush()`

### Batch Write Βάσης Δεδομένων

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Σήμανση κατάστασης μετάβασης
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Εγγραφή όλων των αλλαγών coin (τα μεγάλα flushes χωρίζονται σε περισσότερα batches)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Προσθήκη των αλλαγών ανάθεσης στο τελικό batch
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Σήμανση συνεπούς κατάστασης
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. ΔΕΣΜΕΥΣΗ (κάνει throw σε αποτυχία)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // σύνολο κλειδιών γραμμής (plot, height, txid)
{
    // Εγγραφή γραμμών ιστορικού, παραλείποντας όσες πρόκειται να διαγραφούν
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Διαγραφή των γραμμών με tombstone· κάθε tombstone κατονομάζει τη φυσική του γραμμή
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Υλοποίηση:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Εγγυήσεις Ατομικότητας

- Οι εγγραφές και οι διαγραφές αναθέσεων μπαίνουν στο τελικό batch των coins και δεσμεύονται ατομικά μαζί με τον δείκτη `DB_BEST_BLOCK`
- Τα coins και οι αναθέσεις δεν γράφονται ποτέ σε ξεχωριστές λειτουργίες
- Αν ένα flush διακοπεί, η ανάκαμψη από κατάρρευση `DB_HEAD_BLOCKS` του Bitcoin Core επαναλαμβάνει τα επηρεαζόμενα blocks, ανακατασκευάζοντας τόσο τα coins όσο και τις αναθέσεις από τα δεδομένα των blocks (`ApplyAssignmentEffectsForReplay` στο `src/pocx/assignments/replay.cpp`)

## Χειρισμός Reorg

### Δομή Δεδομένων Αναίρεσης

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Προστέθηκε ανάθεση (διαγραφή κατά την αναίρεση)
        MODIFIED = 1,   // Τροποποιήθηκε ανάθεση (επαναφορά κατά την αναίρεση)
        REVOKED = 2     // Ανακλήθηκε ανάθεση (αφαίρεση ανάκλησης κατά την αναίρεση)
    };

    UndoType type;
    ForgingAssignment assignment;  // Πλήρης κατάσταση πριν την αλλαγή
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // Δεδομένα αναίρεσης UTXO
    std::vector<ForgingUndo> vforgingundo;  // Δεδομένα αναίρεσης ανάθεσης
};
```

**Υλοποίηση:** `src/undo.h`

### Διαδικασία DisconnectBlock

Όταν ένα block αποσυνδέεται κατά τη διάρκεια ενός reorg:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... τυπική αποσύνδεση UTXO ...

    // Ανάγνωση δεδομένων αναίρεσης από δίσκο
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Αναίρεση αλλαγών ανάθεσης (επεξεργασία σε αντίστροφη σειρά)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Προστέθηκε ανάθεση - αφαίρεσή της
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Ανακλήθηκε ανάθεση - επαναφορά μη-ανακλημένης κατάστασης
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Τροποποιήθηκε ανάθεση - επαναφορά προηγούμενης κατάστασης
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Υλοποίηση:** `src/validation.cpp:DisconnectBlock()`

### Διαχείριση Cache Κατά τη Διάρκεια Reorg

```cpp
class CCoinsViewCache {
private:
    // Caches ανάθεσης
    mutable PendingAssignmentsMap pendingAssignments;      // plot → εκκρεμείς γραμμές ανάθεσης
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Παρακολούθηση τροποποιημένων plots
    mutable DeletedAssignmentsSet deletedAssignments;      // Tombstones: γραμμές (plot, height, txid) προς διαγραφή στο flush
    mutable size_t cachedAssignmentsUsage{0};              // Παρακολούθηση μνήμης

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Ακύρωση tombstone για την ίδια φυσική γραμμή (tx που εξορύχθηκε ξανά στο ίδιο ύψος)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Αφαίρεση της γραμμής από το pendingAssignments, αν υπάρχει
        // 2. Tombstone για κάθε ήδη γραμμένη στη βάση (flushed) γραμμή με αυτό το txid, βάσει του φυσικού της κλειδιού
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Καταγραφή προειδοποίησης αν η ανάθεση δεν βρέθηκε σε κανένα από τα δύο
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Αντικατάσταση επί τόπου μιας υπάρχουσας εκκρεμούς γραμμής για αυτό το txid
        // (διατηρεί μία γραμμή ανά plot και txid)· προσθήκη μόνο αν δεν υπάρχει καμία
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Υλοποίηση:** `src/coins.cpp`

## Διεπαφή RPC

### Εντολές Κόμβου (Δεν Απαιτείται Πορτοφόλι)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Επιστρέφει την επιβεβαιωμένη κατάσταση ανάθεσης για μια διεύθυνση plot, στο τρέχον tip ή στο προαιρετικό `height`:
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

- Μια ανακλημένη ανάθεση αναφέρει επιπλέον τα `revocation_txid`, `revocation_height` και `revocation_effective_height`
- Ένα plot χωρίς ανάθεση επιστρέφει `has_assignment: false`, `state: "UNASSIGNED"` και κενό `forging_address`
- Όταν το `height` παραλείπεται και το mempool περιέχει μια ανεπιβεβαίωτη ανάθεση ή ανάκληση για το plot, προστίθεται ένα αντικείμενο `pending`: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` μόνο για αναθέσεις). Όλα τα υπόλοιπα πεδία εξακολουθούν να δείχνουν την επιβεβαιωμένη κατάσταση.

**Υλοποίηση:** `src/pocx/rpc/assignments.cpp`

### Εντολές Πορτοφολιού (Απαιτείται Πορτοφόλι)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Δημιουργεί συναλλαγή ανάθεσης:
- Επιλέγει αυτόματα το μεγαλύτερο UTXO από τη διεύθυνση plot για απόδειξη ιδιοκτησίας
- Κατασκευάζει συναλλαγή με OP_RETURN + έξοδο ρέστων (τα ρέστα παραλείπονται αν θα ήταν dust)
- Υπογράφει με το κλειδί του ιδιοκτήτη plot
- Μεταδίδει στο δίκτυο

Επιστρέφει `txid`, `hex`, `plot_address` και `forging_address`. Το προαιρετικό `fee_rate` εκφράζεται σε BTCX/kvB.

**Υλοποίηση:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Δημιουργεί συναλλαγή ανάκλησης:
- Επιλέγει αυτόματα το μεγαλύτερο UTXO από τη διεύθυνση plot για απόδειξη ιδιοκτησίας
- Κατασκευάζει συναλλαγή με OP_RETURN + έξοδο ρέστων (τα ρέστα παραλείπονται αν θα ήταν dust)
- Υπογράφει με το κλειδί του ιδιοκτήτη plot
- Μεταδίδει στο δίκτυο

Επιστρέφει `txid`, `hex` και `plot_address`.

**Υλοποίηση:** `src/pocx/rpc/assignments_wallet.cpp`

#### Απορριφθείσες Συναλλαγές

Αν το τοπικό mempool δεν αποδεχτεί τη συναλλαγή (για παράδειγμα `plot-not-available-for-assignment`, `cannot-revoke-inactive` ή σύγκρουση mempool), και οι δύο εντολές αποτυγχάνουν με `RPC_TRANSACTION_REJECTED` και το πορτοφόλι εγκαταλείπει τη συναλλαγή, ώστε οι είσοδοί της να είναι ξανά δαπανήσιμες και να μην υποβληθεί εκ νέου αργότερα. Με `-walletbroadcast=0` η συναλλαγή απλώς καταγράφεται στο πορτοφόλι και δεν γίνεται κανένας έλεγχος.

### Δημιουργία Συναλλαγής Πορτοφολιού

Η διαδικασία δημιουργίας συναλλαγής πορτοφολιού:

```cpp
1. Ανάλυση και επικύρωση διευθύνσεων (πρέπει να είναι P2WPKH bech32)
2. Κατασκευή της εξόδου OP_RETURN
3. Προσδιορισμός του fee rate· χρησιμοποιούνται μόνο επιβεβαιωμένα coins
4. Εκκίνηση με το μεγαλύτερο UTXO από τη διεύθυνση plot (αποδεικνύει ιδιοκτησία)
5. Προσθήκη επιπλέον εισόδων του plot και κατόπιν άλλων εισόδων του πορτοφολιού, μέχρι να καλυφθεί το τέλος
6. Προσθήκη εξόδου ρέστων, ή χωρίς ρέστα αν αυτά θα ήταν dust
7. Μία υπογραφή με SIGHASH_ALL
8. Το RPC δεσμεύει και μεταδίδει τη συναλλαγή
```

**Βασική γνώση:** Το πορτοφόλι πρέπει να δαπανήσει από τη διεύθυνση plot για απόδειξη ιδιοκτησίας, οπότε αναγκάζει αυτόματα την επιλογή coin από αυτή τη διεύθυνση.

**Υλοποίηση:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Δομή Αρχείων

### Αρχεία Βασικής Υλοποίησης

```
src/
├── coins.h                        # Δομή ForgingAssignment, μέθοδοι CCoinsViewCache [710 γραμμές]
├── coins.cpp                      # Διαχείριση cache, batch writes [603 γραμμές]
│
├── txdb.h                         # Μέθοδοι ανάθεσης CCoinsViewDB [90 γραμμές]
├── txdb.cpp                       # Ανάγνωση/εγγραφή βάσης δεδομένων [349 γραμμές]
│
├── undo.h                         # Δομή ForgingUndo για reorgs
│
├── validation.cpp                 # Ενσωμάτωση ConnectBlock/DisconnectBlock
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # Μορφή OP_RETURN, ανάλυση, επαλήθευση
    │   ├── opcodes.cpp            # [259 γραμμές] Ορισμοί δεικτών, λειτουργίες OP_RETURN, έλεγχος ιδιοκτησίας
    │   ├── assignment_state.h     # Βοηθοί GetEffectiveSigner, GetAssignmentState
    │   ├── assignment_state.cpp   # Συναρτήσεις ερωτήματος κατάστασης ανάθεσης
    │   ├── replay.h               # Reorg/επανάληψη εφέ ανάθεσης
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (διαδρομή reorg)
    │   ├── transactions.h         # API δημιουργίας συναλλαγής πορτοφολιού
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Εντολές RPC κόμβου (χωρίς πορτοφόλι)
    │   ├── assignments.cpp        # RPCs get_assignment, list_assignments
    │   ├── assignments_wallet.h   # Εντολές RPC πορτοφολιού
    │   └── assignments_wallet.cpp # RPCs create_assignment, revoke_assignment
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, base target genesis, πρόγραμμα συμπίεσης
```

> **Σημείωση:** Οι σταθερές καθυστέρησης ανάθεσης `nForgingAssignmentDelay` / `nForgingRevocationDelay` βρίσκονται στο `Consensus::Params` του Bitcoin Core (`src/consensus/params.h`) και ορίζονται ανά δίκτυο στο `src/kernel/chainparams.cpp` — όχι στο `pocx/consensus/params.h`.

## Χαρακτηριστικά Επιδόσεων

### Λειτουργίες Βάσης Δεδομένων

- **Λήψη τρέχουσας ανάθεσης:** O(n) - σάρωση όλων των αναθέσεων για διεύθυνση plot για εύρεση της πιο πρόσφατης
- **Λήψη ιστορικού ανάθεσης:** O(n) - επανάληψη όλων των αναθέσεων για plot
- **Δημιουργία ανάθεσης:** O(1) - μοναδική εισαγωγή
- **Ανάκληση ανάθεσης:** O(1) - μοναδική ενημέρωση
- **Reorg (ανά ανάθεση):** O(1) - άμεση εφαρμογή δεδομένων αναίρεσης

Όπου n = αριθμός αναθέσεων για ένα plot (τυπικά μικρός, < 10)

### Χρήση Μνήμης

- **Ανά ανάθεση:** ~160 bytes (δομή ForgingAssignment)
- **Overhead cache:** Overhead hash map για παρακολούθηση dirty
- **Τυπικό block:** <10 αναθέσεις = <2 KB μνήμη

### Χρήση Δίσκου

- **Ανά ανάθεση:** ~200 bytes στο δίσκο (με overhead LevelDB)
- **10000 αναθέσεις:** ~2 MB χώρος δίσκου
- **Αμελητέο σε σύγκριση με σύνολο UTXO:** <0.001% τυπικού chainstate

## Τρέχοντες Περιορισμοί και Μελλοντική Εργασία

### Περικοπή Ιστορικού Ανάθεσης

**Τρέχουσα:** Όλες οι αναθέσεις αποθηκεύονται επ' αόριστον

**Επίπτωση:** ~200 bytes ανά ανάθεση για πάντα

**Μέλλον:** Προαιρετική περικοπή πλήρως ανακλημένων αναθέσεων παλαιότερων από N blocks

**Σημείωση:** Απίθανο να χρειαστεί - ακόμα 1 εκατομμύριο αναθέσεις = 200 MB

## Κατάσταση Δοκιμών

### Υλοποιημένες Δοκιμές

Ανάλυση και επικύρωση OP_RETURN
Επαλήθευση ιδιοκτησίας
Δημιουργία ανάθεσης ConnectBlock
Ανάκληση ConnectBlock
Χειρισμός reorg DisconnectBlock
Λειτουργίες ανάγνωσης/εγγραφής βάσης δεδομένων
Μεταβάσεις κατάστασης (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
Εντολές RPC (get_assignment, create_assignment, revoke_assignment)
Δημιουργία συναλλαγής πορτοφολιού

### Περιοχές Κάλυψης Δοκιμών

- Unit tests: `src/pocx/test/pocx_*_tests.cpp`
- Integration tests: `test/pocx/functional/feature_pocx_*.py`

## Κανόνες Συναίνεσης

### Κανόνες Δημιουργίας Ανάθεσης

1. **Ιδιοκτησία:** Η συναλλαγή πρέπει να είναι υπογεγραμμένη από ιδιοκτήτη plot (είσοδος P2WPKH από τη διεύθυνση plot, απλό SIGHASH_ALL)
2. **Κατάσταση:** Το plot πρέπει να είναι σε κατάσταση UNASSIGNED ή REVOKED
3. **Μορφή:** Έγκυρο OP_RETURN με δείκτη POCX + 2x διευθύνσεις 20-byte
4. **Μοναδικότητα:** Μία ενεργή ανάθεση ανά plot κάθε φορά, και το πολύ μία ανάθεση ανά plot ανά block

### Κανόνες Ανάκλησης

1. **Ιδιοκτησία:** Η συναλλαγή πρέπει να είναι υπογεγραμμένη από ιδιοκτήτη plot (είσοδος P2WPKH από τη διεύθυνση plot, απλό SIGHASH_ALL)
2. **Κατάσταση:** Το plot πρέπει να είναι σε κατάσταση ASSIGNED (όχι ASSIGNING, REVOKING ή REVOKED)
3. **Μορφή:** Έγκυρο OP_RETURN με δείκτη XCOP + διεύθυνση 20-byte
4. **Μοναδικότητα:** Το πολύ μία ανάκληση ανά plot ανά block, και καμία για plot που ανατέθηκε στο ίδιο block

### Κανόνες Ενεργοποίησης

- **Ενεργοποίηση ανάθεσης:** `assignment_height + nForgingAssignmentDelay`
- **Ενεργοποίηση ανάκλησης:** `revocation_height + nForgingRevocationDelay`
- **Καθυστερήσεις:** Διαμορφώσιμες ανά δίκτυο (mainnet/testnet: 30 blocks ≈ 1 ώρα για αναθέσεις, 720 blocks ≈ 1 ημέρα για ανακλήσεις· regtest: 4 και 8)

### Επικύρωση Block

- Μη έγκυρη ανάθεση/ανάκληση → απόρριψη block (αποτυχία συναίνεσης)
- Οι έξοδοι OP_RETURN αποκλείονται αυτόματα από το σύνολο UTXO (τυπική συμπεριφορά Bitcoin)
- Η επεξεργασία ανάθεσης συμβαίνει πριν τις ενημερώσεις UTXO στο ConnectBlock

## Συμπέρασμα

Το σύστημα ανάθεσης σφυρηλάτησης PoCX όπως υλοποιείται παρέχει:

**Απλότητα:** Τυπικές συναλλαγές Bitcoin, χωρίς ειδικά UTXOs
**Κόστους-αποτελεσματικότητα:** Χωρίς απαίτηση dust, μόνο τέλη συναλλαγής
**Ασφάλεια Reorg:** Ολοκληρωμένα δεδομένα αναίρεσης επαναφέρουν σωστή κατάσταση
**Ατομικές Ενημερώσεις:** Συνέπεια βάσης δεδομένων μέσω batches LevelDB
**Πλήρες Ιστορικό:** Πλήρες ίχνος ελέγχου όλων των αναθέσεων με την πάροδο του χρόνου
**Καθαρή Αρχιτεκτονική:** Ελάχιστες τροποποιήσεις Bitcoin Core, απομονωμένος κώδικας PoCX
**Έτοιμο για Παραγωγή:** Πλήρως υλοποιημένο, δοκιμασμένο και λειτουργικό

### Ποιότητα Υλοποίησης

- **Οργάνωση κώδικα:** Εξαιρετική - σαφής διαχωρισμός μεταξύ Bitcoin Core και PoCX
- **Χειρισμός σφαλμάτων:** Ολοκληρωμένη επικύρωση συναίνεσης
- **Τεκμηρίωση:** Καλά τεκμηριωμένα σχόλια κώδικα και δομή
- **Δοκιμές:** Βασική λειτουργικότητα δοκιμασμένη, ενσωμάτωση επαληθευμένη

### Βασικές Αποφάσεις Σχεδιασμού Επικυρωμένες

1. Προσέγγιση αποκλειστικά με OP_RETURN (έναντι βασισμένης σε UTXO)
2. Ξεχωριστή αποθήκευση βάσης δεδομένων (έναντι Coin extraData)
3. Πλήρης παρακολούθηση ιστορικού (έναντι μόνο τρέχουσας)
4. Ιδιοκτησία μέσω υπογραφής (έναντι δαπάνης UTXO)
5. Καθυστερήσεις ενεργοποίησης (αποτρέπει επιθέσεις reorg)

Το σύστημα επιτυγχάνει με επιτυχία όλους τους αρχιτεκτονικούς στόχους με καθαρή, συντηρήσιμη υλοποίηση.

---

[← Προηγούμενο: Συναίνεση και Εξόρυξη](3-consensus-and-mining.md) | [Πίνακας Περιεχομένων](index.md) | [Επόμενο: Χρονικός Συγχρονισμός →](5-timing-security.md)
