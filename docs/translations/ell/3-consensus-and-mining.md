[← Προηγούμενο: Μορφή Plot](2-plot-format.md) | [📘 Πίνακας Περιεχομένων](index.md) | [Επόμενο: Αναθέσεις Σφυρηλάτησης →](4-forging-assignments.md)

---

# Κεφάλαιο 3: Διαδικασία Συναίνεσης και Εξόρυξης Bitcoin-PoCX

Πλήρης τεχνική προδιαγραφή του μηχανισμού συναίνεσης PoCX (Proof of Capacity neXt generation) και της διαδικασίας εξόρυξης ενσωματωμένης στο Bitcoin Core.

---

## Πίνακας Περιεχομένων

1. [Επισκόπηση](#επισκόπηση)
2. [Αρχιτεκτονική Συναίνεσης](#αρχιτεκτονική-συναίνεσης)
3. [Διαδικασία Εξόρυξης](#διαδικασία-εξόρυξης)
4. [Επικύρωση Block](#επικύρωση-block)
5. [Σύστημα Αναθέσεων](#σύστημα-αναθέσεων)
6. [Διάδοση Δικτύου](#διάδοση-δικτύου)
7. [Τεχνικές Λεπτομέρειες](#τεχνικές-λεπτομέρειες)
8. [Παράρτημα: Προδιαγραφές Αλγορίθμων](#παράρτημα-προδιαγραφές-αλγορίθμων)

---

## Επισκόπηση

Το Bitcoin-PoCX υλοποιεί έναν καθαρό μηχανισμό συναίνεσης Proof of Capacity ως πλήρη αντικατάσταση του Proof of Work του Bitcoin. Αυτή είναι μια νέα αλυσίδα χωρίς απαιτήσεις συμβατότητας προς τα πίσω.

**Βασικές Ιδιότητες:**
- **Ενεργειακά Αποδοτική:** Η εξόρυξη χρησιμοποιεί προ-δημιουργημένα αρχεία plot αντί υπολογιστικού hashing
- **Time-Bended Deadlines:** Μετασχηματισμός κατανομής (εκθετική→Weibull, shape k=3) μειώνει τη διακύμανση του χρόνου block διατηρώντας τον μέσο όρο των 120 δευτερολέπτων
- **Υποστήριξη Αναθέσεων:** Οι ιδιοκτήτες plot μπορούν να αναθέσουν δικαιώματα σφυρηλάτησης σε άλλες διευθύνσεις
- **Εγγενής Ενσωμάτωση C++:** Κρυπτογραφικοί αλγόριθμοι υλοποιημένοι σε C++ για επικύρωση συναίνεσης

**Ροή Εξόρυξης:**
```
Εξωτερικός Εξορύκτης → get_mining_info → Υπολογισμός Nonce → submit_nonce →
Ουρά Σφυρηλάτησης → Αναμονή Deadline → Σφυρηλάτηση Block → Διάδοση Δικτύου →
Επικύρωση Block → Επέκταση Αλυσίδας
```

---

## Αρχιτεκτονική Συναίνεσης

### Δομή Block

Τα blocks PoCX επεκτείνουν τη δομή block του Bitcoin με πρόσθετα πεδία συναίνεσης:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed plot (32 bytes)
    std::array<uint8_t, 20> account_id;       // Διεύθυνση plot (20-byte hash160)
    uint32_t compression;                     // Επίπεδο κλιμάκωσης· πρέπει να βρίσκεται εντός [min, target] για το ύψος του block (1-2 σήμερα, 7 το πολύ)
    uint64_t nonce;                           // Nonce εξόρυξης (64-bit)
    uint64_t quality;                         // Δηλωμένη ποιότητα (έξοδος PoC hash)
};

class CBlockHeader {
    // Τυπικά πεδία Bitcoin
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Πεδία συναίνεσης PoCX (αντικαθιστούν nBits και nNonce)
    int nHeight;                              // Ύψος block (επικύρωση χωρίς context)
    uint256 generationSignature;              // Generation signature (εντροπία εξόρυξης)
    uint64_t nBaseTarget;                     // Παράμετρος δυσκολίας (αντίστροφη δυσκολία)
    PoCXProof pocxProof;                      // Απόδειξη εξόρυξης

    // Πεδία υπογραφής block
    std::array<uint8_t, 33> vchPubKey;        // Συμπιεσμένο δημόσιο κλειδί (33 bytes)
    std::array<uint8_t, 65> vchSignature;     // Compact υπογραφή (65 bytes)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Συναλλαγές
};
```

**Σημείωση:** Η υπογραφή (`vchSignature`) εξαιρείται από τον υπολογισμό hash του block για αποτροπή ευπλαστότητας.

**Υλοποίηση:** `src/primitives/block.h`

### Generation Signature

Η generation signature δημιουργεί εντροπία εξόρυξης και αποτρέπει επιθέσεις προ-υπολογισμού.

**Υπολογισμός:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesis Block:** Χρησιμοποιεί μια σκληροκωδικοποιημένη αρχική generation signature

**Υλοποίηση:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (καλείται από `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base Target (Δυσκολία)

Το base target είναι το αντίστροφο της δυσκολίας - υψηλότερες τιμές σημαίνουν ευκολότερη εξόρυξη.

**Αλγόριθμος Προσαρμογής:**
- Στόχος χρόνου block: 120 δευτερόλεπτα (όλα τα δίκτυα)
- Διάστημα προσαρμογής: Κάθε block
- Χρησιμοποιεί κινητό μέσο όρο πρόσφατων base targets
- Περιορίζεται για αποτροπή ακραίων διακυμάνσεων δυσκολίας

**Υλοποίηση:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (υπολογίζεται στο `src/node/blockstorage.cpp` όταν δημιουργείται μια εγγραφή block index και αποθηκεύεται προσωρινά ως `CBlockIndex::nNextBaseTarget`)· μέγεθος παραθύρου στο `src/consensus/params.h`

### Επίπεδα Κλιμάκωσης

Το PoCX υποστηρίζει κλιμακούμενο proof-of-work σε αρχεία plot μέσω επιπέδων κλιμάκωσης (Xn).

Στον κώδικα, στα πεδία RPC και στα ονόματα σφαλμάτων το επίπεδο κλιμάκωσης ονομάζεται *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Οι δύο λέξεις σημαίνουν το ίδιο πράγμα.

**Δυναμικά Όρια:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Ελάχιστο αποδεκτό επίπεδο
    uint32_t nPoCXTargetCompression;  // Συνιστώμενο επίπεδο
};
```

**Πρόγραμμα Αύξησης Κλιμάκωσης:**
- Στα halvings 1, 3, 7, 15 και 31 (περίπου τα έτη 4, 12, 28, 60 και 124) το ελάχιστο επίπεδο και το επίπεδο-στόχος αυξάνονται το καθένα κατά 1
- Διατηρεί περιθώριο ασφαλείας μεταξύ κόστους δημιουργίας plot και κόστους αναζήτησης
- Μέγιστο επίπεδο κλιμάκωσης: 7 (στόχος = ελάχιστο + 1, με το ελάχιστο να φτάνει το πολύ στο 6)

**Υλοποίηση:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Διαδικασία Εξόρυξης

### 1. Ανάκτηση Πληροφοριών Εξόρυξης

**Εντολή RPC:** `get_mining_info`

**Διαδικασία:**
1. Κλήση `GetNewBlockContext(chainman)` για λήψη τρέχουσας κατάστασης blockchain
2. Υπολογισμός δυναμικών ορίων συμπίεσης για τρέχον ύψος
3. Επιστροφή παραμέτρων εξόρυξης

**Απάντηση:**
```json
{
  "generation_signature": "abc123...",
  "base_target": 18325193796,
  "height": 12345,
  "block_hash": "def456...",
  "target_quality": 18446744073709551615,
  "minimum_compression_level": 1,
  "target_compression_level": 2
}
```

Εμφανίζονται μόνο τα πεδία που αφορούν ειδικά το PoCX. Η απάντηση περιέχει επίσης τα τυπικά πεδία του `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings`, και προαιρετικά `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Υλοποίηση:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Σημειώσεις:**
- Το `cs_main` κρατείται καθ' όλη τη διάρκεια της κλήσης
- Το `target_quality` είναι πάντα η μέγιστη τιμή uint64 (δεν χρησιμοποιείται)
- Το `block_hash` είναι το hash του tip· πρέπει να επιστρέφεται αυτούσιο στο `submit_nonce` και αποτελεί τον δείκτη παλαιότητας

### 2. Εξωτερική Εξόρυξη

**Ευθύνες εξωτερικού εξορύκτη:**
1. Ανάγνωση αρχείων plot από δίσκο
2. Υπολογισμός scoop βάσει generation signature και ύψους
3. Εύρεση nonce με το καλύτερο deadline
4. Υποβολή στον κόμβο μέσω `submit_nonce`

**Μορφή Αρχείου Plot:**
- Βασισμένη στη μορφή POC2 (Burstcoin)
- Βελτιωμένη με διορθώσεις ασφαλείας και βελτιώσεις κλιμάκωσης

**Υλοποίηση Εξορύκτη:** Εξωτερική (π.χ., βασισμένη στο Scavenger)

### 3. Υποβολή και Επικύρωση Nonce

**Εντολή RPC:** `submit_nonce`

**Παράμετροι:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (προαιρετικά)
```

- Το `raw_quality` είναι ενδεικτικό: ο κόμβος επανυπολογίζει την ποιότητα και δεν χρησιμοποιεί την υποβληθείσα τιμή
- Το `coinbase_outputs` είναι ένας προαιρετικός επιμερισμός πληρωμών pool, ένας πίνακας από `{address, amount_sat}`

**Αποτέλεσμα:** `{ "raw_quality": ..., "poc_time": ... }` (υπολογισμένη ποιότητα και time-bended χρόνος σφυρηλάτησης σε δευτερόλεπτα)

**Ροή Επικύρωσης (Βελτιστοποιημένη Σειρά):**

#### Βήμα 1: Γρήγορη Επικύρωση Μορφής
```cpp
// Account ID: 40 hex χαρακτήρες = 20 bytes
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex χαρακτήρες = 32 bytes
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Βήμα 2: Απόκτηση Context
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Επιστρέφει: height, generation_signature, base_target, block_hash
```

**Κλείδωμα:** Το `cs_main` λαμβάνεται για λίγο κατά την απόκτηση context και την επαλήθευση πορτοφολιού

#### Βήμα 3: Επικύρωση Context
```cpp
// Έλεγχος ύψους
if (height != context.height) reject;

// Έλεγχος block hash
if (block_hash != context.block_hash) reject;

// Έλεγχος generation signature
if (submitted_gen_sig != context.generation_signature) reject;

// Έλεγχος base target
if (base_target != context.base_target) reject;
```

#### Βήμα 4: Επαλήθευση Πορτοφολιού
```cpp
// Προσδιορισμός effective signer (λαμβάνοντας υπόψη αναθέσεις)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Έλεγχος κάθε φορτωμένου πορτοφολιού για το ιδιωτικό κλειδί του effective signer
// Το haveAccountKey() επιστρέφει Available, Locked ή Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Υποστήριξη Αναθέσεων:** Ο ιδιοκτήτης plot μπορεί να αναθέσει δικαιώματα σφυρηλάτησης σε άλλη διεύθυνση. Το πορτοφόλι πρέπει να έχει κλειδί για τον effective signer, όχι απαραίτητα τον ιδιοκτήτη plot. Αρκεί ένα πορτοφόλι με διαθέσιμο κλειδί· ένα κλειδωμένο πορτοφόλι αναφέρεται ξεχωριστά, ώστε ο διαχειριστής να μπορεί να το ξεκλειδώσει.

#### Βήμα 5: Επικύρωση Συμπίεσης
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Βήμα 6: Επικύρωση Απόδειξης
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 bytes
    block_height,
    nonce,
    seed,                // 32 bytes
    compression,
    &result             // Έξοδος: quality
);
```

**Αλγόριθμος:**
1. Αποκωδικοποίηση generation signature από hex
2. Υπολογισμός ποιότητας στο καθορισμένο επίπεδο συμπίεσης
3. Υπολογισμός ακατέργαστου deadline = quality / base_target (χωρίς έλεγχο κατωφλίου)
4. Επιστροφή ακατέργαστης τιμής ποιότητας

**Υλοποίηση:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Βήμα 7: Υπολογισμός Time Bending
```cpp
// Ακατέργαστο deadline προσαρμοσμένο σε δυσκολία (δευτερόλεπτα)
uint64_t raw_deadline = quality / base_target;

// Time-bended deadline (δευτερόλεπτα), επιστρέφεται στον εξορύκτη ως poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Τύπος Time Bending:**
```
Y = scale * (X^(1/3))
όπου:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Σκοπός:** Μετασχηματίζει την εκθετική κατανομή σε Weibull (shape k=3). Οι πολύ καλές λύσεις σφυρηλατούνται αργότερα (το δίκτυο έχει χρόνο να σαρώσει τους δίσκους του) και οι κακές λύσεις σφυρηλατούνται νωρίτερα. Έτσι συντομεύουν τα μεγάλα blocks, ενώ διατηρείται ο μέσος όρος των 120 δευτερολέπτων.

**Υλοποίηση:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Βήμα 8: Υποβολή στον Forger
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // μοναδικός δείκτης παλαιότητας
    coinbase_outputs  // προαιρετικός επιμερισμός πληρωμών pool (κενό = μία έξοδος)
);
```

**Σχεδιασμός Βασισμένος σε Ουρά:**
- Η υποβολή προστίθεται στην ουρά (απορρίπτεται αν η ουρά είναι γεμάτη — `MAX_QUEUE_SIZE` = 1000, σφάλμα `"Submission queue is full, please try again later"`)
- Το RPC επιστρέφει αμέσως
- Το worker thread επεξεργάζεται ασύγχρονα

**Υλοποίηση:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Επεξεργασία Ουράς Σφυρηλάτησης

**Αρχιτεκτονική:**
- Μόνο ένα μόνιμο worker thread
- Ουρά υποβολής FIFO
- Κατάσταση σφυρηλάτησης προστατευμένη από το `m_forging_mutex` (γράφεται από το worker thread, διαβάζεται από το callback αμυντικής σφυρηλάτησης που καλείται από την επικύρωση)
- Το `cs_main` λαμβάνεται μόνο για λίγο και δεν κρατείται ποτέ κατά την αναμονή

**Κύριος Βρόχος Worker Thread:**
```cpp
while (!shutdown) {
    // 1. Αίτημα αμυντικής σφυρηλάτησης (ύψιστη προτεραιότητα)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Έλεγχος για υποβολές στην ουρά
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Αναμονή για deadline ή νέα υποβολή
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // ξυπνά τουλάχιστον κάθε 30 δευτερόλεπτα
    }
}
```

**Αμυντική Σφυρηλάτηση:** Όταν φτάνει ένα ανταγωνιστικό block για το ίδιο tip, η επικύρωση καλεί το `TryDefensiveForge()` μέσω ενός καταχωρισμένου callback. Αν η τοπική λύση έχει καλύτερη (χαμηλότερη) ποιότητα, το worker thread σφυρηλατεί αμέσως αντί να περιμένει το deadline του, και το εισερχόμενο block απορρίπτεται με `"pocx-defensive-forge"`. Δείτε [Κεφάλαιο 5: Χρονικός Συγχρονισμός και Ασφάλεια](5-timing-security.md#μηχανισμός-αμυντικής-σφυρηλάτησης).

**Λογική ProcessSubmission:**
```
1. Λήψη φρέσκου context: GetNewBlockContext(*chainman)

2. Έλεγχος παλαιότητας (σιωπηλή απόρριψη):
   - Αναντιστοιχία block_hash → απόρριψη (καλύπτει ύψος, gen_sig και reorgs)

3. Υπολογισμός Time Bended deadline:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Σύγκριση ποιότητας (χαμηλότερη = καλύτερη):
   - Εάν quality >= current_best για το ίδιο tip → απόρριψη

5. Ενημέρωση κατάστασης σφυρηλάτησης:
   - Ακύρωση υπάρχουσας σφυρηλάτησης (αν βρέθηκε καλύτερη)
   - Αποθήκευση: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Υπολογισμός: forge_time = tip_block_time + deadline
   - Αποθήκευση tip hash για ανίχνευση reorg
```

**Υλοποίηση:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Αναμονή Deadline και Σφυρηλάτηση Block

**WaitForDeadlineOrNewSubmission:**

**Συνθήκες Αναμονής:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Όταν το Deadline Φτάσει - Επικύρωση Φρέσκου Context:**
```
1. Λήψη τρέχοντος context: GetNewBlockContext(*chainman)

2. Επικύρωση tip hash (καλύπτει ύψος, gen_sig και reorgs):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Ακραία περίπτωση base target:
   if (forging_base_target != current_base_target) {
       // Επανυπολογισμός deadline με νέο base target
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Αναμονή ξανά
   }

4. Όλα έγκυρα → ForgeBlock()
```

**Διαδικασία ForgeBlock:**

```
1. Προσδιορισμός effective signer (υποστήριξη ανάθεσης):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Δημιουργία coinbase script:
   coinbase_script = P2WPKH(effective_signer);  // Πληρώνει effective signer

3. Δημιουργία block template:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Προαιρετικός επιμερισμός πληρωμών pool:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // το υπόλοιπο στον effective signer

5. Προσθήκη PoCX proof:
   block.pocxProof.account_id = plot_address;    // Αρχική διεύθυνση plot
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Επανυπολογισμός merkle root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Μόνο στην αμυντική σφυρηλάτηση: μετακίνηση του nTime προς τα εμπρός στο αρχικό deadline (πριν την υπογραφή)

8. Υπογραφή block (wallet->signPoCXBlock):
   // Χρήση κλειδιού effective signer (μπορεί να διαφέρει από ιδιοκτήτη plot)
   block.vchPubKey = effective_signer_pubkey;    // ορίζεται πρώτο, το block hash το καλύπτει
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Υποβολή στην αλυσίδα:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Χειρισμός αποτελέσματος:
   if (accepted) {
       log_success();
       reset_forging_state();  // Έτοιμο για επόμενο block
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Υλοποίηση:**
- Ενορχήστρωση: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Βήματα 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Υπογραφή: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Βασικές Αποφάσεις Σχεδιασμού:**
- Το coinbase πληρώνει εξ ορισμού τον effective signer (μία έξοδος, σεβασμός αναθέσεων)· ένας προαιρετικός επιμερισμός `coinbase_outputs` πληρώνει τις αναφερόμενες εξόδους και στέλνει το υπόλοιπο στον effective signer. Ο προορισμός του coinbase δεν επιβάλλεται από τη συναίνεση
- Η απόδειξη περιέχει την αρχική διεύθυνση plot (για επικύρωση)
- Υπογραφή από κλειδί effective signer (απόδειξη ιδιοκτησίας)
- Η δημιουργία template περιλαμβάνει αυτόματα συναλλαγές mempool

---

## Επικύρωση Block

### Ροή Επικύρωσης Εισερχόμενου Block

Όταν ένα block λαμβάνεται από το δίκτυο ή υποβάλλεται τοπικά, υποβάλλεται σε επικύρωση σε πολλαπλά στάδια:

### Στάδιο 1: Επικύρωση Κεφαλίδας (CheckBlockHeader)

**Επικύρωση Χωρίς Context:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Επικύρωση PoCX (όταν ορίζεται το ENABLE_POCX, έχει τεθεί το fCheckPOW και height > 0):**

1. **Επικύρωση Υπογραφής**: Επαλήθευση της υπογραφής block μέσω `VerifyPoCXBlockCompactSignature()` (σφάλμα: `"bad-pocx-sig"`)
2. **Έλεγχος Εύρους Συμπίεσης**: Επαλήθευση ότι το `compression` βρίσκεται εντός των ορίων από το `GetPoCXCompressionBounds()` (σφάλμα: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Πλήρης επικύρωση της απόδειξης PoC μέσω `ValidateProofOfCapacity()` (σφάλμα: `"bad-pocx-proof"`)
4. **Αντιστοιχία Ποιότητας**: Η υποβληθείσα ποιότητα πρέπει να ταιριάζει με την υπολογισμένη ποιότητα (σφάλμα: `"bad-pocx-quality-mismatch"`)

Τα βήματα 3 και 4 παραλείπονται όταν έχει τεθεί το `skip_pocx_proof`, δηλαδή όταν η απόδειξη της κεφαλίδας έχει ήδη επικυρωθεί (ομαδική επικύρωση κατά τον συγχρονισμό κεφαλίδων, `src/pocx/consensus/batch_validation.cpp`). Στο regtest γίνεται δεκτή στη θέση τους μια ντετερμινιστική συνθετική απόδειξη (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Υλοποίηση:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Στάδιο 2: Επικύρωση Block (CheckBlock)

**Επικυρώνει:**
- Ορθότητα Merkle root
- Εγκυρότητα συναλλαγών
- Απαιτήσεις coinbase
- Όρια μεγέθους block
- Τυπικούς κανόνες συναίνεσης Bitcoin

**Υλοποίηση:** `src/validation.cpp:CheckBlock()`

### Στάδιο 3: Επικύρωση Κεφαλίδας με Context (ContextualCheckBlockHeader)

**Επικύρωση Ειδική για PoCX:**

```cpp
#ifdef ENABLE_POCX
    // Βήμα 1: Επικύρωση ύψους block
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Βήμα 2: Επικύρωση generation signature
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Βήμα 3: Επικύρωση base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Βήμα 4: Χρονοσήμανση όχι πολύ μπροστά στο μέλλον (MAX_FUTURE_BLOCK_TIME = 15 δευτερόλεπτα)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Βήμα 5: Η χρονοσήμανση δεν πηγαίνει προς τα πίσω
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Βήμα 6: Επαλήθευση χρονισμού deadline (time-bended deadline <= χρόνος που έχει παρέλθει)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Βήμα 7: Αμυντική σφυρηλάτηση (δεν είναι κανόνας εγκυρότητας, ο peer δεν τιμωρείται)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Βήματα Επικύρωσης:**
1. **Ύψος:** Πρέπει να είναι το προηγούμενο ύψος + 1
2. **Generation Signature:** Πρέπει να ταιριάζει με την τιμή που υπολογίζεται από το προηγούμενο block
3. **Base Target:** Πρέπει να ταιριάζει με την προϋπολογισμένη τιμή από το προηγούμενο block
4. **Όριο Μέλλοντος:** Χρονοσήμανση το πολύ 15 δευτερόλεπτα μπροστά από το τοπικό ρολόι
5. **Μονότονος Χρόνος:** Χρονοσήμανση όχι προγενέστερη από εκείνη του προηγούμενου block
6. **Χρονισμός Deadline:** Το time-bended deadline πρέπει να είναι ≤ του χρόνου που έχει παρέλθει
7. **Αμυντική Σφυρηλάτηση:** Το block δεν γίνεται δεκτό αν ο τοπικός forger διαθέτει καλύτερη λύση για το ίδιο tip (δείτε [Κεφάλαιο 5](5-timing-security.md#μηχανισμός-αμυντικής-σφυρηλάτησης))

**Υλοποίηση:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Στάδιο 4: Σύνδεση Block (ConnectBlock)

**Πλήρης Επικύρωση με Context:**

```cpp
#ifdef ENABLE_POCX
    // Εκτεταμένη επικύρωση υπογραφής με υποστήριξη ανάθεσης
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Εκτεταμένη Επικύρωση Υπογραφής:**
1. Εκτέλεση βασικής επικύρωσης υπογραφής
2. Εξαγωγή account ID από ανακτημένο pubkey
3. Λήψη effective signer για διεύθυνση plot: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Επαλήθευση ότι ο λογαριασμός pubkey ταιριάζει με τον effective signer

**Λογική Ανάθεσης:**
```cpp
// Καθαρή συνάρτηση: ο καλών επιλύει την ανάθεση μέσω
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) και την περνά ως όρισμα
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Επιστροφή assigned signer
    }

    return plotAddress;  // Χωρίς ανάθεση - ο ιδιοκτήτης plot υπογράφει
}
```

**Υλοποίηση:**
- Σύνδεση: `src/validation.cpp:ConnectBlock()`
- Εκτεταμένη επικύρωση: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Λογική ανάθεσης: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Στάδιο 5: Ενεργοποίηση Αλυσίδας

**Ροή ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Επικύρωση και αποθήκευση στο δίσκο
    2. ActivateBestChain → Ενημέρωση chain tip αν αυτή είναι η καλύτερη αλυσίδα
    3. Ειδοποίηση δικτύου για νέο block
```

**Υλοποίηση:** `src/validation.cpp:ProcessNewBlock()`

### Σύνοψη Επικύρωσης

**Πλήρης Διαδρομή Επικύρωσης:**
```
Λήψη Block
    ↓
CheckBlockHeader (υπογραφή, συμπίεση, απόδειξη PoC, αντιστοιχία ποιότητας)
    ↓
CheckBlock (συναλλαγές, merkle)
    ↓
ContextualCheckBlockHeader (height, gen sig, base target, deadline)
    ↓
ConnectBlock (εκτεταμένη υπογραφή με αναθέσεις, μεταβάσεις κατάστασης)
    ↓
ActivateBestChain (χειρισμός reorg, επέκταση αλυσίδας)
    ↓
Διάδοση Δικτύου
```

---

## Σύστημα Αναθέσεων

### Επισκόπηση

Οι αναθέσεις επιτρέπουν στους ιδιοκτήτες plot να αναθέτουν δικαιώματα σφυρηλάτησης σε άλλες διευθύνσεις διατηρώντας την ιδιοκτησία του plot.

**Περιπτώσεις Χρήσης:**
- Εξόρυξη σε pool (τα plots αναθέτουν στη διεύθυνση pool)
- Cold storage (κλειδί εξόρυξης ξεχωριστό από την ιδιοκτησία plot)
- Εξόρυξη πολλών μερών (κοινή υποδομή)

### Αρχιτεκτονική Αναθέσεων

**Σχεδιασμός Αποκλειστικά με OP_RETURN:**
- Οι αναθέσεις αποθηκεύονται σε εξόδους OP_RETURN (χωρίς UTXO)
- Χωρίς απαιτήσεις δαπάνης (χωρίς dust, χωρίς τέλη για κράτηση)
- Παρακολούθηση σε εκτεταμένη κατάσταση CCoinsViewCache
- Ενεργοποιούνται μετά από περίοδο καθυστέρησης (προεπιλογή: 30 blocks· 4 σε regtest)

**Καταστάσεις Ανάθεσης:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Δεν υπάρχει ανάθεση
    ASSIGNING = 1,   // Ανάθεση σε αναμονή ενεργοποίησης (περίοδος καθυστέρησης)
    ASSIGNED = 2,    // Ανάθεση ενεργή, επιτρέπεται σφυρηλάτηση
    REVOKING = 3,    // Ανάκληση σε αναμονή (περίοδος καθυστέρησης, ακόμα ενεργή)
    REVOKED = 4      // Ανάκληση ολοκληρώθηκε, ανάθεση δεν είναι πλέον ενεργή
};
```

### Δημιουργία Αναθέσεων

**Μορφή Συναλλαγής:**
```cpp
Transaction {
    inputs: [...]  // τουλάχιστον μία είσοδος P2WPKH από τη διεύθυνση plot (αποδεικνύει ιδιοκτησία)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // ένα push 44 bytes (ASSIGNMENT_MARKER)
    ]
}
```

**Κανόνες Επικύρωσης:**
1. Η είσοδος πρέπει να είναι υπογεγραμμένη από τον ιδιοκτήτη plot (αποδεικνύει ιδιοκτησία): μια είσοδος P2WPKH από τη διεύθυνση plot, υπογεγραμμένη με απλό SIGHASH_ALL
2. Το OP_RETURN περιέχει έγκυρα δεδομένα ανάθεσης
3. Το plot πρέπει να είναι UNASSIGNED ή REVOKED
4. Χωρίς διπλές αναθέσεις σε αναμονή στο mempool, και το πολύ μία ανάθεση ανά plot σε ένα block
5. Ελάχιστο τέλος συναλλαγής πληρωμένο

**Ενεργοποίηση:**
- Η ανάθεση γίνεται ASSIGNING στο ύψος επιβεβαίωσης
- Γίνεται ASSIGNED μετά την περίοδο καθυστέρησης (4 blocks regtest, 30 blocks mainnet)
- Η καθυστέρηση αποτρέπει γρήγορες επαναναθέσεις κατά τη διάρκεια block races

**Υλοποίηση:** `src/pocx/assignments/opcodes.h`, επικύρωση στο ConnectBlock

### Ανάκληση Αναθέσεων

**Μορφή Συναλλαγής:**
```cpp
Transaction {
    inputs: [...]  // τουλάχιστον μία είσοδος P2WPKH από τη διεύθυνση plot (αποδεικνύει ιδιοκτησία)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // ένα push 24 bytes (REVOCATION_MARKER)
    ]
}
```

**Κανόνες Επικύρωσης:**
1. Ίδια απόδειξη ιδιοκτησίας όπως για τις αναθέσεις
2. Το plot πρέπει να είναι ASSIGNED (σφάλμα: `"cannot-revoke-inactive"`)· μια ανάθεση που βρίσκεται ακόμη στην καθυστέρηση ενεργοποίησής της δεν μπορεί να ανακληθεί
3. Το πολύ μία ανάκληση ανά plot σε ένα block, και όχι στο ίδιο block με ανάθεση για αυτό το plot

**Αποτέλεσμα:**
- Η κατάσταση μεταβαίνει σε REVOKING
- Μετά από `nForgingRevocationDelay` blocks (720 mainnet, 8 regtest), μεταβαίνει σε REVOKED
- Ο ιδιοκτήτης plot μπορεί να σφυρηλατήσει ξανά αφού η ανάκληση τεθεί σε ισχύ
- Μπορεί να δημιουργήσει νέα ανάθεση μετά

### Επικύρωση Ανάθεσης Κατά την Εξόρυξη

**Προσδιορισμός Effective Signer:**
```cpp
// Στην επικύρωση submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Στη σφυρηλάτηση block
coinbase_script = P2WPKH(effective_signer);  // Η ανταμοιβή πηγαίνει εδώ εξ ορισμού

// Στην υπογραφή block
signature = effective_signer_key.SignCompact(hash);  // Πρέπει να υπογράψει με effective signer
```

**Επικύρωση Block:**
```cpp
// Στο VerifyPoCXBlockCompactSignature (εκτεταμένο)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Βασικές Ιδιότητες:**
- Η απόδειξη περιέχει πάντα την αρχική διεύθυνση plot
- Η υπογραφή πρέπει να είναι από τον effective signer
- Το coinbase πληρώνει εξ ορισμού τον effective signer (προαιρετικός επιμερισμός `coinbase_outputs`, το υπόλοιπο στον effective signer· δεν επιβάλλεται από τη συναίνεση)
- Η επικύρωση χρησιμοποιεί την κατάσταση ανάθεσης στο ύψος block

---

## Διάδοση Δικτύου

### Ανακοίνωση Block

**Τυπικό Πρωτόκολλο P2P Bitcoin:**
1. Το σφυρηλατημένο block υποβάλλεται μέσω `ProcessNewBlock()`
2. Το block επικυρώνεται και προστίθεται στην αλυσίδα
3. Ειδοποίηση δικτύου: `m_options.signals->BlockConnected()`
4. Το επίπεδο P2P μεταδίδει το block στους peers

**Υλοποίηση:** Τυπική επεξεργασία δικτύου Bitcoin Core

### Αναμετάδοση Block

**Compact Blocks (BIP 152):**
- Χρησιμοποιούνται για αποδοτική διάδοση block
- Αρχικά αποστέλλονται μόνο τα transaction IDs
- Οι peers ζητούν τις ελλείπουσες συναλλαγές

**Πλήρης Αναμετάδοση Block:**
- Εφεδρική όταν αποτυγχάνουν τα compact blocks
- Μεταδίδονται πλήρη δεδομένα block

### Αναδιοργανώσεις Αλυσίδας

**Χειρισμός Reorg:**
```cpp
// Στο worker thread του forger
if (current_tip_hash != stored_tip_hash) {
    // Ανιχνεύθηκε αναδιοργάνωση αλυσίδας
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Επίπεδο Blockchain:**
- Τυπικός χειρισμός reorg Bitcoin Core
- Η καλύτερη αλυσίδα καθορίζεται από το chainwork
- Τα αποσυνδεδεμένα blocks επιστρέφουν στο mempool

---

## Τεχνικές Λεπτομέρειες

### Πρόληψη Deadlock

**Μοτίβο Deadlock ABBA (Αποτρέπεται):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Λύση:**
1. **submit_nonce:** Το `cs_main` λαμβάνεται δύο φορές για λίγο και δεν κρατείται ποτέ κατά την επικύρωση απόδειξης
   - Το `GetNewBlockContext()` χειρίζεται το κλείδωμα εσωτερικά
   - Δεύτερη σύντομη απόκτηση για την αναζήτηση ανάθεσης
   - Όλη η επικύρωση πριν την υποβολή στον forger

2. **Forger:** Αρχιτεκτονική βασισμένη σε ουρά
   - Μόνο ένα worker thread (γίνεται join κατά τον τερματισμό)
   - Φρέσκο context σε κάθε πρόσβαση
   - Το `cs_main` λαμβάνεται μόνο για σύντομες αναζητήσεις του tip, ποτέ ενώ κρατείται το `cs_wallet`

3. **Έλεγχοι πορτοφολιού:** Εκτελούνται πριν τις ακριβές λειτουργίες
   - Πρώιμη απόρριψη αν δεν υπάρχει διαθέσιμο κλειδί
   - Ξεχωριστά από την πρόσβαση στην κατάσταση blockchain

### Βελτιστοποιήσεις Επιδόσεων

**Επικύρωση Γρήγορης Αποτυχίας:**
```
1. Έλεγχοι μορφής (άμεσοι)
2. Επικύρωση context (ελαφριά)
3. Επαλήθευση πορτοφολιού (τοπική)
4. Επικύρωση απόδειξης (ακριβή SIMD)
```

**Μία Λήψη Context:**
- Μία κλήση `GetNewBlockContext()` ανά υποβολή
- Προσωρινή αποθήκευση αποτελεσμάτων για πολλαπλούς ελέγχους
- Μία ακόμη σύντομη απόκτηση cs_main (αναζήτηση ανάθεσης στο RPC, χρόνος του tip στον forger)

**Αποδοτικότητα Ουράς:**
- Ελαφριά δομή υποβολής
- Χωρίς base_target/deadline στην ουρά (επανυπολογίζονται φρέσκα)
- Ελάχιστο αποτύπωμα μνήμης

### Χειρισμός Παλαιότητας

**"Απλός" Σχεδιασμός Forger:**
- Χωρίς εγγραφές σε συμβάντα του validation interface (το μόνο hook είναι το callback αμυντικής σφυρηλάτησης που καλείται από την επικύρωση κεφαλίδας)
- Τεμπέλικη επικύρωση όταν χρειάζεται
- Σιωπηλές απορρίψεις παλαιών υποβολών

**Οφέλη:**
- Απλή αρχιτεκτονική
- Χωρίς πολύπλοκο συγχρονισμό
- Ανθεκτική σε ακραίες περιπτώσεις

**Ακραίες Περιπτώσεις που Χειρίζονται:**
- Αλλαγές tip hash (νέο block, νέο ύψος, νέα generation signature) → απόρριψη
- Αλλαγές base target → επανυπολογισμός deadline
- Reorgs → επαναφορά κατάστασης σφυρηλάτησης

### Κρυπτογραφικές Λεπτομέρειες

**Generation Signature:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hash Υπογραφής Block:**
```cpp
// Χρησιμοποιεί HashWriter (double-SHA256) με σειριοποίηση Bitcoin (strings με πρόθεμα μήκους)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Μορφή Compact Signature:**
- 65 bytes: [recovery_id][r][s]
- Επιτρέπει ανάκτηση δημόσιου κλειδιού
- Χρησιμοποιείται για αποδοτικότητα χώρου

**Account ID:**
- 20-byte HASH160 συμπιεσμένου δημόσιου κλειδιού
- Το ίδιο hash κλειδιού 20 bytes με ένα witness program P2WPKH· το PoCX δέχεται μόνο διευθύνσεις P2WPKH (bech32)

### Γνωστοί Περιορισμοί

1. Χωρίς μετρικές επιδόσεων (ρυθμοί υποβολής, κατανομές deadline)
2. Χωρίς λεπτομερή κατηγοριοποίηση σφαλμάτων για εξορύκτες
3. Περιορισμένη αναζήτηση κατάστασης forger (τρέχον deadline, βάθος ουράς)

---

## Αναφορές Κώδικα

**Βασικές Υλοποιήσεις:**
- Διεπαφή RPC: `src/pocx/rpc/mining.cpp`
- Ουρά Σφυρηλάτησης: `src/pocx/mining/scheduler.cpp`
- Επικύρωση Απόδειξης: `src/pocx/consensus/proof.cpp`
- Επικύρωση Υπογραφής: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Επικύρωση Block: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Λογική Ανάθεσης: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Διαχείριση Context: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Δομές Δεδομένων:**
- Μορφή Block: `src/primitives/block.h`
- Παράμετροι Συναίνεσης: `src/consensus/params.h`
- Παρακολούθηση Αναθέσεων: `src/coins.h` (επεκτάσεις CCoinsViewCache)

---

## Παράρτημα: Προδιαγραφές Αλγορίθμων

### Τύπος Time Bending

**Μαθηματικός Ορισμός:**
```
raw_deadline = quality / base_target  (ακατέργαστο)

time_bended_deadline = scale * (raw_deadline)^(1/3)

όπου:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Υλοποίηση:**
- Αριθμητική σταθερής υποδιαστολής (μορφή Q42)
- Υπολογισμός κυβικής ρίζας μόνο με ακέραιους
- Βελτιστοποιημένο για αριθμητική 256-bit

### Υπολογισμός Ποιότητας

**Διαδικασία:**
1. Προσδιορισμός του δείκτη scoop (0–4095) από την generation signature και το ύψος
2. Λήψη αυτού του scoop του nonce στο δηλωμένο επίπεδο κλιμάκωσης: ο εξορύκτης το διαβάζει από το plot, ο επικυρωτής το αναδημιουργεί (XOR 2^level βασικών nonces)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Το αποτέλεσμα είναι η ποιότητα (χαμηλότερη είναι καλύτερη)

**Κλιμάκωση:**
- Επίπεδο X0: Βασική γραμμή POC2 (θεωρητικό)
- Επίπεδο X1: Βασική γραμμή XOR-transpose
- Επίπεδο Xn: 2^(n-1) × ενσωματωμένη εργασία X1
- Υψηλότερη κλιμάκωση = περισσότερη εργασία δημιουργίας plot

### Προσαρμογή Base Target

**Προσαρμογή κάθε block:**
1. Υπολογισμός κινητού μέσου όρου πρόσφατων base targets
2. Υπολογισμός πραγματικού timespan έναντι target timespan για κυλιόμενο παράθυρο
3. Αναλογική προσαρμογή base target
4. Περιορισμός για αποτροπή ακραίων διακυμάνσεων

**Τύπος:**
```
avg_base_target = moving_average(πρόσφατα base targets)

// Υβριδική διόρθωση: πραγματικός χρόνος προσαρμοσμένος κατά τα bended deadlines
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target κάθε block του παραθύρου (το ακατέργαστο, μη time-bended deadline του)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // ποτέ ευκολότερο από το genesis
new_base_target = max(new_base_target, 1)
```

Το block που ακολουθεί το genesis χρησιμοποιεί αμετάβλητο το base target του genesis.

---

*Αυτή η τεκμηρίωση αντικατοπτρίζει την υλοποίηση συναίνεσης PoCX ως την έκδοση v31.3.1-pocx (Δεκέμβριος 2026).*

---

[← Προηγούμενο: Μορφή Plot](2-plot-format.md) | [📘 Πίνακας Περιεχομένων](index.md) | [Επόμενο: Αναθέσεις Σφυρηλάτησης →](4-forging-assignments.md)
