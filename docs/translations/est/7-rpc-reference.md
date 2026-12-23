[← Eelmine: Võrguparameetrid](6-network-parameters.md) | [📘 Sisukord](index.md) | [Järgmine: Rahakoti juhend →](8-wallet-guide.md)

---

# Peatükk 7: RPC liidese viide

Täielik viide Bitcoin-PoCX RPC käskudele, sealhulgas kaevandamise RPC-d, määrangute haldamine ja muudetud plokiahela RPC-d.

---

## Sisukord

1. [Konfiguratsioon](#konfiguratsioon)
2. [PoCX kaevandamise RPC-d](#pocx-kaevandamise-rpc-d)
3. [Määrangute RPC-d](#määrangute-rpc-d)
4. [Muudetud plokiahela RPC-d](#muudetud-plokiahela-rpc-d)
5. [Keelatud ja piiratud RPC-d](#keelatud-ja-piiratud-rpc-d)
6. [Integratsiooni näited](#integratsiooni-näited)
7. [Vigade käsitlemine](#vigade-käsitlemine)

---

## Konfiguratsioon

### Kaevandamise RPC-d

`get_mining_info` on alati saadaval, kui kompileeritud valikuga `ENABLE_POCX=ON`; `submit_nonce` nõuab lisaks rahakoti toega ehitust (`ENABLE_WALLET`). Vajalik on standardne RPC autentimine. `submit_nonce` kutset piirab ainult esitamise järjekord (1000 kirjet); kui järjekord on täis, kutse ebaõnnestub ja kaevandaja peaks uuesti proovima.

**Implementatsioon**: `src/pocx/rpc/mining.cpp`

---

## PoCX kaevandamise RPC-d

### get_mining_info

**Kategooria**: mining

**Nõuab rahakotti**: Ei

**Eesmärk**: Tagastab praegused kaevandamisparameetrid, mida välised kaevandajad vajavad plotifailide skaneerimiseks ja tähtaegade arvutamiseks.

**Parameetrid**: Puuduvad

**Tagastatavad väärtused**:
```jsonc
{
  "blocks": 12344,                           // numbriline, praegune ploki kõrgus
  "currentblockweight": 4000,                // numbriline, valikuline (viimati koostatud plokk)
  "currentblocktx": 0,                       // numbriline, valikuline (viimati koostatud plokk)
  "pooledtx": 3,                             // numbriline, mempool'i tehingud
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // võrgu nimi
  "signet_challenge": "5121...",             // hex, ainult signet
  "generation_signature": "abc123...",       // hex, 64 tähemärki
  "base_target": 36650387592,                // numbriline
  "height": 12345,                           // numbriline, järgmise ploki kõrgus
  "block_hash": "def456...",                 // hex, praegune ahela tipp
  "target_quality": 18446744073709551615,    // uint64_max (kõik lahendused aktsepteeritakse)
  "minimum_compression_level": 1,            // numbriline
  "target_compression_level": 2,             // numbriline
  "warnings": []                             // stringide massiiv (võrgu ja plokiahela hoiatused)
}
```

**Väljade kirjeldused**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Üldised sõlme väljad nagu Bitcoin Core'i `getmininginfo` puhul
- `generation_signature`: Deterministiline kaevandamise entroopia selle ploki kõrguse jaoks
- `base_target`: Praegune raskus (kõrgem = lihtsam)
- `height`: Ploki kõrgus, mida kaevandajad peaksid sihtima
- `block_hash`: Praeguse ahela tipu räsi (kaevandatava ploki emaplokk). Tuleb muutmata kujul `submit_nonce` kutsele tagasi anda; mittevastavus lükatakse tagasi kui aegunud
- `target_quality`: Kvaliteedi lävi (praegu uint64_max, filtreerimist pole)
- `minimum_compression_level`: Minimaalne aktsepteeritav skaleerimistase
- `target_compression_level`: Soovitatav skaleerimistase

**Veakoodid**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Sõlm impordib või reindekseerib plokke (tavalise võrgusünkroniseerimise ajal seda viga ei teki)

**Näide**:
```bash
bitcoin-cli get_mining_info
```

**Implementatsioon**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategooria**: mining

**Nõuab rahakotti**: Jah (privaatvõtmete jaoks)

**Eesmärk**: Esita PoCX kaevandamise lahendus. Valideerib tõestuse, seab järjekorda ajapaindega sepistamiseks ja loob automaatselt ploki planeeritud ajal.

**Parameetrid**:
1. `block_hash` (string hex, nõutud) - Praeguse ahela tipu räsi (`block_hash` käsu `get_mining_info` vastusest)
2. `height` (numbriline, nõutud) - Kaevandatava ploki kõrgus (`height` käsu `get_mining_info` vastusest)
3. `generation_signature` (string hex, nõutud) - Genereerimisallkiri (64 tähemärki)
4. `base_target` (numbriline, nõutud) - Selle ploki baassihtmärk
5. `account_id` (string hex, nõutud) - Konto ID (täpselt 40 hex tähemärki = 20 baiti; aadressi ei aktsepteerita)
6. `seed` (string hex, nõutud) - Ploti seeme (64 hex tähemärki = 32 baiti)
7. `nonce` (numbriline, nõutud) - Kaevandamise nonce
8. `compression` (numbriline, nõutud) - Ploti skaleerimistase; peab jääma `get_mining_info` vastuse vahemikku `minimum_compression_level`..`target_compression_level` (praegu 1-2)
9. `raw_quality` (numbriline, nõutud) - Kaevandaja arvutatud kvaliteet (informatiivne; sõlm arvutab selle uuesti)
10. `coinbase_outputs` (massiiv, valikuline) - Basseini väljamaksete jaotus `[{"address": "...", "amount_sat": n}, ...]`; ülejääk (jaotamata tasu pluss kõik tehingutasud) läheb efektiivsele allkirjastajale. Ära jäetud = üks väljund efektiivsele allkirjastajale

**Tagastatavad väärtused** (õnnestumine):
```jsonc
{
  "raw_quality": 120,       // töötlemata kvaliteet tõestuse valideerimisest
  "poc_time": 45            // ajapaindega sepistamisaeg sekundites
}
```

`accepted` välja ei ole. Tagasilükkamisel RPC **ei** tagasta JSON objekti — see viskab `JSONRPCError` (vt allpool veakoode).

**Valideerimise sammud**:
1. **Vormingu valideerimine** (kiire ebaõnnestumine):
   - Konto ID: täpselt 40 hex tähemärki
   - Seed: täpselt 64 hex tähemärki
2. **Konteksti valideerimine**:
   - Ploki räsi peab vastama praegusele tipule
   - Kõrgus peab vastama praegusele tipule + 1
   - Genereerimisallkiri peab vastama praegusele
   - Baassihtmärk peab vastama praegusele
3. **Rahakoti verifitseerimine**:
   - Määra efektiivne allkirjastaja (kontrolli aktiivseid määranguid)
   - Verifitseeri, et rahakotis on privaatvõti efektiivse allkirjastaja jaoks
4. **Tõestuse valideerimine** (kulukas):
   - Valideeri PoCX tõestus kompressiooni piiridega
   - Arvuta töötlemata kvaliteet
5. **Planeerijale esitamine**:
   - Sea nonce järjekorda ajapaindega sepistamiseks
   - Plokk luuakse automaatselt forge_time'il

**Veakoodid** (visatakse kui `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Kehtetu vorming (account_id, seed), kõrguse mittevastavus (`"Invalid height: expected X, got Y"`), kompressioonitase väljaspool vahemikku [miinimum, sihtmärk] või vigane `coinbase_outputs` kirje
- `RPC_VERIFY_REJECTED`: Ploki räsi mittevastavus, genereerimisallkirja mittevastavus, baassihtmärgi mittevastavus või tõestuse valideerimine ebaõnnestus
- `RPC_INVALID_ADDRESS_OR_KEY`: Pole privaatvõtit efektiivse allkirjastaja jaoks või kehtetu aadress `coinbase_outputs`-is
- `RPC_TYPE_ERROR`: `amount_sat` on `coinbase_outputs`-is lubatud vahemikust väljas
- `RPC_WALLET_UNLOCK_NEEDED`: Rahakott, mis hoiab efektiivse allkirjastaja võtit, on lukus (ava lukk käsuga `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Esitamise järjekord täis
- `RPC_INTERNAL_ERROR`: PoCX planeerija initsialiseerimine ebaõnnestus

**Tõestuse valideerimise veakoodid** (`error_code` vea `RPC_VERIFY_REJECTED` teates `PoCX validation failed: ...`; `-2`, `-107` ja `-108` esinevad ainult ploki valideerimisel, mitte kunagi `submit_nonce` kutses):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Näide**:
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

**Märkused**:
- Esitamine on asünkroonne - RPC tagastab kohe, plokk sepistatakse hiljem
- Ajapaine viivitab häid lahendusi, et võimaldada kogu võrgus plottide skaneerimist
- Määrangute süsteem: kui plott on määratud, peab rahakotis olema sepistamisaadressi võti
- Kompressiooni piirid kohandatakse dünaamiliselt ploki kõrguse põhjal

**Implementatsioon**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Määrangute RPC-d

### get_assignment

**Kategooria**: mining

**Nõuab rahakotti**: Ei

**Eesmärk**: Päri sepistamismäärangu staatust plotiaadressi jaoks. Ainult lugemiseks, rahakotti pole vaja.

**Parameetrid**:
1. `plot_address` (string, nõutud) - Plotiaadress (bech32 P2WPKH vorming)
2. `height` (numbriline, valikuline) - Ploki kõrgus päringute tegemiseks (vaikimisi: praegune tipp)

**Tagastatavad väärtused** (määrangut pole):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Tagastatavad väärtused** (aktiivne määrang):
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

**Tagastatavad väärtused** (tühistamisel):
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

**Tagastatavad väärtused** (ootel operatsioon mempool'is, lisatakse mis tahes ülaltoodule):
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

`pending` ilmub ainult siis, kui `height` pole antud ja mempool'is on ploti jaoks kinnitamata määrang või tühistamine. `type` on `"assignment"` või `"revocation"`; `forging_address` on olemas ainult määrangu puhul. Kõik muud väljad kajastavad endiselt kinnitatud vaadet.

**Määrangute olekud**:
- `UNASSIGNED`: Määrangut pole
- `ASSIGNING`: Määrangu tx kinnitatud, aktiveerimise viivitus käib
- `ASSIGNED`: Määrang aktiivne, sepistamisõigused delegeeritud
- `REVOKING`: Tühistamise tx kinnitatud, endiselt aktiivne kuni viivitus möödub
- `REVOKED`: Tühistamine lõppenud, sepistamisõigused tagastatud plotiomanikule

**Veakoodid**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Kehtetu aadress või mitte P2WPKH (bech32)

**Näide**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementatsioon**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategooria**: wallet

**Nõuab rahakotti**: Jah (peab olema laetud ja lukustamata)

**Eesmärk**: Loo sepistamismäärangu tehing, et delegeerida sepistamisõigused teisele aadressile (nt kaevandamisbasseinile).

**Parameetrid**:
1. `plot_address` (string, nõutud) - Plotiomaniku aadress (peab omama privaatvõtit, P2WPKH bech32)
2. `forging_address` (string, nõutud) - Aadress, millele sepistamisõigused määrata (P2WPKH bech32)
3. `fee_rate` (numbriline, valikuline) - Tasumäär BTCX/kvB (vaikimisi: `0` → rahakoti standardne miinimumtasu hinnang; 10× minRelayFee vaikeväärtus kehtib ainult Qt GUI dialoogile, mitte sellele RPC-le)

**Tagastatavad väärtused**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Nõuded**:
- Rahakott laetud ja lukustamata
- Privaatvõti plot_address jaoks rahakotis
- Mõlemad aadressid peavad olema P2WPKH (bech32 vorming: pocx1q... mainnet, tpocx1q... testnet)
- Plotiaadressil peavad olema kinnitatud UTXO-d (tõestab omandi)
- Plott peab olema olekus UNASSIGNED või REVOKED (olekus ASSIGNING, ASSIGNED või REVOKING plott lükatakse tagasi; tühista esmalt ja oota ära tühistamise viivitus)

**Tehingu struktuur**:
- Sisend: UTXO plotiaadressilt (tõestab omandi)
- Väljund: OP_RETURN skript (46 baiti) = `OP_RETURN` opkood + 1-baidine push-pikkus + 44-baidine andmesisu (`POCX` marker 4 + plot_address 20 + forging_address 20)
- Väljund: Vahetus tagastatud rahakotti

**Aktiveerimine**:
- Määrang saab ASSIGNING oleku kinnitamisel
- Saab ASSIGNED oleku pärast `nForgingAssignmentDelay` plokki
- Viivitus takistab kiiret ümberseadistamist ahela hargnemisel

**Veakoodid**:
- `RPC_WALLET_NOT_FOUND`: Rahakott pole saadaval
- `RPC_WALLET_UNLOCK_NEEDED`: Rahakott krüpteeritud ja lukustatud
- `RPC_WALLET_ERROR`: Tehingu loomine ebaõnnestus (mitte-P2WPKH aadress, plotiaadressil pole münte, ebapiisavad vahendid, tasu hindamine, allkirjastamine)
- `RPC_TRANSACTION_REJECTED`: Lokaalne mempool lükkas tehingu tagasi (nt `plot-not-available-for-assignment`, `assignment-conflict`); rahakott hülgab selle, nii et ploti münt on taas kulutatav

Valikuga `-walletbroadcast=0` salvestatakse tehing ainult rahakotti, seda ei esitata ja mempool'i kontrolli ei tehta.

**Näide**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementatsioon**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategooria**: wallet

**Nõuab rahakotti**: Jah (peab olema laetud ja lukustamata)

**Eesmärk**: Tühista olemasolev sepistamismäärang, tagastades sepistamisõigused plotiomanikule.

**Parameetrid**:
1. `plot_address` (string, nõutud) - Plotiaadress (peab omama privaatvõtit, P2WPKH bech32)
2. `fee_rate` (numbriline, valikuline) - Tasumäär BTCX/kvB (vaikimisi: `0` → rahakoti standardne miinimumtasu hinnang; 10× minRelayFee vaikeväärtus kehtib ainult Qt GUI dialoogile, mitte sellele RPC-le)

**Tagastatavad väärtused**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Nõuded**:
- Rahakott laetud ja lukustamata
- Privaatvõti plot_address jaoks rahakotis
- Plotiaadress peab olema P2WPKH (bech32 vorming)
- Plotiaadressil peavad olema kinnitatud UTXO-d

**Tehingu struktuur**:
- Sisend: UTXO plotiaadressilt (tõestab omandi)
- Väljund: OP_RETURN skript (26 baiti) = `OP_RETURN` opkood + 1-baidine push-pikkus + 24-baidine andmesisu (`XCOP` marker 4 + plot_address 20)
- Väljund: Vahetus tagastatud rahakotti

**Tulemus**:
- Olek läheb üle REVOKING-ks, kui tühistamine kinnitatakse (seni näitab `get_assignment` seda kui `pending`)
- Sepistamisaadress saab endiselt sepistada viivitusperioodi jooksul
- Saab REVOKED oleku pärast `nForgingRevocationDelay` plokki
- Plotiomanik saab sepistada pärast tühistamise jõustumist
- Saab luua uue määrangu pärast tühistamise lõppu

**Veakoodid**:
- `RPC_WALLET_NOT_FOUND`: Rahakott pole saadaval
- `RPC_WALLET_UNLOCK_NEEDED`: Rahakott krüpteeritud ja lukustatud
- `RPC_WALLET_ERROR`: Tehingu loomine ebaõnnestus (mitte-P2WPKH aadress, plotiaadressil pole münte, ebapiisavad vahendid, tasu hindamine, allkirjastamine)
- `RPC_TRANSACTION_REJECTED`: Lokaalne mempool lükkas tehingu tagasi (nt `cannot-revoke-inactive`, `revocation-conflict`); rahakott hülgab selle, nii et ploti münt on taas kulutatav

Valikuga `-walletbroadcast=0` salvestatakse tehing ainult rahakotti, seda ei esitata ja mempool'i kontrolli ei tehta.

**Näide**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Märkused**:
- Tühistada saab ainult ASSIGNED olekus plotti; mis tahes muus olekus ebaõnnestub kutse veaga `RPC_TRANSACTION_REJECTED` ja tehing hüljatakse
- Tühistamist ei saa pärast esitamist enam tühistada

**Implementatsioon**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Muudetud plokiahela RPC-d

### getdifficulty

**PoCX modifikatsioonid**:
- **Arvutamine**: `reference_base_target / current_base_target`
- **Viide**: 1 TiB võrgu maht (base_target = 36650387592)
- **Tõlgendus**: Hinnanguline võrgu hoiustusmaht TiB-s
  - Näide: `1.0` = ~1 TiB
  - Näide: `1024.0` = ~1 PiB
- **Erinevus PoW-st**: Esindab mahtu, mitte räsivõimsust

**Näide**:
```bash
bitcoin-cli getdifficulty
# Tagastab: 2048.5 (võrk ~2 PiB)
```

**Implementatsioon**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX lisatud väljad**:
- `time_since_last_block` (numbriline) - Sekundeid eelmisest plokist (lisatud mediantime kõrvale)
- `poc_time` (numbriline) - Ajapaindega sepistamisaeg sekundites
- `base_target` (numbriline) - PoCX raskuse baassihtmärk
- `generation_signature` (string hex) - Genereerimisallkiri
- `pocx_proof` (objekt):
  - `account_id` (string) - Ploti konto bech32-aadressina
  - `seed` (string hex) - Ploti seeme (32 baiti)
  - `nonce` (numbriline) - Kaevandamise nonce
  - `compression` (numbriline) - Kasutatud skaleerimistase
  - `quality` (numbriline) - Väidetud kvaliteediväärtus
- `pubkey` (string hex) - Ploki allkirjastaja avalik võti (33 baiti)
- `signer_address` (string, valikuline) - Ploki allkirjastaja aadress (olemas ainult siis, kui pubkey on kehtiv)
- `signature` (string hex) - Ploki allkiri (65 baiti)

**PoCX eemaldatud väljad**:
- `nonce`, `bits`, `target` - Eemaldatud (PoW-spetsiifilised; `mediantime` säilib)

**Näide**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementatsioon**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX modifikatsioonid**: Sama mis getblockheader, pluss täielikud tehinguandmed

**Näide**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # sõnakas tx detailidega
```

**Implementatsioon**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX lisatud väljad**:
- `base_target` (numbriline) - Praegune baassihtmärk
- `generation_signature` (string hex) - Praegune genereerimisallkiri

**PoCX muudetud väljad**:
- `difficulty` - Kasutab PoCX arvutamist (mahupõhine)

**PoCX eemaldatud väljad**:
- `bits`, `target` - Eemaldatud (PoW-spetsiifilised; `mediantime` säilib)

**Näide**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementatsioon**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX lisatud väljad** (chainstate'i kohta):
- `base_target` (numbriline) - PoCX raskuse baassihtmärk
- `generation_signature` (string hex) - PoCX genereerimisallkiri

**PoCX eemaldatud väljad**:
- `bits`, `target` - Eemaldatud (PoW-spetsiifilised)

**Implementatsioon**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX lisatud väljad**:
- `pocx_type` (string, valikuline) - `assignment` või `revocation`, kui tehing kannab PoCX OP_RETURN markerit; muidu puudub

**Implementatsioon**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX lisatud väljad**:
- `generation_signature` (string hex) - Basseinikaevandamiseks
- `base_target` (numbriline) - Basseinikaevandamiseks

**PoCX eemaldatud väljad**:
- `target` - Eemaldatud (asendatud väljaga `base_target`)
- `noncerange` - Eemaldatud (PoW-spetsiifiline)
- `bits` - Eemaldatud (PoW-spetsiifiline)

**Märkused**:
- Sisaldab endiselt täielikke tehinguandmeid ploki ehitamiseks
- Kasutatakse basseiniserverite poolt koordineeritud kaevandamiseks

**Näide**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementatsioon**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX modifikatsioonid**:
- Kui esitatud plokil pole allkirja, allkirjastab sõlm selle kohapeal efektiivse allkirjastaja rahakotivõtmega (seda võtit hoidev rahakott peab olema laaditud ja lukust lahti)
- Juba allkirjastatud plokki töödeldakse muutmata kujul
- Kui plokki ei saa allkirjastada, visatakse `RPC_INVALID_ADDRESS_OR_KEY`

**Implementatsioon**: `src/rpc/mining.cpp`

---

## Keelatud ja piiratud RPC-d

Järgmised PoW-spetsiifilised RPC-d on PoCX režiimis keelatud või piiratud:

### getnetworkhashps
- **Põhjus**: Räsimäär ei ole mahtutõestusele kohaldatav
- **Alternatiiv**: Kasuta `getdifficulty` võrgu mahu hinnangu saamiseks

### getmininginfo
- **Põhjus**: Tagastab PoW-spetsiifilist informatsiooni
- **Alternatiiv**: Kasuta `get_mining_info` (PoCX-spetsiifiline)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Staatus**: Saadaval peidetud käskudena (`generatetoaddress`, `generatetodescriptor`, `generateblock` toimivad regtestis testimiseks; `generate` on tühimeetod (stub), mis tagastab alati `RPC_METHOD_NOT_FOUND`, nagu Bitcoin Core'is)
- **Märkus**: Regtestis sepistavad need käsud plokke deterministliku sünteetilise tõestusega, mille allkirjastab sisseehitatud regtesti konto; plotifaile ega rahakotti ei kasutata. Kui mocktime on seatud (`-mocktime` / `setmocktime`), nihutatakse kell sepistamisajani; muidu ebaõnnestub kutse veaga "block not yet forgeable", kuni tähtaeg on möödunud. Vaata [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Tootmises**: Kasuta välist plotterit + kaevandajat + `submit_nonce`

**Implementatsioon**: `src/rpc/mining.cpp`

---

## Integratsiooni näited

### Välise kaevandaja integratsioon

**Põhiline kaevandamistsükkel**:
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

# Kaevandamistsükkel
while True:
    # 1. Hangi kaevandamisparameetrid
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Skaneeri plotifaile (väline implementatsioon)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Esita parim lahendus (rpc_call viskab tagasilükkamisel RuntimeError)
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

    # 4. Oota järgmist plokki
    time.sleep(10)  # Pollimise intervall
```

---

### Basseini integratsiooni muster

**Basseiniserveri töövoog**:
1. Kaevandajad loovad sepistamismäärangud basseini aadressile
2. Bassein käitab rahakotti sepistamisaadressi võtmetega
3. Bassein kutsub `get_mining_info` ja jagab kaevandajatele
4. Kaevandajad esitavad lahendused läbi basseini (mitte otse ahelale)
5. Bassein valideerib ja kutsub `submit_nonce` basseini võtmetega
6. Bassein jagab tasud vastavalt basseini poliitikale

**Määrangute haldamine**:
```bash
# Kaevandaja loob määrangu (kaevandaja rahakotist)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Oota aktiveerimist (30 plokki mainnet)

# Bassein kontrollib määrangu staatust
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Bassein saab nüüd esitada nonce'e selle ploti eest
# (basseini rahakotis peab olema pocx1qpool... privaatvõti)
```

---

### Plokiuurija päringud

**PoCX ploki andmete pärimine**:
```bash
# Hangi viimane plokk
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Hangi ploki detailid koos PoCX tõestusega
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Ekstrakteeri PoCX-spetsiifilised väljad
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

**Määrangu tehingute tuvastamine**:
```bash
# Skaneeri tehingut OP_RETURN jaoks
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Kontrolli määrangu markerit (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Vigade käsitlemine

### Levinud veamustrid

**Kõrguse mittevastavus** (visatakse `RPC_INVALID_PARAMETER`, kood -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Lahendus**: Hangi kaevandamisteave uuesti, ahel liikus edasi

**Genereerimisallkirja mittevastavus** (visatakse `RPC_VERIFY_REJECTED`, kood -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Lahendus**: Hangi kaevandamisteave uuesti, uus plokk saabus

**Privaatvõtit pole**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Lahendus**: Impordi võti ploti või sepistamisaadressi jaoks

**Määrangu aktiveerimine ootel**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Lahendus**: Oota, kuni aktiveerimise viivitus möödub

---

## Koodi viited

- **Kaevandamise RPC-d**: `src/pocx/rpc/mining.cpp`
- **Määrangute RPC-d**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Plokiahela RPC-d**: `src/rpc/blockchain.cpp`
- **Tõestuse valideerimine**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Määrangu olek**: `src/pocx/assignments/assignment_state.cpp`
- **Tehingu loomine**: `src/pocx/assignments/transactions.cpp`

---

## Ristviited

Seotud peatükid:
- [Peatükk 3: Konsensus ja kaevandamine](3-consensus-and-mining.md) - Kaevandamisprotsessi detailid
- [Peatükk 4: Sepistamismäärangud](4-forging-assignments.md) - Määrangute süsteemi arhitektuur
- [Peatükk 6: Võrguparameetrid](6-network-parameters.md) - Määrangute viivituse väärtused
- [Peatükk 8: Rahakoti juhend](8-wallet-guide.md) - GUI määrangute haldamiseks

---

[← Eelmine: Võrguparameetrid](6-network-parameters.md) | [📘 Sisukord](index.md) | [Järgmine: Rahakoti juhend →](8-wallet-guide.md)
