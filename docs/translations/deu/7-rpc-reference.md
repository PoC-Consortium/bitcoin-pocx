[← Zurück: Netzwerkparameter](6-network-parameters.md) | [Inhaltsverzeichnis](index.md) | [Weiter: Wallet-Anleitung →](8-wallet-guide.md)

---

# Kapitel 7: RPC-Schnittstellenreferenz

Vollständige Referenz für Bitcoin-PoCX RPC-Befehle, einschließlich Mining-RPCs, Zuweisungsverwaltung und modifizierter Blockchain-RPCs.

---

## Inhaltsverzeichnis

1. [Konfiguration](#konfiguration)
2. [PoCX Mining-RPCs](#pocx-mining-rpcs)
3. [Zuweisungs-RPCs](#zuweisungs-rpcs)
4. [Modifizierte Blockchain-RPCs](#modifizierte-blockchain-rpcs)
5. [Deaktivierte und eingeschränkte RPCs](#deaktivierte-und-eingeschränkte-rpcs)
6. [Integrationsbeispiele](#integrationsbeispiele)
7. [Fehlerbehandlung](#fehlerbehandlung)

---

## Konfiguration

### Mining-RPCs

`get_mining_info` ist immer verfügbar, wenn mit `ENABLE_POCX=ON` kompiliert wurde; `submit_nonce` erfordert zusätzlich einen Build mit Wallet-Unterstützung (`ENABLE_WALLET`). Standard-RPC-Authentifizierung ist erforderlich. `submit_nonce` wird nur durch die Übermittlungswarteschlange begrenzt (1000 Einträge); ist die Warteschlange voll, schlägt der Aufruf fehl und der Miner sollte es erneut versuchen.

**Implementierung**: `src/pocx/rpc/mining.cpp`

---

## PoCX Mining-RPCs

### get_mining_info

**Kategorie**: mining

**Benötigt Wallet**: Nein

**Zweck**: Gibt aktuelle Mining-Parameter zurück, die externe Miner zum Scannen von Plot-Dateien und Berechnen von Deadlines benötigen.

**Parameter**: Keine

**Rückgabewerte**:
```jsonc
{
  "blocks": 12344,                           // numerisch, aktuelle Blockhöhe
  "currentblockweight": 4000,                // numerisch, optional (zuletzt zusammengestellter Block)
  "currentblocktx": 0,                       // numerisch, optional (zuletzt zusammengestellter Block)
  "pooledtx": 3,                             // numerisch, Mempool-Transaktionen
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // Netzwerkname
  "signet_challenge": "5121...",             // hex, nur Signet
  "generation_signature": "abc123...",       // hex, 64 Zeichen
  "base_target": 36650387592,                // numerisch
  "height": 12345,                           // numerisch, nächste Blockhöhe
  "block_hash": "def456...",                 // hex, aktueller Chain-Tip
  "target_quality": 18446744073709551615,    // uint64_max (alle Lösungen akzeptiert)
  "minimum_compression_level": 1,            // numerisch
  "target_compression_level": 2,             // numerisch
  "warnings": []                             // Array von Strings (Netzwerk- und Blockchain-Warnungen)
}
```

**Feldbeschreibungen**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Allgemeine Node-Felder, wie in Bitcoin Cores `getmininginfo`
- `generation_signature`: Deterministische Mining-Entropie für diese Blockhöhe
- `base_target`: Aktuelle Schwierigkeit (höher = einfacher)
- `height`: Blockhöhe, die Miner anzielen sollten
- `block_hash`: Hash des aktuellen Chain-Tips (des Elternblocks des Blocks, der gerade gemint wird). Muss unverändert an `submit_nonce` zurückgegeben werden; eine Abweichung wird als veraltet abgelehnt
- `target_quality`: Qualitätsschwelle (derzeit uint64_max, keine Filterung)
- `minimum_compression_level`: Minimal akzeptierte Skalierungsstufe
- `target_compression_level`: Empfohlene Skalierungsstufe

**Fehlercodes**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Node importiert oder reindiziert Blöcke (wird während der normalen Netzwerksynchronisation nicht ausgelöst)

**Beispiel**:
```bash
bitcoin-cli get_mining_info
```

**Implementierung**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategorie**: mining

**Benötigt Wallet**: Ja (für private Schlüssel)

**Zweck**: Übermittelt eine PoCX-Mining-Lösung. Validiert Beweis, reiht für Time-Bended Forging ein und erstellt automatisch Block zur geplanten Zeit.

**Parameter**:
1. `block_hash` (string hex, erforderlich) - Hash des aktuellen Chain-Tips (`block_hash` aus `get_mining_info`)
2. `height` (numerisch, erforderlich) - Höhe des Blocks, der gerade gemint wird (`height` aus `get_mining_info`)
3. `generation_signature` (string hex, erforderlich) - Generierungssignatur (64 Zeichen)
4. `base_target` (numerisch, erforderlich) - Basisziel für diesen Block
5. `account_id` (string hex, erforderlich) - Konto-ID (genau 40 Hex-Zeichen = 20 Bytes; eine Adresse wird nicht akzeptiert)
6. `seed` (string hex, erforderlich) - Plot-Seed (64 Hex-Zeichen = 32 Bytes)
7. `nonce` (numerisch, erforderlich) - Mining-Nonce
8. `compression` (numerisch, erforderlich) - Skalierungsstufe des Plots; muss innerhalb von `minimum_compression_level`..`target_compression_level` aus `get_mining_info` liegen (derzeit 1-2)
9. `raw_quality` (numerisch, erforderlich) - Vom Miner berechnete Qualität (nur informativ; der Node berechnet sie neu)
10. `coinbase_outputs` (Array, optional) - Aufteilung der Pool-Auszahlung `[{"address": "...", "amount_sat": n}, ...]`; der Rest (nicht zugeteilte Belohnung plus alle Gebühren) geht an den effektiven Unterzeichner. Weggelassen = einzelne Ausgabe an den effektiven Unterzeichner

**Rückgabewerte** (Erfolg):
```jsonc
{
  "raw_quality": 120,       // Rohqualität aus der Beweisvalidierung
  "poc_time": 45            // Time-Bended Forging-Zeit in Sekunden
}
```

Es gibt kein `accepted`-Feld. Bei Ablehnung gibt der RPC **kein** JSON-Objekt zurück — er wirft einen `JSONRPCError` (siehe Fehlercodes unten).

**Validierungsschritte**:
1. **Formatvalidierung** (Schnell-Fehlschlag):
   - Konto-ID: genau 40 Hex-Zeichen
   - Seed: genau 64 Hex-Zeichen
2. **Kontextvalidierung**:
   - Block-Hash muss mit aktuellem Tip übereinstimmen
   - Höhe muss mit aktuellem Tip + 1 übereinstimmen
   - Generierungssignatur muss mit aktueller übereinstimmen
   - Basisziel muss mit aktuellem übereinstimmen
3. **Wallet-Verifikation**:
   - Effektiven Unterzeichner bestimmen (auf aktive Zuweisungen prüfen)
   - Verifizieren, dass Wallet privaten Schlüssel für effektiven Unterzeichner hat
4. **Beweisvalidierung** (teuer):
   - PoCX-Beweis mit Kompressionsgrenzen validieren
   - Rohqualität berechnen
5. **Scheduler-Übermittlung**:
   - Nonce für Time-Bended Forging einreihen
   - Block wird automatisch zur forge_time erstellt

**Fehlercodes** (geworfen als `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Ungültiges Format (account_id, seed), Höhenabweichung (`"Invalid height: expected X, got Y"`), Skalierungsstufe außerhalb von [Minimum, Ziel] oder fehlerhafter `coinbase_outputs`-Eintrag
- `RPC_VERIFY_REJECTED`: Block-Hash stimmt nicht überein, Generierungssignatur stimmt nicht überein, Basisziel stimmt nicht überein oder Beweisvalidierung fehlgeschlagen
- `RPC_INVALID_ADDRESS_OR_KEY`: Kein privater Schlüssel für effektiven Unterzeichner oder ungültige Adresse in `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` außerhalb des gültigen Bereichs in `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet, das den Schlüssel des effektiven Unterzeichners hält, ist gesperrt (mit `walletpassphrase` entsperren)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Übermittlungswarteschlange voll
- `RPC_INTERNAL_ERROR`: PoCX-Scheduler konnte nicht initialisiert werden

**Beweisvalidierungs-Fehlercodes** (`error_code` in der Meldung `PoCX validation failed: ...` eines `RPC_VERIFY_REJECTED`-Fehlers; `-2`, `-107` und `-108` treten nur bei der Blockvalidierung auf, nie bei `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Beispiel**:
```bash
bitcoin-cli submit_nonce \
  "blockhash..." \
  12345 \
  "gensig..." \
  18325193796 \
  "1234567890abcdef1234567890abcdef12345678" \
  "seed..." \
  999888777 \
  1 \
  123456789
```

**Hinweise**:
- Übermittlung ist asynchron - RPC kehrt sofort zurück, Block wird später geschmiedet
- Time Bending verzögert gute Lösungen, um netzwerkweites Plot-Scannen zu ermöglichen
- Zuweisungssystem: falls Plot zugewiesen, muss Wallet Forging-Adressschlüssel haben
- Kompressionsgrenzen werden dynamisch basierend auf Blockhöhe angepasst

**Implementierung**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Zuweisungs-RPCs

### get_assignment

**Kategorie**: mining

**Benötigt Wallet**: Nein

**Zweck**: Abfrage des Forging-Zuweisungsstatus für eine Plot-Adresse. Nur-Lesen, kein Wallet erforderlich.

**Parameter**:
1. `plot_address` (string, erforderlich) - Plot-Adresse (bech32 P2WPKH-Format)
2. `height` (numerisch, optional) - Abzufragende Blockhöhe (Standard: aktueller Tip)

**Rückgabewerte** (keine Zuweisung):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Rückgabewerte** (aktive Zuweisung):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": false
}
```

**Rückgabewerte** (widerrufend):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "REVOKING",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": true,
  "revocation_txid": "def456...",
  "revocation_height": 12300,
  "revocation_effective_height": 13020
}
```

**Rückgabewerte** (ausstehende Operation im Mempool, zu jedem der obigen hinzugefügt):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": "",
  "pending": {
    "type": "assignment",
    "txid": "abc123...",
    "forging_address": "pocx1qforger..."
  }
}
```

`pending` erscheint nur, wenn keine `height` angegeben ist und der Mempool eine unbestätigte Zuweisung oder einen unbestätigten Widerruf für den Plot enthält. `type` ist `"assignment"` oder `"revocation"`; `forging_address` ist nur bei einer Zuweisung vorhanden. Alle anderen Felder bleiben die bestätigte Sicht.

**Zuweisungszustände**:
- `UNASSIGNED`: Keine Zuweisung existiert
- `ASSIGNING`: Zuweisungs-tx bestätigt, Aktivierungsverzögerung läuft
- `ASSIGNED`: Zuweisung aktiv, Forging-Rechte delegiert
- `REVOKING`: Widerrufs-tx bestätigt, noch aktiv bis Verzögerung abläuft
- `REVOKED`: Widerruf abgeschlossen, Forging-Rechte an Plot-Besitzer zurückgegeben

**Fehlercodes**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Ungültige Adresse oder nicht P2WPKH (bech32)

**Beispiel**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementierung**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategorie**: wallet

**Benötigt Wallet**: Ja (muss geladen und entsperrt sein)

**Zweck**: Erstellt Forging-Zuweisungstransaktion zur Delegation von Forging-Rechten an eine andere Adresse (z.B. Mining-Pool).

**Parameter**:
1. `plot_address` (string, erforderlich) - Plot-Besitzer-Adresse (muss privaten Schlüssel besitzen, P2WPKH bech32)
2. `forging_address` (string, erforderlich) - Adresse für Forging-Rechte-Zuweisung (P2WPKH bech32)
3. `fee_rate` (numerisch, optional) - Gebührenrate in BTCX/kvB (Standard: `0` → Standard-Mindestgebühren-Schätzung des Wallets; der 10×-minRelayFee-Standard gilt nur für den Qt-GUI-Dialog, nicht für diesen RPC)

**Rückgabewerte**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Anforderungen**:
- Wallet geladen und entsperrt
- Privater Schlüssel für plot_address im Wallet
- Beide Adressen müssen P2WPKH sein (bech32-Format: pocx1q... Mainnet, tpocx1q... Testnet)
- Plot-Adresse muss bestätigte UTXOs haben (beweist Eigentum)
- Plot muss UNASSIGNED oder REVOKED sein (ein Plot im Zustand ASSIGNING, ASSIGNED oder REVOKING wird abgelehnt; zuerst widerrufen und die Widerrufsverzögerung abwarten)

**Transaktionsstruktur**:
- Eingabe: UTXO von Plot-Adresse (beweist Eigentum)
- Ausgabe: OP_RETURN-Skript (46 Bytes) = `OP_RETURN`-Opcode + 1-Byte-Push-Länge + 44-Byte-Daten-Payload (`POCX`-Marker 4 + plot_address 20 + forging_address 20)
- Ausgabe: Wechselgeld zurück ans Wallet

**Aktivierung**:
- Zuweisung wird ASSIGNING bei Bestätigung
- Wird ASSIGNED nach `nForgingAssignmentDelay` Blöcken
- Verzögerung verhindert schnelle Neuzuweisung bei Chain-Forks

**Fehlercodes**:
- `RPC_WALLET_NOT_FOUND`: Kein Wallet verfügbar
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet verschlüsselt und gesperrt
- `RPC_WALLET_ERROR`: Transaktionserstellung fehlgeschlagen (Nicht-P2WPKH-Adresse, keine Coins an der Plot-Adresse, unzureichendes Guthaben, Gebührenschätzung, Signierung)
- `RPC_TRANSACTION_REJECTED`: Lokaler Mempool hat die Transaktion abgelehnt (z.B. `plot-not-available-for-assignment`, `assignment-conflict`); das Wallet gibt sie auf (abandon), sodass der Plot-Coin wieder ausgebbar ist

Mit `-walletbroadcast=0` wird die Transaktion nur im Wallet verzeichnet, nicht übermittelt, und es findet keine Mempool-Prüfung statt.

**Beispiel**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementierung**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategorie**: wallet

**Benötigt Wallet**: Ja (muss geladen und entsperrt sein)

**Zweck**: Widerruft bestehende Forging-Zuweisung, gibt Forging-Rechte an Plot-Besitzer zurück.

**Parameter**:
1. `plot_address` (string, erforderlich) - Plot-Adresse (muss privaten Schlüssel besitzen, P2WPKH bech32)
2. `fee_rate` (numerisch, optional) - Gebührenrate in BTCX/kvB (Standard: `0` → Standard-Mindestgebühren-Schätzung des Wallets; der 10×-minRelayFee-Standard gilt nur für den Qt-GUI-Dialog, nicht für diesen RPC)

**Rückgabewerte**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Anforderungen**:
- Wallet geladen und entsperrt
- Privater Schlüssel für plot_address im Wallet
- Plot-Adresse muss P2WPKH sein (bech32-Format)
- Plot-Adresse muss bestätigte UTXOs haben

**Transaktionsstruktur**:
- Eingabe: UTXO von Plot-Adresse (beweist Eigentum)
- Ausgabe: OP_RETURN-Skript (26 Bytes) = `OP_RETURN`-Opcode + 1-Byte-Push-Länge + 24-Byte-Daten-Payload (`XCOP`-Marker 4 + plot_address 20)
- Ausgabe: Wechselgeld zurück ans Wallet

**Effekt**:
- Zustand wechselt zu REVOKING, sobald der Widerruf bestätigt ist (bis dahin meldet `get_assignment` ihn als `pending`)
- Forging-Adresse kann während Verzögerungsperiode noch schmieden
- Wird REVOKED nach `nForgingRevocationDelay` Blöcken
- Plot-Besitzer kann nach effektivem Widerruf schmieden
- Kann nach abgeschlossenem Widerruf neue Zuweisung erstellen

**Fehlercodes**:
- `RPC_WALLET_NOT_FOUND`: Kein Wallet verfügbar
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet verschlüsselt und gesperrt
- `RPC_WALLET_ERROR`: Transaktionserstellung fehlgeschlagen (Nicht-P2WPKH-Adresse, keine Coins an der Plot-Adresse, unzureichendes Guthaben, Gebührenschätzung, Signierung)
- `RPC_TRANSACTION_REJECTED`: Lokaler Mempool hat die Transaktion abgelehnt (z.B. `cannot-revoke-inactive`, `revocation-conflict`); das Wallet gibt sie auf (abandon), sodass der Plot-Coin wieder ausgebbar ist

Mit `-walletbroadcast=0` wird die Transaktion nur im Wallet verzeichnet, nicht übermittelt, und es findet keine Mempool-Prüfung statt.

**Beispiel**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Hinweise**:
- Nur ein Plot im Zustand ASSIGNED kann widerrufen werden; in jedem anderen Zustand schlägt der Aufruf mit `RPC_TRANSACTION_REJECTED` fehl und die Transaktion wird aufgegeben
- Widerruf kann nicht abgebrochen werden, sobald übermittelt

**Implementierung**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Modifizierte Blockchain-RPCs

### getdifficulty

**PoCX-Modifikationen**:
- **Berechnung**: `reference_base_target / current_base_target`
- **Referenz**: 1 TiB Netzwerkkapazität (base_target = 36650387592)
- **Interpretation**: Geschätzte Netzwerkspeicherkapazität in TiB
  - Beispiel: `1.0` = ~1 TiB
  - Beispiel: `1024.0` = ~1 PiB
- **Unterschied zu PoW**: Repräsentiert Kapazität, nicht Hash-Leistung

**Beispiel**:
```bash
bitcoin-cli getdifficulty
# Gibt zurück: 2048.5 (Netzwerk ~2 PiB)
```

**Implementierung**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX hinzugefügte Felder**:
- `time_since_last_block` (numerisch) - Sekunden seit vorherigem Block (zusätzlich zu mediantime)
- `poc_time` (numerisch) - Time-Bended Forging-Zeit in Sekunden
- `base_target` (numerisch) - PoCX-Schwierigkeits-Basisziel
- `generation_signature` (string hex) - Generierungssignatur
- `pocx_proof` (Objekt):
  - `account_id` (string) - Plot-Konto als bech32-Adresse
  - `seed` (string hex) - Plot-Seed (32 Bytes)
  - `nonce` (numerisch) - Mining-Nonce
  - `compression` (numerisch) - Verwendete Skalierungsstufe
  - `quality` (numerisch) - Beanspruchter Qualitätswert
- `pubkey` (string hex) - Öffentlicher Schlüssel des Block-Unterzeichners (33 Bytes)
- `signer_address` (string, optional) - Adresse des Block-Unterzeichners (nur vorhanden, wenn pubkey gültig ist)
- `signature` (string hex) - Blocksignatur (65 Bytes)

**PoCX entfernte Felder**:
- `nonce`, `bits`, `target` - Entfernt (PoW-spezifisch; `mediantime` bleibt erhalten)

**Beispiel**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementierung**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX-Modifikationen**: Wie getblockheader, plus vollständige Transaktionsdaten

**Beispiel**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose mit tx-Details
```

**Implementierung**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX hinzugefügte Felder**:
- `base_target` (numerisch) - Aktuelles Basisziel
- `generation_signature` (string hex) - Aktuelle Generierungssignatur

**PoCX modifizierte Felder**:
- `difficulty` - Verwendet PoCX-Berechnung (kapazitätsbasiert)

**PoCX entfernte Felder**:
- `bits`, `target` - Entfernt (PoW-spezifisch; `mediantime` bleibt erhalten)

**Beispiel**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementierung**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX hinzugefügte Felder** (pro Chainstate):
- `base_target` (numerisch) - PoCX-Schwierigkeits-Basisziel
- `generation_signature` (string hex) - PoCX-Generierungssignatur

**PoCX entfernte Felder**:
- `bits`, `target` - Entfernt (PoW-spezifisch)

**Implementierung**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX hinzugefügte Felder**:
- `pocx_type` (string, optional) - `assignment` oder `revocation`, wenn die Transaktion einen PoCX-OP_RETURN-Marker trägt; andernfalls nicht vorhanden

**Implementierung**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX hinzugefügte Felder**:
- `generation_signature` (string hex) - Für Pool-Mining
- `base_target` (numerisch) - Für Pool-Mining

**PoCX entfernte Felder**:
- `target` - Entfernt (ersetzt durch `base_target`)
- `noncerange` - Entfernt (PoW-spezifisch)
- `bits` - Entfernt (PoW-spezifisch)

**Hinweise**:
- Enthält weiterhin vollständige Transaktionsdaten für Block-Konstruktion
- Wird von Pool-Servern für koordiniertes Mining verwendet

**Beispiel**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementierung**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX-Modifikationen**:
- Trägt der übermittelte Block keine Signatur, signiert ihn der Node an Ort und Stelle mit dem Wallet-Schlüssel des effektiven Unterzeichners (das Wallet, das diesen Schlüssel hält, muss geladen und entsperrt sein)
- Ein bereits signierter Block wird unverändert verarbeitet
- `RPC_INVALID_ADDRESS_OR_KEY` wird geworfen, wenn der Block nicht signiert werden kann

**Implementierung**: `src/rpc/mining.cpp`

---

## Deaktivierte und eingeschränkte RPCs

Die folgenden PoW-spezifischen RPCs sind im PoCX-Modus deaktiviert oder eingeschränkt:

### getnetworkhashps
- **Grund**: Hash-Rate nicht anwendbar auf Proof of Capacity
- **Alternative**: Verwenden Sie `getdifficulty` für Netzwerkkapazitätsschätzung

### getmininginfo
- **Grund**: Gibt PoW-spezifische Informationen zurück
- **Alternative**: Verwenden Sie `get_mining_info` (PoCX-spezifisch)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Status**: Als versteckte Befehle verfügbar (`generatetoaddress`, `generatetodescriptor`, `generateblock` funktionieren in Regtest zum Testen; `generate` ist ein Stub, der immer `RPC_METHOD_NOT_FOUND` zurückgibt, wie in Bitcoin Core)
- **Hinweis**: Auf Regtest schmieden diese Befehle Blöcke mit einem deterministischen synthetischen Beweis, signiert vom eingebauten Regtest-Konto; Plot-Dateien und ein Wallet sind nicht beteiligt. Ist Mocktime gesetzt (`-mocktime` / `setmocktime`), wird die Uhr auf die Forging-Zeit vorgestellt; andernfalls schlägt der Aufruf mit "block not yet forgeable" fehl, bis die Deadline verstrichen ist. Siehe [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Produktion**: Externen Plotter + Miner + `submit_nonce` verwenden

**Implementierung**: `src/rpc/mining.cpp`

---

## Integrationsbeispiele

### Externe Miner-Integration

**Einfache Mining-Schleife**:
```python
import requests
import time

RPC_URL = "http://user:pass@localhost:8332"

def rpc_call(method, params=[]):
    payload = {
        "jsonrpc": "2.0",
        "id": "miner",
        "method": method,
        "params": params
    }
    response = requests.post(RPC_URL, json=payload).json()
    if response.get("error"):
        raise RuntimeError(f"{response['error']['code']}: {response['error']['message']}")
    return response["result"]

# Mining-Schleife
while True:
    # 1. Mining-Parameter holen
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Plot-Dateien scannen (externe Implementierung)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Beste Lösung übermitteln (rpc_call wirft RuntimeError bei Ablehnung)
    try:
        result = rpc_call("submit_nonce", [
            info["block_hash"],
            height,
            gen_sig,
            base_target,
            best_nonce["account_id"],
            best_nonce["seed"],
            best_nonce["nonce"],
            best_nonce["compression"],
            best_nonce["raw_quality"]
        ])
        print(f"Solution accepted! Quality: {result['raw_quality']}, "
              f"Forge time: {result['poc_time']}s")
    except RuntimeError as e:
        print(f"Rejected: {e}")

    # 4. Auf nächsten Block warten
    time.sleep(10)  # Abfrage-Intervall
```

---

### Pool-Integrationsmuster

**Pool-Server-Workflow**:
1. Miner erstellen Forging-Zuweisungen an Pool-Adresse
2. Pool betreibt Wallet mit Forging-Adressschlüsseln
3. Pool ruft `get_mining_info` auf und verteilt an Miner
4. Miner übermitteln Lösungen via Pool (nicht direkt an Chain)
5. Pool validiert und ruft `submit_nonce` mit Pool-Schlüsseln auf
6. Pool verteilt Belohnungen gemäß Pool-Richtlinie

**Zuweisungsverwaltung**:
```bash
# Miner erstellt Zuweisung (vom Wallet des Miners)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Auf Aktivierung warten (30 Blöcke Mainnet)

# Pool prüft Zuweisungsstatus
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pool kann jetzt Nonces für diesen Plot übermitteln
# (Pool-Wallet muss pocx1qpool... privaten Schlüssel haben)
```

---

### Block-Explorer-Abfragen

**PoCX-Blockdaten abfragen**:
```bash
# Neuesten Block holen
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Blockdetails mit PoCX-Beweis holen
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# PoCX-spezifische Felder extrahieren
echo $BLOCK | jq '{
  height: .height,
  time_since_last: .time_since_last_block,
  poc_time: .poc_time,
  base_target: .base_target,
  generation_signature: .generation_signature,
  pocx_proof: .pocx_proof,
  signer_address: .signer_address,
  plot_address: .pocx_proof.account_id
}'
```

**Zuweisungstransaktionen erkennen**:
```bash
# Transaktion nach OP_RETURN scannen
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Auf Zuweisungsmarker prüfen (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Fehlerbehandlung

### Häufige Fehlermuster

**Höhenabweichung** (geworfen `RPC_INVALID_PARAMETER`, Code -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Lösung**: Mining-Info neu abrufen, Chain ist weitergegangen

**Generierungssignatur stimmt nicht überein** (geworfen `RPC_VERIFY_REJECTED`, Code -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Lösung**: Mining-Info neu abrufen, neuer Block angekommen

**Kein privater Schlüssel**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Lösung**: Schlüssel für Plot- oder Forging-Adresse importieren

**Zuweisungsaktivierung ausstehend**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Lösung**: Warten bis Aktivierungsverzögerung abläuft

---

## Code-Referenzen

- **Mining-RPCs**: `src/pocx/rpc/mining.cpp`
- **Zuweisungs-RPCs**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Blockchain-RPCs**: `src/rpc/blockchain.cpp`
- **Beweisvalidierung**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Zuweisungszustand**: `src/pocx/assignments/assignment_state.cpp`
- **Transaktionserstellung**: `src/pocx/assignments/transactions.cpp`

---

## Querverweise

Verwandte Kapitel:
- [Kapitel 3: Konsens und Mining](3-consensus-and-mining.md) - Mining-Prozessdetails
- [Kapitel 4: Forging-Zuweisungen](4-forging-assignments.md) - Zuweisungssystem-Architektur
- [Kapitel 6: Netzwerkparameter](6-network-parameters.md) - Zuweisungsverzögerungswerte
- [Kapitel 8: Wallet-Anleitung](8-wallet-guide.md) - GUI für Zuweisungsverwaltung

---

[← Zurück: Netzwerkparameter](6-network-parameters.md) | [Inhaltsverzeichnis](index.md) | [Weiter: Wallet-Anleitung →](8-wallet-guide.md)
