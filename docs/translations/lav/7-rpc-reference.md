[← Iepriekšējā: Tīkla parametri](6-network-parameters.md) | [📘 Satura rādītājs](index.md) | [Nākamā: Maciņa ceļvedis →](8-wallet-guide.md)

---

# 7. nodaļa: RPC saskarnes atsauce

Pilnīga atsauce Bitcoin-PoCX RPC komandām, ieskaitot rakšanas RPC, piešķīrumu pārvaldību un modificētas blokķēdes RPC.

---

## Satura rādītājs

1. [Konfigurācija](#konfigurācija)
2. [PoCX rakšanas RPC](#pocx-rakšanas-rpc)
3. [Piešķīrumu RPC](#piešķīrumu-rpc)
4. [Modificētās blokķēdes RPC](#modificētās-blokķēdes-rpc)
5. [Atspējotās un ierobežotās RPC](#atspējotās-un-ierobežotās-rpc)
6. [Integrācijas piemēri](#integrācijas-piemēri)
7. [Kļūdu apstrāde](#kļūdu-apstrāde)

---

## Konfigurācija

### Rakšanas RPC

`get_mining_info` vienmēr ir pieejama, ja kompilēts ar `ENABLE_POCX=ON`; `submit_nonce` papildus nepieciešams būvējums ar maciņa atbalstu (`ENABLE_WALLET`). Nepieciešama standarta RPC autentifikācija. `submit_nonce` ierobežo tikai iesniegumu rinda (1000 ieraksti); ja rinda ir pilna, izsaukums beidzas ar kļūdu un racējam jāmēģina vēlreiz.

**Implementācija**: `src/pocx/rpc/mining.cpp`

---

## PoCX rakšanas RPC

### get_mining_info

**Kategorija**: mining

**Nepieciešams maciņš**: Nē

**Mērķis**: Atgriež pašreizējos rakšanas parametrus, kas nepieciešami ārējiem racējiem, lai skenētu plotfailus un aprēķinātu termiņus.

**Parametri**: Nav

**Atgriešanas vērtības**:
```jsonc
{
  "blocks": 12344,                           // skaitlisks, pašreizējais bloka augstums
  "currentblockweight": 4000,                // skaitlisks, neobligāts (pēdējais saliktais bloks)
  "currentblocktx": 0,                       // skaitlisks, neobligāts (pēdējais saliktais bloks)
  "pooledtx": 3,                             // skaitlisks, mempool darījumi
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // tīkla nosaukums
  "signet_challenge": "5121...",             // hex, tikai signet
  "generation_signature": "abc123...",       // hex, 64 simboli
  "base_target": 36650387592,                // skaitlisks
  "height": 12345,                           // skaitlisks, nākamā bloka augstums
  "block_hash": "def456...",                 // hex, pašreizējā ķēdes virsotne
  "target_quality": 18446744073709551615,    // uint64_max (visi risinājumi pieņemti)
  "minimum_compression_level": 1,            // skaitlisks
  "target_compression_level": 2,             // skaitlisks
  "warnings": []                             // virkņu masīvs (tīkla un blokķēdes brīdinājumi)
}
```

**Lauku apraksti**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Vispārīgi mezgla lauki, tāpat kā Bitcoin Core `getmininginfo`
- `generation_signature`: Deterministiska rakšanas entropija šim bloka augstumam
- `base_target`: Pašreizējā grūtība (augstāka = vieglāk)
- `height`: Bloka augstums, kuru racējiem jāmērķē
- `block_hash`: Pašreizējās ķēdes virsotnes (rokamā bloka vecākbloka) jaucējvērtība. Tā nemainīta jānodod atpakaļ `submit_nonce` izsaukumā; nesakritība tiek noraidīta kā novecojusi
- `target_quality`: Kvalitātes slieksnis (pašlaik uint64_max, nav filtrēšanas)
- `minimum_compression_level`: Minimālais pieņemtais mērogošanas līmenis
- `target_compression_level`: Ieteicamais mērogošanas līmenis

**Kļūdu kodi**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Mezgls importē vai pārindeksē blokus (netiek izmests parastas tīkla sinhronizācijas laikā)

**Piemērs**:
```bash
bitcoin-cli get_mining_info
```

**Implementācija**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategorija**: mining

**Nepieciešams maciņš**: Jā (privātajām atslēgām)

**Mērķis**: Iesniegt PoCX rakšanas risinājumu. Validē pierādījumu, ievieto rindā kalšanai pēc liektā termiņa un automātiski izveido bloku plānotajā laikā.

**Parametri**:
1. `block_hash` (virkne hex, obligāts) - Pašreizējās ķēdes virsotnes jaucējvērtība (`block_hash` no `get_mining_info`)
2. `height` (skaitlisks, obligāts) - Rokamā bloka augstums (`height` no `get_mining_info`)
3. `generation_signature` (virkne hex, obligāts) - Ģenerēšanas paraksts (64 simboli)
4. `base_target` (skaitlisks, obligāts) - Bāzes mērķis šim blokam
5. `account_id` (virkne hex, obligāts) - Konta ID (tieši 40 hex simboli = 20 baiti; adrese netiek pieņemta)
6. `seed` (virkne hex, obligāts) - Plota sēkla (64 hex simboli = 32 baiti)
7. `nonce` (skaitlisks, obligāts) - Rakšanas nonce
8. `compression` (skaitlisks, obligāts) - Plota mērogošanas līmenis; tam jābūt diapazonā `minimum_compression_level`..`target_compression_level` no `get_mining_info` (pašlaik 1-2)
9. `raw_quality` (skaitlisks, obligāts) - Racēja aprēķinātā kvalitāte (informatīva; mezgls to pārrēķina)
10. `coinbase_outputs` (masīvs, neobligāts) - Pūla izmaksu sadalījums `[{"address": "...", "amount_sat": n}, ...]`; atlikums (nesadalītā atlīdzība plus visas maksas) nonāk pie efektīvā parakstītāja. Ja izlaists = viena izvade efektīvajam parakstītājam

**Atgriešanas vērtības** (veiksme):
```jsonc
{
  "raw_quality": 120,       // neapstrādāta kvalitāte no pierādījuma validācijas
  "poc_time": 45            // liektais kalšanas laiks sekundēs
}
```

Nav `accepted` lauka. Noraidīšanas gadījumā RPC **ne**atgriež JSON objektu — tas met `JSONRPCError` (skatīt Kļūdu kodus zemāk).

**Validācijas soļi**:
1. **Formāta validācija** (ātra neveiksme):
   - Konta ID: tieši 40 hex simboli
   - Sēkla: tieši 64 hex simboli
2. **Konteksta validācija**:
   - Bloka jaucējvērtībai jāsakrīt ar pašreizējo virsotni
   - Augstumam jāsakrīt ar pašreizējo virsotni + 1
   - Ģenerēšanas parakstam jāsakrīt ar pašreizējo
   - Bāzes mērķim jāsakrīt ar pašreizējo
3. **Maciņa verifikācija**:
   - Noteikt efektīvo parakstītāju (pārbaudīt aktīvos piešķīrumus)
   - Verificēt, ka maciņam ir privātā atslēga efektīvajam parakstītājam
4. **Pierādījuma validācija** (dārga):
   - Validēt PoCX pierādījumu ar kompresijas robežām
   - Aprēķināt neapstrādātu kvalitāti
5. **Plānotāja iesniegšana**:
   - Ievietot nonci rindā kalšanai pēc liektā termiņa
   - Bloks tiks izveidots automātiski forge_time laikā

**Kļūdu kodi** (mesti kā `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Nederīgs formāts (account_id, seed), augstuma nesakritība (`"Invalid height: expected X, got Y"`), kompresijas līmenis ārpus [minimums, mērķis] vai nepareizi veidots `coinbase_outputs` ieraksts
- `RPC_VERIFY_REJECTED`: Bloka jaucējvērtības nesakritība, ģenerēšanas paraksta nesakritība, bāzes mērķa nesakritība vai pierādījuma validācija neizdevās
- `RPC_INVALID_ADDRESS_OR_KEY`: Nav privātās atslēgas efektīvajam parakstītājam vai nederīga adrese `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` ārpus diapazona `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Maciņš, kas tur efektīvā parakstītāja atslēgu, ir bloķēts (atbloķēt ar `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Iesniegumu rinda pilna
- `RPC_INTERNAL_ERROR`: Neizdevās inicializēt PoCX plānotāju

**Pierādījuma validācijas kļūdu kodi** (`error_code` ziņojumā `PoCX validation failed: ...`, ko satur `RPC_VERIFY_REJECTED` kļūda; `-2`, `-107` un `-108` rodas tikai bloku validācijā, nekad no `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Piemērs**:
```bash
bitcoin-cli submit_nonce \
  "blockhash..." \
  12345 \
  "gensig..." \
  18325193796 \
  "1234567890abcdef1234567890abcdef12345678" \
  "seed..." \
  999888777 \
  1 \
  123456789
```

**Piezīmes**:
- Iesniegšana ir asinhrona - RPC atgriežas nekavējoties, bloks tiek kalts vēlāk
- Time Bending aizkavē labus risinājumus, lai ļautu visam tīklam skenēt plotus
- Piešķīrumu sistēma: ja plots piešķirts, maciņam jābūt kalšanas adreses atslēgai
- Kompresijas robežas tiek dinamiski pielāgotas, balstoties uz bloka augstumu

**Implementācija**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Piešķīrumu RPC

### get_assignment

**Kategorija**: mining

**Nepieciešams maciņš**: Nē

**Mērķis**: Vaicāt kalšanas piešķīruma statusu plota adresei. Tikai lasīšana, nav nepieciešams maciņš.

**Parametri**:
1. `plot_address` (virkne, obligāts) - Plota adrese (bech32 P2WPKH formāts)
2. `height` (skaitlisks, neobligāts) - Bloka augstums vaicājumam (noklusējums: pašreizējā virsotne)

**Atgriešanas vērtības** (nav piešķīruma):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Atgriešanas vērtības** (aktīvs piešķīrums):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": false
}
```

**Atgriešanas vērtības** (atsaukšana procesā):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "REVOKING",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": true,
  "revocation_txid": "def456...",
  "revocation_height": 12300,
  "revocation_effective_height": 13020
}
```

**Atgriešanas vērtības** (gaidoša operācija mempool, pievienota jebkuram no iepriekšējiem):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": "",
  "pending": {
    "type": "assignment",
    "txid": "abc123...",
    "forging_address": "pocx1qforger..."
  }
}
```

`pending` parādās tikai tad, ja `height` nav norādīts un mempool satur neapstiprinātu piešķīrumu vai atsaukšanu šim plotam. `type` ir `"assignment"` vai `"revocation"`; `forging_address` ir tikai piešķīrumam. Visi pārējie lauki joprojām atspoguļo apstiprināto stāvokli.

**Piešķīrumu stāvokļi**:
- `UNASSIGNED`: Piešķīrums neeksistē
- `ASSIGNING`: Piešķīruma darījums apstiprināts, aktivizācijas aizkave procesā
- `ASSIGNED`: Piešķīrums aktīvs, kalšanas tiesības deleģētas
- `REVOKING`: Atsaukšanas darījums apstiprināts, joprojām aktīvs līdz aizkave iziet
- `REVOKED`: Atsaukšana pabeigta, kalšanas tiesības atgrieztas plota īpašniekam

**Kļūdu kodi**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Nederīga adrese vai nav P2WPKH (bech32)

**Piemērs**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementācija**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategorija**: wallet

**Nepieciešams maciņš**: Jā (jābūt ielādētam un atbloķētam)

**Mērķis**: Izveidot kalšanas piešķīruma darījumu, lai deleģētu kalšanas tiesības citai adresei (piem., rakšanas pūlam).

**Parametri**:
1. `plot_address` (virkne, obligāts) - Plota īpašnieka adrese (jāpieder privātā atslēga, P2WPKH bech32)
2. `forging_address` (virkne, obligāts) - Adrese, kurai piešķirt kalšanas tiesības (P2WPKH bech32)
3. `fee_rate` (skaitlisks, neobligāts) - Maksas likme BTCX/kvB (noklusējums: `0` → maciņa standarta minimālās maksas aprēķins; 10× minRelayFee noklusējums attiecas tikai uz Qt GUI dialogu, nevis šo RPC)

**Atgriešanas vērtības**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Prasības**:
- Maciņš ielādēts un atbloķēts
- Privātā atslēga plot_address maciņā
- Abām adresēm jābūt P2WPKH (bech32 formāts: pocx1q... mainnet, tpocx1q... testnet)
- Plota adresei jābūt apstiprinātiem UTXO (pierāda īpašumtiesības)
- Plotam jābūt UNASSIGNED vai REVOKED stāvoklī (ASSIGNING, ASSIGNED vai REVOKING plots tiek noraidīts; vispirms atsauciet piešķīrumu un nogaidiet atsaukšanas aizkavi)

**Darījuma struktūra**:
- Ievade: UTXO no plota adreses (pierāda īpašumtiesības)
- Izvade: OP_RETURN skripts (46 baiti) = `OP_RETURN` opkods + 1 baita push garums + 44 baitu datu lietderīgā krava (`POCX` marķieris 4 + plot_address 20 + forging_address 20)
- Izvade: Atlikums atgriezts maciņā

**Aktivizācija**:
- Piešķīrums kļūst ASSIGNING apstiprinājuma brīdī
- Kļūst ASSIGNED pēc `nForgingAssignmentDelay` blokiem
- Aizkave novērš ātru pārpiešķiršanu ķēdes sazarojumu laikā

**Kļūdu kodi**:
- `RPC_WALLET_NOT_FOUND`: Nav pieejams maciņš
- `RPC_WALLET_UNLOCK_NEEDED`: Maciņš šifrēts un bloķēts
- `RPC_WALLET_ERROR`: Darījuma izveide neizdevās (adrese nav P2WPKH, plota adresē nav monētu, nepietiekami līdzekļi, maksas novērtēšana, parakstīšana)
- `RPC_TRANSACTION_REJECTED`: Lokālais mempool noraidīja darījumu (piem., `plot-not-available-for-assignment`, `assignment-conflict`); maciņš to pamet (abandon), tāpēc plota monēta atkal ir tērējama

Ar `-walletbroadcast=0` darījums tiek tikai ierakstīts maciņā, netiek iesniegts, un mempool pārbaude netiek veikta.

**Piemērs**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementācija**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategorija**: wallet

**Nepieciešams maciņš**: Jā (jābūt ielādētam un atbloķētam)

**Mērķis**: Atsaukt esošu kalšanas piešķīrumu, atgriežot kalšanas tiesības plota īpašniekam.

**Parametri**:
1. `plot_address` (virkne, obligāts) - Plota adrese (jāpieder privātā atslēga, P2WPKH bech32)
2. `fee_rate` (skaitlisks, neobligāts) - Maksas likme BTCX/kvB (noklusējums: `0` → maciņa standarta minimālās maksas aprēķins; 10× minRelayFee noklusējums attiecas tikai uz Qt GUI dialogu, nevis šo RPC)

**Atgriešanas vērtības**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Prasības**:
- Maciņš ielādēts un atbloķēts
- Privātā atslēga plot_address maciņā
- Plota adresei jābūt P2WPKH (bech32 formāts)
- Plota adresei jābūt apstiprinātiem UTXO

**Darījuma struktūra**:
- Ievade: UTXO no plota adreses (pierāda īpašumtiesības)
- Izvade: OP_RETURN skripts (26 baiti) = `OP_RETURN` opkods + 1 baita push garums + 24 baitu datu lietderīgā krava (`XCOP` marķieris 4 + plot_address 20)
- Izvade: Atlikums atgriezts maciņā

**Efekts**:
- Stāvoklis pāriet uz REVOKING, tiklīdz atsaukšana ir apstiprināta (līdz tam `get_assignment` to rāda kā `pending`)
- Kalšanas adrese joprojām var kalt aizkaves periodā
- Kļūst REVOKED pēc `nForgingRevocationDelay` blokiem
- Plota īpašnieks var kalt pēc atsaukšanas stāšanās spēkā
- Var izveidot jaunu piešķīrumu pēc atsaukšanas pabeigšanas

**Kļūdu kodi**:
- `RPC_WALLET_NOT_FOUND`: Nav pieejams maciņš
- `RPC_WALLET_UNLOCK_NEEDED`: Maciņš šifrēts un bloķēts
- `RPC_WALLET_ERROR`: Darījuma izveide neizdevās (adrese nav P2WPKH, plota adresē nav monētu, nepietiekami līdzekļi, maksas novērtēšana, parakstīšana)
- `RPC_TRANSACTION_REJECTED`: Lokālais mempool noraidīja darījumu (piem., `cannot-revoke-inactive`, `revocation-conflict`); maciņš to pamet (abandon), tāpēc plota monēta atkal ir tērējama

Ar `-walletbroadcast=0` darījums tiek tikai ierakstīts maciņā, netiek iesniegts, un mempool pārbaude netiek veikta.

**Piemērs**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Piezīmes**:
- Atsaukt var tikai ASSIGNED plotu; jebkurā citā stāvoklī izsaukums beidzas ar kļūdu `RPC_TRANSACTION_REJECTED` un darījums tiek pamests
- Nevar atcelt atsaukšanu, kad iesniegta

**Implementācija**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Modificētās blokķēdes RPC

### getdifficulty

**PoCX modifikācijas**:
- **Aprēķins**: `reference_base_target / current_base_target`
- **Atsauce**: 1 TiB tīkla ietilpība (base_target = 36650387592)
- **Interpretācija**: Aptuvena tīkla krātuves ietilpība TiB
  - Piemērs: `1.0` = ~1 TiB
  - Piemērs: `1024.0` = ~1 PiB
- **Atšķirība no PoW**: Pārstāv ietilpību, nevis jaucējātrumu

**Piemērs**:
```bash
bitcoin-cli getdifficulty
# Atgriež: 2048.5 (tīkls ~2 PiB)
```

**Implementācija**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX pievienotie lauki**:
- `time_since_last_block` (skaitlisks) - Sekundes kopš iepriekšējā bloka (pievienots līdzās mediantime)
- `poc_time` (skaitlisks) - Liektais kalšanas laiks sekundēs
- `base_target` (skaitlisks) - PoCX grūtības bāzes mērķis
- `generation_signature` (virkne hex) - Ģenerēšanas paraksts
- `pocx_proof` (objekts):
  - `account_id` (virkne) - Plota konts kā bech32 adrese
  - `seed` (virkne hex) - Plota sēkla (32 baiti)
  - `nonce` (skaitlisks) - Rakšanas nonce
  - `compression` (skaitlisks) - Izmantotais mērogošanas līmenis
  - `quality` (skaitlisks) - Deklarētā kvalitātes vērtība
- `pubkey` (virkne hex) - Bloka parakstītāja publiskā atslēga (33 baiti)
- `signer_address` (virkne, neobligāts) - Bloka parakstītāja adrese (ir tikai tad, ja pubkey ir derīgs)
- `signature` (virkne hex) - Bloka paraksts (65 baiti)

**PoCX noņemtie lauki**:
- `nonce`, `bits`, `target` - Noņemti (PoW specifiski; `mediantime` ir saglabāts)

**Piemērs**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementācija**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX modifikācijas**: Tāpat kā getblockheader, plus pilni darījumu dati

**Piemērs**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # detalizēts ar darījumu detaļām
```

**Implementācija**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX pievienotie lauki**:
- `base_target` (skaitlisks) - Pašreizējais bāzes mērķis
- `generation_signature` (virkne hex) - Pašreizējais ģenerēšanas paraksts

**PoCX modificētie lauki**:
- `difficulty` - Izmanto PoCX aprēķinu (uz ietilpību balstīts)

**PoCX noņemtie lauki**:
- `bits`, `target` - Noņemti (PoW specifiski; `mediantime` ir saglabāts)

**Piemērs**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementācija**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX pievienotie lauki** (katram chainstate):
- `base_target` (skaitlisks) - PoCX grūtības bāzes mērķis
- `generation_signature` (virkne hex) - PoCX ģenerēšanas paraksts

**PoCX noņemtie lauki**:
- `bits`, `target` - Noņemti (PoW specifiski)

**Implementācija**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX pievienotie lauki**:
- `pocx_type` (virkne, neobligāts) - `assignment` vai `revocation`, ja darījums satur PoCX OP_RETURN marķieri; citādi lauka nav

**Implementācija**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX pievienotie lauki**:
- `generation_signature` (virkne hex) - Pūla rakšanai
- `base_target` (skaitlisks) - Pūla rakšanai

**PoCX noņemtie lauki**:
- `target` - Noņemts (aizstāts ar `base_target`)
- `noncerange` - Noņemts (PoW specifisks)
- `bits` - Noņemts (PoW specifisks)

**Piezīmes**:
- Joprojām ietver pilnus darījumu datus bloka konstrukcijai
- Izmanto pūla serveri koordinētai rakšanai

**Piemērs**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementācija**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX modifikācijas**:
- Ja iesniegtajam blokam nav paraksta, mezgls to uz vietas paraksta ar efektīvā parakstītāja maciņa atslēgu (maciņam, kurā ir šī atslēga, jābūt ielādētam un atbloķētam)
- Jau parakstīts bloks tiek apstrādāts bez izmaiņām
- Ja bloku nevar parakstīt, tiek mesta kļūda `RPC_INVALID_ADDRESS_OR_KEY`

**Implementācija**: `src/rpc/mining.cpp`

---

## Atspējotās un ierobežotās RPC

Šīs PoW specifiskās RPC PoCX režīmā ir atspējotas vai ierobežotas:

### getnetworkhashps
- **Iemesls**: Jaucējātrums nav piemērojams ietilpības pierādījumam
- **Alternatīva**: Izmantojiet `getdifficulty` tīkla ietilpības aptuvenam novērtējumam

### getmininginfo
- **Iemesls**: Atgriež PoW specifisko informāciju
- **Alternatīva**: Izmantojiet `get_mining_info` (PoCX specifiska)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Statuss**: Pieejamas kā slēptas komandas (`generatetoaddress`, `generatetodescriptor`, `generateblock` darbojas regtest testēšanai; `generate` ir aizstājējs, kas vienmēr atgriež `RPC_METHOD_NOT_FOUND`, tāpat kā Bitcoin Core)
- **Piezīme**: Regtest tīklā šīs komandas kaļ blokus ar deterministisku sintētisku pierādījumu, ko paraksta iebūvētais regtest konts; plotfaili un maciņš netiek izmantoti. Ja ir iestatīts mocktime (`-mocktime` / `setmocktime`), pulkstenis tiek pārbīdīts līdz kalšanas laikam; citādi izsaukums beidzas ar kļūdu "block not yet forgeable", līdz termiņš ir pagājis. Skatiet [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Produkcija**: Izmantojiet ārēju ploteri + racēju + `submit_nonce`

**Implementācija**: `src/rpc/mining.cpp`

---

## Integrācijas piemēri

### Ārējā racēju integrācija

**Pamata rakšanas cilpa**:
```python
import requests
import time

RPC_URL = "http://user:pass@localhost:8332"

def rpc_call(method, params=[]):
    payload = {
        "jsonrpc": "2.0",
        "id": "miner",
        "method": method,
        "params": params
    }
    response = requests.post(RPC_URL, json=payload).json()
    if response.get("error"):
        raise RuntimeError(f"{response['error']['code']}: {response['error']['message']}")
    return response["result"]

# Rakšanas cilpa
while True:
    # 1. Iegūt rakšanas parametrus
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Skenēt plotfailus (ārēja implementācija)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Iesniegt labāko risinājumu (noraidīšanas gadījumā rpc_call met RuntimeError)
    try:
        result = rpc_call("submit_nonce", [
            info["block_hash"],
            height,
            gen_sig,
            base_target,
            best_nonce["account_id"],
            best_nonce["seed"],
            best_nonce["nonce"],
            best_nonce["compression"],
            best_nonce["raw_quality"]
        ])
        print(f"Solution accepted! Quality: {result['raw_quality']}, "
              f"Forge time: {result['poc_time']}s")
    except RuntimeError as e:
        print(f"Rejected: {e}")

    # 4. Gaidīt nākamo bloku
    time.sleep(10)  # Aptaujas intervāls
```

---

### Pūla integrācijas modelis

**Pūla servera darbplūsma**:
1. Racēji izveido kalšanas piešķīrumus pūla adresei
2. Pūls darbina maciņu ar kalšanas adreses atslēgām
3. Pūls izsauc `get_mining_info` un izplata racējiem
4. Racēji iesniedz risinājumus caur pūlu (ne tieši ķēdei)
5. Pūls validē un izsauc `submit_nonce` ar pūla atslēgām
6. Pūls izplata atlīdzības saskaņā ar pūla politiku

**Piešķīrumu pārvaldība**:
```bash
# Racējs izveido piešķīrumu (no racēja maciņa)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Gaidīt aktivizāciju (30 bloki mainnet)

# Pūls pārbauda piešķīruma statusu
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pūls tagad var iesniegt nonces šim plotam
# (pūla maciņam jābūt pocx1qpool... privātajai atslēgai)
```

---

### Bloku pārlūka vaicājumi

**PoCX bloku datu vaicāšana**:
```bash
# Iegūt jaunāko bloku
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Iegūt bloka detaļas ar PoCX pierādījumu
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Iegūt PoCX specifiskos laukus
echo $BLOCK | jq '{
  height: .height,
  time_since_last: .time_since_last_block,
  poc_time: .poc_time,
  base_target: .base_target,
  generation_signature: .generation_signature,
  pocx_proof: .pocx_proof,
  signer_address: .signer_address,
  plot_address: .pocx_proof.account_id
}'
```

**Piešķīrumu darījumu noteikšana**:
```bash
# Skenēt darījumu OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Pārbaudīt piešķīruma marķieri (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Kļūdu apstrāde

### Biežākie kļūdu modeļi

**Augstuma nesakritība** (mests `RPC_INVALID_PARAMETER`, kods -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Risinājums**: Atkārtoti iegūt rakšanas info, ķēde ir pavirzījusies uz priekšu

**Ģenerēšanas paraksta nesakritība** (mests `RPC_VERIFY_REJECTED`, kods -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Risinājums**: Atkārtoti iegūt rakšanas info, jauns bloks ir pienācis

**Nav privātās atslēgas**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Risinājums**: Importēt atslēgu plota vai kalšanas adresei

**Piešķīruma aktivizācija gaida**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Risinājums**: Gaidīt, līdz aktivizācijas aizkave iziet

---

## Koda atsauces

- **Rakšanas RPC**: `src/pocx/rpc/mining.cpp`
- **Piešķīrumu RPC**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Blokķēdes RPC**: `src/rpc/blockchain.cpp`
- **Pierādījuma validācija**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Piešķīrumu stāvoklis**: `src/pocx/assignments/assignment_state.cpp`
- **Darījumu izveide**: `src/pocx/assignments/transactions.cpp`

---

## Savstarpējās atsauces

Saistītās nodaļas:
- [3. nodaļa: Konsensa un rakšanas process](3-consensus-and-mining.md) - Rakšanas procesa detaļas
- [4. nodaļa: Kalšanas piešķīrumi](4-forging-assignments.md) - Piešķīrumu sistēmas arhitektūra
- [6. nodaļa: Tīkla parametri](6-network-parameters.md) - Piešķīrumu aizkaves vērtības
- [8. nodaļa: Maciņa ceļvedis](8-wallet-guide.md) - GUI piešķīrumu pārvaldībai

---

[← Iepriekšējā: Tīkla parametri](6-network-parameters.md) | [📘 Satura rādītājs](index.md) | [Nākamā: Maciņa ceļvedis →](8-wallet-guide.md)
