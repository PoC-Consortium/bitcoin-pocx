[← Ankstesnis: Tinklo parametrai](6-network-parameters.md) | [📘 Turinys](index.md) | [Toliau: Piniginės vadovas →](8-wallet-guide.md)

---

# 7 skyrius: RPC sąsajos informacija

Išsami Bitcoin-PoCX RPC komandų informacija, įskaitant kasimo RPC, priskyrimo valdymą ir modifikuotas blockchain RPC.

---

## Turinys

1. [Konfigūracija](#konfigūracija)
2. [PoCX kasimo RPC](#pocx-kasimo-rpc)
3. [Priskyrimo RPC](#priskyrimo-rpc)
4. [Modifikuotos blockchain RPC](#modifikuotos-blockchain-rpc)
5. [Išjungtos ir apribotos RPC](#išjungtos-ir-apribotos-rpc)
6. [Integracijos pavyzdžiai](#integracijos-pavyzdžiai)
7. [Klaidų tvarkymas](#klaidų-tvarkymas)

---

## Konfigūracija

### Kasimo RPC

`get_mining_info` visada prieinama, kai kompiliuojama su `ENABLE_POCX=ON`; `submit_nonce` papildomai reikalauja kompiliacijos su piniginės palaikymu (`ENABLE_WALLET`). Reikalinga standartinė RPC autentifikacija. `submit_nonce` riboja tik pateikimo eilė (1000 įrašų); kai eilė pilna, iškvietimas nepavyksta ir kasėjas turėtų bandyti dar kartą.

**Įgyvendinimas**: `src/pocx/rpc/mining.cpp`

---

## PoCX kasimo RPC

### get_mining_info

**Kategorija**: kasimas

**Reikalauja piniginės**: Ne

**Paskirtis**: Grąžina dabartinius kasimo parametrus, reikalingus išoriniams kasėjams nuskaityti ploto failus ir skaičiuoti terminus.

**Parametrai**: Nėra

**Grąžinamos reikšmės**:
```jsonc
{
  "blocks": 12344,                           // skaitinis, dabartinis bloko aukštis
  "currentblockweight": 4000,                // skaitinis, neprivalomas (paskutinis surinktas blokas)
  "currentblocktx": 0,                       // skaitinis, neprivalomas (paskutinis surinktas blokas)
  "pooledtx": 3,                             // skaitinis, mempool transakcijos
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // tinklo pavadinimas
  "signet_challenge": "5121...",             // hex, tik signet
  "generation_signature": "abc123...",       // hex, 64 simboliai
  "base_target": 36650387592,                // skaitinis
  "height": 12345,                           // skaitinis, kito bloko aukštis
  "block_hash": "def456...",                 // hex, dabartinė grandinės viršūnė
  "target_quality": 18446744073709551615,    // uint64_max (visi sprendimai priimami)
  "minimum_compression_level": 1,            // skaitinis
  "target_compression_level": 2,             // skaitinis
  "warnings": []                             // eilučių masyvas (tinklo ir blockchain įspėjimai)
}
```

**Laukų aprašymai**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Bendrieji mazgo laukai, kaip Bitcoin Core `getmininginfo`
- `generation_signature`: Deterministinė kasimo entropija šiam bloko aukščiui
- `base_target`: Dabartinis sudėtingumas (didesnis = lengviau)
- `height`: Bloko aukštis, kurį kasėjai turėtų taikyti
- `block_hash`: Dabartinės grandinės viršūnės (kasamo bloko pirminio bloko) maiša. Turi būti nepakeista perduota atgal į `submit_nonce`; neatitikimas atmetamas kaip pasenęs
- `target_quality`: Kokybės riba (šiuo metu uint64_max, jokio filtravimo)
- `minimum_compression_level`: Minimalus priimamas mastelio lygis
- `target_compression_level`: Rekomenduojamas mastelio lygis

**Klaidų kodai**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Mazgas importuoja arba perindeksuoja blokus (įprasto tinklo sinchronizavimo metu ši klaida nekeliama)

**Pavyzdys**:
```bash
bitcoin-cli get_mining_info
```

**Įgyvendinimas**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategorija**: kasimas

**Reikalauja piniginės**: Taip (privatiems raktams)

**Paskirtis**: Pateikti PoCX kasimo sprendimą. Validuoja įrodymą, įdeda į eilę laiko lenktam kalimui ir automatiškai sukuria bloką numatytu laiku.

**Parametrai**:
1. `block_hash` (eilutė hex, privalomas) - Dabartinės grandinės viršūnės maiša (`block_hash` iš `get_mining_info`)
2. `height` (skaitinis, privalomas) - Kasamo bloko aukštis (`height` iš `get_mining_info`)
3. `generation_signature` (eilutė hex, privalomas) - Generavimo parašas (64 simboliai)
4. `base_target` (skaitinis, privalomas) - Šio bloko bazinis tikslas
5. `account_id` (eilutė hex, privalomas) - Paskyros ID (tiksliai 40 hex simbolių = 20 baitų; adresas nepriimamas)
6. `seed` (eilutė hex, privalomas) - Ploto sėkla (64 hex simboliai = 32 baitai)
7. `nonce` (skaitinis, privalomas) - Kasimo nonce
8. `compression` (skaitinis, privalomas) - Ploto mastelio lygis; turi patekti į intervalą `minimum_compression_level`..`target_compression_level` iš `get_mining_info` (šiuo metu 1-2)
9. `raw_quality` (skaitinis, privalomas) - Kasėjo apskaičiuota kokybė (informacinė; mazgas ją perskaičiuoja)
10. `coinbase_outputs` (masyvas, neprivalomas) - Baseino išmokų paskirstymas `[{"address": "...", "amount_sat": n}, ...]`; likutis (nepaskirstytas atlygis ir visi mokesčiai) atitenka efektyviajam pasirašytojui. Nenurodžius - viena išvestis efektyviajam pasirašytojui

**Grąžinamos reikšmės** (sėkmė):
```jsonc
{
  "raw_quality": 120,       // neapdorota kokybė iš įrodymo validacijos
  "poc_time": 45            // laiko lenktas kalimo laikas sekundėmis
}
```

Nėra `accepted` lauko. Atmetimo atveju RPC **negrąžina** JSON objekto — jis išmeta `JSONRPCError` (žr. Klaidų kodus žemiau).

**Validacijos žingsniai**:
1. **Formato validacija** (greitas atmetimas):
   - Paskyros ID: tiksliai 40 hex simbolių
   - Sėkla: tiksliai 64 hex simboliai
2. **Konteksto validacija**:
   - Bloko maiša turi atitikti dabartinę viršūnę
   - Aukštis turi atitikti dabartinę viršūnę + 1
   - Generavimo parašas turi atitikti dabartinį
   - Bazinis tikslas turi atitikti dabartinį
3. **Piniginės verifikacija**:
   - Nustatyti efektyvųjį pasirašytoją (patikrinti aktyvius priskyrimus)
   - Patikrinti, kad piniginė turi privatų raktą efektyviajam pasirašytojui
4. **Įrodymo validacija** (brangi):
   - Validuoti PoCX įrodymą su suspaudimo ribomis
   - Apskaičiuoti neapdorotą kokybę
5. **Planavimo pateikimas**:
   - Įdėti nonce į eilę laiko lenktam kalimui
   - Blokas bus sukurtas automatiškai forge_time metu

**Klaidų kodai** (išmetami kaip `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Neteisingas formatas (account_id, seed), aukščio neatitikimas (`"Invalid height: expected X, got Y"`), suspaudimo lygis už [minimumas, tikslas] ribų arba netinkamai suformuotas `coinbase_outputs` įrašas
- `RPC_VERIFY_REJECTED`: Bloko maišos neatitikimas, generavimo parašo neatitikimas, bazinio tikslo neatitikimas arba įrodymo validacija nepavyko
- `RPC_INVALID_ADDRESS_OR_KEY`: Nėra privataus rakto efektyviajam pasirašytojui arba neteisingas adresas `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` už leistinų ribų `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Piniginė, turinti efektyviojo pasirašytojo raktą, yra užrakinta (atrakinkite su `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Pateikimo eilė pilna
- `RPC_INTERNAL_ERROR`: Nepavyko inicializuoti PoCX planuotojo

**Įrodymo validacijos klaidų kodai** (`error_code` klaidos `RPC_VERIFY_REJECTED` pranešime `PoCX validation failed: ...`; `-2`, `-107` ir `-108` pasitaiko tik bloko validacijoje ir niekada negrąžinami iš `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Pavyzdys**:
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

**Pastabos**:
- Pateikimas yra asinchroninis - RPC grąžina iš karto, blokas kalamas vėliau
- Laiko lenkimas atideda gerus sprendimus, kad tinklas spėtų nuskaityti plotus
- Priskyrimo sistema: jei plotas priskirtas, piniginė turi turėti kalimo adreso raktą
- Suspaudimo ribos dinamiškai koreguojamos pagal bloko aukštį

**Įgyvendinimas**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Priskyrimo RPC

### get_assignment

**Kategorija**: kasimas

**Reikalauja piniginės**: Ne

**Paskirtis**: Užklausti kalimo priskyrimo būseną ploto adresui. Tik skaitymas, piniginė nereikalinga.

**Parametrai**:
1. `plot_address` (eilutė, privalomas) - Ploto adresas (bech32 P2WPKH formatas)
2. `height` (skaitinis, neprivalomas) - Bloko aukštis užklausai (numatytas: dabartinė viršūnė)

**Grąžinamos reikšmės** (nėra priskyrimo):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Grąžinamos reikšmės** (aktyvus priskyrimas):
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

**Grąžinamos reikšmės** (atšaukiamas):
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

**Grąžinamos reikšmės** (laukianti operacija mempool, pridedama prie bet kurio iš aukščiau pateiktų):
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

`pending` atsiranda tik tada, kai `height` nenurodytas ir mempool yra nepatvirtintas šio ploto priskyrimas arba atšaukimas. `type` yra `"assignment"` arba `"revocation"`; `forging_address` pateikiamas tik priskyrimui. Visi kiti laukai ir toliau rodo patvirtintą būseną.

**Priskyrimo būsenos**:
- `UNASSIGNED`: Nėra priskyrimo
- `ASSIGNING`: Priskyrimo tx patvirtinta, aktyvacijos atidėjimas vyksta
- `ASSIGNED`: Priskyrimas aktyvus, kalimo teisės deleguotos
- `REVOKING`: Atšaukimo tx patvirtinta, vis dar aktyvi kol praeina atidėjimas
- `REVOKED`: Atšaukimas užbaigtas, kalimo teisės grąžintos ploto savininkui

**Klaidų kodai**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Neteisingas adresas arba ne P2WPKH (bech32)

**Pavyzdys**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Įgyvendinimas**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategorija**: piniginė

**Reikalauja piniginės**: Taip (turi būti įkelta ir atrakinta)

**Paskirtis**: Sukurti kalimo priskyrimo transakciją deleguoti kalimo teises kitam adresui (pvz., kasimo baseinui).

**Parametrai**:
1. `plot_address` (eilutė, privalomas) - Ploto savininko adresas (turi turėti privatų raktą, P2WPKH bech32)
2. `forging_address` (eilutė, privalomas) - Adresas, kuriam priskirti kalimo teises (P2WPKH bech32)
3. `fee_rate` (skaitinis, neprivalomas) - Mokesčio tarifas BTCX/kvB (numatytas: `0` → piniginės standartinis minimalaus mokesčio įvertis; 10× minRelayFee numatytoji reikšmė taikoma tik Qt GUI dialogui, ne šiam RPC)

**Grąžinamos reikšmės**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Reikalavimai**:
- Piniginė įkelta ir atrakinta
- Privatus raktas plot_address piniginėje
- Abu adresai turi būti P2WPKH (bech32 formatas: pocx1q... pagrindinis tinklas, tpocx1q... testinis tinklas)
- Ploto adresas turi turėti patvirtintų UTXO (įrodo nuosavybę)
- Plotas turi būti UNASSIGNED arba REVOKED būsenos (ASSIGNING, ASSIGNED ar REVOKING būsenos plotas atmetamas; pirmiausia atšaukite priskyrimą ir palaukite, kol praeis atšaukimo atidėjimas)

**Transakcijos struktūra**:
- Įvestis: UTXO iš ploto adreso (įrodo nuosavybę)
- Išvestis: OP_RETURN scenarijus (46 baitai) = `OP_RETURN` opkodas + 1 baito stūmimo ilgis + 44 baitų duomenų naudingoji apkrova (`POCX` žymeklis 4 + plot_address 20 + forging_address 20)
- Išvestis: Grąža grąžinama į piniginę

**Aktyvacija**:
- Priskyrimas tampa ASSIGNING patvirtinimo metu
- Tampa ASSIGNED po `nForgingAssignmentDelay` blokų
- Atidėjimas apsaugo nuo greito perpriskyrimo grandinės šakų metu

**Klaidų kodai**:
- `RPC_WALLET_NOT_FOUND`: Nėra prieinamos piniginės
- `RPC_WALLET_UNLOCK_NEEDED`: Piniginė užšifruota ir užrakinta
- `RPC_WALLET_ERROR`: Transakcijos kūrimas nepavyko (ne P2WPKH adresas, nėra monetų ploto adrese, nepakanka lėšų, mokesčio įvertinimas, pasirašymas)
- `RPC_TRANSACTION_REJECTED`: Vietinis mempool atmetė transakciją (pvz., `plot-not-available-for-assignment`, `assignment-conflict`); piniginė jos atsisako, todėl ploto monetą vėl galima išleisti

Su `-walletbroadcast=0` transakcija tik įrašoma piniginėje, nepateikiama, ir mempool tikrinimas neatliekamas.

**Pavyzdys**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Įgyvendinimas**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategorija**: piniginė

**Reikalauja piniginės**: Taip (turi būti įkelta ir atrakinta)

**Paskirtis**: Atšaukti esamą kalimo priskyrimą, grąžinant kalimo teises ploto savininkui.

**Parametrai**:
1. `plot_address` (eilutė, privalomas) - Ploto adresas (turi turėti privatų raktą, P2WPKH bech32)
2. `fee_rate` (skaitinis, neprivalomas) - Mokesčio tarifas BTCX/kvB (numatytas: `0` → piniginės standartinis minimalaus mokesčio įvertis; 10× minRelayFee numatytoji reikšmė taikoma tik Qt GUI dialogui, ne šiam RPC)

**Grąžinamos reikšmės**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Reikalavimai**:
- Piniginė įkelta ir atrakinta
- Privatus raktas plot_address piniginėje
- Ploto adresas turi būti P2WPKH (bech32 formatas)
- Ploto adresas turi turėti patvirtintų UTXO

**Transakcijos struktūra**:
- Įvestis: UTXO iš ploto adreso (įrodo nuosavybę)
- Išvestis: OP_RETURN scenarijus (26 baitai) = `OP_RETURN` opkodas + 1 baito stūmimo ilgis + 24 baitų duomenų naudingoji apkrova (`XCOP` žymeklis 4 + plot_address 20)
- Išvestis: Grąža grąžinama į piniginę

**Poveikis**:
- Būsena pereina į REVOKING, kai atšaukimas patvirtinamas (iki tol `get_assignment` rodo jį kaip `pending`)
- Kalimo adresas vis dar gali kalti atidėjimo periodo metu
- Tampa REVOKED po `nForgingRevocationDelay` blokų
- Ploto savininkas gali kalti po atšaukimo įsigaliojimo
- Gali sukurti naują priskyrimą po atšaukimo užbaigimo

**Klaidų kodai**:
- `RPC_WALLET_NOT_FOUND`: Nėra prieinamos piniginės
- `RPC_WALLET_UNLOCK_NEEDED`: Piniginė užšifruota ir užrakinta
- `RPC_WALLET_ERROR`: Transakcijos kūrimas nepavyko (ne P2WPKH adresas, nėra monetų ploto adrese, nepakanka lėšų, mokesčio įvertinimas, pasirašymas)
- `RPC_TRANSACTION_REJECTED`: Vietinis mempool atmetė transakciją (pvz., `cannot-revoke-inactive`, `revocation-conflict`); piniginė jos atsisako, todėl ploto monetą vėl galima išleisti

Su `-walletbroadcast=0` transakcija tik įrašoma piniginėje, nepateikiama, ir mempool tikrinimas neatliekamas.

**Pavyzdys**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Pastabos**:
- Atšaukti galima tik ASSIGNED būsenos plotą; bet kurioje kitoje būsenoje iškvietimas baigiasi klaida `RPC_TRANSACTION_REJECTED`, o transakcijos atsisakoma
- Negalima atšaukti atšaukimo po pateikimo

**Įgyvendinimas**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Modifikuotos blockchain RPC

### getdifficulty

**PoCX modifikacijos**:
- **Skaičiavimas**: `reference_base_target / current_base_target`
- **Referencija**: 1 TiB tinklo talpa (base_target = 36650387592)
- **Interpretacija**: Įvertinta tinklo saugyklos talpa TiB
  - Pavyzdys: `1.0` = ~1 TiB
  - Pavyzdys: `1024.0` = ~1 PiB
- **Skirtumas nuo PoW**: Reprezentuoja talpą, ne maišos galią

**Pavyzdys**:
```bash
bitcoin-cli getdifficulty
# Grąžina: 2048.5 (tinklas ~2 PiB)
```

**Įgyvendinimas**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX pridėti laukai**:
- `time_since_last_block` (skaitinis) - Sekundės nuo ankstesnio bloko (pridėta šalia mediantime)
- `poc_time` (skaitinis) - Laiko lenktas kalimo laikas sekundėmis
- `base_target` (skaitinis) - PoCX sudėtingumo bazinis tikslas
- `generation_signature` (eilutė hex) - Generavimo parašas
- `pocx_proof` (objektas):
  - `account_id` (eilutė) - Ploto paskyra kaip bech32 adresas
  - `seed` (eilutė hex) - Ploto sėkla (32 baitai)
  - `nonce` (skaitinis) - Kasimo nonce
  - `compression` (skaitinis) - Naudojamas mastelio lygis
  - `quality` (skaitinis) - Deklaruota kokybės reikšmė
- `pubkey` (eilutė hex) - Bloko pasirašytojo viešasis raktas (33 baitai)
- `signer_address` (eilutė, neprivalomas) - Bloko pasirašytojo adresas (pateikiamas tik jei pubkey galiojantis)
- `signature` (eilutė hex) - Bloko parašas (65 baitai)

**PoCX pašalinti laukai**:
- `nonce`, `bits`, `target` - Pašalinta (PoW specifiniai; `mediantime` išlaikomas)

**Pavyzdys**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Įgyvendinimas**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX modifikacijos**: Tos pačios kaip getblockheader, plius pilni transakcijos duomenys

**Pavyzdys**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # išsamus su tx detalėmis
```

**Įgyvendinimas**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX pridėti laukai**:
- `base_target` (skaitinis) - Dabartinis bazinis tikslas
- `generation_signature` (eilutė hex) - Dabartinis generavimo parašas

**PoCX modifikuoti laukai**:
- `difficulty` - Naudoja PoCX skaičiavimą (talpos pagrįstas)

**PoCX pašalinti laukai**:
- `bits`, `target` - Pašalinta (PoW specifiniai; `mediantime` išlaikomas)

**Pavyzdys**:
```bash
bitcoin-cli getblockchaininfo
```

**Įgyvendinimas**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX pridėti laukai** (kiekvienam chainstate):
- `base_target` (skaitinis) - PoCX sudėtingumo bazinis tikslas
- `generation_signature` (eilutė hex) - PoCX generavimo parašas

**PoCX pašalinti laukai**:
- `bits`, `target` - Pašalinta (PoW specifiniai)

**Įgyvendinimas**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX pridėti laukai**:
- `pocx_type` (eilutė, neprivalomas) - `assignment` arba `revocation`, jei transakcija turi PoCX OP_RETURN žymeklį; kitu atveju lauko nėra

**Įgyvendinimas**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX pridėti laukai**:
- `generation_signature` (eilutė hex) - Baseino kasimui
- `base_target` (skaitinis) - Baseino kasimui

**PoCX pašalinti laukai**:
- `target` - Pašalinta (pakeista į `base_target`)
- `noncerange` - Pašalinta (PoW specifinis)
- `bits` - Pašalinta (PoW specifinis)

**Pastabos**:
- Vis dar apima pilnus transakcijos duomenis bloko konstrukcijai
- Naudojamas baseino serverių koordinuotam kasimui

**Pavyzdys**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Įgyvendinimas**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX modifikacijos**:
- Jei pateiktas blokas neturi parašo, mazgas jį pasirašo vietoje efektyviojo pasirašytojo piniginės raktu (piniginė, turinti šį raktą, turi būti įkelta ir atrakinta)
- Jau pasirašytas blokas apdorojamas toks, koks yra
- Jei bloko pasirašyti nepavyksta, išmetama `RPC_INVALID_ADDRESS_OR_KEY`

**Įgyvendinimas**: `src/rpc/mining.cpp`

---

## Išjungtos ir apribotos RPC

Šios PoW specifinės RPC PoCX režime yra išjungtos arba apribotos:

### getnetworkhashps
- **Priežastis**: Maišos greitis netaikomas Proof of Capacity
- **Alternatyva**: Naudokite `getdifficulty` tinklo talpos įvertinimui

### getmininginfo
- **Priežastis**: Grąžina PoW specifinę informaciją
- **Alternatyva**: Naudokite `get_mining_info` (PoCX specifinis)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Būsena**: Prieinamos kaip paslėptos komandos (`generatetoaddress`, `generatetodescriptor`, `generateblock` veikia regtest tinkle testavimui; `generate` yra tik stub, visada grąžinantis `RPC_METHOD_NOT_FOUND`, kaip ir Bitcoin Core)
- **Pastaba**: Regtest tinkle šios komandos kala blokus su deterministiniu sintetiniu įrodymu, pasirašytu integruotos regtest paskyros; nei ploto failai, nei piniginė nenaudojami. Kai nustatytas mocktime (`-mocktime` / `setmocktime`), laikrodis pastumiamas iki kalimo laiko; kitu atveju iškvietimas baigiasi klaida "block not yet forgeable", kol nepraėjo terminas. Žr. [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Gamybinė aplinka**: Naudokite išorinį ploterį + kasėją + `submit_nonce`

**Įgyvendinimas**: `src/rpc/mining.cpp`

---

## Integracijos pavyzdžiai

### Išorinio kasėjo integracija

**Bazinis kasimo ciklas**:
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

# Kasimo ciklas
while True:
    # 1. Gauti kasimo parametrus
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Nuskaityti ploto failus (išorinis įgyvendinimas)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Pateikti geriausią sprendimą (atmetus rpc_call išmeta RuntimeError)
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

    # 4. Laukti kito bloko
    time.sleep(10)  # Apklausos intervalas
```

---

### Baseino integracijos šablonas

**Baseino serverio darbo eiga**:
1. Kasėjai sukuria kalimo priskyrimus baseino adresui
2. Baseinas valdo piniginę su kalimo adreso raktais
3. Baseinas iškviečia `get_mining_info` ir platina kasėjams
4. Kasėjai pateikia sprendimus per baseiną (ne tiesiogiai į grandinę)
5. Baseinas validuoja ir iškviečia `submit_nonce` su baseino raktais
6. Baseinas paskirsto atlygius pagal baseino politiką

**Priskyrimo valdymas**:
```bash
# Kasėjas sukuria priskyrimą (iš kasėjo piniginės)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Laukti aktyvacijos (30 blokų pagrindiniame tinkle)

# Baseinas tikrina priskyrimo būseną
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Baseinas dabar gali pateikti nonce šiam plotui
# (baseino piniginė turi turėti pocx1qpool... privatų raktą)
```

---

### Blokų naršyklės užklausos

**PoCX bloko duomenų užklausa**:
```bash
# Gauti naujausią bloką
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Gauti bloko detales su PoCX įrodymu
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Išgauti PoCX specifinius laukus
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

**Priskyrimo transakcijų aptikimas**:
```bash
# Nuskaityti transakciją dėl OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Tikrinti priskyrimo žymeklį (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Klaidų tvarkymas

### Dažni klaidų šablonai

**Aukščio neatitikimas** (išmetamas `RPC_INVALID_PARAMETER`, kodas -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Sprendimas**: Pakartotinai gauti kasimo informaciją, grandinė pažengė

**Generavimo parašo neatitikimas** (išmetamas `RPC_VERIFY_REJECTED`, kodas -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Sprendimas**: Pakartotinai gauti kasimo informaciją, naujas blokas atėjo

**Nėra privataus rakto**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Sprendimas**: Importuoti raktą plotui arba kalimo adresui

**Priskyrimo aktyvacija laukia**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Sprendimas**: Laukti kol praeis aktyvacijos atidėjimas

---

## Kodo nuorodos

- **Kasimo RPC**: `src/pocx/rpc/mining.cpp`
- **Priskyrimo RPC**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Blockchain RPC**: `src/rpc/blockchain.cpp`
- **Įrodymo validacija**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Priskyrimo būsena**: `src/pocx/assignments/assignment_state.cpp`
- **Transakcijos kūrimas**: `src/pocx/assignments/transactions.cpp`

---

## Kryžminės nuorodos

Susiję skyriai:
- [3 skyrius: Konsensusas ir kasimas](3-consensus-and-mining.md) - Kasimo proceso detalės
- [4 skyrius: Kalimo priskyrimai](4-forging-assignments.md) - Priskyrimo sistemos architektūra
- [6 skyrius: Tinklo parametrai](6-network-parameters.md) - Priskyrimo atidėjimo reikšmės
- [8 skyrius: Piniginės vadovas](8-wallet-guide.md) - GUI priskyrimo valdymui

---

[← Ankstesnis: Tinklo parametrai](6-network-parameters.md) | [📘 Turinys](index.md) | [Toliau: Piniginės vadovas →](8-wallet-guide.md)
