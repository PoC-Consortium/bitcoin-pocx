[← Precedente: Formato dei plot](2-plot-format.md) | [📘 Indice](index.md) | [Successivo: Assegnazioni di forging →](4-forging-assignments.md)

---

# Capitolo 3: Processo di consenso e mining di Bitcoin-PoCX

Specifica tecnica completa del meccanismo di consenso PoCX (Proof of Capacity neXt generation) e del processo di mining integrato in Bitcoin Core.

---

## Indice

1. [Panoramica](#panoramica)
2. [Architettura del consenso](#architettura-del-consenso)
3. [Processo di mining](#processo-di-mining)
4. [Validazione dei blocchi](#validazione-dei-blocchi)
5. [Sistema di assegnazioni](#sistema-di-assegnazioni)
6. [Propagazione nella rete](#propagazione-nella-rete)
7. [Dettagli tecnici](#dettagli-tecnici)
8. [Appendice: Specifiche degli algoritmi](#appendice-specifiche-degli-algoritmi)

---

## Panoramica

Bitcoin-PoCX implementa un meccanismo di consenso Proof of Capacity puro come sostituzione completa del Proof of Work di Bitcoin. Questa è una nuova catena senza requisiti di retrocompatibilità.

**Proprietà chiave:**
- **Efficiente dal punto di vista energetico:** Il mining utilizza file plot pre-generati invece dell'hashing computazionale
- **Deadline con Time Bending:** Trasformazione della distribuzione (esponenziale→Weibull, forma k=3) riduce la varianza dei tempi di blocco mantenendo la media di 120 secondi
- **Supporto alle assegnazioni:** I proprietari dei plot possono delegare i diritti di forging ad altri indirizzi
- **Integrazione nativa in C++:** Algoritmi crittografici implementati in C++ per la validazione del consenso

**Flusso del mining:**
```
Miner esterno → get_mining_info → Calcola nonce → submit_nonce →
Coda del forger → Attesa deadline → Forging del blocco → Propagazione nella rete →
Validazione del blocco → Estensione della catena
```

---

## Architettura del consenso

### Struttura dei blocchi

I blocchi PoCX estendono la struttura dei blocchi di Bitcoin con campi di consenso aggiuntivi:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Seed del plot (32 byte)
    std::array<uint8_t, 20> account_id;       // Indirizzo del plot (hash160 da 20 byte)
    uint32_t compression;                     // Livello di scaling; deve rientrare in [min, target] per l'altezza del blocco (oggi 1-2, al massimo 7)
    uint64_t nonce;                           // Nonce di mining (64-bit)
    uint64_t quality;                         // Qualità dichiarata (output hash PoC)
};

class CBlockHeader {
    // Campi standard di Bitcoin
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // Campi di consenso PoCX (sostituiscono nBits e nNonce)
    int nHeight;                              // Altezza del blocco (validazione senza contesto)
    uint256 generationSignature;              // Generation signature (entropia per il mining)
    uint64_t nBaseTarget;                     // Parametro di difficoltà (difficoltà inversa)
    PoCXProof pocxProof;                      // Prova di mining

    // Campi della firma del blocco
    std::array<uint8_t, 33> vchPubKey;        // Chiave pubblica compressa (33 byte)
    std::array<uint8_t, 65> vchSignature;     // Firma compatta (65 byte)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transazioni
};
```

**Nota:** La firma (`vchSignature`) è esclusa dal calcolo dell'hash del blocco per prevenire la malleabilità.

**Implementazione:** `src/primitives/block.h`

### Generation signature

La generation signature crea entropia per il mining e previene gli attacchi di pre-calcolo.

**Calcolo:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Blocco genesis:** Utilizza una generation signature iniziale codificata staticamente

**Implementazione:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (chiamata da `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Base Target (Difficoltà)

Il base target è l'inverso della difficoltà - valori più alti significano mining più facile.

**Algoritmo di regolazione:**
- Tempo di blocco target: 120 secondi (tutte le reti)
- Intervallo di regolazione: Ogni blocco
- Utilizza la media mobile dei base target recenti
- Limitato per prevenire oscillazioni estreme della difficoltà

**Implementazione:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (calcolato in `src/node/blockstorage.cpp` quando viene creata una voce dell'indice dei blocchi e memorizzato in cache come `CBlockIndex::nNextBaseTarget`); dimensione della finestra in `src/consensus/params.h`

### Livelli di scaling

PoCX supporta il proof-of-work scalabile nei file plot attraverso i livelli di scaling (Xn).

Nel codice, nei campi RPC e nei nomi degli errori il livello di scaling è chiamato *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). I due termini indicano la stessa cosa.

**Limiti dinamici:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Livello minimo accettato
    uint32_t nPoCXTargetCompression;  // Livello raccomandato
};
```

**Programma di aumento dello scaling:**
- Agli halving 1, 3, 7, 15 e 31 (circa agli anni 4, 12, 28, 60 e 124) il livello minimo e il livello target aumentano ciascuno di 1
- Mantiene il margine di sicurezza tra i costi di creazione e lookup dei plot
- Livello massimo di scaling: 7 (target = min + 1, con il minimo limitato a 6)

**Implementazione:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Processo di mining

### 1. Recupero delle informazioni di mining

**Comando RPC:** `get_mining_info`

**Processo:**
1. Chiamare `GetNewBlockContext(chainman)` per ottenere lo stato corrente della blockchain
2. Calcolare i limiti dinamici di compressione per l'altezza corrente
3. Restituire i parametri di mining

**Risposta:**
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

Sono mostrati solo i campi specifici di PoCX. La risposta contiene anche i campi standard di `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` e, facoltativamente, `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementazione:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Note:**
- `cs_main` è mantenuto per tutta la durata della chiamata
- `target_quality` è sempre il valore massimo di uint64 (non utilizzato)
- `block_hash` è l'hash del tip; deve essere riportato in `submit_nonce` ed è l'indicatore di obsolescenza

### 2. Mining esterno

**Responsabilità del miner esterno:**
1. Leggere i file plot dal disco
2. Calcolare lo scoop basato sulla generation signature e sull'altezza
3. Trovare il nonce con la migliore deadline
4. Inviare al nodo tramite `submit_nonce`

**Formato dei file plot:**
- Basato sul formato POC2 (Burstcoin)
- Migliorato con correzioni di sicurezza e miglioramenti di scalabilità

**Implementazione del miner:** Esterno (es., basato su Scavenger)

### 3. Invio e validazione del nonce

**Comando RPC:** `submit_nonce`

**Parametri:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (opzionale)
```

- `raw_quality` è indicativo: il nodo ricalcola la qualità e non utilizza il valore inviato
- `coinbase_outputs` è una ripartizione opzionale dei pagamenti del pool, un array di `{address, amount_sat}`

**Risultato:** `{ "raw_quality": ..., "poc_time": ... }` (qualità calcolata e tempo di forging con Time Bending in secondi)

**Flusso di validazione (ordine ottimizzato):**

#### Passo 1: Validazione rapida del formato
```cpp
// Account ID: 40 caratteri hex = 20 byte
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 caratteri hex = 32 byte
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Passo 2: Acquisizione del contesto
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Restituisce: height, generation_signature, base_target, block_hash
```

**Locking:** `cs_main` acquisito brevemente durante l'acquisizione del contesto e la verifica del wallet

#### Passo 3: Validazione del contesto
```cpp
// Controllo dell'altezza
if (height != context.height) reject;

// Controllo dell'hash del blocco
if (block_hash != context.block_hash) reject;

// Controllo della generation signature
if (submitted_gen_sig != context.generation_signature) reject;

// Controllo del base target
if (base_target != context.base_target) reject;
```

#### Passo 4: Verifica del wallet
```cpp
// Determinare il firmatario effettivo (considerando le assegnazioni)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Cercare in ogni wallet caricato la chiave privata del firmatario effettivo
// haveAccountKey() restituisce Available, Locked o Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Supporto alle assegnazioni:** Il proprietario del plot può assegnare i diritti di forging a un altro indirizzo. Il wallet deve avere la chiave per il firmatario effettivo, non necessariamente per il proprietario del plot. È sufficiente un solo wallet con la chiave disponibile; un wallet bloccato viene segnalato separatamente, in modo che l'operatore possa sbloccarlo.

#### Passo 5: Validazione della compressione
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Passo 6: Validazione della prova
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 byte
    block_height,
    nonce,
    seed,                // 32 byte
    compression,
    &result             // Output: qualità
);
```

**Algoritmo:**
1. Decodificare la generation signature da hex
2. Calcolare la qualità al livello di compressione specificato
3. Calcolare la deadline raw = quality / base_target (nessun controllo di soglia)
4. Restituire il valore di qualità raw

**Implementazione:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Passo 7: Calcolo del Time Bending
```cpp
// Deadline raw regolata per difficoltà (secondi)
uint64_t raw_deadline = quality / base_target;

// Deadline con Time Bending (secondi), restituita al miner come poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Formula del Time Bending:**
```
Y = scale * (X^(1/3))
dove:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Scopo:** Trasforma la distribuzione esponenziale in Weibull (forma k=3). Le soluzioni molto buone vengono forgiate più tardi (la rete ha tempo di scansionare i propri dischi) e le soluzioni scadenti vengono forgiate prima. Questo accorcia i blocchi lunghi mantenendo la media di 120 secondi.

**Implementazione:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Passo 8: Invio al forger
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // unico indicatore di obsolescenza
    coinbase_outputs  // ripartizione opzionale dei pagamenti del pool (vuoto = output singolo)
);
```

**Design basato su coda:**
- Invio aggiunto alla coda (rifiutato se la coda è piena — `MAX_QUEUE_SIZE` = 1000, errore `"Submission queue is full, please try again later"`)
- L'RPC ritorna immediatamente
- Il thread worker elabora in modo asincrono

**Implementazione:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Elaborazione della coda del forger

**Architettura:**
- Singolo thread worker persistente
- Coda di invio FIFO
- Stato di forging protetto da `m_forging_mutex` (scritto dal thread worker, letto dal callback di forging difensivo invocato dalla validazione)
- `cs_main` acquisito solo brevemente, mai mantenuto durante l'attesa

**Loop principale del thread worker:**
```cpp
while (!shutdown) {
    // 1. Richiesta di forging difensivo (priorità massima)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Controllare gli invii in coda
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Attendere la deadline o un nuovo invio
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // si risveglia almeno ogni 30 secondi
    }
}
```

**Forging difensivo:** Quando arriva un blocco concorrente per lo stesso tip, la validazione chiama `TryDefensiveForge()` tramite un callback registrato. Se la soluzione locale ha una qualità migliore (più bassa), il worker forgia immediatamente invece di attendere la propria deadline, e il blocco in arrivo viene rifiutato con `"pocx-defensive-forge"`. Vedere [Capitolo 5: Sincronizzazione temporale e sicurezza](5-timing-security.md#meccanismo-di-forging-difensivo).

**Logica ProcessSubmission:**
```
1. Ottenere contesto fresco: GetNewBlockContext(*chainman)

2. Controllo di obsolescenza (scarto silenzioso):
   - mismatch di block_hash → scarta (copre altezza, gen_sig e reorg)

3. Calcolare deadline con Time Bending:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Confronto della qualità (più bassa = migliore):
   - Se quality >= current_best per lo stesso tip → scarta

5. Aggiornare stato di forging:
   - Cancellare forging esistente (se trovato migliore)
   - Memorizzare: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Calcolare: forge_time = tip_block_time + deadline
   - Memorizzare hash del tip per rilevamento reorg
```

**Implementazione:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Attesa della deadline e forging del blocco

**WaitForDeadlineOrNewSubmission:**

**Condizioni di attesa:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Quando la deadline è raggiunta - Validazione del contesto fresco:**
```
1. Ottenere contesto corrente: GetNewBlockContext(*chainman)

2. Validazione dell'hash del tip (copre altezza, gen_sig e reorg):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Caso limite del base target:
   if (forging_base_target != current_base_target) {
       // Ricalcolare deadline con nuovo base target
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Attendere di nuovo
   }

4. Tutto valido → ForgeBlock()
```

**Processo ForgeBlock:**

```
1. Determinare firmatario effettivo (supporto assegnazioni):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Creare script coinbase:
   coinbase_script = P2WPKH(effective_signer);  // Paga al firmatario effettivo

3. Creare template del blocco:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Ripartizione opzionale dei pagamenti del pool:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // il resto va al firmatario effettivo

5. Aggiungere prova PoCX:
   block.pocxProof.account_id = plot_address;    // Indirizzo del plot originale
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Ricalcolare merkle root:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Solo forging difensivo: spostare nTime in avanti fino alla deadline originale (prima della firma)

8. Firmare il blocco (wallet->signPoCXBlock):
   // Usare la chiave del firmatario effettivo (può essere diversa dal proprietario del plot)
   block.vchPubKey = effective_signer_pubkey;    // impostata per prima, l'hash del blocco la include
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Inviare alla catena:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Gestione del risultato:
   if (accepted) {
       log_success();
       reset_forging_state();  // Pronto per il prossimo blocco
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementazione:**
- Orchestrazione: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Passi 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Firma: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Decisioni di design chiave:**
- Per impostazione predefinita il coinbase paga al firmatario effettivo (un solo output, rispetta le assegnazioni); una ripartizione opzionale `coinbase_outputs` paga gli output elencati e invia il resto al firmatario effettivo. La destinazione del coinbase non è imposta dal consenso
- La prova contiene l'indirizzo del plot originale (per la validazione)
- La firma dalla chiave del firmatario effettivo (prova di proprietà)
- La creazione del template include automaticamente le transazioni dalla mempool

---

## Validazione dei blocchi

### Flusso di validazione dei blocchi in arrivo

Quando un blocco viene ricevuto dalla rete o inviato localmente, subisce la validazione in più fasi:

### Fase 1: Validazione dell'header (CheckBlockHeader)

**Validazione senza contesto:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**Validazione PoCX (quando ENABLE_POCX è definito, fCheckPOW è impostato e l'altezza è > 0):**

1. **Validazione della firma**: Verificare la firma del blocco tramite `VerifyPoCXBlockCompactSignature()` (errore: `"bad-pocx-sig"`)
2. **Controllo dell'intervallo di compressione**: Verificare che `compression` rientri nei limiti di `GetPoCXCompressionBounds()` (errore: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Validazione completa della prova PoC tramite `ValidateProofOfCapacity()` (errore: `"bad-pocx-proof"`)
4. **Corrispondenza della qualità**: La qualità inviata deve corrispondere alla qualità calcolata (errore: `"bad-pocx-quality-mismatch"`)

I passi 3 e 4 vengono saltati quando `skip_pocx_proof` è impostato, cioè quando la prova dell'header è già stata validata (validazione in batch durante la sincronizzazione degli header, `src/pocx/consensus/batch_validation.cpp`). Su regtest viene accettata al loro posto una prova sintetica deterministica (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementazione:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Fase 2: Validazione del blocco (CheckBlock)

**Valida:**
- Correttezza del merkle root
- Validità delle transazioni
- Requisiti del coinbase
- Limiti di dimensione del blocco
- Regole di consenso standard di Bitcoin

**Implementazione:** `src/validation.cpp:CheckBlock()`

### Fase 3: Validazione contestuale dell'header (ContextualCheckBlockHeader)

**Validazione specifica PoCX:**

```cpp
#ifdef ENABLE_POCX
    // Passo 1: Validare l'altezza del blocco
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Passo 2: Validare la generation signature
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Passo 3: Validare il base target
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Passo 4: Timestamp non troppo avanti nel futuro (MAX_FUTURE_BLOCK_TIME = 15 secondi)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Passo 5: Il timestamp non torna indietro
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Passo 6: Verificare il timing della deadline (deadline con Time Bending <= tempo trascorso)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Passo 7: Forging difensivo (non è una regola di validità, il peer non viene penalizzato)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Passi di validazione:**
1. **Altezza:** Deve essere l'altezza precedente + 1
2. **Generation signature:** Deve corrispondere al valore calcolato dal blocco precedente
3. **Base target:** Deve corrispondere al valore pre-calcolato dal blocco precedente
4. **Limite nel futuro:** Timestamp al massimo 15 secondi avanti rispetto all'orologio locale
5. **Tempo monotono:** Timestamp non anteriore a quello del blocco precedente
6. **Timing della deadline:** La deadline con Time Bending deve essere ≤ tempo trascorso
7. **Forging difensivo:** Il blocco viene rifiutato se il forger locale ha una soluzione migliore per lo stesso tip (vedere [Capitolo 5](5-timing-security.md#meccanismo-di-forging-difensivo))

**Implementazione:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Fase 4: Connessione del blocco (ConnectBlock)

**Validazione contestuale completa:**

```cpp
#ifdef ENABLE_POCX
    // Validazione estesa della firma con supporto assegnazioni
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Validazione estesa della firma:**
1. Eseguire la validazione base della firma
2. Estrarre l'account ID dalla pubkey recuperata
3. Ottenere il firmatario effettivo per l'indirizzo del plot: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verificare che l'account della pubkey corrisponda al firmatario effettivo

**Logica delle assegnazioni:**
```cpp
// Funzione pura: il chiamante risolve l'assegnazione tramite
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) e la passa come argomento
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Restituisce il firmatario assegnato
    }

    return plotAddress;  // Nessuna assegnazione - il proprietario del plot firma
}
```

**Implementazione:**
- Connessione: `src/validation.cpp:ConnectBlock()`
- Validazione estesa: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Logica delle assegnazioni: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Fase 5: Attivazione della catena

**Flusso ProcessNewBlock:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validare e memorizzare su disco
    2. ActivateBestChain → Aggiornare il tip della catena se questa è la catena migliore
    3. Notificare la rete del nuovo blocco
```

**Implementazione:** `src/validation.cpp:ProcessNewBlock()`

### Riepilogo della validazione

**Percorso di validazione completo:**
```
Ricezione blocco
    ↓
CheckBlockHeader (firma, compressione, prova PoC, corrispondenza della qualità)
    ↓
CheckBlock (transazioni, merkle)
    ↓
ContextualCheckBlockHeader (altezza, gen sig, base target, deadline)
    ↓
ConnectBlock (firma estesa con assegnazioni, transizioni di stato)
    ↓
ActivateBestChain (gestione reorg, estensione della catena)
    ↓
Propagazione nella rete
```

---

## Sistema di assegnazioni

### Panoramica

Le assegnazioni permettono ai proprietari dei plot di delegare i diritti di forging ad altri indirizzi mantenendo la proprietà del plot.

**Casi d'uso:**
- Mining in pool (i plot vengono assegnati all'indirizzo del pool)
- Cold storage (chiave di mining separata dalla proprietà del plot)
- Mining multi-party (infrastruttura condivisa)

### Architettura delle assegnazioni

**Design solo OP_RETURN:**
- Le assegnazioni sono memorizzate in output OP_RETURN (nessun UTXO)
- Nessun requisito di spesa (nessun dust, nessuna fee per mantenere)
- Tracciate nello stato esteso di CCoinsViewCache
- Attivate dopo un periodo di ritardo (default: 30 blocchi; 4 su regtest)

**Stati delle assegnazioni:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Nessuna assegnazione esiste
    ASSIGNING = 1,   // Assegnazione in attesa di attivazione (periodo di ritardo)
    ASSIGNED = 2,    // Assegnazione attiva, forging permesso
    REVOKING = 3,    // Revoca in attesa (periodo di ritardo, ancora attiva)
    REVOKED = 4      // Revoca completa, assegnazione non più attiva
};
```

### Creazione delle assegnazioni

**Formato della transazione:**
```cpp
Transaction {
    inputs: [...]  // almeno un input P2WPKH dall'indirizzo del plot (dimostra la proprietà)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // un unico push da 44 byte (ASSIGNMENT_MARKER)
    ]
}
```

**Regole di validazione:**
1. L'input deve essere firmato dal proprietario del plot (dimostra la proprietà): un input P2WPKH dall'indirizzo del plot firmato con SIGHASH_ALL semplice
2. L'OP_RETURN contiene dati di assegnazione validi
3. Il plot deve essere UNASSIGNED o REVOKED
4. Nessuna assegnazione duplicata pendente nella mempool, e al massimo un'assegnazione per plot in un blocco
5. Fee minima della transazione pagata

**Attivazione:**
- L'assegnazione diventa ASSIGNING all'altezza di conferma
- Diventa ASSIGNED dopo il periodo di ritardo (4 blocchi regtest, 30 blocchi mainnet)
- Il ritardo previene rapide riassegnazioni durante le competizioni per i blocchi

**Implementazione:** `src/pocx/assignments/opcodes.h`, validazione in ConnectBlock

### Revoca delle assegnazioni

**Formato della transazione:**
```cpp
Transaction {
    inputs: [...]  // almeno un input P2WPKH dall'indirizzo del plot (dimostra la proprietà)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // un unico push da 24 byte (REVOCATION_MARKER)
    ]
}
```

**Regole di validazione:**
1. Stessa prova di proprietà richiesta per le assegnazioni
2. Il plot deve essere ASSIGNED (errore: `"cannot-revoke-inactive"`); un'assegnazione ancora nel suo ritardo di attivazione non può essere revocata
3. Al massimo una revoca per plot in un blocco, e non nello stesso blocco di un'assegnazione per quel plot

**Effetto:**
- Lo stato passa a REVOKING
- Dopo `nForgingRevocationDelay` blocchi (720 mainnet, 8 regtest), passa a REVOKED
- Il proprietario del plot può forgiare di nuovo dopo che la revoca è diventata effettiva
- Successivamente è possibile creare una nuova assegnazione

### Validazione delle assegnazioni durante il mining

**Determinazione del firmatario effettivo:**
```cpp
// Nella validazione di submit_nonce
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Nel forging del blocco
coinbase_script = P2WPKH(effective_signer);  // La ricompensa va qui per impostazione predefinita

// Nella firma del blocco
signature = effective_signer_key.SignCompact(hash);  // Deve firmare con il firmatario effettivo
```

**Validazione del blocco:**
```cpp
// In VerifyPoCXBlockCompactSignature (estesa)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Proprietà chiave:**
- La prova contiene sempre l'indirizzo del plot originale
- La firma deve essere del firmatario effettivo
- Per impostazione predefinita il coinbase paga al firmatario effettivo (ripartizione opzionale `coinbase_outputs`, il resto al firmatario effettivo; non imposto dal consenso)
- La validazione usa lo stato dell'assegnazione all'altezza del blocco

---

## Propagazione nella rete

### Annuncio del blocco

**Protocollo P2P standard di Bitcoin:**
1. Il blocco forgiato viene inviato tramite `ProcessNewBlock()`
2. Il blocco viene validato e aggiunto alla catena
3. Notifica della rete: `m_options.signals->BlockConnected()`
4. Il layer P2P trasmette il blocco ai peer

**Implementazione:** net_processing standard di Bitcoin Core

### Relay dei blocchi

**Compact Blocks (BIP 152):**
- Usato per la propagazione efficiente dei blocchi
- Inizialmente vengono inviati solo gli ID delle transazioni
- I peer richiedono le transazioni mancanti

**Full Block Relay:**
- Fallback quando i compact block falliscono
- Dati completi del blocco trasmessi

### Riorganizzazioni della catena

**Gestione delle riorganizzazioni:**
```cpp
// Nel thread worker del forger
if (current_tip_hash != stored_tip_hash) {
    // Rilevata riorganizzazione della catena
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**A livello di blockchain:**
- Gestione standard delle riorganizzazioni di Bitcoin Core
- La catena migliore è determinata dal chainwork
- I blocchi disconnessi vengono restituiti alla mempool

---

## Dettagli tecnici

### Prevenzione dei deadlock

**Pattern deadlock ABBA (prevenuto):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Soluzione:**
1. **submit_nonce:** `cs_main` acquisito brevemente due volte, mai mantenuto durante la validazione della prova
   - `GetNewBlockContext()` gestisce il locking internamente
   - Seconda breve acquisizione per la ricerca dell'assegnazione
   - Tutta la validazione prima dell'invio al forger

2. **Forger:** Architettura basata su coda
   - Singolo thread worker (join allo shutdown)
   - Contesto fresco ad ogni accesso
   - `cs_main` acquisito solo per brevi ricerche del tip, mai mentre si detiene `cs_wallet`

3. **Controlli wallet:** Eseguiti prima delle operazioni costose
   - Rifiuto anticipato se nessuna chiave disponibile
   - Separato dall'accesso allo stato della blockchain

### Ottimizzazioni delle prestazioni

**Validazione fail-fast:**
```
1. Controlli di formato (immediati)
2. Validazione del contesto (leggera)
3. Verifica del wallet (locale)
4. Validazione della prova (costosa, SIMD)
```

**Singolo fetch del contesto:**
- Una chiamata `GetNewBlockContext()` per invio
- Cache dei risultati per controlli multipli
- Un'ulteriore breve acquisizione di cs_main (ricerca dell'assegnazione nell'RPC, tempo del tip nel forger)

**Efficienza della coda:**
- Struttura di invio leggera
- Nessun base_target/deadline nella coda (ricalcolati freschi)
- Impronta di memoria minima

### Gestione dell'obsolescenza

**Design del forger "stupido":**
- Nessuna sottoscrizione agli eventi dell'interfaccia di validazione (l'unico hook è il callback di forging difensivo invocato dalla validazione dell'header)
- Validazione lazy quando necessaria
- Scarto silenzioso degli invii obsoleti

**Benefici:**
- Architettura semplice
- Nessuna sincronizzazione complessa
- Robusto contro casi limite

**Casi limite gestiti:**
- Cambiamenti dell'hash del tip (nuovo blocco, nuova altezza, nuova generation signature) → scarta
- Cambiamenti del base target → ricalcola deadline
- Riorganizzazioni → resetta stato di forging

### Dettagli crittografici

**Generation Signature:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Hash della firma del blocco:**
```cpp
// Usa HashWriter (double-SHA256) con la serializzazione di Bitcoin (stringhe con prefisso di lunghezza)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // double-SHA256
```

**Formato della firma compatta:**
- 65 byte: [recovery_id][r][s]
- Permette il recupero della chiave pubblica
- Usato per l'efficienza dello spazio

**Account ID:**
- HASH160 da 20 byte della chiave pubblica compressa
- Stesso hash della chiave da 20 byte di un witness program P2WPKH; PoCX accetta solo indirizzi P2WPKH (bech32)

### Limitazioni note

1. Nessuna metrica delle prestazioni (tassi di invio, distribuzioni delle deadline)
2. Nessuna categorizzazione dettagliata degli errori per i miner
3. Interrogazione limitata dello stato del forger (deadline corrente, profondità della coda)

---

## Riferimenti al codice

**Implementazioni core:**
- Interfaccia RPC: `src/pocx/rpc/mining.cpp`
- Coda del forger: `src/pocx/mining/scheduler.cpp`
- Validazione della prova: `src/pocx/consensus/proof.cpp`
- Validazione della firma: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Validazione del blocco: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Logica delle assegnazioni: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Gestione del contesto: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Strutture dati:**
- Formato del blocco: `src/primitives/block.h`
- Parametri di consenso: `src/consensus/params.h`
- Tracciamento delle assegnazioni: `src/coins.h` (estensioni CCoinsViewCache)

---

## Appendice: Specifiche degli algoritmi

### Formula del Time Bending

**Definizione matematica:**
```
raw_deadline = quality / base_target  (raw)

time_bended_deadline = scale * (raw_deadline)^(1/3)

dove:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementazione:**
- Aritmetica a virgola fissa (formato Q42)
- Calcolo della radice cubica solo con interi
- Ottimizzato per aritmetica a 256 bit

### Calcolo della qualità

**Processo:**
1. Derivare l'indice dello scoop (0–4095) dalla generation signature e dall'altezza
2. Ottenere quello scoop del nonce al livello di scaling dichiarato: un miner lo legge dal plot, un validatore lo rigenera (XOR di 2^livello nonce base)
3. Hash: `Shabal256Lite(scoop_data, generation_signature)`
4. Il risultato è la qualità (più bassa è, meglio è)

**Scaling:**
- Livello X0: baseline POC2 (teorico)
- Livello X1: baseline XOR-transpose
- Livello Xn: 2^(n-1) × lavoro X1 incorporato
- Scaling più alto = più lavoro di generazione del plot

### Regolazione del base target

**Regolazione ad ogni blocco:**
1. Calcolare la media mobile dei base target recenti
2. Calcolare il timespan effettivo vs. timespan target per la finestra mobile
3. Regolare il base target proporzionalmente
4. Limitare per prevenire oscillazioni estreme

**Formula:**
```
avg_base_target = moving_average(base target recenti)

// Correzione ibrida: tempo reale corretto con le deadline con Time Bending
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target di ciascun blocco della finestra (la sua deadline raw, senza Time Bending)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% di prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // mai più facile del genesis
new_base_target = max(new_base_target, 1)
```

Il blocco successivo al genesis utilizza il base target del genesis invariato.

---

*Questa documentazione riflette l'implementazione del consenso PoCX alla versione v31.3.1-pocx (dicembre 2026).*

---

[← Precedente: Formato dei plot](2-plot-format.md) | [📘 Indice](index.md) | [Successivo: Assegnazioni di forging →](4-forging-assignments.md)
