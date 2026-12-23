[← Zurück: Plot-Format](2-plot-format.md) | [Inhaltsverzeichnis](index.md) | [Weiter: Forging-Zuweisungen →](4-forging-assignments.md)

---

# Kapitel 3: Bitcoin-PoCX Konsens- und Mining-Prozess

Vollständige technische Spezifikation des PoCX (Proof of Capacity neXt generation) Konsensmechanismus und Mining-Prozesses, integriert in Bitcoin Core.

---

## Inhaltsverzeichnis

1. [Übersicht](#übersicht)
2. [Konsensarchitektur](#konsensarchitektur)
3. [Mining-Prozess](#mining-prozess)
4. [Blockvalidierung](#blockvalidierung)
5. [Zuweisungssystem](#zuweisungssystem)
6. [Netzwerkpropagation](#netzwerkpropagation)
7. [Technische Details](#technische-details)
8. [Anhang: Algorithmusspezifikationen](#anhang-algorithmusspezifikationen)

---

## Übersicht

Bitcoin-PoCX implementiert einen reinen Proof of Capacity Konsensmechanismus als vollständigen Ersatz für Bitcoins Proof of Work. Dies ist eine neue Chain ohne Rückwärtskompatibilitätsanforderungen.

**Kerneigenschaften:**
- **Energieeffizient:** Mining verwendet vorab generierte Plot-Dateien anstelle von rechnerischem Hashen
- **Time-Bended Deadlines:** Verteilungstransformation (exponentiell→Weibull, shape k=3) reduziert die Blockzeit-Varianz bei unverändertem 120-Sekunden-Durchschnitt
- **Zuweisungsunterstützung:** Plot-Besitzer können Forging-Rechte an andere Adressen delegieren
- **Native C++-Integration:** Kryptografische Algorithmen in C++ für Konsensvalidierung implementiert

**Mining-Ablauf:**
```
Externer Miner → get_mining_info → Nonce berechnen → submit_nonce →
Forger-Warteschlange → Deadline-Wartezeit → Block-Forging → Netzwerkpropagation →
Blockvalidierung → Chain-Erweiterung
```

---

## Konsensarchitektur

### Blockstruktur

PoCX-Blöcke erweitern Bitcoins Blockstruktur mit zusätzlichen Konsensfeldern:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plot-Seed (32 Bytes)
    std::array<uint8_t, 20> account_id;       // Plot-Adresse (20-Byte hash160)
    uint32_t compression;                     // Skalierungsstufe; muss für die Blockhöhe innerhalb von [Minimum, Ziel] liegen (derzeit 1-2, höchstens 7)
    uint64_t nonce;                           // Mining-Nonce (64-bit)
    uint64_t quality;                         // Beanspruchte Qualität (PoC-Hash-Ausgabe)
};

class CBlockHeader {
    // Standard Bitcoin-Felder
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX-Konsensfelder (ersetzen nBits und nNonce)
    int nHeight;                              // Blockhöhe (kontextfreie Validierung)
    uint256 generationSignature;              // Generierungssignatur (Mining-Entropie)
    uint64_t nBaseTarget;                     // Schwierigkeitsparameter (inverse Schwierigkeit)
    PoCXProof pocxProof;                      // Mining-Beweis

    // Blocksignaturfelder
    std::array<uint8_t, 33> vchPubKey;        // Komprimierter öffentlicher Schlüssel (33 Bytes)
    std::array<uint8_t, 65> vchSignature;     // Kompakte Signatur (65 Bytes)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transaktionen
};
```

**Hinweis:** Die Signatur (`vchSignature`) wird von der Block-Hash-Berechnung ausgeschlossen, um Veränderbarkeit zu verhindern.

**Implementierung:** `src/primitives/block.h`

### Generierungssignatur

Die Generierungssignatur erzeugt Mining-Entropie und verhindert Vorberechnungsangriffe.

**Berechnung:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesis-Block:** Verwendet eine fest kodierte initiale Generierungssignatur

**Implementierung:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (aufgerufen aus `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Basisziel (Schwierigkeit)

Das Basisziel ist der Kehrwert der Schwierigkeit – höhere Werte bedeuten einfacheres Mining.

**Anpassungsalgorithmus:**
- Ziel-Blockzeit: 120 Sekunden (alle Netzwerke)
- Anpassungsintervall: Jeder Block
- Verwendet gleitenden Durchschnitt der letzten Basisziele
- Begrenzt, um extreme Schwierigkeitsschwankungen zu verhindern

**Implementierung:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (berechnet in `src/node/blockstorage.cpp` beim Anlegen eines Blockindex-Eintrags und als `CBlockIndex::nNextBaseTarget` zwischengespeichert); Fenstergröße in `src/consensus/params.h`

### Skalierungsstufen

PoCX unterstützt skalierbares Proof-of-Work in Plot-Dateien durch Skalierungsstufen (Xn).

In Code, RPC-Feldern und Fehlernamen heißt die Skalierungsstufe *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Beide Wörter bedeuten dasselbe.

**Dynamische Grenzen:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimal akzeptierte Stufe
    uint32_t nPoCXTargetCompression;  // Empfohlene Stufe
};
```

**Zeitplan für Skalierungserhöhung:**
- Bei den Halvings 1, 3, 7, 15 und 31 (etwa in den Jahren 4, 12, 28, 60 und 124) steigen die minimale Stufe und die Ziel-Stufe jeweils um 1
- Erhält Sicherheitsmarge zwischen Plot-Erstellungs- und Lookup-Kosten
- Maximale Skalierungsstufe: 7 (Ziel = Minimum + 1, wobei das Minimum bei 6 gedeckelt ist)

**Implementierung:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Mining-Prozess

### 1. Mining-Informationsabruf

**RPC-Befehl:** `get_mining_info`

**Prozess:**
1. Rufe `GetNewBlockContext(chainman)` auf, um aktuellen Blockchain-Status zu holen
2. Berechne dynamische Kompressionsgrenzen für aktuelle Höhe
3. Gib Mining-Parameter zurück

**Antwort:**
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

Es werden nur die PoCX-spezifischen Felder gezeigt. Die Antwort enthält außerdem die Standardfelder von `getmininginfo`: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` sowie optional `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementierung:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Hinweise:**
- `cs_main` wird für die Dauer des Aufrufs gehalten
- `target_quality` ist immer das uint64-Maximum (ungenutzt)
- `block_hash` ist der Tip-Hash; er muss in `submit_nonce` zurückgegeben werden und ist der Veraltungsindikator

### 2. Externes Mining

**Verantwortlichkeiten des externen Miners:**
1. Plot-Dateien von Festplatte lesen
2. Scoop basierend auf Generierungssignatur und Höhe berechnen
3. Nonce mit bester Deadline finden
4. An Node via `submit_nonce` übermitteln

**Plot-Dateiformat:**
- Basiert auf POC2-Format (Burstcoin)
- Erweitert mit Sicherheitskorrekturen und Skalierbarkeitsverbesserungen

**Miner-Implementierung:** Extern (z.B. basierend auf Scavenger)

### 3. Nonce-Übermittlung und Validierung

**RPC-Befehl:** `submit_nonce`

**Parameter:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (optional)
```

- `raw_quality` ist nur informativ: Der Node berechnet die Qualität neu und verwendet den übermittelten Wert nicht
- `coinbase_outputs` ist eine optionale Aufteilung der Pool-Auszahlung, ein Array von `{address, amount_sat}`

**Ergebnis:** `{ "raw_quality": ..., "poc_time": ... }` (berechnete Qualität und Time-Bended Forging-Zeit in Sekunden)

**Validierungsablauf (optimierte Reihenfolge):**

#### Schritt 1: Schnelle Formatvalidierung
```cpp
// Konto-ID: 40 Hex-Zeichen = 20 Bytes
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 Hex-Zeichen = 32 Bytes
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Schritt 2: Kontexterfassung
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Gibt zurück: height, generation_signature, base_target, block_hash
```

**Sperrung:** `cs_main` wird während der Kontexterfassung und der Wallet-Verifikation kurz erfasst

#### Schritt 3: Kontextvalidierung
```cpp
// Höhenprüfung
if (height != context.height) reject;

// Blockhash-Prüfung
if (block_hash != context.block_hash) reject;

// Generierungssignaturprüfung
if (submitted_gen_sig != context.generation_signature) reject;

// Basisziel-Prüfung
if (base_target != context.base_target) reject;
```

#### Schritt 4: Wallet-Verifikation
```cpp
// Effektiven Unterzeichner bestimmen (unter Berücksichtigung von Zuweisungen)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Jedes geladene Wallet auf den privaten Schlüssel des effektiven Unterzeichners prüfen
// haveAccountKey() gibt Available, Locked oder Absent zurück
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Zuweisungsunterstützung:** Plot-Besitzer kann Forging-Rechte an eine andere Adresse zuweisen. Wallet muss Schlüssel für den effektiven Unterzeichner haben, nicht unbedingt den Plot-Besitzer. Ein Wallet mit verfügbarem Schlüssel genügt; ein gesperrtes Wallet wird gesondert gemeldet, damit der Betreiber es entsperren kann.

#### Schritt 5: Kompressionsvalidierung
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Schritt 6: Beweisvalidierung
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 Bytes
    block_height,
    nonce,
    seed,                // 32 Bytes
    compression,
    &result             // Ausgabe: Qualität
);
```

**Algorithmus:**
1. Generierungssignatur aus Hex dekodieren
2. Qualität auf der angegebenen Skalierungsstufe berechnen
3. Rohe Deadline berechnen = quality / base_target (keine Schwellenwertprüfung)
4. Rohen Qualitätswert zurückgeben

**Implementierung:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Schritt 7: Time-Bending-Berechnung
```cpp
// Roh schwierigkeitsangepasste Deadline (Sekunden)
uint64_t raw_deadline = quality / base_target;

// Time-Bended Deadline (Sekunden), wird dem Miner als poc_time zurückgegeben
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Time-Bending-Formel:**
```
Y = scale * (X^(1/3))
wobei:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Zweck:** Transformiert Exponential- zu Weibull-Verteilung (shape k=3). Sehr gute Lösungen werden später geschmiedet (das Netzwerk hat Zeit, seine Festplatten zu scannen), schlechte Lösungen früher. Das verkürzt lange Blöcke bei unverändertem 120-Sekunden-Durchschnitt.

**Implementierung:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Schritt 8: Forger-Übermittlung
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // einziger Veraltungsindikator
    coinbase_outputs  // optionale Aufteilung der Pool-Auszahlung (leer = einzelne Ausgabe)
);
```

**Warteschlangen-basiertes Design:**
- Übermittlung wird in die Warteschlange eingereiht (abgelehnt, wenn die Warteschlange voll ist — `MAX_QUEUE_SIZE` = 1000, Fehler `"Submission queue is full, please try again later"`)
- RPC kehrt sofort zurück
- Worker-Thread verarbeitet asynchron

**Implementierung:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Forger-Warteschlangenverarbeitung

**Architektur:**
- Einzelner persistenter Worker-Thread
- FIFO-Übermittlungswarteschlange
- Forging-Zustand durch `m_forging_mutex` geschützt (vom Worker-Thread geschrieben, vom Defensive-Forge-Callback aus der Validierung gelesen)
- `cs_main` nur kurz erfasst, nie während des Wartens gehalten

**Worker-Thread-Hauptschleife:**
```cpp
while (!shutdown) {
    // 1. Defensive-Forge-Anforderung (höchste Priorität)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Auf Warteschlangenübermittlungen prüfen
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Auf Deadline oder neue Übermittlung warten
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // wacht mindestens alle 30 Sekunden auf
    }
}
```

**Defensives Forging:** Wenn ein konkurrierender Block für denselben Tip eintrifft, ruft die Validierung über einen registrierten Callback `TryDefensiveForge()` auf. Hat die lokale Lösung die bessere (niedrigere) Qualität, schmiedet der Worker sofort, anstatt auf seine Deadline zu warten, und der eingehende Block wird mit `"pocx-defensive-forge"` abgelehnt. Siehe [Kapitel 5: Zeitsynchronisation und Sicherheit](5-timing-security.md#defensiver-forging-mechanismus).

**ProcessSubmission-Logik:**
```
1. Frischen Kontext holen: GetNewBlockContext(*chainman)

2. Veraltungsprüfung (stilles Verwerfen):
   - block_hash stimmt nicht überein → verwerfen (deckt Höhe, gen_sig und Reorgs ab)

3. Time-Bended Deadline berechnen:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Qualitätsvergleich (niedriger = besser):
   - Falls quality >= current_best für denselben Tip → verwerfen

5. Forging-Zustand aktualisieren:
   - Bestehendes Forging abbrechen (falls besseres gefunden)
   - Speichern: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Berechnen: forge_time = tip_block_time + deadline
   - Tip-Hash für Reorg-Erkennung speichern
```

**Implementierung:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Deadline-Wartezeit und Block-Forging

**WaitForDeadlineOrNewSubmission:**

**Wartebedingungen:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Bei erreichter Deadline - Frische Kontextvalidierung:**
```
1. Aktuellen Kontext holen: GetNewBlockContext(*chainman)

2. Tip-Hash-Validierung (deckt Höhe, gen_sig und Reorgs ab):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Basisziel-Grenzfall:
   if (forging_base_target != current_base_target) {
       // Deadline mit neuem Basisziel neu berechnen
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Erneut warten
   }

4. Alles gültig → ForgeBlock()
```

**ForgeBlock-Prozess:**

```
1. Effektiven Unterzeichner bestimmen (Zuweisungsunterstützung):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Coinbase-Skript erstellen:
   coinbase_script = P2WPKH(effective_signer);  // Zahlt an effektiven Unterzeichner

3. Blockvorlage erstellen:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Optionale Aufteilung der Pool-Auszahlung:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // Rest an effektiven Unterzeichner

5. PoCX-Beweis hinzufügen:
   block.pocxProof.account_id = plot_address;    // Ursprüngliche Plot-Adresse
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Merkle-Root neu berechnen:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Nur bei defensivem Forging: nTime auf die ursprüngliche Deadline vorstellen (vor dem Signieren)

8. Block signieren (wallet->signPoCXBlock):
   // Schlüssel des effektiven Unterzeichners verwenden (kann vom Plot-Besitzer abweichen)
   block.vchPubKey = effective_signer_pubkey;    // zuerst setzen, der Block-Hash deckt ihn ab
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. An Chain übermitteln:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Ergebnisbehandlung:
   if (accepted) {
       log_success();
       reset_forging_state();  // Bereit für nächsten Block
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementierung:**
- Orchestrierung: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Schritte 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Signierung: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Wichtige Designentscheidungen:**
- Coinbase zahlt standardmäßig an den effektiven Unterzeichner (eine Ausgabe, respektiert Zuweisungen); eine optionale `coinbase_outputs`-Aufteilung bezahlt die aufgeführten Ausgaben und sendet den Rest an den effektiven Unterzeichner. Das Coinbase-Ziel wird nicht per Konsens erzwungen
- Beweis enthält ursprüngliche Plot-Adresse (für Validierung)
- Signatur vom Schlüssel des effektiven Unterzeichners (Eigentumsnachweis)
- Vorlagenerstellung schließt Mempool-Transaktionen automatisch ein

---

## Blockvalidierung

### Eingehende Blockvalidierung

Wenn ein Block vom Netzwerk empfangen oder lokal übermittelt wird, durchläuft er Validierung in mehreren Stufen:

### Stufe 1: Header-Validierung (CheckBlockHeader)

**Kontextfreie Validierung:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX-Validierung (wenn ENABLE_POCX definiert, fCheckPOW gesetzt und Höhe > 0):**

1. **Signaturvalidierung**: Blocksignatur über `VerifyPoCXBlockCompactSignature()` verifizieren (Fehler: `"bad-pocx-sig"`)
2. **Prüfung des Kompressionsbereichs**: Verifizieren, dass `compression` innerhalb der Grenzen aus `GetPoCXCompressionBounds()` liegt (Fehler: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Vollständige PoC-Beweisvalidierung über `ValidateProofOfCapacity()` (Fehler: `"bad-pocx-proof"`)
4. **Qualitätsübereinstimmung**: Die übermittelte Qualität muss mit der berechneten Qualität übereinstimmen (Fehler: `"bad-pocx-quality-mismatch"`)

Die Schritte 3 und 4 werden übersprungen, wenn `skip_pocx_proof` gesetzt ist, d.h. der Beweis des Headers bereits validiert wurde (Batch-Validierung während der Header-Synchronisation, `src/pocx/consensus/batch_validation.cpp`). Auf Regtest wird an ihrer Stelle ein deterministischer synthetischer Beweis akzeptiert (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementierung:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Stufe 2: Block-Validierung (CheckBlock)

**Validiert:**
- Merkle-Root-Korrektheit
- Transaktionsgültigkeit
- Coinbase-Anforderungen
- Blockgrößenlimits
- Standard Bitcoin-Konsensregeln

**Implementierung:** `src/validation.cpp:CheckBlock()`

### Stufe 3: Kontextuelle Header-Validierung (ContextualCheckBlockHeader)

**PoCX-spezifische Validierung:**

```cpp
#ifdef ENABLE_POCX
    // Schritt 1: Blockhöhe validieren
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Schritt 2: Generierungssignatur validieren
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Schritt 3: Basisziel validieren
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Schritt 4: Zeitstempel nicht zu weit in der Zukunft (MAX_FUTURE_BLOCK_TIME = 15 Sekunden)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Schritt 5: Zeitstempel läuft nicht rückwärts
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Schritt 6: Deadline-Timing verifizieren (Time-Bended Deadline <= verstrichene Zeit)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Schritt 7: Defensives Forging (keine Gültigkeitsregel, Peer wird nicht bestraft)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Validierungsschritte:**
1. **Höhe:** Muss vorherige Höhe + 1 sein
2. **Generierungssignatur:** Muss mit dem aus dem vorherigen Block berechneten Wert übereinstimmen
3. **Basisziel:** Muss mit dem vorab berechneten Wert aus dem vorherigen Block übereinstimmen
4. **Zukunftsgrenze:** Zeitstempel höchstens 15 Sekunden vor der lokalen Uhr
5. **Monotone Zeit:** Zeitstempel nicht früher als der des vorherigen Blocks
6. **Deadline-Timing:** Time-Bended Deadline muss ≤ verstrichene Zeit sein
7. **Defensives Forging:** Block wird zurückgewiesen, wenn der lokale Forger eine bessere Lösung für denselben Tip hält (siehe [Kapitel 5](5-timing-security.md#defensiver-forging-mechanismus))

**Implementierung:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Stufe 4: Block-Verbindung (ConnectBlock)

**Vollständige kontextuelle Validierung:**

```cpp
#ifdef ENABLE_POCX
    // Erweiterte Signaturvalidierung mit Zuweisungsunterstützung
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Erweiterte Signaturvalidierung:**
1. Basis-Signaturvalidierung durchführen
2. Konto-ID aus wiederhergestelltem Pubkey extrahieren
3. Effektiven Unterzeichner für Plot-Adresse holen: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verifizieren, dass Pubkey-Konto mit effektivem Unterzeichner übereinstimmt

**Zuweisungslogik:**
```cpp
// Reine Funktion: Der Aufrufer löst die Zuweisung über
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) auf und übergibt sie
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Zugewiesenen Unterzeichner zurückgeben
    }

    return plotAddress;  // Keine Zuweisung - Plot-Besitzer signiert
}
```

**Implementierung:**
- Verbindung: `src/validation.cpp:ConnectBlock()`
- Erweiterte Validierung: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Zuweisungslogik: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Stufe 5: Chain-Aktivierung

**ProcessNewBlock-Ablauf:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validieren und auf Festplatte speichern
    2. ActivateBestChain → Chain-Tip aktualisieren, falls beste Chain
    3. Netzwerk über neuen Block benachrichtigen
```

**Implementierung:** `src/validation.cpp:ProcessNewBlock()`

### Validierungszusammenfassung

**Vollständiger Validierungspfad:**
```
Block empfangen
    ↓
CheckBlockHeader (Signatur, Kompression, PoC-Beweis, Qualitätsübereinstimmung)
    ↓
CheckBlock (Transaktionen, Merkle)
    ↓
ContextualCheckBlockHeader (Höhe, Gen-Sig, Basisziel, Deadline)
    ↓
ConnectBlock (Erweiterte Signatur mit Zuweisungen, Zustandsübergänge)
    ↓
ActivateBestChain (Reorg-Behandlung, Chain-Erweiterung)
    ↓
Netzwerkpropagation
```

---

## Zuweisungssystem

### Übersicht

Zuweisungen ermöglichen Plot-Besitzern, Forging-Rechte an andere Adressen zu delegieren, während sie das Plot-Eigentum behalten.

**Anwendungsfälle:**
- Pool-Mining (Plots weisen Pool-Adresse zu)
- Cold Storage (Mining-Schlüssel getrennt vom Plot-Eigentum)
- Multi-Party-Mining (gemeinsame Infrastruktur)

### Zuweisungsarchitektur

**Reines OP_RETURN-Design:**
- Zuweisungen in OP_RETURN-Ausgaben gespeichert (kein UTXO)
- Keine Ausgabeanforderungen (kein Staub, keine Gebühren fürs Halten)
- In erweitertem CCoinsViewCache-Zustand verfolgt
- Aktiviert nach Verzögerungsperiode (Standard: 30 Blöcke; 4 auf Regtest)

**Zuweisungszustände:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Keine Zuweisung existiert
    ASSIGNING = 1,   // Zuweisung wartet auf Aktivierung (Verzögerungsperiode)
    ASSIGNED = 2,    // Zuweisung aktiv, Forging erlaubt
    REVOKING = 3,    // Widerruf ausstehend (Verzögerungsperiode, noch aktiv)
    REVOKED = 4      // Widerruf abgeschlossen, Zuweisung nicht mehr aktiv
};
```

### Zuweisungen erstellen

**Transaktionsformat:**
```cpp
Transaction {
    inputs: [...]  // mindestens eine P2WPKH-Eingabe von der Plot-Adresse (beweist Eigentum)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // ein 44-Byte-Push (ASSIGNMENT_MARKER)
    ]
}
```

**Validierungsregeln:**
1. Eingabe muss vom Plot-Besitzer signiert sein (beweist Eigentum): eine P2WPKH-Eingabe von der Plot-Adresse, signiert mit einfachem SIGHASH_ALL
2. OP_RETURN enthält gültige Zuweisungsdaten
3. Plot muss UNASSIGNED oder REVOKED sein
4. Keine doppelten ausstehenden Zuweisungen im Mempool und höchstens eine Zuweisung pro Plot in einem Block
5. Minimale Transaktionsgebühr bezahlt

**Aktivierung:**
- Zuweisung wird ASSIGNING bei Bestätigungshöhe
- Wird ASSIGNED nach Verzögerungsperiode (4 Blöcke Regtest, 30 Blöcke Mainnet)
- Verzögerung verhindert schnelle Neuzuweisungen während Block-Races

**Implementierung:** `src/pocx/assignments/opcodes.h`, Validierung in ConnectBlock

### Zuweisungen widerrufen

**Transaktionsformat:**
```cpp
Transaction {
    inputs: [...]  // mindestens eine P2WPKH-Eingabe von der Plot-Adresse (beweist Eigentum)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // ein 24-Byte-Push (REVOCATION_MARKER)
    ]
}
```

**Validierungsregeln:**
1. Gleicher Eigentumsnachweis wie bei Zuweisungen
2. Plot muss ASSIGNED sein (Fehler: `"cannot-revoke-inactive"`); eine Zuweisung, die sich noch in ihrer Aktivierungsverzögerung befindet, kann nicht widerrufen werden
3. Höchstens ein Widerruf pro Plot in einem Block, und nicht im selben Block wie eine Zuweisung für diesen Plot

**Effekt:**
- Zustand wechselt zu REVOKING
- Nach `nForgingRevocationDelay` Blöcken (720 Mainnet, 8 Regtest) Wechsel zu REVOKED
- Plot-Besitzer kann wieder schmieden, nachdem der Widerruf wirksam geworden ist
- Danach kann eine neue Zuweisung erstellt werden

### Zuweisungsvalidierung beim Mining

**Bestimmung des effektiven Unterzeichners:**
```cpp
// In submit_nonce-Validierung
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Beim Block-Forging
coinbase_script = P2WPKH(effective_signer);  // Belohnung geht standardmäßig hierhin

// Bei Blocksignatur
signature = effective_signer_key.SignCompact(hash);  // Muss mit effektivem Unterzeichner signieren
```

**Blockvalidierung:**
```cpp
// In VerifyPoCXBlockCompactSignature (erweitert)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Kerneigenschaften:**
- Beweis enthält immer ursprüngliche Plot-Adresse
- Signatur muss vom effektiven Unterzeichner stammen
- Coinbase zahlt standardmäßig an effektiven Unterzeichner (optionale `coinbase_outputs`-Aufteilung, Rest an effektiven Unterzeichner; nicht per Konsens erzwungen)
- Validierung verwendet Zuweisungszustand bei Blockhöhe

---

## Netzwerkpropagation

### Blockankündigung

**Standard Bitcoin P2P-Protokoll:**
1. Geschmiedeter Block via `ProcessNewBlock()` übermittelt
2. Block validiert und zur Chain hinzugefügt
3. Netzwerkbenachrichtigung: `m_options.signals->BlockConnected()`
4. P2P-Schicht sendet Block an Peers

**Implementierung:** Standard Bitcoin Core net_processing

### Block-Weiterleitung

**Compact Blocks (BIP 152):**
- Verwendet für effiziente Blockpropagation
- Nur Transaktions-IDs werden initial gesendet
- Peers fordern fehlende Transaktionen an

**Vollständige Block-Weiterleitung:**
- Fallback wenn Compact Blocks fehlschlagen
- Vollständige Blockdaten übertragen

### Chain-Reorganisationen

**Reorg-Behandlung:**
```cpp
// Im Forger-Worker-Thread
if (current_tip_hash != stored_tip_hash) {
    // Chain-Reorganisation erkannt
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Blockchain-Ebene:**
- Standard Bitcoin Core Reorg-Behandlung
- Beste Chain durch Chainwork bestimmt
- Abgetrennte Blöcke kehren zum Mempool zurück

---

## Technische Details

### Deadlock-Prävention

**ABBA-Deadlock-Muster (verhindert):**
```
Thread A: cs_main → cs_wallet
Thread B: cs_wallet → cs_main
```

**Lösung:**
1. **submit_nonce:** `cs_main` zweimal kurz erfasst, nie während der Beweisvalidierung gehalten
   - `GetNewBlockContext()` behandelt Sperrung intern
   - Zweite kurze Erfassung für die Zuweisungsabfrage
   - Alle Validierung vor Forger-Übermittlung

2. **Forger:** Warteschlangen-basierte Architektur
   - Einzelner Worker-Thread (wird beim Herunterfahren per Join beendet)
   - Frischer Kontext bei jedem Zugriff
   - `cs_main` nur für kurze Tip-Abfragen erfasst, nie während `cs_wallet` gehalten wird

3. **Wallet-Prüfungen:** Vor teuren Operationen durchgeführt
   - Frühe Ablehnung wenn kein Schlüssel verfügbar
   - Getrennt vom Blockchain-Zustandszugriff

### Leistungsoptimierungen

**Schnell-Fehlschlag-Validierung:**
```
1. Formatprüfungen (sofort)
2. Kontextvalidierung (leichtgewichtig)
3. Wallet-Verifikation (lokal)
4. Beweisvalidierung (teuer, SIMD)
```

**Einzelner Kontextabruf:**
- Ein `GetNewBlockContext()`-Aufruf pro Übermittlung
- Ergebnisse für mehrere Prüfungen zwischenspeichern
- Eine weitere kurze cs_main-Erfassung (Zuweisungsabfrage im RPC, Tip-Zeit im Forger)

**Warteschlangen-Effizienz:**
- Leichtgewichtige Übermittlungsstruktur
- Kein base_target/deadline in Warteschlange (frisch neu berechnet)
- Minimaler Speicherbedarf

### Veraltungsbehandlung

**"Einfaches" Forger-Design:**
- Keine Event-Abonnements der Validierungsschnittstelle (der einzige Hook ist der Defensive-Forge-Callback, der aus der Header-Validierung aufgerufen wird)
- Träge Validierung bei Bedarf
- Stilles Verwerfen veralteter Übermittlungen

**Vorteile:**
- Einfache Architektur
- Keine komplexe Synchronisation
- Robust gegen Grenzfälle

**Behandelte Grenzfälle:**
- Tip-Hash-Änderungen (neuer Block, neue Höhe, neue Generierungssignatur) → verwerfen
- Basiszieländerungen → Deadline neu berechnen
- Reorgs → Forging-Zustand zurücksetzen

### Kryptografische Details

**Generierungssignatur:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Block-Signatur-Hash:**
```cpp
// Verwendet HashWriter (Doppel-SHA256) mit Bitcoin-Serialisierung (längenpräfixierte Strings)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // Doppel-SHA256
```

**Kompaktes Signaturformat:**
- 65 Bytes: [recovery_id][r][s]
- Ermöglicht Public-Key-Wiederherstellung
- Verwendet für Platzeffizienz

**Konto-ID:**
- 20-Byte HASH160 des komprimierten Public Key
- Derselbe 20-Byte-Schlüssel-Hash wie ein P2WPKH-Witness-Programm; PoCX akzeptiert nur P2WPKH-Adressen (bech32)

### Bekannte Einschränkungen

1. Keine Leistungsmetriken (Übermittlungsraten, Deadline-Verteilungen)
2. Keine detaillierte Fehlerkategorisierung für Miner
3. Begrenzte Forger-Statusabfrage (aktuelle Deadline, Warteschlangentiefe)

---

## Code-Referenzen

**Kernimplementierungen:**
- RPC-Schnittstelle: `src/pocx/rpc/mining.cpp`
- Forger-Warteschlange: `src/pocx/mining/scheduler.cpp`
- Beweisvalidierung: `src/pocx/consensus/proof.cpp`
- Signaturvalidierung: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Blockvalidierung: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Zuweisungslogik: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Kontextverwaltung: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Datenstrukturen:**
- Blockformat: `src/primitives/block.h`
- Konsensparameter: `src/consensus/params.h`
- Zuweisungsverfolgung: `src/coins.h` (CCoinsViewCache-Erweiterungen)

---

## Anhang: Algorithmusspezifikationen

### Time-Bending-Formel

**Mathematische Definition:**
```
raw_deadline = quality / base_target  (roh)

time_bended_deadline = scale * (raw_deadline)^(1/3)

wobei:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementierung:**
- Festkomma-Arithmetik (Q42-Format)
- Reine Integer-Kubikwurzelberechnung
- Optimiert für 256-bit-Arithmetik

### Qualitätsberechnung

**Prozess:**
1. Scoop-Index (0–4095) aus Generierungssignatur und Höhe ableiten
2. Diesen Scoop der Nonce auf der beanspruchten Skalierungsstufe beschaffen: Ein Miner liest ihn aus dem Plot, ein Validator erzeugt ihn neu (XOR von 2^level Basis-Nonces)
3. Hashen: `Shabal256Lite(scoop_data, generation_signature)`
4. Das Ergebnis ist die Qualität (niedriger ist besser)

**Skalierung:**
- Stufe X0: POC2-Baseline (theoretisch)
- Stufe X1: XOR-Transpose-Baseline
- Stufe Xn: 2^(n-1) × X1-Arbeit eingebettet
- Höhere Skalierung = mehr Plot-Generierungsarbeit

### Basisziel-Anpassung

**Anpassung bei jedem Block:**
1. Gleitenden Durchschnitt der letzten Basisziele berechnen
2. Tatsächliche Zeitspanne vs. Ziel-Zeitspanne für gleitendes Fenster berechnen
3. Basisziel proportional anpassen
4. Begrenzen, um extreme Schwankungen zu verhindern

**Formel:**
```
avg_base_target = moving_average(letzte Basisziele)

// Hybride Korrektur: Wanduhrzeit, angepasst um die Time-Bended Deadlines
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = quality / base_target jedes Blocks im Fenster (seine rohe Deadline ohne Time Bending)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% von prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // nie leichter als Genesis
new_base_target = max(new_base_target, 1)
```

Der auf den Genesis-Block folgende Block verwendet das Genesis-Basisziel unverändert.

---

*Diese Dokumentation spiegelt die PoCX-Konsensimplementierung Stand v31.3.1-pocx (Dezember 2026) wider.*

---

[← Zurück: Plot-Format](2-plot-format.md) | [Inhaltsverzeichnis](index.md) | [Weiter: Forging-Zuweisungen →](4-forging-assignments.md)
