[← Ankstesnis: RPC informacija](7-rpc-reference.md) | [📘 Turinys](index.md)

---

# 8 skyrius: Piniginės ir GUI naudotojo vadovas

Išsamus Bitcoin-PoCX Qt piniginės ir kalimo priskyrimo valdymo vadovas.

---

## Turinys

1. [Apžvalga](#apžvalga)
2. [Valiutos vienetai](#valiutos-vienetai)
3. [Kalimo priskyrimo dialogas](#kalimo-priskyrimo-dialogas)
4. [Transakcijų istorija](#transakcijų-istorija)
5. [Adreso reikalavimai](#adreso-reikalavimai)
6. [Kasimo integracija](#kasimo-integracija)
7. [Trikčių šalinimas](#trikčių-šalinimas)
8. [Saugumo geriausia praktika](#saugumo-geriausia-praktika)

---

## Apžvalga

### Bitcoin-PoCX piniginės funkcijos

Bitcoin-PoCX Qt piniginė (`bitcoin-qt`) teikia:
- Standartines Bitcoin Core piniginės funkcijas (siųsti, gauti, transakcijų valdymas)
- **Kalimo priskyrimo valdytojas**: GUI priskyrimų kūrimui/atšaukimui
- **Kasimo funkcijos**: Kasimo RPC ir kalimo priskyrimai visada prieinami, kai kompiliuojama su `ENABLE_POCX=ON`
- **Transakcijų istorija**: Priskyrimo ir atšaukimo transakcijų rodymas

### Piniginės paleidimas

**Tik mazgas** (be kasimo):
```bash
./build/bin/bitcoin-qt
```

**Su RPC** (išoriniams kasėjams):
```bash
./build/bin/bitcoin-qt -server
```

**Komandų eilutės alternatyva**:
```bash
./build/bin/bitcoind
```

### Kasimo reikalavimai

**Kasimo operacijoms**:
- Piniginė su P2WPKH adresais ir privačiais raktais
- Išorinis ploteris (`pocx_plotter`) plotų generavimui
- Išorinis kasėjas (`pocx_miner`) kasimui

**Baseino kasimui**:
- Sukurti kalimo priskyrimą baseino adresui
- Kasimo kompiuteryje piniginės nereikia; kalimo raktą savo piniginėje laiko baseino mazgas

---

## Valiutos vienetai

### Vieneto rodymas

Bitcoin-PoCX naudoja valiutos vienetą **BTCX** (ne BTC):

| Vienetas | Satoshi | 1 BTCX rodomas kaip |
|----------|---------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**GUI nustatymai**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Kalimo priskyrimo dialogas

### Prieiga prie dialogo

- **Įrankių juostos skirtukas**: "Forging Assignment" (kalimo priskyrimas) pagrindinėje įrankių juostoje (matomas, kai kompiliuojama su `ENABLE_POCX=ON`). Pirmiausia turi būti įkelta piniginė: paleidę pirmą kartą spustelėkite "Create a new wallet" (sukurti naują piniginę), tada skiltyje Receive sukurkite ploto adresą, pasirinkę adreso tipą "Bech32 (SegWit)".
- **Lango dydis**: 600×450 pikselių

### Dialogo režimai

#### 1 režimas: Sukurti priskyrimą

**Paskirtis**: Deleguoti kalimo teises baseinui ar kitam adresui, išlaikant ploto nuosavybę.

**Naudojimo atvejai**:
- Baseino kasimas (priskirti baseino adresui)
- Šaltoji saugykla (kasimo raktas atskirtas nuo ploto nuosavybės)
- Bendra infrastruktūra (deleguoti karštai piniginei)

**Reikalavimai**:
- Ploto adresas (P2WPKH bech32, turi turėti privatų raktą)
- Kalimo adresas (P2WPKH bech32, skirtingas nuo ploto adreso)
- Piniginė atrakinta (jei užšifruota). Dialogas slaptafrazės neprašo: pirmiausia atrakinkite per Window → Console komanda `walletpassphrase "your_passphrase" 300`
- Ploto adresas turi patvirtintų UTXO

**Žingsniai**:
1. Pasirinkite režimą "Create Assignment" (sukurti priskyrimą)
2. Pasirinkite ploto adresą iš išskleidžiamojo sąrašo arba įveskite rankiniu būdu
3. Įveskite kalimo adresą (baseino arba įgaliotinio)
4. Spustelėkite "Send Assignment" (siųsti priskyrimą; kol režimas nepasirinktas, mygtukas vadinasi "Send Transaction"; jis įjungtas, kai įvestys galiojančios)
5. Transakcija transliuojama iš karto
6. Priskyrimas aktyvus po `nForgingAssignmentDelay` blokų:
   - Pagrindinis tinklas/Testinis tinklas: 30 blokų (~1 valanda)
   - Regtest: 4 blokai (~8 minučių esant 120s intervalui)

**Transakcijos mokestis**: GUI naudoja fiksuotą 10× `minRelayFee`; RPC `create_assignment` / `revoke_assignment` priima neprivalomą `fee_rate`

**Transakcijos struktūra**:
- Įvestis: UTXO iš ploto adreso (įrodo nuosavybę)
- OP_RETURN išvestis (46 baitų scenarijus, 44 baitų duomenų naudingoji apkrova): `POCX` žymeklis + plot_address + forging_address
- Grąžos išvestis: Grąžinama į piniginę

#### 2 režimas: Atšaukti priskyrimą

**Paskirtis**: Atšaukti kalimo priskyrimą ir grąžinti teises ploto savininkui.

**Reikalavimai**:
- Ploto adresas (turi turėti privatų raktą)
- Plotas yra ASSIGNED būsenos (ASSIGNING būsenos ploto priskyrimo negalima atšaukti, kol jis neaktyvuotas; kitu atveju: "Cannot revoke assignment: plot is in ... state")
- Piniginė atrakinta (jei užšifruota); atrakinkite, kaip aprašyta 1 režime
- Ploto adresas turi patvirtintų UTXO

**Žingsniai**:
1. Pasirinkite režimą "Revoke Assignment" (atšaukti priskyrimą)
2. Pasirinkite ploto adresą
3. Spustelėkite "Send Revocation" (siųsti atšaukimą)
4. Transakcija transliuojama iš karto
5. Atšaukimas įsigalioja po `nForgingRevocationDelay` blokų:
   - Pagrindinis tinklas/Testinis tinklas: 720 blokų (~24 valandos)
   - Regtest: 8 blokai (~16 minučių esant 120s intervalui)

**Poveikis**:
- Kalimo adresas vis dar gali kalti atidėjimo periodo metu
- Ploto savininkas atgauna teises po atšaukimo užbaigimo
- Gali sukurti naują priskyrimą vėliau

**Transakcijos struktūra**:
- Įvestis: UTXO iš ploto adreso (įrodo nuosavybę)
- OP_RETURN išvestis (26 baitų scenarijus, 24 baitų duomenų naudingoji apkrova): `XCOP` žymeklis + plot_address
- Grąžos išvestis: Grąžinama į piniginę

#### 3 režimas: Tikrinti priskyrimo būseną

**Paskirtis**: Užklausti dabartinę priskyrimo būseną bet kuriam ploto adresui.

**Reikalavimai**: Įkelta piniginė (tik skaitymas, privatūs raktai ar atrakinimas nereikalingi). Be piniginės naudokite `bitcoin-cli get_assignment`.

**Žingsniai**:
1. Pasirinkite režimą "Check Assignment Status" (tikrinti priskyrimo būseną)
2. Įveskite ploto adresą
3. Spustelėkite "Check Status" (tikrinti būseną)
4. Būsenos laukelis rodo dabartinę būseną su detalėmis

**Būsenos indikatoriai** (spalviniai):

**Pilka - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Oranžinė - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Žalia - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Raudona-oranžinė - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Raudona - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Transakcijų istorija

### Priskyrimo transakcijos rodymas

- **Tipas**: "Assignment" (priskyrimas)
- **Piktograma**: Kasimo piktograma (ta pati kaip iškastų blokų)
- **Adreso stulpelis**: Ploto adresas (adresas, kurio kalimo teisės priskiriamos)
- **Sumos stulpelis**: Transakcijos mokestis (neigiamas, išeinanti transakcija)
- **Būsenos stulpelis**: Patvirtinimų skaičius (0-6+)

**Detalės** (spustelėjus):
- Transakcijos ID
- Priskyrimo ploto adresas
- Priskyrimo kalimo adresas (išanalizuotas iš OP_RETURN)
- Priskyrimo aktyvacijos aukštis ("Pending confirmation", kol nepatvirtinta)
- Transakcijos mokestis
- Laiko žymė

### Atšaukimo transakcijos rodymas

- **Tipas**: "Revocation" (atšaukimas)
- **Piktograma**: Kasimo piktograma
- **Adreso stulpelis**: Ploto adresas
- **Sumos stulpelis**: Transakcijos mokestis (neigiamas)
- **Būsenos stulpelis**: Patvirtinimų skaičius

**Detalės** (spustelėjus):
- Transakcijos ID
- Atšaukimo ploto adresas
- Atšaukimo įsigaliojimo aukštis
- Transakcijos mokestis
- Laiko žymė

### Transakcijų filtravimas

**Prieinami filtrai**:
- "All" (visi; numatytasis, apima priskyrimus/atšaukimus)
- Datų intervalas
- Minimali suma
- Paieška pagal adresą
- Paieška pagal transakcijos ID
- Paieška pagal etiketę (jei adresas pažymėtas)

**Pastaba**: Priskyrimo/Atšaukimo transakcijos šiuo metu rodomos su filtru "All". Dedikuotas tipo filtras dar neįgyvendintas.

### Transakcijų rikiavimas

**Rikiavimo tvarka** (pagal UI rikiavimo raktą):
- Išsiųsta (SendToAddress, SendToOther)
- Gauta (RecvWithAddress, RecvFromOther)
- Priskyrimas (PoCXAssignment)
- Atšaukimas (PoCXRevocation)
- Kita / Sugeneruota

---

## Adreso reikalavimai

### Tik P2WPKH (SegWit v0)

**Kalimo operacijoms reikia**:
- Bech32 koduotų adresų (prasidedančių "pocx1q" pagrindiniame tinkle, "tpocx1q" testiniame tinkle, "rpocx1q" regtest)
- P2WPKH (Pay-to-Witness-Public-Key-Hash) formato
- 20 baitų rakto maišos

**NEPALAIKOMA**:
- P2PKH (senasis formatas, pagrindiniame tinkle prasidedantis "b")
- P2SH (supakuotas SegWit, pagrindiniame tinkle prasidedantis "d")
- P2TR (Taproot, prasidedantis "pocx1p")

**Pagrindimas**: PoCX bloko parašams reikalingas specifinis witness v0 formatas įrodymo validacijai.

### Adreso išskleidžiamojo sąrašo filtravimas

**Ploto adreso ComboBox**:
- Automatiškai užpildomas piniginės gavimo adresais
- Išfiltruoja ne-P2WPKH adresus
- Rodo formatą: "Label (address)" (etiketė ir adresas), jei adresas turi etiketę, kitaip tik adresą
- Pirmas elementas: "-- Enter custom address --" rankiniam įvedimui

**Rankinis įvedimas**:
- Validuoja formatą kai įvedama
- Turi būti galiojantis bech32 P2WPKH
- Mygtukas išjungtas jei neteisingas formatas

### Validacijos klaidų pranešimai

**Dialogo klaidos**:
- "Plot address must be segwit v0 (bech32)"
- Neteisingas kalimo adresas tyliai išjungia siuntimo mygtuką
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (piniginė užrakinta; RPC vietoj to praneša "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Kasimo integracija

### Nustatymo reikalavimai

**Mazgo konfigūracija**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Piniginės reikalavimai**:
- P2WPKH adresai ploto nuosavybei
- Ploto adreso privatus raktas (arba kalimo adreso, kol priskyrimas aktyvus)
- Patvirtinti UTXO transakcijų kūrimui

**Išoriniai įrankiai**:
- `pocx_plotter`: Generuoti ploto failus
- `pocx_miner`: Nuskaityti plotus ir pateikti nonce

### Darbo eiga

#### Solo kasimas

1. **Generuoti ploto failus**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. Neprivalomas `-x <scaling_level>` nustato ploto mastelio lygį (numatytasis: 1).

2. **Paleisti mazgą** su įjungtu RPC:
   ```bash
   bitcoin-qt -server
   ```

3. **Konfigūruoti kasėją** faile `miner_config.yaml`:
   - Skiltyje `chains:` nurodyti mazgo RPC galinį tašką (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), slapuko (cookie) autentifikaciją (`rpc_auth` su `type: cookie` ir `cookie_path`, rodančiu į `.cookie` failą mazgo duomenų kataloge) ir `submission_mode: wallet`
   - Ploto failų katalogus išvardyti skiltyje `plot_dirs:`

4. **Pradėti kasimą**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Stebėti**:
   - Kasėjas kviečia `get_mining_info` kiekviename bloke
   - Nuskaito plotus geriausiam terminui
   - Kviečia `submit_nonce` kai rastas sprendimas
   - Mazgas validuoja ir nukala bloką automatiškai

#### Baseino kasimas

1. **Generuoti ploto failus** (kaip solo kasime)

2. **Sukurti kalimo priskyrimą**:
   - Atidaryti kalimo priskyrimo dialogą
   - Pasirinkti ploto adresą
   - Įvesti baseino kalimo adresą
   - Spustelėti "Send Assignment"
   - Laukti aktyvacijos atidėjimo (30 blokų pagrindiniame/testiniame tinkle)

3. **Konfigūruoti kasėją**:
   - Nurodyti **baseino** galą (ne lokalaus mazgo)
   - Baseinas tvarko `submit_nonce` į grandinę

4. **Baseino veikimas**:
   - Baseino piniginė turi kalimo adreso privačius raktus
   - Baseinas validuoja pateikimus iš kasėjų
   - Baseinas kviečia `submit_nonce` į blockchain
   - Baseinas paskirsto atlygius pagal baseino politiką

### Coinbase atlygiai

**Be priskyrimo**:
- Coinbase moka tiesiai ploto savininko adresui
- Tikrinti balansą ploto adrese

**Su priskyrimu**:
- Coinbase moka kalimo adresui
- Baseinas gauna atlygius
- Kasėjas gauna dalį iš baseino

Tai numatytoji mazgo elgsena. Baseinas gali atsiskaityti su dalyviais tiesiogiai per `submit_nonce` parametrą `coinbase_outputs`, o coinbase gavėjo konsensusas netikrina.

**Atlygio grafikas**:
- Pradinis: 10 BTCX už bloką
- Pusėjimas: Kas 1050000 blokų (~4 metai)
- Grafikas: 10 → 5 → 2.5 → 1.25 → ...

---

## Trikčių šalinimas

### Dažnos problemos

#### "Cannot create transactions with watch-only wallet"

- **Priežastis**: Įkelta piniginė sukurta su išjungtais privačiais raktais
- **Sprendimas**: Atidaryti arba sukurti piniginę, kurioje privatūs raktai įjungti (File → Create Wallet…, "Disable Private Keys" palikti nepažymėtą), importuoti į ją ploto raktą per `importdescriptors` RPC (pvz., `wpkh(<WIF>)` deskriptorių) ir pasirinkti tą piniginę

#### "Cannot create assignment: plot is in ... state"

- **Priežastis**: Plotas nėra UNASSIGNED arba REVOKED būsenos
- **Sprendimas**:

1. Atšaukti esamą priskyrimą
2. Laukti atšaukimo atidėjimo (720 blokų pagrindiniame/testiniame tinkle, 8 blokai regtest)
3. Sukurti naują priskyrimą

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Priežastis**: Adresas ne P2WPKH bech32
- **Sprendimas**:
  - Naudoti adresus prasidedančius "pocx1q" (pagrindinis tinklas) arba "tpocx1q" (testinis tinklas)
  - Generuoti naują adresą jei reikia: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Priežastis**: Tinklo mempool perpildymas arba mokestis per mažas perdavimui
- **Sprendimas**:
  - Naudoti RPC `create_assignment` / `revoke_assignment` su didesniu `fee_rate` (dialogo mokestis fiksuotas)
  - Laukti mempool išsivalymo

#### "ASSIGNING - Assignment pending activation"

- **Priežastis**: Aktyvacijos atidėjimas dar nepraėjęs
- **Sprendimas**:
  - Tikrinti būseną: kiek blokų liko iki aktyvacijos
  - Laukti kol praeis atidėjimo periodas

#### "No coins available at the plot address"

- **Priežastis**: Ploto adresas neturi patvirtintų UTXO
- **Sprendimas**:

1. Siųsti lėšas į ploto adresą
2. Laukti 1 patvirtinimo
3. Bandyti priskyrimo kūrimą iš naujo

### Derinimo žingsniai

1. **Tikrinti piniginės būseną**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Patikrinti adreso nuosavybę**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Tikrinti: "ismine": true, "solvable": true
   ```

3. **Tikrinti priskyrimo būseną**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Peržiūrėti paskutines transakcijas**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Tikrinti mazgo sinchronizaciją**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Patikrinti: blocks == headers (pilnai sinchronizuotas)
   ```

---

## Saugumo geriausia praktika

### Ploto adreso saugumas

**Raktų valdymas**:
- Saugoti ploto adreso privačius raktus saugiai
- Priskyrimo transakcijos įrodo nuosavybę parašu
- Tik ploto savininkas gali kurti/atšaukti priskyrimus

**Atsarginė kopija**:
- Reguliariai kurti piniginės atsarginę kopiją (`backupwallet`)
- Saugoti wallet.dat saugioje vietoje

### Kalimo adreso delegavimas

**Saugumo modelis**:
- Kalimo adresas gauna bloko atlygius
- Kalimo adresas gali pasirašyti blokus (kasimas)
- Kalimo adresas **negali** modifikuoti ar atšaukti priskyrimo
- Ploto savininkas išlaiko pilną kontrolę

**Naudojimo atvejai**:
- **Karštos piniginės delegavimas**: Ploto raktas šaltoje saugykloje, kalimo raktas karštoje piniginėje kasimui
- **Baseino kasimas**: Deleguoti baseinui, išlaikyti ploto nuosavybę
- **Bendra infrastruktūra**: Keli kasėjai, vienas kalimo adresas

### Tinklo laiko sinchronizacija

**Svarba**:
- PoCX konsensusas reikalauja tikslaus laiko
- Laikrodžio nuokrypis >10s sukelia įspėjimą
- Laikrodžio nuokrypis >15s neleidžia kasti

**Sprendimas**:
- Laikyti sistemos laikrodį sinchronizuotą su NTP
- Stebėti: `bitcoin-cli getnetworkinfo` laiko poslinkio įspėjimams
- Naudoti patikimus NTP serverius

### Priskyrimo atidėjimai

**Aktyvacijos atidėjimas** (30 blokų pagrindiniame/testiniame tinkle):
- Apsaugo nuo greito perpriskyrimo grandinės šakų metu
- Leidžia tinklui pasiekti konsensusą
- Negalima apeiti

**Atšaukimo atidėjimas** (720 blokų pagrindiniame/testiniame tinkle):
- Teikia stabilumą kasimo baseinams
- Apsaugo nuo priskyrimo "grieferinimo" atakų
- Kalimo adresas lieka aktyvus atidėjimo metu

### Piniginės šifravimas

**Įjungti šifravimą**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Atrakinti transakcijoms**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Geriausia praktika**:
- Naudoti stiprią slaptafrazę (20+ simbolių)
- Nesaugoti slaptafrazės paprastu tekstu
- Užrakinti piniginę sukūrus priskyrimus, nebent šis mazgas kasa solo: blokų pasirašymui piniginė turi būti atrakinta. Solo kasantis mazgas turi likti atrakintas (`walletpassphrase "your_passphrase" <seconds>` su skirtuoju laiku, apimančiu visą kasimo sesiją); kitaip `submit_nonce` baigiasi klaida "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Kodo nuorodos

- **Kalimo priskyrimo dialogas**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Transakcijos rodymas**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Transakcijos analizė**: `src/qt/transactionrecord.cpp`
- **Piniginės integracija**: `src/pocx/assignments/transactions.cpp`
- **Priskyrimo RPC**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI pagrindinis**: `src/qt/bitcoingui.cpp`

---

## Kryžminės nuorodos

Susiję skyriai:
- [3 skyrius: Konsensusas ir kasimas](3-consensus-and-mining.md) - Kasimo procesas
- [4 skyrius: Kalimo priskyrimai](4-forging-assignments.md) - Priskyrimo architektūra
- [6 skyrius: Tinklo parametrai](6-network-parameters.md) - Priskyrimo atidėjimo reikšmės
- [7 skyrius: RPC informacija](7-rpc-reference.md) - RPC komandų detalės

---

[← Ankstesnis: RPC informacija](7-rpc-reference.md) | [📘 Turinys](index.md)
