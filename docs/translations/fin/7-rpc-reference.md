[← Edellinen: Verkkoparametrit](6-network-parameters.md) | [📘 Sisällysluettelo](index.md) | [Seuraava: Lompakko-opas →](8-wallet-guide.md)

---

# Luku 7: RPC-rajapintaviite

Täydellinen viite Bitcoin-PoCX:n RPC-komennoille, mukaan lukien louhinnan RPC:t, delegointien hallinta ja muokatut lohkoketju-RPC:t.

---

## Sisällysluettelo

1. [Konfiguraatio](#konfiguraatio)
2. [PoCX-louhinnan RPC:t](#pocx-louhinnan-rpct)
3. [Delegointi-RPC:t](#delegointi-rpct)
4. [Muokatut lohkoketju-RPC:t](#muokatut-lohkoketju-rpct)
5. [Käytöstä poistetut ja rajoitetut RPC:t](#käytöstä-poistetut-ja-rajoitetut-rpct)
6. [Integraatioesimerkit](#integraatioesimerkit)
7. [Virheiden käsittely](#virheiden-käsittely)

---

## Konfiguraatio

### Louhinnan RPC:t

`get_mining_info` on aina käytettävissä, kun ohjelma on käännetty asetuksella `ENABLE_POCX=ON`; `submit_nonce` vaatii lisäksi lompakkotuella käännetyn version (`ENABLE_WALLET`). Vakiomuotoinen RPC-autentikointi vaaditaan. `submit_nonce`-kutsua rajoittaa vain lähetysjono (1000 merkintää); kun jono on täynnä, kutsu epäonnistuu ja louhijan tulee yrittää uudelleen.

**Toteutus**: `src/pocx/rpc/mining.cpp`

---

## PoCX-louhinnan RPC:t

### get_mining_info

**Kategoria**: mining

**Vaatii lompakon**: Ei

**Tarkoitus**: Palauttaa nykyiset louhintaparametrit, joita ulkoiset louhijat tarvitsevat plottitiedostojen skannaamiseen ja deadlinejen laskemiseen.

**Parametrit**: Ei mitään

**Palautusarvot**:
```jsonc
{
  "blocks": 12344,                           // numeerinen, nykyinen lohkokorkeus
  "currentblockweight": 4000,                // numeerinen, valinnainen (viimeksi koottu lohko)
  "currentblocktx": 0,                       // numeerinen, valinnainen (viimeksi koottu lohko)
  "pooledtx": 3,                             // numeerinen, mempoolin transaktiot
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // verkon nimi
  "signet_challenge": "5121...",             // hex, vain signet
  "generation_signature": "abc123...",       // hex, 64 merkkiä
  "base_target": 36650387592,                // numeerinen
  "height": 12345,                           // numeerinen, seuraavan lohkon korkeus
  "block_hash": "def456...",                 // hex, ketjun nykyinen kärki
  "target_quality": 18446744073709551615,    // uint64_max (kaikki ratkaisut hyväksytään)
  "minimum_compression_level": 1,            // numeerinen
  "target_compression_level": 2,             // numeerinen
  "warnings": []                             // merkkijonotaulukko (verkon ja lohkoketjun varoitukset)
}
```

**Kenttien kuvaukset**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Yleiset solmukentät, kuten Bitcoin Coren `getmininginfo`-komennossa
- `generation_signature`: Deterministinen louhinnan entropia tälle lohkokorkeudelle
- `base_target`: Nykyinen vaikeus (korkeampi = helpompi)
- `height`: Lohkon korkeus johon louhijoiden tulisi tähdätä
- `block_hash`: Ketjun nykyisen kärjen tiiviste (louhittavan lohkon edeltäjä). Palautettava muuttumattomana `submit_nonce`-kutsussa; poikkeava arvo hylätään vanhentuneena
- `target_quality`: Laatukynnys (tällä hetkellä uint64_max, ei suodatusta)
- `minimum_compression_level`: Pienin hyväksytty skaalaustaso
- `target_compression_level`: Suositeltu skaalaustaso

**Virhekoodit**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Solmu tuo tai uudelleenindeksoi lohkoja (ei nosteta tavallisen verkkosynkronoinnin aikana)

**Esimerkki**:
```bash
bitcoin-cli get_mining_info
```

**Toteutus**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategoria**: mining

**Vaatii lompakon**: Kyllä (yksityisiä avaimia varten)

**Tarkoitus**: Lähetä PoCX-louhintaratkaisu. Validoi todisteen, jonottaa aikataivutettua forgingia varten ja luo automaattisesti lohkon ajoitettuna aikana.

**Parametrit**:
1. `block_hash` (merkkijono hex, vaadittu) - Ketjun nykyisen kärjen tiiviste (`get_mining_info`-vastauksen `block_hash`)
2. `height` (numeerinen, vaadittu) - Louhittavan lohkon korkeus (`get_mining_info`-vastauksen `height`)
3. `generation_signature` (merkkijono hex, vaadittu) - Generoinnin allekirjoitus (64 merkkiä)
4. `base_target` (numeerinen, vaadittu) - Tämän lohkon perustavoite
5. `account_id` (merkkijono hex, vaadittu) - Tilitunniste (täsmälleen 40 heksamerkkiä = 20 tavua; osoitetta ei hyväksytä)
6. `seed` (merkkijono hex, vaadittu) - Plotin seed (64 heksamerkkiä = 32 tavua)
7. `nonce` (numeerinen, vaadittu) - Louhinnan nonce
8. `compression` (numeerinen, vaadittu) - Plotin skaalaustaso; oltava `get_mining_info`-vastauksen välillä `minimum_compression_level`..`target_compression_level` (tällä hetkellä 1-2)
9. `raw_quality` (numeerinen, vaadittu) - Louhijan laskema laatu (ohjeellinen; solmu laskee sen uudelleen)
10. `coinbase_outputs` (taulukko, valinnainen) - Poolin maksunjako `[{"address": "...", "amount_sat": n}, ...]`; loppuosa (jakamaton palkkio sekä kaikki maksut) menee teholliselle allekirjoittajalle. Pois jätettynä = yksi tuloste teholliselle allekirjoittajalle

**Palautusarvot** (onnistuminen):
```jsonc
{
  "raw_quality": 120,       // todisteen validoinnin raaka laatu
  "poc_time": 45            // aikataivutettu forging-aika sekunteina
}
```

`accepted`-kenttää ei ole. Hylkäyksen yhteydessä RPC **ei** palauta JSON-objektia — se heittää `JSONRPCError`-virheen (katso virhekoodit alla).

**Validointivaiheet**:
1. **Muotovalidointi** (nopea epäonnistuminen):
   - Tilitunniste: täsmälleen 40 heksamerkkiä
   - Seed: täsmälleen 64 heksamerkkiä
2. **Kontekstivalidointi**:
   - Lohkon tiivisteen on vastattava nykyistä kärkeä
   - Korkeuden on vastattava nykyistä kärkeä + 1
   - Generoinnin allekirjoituksen on vastattava nykyistä
   - Perustavoitteen on vastattava nykyistä
3. **Lompakkovarmistus**:
   - Määritä tehollinen allekirjoittaja (tarkista aktiiviset delegoinnit)
   - Varmista lompakolla on yksityinen avain teholliselle allekirjoittajalle
4. **Todisteen validointi** (kallis):
   - Validoi PoCX-todiste pakkausrajoilla
   - Laske raaka laatu
5. **Ajastimen lähetys**:
   - Jonota nonce aikataivutettua forgingia varten
   - Lohko luodaan automaattisesti forge_time-aikana

**Virhekoodit** (heitetään muodossa `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Kelvoton muoto (account_id, seed), korkeusero (`"Invalid height: expected X, got Y"`), pakkaustaso välin [minimi, tavoite] ulkopuolella tai virheellinen `coinbase_outputs`-merkintä
- `RPC_VERIFY_REJECTED`: Lohkon tiiviste-ero, generoinnin allekirjoitusero, perustavoite-ero tai todisteen validointi epäonnistui
- `RPC_INVALID_ADDRESS_OR_KEY`: Ei yksityistä avainta teholliselle allekirjoittajalle tai kelvoton osoite `coinbase_outputs`-kentässä
- `RPC_TYPE_ERROR`: `amount_sat` sallitun alueen ulkopuolella `coinbase_outputs`-kentässä
- `RPC_WALLET_UNLOCK_NEEDED`: Tehollisen allekirjoittajan avaimen sisältävä lompakko on lukittu (avaa komennolla `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Lähetysjono täynnä
- `RPC_INTERNAL_ERROR`: PoCX-ajastimen alustus epäonnistui

**Todisteen validoinnin virhekoodit** (`error_code` `RPC_VERIFY_REJECTED`-virheen viestissä `PoCX validation failed: ...`; `-2`, `-107` ja `-108` esiintyvät vain lohkon validoinnissa, eivät koskaan `submit_nonce`-kutsussa):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Esimerkki**:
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

**Huomautukset**:
- Lähetys on asynkroninen - RPC palaa välittömästi, lohko forgataan myöhemmin
- Time Bending viivästyttää hyviä ratkaisuja mahdollistaen verkon laajuisen plotin skannauksen
- Delegointijärjestelmä: jos plotti on delegoitu, lompakolla on oltava forging-osoitteen avain
- Pakkausrajat säädetään dynaamisesti lohkon korkeuden perusteella

**Toteutus**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## Delegointi-RPC:t

### get_assignment

**Kategoria**: mining

**Vaatii lompakon**: Ei

**Tarkoitus**: Kysele forging-delegoinnin tilaa plotin osoitteelle. Vain luku, ei vaadi lompakkoa.

**Parametrit**:
1. `plot_address` (merkkijono, vaadittu) - Plotin osoite (bech32 P2WPKH-muoto)
2. `height` (numeerinen, valinnainen) - Lohkon korkeus kyselyyn (oletus: nykyinen kärki)

**Palautusarvot** (ei delegointia):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Palautusarvot** (aktiivinen delegointi):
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

**Palautusarvot** (peruuttamassa):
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

**Palautusarvot** (odottava operaatio mempoolissa, lisätään mihin tahansa yllä olevista):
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

`pending` näkyy vain, kun `height`-parametria ei anneta ja mempoolissa on plotille vahvistamaton delegointi tai peruutus. `type` on `"assignment"` tai `"revocation"`; `forging_address` on mukana vain delegoinnissa. Kaikki muut kentät pysyvät vahvistettuna näkymänä.

**Delegointitilat**:
- `UNASSIGNED`: Ei delegointia
- `ASSIGNING`: Delegointitransaktio vahvistettu, aktivointiviive käynnissä
- `ASSIGNED`: Delegointi aktiivinen, forging-oikeudet delegoitu
- `REVOKING`: Peruutustransaktio vahvistettu, yhä aktiivinen kunnes viive täyttyy
- `REVOKED`: Peruutus valmis, forging-oikeudet palautettu plotin omistajalle

**Virhekoodit**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Kelvoton osoite tai ei P2WPKH (bech32)

**Esimerkki**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Toteutus**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategoria**: wallet

**Vaatii lompakon**: Kyllä (on oltava ladattu ja avattu)

**Tarkoitus**: Luo forging-delegointitransaktio delegoidaksesi forging-oikeudet toiselle osoitteelle (esim. louhintapoolille).

**Parametrit**:
1. `plot_address` (merkkijono, vaadittu) - Plotin omistajan osoite (on omistettava yksityinen avain, P2WPKH bech32)
2. `forging_address` (merkkijono, vaadittu) - Osoite jolle forging-oikeudet delegoidaan (P2WPKH bech32)
3. `fee_rate` (numeerinen, valinnainen) - Maksuaste BTCX/kvB (oletus: `0` → lompakon vakiomuotoinen vähimmäismaksuarvio; 10× minRelayFee -oletus koskee vain Qt GUI -dialogia, ei tätä RPC:tä)

**Palautusarvot**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Vaatimukset**:
- Lompakko ladattu ja avattu
- Yksityinen avain plot_address:lle lompakossa
- Molempien osoitteiden on oltava P2WPKH (bech32-muoto: pocx1q... mainnet, tpocx1q... testnet)
- Plotin osoitteella on oltava vahvistettuja UTXO:ita (todistaa omistajuuden)
- Plotin on oltava UNASSIGNED- tai REVOKED-tilassa (ASSIGNING-, ASSIGNED- tai REVOKING-tilassa oleva plotti hylätään; peruuta ensin ja odota peruutusviive)

**Transaktiorakenne**:
- Syöte: UTXO plotin osoitteesta (todistaa omistajuuden)
- Tuloste: OP_RETURN-skripti (46 tavua) = `OP_RETURN`-opkoodi + 1 tavun push-pituus + 44 tavun datakuorma (`POCX`-merkki 4 + plot_address 20 + forging_address 20)
- Tuloste: Vaihtoraha palautetaan lompakkoon

**Aktivointi**:
- Delegointi muuttuu ASSIGNING-tilaan vahvistuksessa
- Muuttuu ASSIGNED-tilaan `nForgingAssignmentDelay` lohkon jälkeen
- Viive estää nopean uudelleendelegoinnin ketjuhaarautumien aikana

**Virhekoodit**:
- `RPC_WALLET_NOT_FOUND`: Ei lompakkoa saatavilla
- `RPC_WALLET_UNLOCK_NEEDED`: Lompakko salattu ja lukittu
- `RPC_WALLET_ERROR`: Transaktion luonti epäonnistui (ei-P2WPKH-osoite, ei kolikoita plotin osoitteessa, riittämättömät varat, maksun arviointi, allekirjoitus)
- `RPC_TRANSACTION_REJECTED`: Paikallinen mempool hylkäsi transaktion (esim. `plot-not-available-for-assignment`, `assignment-conflict`); lompakko hylkää sen (abandon), joten plotin kolikko on jälleen käytettävissä

Asetuksella `-walletbroadcast=0` transaktio vain kirjataan lompakkoon, sitä ei lähetetä eikä mempool-tarkistusta tehdä.

**Esimerkki**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Toteutus**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategoria**: wallet

**Vaatii lompakon**: Kyllä (on oltava ladattu ja avattu)

**Tarkoitus**: Peruuta olemassa oleva forging-delegointi, palauttaen forging-oikeudet plotin omistajalle.

**Parametrit**:
1. `plot_address` (merkkijono, vaadittu) - Plotin osoite (on omistettava yksityinen avain, P2WPKH bech32)
2. `fee_rate` (numeerinen, valinnainen) - Maksuaste BTCX/kvB (oletus: `0` → lompakon vakiomuotoinen vähimmäismaksuarvio; 10× minRelayFee -oletus koskee vain Qt GUI -dialogia, ei tätä RPC:tä)

**Palautusarvot**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Vaatimukset**:
- Lompakko ladattu ja avattu
- Yksityinen avain plot_address:lle lompakossa
- Plotin osoitteen on oltava P2WPKH (bech32-muoto)
- Plotin osoitteella on oltava vahvistettuja UTXO:ita

**Transaktiorakenne**:
- Syöte: UTXO plotin osoitteesta (todistaa omistajuuden)
- Tuloste: OP_RETURN-skripti (26 tavua) = `OP_RETURN`-opkoodi + 1 tavun push-pituus + 24 tavun datakuorma (`XCOP`-merkki 4 + plot_address 20)
- Tuloste: Vaihtoraha palautetaan lompakkoon

**Vaikutus**:
- Tila siirtyy REVOKING-tilaan, kun peruutus vahvistuu (siihen asti `get_assignment` ilmoittaa sen `pending`-kentässä)
- Forging-osoite voi yhä forgata viivejakson ajan
- Muuttuu REVOKED-tilaan `nForgingRevocationDelay` lohkon jälkeen
- Plotin omistaja voi forgata peruutuksen voimaantulon jälkeen
- Voi luoda uuden delegoinnin peruutuksen valmistuttua

**Virhekoodit**:
- `RPC_WALLET_NOT_FOUND`: Ei lompakkoa saatavilla
- `RPC_WALLET_UNLOCK_NEEDED`: Lompakko salattu ja lukittu
- `RPC_WALLET_ERROR`: Transaktion luonti epäonnistui (ei-P2WPKH-osoite, ei kolikoita plotin osoitteessa, riittämättömät varat, maksun arviointi, allekirjoitus)
- `RPC_TRANSACTION_REJECTED`: Paikallinen mempool hylkäsi transaktion (esim. `cannot-revoke-inactive`, `revocation-conflict`); lompakko hylkää sen (abandon), joten plotin kolikko on jälleen käytettävissä

Asetuksella `-walletbroadcast=0` transaktio vain kirjataan lompakkoon, sitä ei lähetetä eikä mempool-tarkistusta tehdä.

**Esimerkki**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Huomautukset**:
- Vain ASSIGNED-tilassa olevan plotin delegoinnin voi peruuttaa; muissa tiloissa kutsu epäonnistuu virheellä `RPC_TRANSACTION_REJECTED` ja lompakko hylkää transaktion (abandon)
- Peruutusta ei voi perua lähetyksen jälkeen

**Toteutus**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Muokatut lohkoketju-RPC:t

### getdifficulty

**PoCX-muutokset**:
- **Laskenta**: `reference_base_target / current_base_target`
- **Viite**: 1 TiB verkon kapasiteetti (base_target = 36650387592)
- **Tulkinta**: Arvioitu verkon tallennuskapasiteetti TiB:nä
  - Esimerkki: `1.0` = ~1 TiB
  - Esimerkki: `1024.0` = ~1 PiB
- **Ero PoW:sta**: Edustaa kapasiteettia, ei hash-tehoa

**Esimerkki**:
```bash
bitcoin-cli getdifficulty
# Palauttaa: 2048.5 (verkko ~2 PiB)
```

**Toteutus**: `src/rpc/blockchain.cpp`

---

### getblockheader

**PoCX:n lisäämät kentät**:
- `time_since_last_block` (numeerinen) - Sekunteja edellisestä lohkosta (lisätty mediantimen rinnalle)
- `poc_time` (numeerinen) - Aikataivutettu forging-aika sekunteina
- `base_target` (numeerinen) - PoCX-vaikeuden perustavoite
- `generation_signature` (merkkijono hex) - Generoinnin allekirjoitus
- `pocx_proof` (objekti):
  - `account_id` (merkkijono) - Plotin tili bech32-osoitteena
  - `seed` (merkkijono hex) - Plotin seed (32 tavua)
  - `nonce` (numeerinen) - Louhinnan nonce
  - `compression` (numeerinen) - Käytetty skaalaustaso
  - `quality` (numeerinen) - Väitetty laatuarvo
- `pubkey` (merkkijono hex) - Lohkon allekirjoittajan julkinen avain (33 tavua)
- `signer_address` (merkkijono, valinnainen) - Lohkon allekirjoittajan osoite (mukana vain, jos pubkey on kelvollinen)
- `signature` (merkkijono hex) - Lohkon allekirjoitus (65 tavua)

**PoCX:n poistamat kentät**:
- `nonce`, `bits`, `target` - Poistettu (PoW-spesifisiä; `mediantime` säilytetään)

**Esimerkki**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Toteutus**: `src/rpc/blockchain.cpp`

---

### getblock

**PoCX-muutokset**: Samat kuin getblockheader, plus täydet transaktiotiedot

**Esimerkki**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # yksityiskohtainen tuloste transaktiotiedoilla
```

**Toteutus**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**PoCX:n lisäämät kentät**:
- `base_target` (numeerinen) - Nykyinen perustavoite
- `generation_signature` (merkkijono hex) - Nykyinen generoinnin allekirjoitus

**PoCX:n muuttamat kentät**:
- `difficulty` - Käyttää PoCX-laskentaa (kapasiteettipohjainen)

**PoCX:n poistamat kentät**:
- `bits`, `target` - Poistettu (PoW-spesifisiä; `mediantime` säilytetään)

**Esimerkki**:
```bash
bitcoin-cli getblockchaininfo
```

**Toteutus**: `src/rpc/blockchain.cpp`

---

### getchainstates

**PoCX:n lisäämät kentät** (chainstate-kohtaisesti):
- `base_target` (numeerinen) - PoCX-vaikeuden perustavoite
- `generation_signature` (merkkijono hex) - PoCX:n generoinnin allekirjoitus

**PoCX:n poistamat kentät**:
- `bits`, `target` - Poistettu (PoW-spesifisiä)

**Toteutus**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**PoCX:n lisäämät kentät**:
- `pocx_type` (merkkijono, valinnainen) - `assignment` tai `revocation`, jos transaktiossa on PoCX:n OP_RETURN-merkki; muuten kenttää ei ole

**Toteutus**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**PoCX:n lisäämät kentät**:
- `generation_signature` (merkkijono hex) - Poolilouhintaa varten
- `base_target` (numeerinen) - Poolilouhintaa varten

**PoCX:n poistamat kentät**:
- `target` - Poistettu (korvattu kentällä `base_target`)
- `noncerange` - Poistettu (PoW-spesifinen)
- `bits` - Poistettu (PoW-spesifinen)

**Huomautukset**:
- Sisältää yhä täydet transaktiotiedot lohkon rakentamiseen
- Poolipalvelimet käyttävät koordinoituun louhintaan

**Esimerkki**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Toteutus**: `src/rpc/mining.cpp`

---

### submitblock

**PoCX-muutokset**:
- Jos lähetetyssä lohkossa ei ole allekirjoitusta, solmu allekirjoittaa sen paikallaan tehollisen allekirjoittajan lompakkoavaimella (avaimen sisältävän lompakon on oltava ladattu ja avattu)
- Jo allekirjoitettu lohko käsitellään sellaisenaan
- `RPC_INVALID_ADDRESS_OR_KEY` heitetään, jos lohkoa ei voida allekirjoittaa

**Toteutus**: `src/rpc/mining.cpp`

---

## Käytöstä poistetut ja rajoitetut RPC:t

Seuraavat PoW-spesifiset RPC:t on poistettu käytöstä tai niitä on rajoitettu PoCX-tilassa:

### getnetworkhashps
- **Syy**: Hash-nopeus ei sovellu Proof of Capacityyn
- **Vaihtoehto**: Käytä `getdifficulty`-komentoa verkon kapasiteetin arvioon

### getmininginfo
- **Syy**: Palauttaa PoW-spesifistä tietoa
- **Vaihtoehto**: Käytä `get_mining_info`-komentoa (PoCX-spesifinen)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Tila**: Käytettävissä piilotettuina komentoina (`generatetoaddress`, `generatetodescriptor`, `generateblock` toimivat regtestissä testausta varten; `generate` on tynkä, joka palauttaa aina virheen `RPC_METHOD_NOT_FOUND`, kuten Bitcoin Coressa)
- **Huomautus**: Regtestissä nämä komennot forgaavat lohkot deterministisellä synteettisellä todisteella, jonka sisäänrakennettu regtest-tili allekirjoittaa; plottitiedostoja tai lompakkoa ei tarvita. Kun mocktime on asetettu (`-mocktime` / `setmocktime`), kello siirretään forging-aikaan; muuten kutsu epäonnistuu virheellä "block not yet forgeable", kunnes deadline on kulunut. Katso [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Tuotanto**: Käytä ulkoista plotteria + louhijaa + `submit_nonce`

**Toteutus**: `src/rpc/mining.cpp`

---

## Integraatioesimerkit

### Ulkoisen louhijan integraatio

**Peruslouhintasilmukka**:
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

# Louhintasilmukka
while True:
    # 1. Hae louhintaparametrit
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Skannaa plottitiedostot (ulkoinen toteutus)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Lähetä paras ratkaisu (rpc_call heittää RuntimeError-virheen hylkäyksessä)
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

    # 4. Odota seuraavaa lohkoa
    time.sleep(10)  # Kyselyväli
```

---

### Pooli-integraatiomalli

**Poolipalvelimen työnkulku**:
1. Louhijat luovat forging-delegointeja poolin osoitteelle
2. Pooli ajaa lompakkoa forging-osoitteen avaimilla
3. Pooli kutsuu `get_mining_info` ja jakaa louhijoille
4. Louhijat lähettävät ratkaisuja poolin kautta (ei suoraan ketjuun)
5. Pooli validoi ja kutsuu `submit_nonce` poolin avaimilla
6. Pooli jakaa palkkiot poolin käytännön mukaan

**Delegointien hallinta**:
```bash
# Louhija luo delegoinnin (louhijan lompakosta)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Odota aktivointia (30 lohkoa mainnetissä)

# Pooli tarkistaa delegoinnin tilan
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pooli voi nyt lähettää nonceja tälle plotille
# (poolin lompakolla on oltava pocx1qpool... yksityinen avain)
```

---

### Lohkoselainkyselyt

**PoCX-lohkodatan kysely**:
```bash
# Hae viimeisin lohko
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Hae lohkon tiedot PoCX-todisteen kanssa
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Poimi PoCX-spesifiset kentät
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

**Delegointitransaktioiden tunnistus**:
```bash
# Skannaa transaktiosta OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Tarkista delegointimerkki (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Virheiden käsittely

### Yleiset virhemallit

**Korkeusero** (heitetään `RPC_INVALID_PARAMETER`, koodi -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Ratkaisu**: Hae louhintatiedot uudelleen, ketju eteni

**Generoinnin allekirjoitusero** (heitetään `RPC_VERIFY_REJECTED`, koodi -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Ratkaisu**: Hae louhintatiedot uudelleen, uusi lohko saapui

**Ei yksityistä avainta**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Ratkaisu**: Tuo avain plotin tai forging-osoitteelle

**Delegoinnin aktivointi odottaa**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Ratkaisu**: Odota aktivointiviiveen täyttymistä

---

## Koodiviittaukset

- **Louhinnan RPC:t**: `src/pocx/rpc/mining.cpp`
- **Delegointi-RPC:t**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **Lohkoketju-RPC:t**: `src/rpc/blockchain.cpp`
- **Todisteen validointi**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Delegointitila**: `src/pocx/assignments/assignment_state.cpp`
- **Transaktion luonti**: `src/pocx/assignments/transactions.cpp`

---

## Ristiviittaukset

Liittyvät luvut:
- [Luku 3: Konsensus ja louhinta](3-consensus-and-mining.md) - Louhintaprosessin yksityiskohdat
- [Luku 4: Forging-delegoinnit](4-forging-assignments.md) - Delegointijärjestelmän arkkitehtuuri
- [Luku 6: Verkkoparametrit](6-network-parameters.md) - Delegoinnin viivearvot
- [Luku 8: Lompakko-opas](8-wallet-guide.md) - GUI delegointien hallintaan

---

[← Edellinen: Verkkoparametrit](6-network-parameters.md) | [📘 Sisällysluettelo](index.md) | [Seuraava: Lompakko-opas →](8-wallet-guide.md)
