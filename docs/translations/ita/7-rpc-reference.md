[← Precedente: Parametri di rete](6-network-parameters.md) | [📘 Indice](index.md) | [Successivo: Guida al wallet →](8-wallet-guide.md)

---

# Capitolo 7: Riferimento dell'interfaccia RPC

Riferimento completo per i comandi RPC di Bitcoin-PoCX, inclusi RPC per il mining, gestione delle assegnazioni e RPC della blockchain modificati.

---

## Indice

1. [Configurazione](#configurazione)
2. [RPC per il mining PoCX](#rpc-per-il-mining-pocx)
3. [RPC per le assegnazioni](#rpc-per-le-assegnazioni)
4. [RPC della blockchain modificati](#rpc-della-blockchain-modificati)
5. [RPC disabilitati e limitati](#rpc-disabilitati-e-limitati)
6. [Esempi di integrazione](#esempi-di-integrazione)
7. [Gestione degli errori](#gestione-degli-errori)

---

## Configurazione

### RPC di mining

`get_mining_info` è sempre disponibile quando si compila con `ENABLE_POCX=ON`; `submit_nonce` richiede inoltre una build con supporto wallet (`ENABLE_WALLET`). È richiesta l'autenticazione RPC standard. `submit_nonce` è limitato soltanto dalla coda di invio (1000 voci); quando la coda è piena la chiamata fallisce e il miner dovrebbe riprovare.

**Implementazione**: `src/pocx/rpc/mining.cpp`

---

## RPC per il mining PoCX

### get_mining_info

**Categoria**: mining

**Richiede wallet**: No

**Scopo**: Restituisce i parametri di mining correnti necessari ai miner esterni per scansionare i file plot e calcolare le deadline.

**Parametri**: Nessuno

**Valori restituiti**:
```jsonc
{
  "blocks": 12344,                           // numerico, altezza del blocco corrente
  "currentblockweight": 4000,                // numerico, opzionale (ultimo blocco assemblato)
  "currentblocktx": 0,                       // numerico, opzionale (ultimo blocco assemblato)
  "pooledtx": 3,                             // numerico, transazioni nella mempool
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // nome della rete
  "signet_challenge": "5121...",             // hex, solo signet
  "generation_signature": "abc123...",       // hex, 64 caratteri
  "base_target": 36650387592,                // numerico
  "height": 12345,                           // numerico, altezza del prossimo blocco
  "block_hash": "def456...",                 // hex, tip corrente della catena
  "target_quality": 18446744073709551615,    // uint64_max (tutte le soluzioni accettate)
  "minimum_compression_level": 1,            // numerico
  "target_compression_level": 2,             // numerico
  "warnings": []                             // array di stringhe (avvisi di rete e blockchain)
}
```

**Descrizione dei campi**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Campi generali del nodo, come in `getmininginfo` di Bitcoin Core
- `generation_signature`: Entropia deterministica per il mining a questa altezza di blocco
- `base_target`: Difficoltà corrente (più alto = più facile)
- `height`: Altezza del blocco che i miner dovrebbero targetizzare
- `block_hash`: Hash del tip corrente della catena (il blocco padre del blocco in fase di mining). Deve essere restituito invariato a `submit_nonce`; una mancata corrispondenza viene rifiutata come obsoleta
- `target_quality`: Soglia di qualità (attualmente uint64_max, nessun filtraggio)
- `minimum_compression_level`: Livello di scaling minimo accettato
- `target_compression_level`: Livello di scaling raccomandato

**Codici di errore**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Il nodo sta importando o reindicizzando i blocchi (non sollevato durante la normale sincronizzazione di rete)

**Esempio**:
```bash
bitcoin-cli get_mining_info
```

**Implementazione**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Categoria**: mining

**Richiede wallet**: Sì (per le chiavi private)

**Scopo**: Invia una soluzione di mining PoCX. Valida la prova, mette in coda per il forging con time bending e crea automaticamente il blocco al momento programmato.

**Parametri**:
1. `block_hash` (stringa hex, richiesta) - Hash del tip corrente della catena (`block_hash` da `get_mining_info`)
2. `height` (numerico, richiesto) - Altezza del blocco in fase di mining (`height` da `get_mining_info`)
3. `generation_signature` (stringa hex, richiesta) - Generation signature (64 caratteri)
4. `base_target` (numerico, richiesto) - Base target per questo blocco
5. `account_id` (stringa hex, richiesta) - Account ID (esattamente 40 caratteri hex = 20 byte; un indirizzo non è accettato)
6. `seed` (stringa hex, richiesta) - Seed del plot (64 caratteri hex = 32 byte)
7. `nonce` (numerico, richiesto) - Nonce di mining
8. `compression` (numerico, richiesto) - Livello di scaling del plot; deve rientrare in `minimum_compression_level`..`target_compression_level` di `get_mining_info` (attualmente 1-2)
9. `raw_quality` (numerico, richiesto) - Qualità calcolata dal miner (indicativa; il nodo la ricalcola)
10. `coinbase_outputs` (array, opzionale) - Ripartizione dei pagamenti del pool `[{"address": "...", "amount_sat": n}, ...]`; il resto (ricompensa non allocata più tutte le fee) va al firmatario effettivo. Omesso = singolo output al firmatario effettivo

**Valori restituiti** (successo):
```jsonc
{
  "raw_quality": 120,       // qualità raw dalla validazione della prova
  "poc_time": 45            // tempo di forging con time bending in secondi
}
```

Non esiste alcun campo `accepted`. In caso di rifiuto l'RPC **non** restituisce un oggetto JSON — lancia un `JSONRPCError` (vedi Codici di errore sotto).

**Passi di validazione**:
1. **Validazione del formato** (fail-fast):
   - Account ID: esattamente 40 caratteri hex
   - Seed: esattamente 64 caratteri hex
2. **Validazione del contesto**:
   - L'hash del blocco deve corrispondere al tip corrente
   - L'altezza deve corrispondere al tip corrente + 1
   - La generation signature deve corrispondere a quella corrente
   - Il base target deve corrispondere a quello corrente
3. **Verifica del wallet**:
   - Determinare il firmatario effettivo (controllare le assegnazioni attive)
   - Verificare che il wallet abbia la chiave privata per il firmatario effettivo
4. **Validazione della prova** (costosa):
   - Validare la prova PoCX con i limiti di compressione
   - Calcolare la qualità raw
5. **Invio allo scheduler**:
   - Mettere in coda il nonce per il forging con time bending
   - Il blocco verrà creato automaticamente al forge_time

**Codici di errore** (lanciati come `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Formato non valido (account_id, seed), mismatch dell'altezza (`"Invalid height: expected X, got Y"`), livello di compressione fuori da [minimo, target] o voce `coinbase_outputs` malformata
- `RPC_VERIFY_REJECTED`: Mismatch dell'hash del blocco, mismatch della generation signature, mismatch del base target o validazione della prova fallita
- `RPC_INVALID_ADDRESS_OR_KEY`: Nessuna chiave privata per il firmatario effettivo, o indirizzo non valido in `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` fuori intervallo in `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Il wallet che contiene la chiave del firmatario effettivo è bloccato (sbloccare con `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Coda di invio piena
- `RPC_INTERNAL_ERROR`: Impossibile inizializzare lo scheduler PoCX

**Codici di errore della validazione della prova** (`error_code` nel messaggio `PoCX validation failed: ...` di un errore `RPC_VERIFY_REJECTED`; `-2`, `-107` e `-108` si verificano solo nella validazione dei blocchi, mai da `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Esempio**:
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

**Note**:
- L'invio è asincrono - l'RPC ritorna immediatamente, il blocco viene forgiato dopo
- Il Time Bending ritarda le buone soluzioni per permettere la scansione dei plot a livello di rete
- Sistema di assegnazioni: se il plot è assegnato, il wallet deve avere la chiave dell'indirizzo di forging
- I limiti di compressione sono regolati dinamicamente in base all'altezza del blocco

**Implementazione**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## RPC per le assegnazioni

### get_assignment

**Categoria**: mining

**Richiede wallet**: No

**Scopo**: Interroga lo stato dell'assegnazione di forging per un indirizzo del plot. Sola lettura, nessun wallet richiesto.

**Parametri**:
1. `plot_address` (stringa, richiesta) - Indirizzo del plot (formato bech32 P2WPKH)
2. `height` (numerico, opzionale) - Altezza del blocco da interrogare (default: tip corrente)

**Valori restituiti** (nessuna assegnazione):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Valori restituiti** (assegnazione attiva):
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

**Valori restituiti** (in revoca):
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

**Valori restituiti** (operazione pendente nella mempool, aggiunta a uno qualsiasi dei precedenti):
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

`pending` compare solo quando non viene specificato `height` e la mempool contiene un'assegnazione o una revoca non confermata per il plot. `type` è `"assignment"` o `"revocation"`; `forging_address` è presente solo per un'assegnazione. Tutti gli altri campi restano la vista confermata.

**Stati delle assegnazioni**:
- `UNASSIGNED`: Nessuna assegnazione esiste
- `ASSIGNING`: Tx di assegnazione confermata, ritardo di attivazione in corso
- `ASSIGNED`: Assegnazione attiva, diritti di forging delegati
- `REVOKING`: Tx di revoca confermata, ancora attiva fino a scadenza del ritardo
- `REVOKED`: Revoca completa, diritti di forging restituiti al proprietario del plot

**Codici di errore**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Indirizzo non valido o non P2WPKH (bech32)

**Esempio**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementazione**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Categoria**: wallet

**Richiede wallet**: Sì (deve essere caricato e sbloccato)

**Scopo**: Crea una transazione di assegnazione di forging per delegare i diritti di forging a un altro indirizzo (es., pool di mining).

**Parametri**:
1. `plot_address` (stringa, richiesta) - Indirizzo del proprietario del plot (deve possedere chiave privata, P2WPKH bech32)
2. `forging_address` (stringa, richiesta) - Indirizzo a cui assegnare i diritti di forging (P2WPKH bech32)
3. `fee_rate` (numerico, opzionale) - Fee rate in BTCX/kvB (default: `0` → stima della commissione minima standard del wallet; il default 10× minRelayFee si applica solo alla finestra di dialogo della GUI Qt, non a questa RPC)

**Valori restituiti**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Requisiti**:
- Wallet caricato e sbloccato
- Chiave privata per plot_address nel wallet
- Entrambi gli indirizzi devono essere P2WPKH (formato bech32: pocx1q... mainnet, tpocx1q... testnet)
- L'indirizzo del plot deve avere UTXO confermati (dimostra la proprietà)
- Il plot deve essere UNASSIGNED o REVOKED (un plot ASSIGNING, ASSIGNED o REVOKING viene rifiutato; prima revocare e attendere il ritardo di revoca)

**Struttura della transazione**:
- Input: UTXO dall'indirizzo del plot (dimostra la proprietà)
- Output: script OP_RETURN (46 byte) = opcode `OP_RETURN` + lunghezza push di 1 byte + payload dati di 44 byte (marcatore `POCX` 4 + plot_address 20 + forging_address 20)
- Output: Resto restituito al wallet

**Attivazione**:
- L'assegnazione diventa ASSIGNING alla conferma
- Diventa ASSIGNED dopo `nForgingAssignmentDelay` blocchi
- Il ritardo previene la rapida riassegnazione durante i fork della catena

**Codici di errore**:
- `RPC_WALLET_NOT_FOUND`: Nessun wallet disponibile
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet criptato e bloccato
- `RPC_WALLET_ERROR`: Creazione della transazione fallita (indirizzo non P2WPKH, nessun coin all'indirizzo del plot, fondi insufficienti, stima della fee, firma)
- `RPC_TRANSACTION_REJECTED`: La mempool locale ha rifiutato la transazione (es. `plot-not-available-for-assignment`, `assignment-conflict`); il wallet la abbandona, quindi il coin del plot torna spendibile

Con `-walletbroadcast=0` la transazione viene soltanto registrata nel wallet, non inviata, e non viene eseguito alcun controllo della mempool.

**Esempio**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementazione**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Categoria**: wallet

**Richiede wallet**: Sì (deve essere caricato e sbloccato)

**Scopo**: Revoca un'assegnazione di forging esistente, restituendo i diritti di forging al proprietario del plot.

**Parametri**:
1. `plot_address` (stringa, richiesta) - Indirizzo del plot (deve possedere chiave privata, P2WPKH bech32)
2. `fee_rate` (numerico, opzionale) - Fee rate in BTCX/kvB (default: `0` → stima della commissione minima standard del wallet; il default 10× minRelayFee si applica solo alla finestra di dialogo della GUI Qt, non a questa RPC)

**Valori restituiti**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Requisiti**:
- Wallet caricato e sbloccato
- Chiave privata per plot_address nel wallet
- L'indirizzo del plot deve essere P2WPKH (formato bech32)
- L'indirizzo del plot deve avere UTXO confermati

**Struttura della transazione**:
- Input: UTXO dall'indirizzo del plot (dimostra la proprietà)
- Output: script OP_RETURN (26 byte) = opcode `OP_RETURN` + lunghezza push di 1 byte + payload dati di 24 byte (marcatore `XCOP` 4 + plot_address 20)
- Output: Resto restituito al wallet

**Effetto**:
- Lo stato transita a REVOKING non appena la revoca viene confermata (fino ad allora `get_assignment` la riporta come `pending`)
- L'indirizzo di forging può ancora forgiare durante il periodo di ritardo
- Diventa REVOKED dopo `nForgingRevocationDelay` blocchi
- Il proprietario del plot può forgiare dopo che la revoca è effettiva
- Può creare una nuova assegnazione dopo che la revoca è completa

**Codici di errore**:
- `RPC_WALLET_NOT_FOUND`: Nessun wallet disponibile
- `RPC_WALLET_UNLOCK_NEEDED`: Wallet criptato e bloccato
- `RPC_WALLET_ERROR`: Creazione della transazione fallita (indirizzo non P2WPKH, nessun coin all'indirizzo del plot, fondi insufficienti, stima della fee, firma)
- `RPC_TRANSACTION_REJECTED`: La mempool locale ha rifiutato la transazione (es. `cannot-revoke-inactive`, `revocation-conflict`); il wallet la abbandona, quindi il coin del plot torna spendibile

Con `-walletbroadcast=0` la transazione viene soltanto registrata nel wallet, non inviata, e non viene eseguito alcun controllo della mempool.

**Esempio**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Note**:
- Solo un plot ASSIGNED può essere revocato; in qualsiasi altro stato la chiamata fallisce con `RPC_TRANSACTION_REJECTED` e la transazione viene abbandonata
- Non può annullare la revoca una volta inviata

**Implementazione**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## RPC della blockchain modificati

### getdifficulty

**Modifiche PoCX**:
- **Calcolo**: `reference_base_target / current_base_target`
- **Riferimento**: Capacità di rete di 1 TiB (base_target = 36650387592)
- **Interpretazione**: Capacità di storage stimata della rete in TiB
  - Esempio: `1.0` = ~1 TiB
  - Esempio: `1024.0` = ~1 PiB
- **Differenza da PoW**: Rappresenta la capacità, non la potenza di hash

**Esempio**:
```bash
bitcoin-cli getdifficulty
# Restituisce: 2048.5 (rete ~2 PiB)
```

**Implementazione**: `src/rpc/blockchain.cpp`

---

### getblockheader

**Campi aggiunti PoCX**:
- `time_since_last_block` (numerico) - Secondi dal blocco precedente (aggiunto accanto a mediantime)
- `poc_time` (numerico) - Tempo di forging con time bending in secondi
- `base_target` (numerico) - Base target della difficoltà PoCX
- `generation_signature` (stringa hex) - Generation signature
- `pocx_proof` (oggetto):
  - `account_id` (stringa) - Account del plot come indirizzo bech32
  - `seed` (stringa hex) - Seed del plot (32 byte)
  - `nonce` (numerico) - Nonce di mining
  - `compression` (numerico) - Livello di scaling usato
  - `quality` (numerico) - Valore di qualità dichiarato
- `pubkey` (stringa hex) - Chiave pubblica del firmatario del blocco (33 byte)
- `signer_address` (stringa, opzionale) - Indirizzo del firmatario del blocco (presente solo se pubkey è valida)
- `signature` (stringa hex) - Firma del blocco (65 byte)

**Campi rimossi PoCX**:
- `nonce`, `bits`, `target` - Rimossi (specifici PoW; `mediantime` è mantenuto)

**Esempio**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementazione**: `src/rpc/blockchain.cpp`

---

### getblock

**Modifiche PoCX**: Come getblockheader, più i dati completi delle transazioni

**Esempio**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose con dettagli tx
```

**Implementazione**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**Campi aggiunti PoCX**:
- `base_target` (numerico) - Base target corrente
- `generation_signature` (stringa hex) - Generation signature corrente

**Campi modificati PoCX**:
- `difficulty` - Usa il calcolo PoCX (basato sulla capacità)

**Campi rimossi PoCX**:
- `bits`, `target` - Rimossi (specifici PoW; `mediantime` è mantenuto)

**Esempio**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementazione**: `src/rpc/blockchain.cpp`

---

### getchainstates

**Campi aggiunti PoCX** (per chainstate):
- `base_target` (numerico) - Base target della difficoltà PoCX
- `generation_signature` (stringa hex) - Generation signature PoCX

**Campi rimossi PoCX**:
- `bits`, `target` - Rimossi (specifici PoW)

**Implementazione**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**Campi aggiunti PoCX**:
- `pocx_type` (stringa, opzionale) - `assignment` o `revocation` se la transazione contiene un marcatore OP_RETURN PoCX; assente altrimenti

**Implementazione**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**Campi aggiunti PoCX**:
- `generation_signature` (stringa hex) - Per il mining in pool
- `base_target` (numerico) - Per il mining in pool

**Campi rimossi PoCX**:
- `target` - Rimosso (sostituito da `base_target`)
- `noncerange` - Rimosso (specifico PoW)
- `bits` - Rimosso (specifico PoW)

**Note**:
- Include ancora i dati completi delle transazioni per la costruzione del blocco
- Usato dai server dei pool per il mining coordinato

**Esempio**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementazione**: `src/rpc/mining.cpp`

---

### submitblock

**Modifiche PoCX**:
- Se il blocco inviato non contiene una firma, il nodo lo firma sul posto con la chiave del wallet del firmatario effettivo (il wallet che contiene quella chiave deve essere caricato e sbloccato)
- Un blocco già firmato viene elaborato così com'è
- Viene lanciato `RPC_INVALID_ADDRESS_OR_KEY` se il blocco non può essere firmato

**Implementazione**: `src/rpc/mining.cpp`

---

## RPC disabilitati e limitati

I seguenti RPC specifici per PoW sono disabilitati o limitati in modalità PoCX:

### getnetworkhashps
- **Motivo**: L'hash rate non è applicabile al Proof of Capacity
- **Alternativa**: Usare `getdifficulty` per la stima della capacità di rete

### getmininginfo
- **Motivo**: Restituisce informazioni specifiche per PoW
- **Alternativa**: Usare `get_mining_info` (specifico PoCX)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Stato**: Disponibili come comandi nascosti (`generatetoaddress`, `generatetodescriptor`, `generateblock` funzionanti in regtest per i test; `generate` è uno stub che restituisce sempre `RPC_METHOD_NOT_FOUND`, come in Bitcoin Core)
- **Nota**: Su regtest questi comandi forgiano blocchi con una prova sintetica deterministica firmata dall'account regtest integrato; non sono coinvolti né file plot né wallet. Con mocktime impostato (`-mocktime` / `setmocktime`) l'orologio viene avanzato fino al tempo di forging; altrimenti la chiamata fallisce con "block not yet forgeable" finché la deadline non è trascorsa. Vedere [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Produzione**: Usare plotter esterno + miner + `submit_nonce`

**Implementazione**: `src/rpc/mining.cpp`

---

## Esempi di integrazione

### Integrazione miner esterno

**Loop di mining base**:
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

# Loop di mining
while True:
    # 1. Ottenere parametri di mining
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Scansionare file plot (implementazione esterna)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Inviare la migliore soluzione (rpc_call lancia RuntimeError in caso di rifiuto)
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

    # 4. Attendere il prossimo blocco
    time.sleep(10)  # Intervallo di polling
```

---

### Pattern di integrazione pool

**Workflow del server pool**:
1. I miner creano assegnazioni di forging all'indirizzo del pool
2. Il pool esegue il wallet con le chiavi dell'indirizzo di forging
3. Il pool chiama `get_mining_info` e distribuisce ai miner
4. I miner inviano soluzioni tramite il pool (non direttamente alla catena)
5. Il pool valida e chiama `submit_nonce` con le chiavi del pool
6. Il pool distribuisce le ricompense secondo la policy del pool

**Gestione delle assegnazioni**:
```bash
# Il miner crea l'assegnazione (dal wallet del miner)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Attendere l'attivazione (30 blocchi mainnet)

# Il pool controlla lo stato dell'assegnazione
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Il pool può ora inviare nonce per questo plot
# (il wallet del pool deve avere la chiave privata di pocx1qpool...)
```

---

### Query per block explorer

**Interrogare dati blocco PoCX**:
```bash
# Ottenere l'ultimo blocco
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Ottenere dettagli del blocco con prova PoCX
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Estrarre campi specifici PoCX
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

**Rilevare transazioni di assegnazione**:
```bash
# Scansionare transazione per OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Controllare il marcatore di assegnazione (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Gestione degli errori

### Pattern di errore comuni

**Mismatch dell'altezza** (lanciato `RPC_INVALID_PARAMETER`, codice -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Soluzione**: Ri-ottenere le info di mining, la catena è avanzata

**Mismatch della generation signature** (lanciato `RPC_VERIFY_REJECTED`, codice -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Soluzione**: Ri-ottenere le info di mining, è arrivato un nuovo blocco

**Nessuna chiave privata**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Soluzione**: Importare la chiave per l'indirizzo del plot o di forging

**Attivazione dell'assegnazione in corso**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Soluzione**: Attendere che il ritardo di attivazione scada

---

## Riferimenti al codice

- **RPC mining**: `src/pocx/rpc/mining.cpp`
- **RPC assegnazioni**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **RPC blockchain**: `src/rpc/blockchain.cpp`
- **Validazione della prova**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Stato delle assegnazioni**: `src/pocx/assignments/assignment_state.cpp`
- **Creazione transazioni**: `src/pocx/assignments/transactions.cpp`

---

## Riferimenti incrociati

Capitoli correlati:
- [Capitolo 3: Consenso e mining](3-consensus-and-mining.md) - Dettagli del processo di mining
- [Capitolo 4: Assegnazioni di forging](4-forging-assignments.md) - Architettura del sistema di assegnazioni
- [Capitolo 6: Parametri di rete](6-network-parameters.md) - Valori dei ritardi delle assegnazioni
- [Capitolo 8: Guida al wallet](8-wallet-guide.md) - GUI per la gestione delle assegnazioni

---

[← Precedente: Parametri di rete](6-network-parameters.md) | [📘 Indice](index.md) | [Successivo: Guida al wallet →](8-wallet-guide.md)
