[← Iepriekšējā: RPC atsauce](7-rpc-reference.md) | [📘 Satura rādītājs](index.md)

---

# 8. nodaļa: Maka un GUI lietotāja ceļvedis

Pilnīgs Bitcoin-PoCX Qt maka un kalšanas piešķīrumu pārvaldības ceļvedis.

---

## Satura rādītājs

1. [Pārskats](#pārskats)
2. [Valūtas vienības](#valūtas-vienības)
3. [Kalšanas piešķīrumu dialogs](#kalšanas-piešķīrumu-dialogs)
4. [Darījumu vēsture](#darījumu-vēsture)
5. [Adrešu prasības](#adrešu-prasības)
6. [Kalnrūpniecības integrācija](#kalnrūpniecības-integrācija)
7. [Problēmu novēršana](#problēmu-novēršana)
8. [Drošības labākā prakse](#drošības-labākā-prakse)

---

## Pārskats

### Bitcoin-PoCX maka funkcijas

Bitcoin-PoCX Qt maciņš (`bitcoin-qt`) nodrošina:
- Standarta Bitcoin Core maka funkcionalitāti (sūtīt, saņemt, darījumu pārvaldība)
- **Kalšanas piešķīrumu pārvaldnieks**: GUI piešķīrumu izveidei/atsaukšanai
- **Kalnrūpniecības funkcijas**: Kalnrūpniecības RPC un kalšanas piešķīrumi vienmēr ir pieejami, ja kompilēts ar `ENABLE_POCX=ON`
- **Darījumu vēsture**: Piešķīrumu un atsaukšanas darījumu attēlošana

### Maka palaišana

**Tikai mezgls** (bez kalnrūpniecības):
```bash
./build/bin/bitcoin-qt
```

**Ar RPC** (ārējiem kalnračiem):
```bash
./build/bin/bitcoin-qt -server
```

**Komandrindas alternatīva**:
```bash
./build/bin/bitcoind
```

### Kalnrūpniecības prasības

**Kalnrūpniecības operācijām**:
- Maciņš ar P2WPKH adresēm un privātajām atslēgām
- Ārējs ploteris (`pocx_plotter`) plotfailu ģenerēšanai
- Ārējs kalnracis (`pocx_miner`) kalnrūpniecībai

**Pūla kalnrūpniecībai**:
- Izveidot kalšanas piešķīrumu pūla adresei
- Maciņš nav nepieciešams pūla serverī (pūls pārvalda atslēgas)

---

## Valūtas vienības

### Vienību attēlošana

Bitcoin-PoCX izmanto **BTCX** valūtas vienību (nevis BTC):

| Vienība | Satoši | Attēlošana |
|------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100000000 sat |

**GUI iestatījumi**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Kalšanas piešķīrumu dialogs

### Piekļuve dialogam

**Rīkjoslas cilne**: Kalnrūpniecības ikona galvenajā rīkjoslā (redzama, ja kompilēts ar `ENABLE_POCX=ON`)
**Loga izmērs**: 600×450 pikseļi

### Dialoga režīmi

#### 1. režīms: Izveidot piešķīrumu

**Mērķis**: Deleģēt kalšanas tiesības pūlam vai citai adresei, saglabājot plotfaila īpašumtiesības.

**Lietošanas gadījumi**:
- Pūla kalnrūpniecība (piešķirt pūla adresei)
- Aukstā glabāšana (kalnrūpniecības atslēga atdalīta no plotfaila īpašumtiesībām)
- Dalīta infrastruktūra (deleģēt karstajam maciņam)

**Prasības**:
- Plotfaila adrese (P2WPKH bech32, jāpieder privātā atslēga)
- Kalšanas adrese (P2WPKH bech32, atšķirīga no plotfaila adreses)
- Maciņš atbloķēts (ja šifrēts)
- Plotfaila adresei ir apstiprināti UTXO

**Soļi**:
1. Izvēlieties "Create Assignment" režīmu
2. Izvēlieties plotfaila adresi no nolaižamās izvēlnes vai ievadiet manuāli
3. Ievadiet kalšanas adresi (pūla vai pilnvarnieka)
4. Noklikšķiniet "Send Assignment" (poga iespējota, kad ievades derīgas)
5. Darījums tiek pārraidīts nekavējoties
6. Piešķīrums aktīvs pēc `nForgingAssignmentDelay` blokiem:
   - Mainnet/Testnet: 30 bloki (~1 stunda)
   - Regtest: 4 bloki (~8 minūtes pie 120s intervāla)

**Darījuma maksa**: GUI fiksēta 10× `minRelayFee`; `create_assignment` / `revoke_assignment` RPC pieņem neobligātu `fee_rate`

**Darījuma struktūra**:
- Ievade: UTXO no plotfaila adreses (pierāda īpašumtiesības)
- OP_RETURN izvade (46 baitu skripts, 44 baitu datu lietderīgā krava): `POCX` marķieris + plot_address + forging_address
- Atlikuma izvade: Atgriezts maciņā

#### 2. režīms: Atsaukt piešķīrumu

**Mērķis**: Atcelt kalšanas piešķīrumu un atgriezt tiesības plotfaila īpašniekam.

**Prasības**:
- Plotfaila adrese (jāpieder privātā atslēga)
- Maciņš atbloķēts (ja šifrēts)
- Plotfaila adresei ir apstiprināti UTXO

**Soļi**:
1. Izvēlieties "Revoke Assignment" režīmu
2. Izvēlieties plotfaila adresi
3. Noklikšķiniet "Send Revocation"
4. Darījums tiek pārraidīts nekavējoties
5. Atsaukšana stājas spēkā pēc `nForgingRevocationDelay` blokiem:
   - Mainnet/Testnet: 720 bloki (~24 stundas)
   - Regtest: 8 bloki (~16 minūtes pie 120s intervāla)

**Efekts**:
- Kalšanas adrese joprojām var kalt aizkaves periodā
- Plotfaila īpašnieks atgūst tiesības pēc atsaukšanas pabeigšanas
- Var izveidot jaunu piešķīrumu pēc tam

**Darījuma struktūra**:
- Ievade: UTXO no plotfaila adreses (pierāda īpašumtiesības)
- OP_RETURN izvade (26 baitu skripts, 24 baitu datu lietderīgā krava): `XCOP` marķieris + plot_address
- Atlikuma izvade: Atgriezts maciņā

#### 3. režīms: Pārbaudīt piešķīruma statusu

**Mērķis**: Vaicāt pašreizējo piešķīruma stāvokli jebkurai plotfaila adresei.

**Prasības**: Ielādēts maciņš (tikai lasīšana, nav nepieciešamas privātās atslēgas vai atbloķēšana). Bez maciņa izmantojiet `bitcoin-cli get_assignment`.

**Soļi**:
1. Izvēlieties "Check Assignment Status" režīmu
2. Ievadiet plotfaila adresi
3. Noklikšķiniet "Check Status"
4. Statusa lodziņš parāda pašreizējo stāvokli ar detaļām

**Stāvokļa indikatori** (ar krāsu kodējumu):

**Pelēks - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Oranžs - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Zaļš - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Sarkani oranžs - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Sarkans - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Darījumu vēsture

### Piešķīruma darījuma attēlošana

**Tips**: "Assignment"
**Ikona**: Kalnrūpniecības ikona (tāda pati kā iegūtiem blokiem)

**Adreses kolonna**: Plotfaila adrese (adrese, kuras kalšanas tiesības tiek piešķirtas)
**Summas kolonna**: Darījuma maksa (negatīva, izejošs darījums)
**Statusa kolonna**: Apstiprinājumu skaits (0-6+)

**Detaļas** (uzklikšķinot):
- Darījuma ID
- Piešķīruma plotfaila adrese
- Piešķīruma kalšanas adrese (parsēta no OP_RETURN)
- Piešķīruma aktivizācijas augstums ("Pending confirmation" līdz apstiprināšanai)
- Darījuma maksa
- Laikspiedogs

### Atsaukšanas darījuma attēlošana

**Tips**: "Revocation"
**Ikona**: Kalnrūpniecības ikona

**Adreses kolonna**: Plotfaila adrese
**Summas kolonna**: Darījuma maksa (negatīva)
**Statusa kolonna**: Apstiprinājumu skaits

**Detaļas** (uzklikšķinot):
- Darījuma ID
- Atsaukšanas plotfaila adrese
- Atsaukšanas spēkā stāšanās augstums
- Darījuma maksa
- Laikspiedogs

### Darījumu filtrēšana

**Pieejamie filtri**:
- "All" (noklusējums, ietver piešķīrumus/atsaukšanas)
- Datumu diapazons
- Minimālā summa
- Meklēt pēc adreses
- Meklēt pēc darījuma ID
- Meklēt pēc iezīmes (ja adrese iezīmēta)

**Piezīme**: Piešķīrumu/atsaukšanas darījumi pašlaik parādās zem "All" filtra. Veltīts tipa filtrs vēl nav implementēts.

### Darījumu kārtošana

**Kārtošanas secība** (pēc saskarnes kārtošanas atslēgas):
- Nosūtīts (SendToAddress, SendToOther)
- Saņemts (RecvWithAddress, RecvFromOther)
- Piešķīrums (PoCXAssignment)
- Atsaukšana (PoCXRevocation)
- Cits / Ģenerēts

---

## Adrešu prasības

### Tikai P2WPKH (SegWit v0)

**Kalšanas operācijām nepieciešams**:
- Bech32 kodētas adreses (sākas ar "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- P2WPKH (Pay-to-Witness-Public-Key-Hash) formāts
- 20 baitu atslēgas jaucējvērtība

**NAV atbalstīts**:
- P2PKH (mantots, sākas ar "b" mainnet tīklā)
- P2SH (ietīts SegWit, sākas ar "d" mainnet tīklā)
- P2TR (Taproot, sākas ar "pocx1p")

**Pamatojums**: PoCX bloku parakstiem nepieciešams specifisks liecības v0 formāts pierādījuma validācijai.

### Adrešu nolaižamā saraksta filtrēšana

**Plotfaila adreses ComboBox**:
- Automātiski aizpildīts ar maka saņemšanas adresēm
- Filtrē ārā ne-P2WPKH adreses
- Parāda formātu: "Label (address)" (iezīme un adrese), ja iezīmēta, citādi tikai adrese
- Pirmais elements: "-- Enter custom address --" manuālai ievadei

**Manuāla ievade**:
- Validē formātu, kad ievadīts
- Jābūt derīgam bech32 P2WPKH
- Poga atspējota, ja nederīgs formāts

### Validācijas kļūdu ziņojumi

**Dialoga kļūdas**:
- "Plot address must be segwit v0 (bech32)"
- Nederīga kalšanas adrese bez paziņojuma atspējo pogu Send
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Error: Please enter the wallet passphrase with walletpassphrase first." (no RPC)

---

## Kalnrūpniecības integrācija

### Iestatīšanas prasības

**Mezgla konfigurācija**:
```bash
# bitcoin.conf
server=1
```

**Maka prasības**:
- P2WPKH adreses plotfailu īpašumtiesībām
- Privātās atslēgas kalnrūpniecībai (vai kalšanas adrese, ja izmanto piešķīrumus)
- Apstiprināti UTXO darījumu izveidei

**Ārējie rīki**:
- `pocx_plotter`: Ģenerēt plotfailus
- `pocx_miner`: Skenēt plotfailus un iesniegt nonces

### Darbplūsma

#### Solo kalnrūpniecība

1. **Ģenerēt plotfailus**:
   ```bash
   pocx_plotter --account <plot_address_hash160> --seed <32_bytes> --nonces <count>
   ```

2. **Palaist mezglu** ar iespējotu RPC:
   ```bash
   bitcoin-qt -server
   ```

3. **Konfigurēt kalnraci**:
   - Norādīt uz mezgla RPC galapunktu
   - Norādīt plotfailu direktorijas
   - Konfigurēt konta ID (no plotfaila adreses)

4. **Sākt kalnrūpniecību**:
   ```bash
   pocx_miner --rpc-url http://localhost:8332 --plots /path/to/plots
   ```

5. **Uzraudzīt**:
   - Kalnracis izsauc `get_mining_info` katru bloku
   - Skenē plotfailus labākajam termiņam
   - Izsauc `submit_nonce`, kad atrasts risinājums
   - Mezgls automātiski validē un kaļ bloku

#### Pūla kalnrūpniecība

1. **Ģenerēt plotfailus** (tāpat kā solo kalnrūpniecībā)

2. **Izveidot kalšanas piešķīrumu**:
   - Atvērt kalšanas piešķīrumu dialogu
   - Izvēlēties plotfaila adresi
   - Ievadīt pūla kalšanas adresi
   - Noklikšķināt "Send Assignment"
   - Gaidīt aktivizācijas aizkavi (30 bloki mainnet/testnet)

3. **Konfigurēt kalnraci**:
   - Norādīt uz **pūla** galapunktu (ne lokālo mezglu)
   - Pūls apstrādā `submit_nonce` uz ķēdi

4. **Pūla darbība**:
   - Pūla maciņam ir kalšanas adreses privātās atslēgas
   - Pūls validē kalnraču iesniegumus
   - Pūls izsauc `submit_nonce` uz blokķēdi
   - Pūls izplata atlīdzības saskaņā ar pūla politiku

### Coinbase atlīdzības

**Bez piešķīruma**:
- Coinbase maksā tieši plotfaila īpašnieka adresei
- Pārbaudiet atlikumu plotfaila adresē

**Ar piešķīrumu**:
- Coinbase maksā kalšanas adresei
- Pūls saņem atlīdzības
- Kalnracis saņem daļu no pūla

**Atlīdzību grafiks**:
- Sākotnēji: 10 BTCX uz bloku
- Dalīšana: Ik 1050000 blokus (~4 gadi)
- Grafiks: 10 → 5 → 2.5 → 1.25 → ...

---

## Problēmu novēršana

### Biežākās problēmas

#### "Cannot create transactions with watch-only wallet"

**Cēlonis**: Maciņā adrese importēta bez privātās atslēgas
**Risinājums**:
- Importēt privāto atslēgu ar `importdescriptors` RPC (piem., `wpkh(<WIF>)` deskriptoru)
- Vai izmantot citu plotfaila adresi, kas pieder maciņam

#### "Cannot create assignment: plot is in ... state"

**Cēlonis**: Plotfails nav UNASSIGNED vai REVOKED stāvoklī
**Risinājums**:
1. Atsaukt esošo piešķīrumu
2. Gaidīt atsaukšanas aizkavi (720 bloki mainnet/testnet, 8 bloki regtest)
3. Izveidot jaunu piešķīrumu

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

**Cēlonis**: Adrese nav P2WPKH bech32
**Risinājums**:
- Izmantot adreses, kas sākas ar "pocx1q" (mainnet) vai "tpocx1q" (testnet)
- Ģenerēt jaunu adresi, ja nepieciešams: `getnewaddress "" "bech32"`

#### "min relay fee not met"

**Cēlonis**: Tīkla mempool pārslogots vai maksa pārāk zema retranslācijai
**Risinājums**:
- Palielināt maksas likmes parametru
- Gaidīt mempool attīrīšanos

#### "ASSIGNING - Assignment pending activation"

**Cēlonis**: Aktivizācijas aizkave vēl nav pagājusi
**Risinājums**:
- Pārbaudīt statusu: atlikušie bloki līdz aktivizācijai
- Gaidīt aizkaves perioda pabeigšanos

#### "No coins available at the plot address"

**Cēlonis**: Plotfaila adresei nav apstiprinātu UTXO
**Risinājums**:
1. Nosūtīt līdzekļus uz plotfaila adresi
2. Gaidīt 1 apstiprinājumu
3. Mēģināt piešķīruma izveidi vēlreiz

### Atkļūdošanas soļi

1. **Pārbaudīt maka statusu**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Verificēt adreses īpašumtiesības**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Pārbaudīt: "ismine": true, "solvable": true
   ```

3. **Pārbaudīt piešķīruma statusu**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Apskatīt nesenos darījumus**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Pārbaudīt mezgla sinhronizāciju**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verificēt: blocks == headers (pilnībā sinhronizēts)
   ```

---

## Drošības labākā prakse

### Plotfaila adreses drošība

**Atslēgu pārvaldība**:
- Glabājiet plotfaila adreses privātās atslēgas droši
- Piešķīruma darījumi pierāda īpašumtiesības caur parakstu
- Tikai plotfaila īpašnieks var izveidot/atsaukt piešķīrumus

**Dublējums**:
- Regulāri dublējiet maciņu (`backupwallet`)
- Glabājiet wallet.dat drošā vietā

### Kalšanas adreses deleģēšana

**Drošības modelis**:
- Kalšanas adrese saņem bloku atlīdzības
- Kalšanas adrese var parakstīt blokus (kalnrūpniecība)
- Kalšanas adrese **nevar** modificēt vai atsaukt piešķīrumu
- Plotfaila īpašnieks saglabā pilnu kontroli

**Lietošanas gadījumi**:
- **Karstā maka deleģēšana**: Plotfaila atslēga aukstajā glabātuvē, kalšanas atslēga karstajā maciņā kalnrūpniecībai
- **Pūla kalnrūpniecība**: Deleģēt pūlam, saglabāt plotfaila īpašumtiesības
- **Dalīta infrastruktūra**: Vairāki kalnrači, viena kalšanas adrese

### Tīkla laika sinhronizācija

**Svarīgums**:
- PoCX konsensam nepieciešams precīzs laiks
- Pulksteņa nobīde >10s aktivizē brīdinājumu
- Pulksteņa nobīde >15s novērš kalnrūpniecību

**Risinājums**:
- Turiet sistēmas pulksteni sinhronizētu ar NTP
- Uzraugiet: `bitcoin-cli getnetworkinfo` laika nobīdes brīdinājumiem
- Izmantojiet uzticamus NTP serverus

### Piešķīrumu aizkaves

**Aktivizācijas aizkave** (30 bloki mainnet/testnet):
- Novērš ātru pārpiešķiršanu ķēdes dakšu laikā
- Ļauj tīklam sasniegt konsensus
- Nevar apiet

**Atsaukšanas aizkave** (720 bloki mainnet/testnet):
- Nodrošina stabilitāti kalnrūpniecības pūliem
- Novērš piešķīrumu "griefing" uzbrukumus
- Kalšanas adrese paliek aktīva aizkaves laikā

### Maka šifrēšana

**Iespējot šifrēšanu**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Atbloķēt darījumiem**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Labākā prakse**:
- Izmantojiet spēcīgu paroli (20+ simboli)
- Neglabājiet paroli vienkāršā tekstā
- Bloķējiet maciņu pēc piešķīrumu izveides

---

## Koda atsauces

**Kalšanas piešķīrumu dialogs**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
**Darījumu attēlošana**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
**Darījumu parsēšana**: `src/qt/transactionrecord.cpp`
**Maka integrācija**: `src/pocx/assignments/transactions.cpp`
**Piešķīrumu RPC**: `src/pocx/rpc/assignments_wallet.cpp`
**GUI galvenais**: `src/qt/bitcoingui.cpp`

---

## Savstarpējās atsauces

Saistītās nodaļas:
- [3. nodaļa: Konsensa un kalnrūpniecības process](3-consensus-and-mining.md) - Kalnrūpniecības process
- [4. nodaļa: Kalšanas piešķīrumi](4-forging-assignments.md) - Piešķīrumu arhitektūra
- [6. nodaļa: Tīkla parametri](6-network-parameters.md) - Piešķīrumu aizkaves vērtības
- [7. nodaļa: RPC atsauce](7-rpc-reference.md) - RPC komandu detaļas

---

[← Iepriekšējā: RPC atsauce](7-rpc-reference.md) | [📘 Satura rādītājs](index.md)
