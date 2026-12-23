[← Zurück: RPC-Referenz](7-rpc-reference.md) | [Inhaltsverzeichnis](index.md)

---

# Kapitel 8: Wallet- und GUI-Benutzerhandbuch

Vollständige Anleitung zum Bitcoin-PoCX Qt-Wallet und zur Forging-Zuweisungsverwaltung.

---

## Inhaltsverzeichnis

1. [Übersicht](#übersicht)
2. [Währungseinheiten](#währungseinheiten)
3. [Forging-Zuweisungsdialog](#forging-zuweisungsdialog)
4. [Transaktionsverlauf](#transaktionsverlauf)
5. [Adressanforderungen](#adressanforderungen)
6. [Mining-Integration](#mining-integration)
7. [Fehlerbehebung](#fehlerbehebung)
8. [Sicherheits-Best-Practices](#sicherheits-best-practices)

---

## Übersicht

### Bitcoin-PoCX Wallet-Funktionen

Das Bitcoin-PoCX Qt-Wallet (`bitcoin-qt`) bietet:
- Standard Bitcoin Core Wallet-Funktionalität (Senden, Empfangen, Transaktionsverwaltung)
- **Forging-Zuweisungsmanager**: GUI zum Erstellen/Widerrufen von Plot-Zuweisungen
- **Mining-Funktionen**: Mining-RPCs und Forging-Zuweisungen sind immer verfügbar, wenn mit `ENABLE_POCX=ON` kompiliert wurde
- **Transaktionsverlauf**: Anzeige von Zuweisungs- und Widerrufstransaktionen

### Starten des Wallets

**Nur Node** (kein Mining):
```bash
./build/bin/bitcoin-qt
```

**Mit RPC** (für externe Miner):
```bash
./build/bin/bitcoin-qt -server
```

**Kommandozeilen-Alternative**:
```bash
./build/bin/bitcoind
```

### Mining-Anforderungen

**Für Mining-Operationen**:
- Wallet mit P2WPKH-Adressen und privaten Schlüsseln
- Externer Plotter (`pocx_plotter`) für Plot-Generierung
- Externer Miner (`pocx_miner`) für Mining

**Für Pool-Mining**:
- Forging-Zuweisung an Pool-Adresse erstellen
- Kein Wallet auf dem Mining-Rechner nötig; der Node des Pools hält den Forging-Schlüssel in seinem Wallet

---

## Währungseinheiten

### Einheitenanzeige

Bitcoin-PoCX verwendet die Währungseinheit **BTCX** (nicht BTC):

| Einheit     | Satoshis  | 1 BTCX wird angezeigt als |
|-------------|-----------|------------------|
| **BTCX**    | 100000000 | 1.00000000 BTCX  |
| **mBTCX**   | 100000    | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100  | 1,000,000.00 bits |
| **satoshi** | 1         | 100,000,000 sat  |

**GUI-Einstellungen**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Forging-Zuweisungsdialog

### Zugriff auf den Dialog

- **Symbolleisten-Reiter**: "Forging Assignment" in der Hauptsymbolleiste (sichtbar, wenn mit `ENABLE_POCX=ON` kompiliert). Zuerst muss ein Wallet geladen sein: beim ersten Start auf "Create a new wallet" klicken, dann unter Receive eine Plot-Adresse mit dem Adresstyp "Bech32 (SegWit)" erstellen.
- **Fenstergröße**: 600×450 Pixel

### Dialog-Modi

#### Modus 1: Zuweisung erstellen

**Zweck**: Forging-Rechte an Pool oder andere Adresse delegieren, während Plot-Eigentum erhalten bleibt.

**Anwendungsfälle**:
- Pool-Mining (an Pool-Adresse zuweisen)
- Cold Storage (Mining-Schlüssel getrennt vom Plot-Eigentum)
- Gemeinsame Infrastruktur (an Hot-Wallet delegieren)

**Anforderungen**:
- Plot-Adresse (P2WPKH bech32, muss privaten Schlüssel besitzen)
- Forging-Adresse (P2WPKH bech32, unterschiedlich von Plot-Adresse)
- Wallet entsperrt (falls verschlüsselt). Der Dialog fragt nicht nach der Passphrase: zuerst unter Window → Console mit `walletpassphrase "your_passphrase" 300` entsperren
- Plot-Adresse hat bestätigte UTXOs

**Schritte**:
1. Modus "Create Assignment" (Zuweisung erstellen) wählen
2. Plot-Adresse aus Dropdown wählen oder manuell eingeben
3. Forging-Adresse eingeben (Pool oder Delegierter)
4. "Send Assignment" (Zuweisung senden) klicken (bis zur Wahl eines Modus mit "Send Transaction" beschriftet; aktiviert, wenn die Eingaben gültig sind)
5. Transaktion wird sofort gesendet
6. Zuweisung aktiv nach `nForgingAssignmentDelay` Blöcken:
   - Mainnet/Testnet: 30 Blöcke (~1 Stunde)
   - Regtest: 4 Blöcke (~8 Minuten bei 120s-Abstand)

**Transaktionsgebühr**: In der GUI fest auf 10× `minRelayFee` eingestellt; die RPCs `create_assignment` / `revoke_assignment` akzeptieren eine optionale `fee_rate`

**Transaktionsstruktur**:
- Eingabe: UTXO von Plot-Adresse (beweist Eigentum)
- OP_RETURN-Ausgabe (46-Byte-Skript, 44-Byte-Daten-Payload): `POCX`-Marker + plot_address + forging_address
- Wechselgeld-Ausgabe: Zurück ans Wallet

#### Modus 2: Zuweisung widerrufen

**Zweck**: Forging-Zuweisung aufheben und Rechte an Plot-Besitzer zurückgeben.

**Anforderungen**:
- Plot-Adresse (muss privaten Schlüssel besitzen)
- Plot ist im Zustand ASSIGNED (ein Plot im Zustand ASSIGNING kann erst widerrufen werden, wenn die Zuweisung aktiv ist; andernfalls: "Cannot revoke assignment: plot is in ... state")
- Wallet entsperrt (falls verschlüsselt); Entsperren wie unter Modus 1 beschrieben
- Plot-Adresse hat bestätigte UTXOs

**Schritte**:
1. Modus "Revoke Assignment" (Zuweisung widerrufen) wählen
2. Plot-Adresse wählen
3. "Send Revocation" (Widerruf senden) klicken
4. Transaktion wird sofort gesendet
5. Widerruf wirksam nach `nForgingRevocationDelay` Blöcken:
   - Mainnet/Testnet: 720 Blöcke (~24 Stunden)
   - Regtest: 8 Blöcke (~16 Minuten bei 120s-Abstand)

**Effekt**:
- Forging-Adresse kann während Verzögerungsperiode noch schmieden
- Plot-Besitzer erhält Rechte nach abgeschlossenem Widerruf zurück
- Kann danach neue Zuweisung erstellen

**Transaktionsstruktur**:
- Eingabe: UTXO von Plot-Adresse (beweist Eigentum)
- OP_RETURN-Ausgabe (26-Byte-Skript, 24-Byte-Daten-Payload): `XCOP`-Marker + plot_address
- Wechselgeld-Ausgabe: Zurück ans Wallet

#### Modus 3: Zuweisungsstatus prüfen

**Zweck**: Aktuellen Zuweisungszustand für beliebige Plot-Adresse abfragen.

**Anforderungen**: Geladenes Wallet (nur-lesen, keine privaten Schlüssel und kein Entsperren erforderlich). Ohne Wallet `bitcoin-cli get_assignment` verwenden.

**Schritte**:
1. Modus "Check Assignment Status" (Zuweisungsstatus prüfen) wählen
2. Plot-Adresse eingeben
3. "Check Status" (Status prüfen) klicken
4. Statusfeld zeigt aktuellen Zustand mit Details

**Zustandsindikatoren** (farbcodiert):

**Grau - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Orange - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Grün - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Rotorange - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Rot - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Transaktionsverlauf

### Anzeige von Zuweisungstransaktionen

- **Typ**: "Assignment" (Zuweisung)
- **Symbol**: Mining-Symbol (wie bei geminten Blöcken)
- **Adressspalte**: Plot-Adresse (Adresse, deren Forging-Rechte zugewiesen werden)
- **Betragsspalte**: Transaktionsgebühr (negativ, ausgehende Transaktion)
- **Statusspalte**: Bestätigungsanzahl (0-6+)

**Details** (bei Klick):
- Transaktions-ID
- Plot-Adresse der Zuweisung
- Forging-Adresse der Zuweisung (aus OP_RETURN geparst)
- Aktivierungshöhe der Zuweisung ("Pending confirmation" bis zur Bestätigung)
- Transaktionsgebühr
- Zeitstempel

### Anzeige von Widerrufstransaktionen

- **Typ**: "Revocation" (Widerruf)
- **Symbol**: Mining-Symbol
- **Adressspalte**: Plot-Adresse
- **Betragsspalte**: Transaktionsgebühr (negativ)
- **Statusspalte**: Bestätigungsanzahl

**Details** (bei Klick):
- Transaktions-ID
- Plot-Adresse des Widerrufs
- Widerruf-Wirksamkeitshöhe
- Transaktionsgebühr
- Zeitstempel

### Transaktionsfilterung

**Verfügbare Filter**:
- "All" (Standard, enthält Zuweisungen/Widerrufe)
- Datumsbereich
- Mindestbetrag
- Suche nach Adresse
- Suche nach Transaktions-ID
- Suche nach Label (falls Adresse beschriftet)

**Hinweis**: Zuweisungs-/Widerrufstransaktionen erscheinen derzeit unter dem Filter "All". Dedizierter Typfilter noch nicht implementiert.

### Transaktionssortierung

**Sortierreihenfolge** (nach UI-Sortierschlüssel):
- Gesendet (SendToAddress, SendToOther)
- Empfangen (RecvWithAddress, RecvFromOther)
- Zuweisung (PoCXAssignment)
- Widerruf (PoCXRevocation)
- Sonstige / Generiert

---

## Adressanforderungen

### Nur P2WPKH (SegWit v0)

**Forging-Operationen erfordern**:
- Bech32-kodierte Adressen (beginnend mit "pocx1q" Mainnet, "tpocx1q" Testnet, "rpocx1q" Regtest)
- P2WPKH-Format (Pay-to-Witness-Public-Key-Hash)
- 20-Byte-Schlüssel-Hash

**NICHT unterstützt**:
- P2PKH (Legacy, beginnend mit "b" auf Mainnet)
- P2SH (Wrapped SegWit, beginnend mit "d" auf Mainnet)
- P2TR (Taproot, beginnend mit "pocx1p")

**Begründung**: PoCX-Blocksignaturen erfordern spezifisches Witness v0 Format für Beweisvalidierung.

### Adress-Dropdown-Filterung

**Plot-Adresse-ComboBox**:
- Automatisch mit Empfangsadressen des Wallets befüllt
- Filtert Nicht-P2WPKH-Adressen aus
- Zeigt Format: "Label (adresse)" falls beschriftet, sonst nur Adresse
- Erster Eintrag: "-- Enter custom address --" für manuelle Eingabe

**Manuelle Eingabe**:
- Validiert Format bei Eingabe
- Muss gültiges bech32 P2WPKH sein
- Schaltfläche deaktiviert bei ungültigem Format

### Validierungsfehlermeldungen

**Dialogfehler**:
- "Plot address must be segwit v0 (bech32)"
- Eine ungültige Forging-Adresse deaktiviert stillschweigend die Senden-Schaltfläche
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (Wallet ist gesperrt; die RPCs melden stattdessen "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Mining-Integration

### Einrichtungsanforderungen

**Node-Konfiguration**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Wallet-Anforderungen**:
- P2WPKH-Adressen für Plot-Eigentum
- Privater Schlüssel der Plot-Adresse (oder der Forging-Adresse, solange eine Zuweisung aktiv ist)
- Bestätigte UTXOs für Transaktionserstellung

**Externe Werkzeuge**:
- `pocx_plotter`: Plot-Dateien generieren
- `pocx_miner`: Plots scannen und Nonces übermitteln

### Workflow

#### Solo-Mining

1. **Plot-Dateien generieren**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 Warp = 1 GiB. Das optionale `-x <scaling_level>` legt die Skalierungsstufe des Plots fest (Standard: 1).

2. **Node starten** mit aktiviertem RPC:
   ```bash
   bitcoin-qt -server
   ```

3. **Miner konfigurieren** in `miner_config.yaml`:
   - Unter `chains:` den RPC-Endpunkt des Nodes (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), die Cookie-Authentifizierung (`rpc_auth` mit `type: cookie` und `cookie_path`, der auf die `.cookie`-Datei im Datenverzeichnis des Nodes zeigt) und `submission_mode: wallet` einstellen
   - Die Plot-Datei-Verzeichnisse unter `plot_dirs:` auflisten

4. **Mining starten**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Überwachen**:
   - Miner ruft `get_mining_info` bei jedem Block auf
   - Scannt Plots nach bester Deadline
   - Ruft `submit_nonce` auf wenn Lösung gefunden
   - Node validiert und schmiedet Block automatisch

#### Pool-Mining

1. **Plot-Dateien generieren** (wie bei Solo-Mining)

2. **Forging-Zuweisung erstellen**:
   - Forging-Zuweisungsdialog öffnen
   - Plot-Adresse auswählen
   - Forging-Adresse des Pools eingeben
   - "Send Assignment" klicken
   - Auf Aktivierungsverzögerung warten (30 Blöcke Mainnet/Testnet)

3. **Miner konfigurieren**:
   - Auf **Pool**-Endpunkt zeigen (nicht lokaler Node)
   - Pool behandelt `submit_nonce` zur Chain

4. **Pool-Betrieb**:
   - Pool-Wallet hat private Schlüssel der Forging-Adresse
   - Pool validiert Übermittlungen von Minern
   - Pool ruft `submit_nonce` zur Blockchain auf
   - Pool verteilt Belohnungen gemäß Pool-Richtlinie

### Coinbase-Belohnungen

**Ohne Zuweisung**:
- Coinbase zahlt direkt an Plot-Besitzer-Adresse
- Kontostand in Plot-Adresse prüfen

**Mit Zuweisung**:
- Coinbase zahlt an Forging-Adresse
- Pool erhält Belohnungen
- Miner erhält Anteil vom Pool

Dies ist das Standardverhalten des Nodes. Ein Pool kann seine Teilnehmer über den Parameter `coinbase_outputs` von `submit_nonce` direkt auszahlen, und das Coinbase-Ziel wird nicht per Konsens erzwungen.

**Belohnungszeitplan**:
- Initial: 10 BTCX pro Block
- Halving: Alle 1050000 Blöcke (~4 Jahre)
- Zeitplan: 10 → 5 → 2.5 → 1.25 → ...

---

## Fehlerbehebung

### Häufige Probleme

#### "Cannot create transactions with watch-only wallet"

- **Ursache**: Das geladene Wallet wurde mit deaktivierten privaten Schlüsseln erstellt
- **Lösung**: Ein Wallet mit aktivierten privaten Schlüsseln öffnen oder erstellen (File → Create Wallet…, "Disable Private Keys" nicht ankreuzen), dort den Plot-Schlüssel über den RPC `importdescriptors` importieren (z.B. ein `wpkh(<WIF>)`-Deskriptor) und dieses Wallet auswählen

#### "Cannot create assignment: plot is in ... state"

- **Ursache**: Plot ist nicht im Zustand UNASSIGNED oder REVOKED
- **Lösung**:

1. Bestehende Zuweisung widerrufen
2. Auf Widerrufsverzögerung warten (720 Blöcke Mainnet/Testnet, 8 Blöcke Regtest)
3. Neue Zuweisung erstellen

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Ursache**: Adresse nicht P2WPKH bech32
- **Lösung**:
  - Adressen verwenden, die mit "pocx1q" (Mainnet) oder "tpocx1q" (Testnet) beginnen
  - Bei Bedarf neue Adresse generieren: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Ursache**: Netzwerk-Mempool-Überlastung oder zu niedrige Relay-Gebühr
- **Lösung**:
  - Den RPC `create_assignment` / `revoke_assignment` mit einer höheren `fee_rate` verwenden (die Gebühr des Dialogs ist fest)
  - Auf Mempool-Entlastung warten

#### "ASSIGNING - Assignment pending activation"

- **Ursache**: Aktivierungsverzögerung noch nicht abgelaufen
- **Lösung**:
  - Status prüfen: verbleibende Blöcke bis Aktivierung
  - Warten bis Verzögerungsperiode abgeschlossen

#### "No coins available at the plot address"

- **Ursache**: Plot-Adresse hat keine bestätigten UTXOs
- **Lösung**:

1. Guthaben an Plot-Adresse senden
2. Auf 1 Bestätigung warten
3. Zuweisungserstellung erneut versuchen

### Debug-Schritte

1. **Wallet-Status prüfen**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Adresseigentum verifizieren**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Prüfen: "ismine": true, "solvable": true
   ```

3. **Zuweisungsstatus prüfen**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Letzte Transaktionen anzeigen**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Node-Sync prüfen**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verifizieren: blocks == headers (vollständig synchronisiert)
   ```

---

## Sicherheits-Best-Practices

### Plot-Adress-Sicherheit

**Schlüsselverwaltung**:
- Private Schlüssel der Plot-Adresse sicher aufbewahren
- Zuweisungstransaktionen beweisen Eigentum via Signatur
- Nur Plot-Besitzer kann Zuweisungen erstellen/widerrufen

**Backup**:
- Wallet regelmäßig sichern (`backupwallet`)
- wallet.dat an sicherem Ort aufbewahren

### Forging-Adress-Delegation

**Sicherheitsmodell**:
- Forging-Adresse erhält Blockbelohnungen
- Forging-Adresse kann Blöcke signieren (Mining)
- Forging-Adresse **kann** Zuweisung **nicht** ändern oder widerrufen
- Plot-Besitzer behält volle Kontrolle

**Anwendungsfälle**:
- **Hot-Wallet-Delegation**: Plot-Schlüssel in Cold Storage, Forging-Schlüssel in Hot-Wallet für Mining
- **Pool-Mining**: An Pool delegieren, Plot-Eigentum behalten
- **Gemeinsame Infrastruktur**: Mehrere Miner, eine Forging-Adresse

### Netzwerk-Zeitsynchronisation

**Wichtigkeit**:
- PoCX-Konsens erfordert genaue Zeit
- Uhrendrift >10s löst Warnung aus
- Uhrendrift >15s verhindert Mining

**Lösung**:
- Systemuhr mit NTP synchronisiert halten
- Überwachen: `bitcoin-cli getnetworkinfo` für Zeitoffset-Warnungen
- Zuverlässige NTP-Server verwenden

### Zuweisungsverzögerungen

**Aktivierungsverzögerung** (30 Blöcke Mainnet/Testnet):
- Verhindert schnelle Neuzuweisung bei Chain-Forks
- Ermöglicht Netzwerkkonsens
- Kann nicht umgangen werden

**Widerrufsverzögerung** (720 Blöcke Mainnet/Testnet):
- Bietet Stabilität für Mining-Pools
- Verhindert "Griefing"-Angriffe mit Zuweisungen
- Forging-Adresse bleibt während Verzögerung aktiv

### Wallet-Verschlüsselung

**Verschlüsselung aktivieren**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Für Transaktionen entsperren**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Best Practices**:
- Starke Passphrase verwenden (20+ Zeichen)
- Passphrase nicht im Klartext speichern
- Wallet nach der Zuweisungserstellung sperren, es sei denn, dieser Node betreibt Solo-Mining: Das Signieren von Blöcken erfordert ein entsperrtes Wallet. Ein Solo-Mining-Node muss entsperrt bleiben (`walletpassphrase "your_passphrase" <seconds>` mit einem Timeout, der die Mining-Sitzung abdeckt); andernfalls schlägt `submit_nonce` mit "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first" fehl

---

## Code-Referenzen

- **Forging-Zuweisungsdialog**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Transaktionsanzeige**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Transaktions-Parsing**: `src/qt/transactionrecord.cpp`
- **Wallet-Integration**: `src/pocx/assignments/transactions.cpp`
- **Zuweisungs-RPCs**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI-Hauptdatei**: `src/qt/bitcoingui.cpp`

---

## Querverweise

Verwandte Kapitel:
- [Kapitel 3: Konsens und Mining](3-consensus-and-mining.md) - Mining-Prozess
- [Kapitel 4: Forging-Zuweisungen](4-forging-assignments.md) - Zuweisungsarchitektur
- [Kapitel 6: Netzwerkparameter](6-network-parameters.md) - Zuweisungsverzögerungswerte
- [Kapitel 7: RPC-Referenz](7-rpc-reference.md) - RPC-Befehlsdetails

---

[← Zurück: RPC-Referenz](7-rpc-reference.md) | [Inhaltsverzeichnis](index.md)
