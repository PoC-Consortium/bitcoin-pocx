[← Iliyotangulia: Marejeleo ya RPC](7-rpc-reference.md) | [Yaliyomo](index.md)

---

# Sura ya 8: Mwongozo wa Mtumiaji wa Pochi na GUI

Mwongozo kamili wa pochi ya Bitcoin-PoCX Qt na usimamizi wa ugawaji wa ufuaji.

---

## Yaliyomo

1. [Muhtasari](#muhtasari)
2. [Vitengo vya Sarafu](#vitengo-vya-sarafu)
3. [Kisanduku cha Mazungumzo cha Ugawaji wa Ufuaji](#kisanduku-cha-mazungumzo-cha-ugawaji-wa-ufuaji)
4. [Historia ya Miamala](#historia-ya-miamala)
5. [Mahitaji ya Anwani](#mahitaji-ya-anwani)
6. [Muungano wa Uchimbaji](#muungano-wa-uchimbaji)
7. [Utatuzi wa Matatizo](#utatuzi-wa-matatizo)
8. [Mazoea Bora ya Usalama](#mazoea-bora-ya-usalama)

---

## Muhtasari

### Vipengele vya Pochi ya Bitcoin-PoCX

Pochi ya Bitcoin-PoCX Qt (`bitcoin-qt`) inatoa:
- Utendaji wa kawaida wa pochi ya Bitcoin Core (kutuma, kupokea, usimamizi wa miamala)
- **Meneja wa Ugawaji wa Ufuaji**: GUI ya kuunda/kubatilisha ugawaji wa plot
- **Vipengele vya Uchimbaji**: RPC za uchimbaji na ugawaji wa ufuaji zinapatikana daima inapojengwa na `ENABLE_POCX=ON`
- **Historia ya Miamala**: Kuonyesha miamala ya ugawaji na kubatilisha

### Kuanzisha Pochi

**Nodi Pekee** (bila uchimbaji):
```bash
./build/bin/bitcoin-qt
```

**Na RPC** (kwa wachimbaji wa nje):
```bash
./build/bin/bitcoin-qt -server
```

**Mbadala wa Mstari wa Amri**:
```bash
./build/bin/bitcoind
```

### Mahitaji ya Uchimbaji

**Kwa Operesheni za Uchimbaji**:
- Pochi na anwani za P2WPKH na funguo za kibinafsi
- Plotter wa nje (`pocx_plotter`) kwa uzalishaji wa plot
- Miner wa nje (`pocx_miner`) kwa uchimbaji

**Kwa Uchimbaji wa Dimbwi**:
- Unda ugawaji wa ufuaji kwa anwani ya dimbwi
- Hakuna pochi inayohitajika kwenye mashine ya uchimbaji; nodi ya dimbwi inashikilia ufunguo wa ufuaji katika pochi yake

---

## Vitengo vya Sarafu

### Kuonyesha Kitengo

Bitcoin-PoCX inatumia kitengo cha sarafu **BTCX** (sio BTC):

| Kitengo | Satoshi | 1 BTCX inaonyeshwa kama |
|------|----------|---------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**Mipangilio ya GUI**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Kisanduku cha Mazungumzo cha Ugawaji wa Ufuaji

### Kufikia Kisanduku cha Mazungumzo

- **Kichupo cha Toolbar**: "Forging Assignment" katika toolbar kuu (inaonekana inapojengwa na `ENABLE_POCX=ON`). Pochi lazima ipakiwe kwanza: unapoanza kwa mara ya kwanza bonyeza "Create a new wallet", kisha unda anwani ya plot chini ya Receive kwa aina ya anwani "Bech32 (SegWit)".
- **Ukubwa wa Dirisha**: Pikseli 600×450

### Hali za Kisanduku cha Mazungumzo

#### Hali ya 1: Unda Ugawaji

**Madhumuni**: Kabidhi haki za ufuaji kwa dimbwi au anwani nyingine huku ukihifadhi umiliki wa plot.

**Matumizi**:
- Uchimbaji wa dimbwi (kabidhi kwa anwani ya dimbwi)
- Hifadhi baridi (ufunguo wa uchimbaji tofauti na umiliki wa plot)
- Miundombinu iliyoshirikiwa (kabidhi kwa pochi ya moto)

**Mahitaji**:
- Anwani ya plot (P2WPKH bech32, lazima umiliki ufunguo wa kibinafsi)
- Anwani ya ufuaji (P2WPKH bech32, tofauti na anwani ya plot)
- Pochi imefunguliwa (ikiwa imesimbwa). Kisanduku cha mazungumzo hakiombi nywila: fungua kwanza katika Window → Console kwa `walletpassphrase "your_passphrase" 300`
- Anwani ya plot ina UTXO zilizothibitishwa

**Hatua**:
1. Chagua hali ya "Create Assignment" (Unda Ugawaji)
2. Chagua anwani ya plot kutoka orodha au ingiza kwa mkono
3. Ingiza anwani ya ufuaji (dimbwi au mwakilishi)
4. Bonyeza "Send Assignment" (Tuma Ugawaji; kitufe kinaitwa "Send Transaction" hadi hali ichaguliwe; kinawezeshwa wakati ingizo ni halali)
5. Muamala unatangazwa mara moja
6. Ugawaji unakuwa hai baada ya bloku `nForgingAssignmentDelay`:
   - Mainnet/Testnet: bloku 30 (~saa 1)
   - Regtest: bloku 4 (~dakika 8 kwa nafasi ya 120s)

**Ada ya Muamala**: Imewekwa kuwa 10× `minRelayFee` katika GUI; RPC za `create_assignment` / `revoke_assignment` zinakubali `fee_rate` ya hiari

**Muundo wa Muamala**:
- Ingizo: UTXO kutoka anwani ya plot (inathibitisha umiliki)
- Tokeo la OP_RETURN (skripti ya byte 46, mzigo wa data wa byte 44): alama ya `POCX` + plot_address + forging_address
- Tokeo la chenji: Inarudi kwa pochi

#### Hali ya 2: Batilisha Ugawaji

**Madhumuni**: Ghairi ugawaji wa ufuaji na rudisha haki kwa mmiliki wa plot.

**Mahitaji**:
- Anwani ya plot (lazima umiliki ufunguo wa kibinafsi)
- Plot iko katika hali ya ASSIGNED (plot iliyo ASSIGNING haiwezi kubatilishwa hadi ianze kufanya kazi; vinginevyo: "Cannot revoke assignment: plot is in ... state")
- Pochi imefunguliwa (ikiwa imesimbwa); fungua kama ilivyoelezwa chini ya Hali ya 1
- Anwani ya plot ina UTXO zilizothibitishwa

**Hatua**:
1. Chagua hali ya "Revoke Assignment" (Batilisha Ugawaji)
2. Chagua anwani ya plot
3. Bonyeza "Send Revocation" (Tuma Kubatilisha)
4. Muamala unatangazwa mara moja
5. Kubatilisha kunakuwa hai baada ya bloku `nForgingRevocationDelay`:
   - Mainnet/Testnet: bloku 720 (~saa 24)
   - Regtest: bloku 8 (~dakika 16 kwa nafasi ya 120s)

**Athari**:
- Anwani ya ufuaji bado inaweza kufua wakati wa kipindi cha ucheleweshaji
- Mmiliki wa plot anarudishiwa haki baada ya kubatilisha kukamilika
- Anaweza kuunda ugawaji mpya baadaye

**Muundo wa Muamala**:
- Ingizo: UTXO kutoka anwani ya plot (inathibitisha umiliki)
- Tokeo la OP_RETURN (skripti ya byte 26, mzigo wa data wa byte 24): alama ya `XCOP` + plot_address
- Tokeo la chenji: Inarudi kwa pochi

#### Hali ya 3: Angalia Hali ya Ugawaji

**Madhumuni**: Hoji hali ya sasa ya ugawaji kwa anwani yoyote ya plot.

**Mahitaji**: Pochi iliyopakiwa (kusoma pekee, hakuna funguo za kibinafsi wala kufungua pochi kunakohitajika). Bila pochi tumia `bitcoin-cli get_assignment`.

**Hatua**:
1. Chagua hali ya "Check Assignment Status" (Angalia Hali ya Ugawaji)
2. Ingiza anwani ya plot
3. Bonyeza "Check Status" (Angalia Hali)
4. Kisanduku cha hali kinaonyesha hali ya sasa na maelezo

**Viashiria vya Hali** (vimepakwa rangi):

**Kijivu - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Machungwa - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Kijani - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Machungwa-Nyekundu - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Nyekundu - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Historia ya Miamala

### Kuonyesha Muamala wa Ugawaji

- **Aina**: "Assignment" (Ugawaji)
- **Ikoni**: Ikoni ya uchimbaji (sawa na bloku zilizochimbwa)
- **Safu ya Anwani**: Anwani ya plot (anwani ambayo haki zake za ufuaji zinagawiwa)
- **Safu ya Kiasi**: Ada ya muamala (hasi, muamala unaotoka)
- **Safu ya Hali**: Idadi ya uthibitisho (0-6+)

**Maelezo** (unapobonyeza):
- Kitambulisho cha muamala
- Anwani ya plot ya ugawaji
- Anwani ya ufuaji ya ugawaji (imechanganuliwa kutoka OP_RETURN)
- Urefu wa uanzishaji wa ugawaji ("Pending confirmation" hadi uthibitishwe)
- Ada ya muamala
- Muda

### Kuonyesha Muamala wa Kubatilisha

- **Aina**: "Revocation" (Kubatilisha)
- **Ikoni**: Ikoni ya uchimbaji
- **Safu ya Anwani**: Anwani ya plot
- **Safu ya Kiasi**: Ada ya muamala (hasi)
- **Safu ya Hali**: Idadi ya uthibitisho

**Maelezo** (unapobonyeza):
- Kitambulisho cha muamala
- Anwani ya plot ya kubatilisha
- Urefu wa kubatilisha kukuwa hai
- Ada ya muamala
- Muda

### Kuchuja Miamala

**Vichujio Vinavyopatikana**:
- "All" (chaguo-msingi, inajumuisha ugawaji/kubatilisha)
- Kipindi cha tarehe
- Kiasi cha chini
- Kutafuta kwa anwani
- Kutafuta kwa kitambulisho cha muamala
- Kutafuta kwa lebo (ikiwa anwani imepewa lebo)

**Kumbuka**: Miamala ya Ugawaji/Kubatilisha kwa sasa inaonekana chini ya kichujio cha "All". Kichujio maalum cha aina bado hakijatekelezwa.

### Kupanga Miamala

**Mpangilio wa Kupanga** (kwa ufunguo wa kupanga wa UI):
- Ilitumwa (SendToAddress, SendToOther)
- Ilipokelewa (RecvWithAddress, RecvFromOther)
- Ugawaji (PoCXAssignment)
- Kubatilisha (PoCXRevocation)
- Nyingine / Ilizalishwa

---

## Mahitaji ya Anwani

### P2WPKH (SegWit v0) Pekee

**Operesheni za ufuaji zinahitaji**:
- Anwani zilizosimbwa kwa Bech32 (zinaanza na "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- Muundo wa P2WPKH (Pay-to-Witness-Public-Key-Hash)
- Hash ya ufunguo wa byte 20

**HAISAIDIWI**:
- P2PKH (za zamani, zinaanza na "b" kwenye mainnet)
- P2SH (SegWit iliyofungwa, zinaanza na "d" kwenye mainnet)
- P2TR (Taproot, zinaanza na "pocx1p")

**Sababu**: Sahihi za bloku za PoCX zinahitaji muundo maalum wa shahidi v0 kwa uthibitishaji wa uthibitisho.

### Kuchuja Orodha ya Anwani

**ComboBox ya Anwani ya Plot**:
- Inajazwa moja kwa moja na anwani za kupokea za pochi
- Inachuja anwani zisizo za P2WPKH
- Inaonyesha muundo: "Label (address)" ikiwa imepewa lebo, vinginevyo anwani pekee
- Kipengele cha kwanza: "-- Enter custom address --" kwa kuingiza kwa mkono

**Kuingiza kwa Mkono**:
- Inathibitisha muundo inapoingizwa
- Lazima iwe bech32 P2WPKH halali
- Kitufe kimezimwa ikiwa muundo si sahihi

### Ujumbe wa Kosa wa Uthibitishaji

**Makosa ya Kisanduku cha Mazungumzo**:
- "Plot address must be segwit v0 (bech32)"
- Anwani batili ya ufuaji inazima kitufe cha Send kimyakimya
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (pochi imefungwa; RPC badala yake zinaripoti "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Muungano wa Uchimbaji

### Mahitaji ya Usanidi

**Usanidi wa Nodi**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Mahitaji ya Pochi**:
- Anwani za P2WPKH kwa umiliki wa plot
- Ufunguo wa kibinafsi wa anwani ya plot (au wa anwani ya ufuaji wakati ugawaji unafanya kazi)
- UTXO zilizothibitishwa kwa uundaji wa miamala

**Zana za Nje**:
- `pocx_plotter`: Zalisha faili za plot
- `pocx_miner`: Changanua plot na wasilisha nonce

### Mtiririko wa Kazi

#### Uchimbaji wa Peke Yako

1. **Zalisha Faili za Plot**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   warp 1 = 1 GiB. `-x <scaling_level>` ya hiari inaweka kiwango cha upanuzi cha plot (chaguo-msingi: 1).

2. **Anzisha Nodi** huku RPC ikiwa imewezeshwa:
   ```bash
   bitcoin-qt -server
   ```

3. **Sanidi Miner** katika `miner_config.yaml`:
   - Chini ya `chains:` weka endpoint ya RPC ya nodi (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), uthibitishaji wa cookie (`rpc_auth` yenye `type: cookie` na `cookie_path` inayoelekeza kwenye faili ya `.cookie` katika saraka ya data ya nodi) na `submission_mode: wallet`
   - Orodhesha saraka za faili za plot chini ya `plot_dirs:`

4. **Anza Uchimbaji**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Fuatilia**:
   - Miner inaita `get_mining_info` kila bloku
   - Inachanganua plot kwa deadline bora zaidi
   - Inaita `submit_nonce` suluhisho linapopatikana
   - Nodi inathibitisha na kufua bloku moja kwa moja

#### Uchimbaji wa Dimbwi

1. **Zalisha Faili za Plot** (sawa na uchimbaji wa peke yako)

2. **Unda Ugawaji wa Ufuaji**:
   - Fungua Kisanduku cha Mazungumzo cha Ugawaji wa Ufuaji
   - Chagua anwani ya plot
   - Ingiza anwani ya ufuaji ya dimbwi
   - Bonyeza "Send Assignment"
   - Subiri ucheleweshaji wa uanzishaji (bloku 30 mainnet/testnet)

3. **Sanidi Miner**:
   - Elekeza kwa endpoint ya **dimbwi** (sio nodi ya ndani)
   - Dimbwi linashughulikia `submit_nonce` kwa mnyororo

4. **Operesheni ya Dimbwi**:
   - Pochi ya dimbwi ina funguo za kibinafsi za anwani ya ufuaji
   - Dimbwi linathibitisha uwasilishaji kutoka kwa wachimbaji
   - Dimbwi linaita `submit_nonce` kwa blockchain
   - Dimbwi linasambaza zawadi kulingana na sera ya dimbwi

### Zawadi za Coinbase

**Hakuna Ugawaji**:
- Coinbase inalipa anwani ya mmiliki wa plot moja kwa moja
- Angalia bakaa katika anwani ya plot

**Na Ugawaji**:
- Coinbase inalipa anwani ya ufuaji
- Dimbwi linapokea zawadi
- Mchimbaji anapokea sehemu kutoka dimbwi

Hii ndiyo tabia ya chaguo-msingi ya nodi. Dimbwi linaweza kuwalipa washiriki moja kwa moja kupitia kigezo cha `coinbase_outputs` cha `submit_nonce`, na mahali coinbase inapolipwa hapatekelezwi na makubaliano.

**Ratiba ya Zawadi**:
- Awali: 10 BTCX kwa bloku
- Halving: Kila bloku 1050000 (~miaka 4)
- Ratiba: 10 → 5 → 2.5 → 1.25 → ...

---

## Utatuzi wa Matatizo

### Matatizo ya Kawaida

#### "Cannot create transactions with watch-only wallet"

- **Sababu**: Pochi iliyopakiwa iliundwa huku funguo za kibinafsi zikiwa zimezimwa
- **Suluhisho**: Fungua au unda pochi yenye funguo za kibinafsi zilizowezeshwa (File → Create Wallet…, acha "Disable Private Keys" bila tiki), ingiza ufunguo wa plot humo kwa RPC ya `importdescriptors` (k.m. descriptor ya `wpkh(<WIF>)`), na uchague pochi hiyo

#### "Cannot create assignment: plot is in ... state"

- **Sababu**: Plot haiko katika hali ya UNASSIGNED wala REVOKED
- **Suluhisho**:

1. Batilisha ugawaji uliopo
2. Subiri ucheleweshaji wa kubatilisha (bloku 720 mainnet/testnet, bloku 8 regtest)
3. Unda ugawaji mpya

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Sababu**: Anwani si P2WPKH bech32
- **Suluhisho**:
  - Tumia anwani zinazoanza na "pocx1q" (mainnet) au "tpocx1q" (testnet)
  - Zalisha anwani mpya ikiwa inahitajika: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Sababu**: Msongamano wa mempool ya mtandao au ada ni ndogo sana kwa upitishaji
- **Suluhisho**:
  - Tumia RPC ya `create_assignment` / `revoke_assignment` kwa `fee_rate` ya juu zaidi (ada ya kisanduku cha mazungumzo haibadiliki)
  - Subiri mempool isafishwe

#### "ASSIGNING - Assignment pending activation"

- **Sababu**: Ucheleweshaji wa uanzishaji bado haujapita
- **Suluhisho**:
  - Angalia hali: bloku zilizobaki hadi uanzishaji
  - Subiri kipindi cha ucheleweshaji kikamilike

#### "No coins available at the plot address"

- **Sababu**: Anwani ya plot haina UTXO zilizothibitishwa
- **Suluhisho**:

1. Tuma fedha kwa anwani ya plot
2. Subiri uthibitisho 1
3. Jaribu tena kuunda ugawaji

### Hatua za Utatuzi

1. **Angalia Hali ya Pochi**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Thibitisha Umiliki wa Anwani**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Angalia: "ismine": true, "solvable": true
   ```

3. **Angalia Hali ya Ugawaji**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Ona Miamala ya Hivi Karibuni**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Angalia Usawazishaji wa Nodi**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Thibitisha: blocks == headers (imesawazishwa kikamilifu)
   ```

---

## Mazoea Bora ya Usalama

### Usalama wa Anwani ya Plot

**Usimamizi wa Ufunguo**:
- Hifadhi funguo za kibinafsi za anwani ya plot kwa usalama
- Miamala ya ugawaji inathibitisha umiliki kupitia sahihi
- Mmiliki wa plot pekee anaweza kuunda/kubatilisha ugawaji

**Hifadhi Nakala**:
- Hifadhi nakala ya pochi mara kwa mara (`backupwallet`)
- Hifadhi wallet.dat mahali salama

### Ukabidhi wa Anwani ya Ufuaji

**Mfumo wa Usalama**:
- Anwani ya ufuaji inapokea zawadi za bloku
- Anwani ya ufuaji inaweza kusaini bloku (uchimbaji)
- Anwani ya ufuaji **haiwezi** kurekebisha au kubatilisha ugawaji
- Mmiliki wa plot anabaki na udhibiti kamili

**Matumizi**:
- **Ukabidhi wa Pochi ya Moto**: Ufunguo wa plot katika hifadhi baridi, ufunguo wa ufuaji katika pochi ya moto kwa uchimbaji
- **Uchimbaji wa Dimbwi**: Kabidhi kwa dimbwi, dumisha umiliki wa plot
- **Miundombinu Iliyoshirikiwa**: Wachimbaji wengi, anwani moja ya ufuaji

### Usawazishaji wa Muda wa Mtandao

**Umuhimu**:
- Makubaliano ya PoCX yanahitaji muda sahihi
- Mkengeuko wa saa >10s unasababisha onyo
- Mkengeuko wa saa >15s unazuia uchimbaji

**Suluhisho**:
- Dumisha saa ya mfumo ikiwa imesawazishwa na NTP
- Fuatilia: `bitcoin-cli getnetworkinfo` kwa maonyo ya mkengeuko wa muda
- Tumia seva za NTP za kuaminika

### Ucheleweshaji wa Ugawaji

**Ucheleweshaji wa Uanzishaji** (bloku 30 mainnet/testnet):
- Unazuia ugawaji upya wa haraka wakati wa fork za mnyororo
- Unaruhusu mtandao kufikia makubaliano
- Hauwezi kupitwa

**Ucheleweshaji wa Kubatilisha** (bloku 720 mainnet/testnet):
- Unatoa uthabiti kwa madimbwi ya uchimbaji
- Unazuia mashambulizi ya usumbufu ("griefing") dhidi ya ugawaji
- Anwani ya ufuaji inabaki hai wakati wa ucheleweshaji

### Usimbaji wa Pochi

**Wezesha Usimbaji**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Fungua kwa Miamala**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Mazoea Bora**:
- Tumia nywila imara (herufi 20+)
- Usihifadhi nywila katika maandishi wazi
- Funga pochi baada ya kuunda ugawaji, isipokuwa nodi hii inachimba peke yake: kusaini bloku kunahitaji pochi iwe imefunguliwa. Nodi inayochimba peke yake lazima ibaki imefunguliwa (`walletpassphrase "your_passphrase" <seconds>` yenye muda unaotosha kipindi chote cha uchimbaji); vinginevyo `submit_nonce` inashindwa kwa "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Marejeleo ya Msimbo

- **Kisanduku cha Mazungumzo cha Ugawaji wa Ufuaji**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Kuonyesha Miamala**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Kuchambua Miamala**: `src/qt/transactionrecord.cpp`
- **Muungano wa Pochi**: `src/pocx/assignments/transactions.cpp`
- **RPC za Ugawaji**: `src/pocx/rpc/assignments_wallet.cpp`
- **GUI Kuu**: `src/qt/bitcoingui.cpp`

---

## Marejeleo ya Msalaba

Sura zinazohusiana:
- [Sura ya 3: Makubaliano na Uchimbaji](3-consensus-and-mining.md) - Mchakato wa uchimbaji
- [Sura ya 4: Ugawaji wa Ufuaji](4-forging-assignments.md) - Muundo wa ugawaji
- [Sura ya 6: Vigezo vya Mtandao](6-network-parameters.md) - Thamani za ucheleweshaji wa ugawaji
- [Sura ya 7: Marejeleo ya RPC](7-rpc-reference.md) - Maelezo ya amri za RPC

---

[← Iliyotangulia: Marejeleo ya RPC](7-rpc-reference.md) | [Yaliyomo](index.md)
