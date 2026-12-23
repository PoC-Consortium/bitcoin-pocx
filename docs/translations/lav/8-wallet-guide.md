[← Iepriekšējā: RPC atsauce](7-rpc-reference.md) | [📘 Satura rādītājs](index.md)

---

# 8. nodaļa: Maciņa un GUI lietotāja ceļvedis

Pilnīgs Bitcoin-PoCX Qt maciņa un kalšanas piešķīrumu pārvaldības ceļvedis.

---

## Satura rādītājs

1. [Pārskats](#pārskats)
2. [Valūtas vienības](#valūtas-vienības)
3. [Kalšanas piešķīrumu dialogs](#kalšanas-piešķīrumu-dialogs)
4. [Darījumu vēsture](#darījumu-vēsture)
5. [Adrešu prasības](#adrešu-prasības)
6. [Rakšanas integrācija](#rakšanas-integrācija)
7. [Problēmu novēršana](#problēmu-novēršana)
8. [Drošības labākā prakse](#drošības-labākā-prakse)

---

## Pārskats

### Bitcoin-PoCX maciņa funkcijas

Bitcoin-PoCX Qt maciņš (`bitcoin-qt`) nodrošina:
- Standarta Bitcoin Core maciņa funkcionalitāti (sūtīt, saņemt, darījumu pārvaldība)
- **Kalšanas piešķīrumu pārvaldnieks**: GUI piešķīrumu izveidei/atsaukšanai
- **Rakšanas funkcijas**: Rakšanas RPC un kalšanas piešķīrumi vienmēr ir pieejami, ja kompilēts ar `ENABLE_POCX=ON`
- **Darījumu vēsture**: Piešķīrumu un atsaukšanas darījumu attēlošana

### Maciņa palaišana

**Tikai mezgls** (bez rakšanas):
```bash
./build/bin/bitcoin-qt
```

**Ar RPC** (ārējiem racējiem):
```bash
./build/bin/bitcoin-qt -server
```

**Komandrindas alternatīva**:
```bash
./build/bin/bitcoind
```

### Rakšanas prasības

**Rakšanas operācijām**:
- Maciņš ar P2WPKH adresēm un privātajām atslēgām
- Ārējs ploteris (`pocx_plotter`) plotu ģenerēšanai
- Ārējs racējs (`pocx_miner`) rakšanai

**Pūla rakšanai**:
- Izveidot kalšanas piešķīrumu pūla adresei
- Uz rakšanas mašīnas maciņš nav nepieciešams; kalšanas atslēgu savā maciņā glabā pūla mezgls

---

## Valūtas vienības

### Vienību attēlošana

Bitcoin-PoCX izmanto valūtas vienību **BTCX** (nevis BTC):

| Vienība | Satoši | 1 BTCX attēlojums |
|------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**GUI iestatījumi**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Kalšanas piešķīrumu dialogs

### Piekļuve dialogam

- **Rīkjoslas cilne**: "Forging Assignment" galvenajā rīkjoslā (redzama, ja kompilēts ar `ENABLE_POCX=ON`). Vispirms jābūt ielādētam maciņam: pirmajā palaišanas reizē noklikšķiniet "Create a new wallet", pēc tam sadaļā Receive izveidojiet plota adresi ar adreses tipu "Bech32 (SegWit)".
- **Loga izmērs**: 600×450 pikseļi

### Dialoga režīmi

#### 1. režīms: Izveidot piešķīrumu

**Mērķis**: Deleģēt kalšanas tiesības pūlam vai citai adresei, saglabājot plota īpašumtiesības.

**Lietošanas gadījumi**:
- Pūla rakšana (piešķirt pūla adresei)
- Aukstā glabāšana (rakšanas atslēga atdalīta no plota īpašumtiesībām)
- Dalīta infrastruktūra (deleģēt karstajam maciņam)

**Prasības**:
- Plota adrese (P2WPKH bech32, jāpieder privātā atslēga)
- Kalšanas adrese (P2WPKH bech32, atšķirīga no plota adreses)
- Maciņš atbloķēts (ja šifrēts). Dialogs paroli neprasa: vispirms atbloķējiet maciņu logā Window → Console ar `walletpassphrase "your_passphrase" 300`
- Plota adresei ir apstiprināti UTXO

**Soļi**:
1. Izvēlieties "Create Assignment" režīmu
2. Izvēlieties plota adresi no nolaižamās izvēlnes vai ievadiet manuāli
3. Ievadiet kalšanas adresi (pūla vai pilnvarnieka)
4. Noklikšķiniet "Send Assignment" (līdz režīma izvēlei pogas uzraksts ir "Send Transaction"; poga iespējota, kad ievades ir derīgas)
5. Darījums tiek pārraidīts nekavējoties
6. Piešķīrums aktīvs pēc `nForgingAssignmentDelay` blokiem:
   - Mainnet/Testnet: 30 bloki (~1 stunda)
   - Regtest: 4 bloki (~8 minūtes pie 120s intervāla)

**Darījuma maksa**: GUI fiksēta 10× `minRelayFee`; `create_assignment` / `revoke_assignment` RPC pieņem neobligātu `fee_rate`

**Darījuma struktūra**:
- Ievade: UTXO no plota adreses (pierāda īpašumtiesības)
- OP_RETURN izvade (46 baitu skripts, 44 baitu datu lietderīgā krava): `POCX` marķieris + plot_address + forging_address
- Atlikuma izvade: Atgriezts maciņā

#### 2. režīms: Atsaukt piešķīrumu

**Mērķis**: Atsaukt kalšanas piešķīrumu un atgriezt tiesības plota īpašniekam.

**Prasības**:
- Plota adrese (jāpieder privātā atslēga)
- Plots ir ASSIGNED stāvoklī (ASSIGNING plotu nevar atsaukt, kamēr tas nav aktivizēts; citādi: "Cannot revoke assignment: plot is in ... state")
- Maciņš atbloķēts (ja šifrēts); atbloķējiet, kā aprakstīts 1. režīmā
- Plota adresei ir apstiprināti UTXO

**Soļi**:
1. Izvēlieties "Revoke Assignment" režīmu
2. Izvēlieties plota adresi
3. Noklikšķiniet "Send Revocation"
4. Darījums tiek pārraidīts nekavējoties
5. Atsaukšana stājas spēkā pēc `nForgingRevocationDelay` blokiem:
   - Mainnet/Testnet: 720 bloki (~24 stundas)
   - Regtest: 8 bloki (~16 minūtes pie 120s intervāla)

**Efekts**:
- Kalšanas adrese joprojām var kalt aizkaves periodā
- Plota īpašnieks atgūst tiesības pēc atsaukšanas pabeigšanas
- Var izveidot jaunu piešķīrumu pēc tam

**Darījuma struktūra**:
- Ievade: UTXO no plota adreses (pierāda īpašumtiesības)
- OP_RETURN izvade (26 baitu skripts, 24 baitu datu lietderīgā krava): `XCOP` marķieris + plot_address
- Atlikuma izvade: Atgriezts maciņā

#### 3. režīms: Pārbaudīt piešķīruma statusu

**Mērķis**: Vaicāt pašreizējo piešķīruma stāvokli jebkurai plota adresei.

**Prasības**: Ielādēts maciņš (tikai lasīšana, nav nepieciešamas privātās atslēgas vai atbloķēšana). Bez maciņa izmantojiet `bitcoin-cli get_assignment`.

**Soļi**:
1. Izvēlieties "Check Assignment Status" režīmu
2. Ievadiet plota adresi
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

- **Tips**: "Assignment"
- **Ikona**: Rakšanas ikona (tāda pati kā izraktajiem blokiem)
- **Adreses kolonna**: Plota adrese (adrese, kuras kalšanas tiesības tiek piešķirtas)
- **Summas kolonna**: Darījuma maksa (negatīva, izejošs darījums)
- **Statusa kolonna**: Apstiprinājumu skaits (0-6+)

**Detaļas** (uzklikšķinot):
- Darījuma ID
- Piešķīruma plota adrese
- Piešķīruma kalšanas adrese (parsēta no OP_RETURN)
- Piešķīruma aktivizācijas augstums ("Pending confirmation" līdz apstiprināšanai)
- Darījuma maksa
- Laika zīmogs

### Atsaukšanas darījuma attēlošana

- **Tips**: "Revocation"
- **Ikona**: Rakšanas ikona
- **Adreses kolonna**: Plota adrese
- **Summas kolonna**: Darījuma maksa (negatīva)
- **Statusa kolonna**: Apstiprinājumu skaits

**Detaļas** (uzklikšķinot):
- Darījuma ID
- Atsaukšanas plota adrese
- Atsaukšanas spēkā stāšanās augstums
- Darījuma maksa
- Laika zīmogs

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

**Plota adreses ComboBox**:
- Automātiski aizpildīts ar maciņa saņemšanas adresēm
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
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (maciņš ir bloķēts; RPC tā vietā ziņo "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Rakšanas integrācija

### Iestatīšanas prasības

**Mezgla konfigurācija**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Maciņa prasības**:
- P2WPKH adreses plotu īpašumtiesībām
- Plota adreses privātā atslēga (vai kalšanas adreses privātā atslēga, kamēr ir aktīvs piešķīrums)
- Apstiprināti UTXO darījumu izveidei

**Ārējie rīki**:
- `pocx_plotter`: Ģenerēt plotfailus
- `pocx_miner`: Skenēt plotus un iesniegt nonces

### Darbplūsma

#### Solo rakšana

1. **Ģenerēt plotfailus**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warps = 1 GiB. Neobligātais `-x <scaling_level>` iestata plota mērogošanas līmeni (noklusējums: 1).

2. **Palaist mezglu** ar iespējotu RPC:
   ```bash
   bitcoin-qt -server
   ```

3. **Konfigurēt racēju** failā `miner_config.yaml`:
   - Zem `chains:` iestatīt mezgla RPC galapunktu (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), cookie autentifikāciju (`rpc_auth` ar `type: cookie` un `cookie_path`, kas norāda uz `.cookie` failu mezgla datu direktorijā) un `submission_mode: wallet`
   - Zem `plot_dirs:` uzskaitīt plotfailu direktorijas

4. **Sākt rakšanu**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Uzraudzīt**:
   - Racējs izsauc `get_mining_info` katru bloku
   - Skenē plotus labākajam termiņam
   - Izsauc `submit_nonce`, kad atrasts risinājums
   - Mezgls automātiski validē un kaļ bloku

#### Pūla rakšana

1. **Ģenerēt plotfailus** (tāpat kā solo rakšanā)

2. **Izveidot kalšanas piešķīrumu**:
   - Atvērt kalšanas piešķīrumu dialogu
   - Izvēlēties plota adresi
   - Ievadīt pūla kalšanas adresi
   - Noklikšķināt "Send Assignment"
   - Gaidīt aktivizācijas aizkavi (30 bloki mainnet/testnet)

3. **Konfigurēt racēju**:
   - Norādīt uz **pūla** galapunktu (ne lokālo mezglu)
   - Pūls apstrādā `submit_nonce` uz ķēdi

4. **Pūla darbība**:
   - Pūla maciņam ir kalšanas adreses privātās atslēgas
   - Pūls validē racēju iesniegumus
   - Pūls izsauc `submit_nonce` uz blokķēdi
   - Pūls izplata atlīdzības saskaņā ar pūla politiku

### Coinbase atlīdzības

**Bez piešķīruma**:
- Coinbase maksā tieši plota īpašnieka adresei
- Pārbaudiet atlikumu plota adresē

**Ar piešķīrumu**:
- Coinbase maksā kalšanas adresei
- Pūls saņem atlīdzības
- Racējs saņem daļu no pūla

Šāda ir mezgla noklusējuma uzvedība. Pūls var izmaksāt dalībniekiem tieši, izmantojot `submit_nonce` parametru `coinbase_outputs`, un coinbase saņēmējs konsensa līmenī netiek pārbaudīts.

**Atlīdzību grafiks**:
- Sākotnēji: 10 BTCX uz bloku
- Halvings: Ik 1050000 blokus (~4 gadi)
- Grafiks: 10 → 5 → 2.5 → 1.25 → ...

---

## Problēmu novēršana

### Biežākās problēmas

#### "Cannot create transactions with watch-only wallet"

- **Cēlonis**: Ielādētais maciņš ir izveidots ar atspējotām privātajām atslēgām
- **Risinājums**: Atveriet vai izveidojiet maciņu ar iespējotām privātajām atslēgām (File → Create Wallet…, atstājiet "Disable Private Keys" neatzīmētu), importējiet tajā plota atslēgu ar `importdescriptors` RPC (piem., `wpkh(<WIF>)` deskriptoru) un izvēlieties šo maciņu

#### "Cannot create assignment: plot is in ... state"

- **Cēlonis**: Plots nav UNASSIGNED vai REVOKED stāvoklī
- **Risinājums**:

1. Atsaukt esošo piešķīrumu
2. Gaidīt atsaukšanas aizkavi (720 bloki mainnet/testnet, 8 bloki regtest)
3. Izveidot jaunu piešķīrumu

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Cēlonis**: Adrese nav P2WPKH bech32
- **Risinājums**:
  - Izmantot adreses, kas sākas ar "pocx1q" (mainnet) vai "tpocx1q" (testnet)
  - Ģenerēt jaunu adresi, ja nepieciešams: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Cēlonis**: Tīkla mempool pārslogots vai maksa pārāk zema retranslācijai
- **Risinājums**:
  - Izmantot `create_assignment` / `revoke_assignment` RPC ar augstāku `fee_rate` (dialoga maksa ir fiksēta)
  - Gaidīt mempool attīrīšanos

#### "ASSIGNING - Assignment pending activation"

- **Cēlonis**: Aktivizācijas aizkave vēl nav pagājusi
- **Risinājums**:
  - Pārbaudīt statusu: atlikušie bloki līdz aktivizācijai
  - Gaidīt aizkaves perioda pabeigšanos

#### "No coins available at the plot address"

- **Cēlonis**: Plota adresei nav apstiprinātu UTXO
- **Risinājums**:

1. Nosūtīt līdzekļus uz plota adresi
2. Gaidīt 1 apstiprinājumu
3. Mēģināt piešķīruma izveidi vēlreiz

### Atkļūdošanas soļi

1. **Pārbaudīt maciņa statusu**:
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

### Plota adreses drošība

**Atslēgu pārvaldība**:
- Glabājiet plota adreses privātās atslēgas droši
- Piešķīruma darījumi pierāda īpašumtiesības caur parakstu
- Tikai plota īpašnieks var izveidot/atsaukt piešķīrumus

**Dublējums**:
- Regulāri dublējiet maciņu (`backupwallet`)
- Glabājiet wallet.dat drošā vietā

### Kalšanas adreses deleģēšana

**Drošības modelis**:
- Kalšanas adrese saņem bloku atlīdzības
- Kalšanas adrese var parakstīt blokus (rakšana)
- Kalšanas adrese **nevar** modificēt vai atsaukt piešķīrumu
- Plota īpašnieks saglabā pilnu kontroli

**Lietošanas gadījumi**:
- **Karstā maciņa deleģēšana**: Plota atslēga aukstajā glabātuvē, kalšanas atslēga karstajā maciņā rakšanai
- **Pūla rakšana**: Deleģēt pūlam, saglabāt plota īpašumtiesības
- **Dalīta infrastruktūra**: Vairāki racēji, viena kalšanas adrese

### Tīkla laika sinhronizācija

**Svarīgums**:
- PoCX konsensam nepieciešams precīzs laiks
- Pulksteņa nobīde >10s aktivizē brīdinājumu
- Pulksteņa nobīde >15s neļauj rakt

**Risinājums**:
- Turiet sistēmas pulksteni sinhronizētu ar NTP
- Uzraugiet: `bitcoin-cli getnetworkinfo` laika nobīdes brīdinājumiem
- Izmantojiet uzticamus NTP serverus

### Piešķīrumu aizkaves

**Aktivizācijas aizkave** (30 bloki mainnet/testnet):
- Novērš ātru pārpiešķiršanu ķēdes sazarojumu laikā
- Ļauj tīklam sasniegt konsensu
- Nevar apiet

**Atsaukšanas aizkave** (720 bloki mainnet/testnet):
- Nodrošina stabilitāti rakšanas pūliem
- Novērš piešķīrumu "griefing" uzbrukumus
- Kalšanas adrese paliek aktīva aizkaves laikā

### Maciņa šifrēšana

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
- Pēc piešķīrumu izveides bloķējiet maciņu, ja vien šis mezgls neveic solo rakšanu: bloku parakstīšanai maciņam jābūt atbloķētam. Solo rakšanas mezglam jāpaliek atbloķētam (`walletpassphrase "your_passphrase" <seconds>` ar taimautu, kas aptver rakšanas sesiju); citādi `submit_nonce` beidzas ar kļūdu "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Koda atsauces

- **Kalšanas piešķīrumu dialogs**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Darījumu attēlošana**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Darījumu parsēšana**: `src/qt/transactionrecord.cpp`
- **Maciņa integrācija**: `src/pocx/assignments/transactions.cpp`
- **Piešķīrumu RPC**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI galvenais**: `src/qt/bitcoingui.cpp`

---

## Savstarpējās atsauces

Saistītās nodaļas:
- [3. nodaļa: Konsensa un rakšanas process](3-consensus-and-mining.md) - Rakšanas process
- [4. nodaļa: Kalšanas piešķīrumi](4-forging-assignments.md) - Piešķīrumu arhitektūra
- [6. nodaļa: Tīkla parametri](6-network-parameters.md) - Piešķīrumu aizkaves vērtības
- [7. nodaļa: RPC atsauce](7-rpc-reference.md) - RPC komandu detaļas

---

[← Iepriekšējā: RPC atsauce](7-rpc-reference.md) | [📘 Satura rādītājs](index.md)
