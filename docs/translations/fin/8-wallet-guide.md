[← Edellinen: RPC-viite](7-rpc-reference.md) | [📘 Sisällysluettelo](index.md)

---

# Luku 8: Lompakko- ja käyttöliittymäopas

Täydellinen opas Bitcoin-PoCX Qt -lompakolle ja forging-delegointien hallinnalle.

---

## Sisällysluettelo

1. [Yleiskatsaus](#yleiskatsaus)
2. [Valuuttayksiköt](#valuuttayksiköt)
3. [Forging-delegointidialogi](#forging-delegointidialogi)
4. [Transaktiohistoria](#transaktiohistoria)
5. [Osoitevaatimukset](#osoitevaatimukset)
6. [Louhintaintegraatio](#louhintaintegraatio)
7. [Vianetsintä](#vianetsintä)
8. [Turvallisuuden parhaat käytännöt](#turvallisuuden-parhaat-käytännöt)

---

## Yleiskatsaus

### Bitcoin-PoCX-lompakon ominaisuudet

Bitcoin-PoCX Qt -lompakko (`bitcoin-qt`) tarjoaa:
- Vakio Bitcoin Core -lompakkotoiminnot (lähetä, vastaanota, transaktioiden hallinta)
- **Forging-delegointien hallinta**: Graafinen käyttöliittymä plottidelegointien luomiseen/peruuttamiseen
- **Louhintaominaisuudet**: Louhinnan RPC:t ja forging-delegoinnit ovat aina käytettävissä, kun ohjelma on käännetty asetuksella `ENABLE_POCX=ON`
- **Transaktiohistoria**: Delegointi- ja peruutustransaktioiden näyttö

### Lompakon käynnistäminen

**Vain solmu** (ei louhintaa):
```bash
./build/bin/bitcoin-qt
```

**RPC:n kanssa** (ulkoisia louhijoita varten):
```bash
./build/bin/bitcoin-qt -server
```

**Komentoriviltä vaihtoehtoisesti**:
```bash
./build/bin/bitcoind
```

### Louhintavaatimukset

**Louhintaoperaatioihin**:
- Lompakko P2WPKH-osoitteilla ja yksityisillä avaimilla
- Ulkoinen plotteri (`pocx_plotter`) plottien generointiin
- Ulkoinen louhija (`pocx_miner`) louhintaan

**Poolilouhintaan**:
- Luo forging-delegointi poolin osoitteelle
- Louhintakoneella ei tarvita lompakkoa; poolin solmu säilyttää forging-avaimen lompakossaan

---

## Valuuttayksiköt

### Yksikön näyttö

Bitcoin-PoCX käyttää valuuttayksikköä **BTCX** (ei BTC):

| Yksikkö | Satoshia | 1 BTCX näytetään muodossa |
|------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**GUI-asetukset**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Forging-delegointidialogi

### Dialogin avaaminen

- **Työkalupalkin välilehti**: "Forging Assignment" päätyökalupalkissa (näkyvissä, kun ohjelma on käännetty asetuksella `ENABLE_POCX=ON`). Lompakon on ensin oltava ladattuna: napsauta ensimmäisellä käynnistyskerralla "Create a new wallet" ja luo sitten plotin osoite Receive-välilehdellä osoitetyypillä "Bech32 (SegWit)".
- **Ikkunan koko**: 600×450 pikseliä

### Dialogin tilat

#### Tila 1: Luo delegointi

**Tarkoitus**: Delegoi forging-oikeudet poolille tai toiselle osoitteelle säilyttäen plotin omistajuuden.

**Käyttötapaukset**:
- Poolilouhinta (delegoi poolin osoitteelle)
- Kylmäsäilytys (louhinta-avain erillään plotin omistajuudesta)
- Jaettu infrastruktuuri (delegoi hot walletille)

**Vaatimukset**:
- Plotin osoite (P2WPKH bech32, on omistettava yksityinen avain)
- Forging-osoite (P2WPKH bech32, eri kuin plotin osoite)
- Lompakko avattu (jos salattu). Dialogi ei kysy salasanaa: avaa lompakko ensin kohdassa Window → Console komennolla `walletpassphrase "your_passphrase" 300`
- Plotin osoitteella on vahvistettuja UTXO:ita

**Vaiheet**:
1. Valitse tila "Create Assignment" (luo delegointi)
2. Valitse plotin osoite pudotusvalikosta tai syötä manuaalisesti
3. Syötä forging-osoite (pooli tai delegoitu)
4. Napsauta "Send Assignment" (painikkeessa lukee "Send Transaction", kunnes tila on valittu; painike on käytössä, kun syötteet ovat kelvollisia)
5. Transaktio lähetetään välittömästi
6. Delegointi on aktiivinen `nForgingAssignmentDelay` lohkon jälkeen:
   - Mainnet/Testnet: 30 lohkoa (~1 tunti)
   - Regtest: 4 lohkoa (~8 minuuttia 120s välillä)

**Transaktiomaksu**: Kiinteä 10× `minRelayFee` GUI:ssa; RPC:t `create_assignment` / `revoke_assignment` hyväksyvät valinnaisen `fee_rate`-parametrin

**Transaktiorakenne**:
- Syöte: UTXO plotin osoitteesta (todistaa omistajuuden)
- OP_RETURN-tuloste (46 tavun skripti, 44 tavun datakuorma): `POCX`-merkki + plot_address + forging_address
- Vaihtorahatuloste: Palautetaan lompakkoon

#### Tila 2: Peruuta delegointi

**Tarkoitus**: Peruuta forging-delegointi ja palauta oikeudet plotin omistajalle.

**Vaatimukset**:
- Plotin osoite (on omistettava yksityinen avain)
- Plotti on ASSIGNED-tilassa (ASSIGNING-tilassa olevan plotin delegointia ei voi peruuttaa ennen kuin se aktivoituu; muuten: "Cannot revoke assignment: plot is in ... state")
- Lompakko avattu (jos salattu); avaa se kuten tilan 1 kohdalla on kuvattu
- Plotin osoitteella on vahvistettuja UTXO:ita

**Vaiheet**:
1. Valitse tila "Revoke Assignment" (peruuta delegointi)
2. Valitse plotin osoite
3. Napsauta "Send Revocation"
4. Transaktio lähetetään välittömästi
5. Peruutus tulee voimaan `nForgingRevocationDelay` lohkon jälkeen:
   - Mainnet/Testnet: 720 lohkoa (~24 tuntia)
   - Regtest: 8 lohkoa (~16 minuuttia 120s välillä)

**Vaikutus**:
- Forging-osoite voi yhä forgata viivejakson ajan
- Plotin omistaja saa oikeudet takaisin peruutuksen valmistuttua
- Voi luoda uuden delegoinnin sen jälkeen

**Transaktiorakenne**:
- Syöte: UTXO plotin osoitteesta (todistaa omistajuuden)
- OP_RETURN-tuloste (26 tavun skripti, 24 tavun datakuorma): `XCOP`-merkki + plot_address
- Vaihtorahatuloste: Palautetaan lompakkoon

#### Tila 3: Tarkista delegoinnin tila

**Tarkoitus**: Kysele nykyinen delegointitila mille tahansa plotin osoitteelle.

**Vaatimukset**: Ladattu lompakko (vain luku, ei vaadi yksityisiä avaimia eikä lukituksen avaamista). Ilman lompakkoa käytä komentoa `bitcoin-cli get_assignment`.

**Vaiheet**:
1. Valitse tila "Check Assignment Status" (tarkista delegoinnin tila)
2. Syötä plotin osoite
3. Napsauta "Check Status"
4. Tilaruutu näyttää nykyisen tilan yksityiskohtineen

**Tilaindikaattorit** (värikoodattu):

**Harmaa - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Oranssi - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Vihreä - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Punaoranssi - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Punainen - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Transaktiohistoria

### Delegointitransaktion näyttö

- **Tyyppi**: "Assignment"
- **Kuvake**: Louhintakuvake (sama kuin louhitut lohkot)
- **Osoitesarake**: Plotin osoite (osoite jonka forging-oikeudet delegoidaan)
- **Määräsarake**: Transaktiomaksu (negatiivinen, lähtevä transaktio)
- **Tilasarake**: Vahvistusten määrä (0-6+)

**Yksityiskohdat** (klikatessa):
- Transaktiotunniste
- Delegoinnin plotin osoite
- Delegoinnin forging-osoite (jäsennetty OP_RETURNista)
- Delegoinnin aktivoitumiskorkeus ("Pending confirmation" vahvistukseen asti)
- Transaktiomaksu
- Aikaleima

### Peruutustransaktion näyttö

- **Tyyppi**: "Revocation"
- **Kuvake**: Louhintakuvake
- **Osoitesarake**: Plotin osoite
- **Määräsarake**: Transaktiomaksu (negatiivinen)
- **Tilasarake**: Vahvistusten määrä

**Yksityiskohdat** (klikatessa):
- Transaktiotunniste
- Peruutuksen plotin osoite
- Peruutuksen voimaantulokorkeus
- Transaktiomaksu
- Aikaleima

### Transaktioiden suodatus

**Saatavilla olevat suodattimet**:
- "All" (oletus, sisältää delegoinnit/peruutukset)
- Päivämääräalue
- Vähimmäismäärä
- Haku osoitteella
- Haku transaktiotunnisteella
- Haku tunnisteella (jos osoite merkitty)

**Huomautus**: Delegointi/peruutus-transaktiot näkyvät tällä hetkellä "All"-suodattimen alla. Erillistä tyyppisuodatinta ei ole vielä toteutettu.

### Transaktioiden lajittelu

**Lajittelujärjestys** (käyttöliittymän lajitteluavaimen mukaan):
- Lähetetty (SendToAddress, SendToOther)
- Vastaanotettu (RecvWithAddress, RecvFromOther)
- Delegointi (PoCXAssignment)
- Peruutus (PoCXRevocation)
- Muu / generoitu

---

## Osoitevaatimukset

### Vain P2WPKH (SegWit v0)

**Forging-operaatiot vaativat**:
- Bech32-koodatut osoitteet (alkavat "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- P2WPKH (Pay-to-Witness-Public-Key-Hash) -muoto
- 20-tavuinen avaintiiviste

**EI tuettu**:
- P2PKH (vanha, alkaa "b" mainnetissä)
- P2SH (kääritty SegWit, alkaa "d" mainnetissä)
- P2TR (Taproot, alkaa "pocx1p")

**Perustelu**: PoCX-lohkoallekirjoitukset vaativat tietyn witness v0 -muodon todisteen validointia varten.

### Osoitepudotusvalikon suodatus

**Plotin osoite-pudotusvalikko**:
- Täytetään automaattisesti lompakon vastaanotto-osoitteilla
- Suodattaa pois ei-P2WPKH-osoitteet
- Näyttää muodon: "Label (address)" jos osoitteella on tunniste, muuten vain osoite
- Ensimmäinen kohde: "-- Enter custom address --" manuaalista syöttöä varten

**Manuaalinen syöttö**:
- Validoi muodon syötettäessä
- On oltava kelvollinen bech32 P2WPKH
- Painike poistetaan käytöstä jos muoto kelvoton

### Validointivirheilmoitukset

**Dialogin virheet**:
- "Plot address must be segwit v0 (bech32)"
- Kelvoton forging-osoite poistaa Send-painikkeen käytöstä ilman ilmoitusta
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (lompakko on lukittu; RPC:t ilmoittavat sen sijaan "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Louhintaintegraatio

### Asetusten vaatimukset

**Solmun konfiguraatio**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Lompakkovaatimukset**:
- P2WPKH-osoitteet plotin omistajuudelle
- Plotin osoitteen yksityinen avain (tai forging-osoitteen, kun delegointi on aktiivinen)
- Vahvistetut UTXO:t transaktioiden luontiin

**Ulkoiset työkalut**:
- `pocx_plotter`: Generoi plottitiedostot
- `pocx_miner`: Skannaa plotit ja lähetä noncet

### Työnkulku

#### Yksinlouhinta

1. **Generoi plottitiedostot**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. Valinnainen `-x <scaling_level>` asettaa plotin skaalaustason (oletus: 1).

2. **Käynnistä solmu** RPC käytössä:
   ```bash
   bitcoin-qt -server
   ```

3. **Konfiguroi louhija** tiedostossa `miner_config.yaml`:
   - Aseta kohdassa `chains:` solmun RPC-päätepiste (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), cookie-autentikointi (`rpc_auth`, jossa `type: cookie` ja `cookie_path` osoittaa solmun datahakemiston `.cookie`-tiedostoon) sekä `submission_mode: wallet`
   - Luettele plottitiedostojen hakemistot kohdassa `plot_dirs:`

4. **Aloita louhinta**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Seuraa**:
   - Louhija kutsuu `get_mining_info` joka lohkossa
   - Skannaa plotit parasta deadlinea varten
   - Kutsuu `submit_nonce` kun ratkaisu löytyy
   - Solmu validoi ja forgaa lohkon automaattisesti

#### Poolilouhinta

1. **Generoi plottitiedostot** (sama kuin yksinlouhinta)

2. **Luo forging-delegointi**:
   - Avaa forging-delegointidialogi
   - Valitse plotin osoite
   - Syötä poolin forging-osoite
   - Napsauta "Send Assignment"
   - Odota aktivointiviivettä (30 lohkoa mainnet/testnet)

3. **Konfiguroi louhija**:
   - Osoita **poolin** päätepisteeseen (ei paikalliseen solmuun)
   - Pooli käsittelee `submit_nonce`-kutsun ketjuun

4. **Poolin toiminta**:
   - Poolin lompakolla on forging-osoitteen yksityiset avaimet
   - Pooli validoi lähetykset louhijoilta
   - Pooli kutsuu `submit_nonce` lohkoketjuun
   - Pooli jakaa palkkiot poolin käytännön mukaan

### Coinbase-palkkiot

**Ei delegointia**:
- Coinbase maksaa suoraan plotin omistajan osoitteelle
- Tarkista saldo plotin osoitteesta

**Delegoinnilla**:
- Coinbase maksaa forging-osoitteelle
- Pooli vastaanottaa palkkiot
- Louhija saa osuuden poolilta

Tämä on solmun oletus. Pooli voi maksaa osallistujille suoraan `submit_nonce`-kutsun `coinbase_outputs`-parametrilla, eikä coinbasen kohdetta valvota konsensuksessa.

**Palkkioaikataulu**:
- Alkuperäinen: 10 BTCX per lohko
- Puolittuminen: Joka 1050000 lohko (~4 vuotta)
- Aikataulu: 10 → 5 → 2.5 → 1.25 → ...

---

## Vianetsintä

### Yleiset ongelmat

#### "Cannot create transactions with watch-only wallet"

- **Syy**: Ladattu lompakko on luotu yksityiset avaimet pois käytöstä
- **Ratkaisu**: Avaa tai luo lompakko, jossa yksityiset avaimet ovat käytössä (File → Create Wallet…, jätä "Disable Private Keys" valitsematta), tuo plotin avain siihen `importdescriptors`-RPC:llä (esim. `wpkh(<WIF>)`-deskriptori) ja valitse kyseinen lompakko

#### "Cannot create assignment: plot is in ... state"

- **Syy**: Plotti ei ole UNASSIGNED- tai REVOKED-tilassa
- **Ratkaisu**:

1. Peruuta olemassa oleva delegointi
2. Odota peruutusviive (720 lohkoa mainnet/testnet, 8 lohkoa regtest)
3. Luo uusi delegointi

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Syy**: Osoite ei ole P2WPKH bech32
- **Ratkaisu**:
  - Käytä osoitteita jotka alkavat "pocx1q" (mainnet) tai "tpocx1q" (testnet)
  - Generoi uusi osoite tarvittaessa: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Syy**: Verkon mempool ruuhkautunut tai maksu liian alhainen välitykseen
- **Ratkaisu**:
  - Käytä RPC:tä `create_assignment` / `revoke_assignment` suuremmalla `fee_rate`-arvolla (dialogin maksu on kiinteä)
  - Odota mempoolin tyhjentymistä

#### "ASSIGNING - Assignment pending activation"

- **Syy**: Aktivointiviive ei ole vielä täyttynyt
- **Ratkaisu**:
  - Tarkista tila: lohkoja jäljellä aktivointiin
  - Odota viivejakson valmistumista

#### "No coins available at the plot address"

- **Syy**: Plotin osoitteella ei ole vahvistettuja UTXO:ita
- **Ratkaisu**:

1. Lähetä varoja plotin osoitteeseen
2. Odota 1 vahvistus
3. Yritä delegoinnin luontia uudelleen

### Vianetsintävaiheet

1. **Tarkista lompakon tila**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Varmenna osoitteen omistajuus**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Tarkista: "ismine": true, "solvable": true
   ```

3. **Tarkista delegoinnin tila**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Näytä viimeaikaiset transaktiot**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Tarkista solmun synkronointi**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Varmenna: blocks == headers (täysin synkronoitu)
   ```

---

## Turvallisuuden parhaat käytännöt

### Plotin osoitteen turvallisuus

**Avainten hallinta**:
- Säilytä plotin osoitteen yksityiset avaimet turvallisesti
- Delegointitransaktiot todistavat omistajuuden allekirjoituksella
- Vain plotin omistaja voi luoda/peruuttaa delegointeja

**Varmuuskopiointi**:
- Varmuuskopioi lompakko säännöllisesti (`backupwallet`)
- Säilytä wallet.dat turvallisessa paikassa

### Forging-osoitteen delegointi

**Turvallisuusmalli**:
- Forging-osoite vastaanottaa lohkopalkkiot
- Forging-osoite voi allekirjoittaa lohkoja (louhinta)
- Forging-osoite **ei voi** muokata tai peruuttaa delegointia
- Plotin omistaja säilyttää täyden hallinnan

**Käyttötapaukset**:
- **Hot wallet -delegointi**: Plotin avain kylmäsäilytyksessä, forging-avain hot walletissa louhintaa varten
- **Poolilouhinta**: Delegoi poolille, säilytä plotin omistajuus
- **Jaettu infrastruktuuri**: Useita louhijoita, yksi forging-osoite

### Verkon aikasynkronointi

**Merkitys**:
- PoCX-konsensus vaatii tarkan ajan
- Kellodrifti >10s laukaisee varoituksen
- Kellodrifti >15s estää louhinnan

**Ratkaisu**:
- Pidä järjestelmäkello synkronoituna NTP:n kanssa
- Seuraa: `bitcoin-cli getnetworkinfo` aikaerovaroituksia varten
- Käytä luotettavia NTP-palvelimia

### Delegointiviiveet

**Aktivointiviive** (30 lohkoa mainnet/testnet):
- Estää nopean uudelleendelegoinnin ketjuhaarautumien aikana
- Antaa verkon saavuttaa konsensus
- Ei voida ohittaa

**Peruutusviive** (720 lohkoa mainnet/testnet):
- Tarjoaa vakautta louhintapooleille
- Estää delegoinnin "häiriköinti"-hyökkäykset
- Forging-osoite pysyy aktiivisena viiveen ajan

### Lompakon salaus

**Ota salaus käyttöön**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Avaa transaktioita varten**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Parhaat käytännöt**:
- Käytä vahvaa salasanaa (20+ merkkiä)
- Älä säilytä salasanaa selkokielellä
- Lukitse lompakko delegointien luomisen jälkeen, ellei tämä solmu louhi yksin: lohkon allekirjoitus vaatii avatun lompakon. Yksin louhivan solmun lompakon on pysyttävä avattuna (`walletpassphrase "your_passphrase" <seconds>` aikakatkaisulla, joka kattaa louhintaistunnon); muuten `submit_nonce` epäonnistuu virheellä "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Koodiviittaukset

- **Forging-delegointidialogi**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Transaktioiden näyttö**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Transaktioiden jäsennys**: `src/qt/transactionrecord.cpp`
- **Lompakkointegraatio**: `src/pocx/assignments/transactions.cpp`
- **Delegointi-RPC:t**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI-pääohjelma**: `src/qt/bitcoingui.cpp`

---

## Ristiviittaukset

Liittyvät luvut:
- [Luku 3: Konsensus ja louhinta](3-consensus-and-mining.md) - Louhintaprosessi
- [Luku 4: Forging-delegoinnit](4-forging-assignments.md) - Delegointiarkkitehtuuri
- [Luku 6: Verkkoparametrit](6-network-parameters.md) - Delegointiviiveiden arvot
- [Luku 7: RPC-viite](7-rpc-reference.md) - RPC-komentojen yksityiskohdat

---

[← Edellinen: RPC-viite](7-rpc-reference.md) | [📘 Sisällysluettelo](index.md)
