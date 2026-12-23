[← Előző: RPC Referencia](7-rpc-reference.md) | [📘 Tartalomjegyzék](index.md)

---

# 8. Fejezet: Tárca és GUI Felhasználói Útmutató

Teljes útmutató a Bitcoin-PoCX Qt tárcához és a kovácsolási megbízások kezeléséhez.

---

## Tartalomjegyzék

1. [Áttekintés](#áttekintés)
2. [Pénznem Egységek](#pénznem-egységek)
3. [Kovácsolási Megbízás Párbeszédpanel](#kovácsolási-megbízás-párbeszédpanel)
4. [Tranzakciótörténet](#tranzakciótörténet)
5. [Cím Követelmények](#cím-követelmények)
6. [Bányászat Integráció](#bányászat-integráció)
7. [Hibaelhárítás](#hibaelhárítás)
8. [Biztonsági Legjobb Gyakorlatok](#biztonsági-legjobb-gyakorlatok)

---

## Áttekintés

### Bitcoin-PoCX Tárca Funkciók

A Bitcoin-PoCX Qt tárca (`bitcoin-qt`) biztosítja:
- Szabványos Bitcoin Core tárca funkcionalitás (küldés, fogadás, tranzakció kezelés)
- **Kovácsolási Megbízás Kezelő**: GUI megbízások létrehozásához/visszavonásához
- **Bányászati Funkciók**: A bányászati RPC-k és a kovácsolási megbízások mindig elérhetők, ha a fordítás `ENABLE_POCX=ON` beállítással történt
- **Tranzakciótörténet**: Megbízás és visszavonás tranzakciók megjelenítése

### Tárca Indítása

**Csak Csomópont** (bányászat nélkül):
```bash
./build/bin/bitcoin-qt
```

**RPC-vel** (külső bányászokhoz):
```bash
./build/bin/bitcoin-qt -server
```

**Parancssori Alternatíva**:
```bash
./build/bin/bitcoind
```

### Bányászati Követelmények

**Bányászati Műveletekhez**:
- Tárca P2WPKH címekkel és privát kulcsokkal
- Külső plotter (`pocx_plotter`) a plotfájl generáláshoz
- Külső bányász (`pocx_miner`) a bányászathoz

**Pool Bányászathoz**:
- Kovácsolási megbízás létrehozása a pool címre
- A bányászgépen nincs szükség tárcára; a kovácsolási kulcsot a pool csomópontja tartja a tárcájában

---

## Pénznem Egységek

### Egység Megjelenítés

A Bitcoin-PoCX a **BTCX** pénznem egységet használja (nem BTC):

| Egység | Satoshi | 1 BTCX megjelenítése |
|--------|---------|--------------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**GUI Beállítások**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Kovácsolási Megbízás Párbeszédpanel

### Párbeszédpanel Elérése

- **Eszköztár Fül**: "Forging Assignment" a fő eszköztáron (akkor látható, ha a fordítás `ENABLE_POCX=ON` beállítással történt). Előbb be kell tölteni egy tárcát: első indításkor kattintson a "Create a new wallet" gombra, majd a Receive fülön hozzon létre egy plot címet "Bech32 (SegWit)" címtípussal.
- **Ablak Méret**: 600×450 pixel

### Párbeszédpanel Módok

#### 1. Mód: Megbízás Létrehozása

**Cél**: Kovácsolási jogok delegálása pool-nak vagy másik címnek, miközben megtartja a plot tulajdonjogát.

**Felhasználási Esetek**:
- Pool bányászat (megbízás pool címre)
- Hideg tárolás (bányász kulcs elkülönítése a plot tulajdonjogtól)
- Megosztott infrastruktúra (delegálás forró tárcához)

**Követelmények**:
- Plot cím (P2WPKH bech32, privát kulccsal kell rendelkeznie)
- Kovácsolási cím (P2WPKH bech32, különbözik a plot címtől)
- Tárca feloldva (ha titkosított). A párbeszédpanel nem kéri be a jelszót: előbb oldja fel a Window → Console alatt a `walletpassphrase "your_passphrase" 300` paranccsal
- Plot címnek megerősített UTXO-kkal kell rendelkeznie

**Lépések**:
1. Válassza a "Create Assignment" (Megbízás létrehozása) módot
2. Válassza ki a plot címet a legördülőből vagy adja meg manuálisan
3. Adja meg a kovácsolási címet (pool vagy delegált)
4. Kattintson a "Send Assignment" (Megbízás küldése) gombra (mód kiválasztásáig "Send Transaction" a felirata; akkor engedélyezett, ha a bemenetek érvényesek)
5. Tranzakció azonnal közvetítve
6. Megbízás aktív `nForgingAssignmentDelay` blokk után:
   - Mainnet/Testnet: 30 blokk (~1 óra)
   - Regtest: 4 blokk (~8 perc 120mp-es blokkidőnél)

**Tranzakciós Díj**: A GUI-ban rögzítetten 10× `minRelayFee`; a `create_assignment` / `revoke_assignment` RPC-k opcionális `fee_rate`-et fogadnak el

**Tranzakció Szerkezet**:
- Bemenet: UTXO a plot címről (tulajdonjog bizonyítása)
- OP_RETURN kimenet (46 bájtos szkript, 44 bájtos adatcsomag): `POCX` jelölő + plot_address + forging_address
- Visszajáró kimenet: Visszaadva a tárcának

#### 2. Mód: Megbízás Visszavonása

**Cél**: Kovácsolási megbízás törlése és jogok visszaadása a plot tulajdonosnak.

**Követelmények**:
- Plot cím (privát kulccsal kell rendelkeznie)
- A plot ASSIGNED állapotban van (ASSIGNING állapotú plot nem vonható vissza, amíg nem aktiválódik; egyébként: "Cannot revoke assignment: plot is in ... state")
- Tárca feloldva (ha titkosított); a feloldást lásd az 1. módnál
- Plot címnek megerősített UTXO-kkal kell rendelkeznie

**Lépések**:
1. Válassza a "Revoke Assignment" (Megbízás visszavonása) módot
2. Válassza ki a plot címet
3. Kattintson a "Send Revocation" (Visszavonás küldése) gombra
4. Tranzakció azonnal közvetítve
5. Visszavonás hatályos `nForgingRevocationDelay` blokk után:
   - Mainnet/Testnet: 720 blokk (~24 óra)
   - Regtest: 8 blokk (~16 perc 120mp-es blokkidőnél)

**Hatás**:
- Kovácsolási cím továbbra is kovácsolhat a késleltetési időszakban
- Plot tulajdonos visszanyeri a jogokat a visszavonás befejezése után
- Utána új megbízás létrehozható

**Tranzakció Szerkezet**:
- Bemenet: UTXO a plot címről (tulajdonjog bizonyítása)
- OP_RETURN kimenet (26 bájtos szkript, 24 bájtos adatcsomag): `XCOP` jelölő + plot_address
- Visszajáró kimenet: Visszaadva a tárcának

#### 3. Mód: Megbízás Állapot Ellenőrzése

**Cél**: Aktuális megbízás állapot lekérdezése bármely plot címhez.

**Követelmények**: Betöltött tárca (csak olvasható, nem szükséges privát kulcs vagy feloldás). Tárca nélkül használja a `bitcoin-cli get_assignment` parancsot.

**Lépések**:
1. Válassza a "Check Assignment Status" (Megbízás állapot ellenőrzése) módot
2. Adja meg a plot címet
3. Kattintson a "Check Status" (Állapot ellenőrzése) gombra
4. Állapot doboz megjeleníti az aktuális állapotot részletekkel

**Állapot Jelzők** (színkódolt):

**Szürke - UNASSIGNED (NINCS MEGBÍZÁS)**
```
UNASSIGNED - No assignment exists
```

**Narancssárga - ASSIGNING (MEGBÍZÁS FOLYAMATBAN)**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Zöld - ASSIGNED (MEGBÍZVA)**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Piros-Narancssárga - REVOKING (VISSZAVONÁS FOLYAMATBAN)**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Piros - REVOKED (VISSZAVONVA)**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Tranzakciótörténet

### Megbízás Tranzakció Megjelenítés

- **Típus**: "Assignment" (Megbízás)
- **Ikon**: Bányászat ikon (megegyezik a bányászott blokkokkal)
- **Cím Oszlop**: Plot cím (amelynek kovácsolási jogai megbízásra kerülnek)
- **Összeg Oszlop**: Tranzakciós díj (negatív, kimenő tranzakció)
- **Állapot Oszlop**: Megerősítések száma (0-6+)

**Részletek** (kattintáskor):
- Tranzakció ID
- Megbízás plot címe
- Megbízás kovácsolási címe (OP_RETURN-ból elemezve)
- Megbízás aktiválási magassága ("Pending confirmation" a megerősítésig)
- Tranzakciós díj
- Időbélyeg

### Visszavonás Tranzakció Megjelenítés

- **Típus**: "Revocation" (Visszavonás)
- **Ikon**: Bányászat ikon
- **Cím Oszlop**: Plot cím
- **Összeg Oszlop**: Tranzakciós díj (negatív)
- **Állapot Oszlop**: Megerősítések száma

**Részletek** (kattintáskor):
- Tranzakció ID
- Visszavonás plot címe
- Visszavonás hatályossági magassága
- Tranzakciós díj
- Időbélyeg

### Tranzakció Szűrés

**Elérhető Szűrők**:
- "All" (Összes; alapértelmezett, tartalmazza a megbízásokat/visszavonásokat)
- Dátum tartomány
- Minimum összeg
- Keresés cím szerint
- Keresés tranzakció ID szerint
- Keresés címke szerint (ha a cím címkézett)

**Megjegyzés**: A megbízás/visszavonás tranzakciók jelenleg az "All" szűrő alatt jelennek meg. Dedikált típus szűrő még nincs implementálva.

### Tranzakció Rendezés

**Rendezési Sorrend** (UI rendezési kulcs szerint):
- Küldött (SendToAddress, SendToOther)
- Fogadott (RecvWithAddress, RecvFromOther)
- Megbízás (PoCXAssignment)
- Visszavonás (PoCXRevocation)
- Egyéb / Generált

---

## Cím Követelmények

### Csak P2WPKH (SegWit v0)

**Kovácsolási műveletekhez szükséges**:
- Bech32 kódolású címek ("pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest kezdetűek)
- P2WPKH (Pay-to-Witness-Public-Key-Hash) formátum
- 20 bájtos kulcs hash

**NEM Támogatott**:
- P2PKH (örökség, mainneten "b"-vel kezdődő)
- P2SH (burkolt SegWit, mainneten "d"-vel kezdődő)
- P2TR (Taproot, "pocx1p"-vel kezdődő)

**Indoklás**: A PoCX blokk aláírások specifikus witness v0 formátumot igényelnek a bizonyíték validációhoz.

### Cím Legördülő Szűrés

**Plot Cím ComboBox**:
- Automatikusan kitöltve a tárca fogadási címeivel
- Kiszűri a nem-P2WPKH címeket
- Megjelenített formátum: "Label (address)" (címke és cím), ha címkézett, különben csak a cím
- Első elem: "-- Enter custom address --" manuális bevitelhez

**Manuális Bevitel**:
- Formátum validálva bevitelkor
- Érvényes bech32 P2WPKH-nak kell lennie
- Gomb letiltva, ha érvénytelen formátum

### Validációs Hibaüzenetek

**Párbeszédpanel Hibák**:
- "Plot address must be segwit v0 (bech32)"
- Érvénytelen kovácsolási cím esetén a Send gomb hibaüzenet nélkül letiltásra kerül
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (a tárca zárolva van; az RPC-k ehelyett az "Error: Please enter the wallet passphrase with walletpassphrase first." üzenetet adják)

---

## Bányászat Integráció

### Beállítási Követelmények

**Csomópont Konfiguráció**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Tárca Követelmények**:
- P2WPKH címek plot tulajdonjoghoz
- A plot cím privát kulcsa (vagy aktív megbízás esetén a kovácsolási címé)
- Megerősített UTXO-k tranzakció létrehozáshoz

**Külső Eszközök**:
- `pocx_plotter`: Plotfájlok generálása
- `pocx_miner`: Plotok átnézése és nonce-ok beküldése

### Munkafolyamat

#### Szóló Bányászat

1. **Plotfájlok Generálása**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. Az opcionális `-x <scaling_level>` a plot skálázási szintjét állítja be (alapértelmezés: 1).

2. **Csomópont Indítása** engedélyezett RPC-vel:
   ```bash
   bitcoin-qt -server
   ```

3. **Bányász Konfigurálása** a `miner_config.yaml` fájlban:
   - A `chains:` alatt állítsa be a csomópont RPC végpontját (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), a cookie hitelesítést (`rpc_auth` `type: cookie` értékkel és a csomópont adatkönyvtárában lévő `.cookie` fájlra mutató `cookie_path`-szal), valamint a `submission_mode: wallet` értéket
   - Sorolja fel a plotfájl könyvtárakat a `plot_dirs:` alatt

4. **Bányászat Indítása**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Monitorozás**:
   - Bányász hívja a `get_mining_info`-t minden blokknál
   - Átnézi a plotokat a legjobb határidőért
   - Hívja a `submit_nonce`-t megoldás találatakor
   - Csomópont validálja és automatikusan kovácsolja a blokkot

#### Pool Bányászat

1. **Plotfájlok Generálása** (megegyezik a szóló bányászattal)

2. **Kovácsolási Megbízás Létrehozása**:
   - Nyissa meg a Kovácsolási Megbízás Párbeszédpanelt
   - Válassza ki a plot címet
   - Adja meg a pool kovácsolási címét
   - Kattintson a "Send Assignment" gombra
   - Várjon az aktiválási késleltetésre (30 blokk mainnet/testnet)

3. **Bányász Konfigurálása**:
   - Mutasson a **pool** végpontra (nem a helyi csomópontra)
   - Pool kezeli a `submit_nonce`-t a láncra

4. **Pool Működés**:
   - Pool tárcának van kovácsolási cím privát kulcsa
   - Pool validálja a beküldéseket bányászoktól
   - Pool hívja a `submit_nonce`-t a blokkláncra
   - Pool elosztja a jutalmakat a pool szabályzat szerint

### Coinbase Jutalmak

**Nincs Megbízás**:
- Coinbase közvetlenül a plot tulajdonos címre fizet
- Ellenőrizze az egyenleget a plot címen

**Megbízással**:
- Coinbase a kovácsolási címre fizet
- Pool kapja a jutalmakat
- Bányász részesedést kap a pool-tól

Ez a csomópont alapértelmezése. A pool a `submit_nonce` `coinbase_outputs` paraméterén keresztül közvetlenül is kifizetheti a résztvevőket, a coinbase célcímét pedig a konszenzus nem kényszeríti ki.

**Jutalom Ütemterv**:
- Kezdeti: 10 BTCX blokkonként
- Felezés: Minden 1050000 blokkonként (~4 év)
- Ütemterv: 10 → 5 → 2.5 → 1.25 → ...

---

## Hibaelhárítás

### Gyakori Problémák

#### "Cannot create transactions with watch-only wallet"

- **Ok**: A betöltött tárca letiltott privát kulcsokkal lett létrehozva
- **Megoldás**: Nyisson meg vagy hozzon létre olyan tárcát, amelyben a privát kulcsok engedélyezve vannak (File → Create Wallet…, a "Disable Private Keys" maradjon bejelöletlen), importálja oda a plot kulcsát az `importdescriptors` RPC-vel (pl. egy `wpkh(<WIF>)` descriptorral), és válassza ki ezt a tárcát

#### "Cannot create assignment: plot is in ... state"

- **Ok**: A plot nincs UNASSIGNED vagy REVOKED állapotban
- **Megoldás**:

1. Vonja vissza a meglévő megbízást
2. Várjon a visszavonási késleltetésre (720 blokk mainnet/testnet, 8 blokk regtest)
3. Hozzon létre új megbízást

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Ok**: Cím nem P2WPKH bech32
- **Megoldás**:
  - Használjon "pocx1q" (mainnet) vagy "tpocx1q" (testnet) kezdetű címeket
  - Generáljon új címet, ha szükséges: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Ok**: Hálózati mempool torlódás vagy díj túl alacsony a továbbításhoz
- **Megoldás**:
  - Használja a `create_assignment` / `revoke_assignment` RPC-t magasabb `fee_rate` értékkel (a párbeszédpanel díja rögzített)
  - Várjon a mempool kiürülésére

#### "ASSIGNING - Assignment pending activation"

- **Ok**: Aktiválási késleltetés még nem telt le
- **Megoldás**:
  - Ellenőrizze az állapotot: hátralévő blokkok az aktiválásig
  - Várja meg a késleltetési periódus befejezését

#### "No coins available at the plot address"

- **Ok**: Plot címnek nincs megerősített UTXO-ja
- **Megoldás**:

1. Küldjön pénzt a plot címre
2. Várjon 1 megerősítésre
3. Próbálja újra a megbízás létrehozását

### Hibakeresési Lépések

1. **Tárca Állapot Ellenőrzése**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Cím Tulajdonjog Ellenőrzése**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Ellenőrizze: "ismine": true, "solvable": true
   ```

3. **Megbízás Állapot Ellenőrzése**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Legutóbbi Tranzakciók Megtekintése**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Csomópont Szinkronizáció Ellenőrzése**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Ellenőrizze: blocks == headers (teljesen szinkronizált)
   ```

---

## Biztonsági Legjobb Gyakorlatok

### Plot Cím Biztonság

**Kulcs Kezelés**:
- Plot cím privát kulcsok biztonságos tárolása
- Megbízás tranzakciók aláírással bizonyítják a tulajdonjogot
- Csak plot tulajdonos hozhat létre/vonhat vissza megbízásokat

**Biztonsági Mentés**:
- Rendszeres tárca mentés (`backupwallet`)
- wallet.dat tárolása biztonságos helyen

### Kovácsolási Cím Delegálás

**Biztonsági Modell**:
- Kovácsolási cím kapja a blokkjutalmakat
- Kovácsolási cím aláírhat blokkokat (bányászat)
- Kovácsolási cím **nem tudja** módosítani vagy visszavonni a megbízást
- Plot tulajdonos megtartja a teljes kontrollt

**Felhasználási Esetek**:
- **Forró Tárca Delegálás**: Plot kulcs hideg tárolásban, kovácsolási kulcs forró tárcában bányászathoz
- **Pool Bányászat**: Delegálás pool-nak, plot tulajdonjog megtartása
- **Megosztott Infrastruktúra**: Több bányász, egy kovácsolási cím

### Hálózati Idő Szinkronizáció

**Fontosság**:
- PoCX konszenzus pontos időt igényel
- >10mp óraeltérés figyelmeztetést aktivál
- >15mp óraeltérés megakadályozza a bányászatot

**Megoldás**:
- Tartsa szinkronban a rendszerórát NTP-vel
- Monitorozza: `bitcoin-cli getnetworkinfo` időeltolás figyelmeztetésekért
- Használjon megbízható NTP szervereket

### Megbízás Késleltetések

**Aktiválási Késleltetés** (30 blokk mainnet/testnet):
- Megakadályozza a megbízások gyors váltogatását lánc elágazások során
- Lehetővé teszi a hálózat konszenzusának elérését
- Nem kerülhető meg

**Visszavonási Késleltetés** (720 blokk mainnet/testnet):
- Stabilitást biztosít bányász pool-oknak
- Megakadályozza a megbízás "griefing" támadásokat
- Kovácsolási cím aktív marad a késleltetés alatt

### Tárca Titkosítás

**Titkosítás Engedélyezése**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Feloldás Tranzakciókhoz**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Legjobb Gyakorlatok**:
- Használjon erős jelszót (20+ karakter)
- Ne tárolja a jelszót egyszerű szövegben
- Zárolja a tárcát megbízások létrehozása után, kivéve, ha ez a csomópont szóló bányászatot végez: a blokk aláírásához a tárcának feloldva kell lennie. A szóló bányászatot végző csomópontnak feloldva kell maradnia (`walletpassphrase "your_passphrase" <seconds>` a bányászati munkamenetet lefedő időkorláttal); különben a `submit_nonce` a "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first" hibával meghiúsul

---

## Kód Hivatkozások

- **Kovácsolási Megbízás Párbeszédpanel**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Tranzakció Megjelenítés**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Tranzakció Elemzés**: `src/qt/transactionrecord.cpp`
- **Tárca Integráció**: `src/pocx/assignments/transactions.cpp`
- **Megbízás RPC-k**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI Fő**: `src/qt/bitcoingui.cpp`

---

## Kereszthivatkozások

Kapcsolódó fejezetek:
- [3. Fejezet: Konszenzus és Bányászat](3-consensus-and-mining.md) - Bányászati folyamat
- [4. Fejezet: Kovácsolási Megbízások](4-forging-assignments.md) - Megbízás architektúra
- [6. Fejezet: Hálózati Paraméterek](6-network-parameters.md) - Megbízás késleltetés értékek
- [7. Fejezet: RPC Referencia](7-rpc-reference.md) - RPC parancs részletek

---

[← Előző: RPC Referencia](7-rpc-reference.md) | [📘 Tartalomjegyzék](index.md)
