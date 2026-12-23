[← Precedente: Riferimento RPC](7-rpc-reference.md) | [📘 Indice](index.md)

---

# Capitolo 8: Guida al wallet e all'interfaccia grafica

Guida completa al wallet Qt di Bitcoin-PoCX e alla gestione delle assegnazioni di forging.

---

## Indice

1. [Panoramica](#panoramica)
2. [Unità di valuta](#unità-di-valuta)
3. [Finestra di dialogo delle assegnazioni di forging](#finestra-di-dialogo-delle-assegnazioni-di-forging)
4. [Cronologia delle transazioni](#cronologia-delle-transazioni)
5. [Requisiti degli indirizzi](#requisiti-degli-indirizzi)
6. [Integrazione del mining](#integrazione-del-mining)
7. [Risoluzione dei problemi](#risoluzione-dei-problemi)
8. [Best practice di sicurezza](#best-practice-di-sicurezza)

---

## Panoramica

### Funzionalità del wallet Bitcoin-PoCX

Il wallet Qt di Bitcoin-PoCX (`bitcoin-qt`) fornisce:
- Funzionalità standard del wallet Bitcoin Core (invio, ricezione, gestione transazioni)
- **Gestore delle assegnazioni di forging**: GUI per creare/revocare assegnazioni dei plot
- **Funzionalità di mining**: Gli RPC di mining e le assegnazioni di forging sono sempre disponibili quando si compila con `ENABLE_POCX=ON`
- **Cronologia transazioni**: Visualizzazione delle transazioni di assegnazione e revoca

### Avvio del wallet

**Solo nodo** (senza mining):
```bash
./build/bin/bitcoin-qt
```

**Con RPC** (per miner esterni):
```bash
./build/bin/bitcoin-qt -server
```

**Alternativa da riga di comando**:
```bash
./build/bin/bitcoind
```

### Requisiti per il mining

**Per le operazioni di mining**:
- Wallet con indirizzi P2WPKH e chiavi private
- Plotter esterno (`pocx_plotter`) per la generazione dei plot
- Miner esterno (`pocx_miner`) per il mining

**Per il mining in pool**:
- Creare l'assegnazione di forging all'indirizzo del pool
- Nessun wallet necessario sulla macchina di mining; il nodo del pool conserva la chiave di forging nel proprio wallet

---

## Unità di valuta

### Visualizzazione delle unità

Bitcoin-PoCX usa l'unità di valuta **BTCX** (non BTC):

| Unità | Satoshi | 1 BTCX visualizzato come |
|-------|---------|-----------------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**Impostazioni GUI**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Finestra di dialogo delle assegnazioni di forging

### Accedere alla finestra di dialogo

- **Scheda della barra degli strumenti**: "Forging Assignment" nella barra degli strumenti principale (visibile quando si compila con `ENABLE_POCX=ON`). Prima deve essere caricato un wallet: al primo avvio cliccare "Create a new wallet", poi creare un indirizzo del plot in Receive con tipo di indirizzo "Bech32 (SegWit)".
- **Dimensione finestra**: 600×450 pixel

### Modalità della finestra di dialogo

#### Modalità 1: Create Assignment (crea assegnazione)

**Scopo**: Delegare i diritti di forging a un pool o a un altro indirizzo mantenendo la proprietà del plot.

**Casi d'uso**:
- Mining in pool (assegnare all'indirizzo del pool)
- Cold storage (chiave di mining separata dalla proprietà del plot)
- Infrastruttura condivisa (delegare a un hot wallet)

**Requisiti**:
- Indirizzo del plot (P2WPKH bech32, deve possedere la chiave privata)
- Indirizzo di forging (P2WPKH bech32, diverso dall'indirizzo del plot)
- Wallet sbloccato (se criptato). La finestra di dialogo non chiede la passphrase: sbloccare prima in Window → Console con `walletpassphrase "your_passphrase" 300`
- L'indirizzo del plot ha UTXO confermati

**Passaggi**:
1. Selezionare la modalità "Create Assignment"
2. Scegliere l'indirizzo del plot dal menu a discesa o inserirlo manualmente
3. Inserire l'indirizzo di forging (pool o delegato)
4. Cliccare "Send Assignment" (il pulsante riporta "Send Transaction" finché non viene selezionata una modalità; è abilitato quando gli input sono validi)
5. La transazione viene trasmessa immediatamente
6. L'assegnazione diventa attiva dopo `nForgingAssignmentDelay` blocchi:
   - Mainnet/Testnet: 30 blocchi (~1 ora)
   - Regtest: 4 blocchi (~8 minuti a spaziatura di 120s)

**Fee della transazione**: Fissa a 10× `minRelayFee` nella GUI; gli RPC `create_assignment` / `revoke_assignment` accettano un `fee_rate` opzionale

**Struttura della transazione**:
- Input: UTXO dall'indirizzo del plot (dimostra la proprietà)
- Output OP_RETURN (script di 46 byte, payload dati di 44 byte): marcatore `POCX` + plot_address + forging_address
- Output resto: Restituito al wallet

#### Modalità 2: Revoke Assignment (revoca assegnazione)

**Scopo**: Annullare l'assegnazione di forging e restituire i diritti al proprietario del plot.

**Requisiti**:
- Indirizzo del plot (deve possedere la chiave privata)
- Il plot è nello stato ASSIGNED (un plot ASSIGNING non può essere revocato finché non si attiva; altrimenti: "Cannot revoke assignment: plot is in ... state")
- Wallet sbloccato (se criptato); sbloccare come descritto nella Modalità 1
- L'indirizzo del plot ha UTXO confermati

**Passaggi**:
1. Selezionare la modalità "Revoke Assignment"
2. Scegliere l'indirizzo del plot
3. Cliccare "Send Revocation"
4. La transazione viene trasmessa immediatamente
5. La revoca diventa effettiva dopo `nForgingRevocationDelay` blocchi:
   - Mainnet/Testnet: 720 blocchi (~24 ore)
   - Regtest: 8 blocchi (~16 minuti a spaziatura di 120s)

**Effetto**:
- L'indirizzo di forging può ancora forgiare durante il periodo di ritardo
- Il proprietario del plot riacquista i diritti dopo il completamento della revoca
- Può creare una nuova assegnazione successivamente

**Struttura della transazione**:
- Input: UTXO dall'indirizzo del plot (dimostra la proprietà)
- Output OP_RETURN (script di 26 byte, payload dati di 24 byte): marcatore `XCOP` + plot_address
- Output resto: Restituito al wallet

#### Modalità 3: Check Assignment Status (controlla stato assegnazione)

**Scopo**: Interrogare lo stato corrente dell'assegnazione per qualsiasi indirizzo del plot.

**Requisiti**: Wallet caricato (sola lettura, non servono chiavi private né sblocco). Senza wallet usare `bitcoin-cli get_assignment`.

**Passaggi**:
1. Selezionare la modalità "Check Assignment Status"
2. Inserire l'indirizzo del plot
3. Cliccare "Check Status"
4. Il riquadro dello stato visualizza lo stato corrente con i dettagli

**Indicatori di stato** (codificati per colore):

**Grigio - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Arancione - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Verde - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Rosso-arancione - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Rosso - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Cronologia delle transazioni

### Visualizzazione delle transazioni di assegnazione

- **Tipo**: "Assignment"
- **Icona**: Icona del mining (come per i blocchi minati)
- **Colonna indirizzo**: Indirizzo del plot (indirizzo i cui diritti di forging vengono assegnati)
- **Colonna importo**: Fee della transazione (negativo, transazione in uscita)
- **Colonna stato**: Conteggio conferme (0-6+)

**Dettagli** (quando si clicca):
- ID transazione
- Indirizzo del plot dell'assegnazione
- Indirizzo di forging dell'assegnazione (estratto dall'OP_RETURN)
- Altezza di attivazione dell'assegnazione ("Pending confirmation" fino alla conferma)
- Fee della transazione
- Timestamp

### Visualizzazione delle transazioni di revoca

- **Tipo**: "Revocation"
- **Icona**: Icona del mining
- **Colonna indirizzo**: Indirizzo del plot
- **Colonna importo**: Fee della transazione (negativo)
- **Colonna stato**: Conteggio conferme

**Dettagli** (quando si clicca):
- ID transazione
- Indirizzo del plot della revoca
- Altezza effettiva della revoca
- Fee della transazione
- Timestamp

### Filtro delle transazioni

**Filtri disponibili**:
- "All" (default, include assegnazioni/revoche)
- Intervallo di date
- Importo minimo
- Ricerca per indirizzo
- Ricerca per ID transazione
- Ricerca per etichetta (se l'indirizzo è etichettato)

**Nota**: Le transazioni di assegnazione/revoca appaiono attualmente sotto il filtro "All". Il filtro per tipo dedicato non è ancora implementato.

### Ordinamento delle transazioni

**Ordine di ordinamento** (per chiave di ordinamento della UI):
- Inviato (SendToAddress, SendToOther)
- Ricevuto (RecvWithAddress, RecvFromOther)
- Assegnazione (PoCXAssignment)
- Revoca (PoCXRevocation)
- Altro / Generato

---

## Requisiti degli indirizzi

### Solo P2WPKH (SegWit v0)

**Le operazioni di forging richiedono**:
- Indirizzi codificati bech32 (che iniziano con "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- Formato P2WPKH (Pay-to-Witness-Public-Key-Hash)
- Hash della chiave da 20 byte

**NON supportati**:
- P2PKH (legacy, che inizia con "b" su mainnet)
- P2SH (SegWit wrapped, che inizia con "d" su mainnet)
- P2TR (Taproot, che inizia con "pocx1p")

**Motivazione**: Le firme dei blocchi PoCX richiedono il formato witness v0 specifico per la validazione della prova.

### Filtro del menu a discesa degli indirizzi

**ComboBox dell'indirizzo del plot**:
- Popolato automaticamente con gli indirizzi di ricezione del wallet
- Filtra gli indirizzi non P2WPKH
- Mostra il formato: "Label (address)" (etichetta e indirizzo) se etichettato, altrimenti solo l'indirizzo
- Primo elemento: "-- Enter custom address --" per l'inserimento manuale

**Inserimento manuale**:
- Valida il formato quando inserito
- Deve essere bech32 P2WPKH valido
- Il pulsante è disabilitato se il formato non è valido

### Messaggi di errore di validazione

**Errori della finestra di dialogo**:
- "Plot address must be segwit v0 (bech32)"
- Un indirizzo di forging non valido disabilita silenziosamente il pulsante di invio
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (il wallet è bloccato; gli RPC riportano invece "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Integrazione del mining

### Requisiti di configurazione

**Configurazione del nodo**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Requisiti del wallet**:
- Indirizzi P2WPKH per la proprietà del plot
- Chiave privata dell'indirizzo del plot (o dell'indirizzo di forging finché un'assegnazione è attiva)
- UTXO confermati per la creazione delle transazioni

**Strumenti esterni**:
- `pocx_plotter`: Genera file plot
- `pocx_miner`: Scansiona i plot e invia i nonce

### Workflow

#### Mining in solitario

1. **Generare i file plot**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. L'opzione facoltativa `-x <scaling_level>` imposta il livello di scaling del plot (default: 1).

2. **Avviare il nodo** con RPC abilitato:
   ```bash
   bitcoin-qt -server
   ```

3. **Configurare il miner** in `miner_config.yaml`:
   - Sotto `chains:` impostare l'endpoint RPC del nodo (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), l'autenticazione tramite cookie (`rpc_auth` con `type: cookie` e `cookie_path` che punta al file `.cookie` nella directory dati del nodo) e `submission_mode: wallet`
   - Elencare le directory dei file plot sotto `plot_dirs:`

4. **Avviare il mining**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Monitorare**:
   - Il miner chiama `get_mining_info` ad ogni blocco
   - Scansiona i plot per la migliore deadline
   - Chiama `submit_nonce` quando trova una soluzione
   - Il nodo valida e forgia il blocco automaticamente

#### Mining in pool

1. **Generare i file plot** (come per il mining in solitario)

2. **Creare l'assegnazione di forging**:
   - Aprire la finestra di dialogo delle assegnazioni di forging
   - Selezionare l'indirizzo del plot
   - Inserire l'indirizzo di forging del pool
   - Cliccare "Send Assignment"
   - Attendere il ritardo di attivazione (30 blocchi mainnet/testnet)

3. **Configurare il miner**:
   - Puntare all'endpoint del **pool** (non al nodo locale)
   - Il pool gestisce `submit_nonce` verso la catena

4. **Operazione del pool**:
   - Il wallet del pool ha le chiavi private dell'indirizzo di forging
   - Il pool valida gli invii dai miner
   - Il pool chiama `submit_nonce` verso la blockchain
   - Il pool distribuisce le ricompense secondo la policy del pool

### Ricompense coinbase

**Senza assegnazione**:
- Il coinbase paga direttamente l'indirizzo del proprietario del plot
- Controllare il saldo nell'indirizzo del plot

**Con assegnazione**:
- Il coinbase paga l'indirizzo di forging
- Il pool riceve le ricompense
- Il miner riceve la sua quota dal pool

Questo è il comportamento predefinito del nodo. Un pool può pagare direttamente i partecipanti tramite il parametro `coinbase_outputs` di `submit_nonce`, e la destinazione del coinbase non è imposta dal consenso.

**Programma delle ricompense**:
- Iniziale: 10 BTCX per blocco
- Halving: Ogni 1050000 blocchi (~4 anni)
- Programma: 10 → 5 → 2.5 → 1.25 → ...

---

## Risoluzione dei problemi

### Problemi comuni

#### "Cannot create transactions with watch-only wallet"

- **Causa**: Il wallet caricato è stato creato con le chiavi private disabilitate
- **Soluzione**: Aprire o creare un wallet con le chiavi private abilitate (File → Create Wallet…, lasciare "Disable Private Keys" non selezionato), importarvi la chiave del plot con l'RPC `importdescriptors` (es. un descriptor `wpkh(<WIF>)`) e selezionare quel wallet

#### "Cannot create assignment: plot is in ... state"

- **Causa**: Il plot non è nello stato UNASSIGNED o REVOKED
- **Soluzione**:

1. Revocare l'assegnazione esistente
2. Attendere il ritardo di revoca (720 blocchi mainnet/testnet, 8 blocchi regtest)
3. Creare la nuova assegnazione

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Causa**: L'indirizzo non è P2WPKH bech32
- **Soluzione**:
  - Usare indirizzi che iniziano con "pocx1q" (mainnet) o "tpocx1q" (testnet)
  - Generare un nuovo indirizzo se necessario: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Causa**: Congestione della mempool della rete o fee troppo bassa per il relay
- **Soluzione**:
  - Usare l'RPC `create_assignment` / `revoke_assignment` con un `fee_rate` più alto (la fee della finestra di dialogo è fissa)
  - Attendere che la mempool si svuoti

#### "ASSIGNING - Assignment pending activation"

- **Causa**: Il ritardo di attivazione non è ancora trascorso
- **Soluzione**:
  - Controllare lo stato: blocchi rimanenti fino all'attivazione
  - Attendere il completamento del periodo di ritardo

#### "No coins available at the plot address"

- **Causa**: L'indirizzo del plot non ha UTXO confermati
- **Soluzione**:

1. Inviare fondi all'indirizzo del plot
2. Attendere 1 conferma
3. Riprovare la creazione dell'assegnazione

### Passi di debug

1. **Controllare lo stato del wallet**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Verificare la proprietà dell'indirizzo**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Controllare: "ismine": true, "solvable": true
   ```

3. **Controllare lo stato dell'assegnazione**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Visualizzare le transazioni recenti**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Controllare la sincronizzazione del nodo**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verificare: blocks == headers (completamente sincronizzato)
   ```

---

## Best practice di sicurezza

### Sicurezza dell'indirizzo del plot

**Gestione delle chiavi**:
- Memorizzare le chiavi private dell'indirizzo del plot in modo sicuro
- Le transazioni di assegnazione dimostrano la proprietà tramite firma
- Solo il proprietario del plot può creare/revocare assegnazioni

**Backup**:
- Eseguire backup regolari del wallet (`backupwallet`)
- Memorizzare wallet.dat in una posizione sicura

### Delega dell'indirizzo di forging

**Modello di sicurezza**:
- L'indirizzo di forging riceve le ricompense dei blocchi
- L'indirizzo di forging può firmare i blocchi (mining)
- L'indirizzo di forging **non può** modificare o revocare l'assegnazione
- Il proprietario del plot mantiene il controllo completo

**Casi d'uso**:
- **Delega hot wallet**: Chiave del plot in cold storage, chiave di forging in hot wallet per il mining
- **Mining in pool**: Delegare al pool, mantenere la proprietà del plot
- **Infrastruttura condivisa**: Più miner, un indirizzo di forging

### Sincronizzazione dell'ora di rete

**Importanza**:
- Il consenso PoCX richiede un tempo accurato
- Una deriva dell'orologio >10s attiva un avviso
- Una deriva dell'orologio >15s impedisce il mining

**Soluzione**:
- Mantenere l'orologio di sistema sincronizzato con NTP
- Monitorare: `bitcoin-cli getnetworkinfo` per avvisi sull'offset temporale
- Usare server NTP affidabili

### Ritardi delle assegnazioni

**Ritardo di attivazione** (30 blocchi mainnet/testnet):
- Previene la rapida riassegnazione durante i fork della catena
- Permette alla rete di raggiungere il consenso
- Non può essere bypassato

**Ritardo di revoca** (720 blocchi mainnet/testnet):
- Fornisce stabilità per i pool di mining
- Previene attacchi di "griefing" sulle assegnazioni
- L'indirizzo di forging rimane attivo durante il ritardo

### Crittografia del wallet

**Abilitare la crittografia**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Sbloccare per le transazioni**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Best practice**:
- Usare una passphrase forte (20+ caratteri)
- Non memorizzare la passphrase in testo semplice
- Bloccare il wallet dopo aver creato le assegnazioni, a meno che questo nodo non faccia mining in solitario: la firma dei blocchi richiede il wallet sbloccato. Un nodo che fa mining in solitario deve restare sbloccato (`walletpassphrase "your_passphrase" <seconds>` con un timeout che copra la sessione di mining); altrimenti `submit_nonce` fallisce con "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Riferimenti al codice

- **Finestra di dialogo assegnazioni di forging**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Visualizzazione transazioni**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Parsing transazioni**: `src/qt/transactionrecord.cpp`
- **Integrazione wallet**: `src/pocx/assignments/transactions.cpp`
- **RPC assegnazioni**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI principale**: `src/qt/bitcoingui.cpp`

---

## Riferimenti incrociati

Capitoli correlati:
- [Capitolo 3: Consenso e mining](3-consensus-and-mining.md) - Processo di mining
- [Capitolo 4: Assegnazioni di forging](4-forging-assignments.md) - Architettura delle assegnazioni
- [Capitolo 6: Parametri di rete](6-network-parameters.md) - Valori dei ritardi delle assegnazioni
- [Capitolo 7: Riferimento RPC](7-rpc-reference.md) - Dettagli dei comandi RPC

---

[← Precedente: Riferimento RPC](7-rpc-reference.md) | [📘 Indice](index.md)
