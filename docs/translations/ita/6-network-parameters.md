[← Precedente: Sincronizzazione temporale](5-timing-security.md) | [📘 Indice](index.md) | [Successivo: Riferimento RPC →](7-rpc-reference.md)

---

# Capitolo 6: Parametri di rete e configurazione

Riferimento completo per la configurazione della rete Bitcoin-PoCX su tutti i tipi di rete.

---

## Indice

1. [Parametri del blocco genesis](#parametri-del-blocco-genesis)
2. [Configurazione chainparams](#configurazione-chainparams)
3. [Parametri di consenso](#parametri-di-consenso)
4. [Coinbase e ricompense dei blocchi](#coinbase-e-ricompense-dei-blocchi)
5. [Scaling dinamico](#scaling-dinamico)
6. [Configurazione della rete](#configurazione-della-rete)
7. [Configurazione del protocollo P2P](#configurazione-del-protocollo-p2p)
8. [Struttura della directory dati](#struttura-della-directory-dati)

---

## Parametri del blocco genesis

### Calcolo del base target

**Formula**: `genesis_base_target = 2^42 / block_time_seconds`

**Motivazione**:
- Ogni nonce rappresenta 256 KiB (64 byte × 4096 scoop)
- 1 TiB = 2^22 nonce (assunzione della capacità di rete iniziale)
- Qualità minima attesa per n nonce ≈ 2^64 / n
- Per 1 TiB: E(qualità) = 2^64 / 2^22 = 2^42
- Quindi: base_target = 2^42 / block_time

**Valori calcolati**:
- Mainnet/Testnet/Signet (120s): `36650387592`
- Regtest (120s): Usa la modalità di calibrazione a bassa capacità (base_power 2^58)

### Messaggio genesis

Ogni rete ha il proprio messaggio genesis. Vedere `src/kernel/chainparams.cpp` per i dettagli.

---

## Configurazione chainparams

### Parametri mainnet

**Identità della rete**:
- **Magic bytes**: `0xa7 0x3c 0x91 0x5e`
- **Porta predefinita**: `8338`
- **HRP Bech32**: `pocx`

**Prefissi degli indirizzi** (Base58):
- PUBKEY_ADDRESS: `85` (gli indirizzi iniziano con 'b')
- SCRIPT_ADDRESS: `90` (gli indirizzi iniziano con 'd')
- SECRET_KEY: `128`

**Timing dei blocchi**:
- **Tempo di blocco target**: `120` secondi (2 minuti)
- **Timespan target**: `1209600` secondi (14 giorni)
- **MAX_FUTURE_BLOCK_TIME**: `15` secondi

**Ricompense dei blocchi**:
- **Sussidio iniziale**: `10 BTCX`
- **Intervallo di halving**: `1050000` blocchi (~4 anni)
- **Conteggio halving**: il sussidio arriva a zero all'halving 30 (1 satoshi durante l'halving 29)

**Regolazione della difficoltà**:
- **Finestra mobile**: `24` blocchi
- **Regolazione**: Ogni blocco
- **Algoritmo**: Media mobile ponderata (stile Burstcoin, cap del ±20% per blocco)

**Ritardi delle assegnazioni**:
- **Attivazione**: `30` blocchi (~1 ora)
- **Revoca**: `720` blocchi (~24 ore)

### Parametri testnet

**Identità della rete**:
- **Magic bytes**: `0x6d 0xf2 0x48 0xb4`
- **Porta predefinita**: `18338`
- **HRP Bech32**: `tpocx`

**Prefissi degli indirizzi** (Base58):
- PUBKEY_ADDRESS: `127`
- SCRIPT_ADDRESS: `132`
- SECRET_KEY: `239`

**Timing dei blocchi**:
- **Tempo di blocco target**: `120` secondi
- **MAX_FUTURE_BLOCK_TIME**: `15` secondi
- **Permetti difficoltà minima**: `true`

**Ricompense dei blocchi**:
- **Sussidio iniziale**: `10 BTCX`
- **Intervallo di halving**: `1050000` blocchi

**Regolazione della difficoltà**:
- **Finestra mobile**: `24` blocchi

**Ritardi delle assegnazioni**:
- **Attivazione**: `30` blocchi (~1 ora)
- **Revoca**: `720` blocchi (~24 ore)

### Parametri regtest

**Identità della rete**:
- **Magic bytes**: `0xfa 0xbf 0xb5 0xda`
- **Porta predefinita**: `18444`
- **HRP Bech32**: `rpocx`

**Prefissi degli indirizzi** (compatibili Bitcoin):
- PUBKEY_ADDRESS: `111`
- SCRIPT_ADDRESS: `196`
- SECRET_KEY: `239`

**Timing dei blocchi**:
- **Tempo di blocco target**: `120` secondi (minato su richiesta tramite `generatetoaddress` in regtest)
- **Timespan target**: `86400` secondi (1 giorno)
- **MAX_FUTURE_BLOCK_TIME**: `15` secondi

**Ricompense dei blocchi**:
- **Sussidio iniziale**: `10 BTCX`
- **Intervallo di halving**: `500` blocchi

**Regolazione della difficoltà**:
- **Finestra mobile**: `24` blocchi
- **Permetti difficoltà minima**: `true`
- **Nessun retargeting**: `true`
- **Calibrazione bassa capacità**: `true` (usa calibrazione a 64 nonce ≈ 16 MiB invece di 1 TiB)

**Ritardi delle assegnazioni**:
- **Attivazione**: `4` blocchi (~8 minuti a spaziatura di 120s)
- **Revoca**: `8` blocchi (~16 minuti a spaziatura di 120s)

### Parametri signet

**Identità della rete**:
- **Magic bytes**: Primi 4 byte di SHA256d(signet_challenge)
- **Porta predefinita**: `38333`
- **HRP Bech32**: `tpocx`

**Timing dei blocchi**:
- **Tempo di blocco target**: `120` secondi
- **MAX_FUTURE_BLOCK_TIME**: `15` secondi

**Ricompense dei blocchi**:
- **Sussidio iniziale**: `10 BTCX`
- **Intervallo di halving**: `1050000` blocchi

**Regolazione della difficoltà**:
- **Finestra mobile**: `24` blocchi

---

## Parametri di consenso

### Parametri temporali

**MAX_FUTURE_BLOCK_TIME**: `15` secondi
- Specifico per PoCX (Bitcoin usa 2 ore)
- Motivazione: Il timing PoC richiede validazione quasi in tempo reale
- I blocchi più di 15s nel futuro vengono rifiutati

**Avviso offset temporale**: `10` secondi
- Gli operatori vengono avvisati quando l'orologio del nodo deriva di >10s dal tempo della rete
- Nessuna applicazione, solo informativo

**Tempi di blocco target**:
- Tutte le reti: `120` secondi

**TIMESTAMP_WINDOW**: `15` secondi (uguale a MAX_FUTURE_BLOCK_TIME)

**Implementazione**: `src/chain.h`, `src/validation.cpp`

### Parametri di regolazione della difficoltà

**Dimensione della finestra mobile**: `24` blocchi (tutte le reti)
- Media mobile ponderata dei base target recenti (stile Burstcoin), scalata in base al timespan misurato della finestra
- Regolazione ad ogni blocco
- Reattivo ai cambiamenti di capacità

**Implementazione**: `src/consensus/params.h`, `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()`

### Parametri del sistema di assegnazioni

**nForgingAssignmentDelay** (ritardo di attivazione):
- Mainnet: `30` blocchi (~1 ora)
- Testnet: `30` blocchi (~1 ora)
- Regtest: `4` blocchi (~8 minuti a spaziatura di 120s)

**nForgingRevocationDelay** (ritardo di revoca):
- Mainnet: `720` blocchi (~24 ore)
- Testnet: `720` blocchi (~24 ore)
- Regtest: `8` blocchi (~16 minuti a spaziatura di 120s)

**Motivazione**:
- Il ritardo di attivazione previene la rapida riassegnazione durante le competizioni per i blocchi
- Il ritardo di revoca fornisce stabilità e previene abusi

**Implementazione**: `src/consensus/params.h`

---

## Coinbase e ricompense dei blocchi

### Programma del sussidio di blocco

**Sussidio iniziale**: `10 BTCX` (tutte le reti)

**Programma di halving**:
- Ogni `1050000` blocchi (mainnet/testnet)
- Ogni `500` blocchi (regtest)
- Il sussidio arriva a zero all'halving 30 (blocco 31500000 su mainnet/testnet)

**Progressione dell'halving**:
```
Halving 0: 10.00000000 BTCX (blocchi 0 - 1049999)
Halving 1:  5.00000000 BTCX (blocchi 1050000 - 2099999)
Halving 2:  2.50000000 BTCX (blocchi 2100000 - 3149999)
Halving 3:  1.25000000 BTCX (blocchi 3150000 - 4199999)
...
```

**Offerta totale**: ~21 milioni di BTCX (come Bitcoin)

### Regole dell'output coinbase

**Destinazione del pagamento**:
- **Senza assegnazione**: Il coinbase paga l'indirizzo del plot (proof.account_id)
- **Con assegnazione**: Il coinbase paga l'indirizzo di forging (firmatario effettivo)

**Formato dell'output**: P2WPKH per impostazione predefinita
- Predefinito: un solo output P2WPKH (SegWit v0 bech32) al firmatario effettivo
- Ripartizione opzionale `coinbase_outputs` (vedere `submit_nonce`): gli output elencati vengono pagati per primi, il resto va al firmatario effettivo
- Non imposto dal consenso: la validazione dei blocchi non controlla la destinazione del coinbase

**Risoluzione dell'assegnazione**:
```cpp
effective_signer = GetEffectiveSigner(plot_address, height, view.GetForgingAssignment(plot_address, height));
coinbase_script = P2WPKH(effective_signer);
```

**Implementazione**: `src/pocx/mining/block_builder.cpp:BuildBlock()`

---

## Scaling dinamico

### Limiti dello scaling

**Scopo**: Aumentare la difficoltà di generazione dei plot man mano che la rete matura per prevenire l'inflazione della capacità

**Struttura**:
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Livello minimo accettato
    uint32_t nPoCXTargetCompression;  // Livello raccomandato
};
```

**Relazione**: `target = min + 1` (sempre un livello sopra il minimo)

### Programma di aumento dello scaling

I livelli di scaling aumentano secondo un **programma a intervalli esponenziali** basato sugli intervalli di halving:

| Periodo | Altezza blocco | Halving | Min | Target |
|---------|----------------|---------|-----|--------|
| Anni 0-4 | 0 a 1049999 | 0 | X1 | X2 |
| Anni 4-12 | 1050000 a 3149999 | 1-2 | X2 | X3 |
| Anni 12-28 | 3150000 a 7349999 | 3-6 | X3 | X4 |
| Anni 28-60 | 7350000 a 15749999 | 7-14 | X4 | X5 |
| Anni 60-124 | 15750000 a 32549999 | 15-30 | X5 | X6 |
| Anni 124+ | 32550000+ | 31+ | X6 | X7 |

**Altezze chiave** (anni → halving → blocchi):
- Anno 4: Halving 1 al blocco 1050000
- Anno 12: Halving 3 al blocco 3150000
- Anno 28: Halving 7 al blocco 7350000
- Anno 60: Halving 15 al blocco 15750000
- Anno 124: Halving 31 al blocco 32550000

### Difficoltà del livello di scaling

**Scaling del PoW**:
- Livello di scaling X0: baseline POC2 (teorico)
- Livello di scaling X1: baseline XOR-transpose
- Livello di scaling Xn: 2^(n-1) × lavoro X1 incorporato
- Ogni livello raddoppia il lavoro di generazione del plot

**Allineamento economico**:
- Le ricompense dei blocchi si dimezzano → la difficoltà di generazione dei plot aumenta
- Mantiene il margine di sicurezza: costo creazione plot > costo lookup
- Previene l'inflazione della capacità dai miglioramenti hardware

### Validazione dei plot

**Regole di validazione**:
- Intervallo accettato: minimo ≤ livello di scaling ≤ target
- Tutto ciò che è fuori da questo intervallo viene rifiutato (`bad-pocx-compression`)

**Recupero dei limiti**:
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
```

**Implementazione**: `src/pocx/consensus/params.h:GetPoCXCompressionBounds()`, `src/pocx/consensus/params.cpp`

---

## Configurazione della rete

### Nodi seed e DNS seed

**Stato**: Attivo (mainnet attiva dal 3 maggio 2026)

**DNS seed mainnet**:
- `seeds.bitcoin-pocx.org`
- `bitcoin-pocx.bootseed.net`

**DNS seed testnet**:
- `testnet.seeds.bitcoin-pocx.org`

**Configurazione**:
- Seed fissi inclusi in `src/pocx/pocx_seeds.h` (formato BIP155)
- Connessioni peer manuali supportate anche tramite `-addnode`

**Implementazione**: `src/kernel/chainparams.cpp`

### Checkpoint

**Checkpoint**: Nessuno (la base Bitcoin Core v31 non ha un meccanismo di checkpoint)

**Minimum Chain Work / Assume-Valid**: `nMinimumChainWork` e `defaultAssumeValid` sono attualmente non impostati (zero) su mainnet e testnet

---

## Configurazione del protocollo P2P

### Versione del protocollo

**Base**: Protocollo Bitcoin Core v31.3
- **Versione del protocollo**: Ereditata da Bitcoin Core
- **Service bits**: Servizi Bitcoin standard
- **Tipi di messaggio**: Messaggi P2P Bitcoin standard

**Estensioni PoCX**:
- Gli header dei blocchi includono campi specifici PoCX
- I messaggi dei blocchi includono i dati della prova PoCX
- Le regole di validazione applicano il consenso PoCX

**Compatibilità**: I nodi PoCX sono incompatibili con i nodi Bitcoin PoW (consenso diverso)

**Implementazione**: `src/protocol.h`, `src/net_processing.cpp`

---

## Struttura della directory dati

### Directory predefinita

**Posizione**: `.bitcoin-pocx/` (separata da Bitcoin Core)
- Linux: `~/.bitcoin-pocx/`
- macOS: `~/Library/Application Support/Bitcoin-PocX/`
- Windows: `%LOCALAPPDATA%\Bitcoin-PocX\` (`%APPDATA%\Bitcoin-PocX\` viene usata se esiste già)

### Contenuti della directory

```
.bitcoin-pocx/
├── blocks/              # Dati dei blocchi
│   ├── blk*.dat        # File dei blocchi
│   ├── rev*.dat        # Dati di undo
│   └── index/          # Indice dei blocchi (LevelDB)
├── chainstate/         # Set UTXO + assegnazioni di forging (LevelDB)
├── wallets/            # File del wallet
│   └── wallet.dat      # Wallet predefinito
├── bitcoin.conf        # File di configurazione
├── debug.log           # Log di debug
├── peers.dat           # Indirizzi dei peer
├── mempool.dat         # Persistenza della mempool
└── banlist.dat         # Peer bannati
```

### Differenze chiave da Bitcoin

**Database chainstate**:
- Standard: Set UTXO
- **Aggiunta PoCX**: Stato delle assegnazioni di forging
- Aggiornamenti atomici: UTXO + assegnazioni aggiornati insieme
- Dati di undo sicuri per le riorganizzazioni per le assegnazioni

**File dei blocchi**:
- Formato blocco Bitcoin standard
- **Aggiunta PoCX**: Esteso con campi prova PoCX (account_id, seed, nonce, compression, quality, signature, pubkey)

### Esempio di file di configurazione

**bitcoin.conf**:
```ini
# Selezione della rete
#testnet=1
#regtest=1

# Impostazioni RPC
server=1
rpcuser=yourusername
rpcpassword=yourpassword
rpcallowip=127.0.0.1
rpcport=8332

# Impostazioni di connessione
listen=1
port=8338
maxconnections=125
```

---

## Riferimenti al codice

- **Chainparams**: `src/kernel/chainparams.cpp`
- **Parametri di consenso**: `src/consensus/params.h`
- **Limiti di compressione**: `src/pocx/consensus/params.h`, `src/pocx/consensus/params.cpp`
- **Calcolo del base target genesis**: `src/pocx/consensus/params.cpp`
- **Logica di pagamento coinbase**: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- **Storage dello stato delle assegnazioni**: `src/coins.h`, `src/coins.cpp` (estensioni CCoinsViewCache)

---

## Riferimenti incrociati

Capitoli correlati:
- [Capitolo 2: Formato dei plot](2-plot-format.md) - Livelli di scaling nella generazione dei plot
- [Capitolo 3: Consenso e mining](3-consensus-and-mining.md) - Validazione dello scaling, sistema di assegnazioni
- [Capitolo 4: Assegnazioni di forging](4-forging-assignments.md) - Parametri di ritardo delle assegnazioni
- [Capitolo 5: Sicurezza temporale](5-timing-security.md) - Motivazione di MAX_FUTURE_BLOCK_TIME

---

[← Precedente: Sincronizzazione temporale](5-timing-security.md) | [📘 Indice](index.md) | [Successivo: Riferimento RPC →](7-rpc-reference.md)
