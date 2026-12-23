[← Forrige: RPC-reference](7-rpc-reference.md) | [📘 Indholdsfortegnelse](index.md)

---

# Kapitel 8: Wallet- og GUI-brugervejledning

Komplet vejledning til Bitcoin-PoCX Qt-wallet og forging assignment-styring.

---

## Indholdsfortegnelse

1. [Oversigt](#oversigt)
2. [Valutaenheder](#valutaenheder)
3. [Forging Assignment-dialog](#forging-assignment-dialog)
4. [Transaktionshistorik](#transaktionshistorik)
5. [Adressekrav](#adressekrav)
6. [Miningintegration](#miningintegration)
7. [Fejlfinding](#fejlfinding)
8. [Bedste sikkerhedspraksis](#bedste-sikkerhedspraksis)

---

## Oversigt

### Bitcoin-PoCX Wallet-funktioner

Bitcoin-PoCX Qt-wallet (`bitcoin-qt`) giver:
- Standard Bitcoin Core wallet-funktionalitet (send, modtag, transaktionsstyring)
- **Forging Assignment Manager**: GUI til oprettelse/tilbagekaldelse af plotassignments
- **Miningfunktioner**: Mining-RPC'er og forging assignments er altid tilgængelige, når der er kompileret med `ENABLE_POCX=ON`
- **Transaktionshistorik**: Visning af assignment- og tilbagekaldelsestransaktioner

### Start af wallet

**Kun node** (ingen mining):
```bash
./build/bin/bitcoin-qt
```

**Med RPC** (til eksterne minere):
```bash
./build/bin/bitcoin-qt -server
```

**Kommandolinjealternativ**:
```bash
./build/bin/bitcoind
```

### Miningkrav

**Til miningoperationer**:
- Wallet med P2WPKH-adresser og private nøgler
- Ekstern plotter (`pocx_plotter`) til plotgenerering
- Ekstern miner (`pocx_miner`) til mining

**Til pool-mining**:
- Opret forging assignment til pooladresse
- Wallet ikke krævet på pool-server (pool styrer nøgler)

---

## Valutaenheder

### Enhedsvisning

Bitcoin-PoCX bruger valutaenheden **BTCX** (ikke BTC):

| Enhed | Satoshis | Visning |
|-------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100000000 sat |

**GUI-indstillinger**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Forging Assignment-dialog

### Adgang til dialogen

**Fane i værktøjslinjen**: Miningikon i hovedværktøjslinjen (synligt, når der er kompileret med `ENABLE_POCX=ON`)
**Vinduesstørrelse**: 600×450 pixels

### Dialogtilstande

#### Tilstand 1: Opret assignment

**Formål**: Deleger forging-rettigheder til pool eller anden adresse, mens plotejerskab bevares.

**Anvendelsestilfælde**:
- Pool-mining (tildel til pooladresse)
- Cold storage (miningnøgle adskilt fra plotejerskab)
- Delt infrastruktur (deleger til hot wallet)

**Krav**:
- Plotadresse (P2WPKH bech32, skal eje privat nøgle)
- Forging-adresse (P2WPKH bech32, forskellig fra plotadresse)
- Wallet oplåst (hvis krypteret)
- Plotadresse har bekræftede UTXO'er

**Trin**:
1. Vælg tilstanden "Create Assignment" (opret assignment)
2. Vælg plotadresse fra dropdown eller indtast manuelt
3. Indtast forging-adresse (pool eller delegeret)
4. Klik "Send Assignment" (knap aktiveret, når inputs er gyldige)
5. Transaktion udsendes øjeblikkeligt
6. Assignment aktiv efter `nForgingAssignmentDelay` blokke:
   - Mainnet/Testnet: 30 blokke (~1 time)
   - Regtest: 4 blokke (~8 minutter ved 120s-afstand)

**Transaktionsgebyr**: Fast 10× `minRelayFee` i GUI'en; RPC'erne `create_assignment` / `revoke_assignment` accepterer en valgfri `fee_rate`

**Transaktionsstruktur**:
- Input: UTXO fra plotadresse (beviser ejerskab)
- OP_RETURN-output (46-byte script, 44-byte datapayload): `POCX`-markør + plot_address + forging_address
- Byttepenge-output: Returneret til wallet

#### Tilstand 2: Tilbagekald assignment

**Formål**: Annuller forging assignment og returner rettigheder til plotejer.

**Krav**:
- Plotadresse (skal eje privat nøgle)
- Wallet oplåst (hvis krypteret)
- Plotadresse har bekræftede UTXO'er

**Trin**:
1. Vælg tilstanden "Revoke Assignment" (tilbagekald assignment)
2. Vælg plotadresse
3. Klik "Send Revocation"
4. Transaktion udsendes øjeblikkeligt
5. Tilbagekaldelse træder i kraft efter `nForgingRevocationDelay` blokke:
   - Mainnet/Testnet: 720 blokke (~24 timer)
   - Regtest: 8 blokke (~16 minutter ved 120s-afstand)

**Effekt**:
- Forging-adresse kan stadig forge i forsinkelsesperioden
- Plotejer genvinder rettigheder, når tilbagekaldelsen er færdig
- Kan oprette ny assignment bagefter

**Transaktionsstruktur**:
- Input: UTXO fra plotadresse (beviser ejerskab)
- OP_RETURN-output (26-byte script, 24-byte datapayload): `XCOP`-markør + plot_address
- Byttepenge-output: Returneret til wallet

#### Tilstand 3: Kontroller assignment-status

**Formål**: Forespørg nuværende assignment-tilstand for enhver plotadresse.

**Krav**: Indlæst wallet (skrivebeskyttet, ingen private nøgler eller oplåsning nødvendig). Uden wallet bruges `bitcoin-cli get_assignment`.

**Trin**:
1. Vælg tilstanden "Check Assignment Status" (kontroller assignment-status)
2. Indtast plotadresse
3. Klik "Check Status"
4. Statusboks viser nuværende tilstand med detaljer

**Tilstandsindikatorer** (farvekodede):

**Grå - UNASSIGNED**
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

**Grøn - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Rødorange - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Rød - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Transaktionshistorik

### Assignment-transaktionsvisning

**Type**: "Assignment"
**Ikon**: Miningikon (samme som minede blokke)

**Adressekolonne**: Plotadresse (adresse, hvis forging-rettigheder tildeles)
**Beløbskolonne**: Transaktionsgebyr (negativt, udgående transaktion)
**Statuskolonne**: Bekræftelsestal (0-6+)

**Detaljer** (når der klikkes):
- Transaktions-ID
- Assignment-plotadresse
- Assignment-forging-adresse (parset fra OP_RETURN)
- Assignment-aktiveringshøjde ("Pending confirmation" indtil bekræftet)
- Transaktionsgebyr
- Tidsstempel

### Tilbagekaldelsestransaktionsvisning

**Type**: "Revocation"
**Ikon**: Miningikon

**Adressekolonne**: Plotadresse
**Beløbskolonne**: Transaktionsgebyr (negativt)
**Statuskolonne**: Bekræftelsestal

**Detaljer** (når der klikkes):
- Transaktions-ID
- Tilbagekaldelses-plotadresse
- Højde, hvor tilbagekaldelsen træder i kraft
- Transaktionsgebyr
- Tidsstempel

### Transaktionsfiltrering

**Tilgængelige filtre**:
- "All" (standard, inkluderer assignments/tilbagekaldelser)
- Datointerval
- Minimumsbeløb
- Søg efter adresse
- Søg efter transaktions-ID
- Søg efter etiket (hvis adresse er mærket)

**Bemærkning**: Assignment-/tilbagekaldelsestransaktioner vises i øjeblikket under filteret "All". Et dedikeret typefilter er endnu ikke implementeret.

### Transaktionssortering

**Sorteringsrækkefølge** (efter UI-sorteringsnøgle):
- Sendt (SendToAddress, SendToOther)
- Modtaget (RecvWithAddress, RecvFromOther)
- Assignment (PoCXAssignment)
- Tilbagekaldelse (PoCXRevocation)
- Andet / genereret

---

## Adressekrav

### Kun P2WPKH (SegWit v0)

**Forging-operationer kræver**:
- Bech32-kodede adresser (starter med "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- P2WPKH-format (Pay-to-Witness-Public-Key-Hash)
- 20-byte nøglehash

**IKKE understøttet**:
- P2PKH (legacy, starter med "b" på mainnet)
- P2SH (wrapped SegWit, starter med "d" på mainnet)
- P2TR (Taproot, starter med "pocx1p")

**Rationale**: PoCX-bloksignaturer kræver specifikt witness v0-format til bevisvalidering.

### Adressedropdown-filtrering

**Plotadresse-combobox**:
- Automatisk udfyldt med wallets modtageadresser
- Filtrerer ikke-P2WPKH-adresser fra
- Viser format: "Label (address)" hvis mærket, ellers bare adressen
- Første element: "-- Enter custom address --" til manuel indtastning

**Manuel indtastning**:
- Validerer format, når det indtastes
- Skal være gyldig bech32 P2WPKH
- Knap deaktiveret, hvis format er ugyldigt

### Valideringsfejlmeddelelser

**Dialogfejl**:
- "Plot address must be segwit v0 (bech32)"
- En ugyldig forging-adresse deaktiverer Send-knappen uden meddelelse
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Error: Please enter the wallet passphrase with walletpassphrase first." (fra RPC)

---

## Miningintegration

### Opsætningskrav

**Node-konfiguration**:
```bash
# bitcoin.conf
server=1
```

**Wallet-krav**:
- P2WPKH-adresser til plotejerskab
- Private nøgler til mining (eller forging-adresse, hvis der bruges assignments)
- Bekræftede UTXO'er til transaktionsoprettelse

**Eksterne værktøjer**:
- `pocx_plotter`: Generer plotfiler
- `pocx_miner`: Scan plots og indsend nonces

### Workflow

#### Solo-mining

1. **Generer plotfiler**:
   ```bash
   pocx_plotter --account <plot_address_hash160> --seed <32_bytes> --nonces <count>
   ```

2. **Start node** med RPC aktiveret:
   ```bash
   bitcoin-qt -server
   ```

3. **Konfigurer miner**:
   - Peg mod nodens RPC-endpoint
   - Angiv plotfilmapper
   - Konfigurer konto-ID (fra plotadresse)

4. **Start mining**:
   ```bash
   pocx_miner --rpc-url http://localhost:8332 --plots /path/to/plots
   ```

5. **Overvåg**:
   - Miner kalder `get_mining_info` ved hver blok
   - Scanner plots for bedste deadline
   - Kalder `submit_nonce`, når løsning findes
   - Node validerer og forger blok automatisk

#### Pool-mining

1. **Generer plotfiler** (samme som solo-mining)

2. **Opret forging assignment**:
   - Åbn Forging Assignment-dialogen
   - Vælg plotadresse
   - Indtast poolens forging-adresse
   - Klik "Send Assignment"
   - Vent på aktiveringsforsinkelse (30 blokke mainnet/testnet)

3. **Konfigurer miner**:
   - Peg mod **pool**-endpoint (ikke lokal node)
   - Pool håndterer `submit_nonce` til kæden

4. **Pool-drift**:
   - Pool-wallet har forging-adressens private nøgler
   - Pool validerer indsendelser fra minere
   - Pool kalder `submit_nonce` til blockchain
   - Pool distribuerer belønninger ifølge poolpolitik

### Coinbase-belønninger

**Ingen assignment**:
- Coinbase betaler plotejeradresse direkte
- Kontroller saldo på plotadressen

**Med assignment**:
- Coinbase betaler forging-adresse
- Pool modtager belønninger
- Miner modtager andel fra pool

**Belønningsplan**:
- Indledende: 10 BTCX pr. blok
- Halvering: Hver 1050000 blok (~4 år)
- Plan: 10 → 5 → 2.5 → 1.25 → ...

---

## Fejlfinding

### Almindelige problemer

#### "Cannot create transactions with watch-only wallet"

**Årsag**: Wallet har importeret adressen uden privat nøgle
**Løsning**:
- Importer privat nøgle via `importdescriptors` RPC (f.eks. en `wpkh(<WIF>)`-deskriptor)
- Eller brug anden plotadresse ejet af wallet

#### "Cannot create assignment: plot is in ... state"

**Årsag**: Plot er ikke i tilstanden UNASSIGNED eller REVOKED
**Løsning**:
1. Tilbagekald eksisterende assignment
2. Vent på tilbagekaldelsesforsinkelse (720 blokke mainnet/testnet, 8 blokke regtest)
3. Opret ny assignment

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

**Årsag**: Adresse ikke P2WPKH bech32
**Løsning**:
- Brug adresser, der starter med "pocx1q" (mainnet) eller "tpocx1q" (testnet)
- Generer ny adresse, hvis nødvendigt: `getnewaddress "" "bech32"`

#### "min relay fee not met"

**Årsag**: Overbelastning af netværkets mempool eller gebyr for lavt til relay
**Løsning**:
- Forøg gebyrsatsparameteren
- Vent på mempool-rydning

#### "ASSIGNING - Assignment pending activation"

**Årsag**: Aktiveringsforsinkelse ikke udløbet endnu
**Løsning**:
- Kontroller status: blokke tilbage til aktivering
- Vent på, at forsinkelsesperioden udløber

#### "No coins available at the plot address"

**Årsag**: Plotadresse har ingen bekræftede UTXO'er
**Løsning**:
1. Send midler til plotadresse
2. Vent på 1 bekræftelse
3. Forsøg assignment-oprettelse igen

### Fejlfindingstrin

1. **Kontroller wallet-status**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Bekræft adresseejerskab**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Kontroller: "ismine": true, "solvable": true
   ```

3. **Kontroller assignment-status**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Se nylige transaktioner**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Kontroller nodesynkronisering**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Bekræft: blocks == headers (fuldt synkroniseret)
   ```

---

## Bedste sikkerhedspraksis

### Plotadressesikkerhed

**Nøglestyring**:
- Opbevar plotadressens private nøgler sikkert
- Assignment-transaktioner beviser ejerskab via signatur
- Kun plotejer kan oprette/tilbagekalde assignments

**Backup**:
- Tag regelmæssigt backup af wallet (`backupwallet`)
- Opbevar wallet.dat på sikker placering

### Forging-adressedelegering

**Sikkerhedsmodel**:
- Forging-adresse modtager blokbelønninger
- Forging-adresse kan signere blokke (mining)
- Forging-adresse **kan ikke** modificere eller tilbagekalde assignment
- Plotejer bevarer fuld kontrol

**Anvendelsestilfælde**:
- **Hot wallet-delegering**: Plotnøgle i cold storage, forging-nøgle i hot wallet til mining
- **Pool-mining**: Deleger til pool, bevar plotejerskab
- **Delt infrastruktur**: Flere minere, én forging-adresse

### Netværkstidssynkronisering

**Vigtighed**:
- PoCX-konsensus kræver nøjagtig tid
- Urdrift >10s udløser advarsel
- Urdrift >15s forhindrer mining

**Løsning**:
- Hold systemur synkroniseret med NTP
- Overvåg: `bitcoin-cli getnetworkinfo` for tidsforskydningsadvarsler
- Brug pålidelige NTP-servere

### Assignment-forsinkelser

**Aktiveringsforsinkelse** (30 blokke mainnet/testnet):
- Forebygger hurtig omtildeling under kædegafler
- Tillader netværk at nå konsensus
- Kan ikke omgås

**Tilbagekaldelsesforsinkelse** (720 blokke mainnet/testnet):
- Giver stabilitet til miningpools
- Forebygger assignment-"griefing"-angreb
- Forging-adresse forbliver aktiv i forsinkelsen

### Wallet-kryptering

**Aktiver kryptering**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Oplås til transaktioner**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Bedste praksis**:
- Brug stærk adgangsfrase (20+ tegn)
- Gem ikke adgangsfrase i klartekst
- Lås wallet efter oprettelse af assignments

---

## Kodereferencer

**Forging Assignment-dialog**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
**Transaktionsvisning**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
**Transaktionsparsning**: `src/qt/transactionrecord.cpp`
**Wallet-integration**: `src/pocx/assignments/transactions.cpp`
**Assignment-RPC'er**: `src/pocx/rpc/assignments_wallet.cpp`
**GUI Main**: `src/qt/bitcoingui.cpp`

---

## Krydsreferencer

Relaterede kapitler:
- [Kapitel 3: Konsensus og mining](3-consensus-and-mining.md) - Miningproces
- [Kapitel 4: Forging Assignments](4-forging-assignments.md) - Assignment-arkitektur
- [Kapitel 6: Netværksparametre](6-network-parameters.md) - Assignment-forsinkelsesværdier
- [Kapitel 7: RPC-reference](7-rpc-reference.md) - RPC-kommandodetaljer

---

[← Forrige: RPC-reference](7-rpc-reference.md) | [📘 Indholdsfortegnelse](index.md)
