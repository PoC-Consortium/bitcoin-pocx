[← Anterior: Referință RPC](7-rpc-reference.md) | [📘 Cuprins](index.md)

---

# Capitolul 8: Ghid de utilizare portofel și GUI

Ghid complet pentru portofelul Qt Bitcoin-PoCX și gestionarea atribuirilor de forjare.

---

## Cuprins

1. [Prezentare generală](#prezentare-generală)
2. [Unități monetare](#unități-monetare)
3. [Dialogul pentru atribuiri de forjare](#dialogul-pentru-atribuiri-de-forjare)
4. [Istoricul tranzacțiilor](#istoricul-tranzacțiilor)
5. [Cerințe pentru adrese](#cerințe-pentru-adrese)
6. [Integrarea mineritului](#integrarea-mineritului)
7. [Depanare](#depanare)
8. [Bune practici de securitate](#bune-practici-de-securitate)

---

## Prezentare generală

### Funcționalitățile portofelului Bitcoin-PoCX

Portofelul Qt Bitcoin-PoCX (`bitcoin-qt`) oferă:
- Funcționalitatea standard a portofelului Bitcoin Core (trimitere, primire, gestionarea tranzacțiilor)
- **Manager de atribuiri de forjare**: GUI pentru crearea/revocarea atribuirilor de plot-uri
- **Funcționalități de minerit**: RPC-urile de minerit și atribuirile de forjare sunt întotdeauna disponibile când se compilează cu `ENABLE_POCX=ON`
- **Istoric tranzacții**: Afișarea tranzacțiilor de atribuire și revocare

### Pornirea portofelului

**Doar nod** (fără minerit):
```bash
./build/bin/bitcoin-qt
```

**Cu RPC** (pentru mineri externi):
```bash
./build/bin/bitcoin-qt -server
```

**Alternativă linie de comandă**:
```bash
./build/bin/bitcoind
```

### Cerințe pentru minerit

**Pentru operațiuni de minerit**:
- Portofel cu adrese P2WPKH și chei private
- Plotter extern (`pocx_plotter`) pentru generarea plot-urilor
- Miner extern (`pocx_miner`) pentru minerit

**Pentru mineritul în pool**:
- Creați atribuire de forjare către adresa pool-ului
- Nu este nevoie de portofel pe mașina de minerit; nodul pool-ului păstrează cheia de forjare în portofelul său

---

## Unități monetare

### Afișarea unităților

Bitcoin-PoCX folosește unitatea monetară **BTCX** (nu BTC):

| Unitate | Satoshi | 1 BTCX afișat ca |
|---------|---------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**Setări GUI**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Dialogul pentru atribuiri de forjare

### Accesarea dialogului

- **Tab în bara de instrumente**: „Forging Assignment" în bara de instrumente principală (vizibil când se compilează cu `ENABLE_POCX=ON`). Mai întâi trebuie încărcat un portofel: la prima pornire faceți clic pe „Create a new wallet", apoi creați o adresă de plot în Receive, cu tipul de adresă „Bech32 (SegWit)".
- **Dimensiune fereastră**: 600×450 pixeli

### Modurile dialogului

#### Modul 1: Creare atribuire

**Scop**: Delegați drepturile de forjare către pool sau altă adresă, păstrând în același timp proprietatea plot-ului.

**Cazuri de utilizare**:
- Minerit în pool (atribuire către adresa pool-ului)
- Stocare la rece (cheia de minerit separată de proprietatea plot-ului)
- Infrastructură partajată (delegare către portofel online)

**Cerințe**:
- Adresă de plot (P2WPKH bech32, trebuie să dețineți cheia privată)
- Adresă de forjare (P2WPKH bech32, diferită de adresa de plot)
- Portofel deblocat (dacă este criptat). Dialogul nu cere parola: deblocați mai întâi în Window → Console cu `walletpassphrase "your_passphrase" 300`
- Adresa de plot are UTXO-uri confirmate

**Pași**:
1. Selectați modul „Create Assignment" (creare atribuire)
2. Alegeți adresa de plot din dropdown sau introduceți manual
3. Introduceți adresa de forjare (pool sau delegat)
4. Faceți clic pe „Send Assignment" (trimite atribuirea; butonul este etichetat „Send Transaction" până când este selectat un mod și este activat când intrările sunt valide)
5. Tranzacția este difuzată imediat
6. Atribuirea devine activă după `nForgingAssignmentDelay` blocuri:
   - Mainnet/Testnet: 30 blocuri (~1 oră)
   - Regtest: 4 blocuri (~8 minute la spațiere de 120s)

**Taxa de tranzacție**: Fixată la 10× `minRelayFee` în GUI; RPC-urile `create_assignment` / `revoke_assignment` acceptă un `fee_rate` opțional

**Structura tranzacției**:
- Intrare: UTXO de la adresa de plot (demonstrează proprietatea)
- Ieșire OP_RETURN (script de 46 octeți, sarcină utilă de date de 44 octeți): marker `POCX` + plot_address + forging_address
- Ieșire rest: Returnat în portofel

#### Modul 2: Revocare atribuire

**Scop**: Anulați atribuirea de forjare și returnați drepturile proprietarului plot-ului.

**Cerințe**:
- Adresă de plot (trebuie să dețineți cheia privată)
- Plot-ul este în starea ASSIGNED (un plot ASSIGNING nu poate fi revocat până când atribuirea nu se activează; altfel: „Cannot revoke assignment: plot is in ... state")
- Portofel deblocat (dacă este criptat); deblocați așa cum este descris la Modul 1
- Adresa de plot are UTXO-uri confirmate

**Pași**:
1. Selectați modul „Revoke Assignment" (revocare atribuire)
2. Alegeți adresa de plot
3. Faceți clic pe „Send Revocation" (trimite revocarea)
4. Tranzacția este difuzată imediat
5. Revocarea devine efectivă după `nForgingRevocationDelay` blocuri:
   - Mainnet/Testnet: 720 blocuri (~24 ore)
   - Regtest: 8 blocuri (~16 minute la spațiere de 120s)

**Efect**:
- Adresa de forjare poate încă forja în perioada de întârziere
- Proprietarul plot-ului recâștigă drepturile după finalizarea revocării
- Poate crea atribuire nouă ulterior

**Structura tranzacției**:
- Intrare: UTXO de la adresa de plot (demonstrează proprietatea)
- Ieșire OP_RETURN (script de 26 octeți, sarcină utilă de date de 24 octeți): marker `XCOP` + plot_address
- Ieșire rest: Returnat în portofel

#### Modul 3: Verificare stare atribuire

**Scop**: Interogați starea curentă a atribuirii pentru orice adresă de plot.

**Cerințe**: Portofel încărcat (doar citire, nu sunt necesare chei private sau deblocare). Fără portofel folosiți `bitcoin-cli get_assignment`.

**Pași**:
1. Selectați modul „Check Assignment Status" (verificare stare atribuire)
2. Introduceți adresa de plot
3. Faceți clic pe „Check Status" (verifică starea)
4. Caseta de stare afișează starea curentă cu detalii

**Indicatoare de stare** (codificate pe culori):

**Gri - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Portocaliu - ASSIGNING**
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

**Roșu-portocaliu - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Roșu - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Istoricul tranzacțiilor

### Afișarea tranzacțiilor de atribuire

- **Tip**: „Assignment" (atribuire)
- **Pictogramă**: Pictogramă de minerit (la fel ca blocurile minate)
- **Coloana adresă**: Adresa de plot (adresa ale cărei drepturi de forjare sunt atribuite)
- **Coloana sumă**: Taxa tranzacției (negativă, tranzacție de ieșire)
- **Coloana stare**: Număr de confirmări (0-6+)

**Detalii** (la clic):
- ID tranzacție
- Adresa de plot a atribuirii
- Adresa de forjare a atribuirii (parsată din OP_RETURN)
- Înălțimea de activare a atribuirii („Pending confirmation" până la confirmare)
- Taxa tranzacției
- Timestamp

### Afișarea tranzacțiilor de revocare

- **Tip**: „Revocation" (revocare)
- **Pictogramă**: Pictogramă de minerit
- **Coloana adresă**: Adresa de plot
- **Coloana sumă**: Taxa tranzacției (negativă)
- **Coloana stare**: Număr de confirmări

**Detalii** (la clic):
- ID tranzacție
- Adresa de plot a revocării
- Înălțime efectivă revocare
- Taxa tranzacției
- Timestamp

### Filtrarea tranzacțiilor

**Filtre disponibile**:
- „All" (toate; implicit, include atribuiri/revocări)
- Interval de date
- Sumă minimă
- Căutare după adresă
- Căutare după ID tranzacție
- Căutare după etichetă (dacă adresa are etichetă)

**Notă**: Tranzacțiile de atribuire/revocare apar momentan sub filtrul „All". Filtrul dedicat pentru tip nu este încă implementat.

### Sortarea tranzacțiilor

**Ordine de sortare** (după cheia de sortare a interfeței):
- Trimis (SendToAddress, SendToOther)
- Primit (RecvWithAddress, RecvFromOther)
- Atribuire (PoCXAssignment)
- Revocare (PoCXRevocation)
- Altele / Generat

---

## Cerințe pentru adrese

### Doar P2WPKH (SegWit v0)

**Operațiunile de forjare necesită**:
- Adrese codificate Bech32 (începând cu „pocx1q" mainnet, „tpocx1q" testnet, „rpocx1q" regtest)
- Format P2WPKH (Pay-to-Witness-Public-Key-Hash)
- Hash de cheie de 20 octeți

**NU sunt suportate**:
- P2PKH (legacy, începând cu „b" pe mainnet)
- P2SH (SegWit wrapped, începând cu „d" pe mainnet)
- P2TR (Taproot, începând cu „pocx1p")

**Rațiune**: Semnăturile blocurilor PoCX necesită format specific witness v0 pentru validarea dovezii.

### Filtrarea dropdown-ului de adrese

**ComboBox adresă de plot**:
- Populat automat cu adresele de primire din portofel
- Filtrează adresele non-P2WPKH
- Afișează format: „Etichetă (adresă)" dacă are etichetă, altfel doar adresa
- Primul element: „-- Enter custom address --" (introduceți o adresă personalizată) pentru introducere manuală

**Introducere manuală**:
- Validează formatul la introducere
- Trebuie să fie P2WPKH bech32 valid
- Butonul este dezactivat dacă formatul este invalid

### Mesaje de eroare la validare

**Erori în dialog**:
- „Plot address must be segwit v0 (bech32)"
- O adresă de forjare invalidă dezactivează în mod silențios butonul Send
- „Invalid address format"
- „No coins available at the plot address. Cannot prove ownership."
- „Cannot create transactions with watch-only wallet"
- „Wallet not available"
- „Failed to sign forging assignment transaction" / „Failed to sign forging revocation transaction" (portofelul este blocat; RPC-urile raportează în schimb „Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Integrarea mineritului

### Cerințe de configurare

**Configurare nod**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Cerințe portofel**:
- Adrese P2WPKH pentru proprietatea plot-ului
- Cheia privată a adresei de plot (sau a adresei de forjare cât timp o atribuire este activă)
- UTXO-uri confirmate pentru crearea tranzacțiilor

**Instrumente externe**:
- `pocx_plotter`: Generează fișiere plot
- `pocx_miner`: Scanează plot-uri și trimite nonce-uri

### Flux de lucru

#### Minerit solo

1. **Generați fișiere plot**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. Opțiunea `-x <scaling_level>` stabilește nivelul de scalare al plot-ului (implicit: 1).

2. **Porniți nodul** cu RPC activat:
   ```bash
   bitcoin-qt -server
   ```

3. **Configurați minerul** în `miner_config.yaml`:
   - Sub `chains:` setați endpoint-ul RPC al nodului (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), autentificarea prin cookie (`rpc_auth` cu `type: cookie` și `cookie_path` indicând fișierul `.cookie` din directorul de date al nodului) și `submission_mode: wallet`
   - Enumerați directoarele cu fișiere plot sub `plot_dirs:`

4. **Porniți mineritul**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Monitorizați**:
   - Minerul apelează `get_mining_info` la fiecare bloc
   - Scanează plot-urile pentru cel mai bun deadline
   - Apelează `submit_nonce` când găsește soluție
   - Nodul validează și forjează blocul automat

#### Minerit în pool

1. **Generați fișiere plot** (la fel ca mineritul solo)

2. **Creați atribuire de forjare**:
   - Deschideți dialogul pentru atribuiri de forjare
   - Selectați adresa de plot
   - Introduceți adresa de forjare a pool-ului
   - Faceți clic pe „Send Assignment"
   - Așteptați întârzierea de activare (30 blocuri mainnet/testnet)

3. **Configurați minerul**:
   - Îndreptați către endpoint-ul **pool-ului** (nu nodul local)
   - Pool-ul gestionează `submit_nonce` către lanț

4. **Operațiunea pool-ului**:
   - Portofelul pool-ului are cheile private ale adresei de forjare
   - Pool-ul validează trimiterile de la mineri
   - Pool-ul apelează `submit_nonce` către blockchain
   - Pool-ul distribuie recompensele conform politicii pool-ului

### Recompense Coinbase

**Fără atribuire**:
- Coinbase plătește direct adresa proprietarului plot-ului
- Verificați soldul la adresa de plot

**Cu atribuire**:
- Coinbase plătește adresa de forjare
- Pool-ul primește recompensele
- Minerul primește partea de la pool

Acesta este comportamentul implicit al nodului. Un pool își poate plăti participanții direct prin parametrul `coinbase_outputs` al `submit_nonce`, iar destinația coinbase nu este impusă de consens.

**Calendarul recompenselor**:
- Inițial: 10 BTCX per bloc
- Înjumătățire: La fiecare 1050000 blocuri (~4 ani)
- Calendar: 10 → 5 → 2.5 → 1.25 → ...

---

## Depanare

### Probleme comune

#### „Cannot create transactions with watch-only wallet"

- **Cauză**: Portofelul încărcat a fost creat cu cheile private dezactivate
- **Soluție**: Deschideți sau creați un portofel care are cheile private activate (File → Create Wallet…, lăsați „Disable Private Keys" nebifat), importați acolo cheia de plot cu RPC-ul `importdescriptors` (ex. un descriptor `wpkh(<WIF>)`) și selectați acel portofel

#### „Cannot create assignment: plot is in ... state"

- **Cauză**: Plot-ul nu este în starea UNASSIGNED sau REVOKED
- **Soluție**:

1. Revocați atribuirea existentă
2. Așteptați întârzierea de revocare (720 blocuri mainnet/testnet, 8 blocuri regtest)
3. Creați atribuire nouă

#### „Plot address must be P2WPKH (bech32)" / „Forging address must be P2WPKH (bech32)"

- **Cauză**: Adresa nu este P2WPKH bech32
- **Soluție**:
  - Folosiți adrese începând cu „pocx1q" (mainnet) sau „tpocx1q" (testnet)
  - Generați adresă nouă dacă este necesar: `getnewaddress "" "bech32"`

#### „min relay fee not met"

- **Cauză**: Congestie în mempool-ul rețelei sau taxă prea mică pentru relay
- **Soluție**:
  - Folosiți RPC-ul `create_assignment` / `revoke_assignment` cu un `fee_rate` mai mare (taxa din dialog este fixă)
  - Așteptați să se elibereze mempool-ul

#### „ASSIGNING - Assignment pending activation"

- **Cauză**: Întârzierea de activare nu s-a scurs încă
- **Soluție**:
  - Verificați starea: blocuri rămase până la activare
  - Așteptați să se încheie perioada de întârziere

#### „No coins available at the plot address"

- **Cauză**: Adresa de plot nu are UTXO-uri confirmate
- **Soluție**:

1. Trimiteți fonduri la adresa de plot
2. Așteptați 1 confirmare
3. Reîncercați crearea atribuirii

### Pași de depanare

1. **Verificați starea portofelului**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Verificați proprietatea adresei**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Verificați: "ismine": true, "solvable": true
   ```

3. **Verificați starea atribuirii**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Vizualizați tranzacțiile recente**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Verificați sincronizarea nodului**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verificați: blocks == headers (complet sincronizat)
   ```

---

## Bune practici de securitate

### Securitatea adresei de plot

**Gestionarea cheilor**:
- Stocați cheile private ale adresei de plot în siguranță
- Tranzacțiile de atribuire demonstrează proprietatea prin semnătură
- Doar proprietarul plot-ului poate crea/revoca atribuiri

**Backup**:
- Faceți backup regulat la portofel (`backupwallet`)
- Stocați wallet.dat într-o locație sigură

### Delegarea adresei de forjare

**Model de securitate**:
- Adresa de forjare primește recompensele de bloc
- Adresa de forjare poate semna blocuri (minerit)
- Adresa de forjare **nu poate** modifica sau revoca atribuirea
- Proprietarul plot-ului păstrează controlul complet

**Cazuri de utilizare**:
- **Delegare portofel online**: Cheia de plot în stocare la rece, cheia de forjare în portofel online pentru minerit
- **Minerit în pool**: Delegare către pool, păstrare proprietate plot
- **Infrastructură partajată**: Mineri multipli, o singură adresă de forjare

### Sincronizarea timpului rețelei

**Importanță**:
- Consensul PoCX necesită timp precis
- Deriva ceasului >10s declanșează avertizare
- Deriva ceasului >15s previne mineritul

**Soluție**:
- Păstrați ceasul sistemului sincronizat cu NTP
- Monitorizați: `bitcoin-cli getnetworkinfo` pentru avertizări offset timp
- Folosiți servere NTP fiabile

### Întârzieri atribuiri

**Întârziere de activare** (30 blocuri mainnet/testnet):
- Previne reatribuirea rapidă în timpul fork-urilor de lanț
- Permite rețelei să atingă consensul
- Nu poate fi ocolită

**Întârziere de revocare** (720 blocuri mainnet/testnet):
- Oferă stabilitate pentru pool-urile de minerit
- Previne atacurile de tip „griefing" asupra atribuirilor
- Adresa de forjare rămâne activă în timpul întârzierii

### Criptarea portofelului

**Activați criptarea**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Deblocați pentru tranzacții**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Bune practici**:
- Folosiți parolă puternică (20+ caractere)
- Nu stocați parola în text clar
- Blocați portofelul după crearea atribuirilor, cu excepția cazului în care acest nod minează solo: semnarea blocurilor necesită portofelul deblocat. Un nod care minează solo trebuie să rămână deblocat (`walletpassphrase "your_passphrase" <seconds>` cu un timeout care acoperă sesiunea de minerit); altfel `submit_nonce` eșuează cu „Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Referințe cod

- **Dialogul pentru atribuiri de forjare**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Afișare tranzacții**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Parsare tranzacții**: `src/qt/transactionrecord.cpp`
- **Integrare portofel**: `src/pocx/assignments/transactions.cpp`
- **RPC-uri atribuiri**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI principal**: `src/qt/bitcoingui.cpp`

---

## Referințe încrucișate

Capitole conexe:
- [Capitolul 3: Consens și minerit](3-consensus-and-mining.md) - Procesul de minerit
- [Capitolul 4: Atribuiri de forjare](4-forging-assignments.md) - Arhitectura atribuirilor
- [Capitolul 6: Parametri de rețea](6-network-parameters.md) - Valorile întârzierilor atribuirilor
- [Capitolul 7: Referință RPC](7-rpc-reference.md) - Detalii comenzi RPC

---

[← Anterior: Referință RPC](7-rpc-reference.md) | [📘 Cuprins](index.md)
