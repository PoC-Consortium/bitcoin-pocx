[← Iliyotangulia: Vigezo vya Mtandao](6-network-parameters.md) | [Yaliyomo](index.md) | [Inayofuata: Mwongozo wa Pochi →](8-wallet-guide.md)

---

# Sura ya 7: Marejeleo ya Kiolesura cha RPC

Marejeleo kamili ya amri za RPC za Bitcoin-PoCX, ikiwa ni pamoja na RPC za uchimbaji, usimamizi wa ugawaji, na RPC zilizobadilishwa za blockchain.

---

## Yaliyomo

1. [Usanidi](#usanidi)
2. [RPC za Uchimbaji za PoCX](#rpc-za-uchimbaji-za-pocx)
3. [RPC za Ugawaji](#rpc-za-ugawaji)
4. [RPC Zilizobadilishwa za Blockchain](#rpc-zilizobadilishwa-za-blockchain)
5. [RPC Zilizozimwa na Zilizowekewa Vikwazo](#rpc-zilizozimwa-na-zilizowekewa-vikwazo)
6. [Mifano ya Muungano](#mifano-ya-muungano)
7. [Kushughulikia Makosa](#kushughulikia-makosa)

---

## Usanidi

### RPC za Uchimbaji

`get_mining_info` inapatikana daima inapojengwa na `ENABLE_POCX=ON`; `submit_nonce` inahitaji pia muundo wenye pochi (`ENABLE_WALLET`). Uthibitishaji wa kawaida wa RPC unahitajika. `submit_nonce` inadhibitiwa tu na foleni ya uwasilishaji (maingizo 1000); foleni ikijaa wito unashindwa na mchimbaji anapaswa kujaribu tena.

**Utekelezaji**: `src/pocx/rpc/mining.cpp`

---

## RPC za Uchimbaji za PoCX

### get_mining_info

**Kategoria**: uchimbaji

**Inahitaji Pochi**: Hapana

**Madhumuni**: Inarudisha vigezo vya sasa vya uchimbaji vinavyohitajika na wachimbaji wa nje kuchanganua faili za plot na kuhesabu deadline.

**Vigezo**: Hakuna

**Thamani za Kurudishwa**:
```jsonc
{
  "blocks": 12344,                           // nambari, urefu wa sasa wa bloku
  "currentblockweight": 4000,                // nambari, hiari (bloku ya mwisho iliyokusanywa)
  "currentblocktx": 0,                       // nambari, hiari (bloku ya mwisho iliyokusanywa)
  "pooledtx": 3,                             // nambari, miamala ya mempool
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // jina la mtandao
  "signet_challenge": "5121...",             // hex, signet pekee
  "generation_signature": "abc123...",       // hex, herufi 64
  "base_target": 36650387592,                // nambari
  "height": 12345,                           // nambari, urefu wa bloku inayofuata
  "block_hash": "def456...",                 // hex, ncha ya sasa ya mnyororo
  "target_quality": 18446744073709551615,    // uint64_max (suluhisho zote zinakubaliwa)
  "minimum_compression_level": 1,            // nambari
  "target_compression_level": 2,             // nambari
  "warnings": []                             // safu ya string (maonyo ya mtandao na blockchain)
}
```

**Maelezo ya Sehemu**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Sehemu za jumla za nodi, kama katika `getmininginfo` ya Bitcoin Core
- `generation_signature`: Entropi ya uamuzi wa uchimbaji kwa urefu huu wa bloku
- `base_target`: Ugumu wa sasa (juu zaidi = rahisi zaidi)
- `height`: Urefu wa bloku wachimbaji wanapaswa kulenga
- `block_hash`: Hash ya ncha ya sasa ya mnyororo (mzazi wa bloku inayochimbwa). Lazima irudishwe bila kubadilishwa kwa `submit_nonce`; isipolingana, uwasilishaji unakataliwa kama chakavu
- `target_quality`: Kizingiti cha ubora (kwa sasa uint64_max, hakuna uchujaji)
- `minimum_compression_level`: Kiwango cha chini cha upanuzi kinachokubaliwa
- `target_compression_level`: Kiwango cha upanuzi kinachopendekezwa

**Nambari za Kosa**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Nodi inaingiza (import) au inaunda upya fahirisi (reindex) ya bloku (haitolewi wakati wa usawazishaji wa kawaida wa mtandao)

**Mfano**:
```bash
bitcoin-cli get_mining_info
```

**Utekelezaji**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategoria**: uchimbaji

**Inahitaji Pochi**: Ndiyo (kwa funguo za kibinafsi)

**Madhumuni**: Wasilisha suluhisho la uchimbaji la PoCX. Inathibitisha uthibitisho, inaweka foleni kwa ufuaji uliopindwa muda, na inafua bloku moja kwa moja wakati uliopangwa.

**Vigezo**:
1. `block_hash` (string hex, inahitajika) - Hash ya ncha ya sasa ya mnyororo (`block_hash` kutoka `get_mining_info`)
2. `height` (nambari, inahitajika) - Urefu wa bloku inayochimbwa (`height` kutoka `get_mining_info`)
3. `generation_signature` (string hex, inahitajika) - Sahihi ya uzalishaji (herufi 64)
4. `base_target` (nambari, inahitajika) - Lengo la msingi la bloku hii
5. `account_id` (string hex, inahitajika) - Kitambulisho cha akaunti (haswa herufi 40 za hex = byte 20; anwani haikubaliki)
6. `seed` (string hex, inahitajika) - Mbegu ya plot (herufi 64 za hex = byte 32)
7. `nonce` (nambari, inahitajika) - Nonce ya uchimbaji
8. `compression` (nambari, inahitajika) - Kiwango cha upanuzi cha plot; lazima kiwe ndani ya `minimum_compression_level`..`target_compression_level` kutoka `get_mining_info` (kwa sasa 1-2)
9. `raw_quality` (nambari, inahitajika) - Ubora uliohesabiwa na mchimbaji (wa ushauri tu; nodi inauhesabu upya)
10. `coinbase_outputs` (safu, hiari) - Mgawanyo wa malipo ya dimbwi `[{"address": "...", "amount_sat": n}, ...]`; salio (zawadi isiyogawiwa pamoja na ada zote) linakwenda kwa msaini anayefanya kazi. Ikiachwa = tokeo moja kwa msaini anayefanya kazi

**Thamani za Kurudishwa** (mafanikio):
```jsonc
{
  "raw_quality": 120,       // ubora ghafi kutoka uthibitishaji wa uthibitisho
  "poc_time": 45            // muda wa ufuaji uliopindwa katika sekunde
}
```

Hakuna sehemu ya `accepted`. Inapokataliwa, RPC **hairudishi** kitu cha JSON — inatupa `JSONRPCError` (ona Nambari za Kosa hapa chini).

**Hatua za Uthibitishaji**:
1. **Uthibitishaji wa Muundo** (kushindwa haraka):
   - Kitambulisho cha akaunti: haswa herufi 40 za hex
   - Mbegu: haswa herufi 64 za hex
2. **Uthibitishaji wa Muktadha**:
   - Hash ya bloku lazima ilingane na ncha ya sasa
   - Urefu lazima ulingane na ncha ya sasa + 1
   - Sahihi ya uzalishaji lazima ilingane na ya sasa
   - Lengo la msingi lazima lilingane na la sasa
3. **Uthibitishaji wa Pochi**:
   - Tambua msaini anayefanya kazi (angalia ugawaji unaofanya kazi)
   - Thibitisha pochi ina ufunguo wa kibinafsi wa msaini anayefanya kazi
4. **Uthibitishaji wa Uthibitisho** (ghali):
   - Thibitisha uthibitisho wa PoCX na mipaka ya ukandamizaji
   - Hesabu ubora ghafi
5. **Uwasilishaji kwa Kipangaji**:
   - Weka nonce foleni kwa ufuaji uliopindwa muda
   - Bloku itafuliwa moja kwa moja wakati wa forge_time

**Nambari za Kosa** (zinatupwa kama `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Muundo batili (account_id, seed), kutofautiana kwa urefu (`"Invalid height: expected X, got Y"`), kiwango cha ukandamizaji nje ya [chini, lengo], au ingizo la `coinbase_outputs` lenye muundo mbaya
- `RPC_VERIFY_REJECTED`: Kutofautiana kwa hash ya bloku, kutofautiana kwa sahihi ya uzalishaji, kutofautiana kwa lengo la msingi, au uthibitishaji wa uthibitisho umeshindwa
- `RPC_INVALID_ADDRESS_OR_KEY`: Hakuna ufunguo wa kibinafsi kwa msaini anayefanya kazi, au anwani batili katika `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` iko nje ya anuwai katika `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Pochi inayoshikilia ufunguo wa msaini anayefanya kazi imefungwa (fungua kwa `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Foleni ya uwasilishaji imejaa
- `RPC_INTERNAL_ERROR`: Imeshindwa kuanzisha kipangaji cha PoCX

**Nambari za Kosa za Uthibitishaji wa Uthibitisho** (`error_code` katika ujumbe `PoCX validation failed: ...` wa kosa la `RPC_VERIFY_REJECTED`; `-2`, `-107` na `-108` zinatokea tu katika uthibitishaji wa bloku, kamwe si kutoka `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Mfano**:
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

**Madokezo**:
- Uwasilishaji ni wa asynchronous - RPC inarudi mara moja, bloku inafuliwa baadaye
- Kupinda Muda kunachelewesha suluhisho nzuri kuruhusu kuchanganua plot kote kwenye mtandao
- Mfumo wa ugawaji: ikiwa plot imekabidhiwa, pochi lazima iwe na ufunguo wa anwani ya ufuaji
- Mipaka ya ukandamizaji inabadilika kulingana na urefu wa bloku

**Utekelezaji**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## RPC za Ugawaji

### get_assignment

**Kategoria**: uchimbaji

**Inahitaji Pochi**: Hapana

**Madhumuni**: Hoja hali ya ugawaji wa ufuaji kwa anwani ya plot. Kusoma pekee, hakuna pochi inayohitajika.

**Vigezo**:
1. `plot_address` (string, inahitajika) - Anwani ya plot (muundo wa P2WPKH bech32)
2. `height` (nambari, hiari) - Urefu wa bloku wa kuhoji (default: ncha ya sasa)

**Thamani za Kurudishwa** (hakuna ugawaji):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Thamani za Kurudishwa** (ugawaji unaofanya kazi):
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

**Thamani za Kurudishwa** (inabatilisha):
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

**Thamani za Kurudishwa** (operesheni inayosubiri katika mempool, inaongezwa kwa yoyote kati ya hizo hapo juu):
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

`pending` inaonekana tu wakati `height` haijatolewa na mempool ina ugawaji au kubatilisha ambako hakujathibitishwa kwa plot hiyo. `type` ni `"assignment"` au `"revocation"`; `forging_address` ipo kwa ugawaji pekee. Sehemu nyingine zote zinabaki kuwa mwonekano uliothibitishwa.

**Hali za Ugawaji**:
- `UNASSIGNED`: Hakuna ugawaji uliopo
- `ASSIGNING`: Muamala wa ugawaji umethibitishwa, ucheleweshaji wa uanzishaji unaendelea
- `ASSIGNED`: Ugawaji unafanya kazi, haki za ufuaji zimekabidhiwa
- `REVOKING`: Muamala wa kubatilisha umethibitishwa, bado unafanya kazi hadi ucheleweshaji upite
- `REVOKED`: Kubatilisha kumekamilika, haki za ufuaji zimerudi kwa mmiliki wa plot

**Nambari za Kosa**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Anwani batili au si P2WPKH (bech32)

**Mfano**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Utekelezaji**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategoria**: pochi

**Inahitaji Pochi**: Ndiyo (lazima iwe imepakiwa na kufunguliwa)

**Madhumuni**: Unda muamala wa ugawaji wa ufuaji kukabidhi haki za ufuaji kwa anwani nyingine (k.m., dimbwi la uchimbaji).

**Vigezo**:
1. `plot_address` (string, inahitajika) - Anwani ya mmiliki wa plot (lazima umiliki ufunguo wa kibinafsi, P2WPKH bech32)
2. `forging_address` (string, inahitajika) - Anwani ya kukabidhi haki za ufuaji (P2WPKH bech32)
3. `fee_rate` (nambari, hiari) - Kiwango cha ada katika BTCX/kvB (default: `0` → makadirio ya kawaida ya ada ya chini ya pochi; default ya 10× minRelayFee inatumika tu kwa kidirisha cha Qt GUI, si RPC hii)

**Thamani za Kurudishwa**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Mahitaji**:
- Pochi imepakiwa na kufunguliwa
- Ufunguo wa kibinafsi wa plot_address katika pochi
- Anwani zote mbili lazima ziwe P2WPKH (muundo wa bech32: pocx1q... mainnet, tpocx1q... testnet)
- Anwani ya plot lazima iwe na UTXO zilizothibitishwa (zinathibitisha umiliki)
- Plot lazima iwe UNASSIGNED au REVOKED (plot iliyo ASSIGNING, ASSIGNED au REVOKING inakataliwa; batilisha kwanza na usubiri ucheleweshaji wa kubatilisha)

**Muundo wa Muamala**:
- Ingizo: UTXO kutoka anwani ya plot (inathibitisha umiliki)
- Tokeo: skripti ya OP_RETURN (byte 46) = opcode ya `OP_RETURN` + urefu wa push wa byte 1 + mzigo wa data wa byte 44 (alama ya `POCX` 4 + plot_address 20 + forging_address 20)
- Tokeo: Chenji inarudi kwa pochi

**Uanzishaji**:
- Ugawaji unakuwa ASSIGNING wakati wa uthibitisho
- Unakuwa ASSIGNED baada ya bloku `nForgingAssignmentDelay`
- Ucheleweshaji unazuia ugawaji upya wa haraka wakati wa fork za mnyororo

**Nambari za Kosa**:
- `RPC_WALLET_NOT_FOUND`: Hakuna pochi inayopatikana
- `RPC_WALLET_UNLOCK_NEEDED`: Pochi imesimbwa na imefungwa
- `RPC_WALLET_ERROR`: Uundaji wa muamala umeshindwa (anwani isiyo P2WPKH, hakuna sarafu kwenye anwani ya plot, fedha hazitoshi, makadirio ya ada, kusaini)
- `RPC_TRANSACTION_REJECTED`: Mempool ya ndani imekataa muamala (k.m. `plot-not-available-for-assignment`, `assignment-conflict`); pochi inautelekeza, kwa hivyo sarafu ya plot inaweza kutumika tena

Kwa `-walletbroadcast=0` muamala unarekodiwa tu katika pochi, hauwasilishwi, na hakuna ukaguzi wa mempool unaofanywa.

**Mfano**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Utekelezaji**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategoria**: pochi

**Inahitaji Pochi**: Ndiyo (lazima iwe imepakiwa na kufunguliwa)

**Madhumuni**: Batilisha ugawaji wa ufuaji uliopo, kurudisha haki za ufuaji kwa mmiliki wa plot.

**Vigezo**:
1. `plot_address` (string, inahitajika) - Anwani ya plot (lazima umiliki ufunguo wa kibinafsi, P2WPKH bech32)
2. `fee_rate` (nambari, hiari) - Kiwango cha ada katika BTCX/kvB (default: `0` → makadirio ya kawaida ya ada ya chini ya pochi; default ya 10× minRelayFee inatumika tu kwa kidirisha cha Qt GUI, si RPC hii)

**Thamani za Kurudishwa**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Mahitaji**:
- Pochi imepakiwa na kufunguliwa
- Ufunguo wa kibinafsi wa plot_address katika pochi
- Anwani ya plot lazima iwe P2WPKH (muundo wa bech32)
- Anwani ya plot lazima iwe na UTXO zilizothibitishwa

**Muundo wa Muamala**:
- Ingizo: UTXO kutoka anwani ya plot (inathibitisha umiliki)
- Tokeo: skripti ya OP_RETURN (byte 26) = opcode ya `OP_RETURN` + urefu wa push wa byte 1 + mzigo wa data wa byte 24 (alama ya `XCOP` 4 + plot_address 20)
- Tokeo: Chenji inarudi kwa pochi

**Athari**:
- Hali inabadilika kuwa REVOKING mara kubatilisha kunapothibitishwa (hadi hapo `get_assignment` inakuripoti kama `pending`)
- Anwani ya ufuaji bado inaweza kufua wakati wa kipindi cha ucheleweshaji
- Inakuwa REVOKED baada ya bloku `nForgingRevocationDelay`
- Mmiliki wa plot anaweza kufua baada ya kubatilisha kuanza kutumika
- Anaweza kuunda ugawaji mpya baada ya kubatilisha kukamilika

**Nambari za Kosa**:
- `RPC_WALLET_NOT_FOUND`: Hakuna pochi inayopatikana
- `RPC_WALLET_UNLOCK_NEEDED`: Pochi imesimbwa na imefungwa
- `RPC_WALLET_ERROR`: Uundaji wa muamala umeshindwa (anwani isiyo P2WPKH, hakuna sarafu kwenye anwani ya plot, fedha hazitoshi, makadirio ya ada, kusaini)
- `RPC_TRANSACTION_REJECTED`: Mempool ya ndani imekataa muamala (k.m. `cannot-revoke-inactive`, `revocation-conflict`); pochi inautelekeza, kwa hivyo sarafu ya plot inaweza kutumika tena

Kwa `-walletbroadcast=0` muamala unarekodiwa tu katika pochi, hauwasilishwi, na hakuna ukaguzi wa mempool unaofanywa.

**Mfano**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Madokezo**:
- Ni plot iliyo ASSIGNED pekee inayoweza kubatilishwa; katika hali nyingine yoyote wito unashindwa kwa `RPC_TRANSACTION_REJECTED` na muamala unatelekezwa
- Haiwezi kughairi kubatilisha ikishawasilishwa

**Utekelezaji**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## RPC Zilizobadilishwa za Blockchain

### getdifficulty

**Marekebisho ya PoCX**:
- **Hesabu**: `reference_base_target / current_base_target`
- **Marejeleo**: Uwezo wa mtandao wa 1 TiB (base_target = 36650387592)
- **Tafsiri**: Uwezo wa hifadhi wa mtandao uliokadiriwa katika TiB
  - Mfano: `1.0` = ~1 TiB
  - Mfano: `1024.0` = ~1 PiB
- **Tofauti na PoW**: Inawakilisha uwezo, si nguvu ya hash

**Mfano**:
```bash
bitcoin-cli getdifficulty
# Inarudisha: 2048.5 (mtandao ~2 PiB)
```

**Utekelezaji**: `src/rpc/blockchain.cpp`

---

### getblockheader

**Sehemu Zilizoongezwa za PoCX**:
- `time_since_last_block` (nambari) - Sekunde tangu bloku iliyotangulia (imeongezwa pamoja na mediantime)
- `poc_time` (nambari) - Muda wa ufuaji uliopindwa katika sekunde
- `base_target` (nambari) - Lengo la msingi la ugumu wa PoCX
- `generation_signature` (string hex) - Sahihi ya uzalishaji
- `pocx_proof` (kitu):
  - `account_id` (string) - Akaunti ya plot kama anwani ya bech32
  - `seed` (string hex) - Mbegu ya plot (byte 32)
  - `nonce` (nambari) - Nonce ya uchimbaji
  - `compression` (nambari) - Kiwango cha upanuzi kilichotumika
  - `quality` (nambari) - Thamani ya ubora iliyodaiwa
- `pubkey` (string hex) - Ufunguo wa umma wa msaini wa bloku (byte 33)
- `signer_address` (string, hiari) - Anwani ya msaini wa bloku (ipo tu ikiwa pubkey ni halali)
- `signature` (string hex) - Sahihi ya bloku (byte 65)

**Sehemu Zilizoondolewa za PoCX**:
- `nonce`, `bits`, `target` - Zimeondolewa (mahususi kwa PoW; `mediantime` inabaki)

**Mfano**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Utekelezaji**: `src/rpc/blockchain.cpp`

---

### getblock

**Marekebisho ya PoCX**: Sawa na getblockheader, pamoja na data kamili ya miamala

**Mfano**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # kwa undani na maelezo ya tx
```

**Utekelezaji**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**Sehemu Zilizoongezwa za PoCX**:
- `base_target` (nambari) - Lengo la msingi la sasa
- `generation_signature` (string hex) - Sahihi ya uzalishaji ya sasa

**Sehemu Zilizobadilishwa za PoCX**:
- `difficulty` - Inatumia hesabu ya PoCX (msingi wa uwezo)

**Sehemu Zilizoondolewa za PoCX**:
- `bits`, `target` - Zimeondolewa (mahususi kwa PoW; `mediantime` inabaki)

**Mfano**:
```bash
bitcoin-cli getblockchaininfo
```

**Utekelezaji**: `src/rpc/blockchain.cpp`

---

### getchainstates

**Sehemu Zilizoongezwa za PoCX** (kwa kila chainstate):
- `base_target` (nambari) - Lengo la msingi la ugumu wa PoCX
- `generation_signature` (string hex) - Sahihi ya uzalishaji ya PoCX

**Sehemu Zilizoondolewa za PoCX**:
- `bits`, `target` - Zimeondolewa (mahususi kwa PoW)

**Utekelezaji**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**Sehemu Zilizoongezwa za PoCX**:
- `pocx_type` (string, hiari) - `assignment` au `revocation` ikiwa muamala una alama ya OP_RETURN ya PoCX; vinginevyo haipo

**Utekelezaji**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**Sehemu Zilizoongezwa za PoCX**:
- `generation_signature` (string hex) - Kwa uchimbaji wa dimbwi
- `base_target` (nambari) - Kwa uchimbaji wa dimbwi

**Sehemu Zilizoondolewa za PoCX**:
- `target` - Imeondolewa (nafasi yake imechukuliwa na `base_target`)
- `noncerange` - Imeondolewa (mahususi kwa PoW)
- `bits` - Imeondolewa (mahususi kwa PoW)

**Madokezo**:
- Bado inajumuisha data kamili ya miamala kwa ujenzi wa bloku
- Inatumika na seva za dimbwi kwa uchimbaji ulioratibiwa

**Mfano**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Utekelezaji**: `src/rpc/mining.cpp`

---

### submitblock

**Marekebisho ya PoCX**:
- Ikiwa bloku iliyowasilishwa haina sahihi, nodi inaisaini papo hapo kwa ufunguo wa pochi wa msaini anayefanya kazi (pochi yenye ufunguo huo lazima iwe imepakiwa na kufunguliwa)
- Bloku ambayo tayari imesainiwa inachakatwa kama ilivyo
- `RPC_INVALID_ADDRESS_OR_KEY` inatupwa ikiwa bloku haiwezi kusainiwa

**Utekelezaji**: `src/rpc/mining.cpp`

---

## RPC Zilizozimwa na Zilizowekewa Vikwazo

RPC zifuatazo mahususi za PoW zimezimwa au zimewekewa vikwazo katika hali ya PoCX:

### getnetworkhashps
- **Sababu**: Kiwango cha hash hakihusu Proof of Capacity
- **Mbadala**: Tumia `getdifficulty` kwa makadirio ya uwezo wa mtandao

### getmininginfo
- **Sababu**: Inarudisha habari mahususi za PoW
- **Mbadala**: Tumia `get_mining_info` (mahususi kwa PoCX)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Hali**: Zinapatikana kama amri zilizofichwa (`generatetoaddress`, `generatetodescriptor`, `generateblock` zinafanya kazi katika regtest kwa majaribio; `generate` ni stub inayorudisha `RPC_METHOD_NOT_FOUND` daima, kama katika Bitcoin Core)
- **Kumbuka**: Kwenye regtest amri hizi zinafua bloku kwa uthibitisho bandia unaoamuliwa kabla (deterministic) uliosainiwa na akaunti ya regtest iliyojengwa ndani; hakuna faili za plot wala pochi inayohusika. Mocktime ikiwa imewekwa (`-mocktime` / `setmocktime`) saa inasogezwa mbele hadi muda wa ufuaji; vinginevyo wito unashindwa kwa "block not yet forgeable" hadi deadline ipite. Tazama [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Uzalishaji**: Tumia plotter ya nje + mchimbaji + `submit_nonce`

**Utekelezaji**: `src/rpc/mining.cpp`

---

## Mifano ya Muungano

### Muungano wa Mchimbaji wa Nje

**Mzunguko wa Msingi wa Uchimbaji**:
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

# Mzunguko wa uchimbaji
while True:
    # 1. Pata vigezo vya uchimbaji
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Changanua faili za plot (utekelezaji wa nje)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Wasilisha suluhisho bora zaidi (rpc_call inatupa RuntimeError inapokataliwa)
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

    # 4. Subiri bloku inayofuata
    time.sleep(10)  # Muda wa kuhoji
```

---

### Muundo wa Muungano wa Dimbwi

**Mtiririko wa Seva ya Dimbwi**:
1. Wachimbaji wanaunda ugawaji wa ufuaji kwa anwani ya dimbwi
2. Dimbwi linaendesha pochi na funguo za anwani ya ufuaji
3. Dimbwi linaita `get_mining_info` na kusambaza kwa wachimbaji
4. Wachimbaji wanawasilisha suluhisho kupitia dimbwi (sio moja kwa moja kwa mnyororo)
5. Dimbwi linathibitisha na kuita `submit_nonce` na funguo za dimbwi
6. Dimbwi linasambaza zawadi kulingana na sera ya dimbwi

**Usimamizi wa Ugawaji**:
```bash
# Mchimbaji anaunda ugawaji (kutoka pochi ya mchimbaji)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Subiri uanzishaji (bloku 30 mainnet)

# Dimbwi linaangalia hali ya ugawaji
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Dimbwi sasa linaweza kuwasilisha nonce kwa plot hii
# (pochi ya dimbwi lazima iwe na ufunguo wa kibinafsi wa pocx1qpool...)
```

---

### Hoja za Block Explorer

**Kuhoji Data ya Bloku ya PoCX**:
```bash
# Pata bloku ya hivi karibuni
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Pata maelezo ya bloku na uthibitisho wa PoCX
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Toa sehemu mahususi za PoCX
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

**Kugundua Miamala ya Ugawaji**:
```bash
# Changanua muamala kwa OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Angalia alama ya ugawaji (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Kushughulikia Makosa

### Mifumo ya Kawaida ya Makosa

**Kutofautiana kwa Urefu** (inatupwa `RPC_INVALID_PARAMETER`, code -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Suluhisho**: Pata tena habari za uchimbaji, mnyororo umesonga mbele

**Kutofautiana kwa Sahihi ya Uzalishaji** (inatupwa `RPC_VERIFY_REJECTED`, code -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Suluhisho**: Pata tena habari za uchimbaji, bloku mpya imefika

**Hakuna Ufunguo wa Kibinafsi**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Suluhisho**: Ingiza ufunguo wa anwani ya plot au wa anwani ya ufuaji

**Uanzishaji wa Ugawaji Unasubiri**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Suluhisho**: Subiri ucheleweshaji wa uanzishaji upite

---

## Marejeleo ya Msimbo

- **RPC za Uchimbaji**: `src/pocx/rpc/mining.cpp`
- **RPC za Ugawaji**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **RPC za Blockchain**: `src/rpc/blockchain.cpp`
- **Uthibitishaji wa Uthibitisho**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Hali ya Ugawaji**: `src/pocx/assignments/assignment_state.cpp`
- **Uundaji wa Muamala**: `src/pocx/assignments/transactions.cpp`

---

## Marejeleo ya Msalaba

Sura zinazohusiana:
- [Sura ya 3: Makubaliano na Uchimbaji](3-consensus-and-mining.md) - Maelezo ya mchakato wa uchimbaji
- [Sura ya 4: Ugawaji wa Ufuaji](4-forging-assignments.md) - Muundo wa mfumo wa ugawaji
- [Sura ya 6: Vigezo vya Mtandao](6-network-parameters.md) - Thamani za ucheleweshaji wa ugawaji
- [Sura ya 8: Mwongozo wa Pochi](8-wallet-guide.md) - GUI kwa usimamizi wa ugawaji

---

[← Iliyotangulia: Vigezo vya Mtandao](6-network-parameters.md) | [Yaliyomo](index.md) | [Inayofuata: Mwongozo wa Pochi →](8-wallet-guide.md)
