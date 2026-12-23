[← Eelmine: Plotivorming](2-plot-format.md) | [📘 Sisukord](index.md) | [Järgmine: Sepistamismäärangud →](4-forging-assignments.md)

---

# Peatükk 3: Bitcoin-PoCX konsensus ja kaevandamisprotsess

Täielik tehniline spetsifikatsioon PoCX (uue põlvkonna mahtutõestus) konsensusmehhanismist ja kaevandamisprotsessist, mis on integreeritud Bitcoin Core'i.

---

## Sisukord

1. [Ülevaade](#ülevaade)
2. [Konsensuse arhitektuur](#konsensuse-arhitektuur)
3. [Kaevandamisprotsess](#kaevandamisprotsess)
4. [Ploki valideerimine](#ploki-valideerimine)
5. [Määrangute süsteem](#määrangute-süsteem)
6. [Võrgulevik](#võrgulevik)
7. [Tehnilised detailid](#tehnilised-detailid)
8. [Lisa: Algoritmide spetsifikatsioonid](#lisa-algoritmide-spetsifikatsioonid)

---

## Ülevaade

Bitcoin-PoCX implementeerib puhta mahtutõestuse konsensusmehhanismi täieliku asendusena Bitcoin'i tööst tuletatud tõestusele. See on uus ahel ilma tagasiühilduvuse nõueteta.

**Põhiomadused:**
- **Energiatõhus:** Kaevandamine kasutab eelgenereeritud plotifaile arvutusräsimise asemel
- **Ajapaindega tähtajad:** Jaotuse teisendamine (eksponentsiaalne→Weibull, kuju k=3) vähendab plokiaja varieeruvust, säilitades 120-sekundilise keskmise
- **Määrangute tugi:** Plotiomanikud saavad delegeerida sepistamisõigusi teistele aadressidele
- **Natiivne C++ integratsioon:** Krüptograafilised algoritmid implementeeritud C++-s konsensuse valideerimiseks

**Kaevandamise voog:**
```
Väline kaevandaja → get_mining_info → Arvuta nonce → submit_nonce →
Sepistaja järjekord → Tähtaja ootamine → Ploki sepistamine → Võrgulevik →
Ploki valideerimine → Ahela laiendamine
```

---

## Konsensuse arhitektuur

### Ploki struktuur

PoCX plokid laiendavad Bitcoin'i ploki struktuuri täiendavate konsensuse väljadega:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Ploti seeme (32 baiti)
    std::array<uint8_t, 20> account_id;       // Plotiaadress (20-baidine hash160)
    uint32_t compression;                     // Skaleerimistase; peab ploki kõrguse jaoks olema vahemikus [min, siht] (täna 1-2, maksimaalselt 7)
    uint64_t nonce;                           // Kaevandamise nonce (64-bit)
    uint64_t quality;                         // Väidetav kvaliteet (PoC räsi väljund)
};

class CBlockHeader {
    // Standardsed Bitcoin väljad
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX konsensuse väljad (asendavad nBits ja nNonce)
    int nHeight;                              // Ploki kõrgus (kontekstivaba valideerimine)
    uint256 generationSignature;              // Genereerimisallkiri (kaevandamise entroopia)
    uint64_t nBaseTarget;                     // Raskuse parameeter (pöördraskus)
    PoCXProof pocxProof;                      // Kaevandamise tõestus

    // Ploki allkirja väljad
    std::array<uint8_t, 33> vchPubKey;        // Kompresseeritud avalik võti (33 baiti)
    std::array<uint8_t, 65> vchSignature;     // Kompaktne allkiri (65 baiti)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Tehingud
};
```

**Märkus:** Allkiri (`vchSignature`) on välja arvatud ploki räsi arvutamisest, et takistada muudetavust.

**Implementatsioon:** `src/primitives/block.h`

### Genereerimisallkiri

Genereerimisallkiri loob kaevandamise entroopia ja takistab eelarvutusrünnakuid.

**Arvutamine:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Geneesisplokk:** Kasutab kodeeritud algset genereerimisallkirja

**Implementatsioon:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (kutsutud failist `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Baassihtmärk (raskus)

Baassihtmärk on raskuse pöördväärtus - kõrgemad väärtused tähendavad kergemat kaevandamist.

**Kohandamise algoritm:**
- Sihtplokkide aeg: 120 sekundit (kõik võrgud)
- Kohandamise intervall: Igal plokil
- Kasutab hiljutiste baassihtmärkide libisevat keskmist
- Piiratud, et takistada ekstreemseid raskuse kõikumisi

**Implementatsioon:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (arvutatakse failis `src/node/blockstorage.cpp` plokiindeksi kirje loomisel ja puhverdatakse väärtusena `CBlockIndex::nNextBaseTarget`); akna suurus failis `src/consensus/params.h`

### Skaleerimistasemed

PoCX toetab skaleeritavat tööst tuletatud tõestust plotifailides läbi skaleerimistasemete (Xn).

Koodis, RPC väljades ja veanimedes nimetatakse skaleerimistaset sõnaga *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Need kaks sõna tähendavad sama asja.

**Dünaamilised piirid:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Minimaalne aktsepteeritud tase
    uint32_t nPoCXTargetCompression;  // Soovitatav tase
};
```

**Skaleerimise suurendamise ajakava:**
- Poolnemistel 1, 3, 7, 15 ja 31 (ligikaudu aastatel 4, 12, 28, 60 ja 124) tõusevad minimaalne tase ja sihttase kumbki 1 võrra
- Säilitab ohutuspiiri ploti loomise ja otsimise kulude vahel
- Maksimaalne skaleerimistase: 7 (siht = miinimum + 1, kusjuures miinimumi ülempiir on 6)

**Implementatsioon:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Kaevandamisprotsess

### 1. Kaevandamisteabe hankimine

**RPC käsk:** `get_mining_info`

**Protsess:**
1. Kutsu `GetNewBlockContext(chainman)`, et hankida praegune plokiahela olek
2. Arvuta dünaamilised kompressiooni piirid praeguse kõrguse jaoks
3. Tagasta kaevandamisparameetrid

**Vastus:**
```json
{
  "generation_signature": "abc123...",
  "base_target": 18325193796,
  "height": 12345,
  "block_hash": "def456...",
  "target_quality": 18446744073709551615,
  "minimum_compression_level": 1,
  "target_compression_level": 2
}
```

Näidatud on ainult PoCX-spetsiifilised väljad. Vastus sisaldab ka standardseid `getmininginfo` välju: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` ning valikuliselt `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Implementatsioon:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Märkused:**
- `cs_main` hoitakse kogu kutse vältel
- `target_quality` on alati uint64 maksimum (kasutamata)
- `block_hash` on tipu räsi; see tuleb `submit_nonce` kutses tagasi saata ja see on aegumise indikaator

### 2. Väline kaevandamine

**Välise kaevandaja kohustused:**
1. Loe plotifaile kettalt
2. Arvuta scoop genereerimisallkirja ja kõrguse põhjal
3. Leia nonce parima tähtajaga
4. Esita sõlmele `submit_nonce` kaudu

**Plotifaili vorming:**
- Põhineb POC2 vormingul (Burstcoin)
- Täiustatud turvaparandustega ja skaleeritavuse täiustustega

**Kaevandaja implementatsioon:** Väline (nt põhineb Scavenger'il)

### 3. Nonce esitamine ja valideerimine

**RPC käsk:** `submit_nonce`

**Parameetrid:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (valikuline)
```

- `raw_quality` on informatiivne: sõlm arvutab kvaliteedi ise uuesti ega kasuta esitatud väärtust
- `coinbase_outputs` on valikuline basseini väljamaksete jaotus, massiiv kujul `{address, amount_sat}`

**Tulemus:** `{ "raw_quality": ..., "poc_time": ... }` (arvutatud kvaliteet ja ajapaindega sepistamisaeg sekundites)

**Valideerimise voog (optimeeritud järjekord):**

#### Samm 1: Kiire vormingu valideerimine
```cpp
// Konto ID: 40 hex tähemärki = 20 baiti
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 hex tähemärki = 32 baiti
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Samm 2: Konteksti hankimine
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Tagastab: height, generation_signature, base_target, block_hash
```

**Lukustamine:** `cs_main` võetakse lühiajaliselt konteksti hankimise ja rahakoti verifitseerimise ajal

#### Samm 3: Konteksti valideerimine
```cpp
// Kõrguse kontroll
if (height != context.height) reject;

// Ploki räsi kontroll
if (block_hash != context.block_hash) reject;

// Genereerimisallkirja kontroll
if (submitted_gen_sig != context.generation_signature) reject;

// Baassihtmärgi kontroll
if (base_target != context.base_target) reject;
```

#### Samm 4: Rahakoti verifitseerimine
```cpp
// Määra efektiivne allkirjastaja (arvestades määranguid)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Kontrolli igast laaditud rahakotist efektiivse allkirjastaja privaatvõtit
// haveAccountKey() tagastab Available, Locked või Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Määrangute tugi:** Plotiomanik võib määrata sepistamisõigused teisele aadressile. Rahakotis peab olema võti efektiivse allkirjastaja jaoks, mitte tingimata plotiomaniku jaoks. Piisab ühest rahakotist, kus võti on saadaval; lukus rahakotist teatatakse eraldi, et operaator saaks selle lahti lukustada.

#### Samm 5: Kompressiooni valideerimine
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Samm 6: Tõestuse valideerimine
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 baiti
    block_height,
    nonce,
    seed,                // 32 baiti
    compression,
    &result             // Väljund: kvaliteet
);
```

**Algoritm:**
1. Dekodeeri genereerimisallkiri hex-ist
2. Arvuta kvaliteet määratud kompressioonitasemel
3. Arvuta töötlemata tähtaeg = quality / base_target (lävendikontrolli ei tehta)
4. Tagasta töötlemata kvaliteediväärtus

**Implementatsioon:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Samm 7: Ajapainde arvutamine
```cpp
// Töötlemata raskusega kohandatud tähtaeg (sekundites)
uint64_t raw_deadline = quality / base_target;

// Ajapaindega tähtaeg (sekundites), tagastatakse kaevandajale väärtusena poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Ajapainde valem:**
```
Y = scale * (X^(1/3))
kus:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Eesmärk:** Teisendab eksponentsiaalse Weibull (kuju k=3) jaotuseks. Väga head lahendused sepistavad hiljem (võrgul on aega oma kettaid skaneerida) ja kehvad lahendused sepistavad varem. See lühendab pikki plokke, säilitades 120-sekundilise keskmise.

**Implementatsioon:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Samm 8: Sepistajale esitamine
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // ainus aegumise indikaator
    coinbase_outputs  // valikuline basseini väljamaksete jaotus (tühi = üks väljund)
);
```

**Järjekorrapõhine disain:**
- Esitamine lisatakse järjekorda (lükatakse tagasi, kui järjekord on täis — `MAX_QUEUE_SIZE` = 1000, viga `"Submission queue is full, please try again later"`)
- RPC tagastab kohe
- Töötaja lõim töötleb asünkroonselt

**Implementatsioon:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Sepistaja järjekorra töötlemine

**Arhitektuur:**
- Üks püsiv töötaja lõim
- FIFO esitamise järjekord
- Sepistamise olekut kaitseb `m_forging_mutex` (kirjutab töötaja lõim, loeb valideerimisest kutsutav kaitsva sepistamise tagasikutse)
- `cs_main` võetakse ainult lühiajaliselt, seda ei hoita kunagi ootamise ajal

**Töötaja lõime põhitsükkel:**
```cpp
while (!shutdown) {
    // 1. Kaitsva sepistamise taotlus (kõrgeim prioriteet)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Kontrolli järjekorras esitamisi
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Oota tähtaega või uut esitamist
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // ärkab vähemalt iga 30 sekundi järel
    }
}
```

**Kaitsev sepistamine:** Kui saabub sama tipu jaoks konkureeriv plokk, kutsub valideerimine registreeritud tagasikutse kaudu välja `TryDefensiveForge()`. Kui lokaalsel lahendusel on parem (madalam) kvaliteet, sepistab töötaja kohe, selle asemel et oma tähtaega oodata, ja sissetulev plokk lükatakse tagasi põhjusega `"pocx-defensive-forge"`. Vaata [Peatükk 5: Ajasünkroniseerimine ja turvalisus](5-timing-security.md#kaitsev-sepistamismehhanism).

**ProcessSubmission loogika:**
```
1. Hangi värske kontekst: GetNewBlockContext(*chainman)

2. Aegumise kontroll (vaikne loobumine):
   - block_hash mittevastavus → loobu (katab kõrguse, gen_sig-i ja ümberkorraldused)

3. Arvuta ajapaindega tähtaeg:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Kvaliteedi võrdlus (madalam = parem):
   - Kui quality >= current_best sama tipu jaoks → loobu

5. Uuenda sepistamise olekut:
   - Tühista olemasolev sepistamine (kui leiti parem)
   - Salvesta: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Arvuta: forge_time = tip_block_time + deadline
   - Salvesta tipu räsi ümberkorralduse tuvastamiseks
```

**Implementatsioon:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Tähtaja ootamine ja ploki sepistamine

**WaitForDeadlineOrNewSubmission:**

**Ootamise tingimused:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Kui tähtaeg saabub - värske konteksti valideerimine:**
```
1. Hangi praegune kontekst: GetNewBlockContext(*chainman)

2. Tipu räsi valideerimine (katab kõrguse, gen_sig-i ja ümberkorraldused):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Baassihtmärgi äärjuht:
   if (forging_base_target != current_base_target) {
       // Arvuta tähtaeg ümber uue baassihtmärgiga
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Oota uuesti
   }

4. Kõik kehtib → ForgeBlock()
```

**ForgeBlock protsess:**

```
1. Määra efektiivne allkirjastaja (määrangute tugi):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Loo coinbase skript:
   coinbase_script = P2WPKH(effective_signer);  // Maksab efektiivsele allkirjastajale

3. Loo ploki mall:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Valikuline basseini väljamaksete jaotus:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // ülejääk efektiivsele allkirjastajale

5. Lisa PoCX tõestus:
   block.pocxProof.account_id = plot_address;    // Algne plotiaadress
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Arvuta Merkle juur ümber:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Ainult kaitsva sepistamise korral: nihuta nTime edasi algse tähtajani (enne allkirjastamist)

8. Allkirjasta plokk (wallet->signPoCXBlock):
   // Kasuta efektiivse allkirjastaja võtit (võib erineda plotiomanikust)
   block.vchPubKey = effective_signer_pubkey;    // määratakse esimesena, ploki räsi katab selle
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Esita ahelale:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Tulemuse käsitlemine:
   if (accepted) {
       log_success();
       reset_forging_state();  // Valmis järgmiseks plokiks
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Implementatsioon:**
- Orkestreerimine: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Sammud 1-6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Allkirjastamine: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Põhilised disainiotsused:**
- Coinbase maksab vaikimisi efektiivsele allkirjastajale (üks väljund, austab määranguid); valikuline `coinbase_outputs` jaotus maksab loetletud väljunditele ja saadab ülejäägi efektiivsele allkirjastajale. Coinbase'i sihtkohta konsensus ei jõusta
- Tõestus sisaldab algset plotiaadressi (valideerimiseks)
- Allkiri efektiivse allkirjastaja võtmega (omandi tõestus)
- Malli loomine kaasab automaatselt mempool'i tehinguid

---

## Ploki valideerimine

### Sissetuleva ploki valideerimise voog

Kui plokk saadakse võrgust või esitatakse lokaalselt, läbib see valideerimise mitmes etapis:

### Etapp 1: Päise valideerimine (CheckBlockHeader)

**Kontekstivaba valideerimine:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX valideerimine (kui ENABLE_POCX on defineeritud, fCheckPOW on seatud ja kõrgus > 0):**

1. **Allkirja valideerimine**: Verifitseeri ploki allkiri `VerifyPoCXBlockCompactSignature()` kaudu (viga: `"bad-pocx-sig"`)
2. **Kompressioonivahemiku kontroll**: Verifitseeri, et `compression` on `GetPoCXCompressionBounds()` piirides (viga: `"bad-pocx-compression"`)
3. **Mahtutõestus**: Täielik PoC tõestuse valideerimine `ValidateProofOfCapacity()` kaudu (viga: `"bad-pocx-proof"`)
4. **Kvaliteedi vastavus**: Esitatud kvaliteet peab vastama arvutatud kvaliteedile (viga: `"bad-pocx-quality-mismatch"`)

Sammud 3 ja 4 jäetakse vahele, kui `skip_pocx_proof` on seatud, st päise tõestus on juba valideeritud (pakkvalideerimine päiste sünkroniseerimise ajal, `src/pocx/consensus/batch_validation.cpp`). Regtestis aktsepteeritakse nende asemel deterministlikku sünteetilist tõestust (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Implementatsioon:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Etapp 2: Ploki valideerimine (CheckBlock)

**Valideerib:**
- Merkle juure korrektsust
- Tehingute kehtivust
- Coinbase nõudeid
- Ploki suuruse piiranguid
- Standardseid Bitcoin konsensusreegleid

**Implementatsioon:** `src/validation.cpp:CheckBlock()`

### Etapp 3: Kontekstuaalne päise valideerimine (ContextualCheckBlockHeader)

**PoCX-spetsiifiline valideerimine:**

```cpp
#ifdef ENABLE_POCX
    // Samm 1: Valideeri ploki kõrgus
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Samm 2: Valideeri genereerimisallkiri
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Samm 3: Valideeri baassihtmärk
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Samm 4: Ajatempel ei ole liiga kaugel tulevikus (MAX_FUTURE_BLOCK_TIME = 15 sekundit)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Samm 5: Ajatempel ei liigu tagasi
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Samm 6: Verifitseeri tähtaja ajastus (ajapaindega tähtaeg <= möödunud aeg)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Samm 7: Kaitsev sepistamine (ei ole kehtivusreegel, partnerit ei karistata)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Valideerimise sammud:**
1. **Kõrgus:** Peab olema eelmine kõrgus + 1
2. **Genereerimisallkiri:** Peab vastama eelmisest plokist arvutatud väärtusele
3. **Baassihtmärk:** Peab vastama eelmisest plokist eelarvutatud väärtusele
4. **Tuleviku piir:** Ajatempel on lokaalsest kellast kõige rohkem 15 sekundit ees
5. **Monotoonne aeg:** Ajatempel ei ole varasem kui eelmise ploki oma
6. **Tähtaja ajastus:** Ajapaindega tähtaeg peab olema ≤ möödunud aeg
7. **Kaitsev sepistamine:** Plokist keeldutakse, kui lokaalsel sepistajal on sama tipu jaoks parem lahendus (vaata [Peatükk 5](5-timing-security.md#kaitsev-sepistamismehhanism))

**Implementatsioon:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Etapp 4: Ploki ühendamine (ConnectBlock)

**Täielik kontekstuaalne valideerimine:**

```cpp
#ifdef ENABLE_POCX
    // Laiendatud allkirja valideerimine määrangute toega
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Laiendatud allkirja valideerimine:**
1. Soorita põhiline allkirja valideerimine
2. Ekstrakteeri konto ID taastatud pubkey-st
3. Hangi efektiivne allkirjastaja plotiaadressi jaoks: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Verifitseeri, et pubkey konto vastab efektiivsele allkirjastajale

**Määrangute loogika:**
```cpp
// Puhas funktsioon: kutsuja lahendab määrangu
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) kaudu ja annab selle edasi
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Tagasta määratud allkirjastaja
    }

    return plotAddress;  // Määrangut pole - plotiomanik allkirjastab
}
```

**Implementatsioon:**
- Ühendamine: `src/validation.cpp:ConnectBlock()`
- Laiendatud valideerimine: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Määrangute loogika: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Etapp 5: Ahela aktiveerimine

**ProcessNewBlock voog:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Valideeri ja salvesta kettale
    2. ActivateBestChain → Uuenda ahela tippu, kui see on parim ahel
    3. Teavita võrku uuest plokist
```

**Implementatsioon:** `src/validation.cpp:ProcessNewBlock()`

### Valideerimise kokkuvõte

**Täielik valideerimise tee:**
```
Ploki vastuvõtmine
    ↓
CheckBlockHeader (allkiri, kompressioon, PoC tõestus, kvaliteedi vastavus)
    ↓
CheckBlock (tehingud, merkle)
    ↓
ContextualCheckBlockHeader (kõrgus, gen sig, baassihtmärk, tähtaeg)
    ↓
ConnectBlock (laiendatud allkiri määrangutega, oleku üleminekud)
    ↓
ActivateBestChain (ümberkorralduste käsitlemine, ahela laiendamine)
    ↓
Võrgulevik
```

---

## Määrangute süsteem

### Ülevaade

Määrangud võimaldavad plotiomanikel delegeerida sepistamisõigused teistele aadressidele, säilitades samal ajal plotiomandi.

**Kasutusjuhud:**
- Basseinikaevandamine (plotid määratakse basseini aadressile)
- Külm hoiustamine (kaevandamisvõti eraldi plotiomandist)
- Mitme osapoolega kaevandamine (jagatud infrastruktuur)

### Määrangute arhitektuur

**OP_RETURN-ainult disain:**
- Määranguid hoitakse OP_RETURN väljundites (pole UTXO-d)
- Pole kulutamisnõudeid (pole tolmu, pole tasusid hoidmise eest)
- Jälgitakse CCoinsViewCache laiendatud olekus
- Aktiveeritakse pärast viivitusperioodi (vaikimisi: 30 plokki; 4 regtestis)

**Määrangute olekud:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Määrangut pole
    ASSIGNING = 1,   // Määrang ootab aktiveerimist (viivitusperiood)
    ASSIGNED = 2,    // Määrang aktiivne, sepistamine lubatud
    REVOKING = 3,    // Tühistamine ootab (viivitusperiood, endiselt aktiivne)
    REVOKED = 4      // Tühistamine lõppenud, määrang enam mitte aktiivne
};
```

### Määrangute loomine

**Tehingu vorming:**
```cpp
Transaction {
    inputs: [...]  // vähemalt üks P2WPKH sisend plotiaadressilt (tõestab omandi)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // üks 44-baidine push (ASSIGNMENT_MARKER)
    ]
}
```

**Valideerimisreeglid:**
1. Sisend peab olema allkirjastatud plotiomaniku poolt (tõestab omandi): P2WPKH sisend plotiaadressilt, allkirjastatud lihtsa SIGHASH_ALL-iga
2. OP_RETURN sisaldab kehtivaid määrangu andmeid
3. Plott peab olema UNASSIGNED või REVOKED
4. Pole duplikaatmääranguid ootamas mempool'is ning plokis on ploti kohta kõige rohkem üks määrang
5. Minimaalne tehingutasu makstud

**Aktiveerimine:**
- Määrang saab ASSIGNING oleku kinnitamise kõrgusel
- Saab ASSIGNED oleku pärast viivitusperioodi (4 plokki regtest, 30 plokki mainnet)
- Viivitus takistab kiireid ümberseadistusi plokkide võidujooksude ajal

**Implementatsioon:** `src/pocx/assignments/opcodes.h`, valideerimine ConnectBlock'is

### Määrangute tühistamine

**Tehingu vorming:**
```cpp
Transaction {
    inputs: [...]  // vähemalt üks P2WPKH sisend plotiaadressilt (tõestab omandi)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // üks 24-baidine push (REVOCATION_MARKER)
    ]
}
```

**Valideerimisreeglid:**
1. Sama omanditõestus nagu määrangute puhul
2. Plott peab olema ASSIGNED (viga: `"cannot-revoke-inactive"`); määrangut, mis on alles aktiveerimise viivituses, ei saa tühistada
3. Plokis on ploti kohta kõige rohkem üks tühistamine ja see ei tohi olla samas plokis selle ploti määranguga

**Tulemus:**
- Olek läheb üle REVOKING-ks
- Pärast `nForgingRevocationDelay` plokki (720 mainnet, 8 regtest) läheb olek üle REVOKED-ks
- Plotiomanik saab uuesti sepistada pärast tühistamise jõustumist
- Seejärel saab luua uue määrangu

### Määrangute valideerimine kaevandamise ajal

**Efektiivse allkirjastaja määramine:**
```cpp
// submit_nonce valideerimisel
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Ploki sepistamisel
coinbase_script = P2WPKH(effective_signer);  // Tasu läheb vaikimisi siia

// Ploki allkirjastamisel
signature = effective_signer_key.SignCompact(hash);  // Peab allkirjastama efektiivse allkirjastajaga
```

**Ploki valideerimine:**
```cpp
// VerifyPoCXBlockCompactSignature'is (laiendatud)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Põhiomadused:**
- Tõestus sisaldab alati algset plotiaadressi
- Allkiri peab olema efektiivselt allkirjastajalt
- Coinbase maksab vaikimisi efektiivsele allkirjastajale (valikuline `coinbase_outputs` jaotus, ülejääk efektiivsele allkirjastajale; konsensus seda ei jõusta)
- Valideerimine kasutab määrangu olekut ploki kõrgusel

---

## Võrgulevik

### Ploki teadaanne

**Standardne Bitcoin P2P protokoll:**
1. Sepistatud plokk esitatakse `ProcessNewBlock()` kaudu
2. Plokk valideeritakse ja lisatakse ahelale
3. Võrgu teavitus: `m_options.signals->BlockConnected()`
4. P2P kiht edastab ploki teistele sõlmedele

**Implementatsioon:** Standardne Bitcoin Core net_processing

### Ploki edastamine

**Kompaktsed plokid (BIP 152):**
- Kasutatakse tõhusaks ploki levitamiseks
- Algselt saadetakse ainult tehingu ID-d
- Partnerid küsivad puuduvaid tehinguid

**Täieliku ploki edastamine:**
- Varuvõimalus, kui kompaktsed plokid ebaõnnestuvad
- Täielikud ploki andmed edastatakse

### Ahela ümberkorraldused

**Ümberkorralduse käsitlemine:**
```cpp
// Sepistaja töötaja lõimes
if (current_tip_hash != stored_tip_hash) {
    // Ahela ümberkorraldus tuvastatud
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Plokiahela tasemel:**
- Standardne Bitcoin Core ümberkorralduse käsitlemine
- Parim ahel määratakse chainwork'i järgi
- Lahtiühendatud plokid tagastatakse mempool'i

---

## Tehnilised detailid

### Deadlock'i ennetamine

**ABBA deadlock'i muster (ennetatud):**
```
Lõim A: cs_main → cs_wallet
Lõim B: cs_wallet → cs_main
```

**Lahendus:**
1. **submit_nonce:** `cs_main` võetakse kaks korda lühiajaliselt, seda ei hoita kunagi tõestuse valideerimise ajal
   - `GetNewBlockContext()` käsitleb lukustamist sisemiselt
   - Teine lühike haaramine määrangu otsinguks
   - Kogu valideerimine enne sepistajale esitamist

2. **Sepistaja:** Järjekorrapõhine arhitektuur
   - Üks töötaja lõim (liidetakse sulgemisel)
   - Värske kontekst igal juurdepääsul
   - `cs_main` võetakse ainult lühikesteks tipu päringuteks, mitte kunagi `cs_wallet`-i hoides

3. **Rahakoti kontrollid:** Tehakse enne kulukaid operatsioone
   - Varane tagasilükkamine, kui võtit pole
   - Eraldi plokiahela oleku juurdepääsust

### Jõudluse optimeerimised

**Kiire ebaõnnestumine valideerimisel:**
```
1. Vormingu kontrollid (kohesed)
2. Konteksti valideerimine (kerge)
3. Rahakoti verifitseerimine (lokaalne)
4. Tõestuse valideerimine (kulukas SIMD)
```

**Üks konteksti hankimine:**
- Üks `GetNewBlockContext()` kutse esitamise kohta
- Vahemälu tulemused mitmeks kontrolliks
- Veel üks lühike cs_main haaramine (määrangu otsing RPC-s, tipu aeg sepistajas)

**Järjekorra tõhusus:**
- Kerge esitamise struktuur
- Pole base_target/deadline'i järjekorras (arvutatakse värskelt ümber)
- Minimaalne mälu jalajälg

### Aegumise käsitlemine

**"Rumala" sepistaja disain:**
- Pole valideerimisliidese sündmuste tellimusi (ainus haak on päise valideerimisest kutsutav kaitsva sepistamise tagasikutse)
- Laisk valideerimine vajadusel
- Vaikne loobumine aegunud esitamistest

**Eelised:**
- Lihtne arhitektuur
- Pole keerukat sünkroniseerimist
- Vastupidav äärjuhtudele

**Käsitletud äärjuhud:**
- Tipu räsi muutused (uus plokk, uus kõrgus, uus genereerimisallkiri) → loobu
- Baassihtmärgi muutused → arvuta tähtaeg ümber
- Ümberkorraldused → lähtesta sepistamise olek

### Krüptograafilised detailid

**Genereerimisallkiri:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Ploki allkirja räsi:**
```cpp
// Kasutab HashWriterit (topelt-SHA256) Bitcoini serialiseerimisega (pikkuse prefiksiga stringid)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // topelt-SHA256
```

**Kompaktne allkirja vorming:**
- 65 baiti: [taastamise_id][r][s]
- Võimaldab avaliku võtme taastamist
- Kasutatakse ruumi kokkuhoiuks

**Konto ID:**
- 20-baidine HASH160 kompresseeritud avalikust võtmest
- Sama 20-baidine võtmeräsi mis P2WPKH tunnistajaprogrammis; PoCX aktsepteerib ainult P2WPKH (bech32) aadresse

### Teadaolevad piirangud

1. Pole jõudluse mõõdikuid (esitamise määrad, tähtaegade jaotused)
2. Pole detailset vigade kategoriseerimist kaevandajatele
3. Piiratud sepistaja oleku päringud (praegune tähtaeg, järjekorra sügavus)

---

## Koodi viited

**Põhiimplementatsioonid:**
- RPC liides: `src/pocx/rpc/mining.cpp`
- Sepistaja järjekord: `src/pocx/mining/scheduler.cpp`
- Tõestuse valideerimine: `src/pocx/consensus/proof.cpp`
- Allkirja valideerimine: `src/pocx/consensus/signature.cpp`
- Ajapaine: `src/pocx/algorithms/time_bending.cpp`
- Ploki valideerimine: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Määrangute loogika: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Konteksti haldamine: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Andmestruktuurid:**
- Ploki vorming: `src/primitives/block.h`
- Konsensuse parameetrid: `src/consensus/params.h`
- Määrangute jälgimine: `src/coins.h` (CCoinsViewCache laiendused)

---

## Lisa: Algoritmide spetsifikatsioonid

### Ajapainde valem

**Matemaatiline definitsioon:**
```
raw_deadline = quality / base_target  (töötlemata)

time_bended_deadline = scale * (raw_deadline)^(1/3)

kus:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Implementatsioon:**
- Püsipunktaritmeetika (Q42 vorming)
- Ainult täisarvu kuupjuure arvutamine
- Optimeeritud 256-bit aritmeetikaks

### Kvaliteedi arvutamine

**Protsess:**
1. Tuleta scoop'i indeks (0–4095) genereerimisallkirjast ja kõrgusest
2. Hangi nonce'i see scoop väidetaval skaleerimistasemel: kaevandaja loeb selle plotist, valideerija genereerib selle uuesti (2^tase baas-nonce'i XOR)
3. Räsi: `Shabal256Lite(scoop_data, generation_signature)`
4. Tulemus ongi kvaliteet (madalam on parem)

**Skaleerimine:**
- Tase X0: POC2 baastase (teoreetiline)
- Tase X1: XOR-transponeeri baastase
- Tase Xn: 2^(n-1) × X1 töö manustatud
- Kõrgem skaleerimine = rohkem ploti genereerimise tööd

### Baassihtmärgi kohandamine

**Kohandamine igal plokil:**
1. Arvuta hiljutiste baassihtmärkide libisev keskmine
2. Arvuta tegelik ajavahemik vs siht-ajavahemik libiseva akna jaoks
3. Kohanda baassihtmärki proportsionaalselt
4. Piira, et takistada ekstreemseid kõikumisi

**Valem:**
```
avg_base_target = moving_average(hiljutised baassihtmärgid)

// Hübriidkorrektsioon: seinakella aeg, kohandatud painutatud tähtaegadega
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = akna iga ploki quality / base_target (selle töötlemata, painutamata tähtaeg)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // mitte kunagi kergem kui geneesis
new_base_target = max(new_base_target, 1)
```

Geneesisele järgnev plokk kasutab geneesise baassihtmärki muutmata kujul.

---

*See dokumentatsioon kajastab PoCX konsensuse implementatsiooni versiooni v31.3.1-pocx (detsember 2026) seisuga.*

---

[← Eelmine: Plotivorming](2-plot-format.md) | [📘 Sisukord](index.md) | [Järgmine: Sepistamismäärangud →](4-forging-assignments.md)
