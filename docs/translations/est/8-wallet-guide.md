[← Eelmine: RPC viide](7-rpc-reference.md) | [📘 Sisukord](index.md)

---

# Peatükk 8: Rahakoti ja graafilise liidese kasutusjuhend

Täielik juhend Bitcoin-PoCX Qt rahakotile ja sepistamismäärangute haldamisele.

---

## Sisukord

1. [Ülevaade](#ülevaade)
2. [Valuutaühikud](#valuutaühikud)
3. [Sepistamismäärangute dialoog](#sepistamismäärangute-dialoog)
4. [Tehingute ajalugu](#tehingute-ajalugu)
5. [Aadressi nõuded](#aadressi-nõuded)
6. [Kaevandamise integratsioon](#kaevandamise-integratsioon)
7. [Veaotsing](#veaotsing)
8. [Turvalisuse parimad praktikad](#turvalisuse-parimad-praktikad)

---

## Ülevaade

### Bitcoin-PoCX rahakoti funktsioonid

Bitcoin-PoCX Qt rahakott (`bitcoin-qt`) pakub:
- Standardset Bitcoin Core rahakoti funktsionaalsust (saatmine, vastuvõtmine, tehingute haldamine)
- **Sepistamismäärangute haldur**: GUI plotimäärangute loomiseks/tühistamiseks
- **Kaevandamisfunktsioonid**: Kaevandamise RPC-d ja sepistamismäärangud on alati saadaval, kui kompileeritud valikuga `ENABLE_POCX=ON`
- **Tehingute ajalugu**: Määrangu ja tühistamise tehingute kuvamine

### Rahakoti käivitamine

**Ainult sõlm** (kaevandamiseta):
```bash
./build/bin/bitcoin-qt
```

**RPC-ga** (väliste kaevandajate jaoks):
```bash
./build/bin/bitcoin-qt -server
```

**Käsurea alternatiiv**:
```bash
./build/bin/bitcoind
```

### Kaevandamise nõuded

**Kaevandamisoperatsioonideks**:
- Rahakott P2WPKH aadresside ja privaatvõtmetega
- Väline plotter (`pocx_plotter`) plottide genereerimiseks
- Väline kaevandaja (`pocx_miner`) kaevandamiseks

**Basseinikaevandamiseks**:
- Loo sepistamismäärang basseini aadressile
- Kaevandavas masinas pole rahakotti vaja; sepistamisvõtit hoiab basseini sõlm oma rahakotis

---

## Valuutaühikud

### Ühikute kuvamine

Bitcoin-PoCX kasutab valuutaühikut **BTCX** (mitte BTC):

| Ühik | Satoshid | 1 BTCX kuvatakse kui |
|------|----------|----------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**GUI seaded**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Sepistamismäärangute dialoog

### Dialoogi avamine

- **Tööriistariba sakk**: "Forging Assignment" peamisel tööriistaribal (nähtav, kui kompileeritud valikuga `ENABLE_POCX=ON`). Esmalt peab olema laaditud rahakott: esimesel käivitusel klõpsa "Create a new wallet", seejärel loo vaates Receive plotiaadress aadressitüübiga "Bech32 (SegWit)".
- **Akna suurus**: 600×450 pikslit

### Dialoogirežiimid

#### Režiim 1: Create Assignment (määrangu loomine)

**Eesmärk**: Delegeeri sepistamisõigused basseinile või teisele aadressile, säilitades plotiomandi.

**Kasutusjuhud**:
- Basseinikaevandamine (määra basseini aadressile)
- Külm hoiustamine (kaevandamisvõti eraldi plotiomandist)
- Jagatud infrastruktuur (delegeeri kuumale rahakotile)

**Nõuded**:
- Plotiaadress (P2WPKH bech32, peab omama privaatvõtit)
- Sepistamisaadress (P2WPKH bech32, erinev plotiaadressist)
- Rahakott lukustamata (kui krüpteeritud). Dialoog parooli ei küsi: ava lukk enne menüüst Window → Console käsuga `walletpassphrase "your_passphrase" 300`
- Plotiaadressil kinnitatud UTXO-d

**Sammud**:
1. Vali režiim "Create Assignment"
2. Vali plotiaadress rippmenüüst või sisesta käsitsi
3. Sisesta sepistamisaadress (bassein või delegaat)
4. Klõpsa "Send Assignment" (kuni režiimi valimiseni on nupu silt "Send Transaction"; nupp on lubatud, kui sisendid kehtivad)
5. Tehing edastatakse kohe
6. Määrang aktiivne pärast `nForgingAssignmentDelay` plokke:
   - Mainnet/Testnet: 30 plokki (~1 tund)
   - Regtest: 4 plokki (~8 minutit 120s sammuga)

**Tehingutasu**: GUI-s fikseeritud 10× `minRelayFee`; RPC-d `create_assignment` / `revoke_assignment` aktsepteerivad valikulist `fee_rate` parameetrit

**Tehingu struktuur**:
- Sisend: UTXO plotiaadressilt (tõestab omandi)
- OP_RETURN väljund (46-baidine skript, 44-baidine andmesisu): `POCX` marker + plot_address + forging_address
- Vahetusväljund: Tagastatakse rahakotti

#### Režiim 2: Revoke Assignment (määrangu tühistamine)

**Eesmärk**: Tühista sepistamismäärang ja tagasta õigused plotiomanikule.

**Nõuded**:
- Plotiaadress (peab omama privaatvõtit)
- Plott on olekus ASSIGNED (olekus ASSIGNING plotti ei saa tühistada enne aktiveerumist; muidu: "Cannot revoke assignment: plot is in ... state")
- Rahakott lukustamata (kui krüpteeritud); ava lukk nii, nagu kirjeldatud režiimi 1 juures
- Plotiaadressil kinnitatud UTXO-d

**Sammud**:
1. Vali režiim "Revoke Assignment"
2. Vali plotiaadress
3. Klõpsa "Send Revocation"
4. Tehing edastatakse kohe
5. Tühistamine jõustub pärast `nForgingRevocationDelay` plokke:
   - Mainnet/Testnet: 720 plokki (~24 tundi)
   - Regtest: 8 plokki (~16 minutit 120s sammuga)

**Tulemus**:
- Sepistamisaadress saab endiselt sepistada viivitusperioodi jooksul
- Plotiomanik taastab õigused pärast tühistamise lõppu
- Saab pärast luua uue määrangu

**Tehingu struktuur**:
- Sisend: UTXO plotiaadressilt (tõestab omandi)
- OP_RETURN väljund (26-baidine skript, 24-baidine andmesisu): `XCOP` marker + plot_address
- Vahetusväljund: Tagastatakse rahakotti

#### Režiim 3: Check Assignment Status (määrangu staatuse kontroll)

**Eesmärk**: Päri praegust määrangu olekut mis tahes plotiaadressi jaoks.

**Nõuded**: Laetud rahakott (ainult lugemiseks, privaatvõtmeid ega lukust avamist pole vaja). Ilma rahakotita kasuta `bitcoin-cli get_assignment`.

**Sammud**:
1. Vali režiim "Check Assignment Status"
2. Sisesta plotiaadress
3. Klõpsa "Check Status"
4. Staatuse kast kuvab praegust olekut koos detailidega

**Oleku indikaatorid** (värvikooditud):

**Hall - UNASSIGNED (Määramata)**
```
UNASSIGNED - No assignment exists
```

**Oranž - ASSIGNING (Määramisel)**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Roheline - ASSIGNED (Määratud)**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Punakasoranž - REVOKING (Tühistamisel)**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Punane - REVOKED (Tühistatud)**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Tehingute ajalugu

### Määrangu tehingu kuvamine

- **Tüüp**: "Assignment" (määrang)
- **Ikoon**: Kaevandamise ikoon (sama mis kaevandatud plokkidel)
- **Aadressi veerg**: Plotiaadress (aadress, mille sepistamisõigused määratakse)
- **Summa veerg**: Tehingutasu (negatiivne, väljaminev tehing)
- **Staatuse veerg**: Kinnituste arv (0-6+)

**Detailid** (klikkides):
- Tehingu ID
- Määrangu plotiaadress
- Määrangu sepistamisaadress (parsitud OP_RETURN-ist)
- Määrangu aktiveerimise kõrgus ("Pending confirmation" kuni kinnitamiseni)
- Tehingutasu
- Ajatempel

### Tühistamise tehingu kuvamine

- **Tüüp**: "Revocation" (tühistamine)
- **Ikoon**: Kaevandamise ikoon
- **Aadressi veerg**: Plotiaadress
- **Summa veerg**: Tehingutasu (negatiivne)
- **Staatuse veerg**: Kinnituste arv

**Detailid** (klikkides):
- Tehingu ID
- Tühistamise plotiaadress
- Tühistamise jõustumise kõrgus
- Tehingutasu
- Ajatempel

### Tehingute filtreerimine

**Saadaolevad filtrid**:
- "All" (kõik; vaikimisi, sisaldab määranguid/tühistamisi)
- Kuupäevavahemik
- Minimaalne summa
- Otsing aadressi järgi
- Otsing tehingu ID järgi
- Otsing sildi järgi (kui aadress on sildistatud)

**Märkus**: Määrangu/tühistamise tehingud ilmuvad praegu filtri "All" all. Eraldi tüübifilter pole veel implementeeritud.

### Tehingute sorteerimine

**Sortimise järjekord** (kasutajaliidese sortimisvõtme järgi):
- Saadetud (SendToAddress, SendToOther)
- Vastuvõetud (RecvWithAddress, RecvFromOther)
- Määrang (PoCXAssignment)
- Tühistamine (PoCXRevocation)
- Muu / Genereeritud

---

## Aadressi nõuded

### Ainult P2WPKH (SegWit v0)

**Sepistamisoperatsioonid nõuavad**:
- Bech32 kodeeritud aadresse (algavad "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- P2WPKH (Pay-to-Witness-Public-Key-Hash) vorming
- 20-baidine võtme räsi

**EI toetata**:
- P2PKH (pärand, algab mainnet'is "b"-ga)
- P2SH (mähitud SegWit, algab mainnet'is "d"-ga)
- P2TR (Taproot, algab "pocx1p"-ga)

**Põhjendus**: PoCX ploki allkirjad nõuavad spetsiifilist witness v0 vormingut tõestuse valideerimiseks.

### Aadressi rippmenüü filtreerimine

**Plotiaadressi ComboBox**:
- Automaatselt täidetud rahakoti vastuvõtvaadressidega
- Filtreerib välja mitte-P2WPKH aadressid
- Näitab vormingus: "Label (address)" (silt (aadress)), kui sildistatud, muidu lihtsalt aadress
- Esimene üksus: "-- Enter custom address --" käsitsi sisestamiseks

**Käsitsi sisestamine**:
- Valideerib vormingut sisestamisel
- Peab olema kehtiv bech32 P2WPKH
- Nupp keelatud, kui vorming kehtetu

### Valideerimise veateated

**Dialoogi vead**:
- "Plot address must be segwit v0 (bech32)"
- Kehtetu sepistamisaadress keelab saatmisnupu vaikselt, ilma veateateta
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (rahakott on lukus; RPC-d teatavad selle asemel "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Kaevandamise integratsioon

### Seadistuse nõuded

**Sõlme konfiguratsioon**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Rahakoti nõuded**:
- P2WPKH aadressid plotiomandi jaoks
- Plotiaadressi privaatvõti (või sepistamisaadressi oma, kuni määrang on aktiivne)
- Kinnitatud UTXO-d tehingute loomiseks

**Välised tööriistad**:
- `pocx_plotter`: Genereeri plotifaile
- `pocx_miner`: Skaneeri plotte ja esita nonce'e

### Töövoog

#### Üksi kaevandamine

1. **Genereeri plotifailid**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. Valikuline `-x <scaling_level>` määrab ploti skaleerimistaseme (vaikimisi: 1).

2. **Käivita sõlm** lubatud RPC-ga:
   ```bash
   bitcoin-qt -server
   ```

3. **Konfigureeri kaevandaja** failis `miner_config.yaml`:
   - Määra jaotises `chains:` sõlme RPC lõpp-punkt (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), cookie-autentimine (`rpc_auth` väärtustega `type: cookie` ja `cookie_path`, mis osutab sõlme andmekataloogis olevale `.cookie` failile) ning `submission_mode: wallet`
   - Loetle plotifailide kataloogid jaotises `plot_dirs:`

4. **Alusta kaevandamist**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Jälgi**:
   - Kaevandaja kutsub `get_mining_info` igal plokil
   - Skaneerib plotte parima tähtaja leidmiseks
   - Kutsub `submit_nonce`, kui lahendus leitud
   - Sõlm valideerib ja sepistab ploki automaatselt

#### Basseinikaevandamine

1. **Genereeri plotifailid** (sama mis üksi kaevandamisel)

2. **Loo sepistamismäärang**:
   - Ava sepistamismäärangute dialoog
   - Vali plotiaadress
   - Sisesta basseini sepistamisaadress
   - Klõpsa "Send Assignment"
   - Oota aktiveerimise viivitust (30 plokki mainnet/testnet)

3. **Konfigureeri kaevandaja**:
   - Suuna **basseini** lõpp-punktile (mitte kohalikule sõlmele)
   - Bassein käsitleb `submit_nonce` ahelale

4. **Basseini töö**:
   - Basseini rahakotis on sepistamisaadressi privaatvõtmed
   - Bassein valideerib esitamisi kaevandajatelt
   - Bassein kutsub `submit_nonce` plokiahelale
   - Bassein jagab tasud vastavalt basseini poliitikale

### Coinbase tasud

**Määrangut pole**:
- Coinbase maksab plotiomaniku aadressile otse
- Kontrolli saldot plotiaadressil

**Määranguga**:
- Coinbase maksab sepistamisaadressile
- Bassein saab tasud
- Kaevandaja saab osa basseinilt

See on sõlme vaikekäitumine. Bassein saab osalejatele maksta otse `submit_nonce` parameetri `coinbase_outputs` kaudu ning coinbase'i sihtkohta konsensus ei jõusta.

**Tasude ajakava**:
- Algne: 10 BTCX ploki kohta
- Poolnemine: Iga 1050000 ploki järel (~4 aastat)
- Ajakava: 10 → 5 → 2.5 → 1.25 → ...

---

## Veaotsing

### Levinud probleemid

#### "Cannot create transactions with watch-only wallet"

- **Põhjus**: Laaditud rahakott loodi keelatud privaatvõtmetega
- **Lahendus**: Ava või loo rahakott, milles privaatvõtmed on lubatud (File → Create Wallet…, jäta "Disable Private Keys" märkimata), impordi sinna ploti võti `importdescriptors` RPC-ga (nt `wpkh(<WIF>)` deskriptor) ja vali see rahakott

#### "Cannot create assignment: plot is in ... state"

- **Põhjus**: Plott ei ole UNASSIGNED ega REVOKED olekus
- **Lahendus**:

1. Tühista olemasolev määrang
2. Oota tühistamise viivitust (720 plokki mainnet/testnet, 8 plokki regtest)
3. Loo uus määrang

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Põhjus**: Aadress pole P2WPKH bech32
- **Lahendus**:
  - Kasuta aadresse, mis algavad "pocx1q" (mainnet) või "tpocx1q" (testnet)
  - Vajadusel genereeri uus aadress: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Põhjus**: Võrgu mempool'i ülekoormus või tasu liiga madal edastamiseks
- **Lahendus**:
  - Kasuta RPC-d `create_assignment` / `revoke_assignment` kõrgema `fee_rate` väärtusega (dialoogi tasu on fikseeritud)
  - Oota mempool'i tühjenemist

#### "ASSIGNING - Assignment pending activation"

- **Põhjus**: Aktiveerimise viivitus pole veel möödunud
- **Lahendus**:
  - Kontrolli staatust: mitu plokki aktiveerimiseni jäänud
  - Oota viivitusperioodi lõpuni

#### "No coins available at the plot address"

- **Põhjus**: Plotiaadressil pole kinnitatud UTXO-sid
- **Lahendus**:

1. Saada vahendid plotiaadressile
2. Oota 1 kinnitus
3. Proovi uuesti määrangu loomist

### Silumise sammud

1. **Kontrolli rahakoti staatust**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Verifitseeri aadressi omand**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Kontrolli: "ismine": true, "solvable": true
   ```

3. **Kontrolli määrangu staatust**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Vaata hiljutisi tehinguid**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Kontrolli sõlme sünkroniseerimist**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Verifitseeri: blocks == headers (täielikult sünkroniseeritud)
   ```

---

## Turvalisuse parimad praktikad

### Plotiaadressi turvalisus

**Võtmete haldamine**:
- Hoia plotiaadressi privaatvõtmeid turvaliselt
- Määrangu tehingud tõestavad omandi allkirja kaudu
- Ainult plotiomanik saab luua/tühistada määranguid

**Varundamine**:
- Varunda rahakotti regulaarselt (`backupwallet`)
- Hoia wallet.dat turvalises kohas

### Sepistamisaadressi delegeerimine

**Turvamudel**:
- Sepistamisaadress saab ploki tasud
- Sepistamisaadress saab allkirjastada plokke (kaevandamine)
- Sepistamisaadress **ei saa** muuta ega tühistada määrangut
- Plotiomanik säilitab täieliku kontrolli

**Kasutusjuhud**:
- **Kuuma rahakoti delegeerimine**: Plotivõti külmas hoiustuses, sepistamisvõti kuumas rahakotis kaevandamiseks
- **Basseinikaevandamine**: Delegeeri basseinile, säilita plotiomand
- **Jagatud infrastruktuur**: Mitu kaevandajat, üks sepistamisaadress

### Võrgu ajasünkroniseerimine

**Tähtsus**:
- PoCX konsensus nõuab täpset aega
- Kellanihe >10s käivitab hoiatuse
- Kellanihe >15s takistab kaevandamist

**Lahendus**:
- Hoia süsteemikell sünkroniseeritud NTP-ga
- Jälgi: `bitcoin-cli getnetworkinfo` ajanihe hoiatuste jaoks
- Kasuta usaldusväärseid NTP servereid

### Määrangute viivitused

**Aktiveerimise viivitus** (30 plokki mainnet/testnet):
- Takistab kiiret ümberseadistamist ahela hargnemisel
- Võimaldab võrgul jõuda konsensusele
- Ei saa mööda minna

**Tühistamise viivitus** (720 plokki mainnet/testnet):
- Tagab stabiilsuse kaevandamisbasseinidele
- Takistab määrangu "kiusamise" rünnakuid
- Sepistamisaadress jääb viivituse ajal aktiivseks

### Rahakoti krüpteerimine

**Luba krüpteerimine**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Ava lukust tehinguteks**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Parimad praktikad**:
- Kasuta tugevat parooli (20+ tähemärki)
- Ära hoia parooli lihttekstina
- Lukusta rahakott pärast määrangute loomist, välja arvatud juhul, kui see sõlm kaevandab üksi: ploki allkirjastamiseks peab rahakott olema lukust lahti. Üksi kaevandav sõlm peab jääma lukust lahti (`walletpassphrase "your_passphrase" <seconds>` ajalõpuga, mis katab kogu kaevandamisseansi); muidu ebaõnnestub `submit_nonce` veaga "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Koodi viited

- **Sepistamismäärangute dialoog**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Tehingute kuvamine**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Tehingute parsimine**: `src/qt/transactionrecord.cpp`
- **Rahakoti integratsioon**: `src/pocx/assignments/transactions.cpp`
- **Määrangute RPC-d**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI peamine**: `src/qt/bitcoingui.cpp`

---

## Ristviited

Seotud peatükid:
- [Peatükk 3: Konsensus ja kaevandamine](3-consensus-and-mining.md) - Kaevandamisprotsess
- [Peatükk 4: Sepistamismäärangud](4-forging-assignments.md) - Määrangute arhitektuur
- [Peatükk 6: Võrguparameetrid](6-network-parameters.md) - Määrangute viivituse väärtused
- [Peatükk 7: RPC viide](7-rpc-reference.md) - RPC käskude detailid

---

[← Eelmine: RPC viide](7-rpc-reference.md) | [📘 Sisukord](index.md)
