[← Edellinen: Plottimuoto](2-plot-format.md) | [📘 Sisällysluettelo](index.md) | [Seuraava: Forging-delegoinnit →](4-forging-assignments.md)

---

# Luku 3: Bitcoin-PoCX Konsensus ja louhintaprosessi

PoCX (Proof of Capacity neXt generation) -konsensusmekanismin ja louhintaprosessin täydellinen tekninen määrittely integroituna Bitcoin Coreen.

---

## Sisällysluettelo

1. [Yleiskatsaus](#yleiskatsaus)
2. [Konsensusarkkitehtuuri](#konsensusarkkitehtuuri)
3. [Louhintaprosessi](#louhintaprosessi)
4. [Lohkon validointi](#lohkon-validointi)
5. [Delegointijärjestelmä](#delegointijärjestelmä)
6. [Verkkopropagaatio](#verkkopropagaatio)
7. [Tekniset yksityiskohdat](#tekniset-yksityiskohdat)
8. [Liite: Algoritmimäärittelyt](#liite-algoritmimäärittelyt)

---

## Yleiskatsaus

Bitcoin-PoCX toteuttaa puhtaan Proof of Capacity -konsensusmekanismin täydellisenä korvaajana Bitcoinin Proof of Workille. Tämä on uusi ketju ilman taaksepäin yhteensopivuusvaatimuksia.

**Keskeiset ominaisuudet:**
- **Energiatehokas:** Louhinta käyttää esigeneroituja plottitiedostoja laskennallisen tiivistämisen sijaan
- **Aikataivutetut deadlinet:** Jakauman muunnos (eksponentiaalinen→Weibull, muoto k=3) pienentää lohkoajan varianssia ja säilyttää 120 sekunnin keskiarvon
- **Delegointituki:** Plotin omistajat voivat delegoida forging-oikeudet muille osoitteille
- **Natiivi C++-integraatio:** Kryptografiset algoritmit toteutettu C++:lla konsensusvalidointia varten

**Louhintavirta:**
```
Ulkoinen louhija → get_mining_info → Laske nonce → submit_nonce →
Forger-jono → Deadlinen odotus → Lohkon forging → Verkkopropagaatio →
Lohkon validointi → Ketjun laajennus
```

---

## Konsensusarkkitehtuuri

### Lohkorakenne

PoCX-lohkot laajentavat Bitcoinin lohkorakennetta lisäkonsensuskentillä:

```cpp
struct PoCXProof {
    std::array<uint8_t, 32> seed;             // Plotin seed (32 tavua)
    std::array<uint8_t, 20> account_id;       // Plotin osoite (20-tavuinen hash160)
    uint32_t compression;                     // Skaalaustaso; oltava lohkon korkeuden mukaisella välillä [minimi, tavoite] (nyt 1-2, enintään 7)
    uint64_t nonce;                           // Louhinnan nonce (64-bittinen)
    uint64_t quality;                         // Väitetty laatu (PoC-tiivisteen tuloste)
};

class CBlockHeader {
    // Vakio Bitcoin-kentät
    int32_t nVersion;
    uint256 hashPrevBlock;
    uint256 hashMerkleRoot;
    uint32_t nTime;

    // PoCX-konsensuskentät (korvaavat nBits ja nNonce)
    int nHeight;                              // Lohkon korkeus (kontekstivapaa validointi)
    uint256 generationSignature;              // Generoinnin allekirjoitus (louhinnan entropia)
    uint64_t nBaseTarget;                     // Vaikeusparametri (käänteinen vaikeus)
    PoCXProof pocxProof;                      // Louhintatodiste

    // Lohkon allekirjoituskentät
    std::array<uint8_t, 33> vchPubKey;        // Pakattu julkinen avain (33 tavua)
    std::array<uint8_t, 65> vchSignature;     // Kompakti allekirjoitus (65 tavua)
};

class CBlock : public CBlockHeader {
    std::vector<CTransactionRef> vtx;         // Transaktiot
};
```

**Huomautus:** Allekirjoitus (`vchSignature`) on poissuljettu lohkon tiivisteen laskennasta muunneltavuuden estämiseksi.

**Toteutus:** `src/primitives/block.h`

### Generoinnin allekirjoitus

Generoinnin allekirjoitus luo louhinnan entropian ja estää esilaskentahyökkäykset.

**Laskenta:**
```
generationSignature = dSHA256(prev_generationSignature || prev_account_id_20bytes)
```

**Genesis-lohko:** Käyttää kovakoodattua alkuperäistä generoinnin allekirjoitusta

**Toteutus:** `src/pocx/consensus/difficulty.cpp:GetNextGenerationSignature()` (kutsutaan tiedostosta `src/pocx/mining/block_context.cpp:GetNewBlockContext()`)

### Perustavoite (vaikeus)

Perustavoite on vaikeuden käänteisluku – korkeammat arvot tarkoittavat helpompaa louhintaa.

**Säätöalgoritmi:**
- Tavoitelohkoaika: 120 sekuntia (kaikki verkot)
- Säätöväli: Jokainen lohko
- Käyttää viimeaikaisten perustavoitteiden liukuvaa keskiarvoa
- Rajoitettu estämään äärimmäiset vaikeuden heilahtelut

**Toteutus:** `src/pocx/consensus/difficulty.cpp:GetNextBaseTarget()` (lasketaan tiedostossa `src/node/blockstorage.cpp`, kun lohkoindeksin merkintä luodaan, ja tallennetaan välimuistiin kenttään `CBlockIndex::nNextBaseTarget`); ikkunan koko tiedostossa `src/consensus/params.h`

### Skaalaustasot

PoCX tukee skaalautuvaa proof-of-workia plottitiedostoissa skaalaustason (Xn) kautta.

Koodissa, RPC-kentissä ja virheiden nimissä skaalaustasosta käytetään nimeä *compression* (`compression`, `minimum_compression_level`, `nPoCXMinCompression`). Sanat tarkoittavat samaa asiaa.

**Dynaamiset rajat:**
```cpp
struct PoCXCompressionBounds {
    uint32_t nPoCXMinCompression;     // Vähimmäishyväksytty taso
    uint32_t nPoCXTargetCompression;  // Suositeltu taso
};
```

**Skaalauksen kasvatusaikataulu:**
- Puolittumisissa 1, 3, 7, 15 ja 31 (noin vuosina 4, 12, 28, 60 ja 124) sekä vähimmäis- että tavoitetaso nousevat yhdellä
- Ylläpitää turvamarginaalia plotin luomis- ja hakukustannusten välillä
- Maksimiskaalaustaso: 7 (tavoite = minimi + 1, ja minimin yläraja on 6)

**Toteutus:** `src/pocx/consensus/params.cpp:GetPoCXCompressionBounds()`

---

## Louhintaprosessi

### 1. Louhintatietojen haku

**RPC-komento:** `get_mining_info`

**Prosessi:**
1. Kutsu `GetNewBlockContext(chainman)` hakeaksesi nykyisen lohkoketjun tilan
2. Laske dynaamiset pakkausrajat nykyiselle korkeudelle
3. Palauta louhintaparametrit

**Vastaus:**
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

Vain PoCX-kohtaiset kentät on esitetty. Vastaus sisältää myös tavalliset `getmininginfo`-kentät: `blocks`, `pooledtx`, `blockmintxfee`, `chain`, `warnings` sekä valinnaisesti `currentblockweight`, `currentblocktx`, `signet_challenge`.

**Toteutus:** `src/pocx/rpc/mining.cpp:get_mining_info()`

**Huomautukset:**
- `cs_main` pidetään lukittuna koko kutsun ajan
- `target_quality` on aina uint64-maksimiarvo (ei käytössä)
- `block_hash` on kärjen tiiviste; se on palautettava sellaisenaan `submit_nonce`-kutsussa, ja se toimii vanhentumisen osoittimena

### 2. Ulkoinen louhinta

**Ulkoisen louhijan vastuut:**
1. Lue plottitiedostot levyltä
2. Laske scoop generoinnin allekirjoituksen ja korkeuden perusteella
3. Etsi nonce parhaalla deadlinella
4. Lähetä solmulle `submit_nonce`-komennolla

**Plottitiedostomuoto:**
- Perustuu POC2-muotoon (Burstcoin)
- Parannettu turvallisuuskorjauksilla ja skaalautuvuusparannuksilla

**Louhijatoteutus:** Ulkoinen (esim. perustuu Scavengeriin)

### 3. Noncen lähetys ja validointi

**RPC-komento:** `submit_nonce`

**Parametrit:**
```
block_hash, height, generation_signature, base_target, account_id, seed, nonce, compression, raw_quality,
coinbase_outputs (valinnainen)
```

- `raw_quality` on ohjeellinen: solmu laskee laadun uudelleen eikä käytä lähetettyä arvoa
- `coinbase_outputs` on valinnainen poolin maksunjako, taulukko muotoa `{address, amount_sat}`

**Tulos:** `{ "raw_quality": ..., "poc_time": ... }` (laskettu laatu ja aikataivutettu forging-aika sekunteina)

**Validointivirta (optimoitu järjestys):**

#### Vaihe 1: Nopea muotovalidointi
```cpp
// Tilitunniste: 40 heksamerkkiä = 20 tavua
if (account_id.length() != 40 || !IsHex(account_id)) reject;

// Seed: 64 heksamerkkiä = 32 tavua
if (seed.length() != 64 || !IsHex(seed)) reject;
```

#### Vaihe 2: Kontekstin hankinta
```cpp
auto context = pocx::mining::GetNewBlockContext(chainman);
// Palauttaa: height, generation_signature, base_target, block_hash
```

**Lukitus:** `cs_main` hankitaan lyhyesti kontekstin hankinnan ja lompakon varmennuksen ajaksi

#### Vaihe 3: Kontekstin validointi
```cpp
// Korkeuden tarkistus
if (height != context.height) reject;

// Lohkon tiivisteen tarkistus
if (block_hash != context.block_hash) reject;

// Generoinnin allekirjoituksen tarkistus
if (submitted_gen_sig != context.generation_signature) reject;

// Perustavoitteen tarkistus
if (base_target != context.base_target) reject;
```

#### Vaihe 4: Lompakon varmennus
```cpp
// Määritä tehollinen allekirjoittaja (huomioiden delegoinnit)
effective_signer = GetEffectiveSigner(plot_address, height,
                                      view.GetForgingAssignment(plot_address, height));

// Tarkista jokaisesta ladatusta lompakosta tehollisen allekirjoittajan yksityinen avain
// haveAccountKey() palauttaa Available, Locked tai Absent
for (wallet : wallets) availability = wallet->haveAccountKey(effective_signer);
if (availability == Locked) reject;   // RPC_WALLET_UNLOCK_NEEDED
if (availability == Absent) reject;   // "No private key available for effective signer ..."
```

**Delegointituki:** Plotin omistaja voi delegoida forging-oikeudet toiselle osoitteelle. Lompakolla on oltava avain teholliselle allekirjoittajalle, ei välttämättä plotin omistajalle. Yksi lompakko, jossa avain on käytettävissä, riittää; lukittu lompakko ilmoitetaan erikseen, jotta operaattori voi avata sen.

#### Vaihe 5: Pakkauksen validointi
```cpp
auto bounds = GetPoCXCompressionBounds(height, halving_interval);
if (compression < bounds.nPoCXMinCompression || compression > bounds.nPoCXTargetCompression)
    reject;
```

#### Vaihe 6: Todisteen validointi
```cpp
bool success = pocx_validate_block(
    generation_signature_hex,
    base_target,
    account_payload,     // 20 tavua
    block_height,
    nonce,
    seed,                // 32 tavua
    compression,
    &result             // Tuloste: laatu
);
```

**Algoritmi:**
1. Pura generoinnin allekirjoitus heksasta
2. Laske laatu määritetyllä pakkaustasolla
3. Laske raaka deadline = quality / base_target (ei kynnystarkistusta)
4. Palauta raaka laatuarvo

**Toteutus:** `src/pocx/consensus/proof.cpp:pocx_validate_block()`

#### Vaihe 7: Time Bendingin laskenta
```cpp
// Raaka vaikeussäädetty deadline (sekunteja)
uint64_t raw_deadline = quality / base_target;

// Aikataivutettu deadline (sekunteja), palautetaan louhijalle kentässä poc_time
uint64_t poc_time = CalculateTimeBendedDeadline(
    quality, base_target, target_spacing
);
```

**Time Bending -kaava:**
```
Y = scale * (X^(1/3))
missä:
  X = quality / base_target
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Tarkoitus:** Muuntaa eksponentiaalijakauman Weibull (muoto k=3) -jakaumaksi. Erittäin hyvät ratkaisut forgataan myöhemmin (verkolla on aikaa skannata levynsä) ja huonot ratkaisut aikaisemmin. Tämä lyhentää pitkiä lohkoja ja säilyttää 120 sekunnin keskiarvon.

**Toteutus:** `src/pocx/algorithms/time_bending.cpp:CalculateTimeBendedDeadline()`

#### Vaihe 8: Lähetys forgerille
```cpp
g_pocx_scheduler->SubmitNonce(
    account_id,
    seed,
    nonce,
    raw_quality,
    compression,
    block_hash,       // ainoa vanhentumisen osoitin
    coinbase_outputs  // valinnainen poolin maksunjako (tyhjä = yksi tuloste)
);
```

**Jonopohjaisuus:**
- Lähetys lisätään jonoon (hylätään, jos jono on täynnä — `MAX_QUEUE_SIZE` = 1000, virhe `"Submission queue is full, please try again later"`)
- RPC palaa välittömästi
- Työsäie käsittelee asynkronisesti

**Toteutus:** `src/pocx/rpc/mining.cpp:submit_nonce()`

### 4. Forger-jonon käsittely

**Arkkitehtuuri:**
- Yksi pysyvä työsäie
- FIFO-lähetysjono
- Forging-tilaa suojaa `m_forging_mutex` (työsäie kirjoittaa, validoinnista kutsuttava puolustavan forgingin takaisinkutsu lukee)
- `cs_main` otetaan vain lyhyesti, eikä sitä koskaan pidetä odotuksen aikana

**Työsäikeen pääsilmukka:**
```cpp
while (!shutdown) {
    // 1. Puolustavan forgingin pyyntö (korkein prioriteetti)
    if (defensive_forge_requested) {
        ForgeBlock(/*defensive=*/true);
        reset_forging_state();
        continue;
    }

    // 2. Tarkista jonossa olevat lähetykset
    if (has_submission) {
        ProcessSubmission(submission);
        continue;
    }

    // 3. Odota deadlinea tai uutta lähetystä
    if (has_forging_state) {
        WaitForDeadlineOrNewSubmission();
    } else {
        WaitForNewSubmission();  // herää vähintään 30 sekunnin välein
    }
}
```

**Puolustava forging:** Kun samalle kärjelle saapuu kilpaileva lohko, validointi kutsuu `TryDefensiveForge()`-funktiota rekisteröidyn takaisinkutsun kautta. Jos paikallisen ratkaisun laatu on parempi (pienempi), työsäie forgaa välittömästi deadlinensa odottamisen sijaan, ja saapuva lohko hylätään syyllä `"pocx-defensive-forge"`. Katso [Luku 5: Aikasynkronointi ja turvallisuus](5-timing-security.md#puolustava-forging-mekanismi).

**ProcessSubmission-logiikka:**
```
1. Hae tuore konteksti: GetNewBlockContext(*chainman)

2. Vanhentumistarkistus (hiljainen hylkäys):
   - block_hash ei täsmää → hylkää (kattaa korkeuden, gen_sigin ja reorgit)

3. Laske aikataivutettu deadline:
   deadline = CalculateTimeBendedDeadline(quality, base_target, target_spacing)

4. Laadun vertailu (pienempi = parempi):
   - Jos quality >= current_best samalle kärjelle → hylkää

5. Päivitä forging-tila:
   - Peruuta olemassa oleva forging (jos parempi löytyi)
   - Tallenna: account_id, seed, nonce, quality, compression, coinbase_outputs, deadline, base_target
   - Laske: forge_time = tip_block_time + deadline
   - Tallenna kärjen tiiviste reorg-tunnistusta varten
```

**Toteutus:** `src/pocx/mining/scheduler.cpp:ProcessSubmission()`

### 5. Deadlinen odotus ja lohkon forging

**WaitForDeadlineOrNewSubmission:**

**Odotuskondiot:**
```cpp
condition_variable.wait_until(forge_time, [&] {
    return shutdown ||
           defensive_forge_requested ||
           !submission_queue.empty() ||
           forging_cancelled;
});
```

**Kun deadline saavutetaan – tuoreen kontekstin validointi:**
```
1. Hae nykyinen konteksti: GetNewBlockContext(*chainman)

2. Kärjen tiivisteen validointi (kattaa korkeuden, gen_sigin ja reorgit):
   if (forging_tip_block_hash != current_block_hash) {
       reset_forging_state();
       return;
   }

3. Perustavoitteen reunatapaus:
   if (forging_base_target != current_base_target) {
       // Laske deadline uudelleen uudella perustavoitteella
       new_deadline = CalculateTimeBendedDeadline(quality, new_base_target, target_spacing);
       update_forge_time(new_deadline);
       return; // Odota uudelleen
   }

4. Kaikki kelvollisia → ForgeBlock()
```

**ForgeBlock-prosessi:**

```
1. Määritä tehollinen allekirjoittaja (delegointituki):
   effective_signer = GetEffectiveSigner(plot_address, height,
                                         view.GetForgingAssignment(plot_address, height));

2. Luo coinbase-skripti:
   coinbase_script = P2WPKH(effective_signer);  // Maksaa teholliselle allekirjoittajalle

3. Luo lohkopohja:
   options.coinbase_output_script = coinbase_script;
   options.use_mempool = true;
   options.include_dummy_extranonce = true;
   template = mining->createNewBlock(options);

4. Valinnainen poolin maksunjako:
   if (!coinbase_outputs.empty())
       ApplyCoinbaseOutputs(block, coinbase_outputs, effective_signer);  // loppuosa teholliselle allekirjoittajalle

5. Lisää PoCX-todiste:
   block.pocxProof.account_id = plot_address;    // Alkuperäinen plotin osoite
   block.pocxProof.seed = seed;
   block.pocxProof.nonce = nonce;
   block.pocxProof.quality = quality;
   block.pocxProof.compression = compression;

6. Laske merkle-juuri uudelleen:
   block.hashMerkleRoot = BlockMerkleRoot(block);

7. Vain puolustavassa forgingissa: siirrä nTime eteenpäin alkuperäiseen deadlineen (ennen allekirjoitusta)

8. Allekirjoita lohko (wallet->signPoCXBlock):
   // Käytä tehollisen allekirjoittajan avainta (voi erota plotin omistajasta)
   block.vchPubKey = effective_signer_pubkey;    // asetetaan ensin, lohkon tiiviste kattaa sen
   hash = PoCXBlockSignatureHash(block.GetHash());
   key.SignCompact(hash, signature);
   block.vchSignature = signature;

9. Lähetä ketjuun:
   chainman->ProcessNewBlock(block, force=true, min_pow_checked=true);

10. Tuloksen käsittely:
   if (accepted) {
       log_success();
       reset_forging_state();  // Valmis seuraavaa lohkoa varten
   } else {
       log_failure();
       reset_forging_state();
   }
```

**Toteutus:**
- Orkestrointi: `src/pocx/mining/scheduler.cpp:ForgeBlock()`, `SubmitForgedBlock()`
- Vaiheet 1–6: `src/pocx/mining/block_builder.cpp:BuildBlock()`
- Allekirjoitus: `src/pocx/mining/wallet_signing.cpp:SignPoCXBlock()`, `src/wallet/scriptpubkeyman.cpp:SignPoCXHash()`

**Keskeiset suunnittelupäätökset:**
- Coinbase maksaa oletuksena teholliselle allekirjoittajalle (yksi tuloste, kunnioittaa delegointeja); valinnainen `coinbase_outputs`-jako maksaa luetellut tulosteet ja lähettää loppuosan teholliselle allekirjoittajalle. Coinbasen kohdetta ei valvota konsensuksessa
- Todiste sisältää alkuperäisen plotin osoitteen (validointia varten)
- Allekirjoitus tehollisen allekirjoittajan avaimella (omistajuuden todiste)
- Pohjan luonti sisältää mempool-transaktiot automaattisesti

---

## Lohkon validointi

### Saapuvan lohkon validointivirta

Kun lohko vastaanotetaan verkosta tai lähetetään paikallisesti, se käy läpi validoinnin useissa vaiheissa:

### Vaihe 1: Otsikon validointi (CheckBlockHeader)

**Kontekstivapaa validointi:**

```cpp
bool CheckBlockHeader(
    const CBlockHeader& block,
    BlockValidationState& state,
    const Consensus::Params& consensusParams,
    bool fCheckPOW,
    bool skip_pocx_proof
)
```

**PoCX-validointi (kun ENABLE_POCX on määritelty, fCheckPOW asetettu ja korkeus > 0):**

1. **Allekirjoituksen validointi**: Varmenna lohkon allekirjoitus funktiolla `VerifyPoCXBlockCompactSignature()` (virhe: `"bad-pocx-sig"`)
2. **Pakkausalueen tarkistus**: Varmenna, että `compression` on funktion `GetPoCXCompressionBounds()` antamissa rajoissa (virhe: `"bad-pocx-compression"`)
3. **Proof of Capacity**: Täysi PoC-todisteen validointi funktiolla `ValidateProofOfCapacity()` (virhe: `"bad-pocx-proof"`)
4. **Laadun vastaavuus**: Lähetetyn laadun on vastattava laskettua laatua (virhe: `"bad-pocx-quality-mismatch"`)

Vaiheet 3 ja 4 ohitetaan, kun `skip_pocx_proof` on asetettu eli otsikon todiste on jo validoitu (erävalidointi otsikoiden synkronoinnin aikana, `src/pocx/consensus/batch_validation.cpp`). Regtestissä niiden tilalla hyväksytään deterministinen synteettinen todiste (`fPoCXAllowSyntheticRegtestProof`, `src/pocx/regtest/proof.cpp`).

**Toteutus:** `src/validation.cpp:CheckBlockHeader()`, `src/pocx/consensus/signature.cpp`, `src/pocx/consensus/proof.cpp`

### Vaihe 2: Lohkon validointi (CheckBlock)

**Validoi:**
- Merkle-juuren oikeellisuus
- Transaktioiden kelvollisuus
- Coinbase-vaatimukset
- Lohkokokorajoitukset
- Vakio Bitcoin-konsensussäännöt

**Toteutus:** `src/validation.cpp:CheckBlock()`

### Vaihe 3: Kontekstuaalinen otsikon validointi (ContextualCheckBlockHeader)

**PoCX-spesifinen validointi:**

```cpp
#ifdef ENABLE_POCX
    // Vaihe 1: Validoi lohkon korkeus
    if (block.nHeight != pindexPrev->nHeight + 1) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-height");
    }

    // Vaihe 2: Validoi generoinnin allekirjoitus
    if (!PermittedGenerationSignatureTransition(pindexPrev->generationSignature,
            pindexPrev->pocxProof.account_id, block.generationSignature)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-gensig");
    }

    // Vaihe 3: Validoi perustavoite
    uint64_t expected_base_target = pindexPrev->nNextBaseTarget;
    if (block.nBaseTarget != expected_base_target) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-diff");
    }

    // Vaihe 4: Aikaleima ei liian kaukana tulevaisuudessa (MAX_FUTURE_BLOCK_TIME = 15 sekuntia)
    if (block.Time() > NodeClock::now() + MAX_FUTURE_BLOCK_TIME) {
        return state.Invalid(BLOCK_TIME_FUTURE, "time-too-new");
    }

    // Vaihe 5: Aikaleima ei kulje taaksepäin
    if (block.nTime < pindexPrev->nTime) {
        return state.Invalid(BLOCK_INVALID_HEADER, "time-too-old");
    }

    // Vaihe 6: Varmenna deadlinen ajoitus (aikataivutettu deadline <= kulunut aika)
    if (!PermittedTimingTransition(pindexPrev->nTime, block.nTime, block.pocxProof.quality,
                                   block.nBaseTarget, consensusParams.nPowTargetSpacing)) {
        return state.Invalid(BLOCK_INVALID_HEADER, "bad-pocx-timing");
    }

    // Vaihe 7: Puolustava forging (ei kelpoisuussääntö, vertaista ei rangaista)
    if (TryDefensiveForgeViaCallback(block.hashPrevBlock, block.pocxProof.quality)) {
        return state.Invalid(BLOCK_TIME_FUTURE, "pocx-defensive-forge");
    }
#endif
```

**Validointivaiheet:**
1. **Korkeus:** On oltava edellinen korkeus + 1
2. **Generoinnin allekirjoitus:** On vastattava edellisestä lohkosta laskettua arvoa
3. **Perustavoite:** On vastattava edellisestä lohkosta esilaskettua arvoa
4. **Tulevaisuusraja:** Aikaleima enintään 15 sekuntia paikallista kelloa edellä
5. **Monotoninen aika:** Aikaleima ei ole edellisen lohkon aikaleimaa aikaisempi
6. **Deadlinen ajoitus:** Aikataivutetun deadlinen on oltava ≤ kulunut aika
7. **Puolustava forging:** Lohko hylätään, jos paikallisella forgerilla on parempi ratkaisu samalle kärjelle (katso [Luku 5](5-timing-security.md#puolustava-forging-mekanismi))

**Toteutus:** `src/validation.cpp:ContextualCheckBlockHeader()`

### Vaihe 4: Lohkon liittäminen (ConnectBlock)

**Täysi kontekstuaalinen validointi:**

```cpp
#ifdef ENABLE_POCX
    // Laajennettu allekirjoituksen validointi delegointituella
    if (pindex->nHeight > 0 && !fJustCheck) {
        auto plot_assignment = view.GetForgingAssignment(block.pocxProof.account_id, pindex->nHeight);
        if (!VerifyPoCXBlockCompactSignature(block, plot_assignment, pindex->nHeight)) {
            return state.Invalid(BLOCK_CONSENSUS, "bad-pocx-assignment-sig");
        }
    }
#endif
```

**Laajennettu allekirjoituksen validointi:**
1. Suorita perus allekirjoituksen validointi
2. Poimi tilitunniste palautetusta pubkeystä
3. Hae tehollinen allekirjoittaja plotin osoitteelle: `GetEffectiveSigner(plot_address, height, plot_assignment)`
4. Varmenna pubkeyn tili vastaa tehollista allekirjoittajaa

**Delegointilogiikka:**
```cpp
// Puhdas funktio: kutsuja selvittää delegoinnin kutsulla
// CCoinsViewCache::GetForgingAssignment(plotAddress, nHeight) ja välittää sen parametrina
std::array<uint8_t, 20> GetEffectiveSigner(
    const std::array<uint8_t, 20>& plotAddress,
    int nHeight,
    const std::optional<ForgingAssignment>& assignment
) {
    if (assignment.has_value() && assignment->IsActiveAtHeight(nHeight)) {
        return assignment->forgingAddress;  // Palauta delegoitu allekirjoittaja
    }

    return plotAddress;  // Ei delegointia – plotin omistaja allekirjoittaa
}
```

**Toteutus:**
- Liittäminen: `src/validation.cpp:ConnectBlock()`
- Laajennettu validointi: `src/pocx/consensus/signature.cpp:VerifyPoCXBlockCompactSignature()`
- Delegointilogiikka: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`

### Vaihe 5: Ketjun aktivointi

**ProcessNewBlock-virta:**
```
ProcessNewBlock(block, force_processing, min_pow_checked, new_block):
    1. AcceptBlock → Validoi ja tallenna levylle
    2. ActivateBestChain → Päivitä ketjun kärki jos tämä on paras ketju
    3. Ilmoita verkolle uudesta lohkosta
```

**Toteutus:** `src/validation.cpp:ProcessNewBlock()`

### Validointiyhteenveto

**Täydellinen validointipolku:**
```
Vastaanota lohko
    ↓
CheckBlockHeader (allekirjoitus, pakkaus, PoC-todiste, laadun vastaavuus)
    ↓
CheckBlock (transaktiot, merkle)
    ↓
ContextualCheckBlockHeader (korkeus, gen sig, perustavoite, deadline)
    ↓
ConnectBlock (laajennettu allekirjoitus delegoinneilla, tilasiirtymät)
    ↓
ActivateBestChain (reorg-käsittely, ketjun laajennus)
    ↓
Verkkopropagaatio
```

---

## Delegointijärjestelmä

### Yleiskatsaus

Delegoinnit mahdollistavat plotin omistajien delegoida forging-oikeudet muille osoitteille säilyttäen plotin omistajuuden.

**Käyttötapaukset:**
- Poolilouhinta (plotit delegoidaan poolin osoitteelle)
- Kylmäsäilytys (louhinta-avain erillään plotin omistajuudesta)
- Monen osapuolen louhinta (jaettu infrastruktuuri)

### Delegointiarkkitehtuuri

**Vain OP_RETURN -pohjainen suunnittelu:**
- Delegoinnit tallennetaan OP_RETURN-tulosteisiin (ei UTXO:ta)
- Ei kulutusvaatimuksia (ei pölyä, ei maksuja pitämisestä)
- Seurataan CCoinsViewCache-laajennettua tilaa
- Aktivoidaan viivejakson jälkeen (oletus: 30 lohkoa; 4 regtestissä)

**Delegointitilat:**
```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Ei delegointia
    ASSIGNING = 1,   // Delegointi odottaa aktivointia (viivejakso)
    ASSIGNED = 2,    // Delegointi aktiivinen, forging sallittu
    REVOKING = 3,    // Peruutus odottaa (viivejakso, yhä aktiivinen)
    REVOKED = 4      // Peruutus valmis, delegointi ei enää aktiivinen
};
```

### Delegointien luominen

**Transaktiomuoto:**
```cpp
Transaction {
    inputs: [...]  // vähintään yksi P2WPKH-syöte plotin osoitteesta (todistaa omistajuuden)
    outputs: [
        OP_RETURN <"POCX" || plot_address || forging_address>  // yksi 44 tavun push (ASSIGNMENT_MARKER)
    ]
}
```

**Validointisäännöt:**
1. Syötteen on oltava plotin omistajan allekirjoittama (todistaa omistajuuden): P2WPKH-syöte plotin osoitteesta, allekirjoitettu pelkällä SIGHASH_ALL:lla
2. OP_RETURN sisältää kelvollista delegointidataa
3. Plotin on oltava UNASSIGNED tai REVOKED
4. Ei duplikaatteja odottavia delegointeja mempoolissa, ja enintään yksi delegointi per plotti lohkossa
5. Vähimmäistransaktiomaksu maksettu

**Aktivointi:**
- Delegoinnin tila muuttuu ASSIGNING:ksi vahvistuksen korkeudessa
- Muuttuu ASSIGNED:ksi viivejakson jälkeen (4 lohkoa regtest, 30 lohkoa mainnet)
- Viive estää nopeat uudelleendelegoinnit lohkokiistojen aikana

**Toteutus:** `src/pocx/assignments/opcodes.h`, validointi ConnectBlockissa

### Delegointien peruuttaminen

**Transaktiomuoto:**
```cpp
Transaction {
    inputs: [...]  // vähintään yksi P2WPKH-syöte plotin osoitteesta (todistaa omistajuuden)
    outputs: [
        OP_RETURN <"XCOP" || plot_address>  // yksi 24 tavun push (REVOCATION_MARKER)
    ]
}
```

**Validointisäännöt:**
1. Sama omistajuustodiste kuin delegoinneissa
2. Plotin on oltava ASSIGNED-tilassa (virhe: `"cannot-revoke-inactive"`); vielä aktivointiviiveessä olevaa delegointia ei voi peruuttaa
3. Enintään yksi peruutus per plotti lohkossa, eikä samassa lohkossa kuin kyseisen plotin delegointi

**Vaikutus:**
- Tila siirtyy REVOKING-tilaan
- `nForgingRevocationDelay` lohkon jälkeen (720 mainnet, 8 regtest) tila siirtyy REVOKED-tilaan
- Plotin omistaja voi forgata uudelleen, kun peruutus on tullut voimaan
- Uuden delegoinnin voi luoda sen jälkeen

### Delegoinnin validointi louhinnan aikana

**Tehollisen allekirjoittajan määritys:**
```cpp
// submit_nonce-validoinnissa
effective_signer = GetEffectiveSigner(plot_address, height, assignment);
if (wallet->haveAccountKey(effective_signer) != Available) reject;

// Lohkon forging-vaiheessa
coinbase_script = P2WPKH(effective_signer);  // Palkkio menee oletuksena tänne

// Lohkon allekirjoituksessa
signature = effective_signer_key.SignCompact(hash);  // On allekirjoitettava tehollisella allekirjoittajalla
```

**Lohkon validointi:**
```cpp
// VerifyPoCXBlockCompactSignature-funktiossa (laajennettu)
effective_signer = GetEffectiveSigner(proof.account_id, height, plot_assignment);
pubkey_account = ExtractAccountIDFromPubKey(block.vchPubKey);
if (pubkey_account != effective_signer) reject;
```

**Keskeiset ominaisuudet:**
- Todiste sisältää aina alkuperäisen plotin osoitteen
- Allekirjoituksen on oltava teholliselta allekirjoittajalta
- Coinbase maksaa oletuksena teholliselle allekirjoittajalle (valinnainen `coinbase_outputs`-jako, loppuosa teholliselle allekirjoittajalle; ei konsensuksen valvoma)
- Validointi käyttää delegointitilaa lohkon korkeudessa

---

## Verkkopropagaatio

### Lohkon julkistaminen

**Vakio Bitcoin P2P-protokolla:**
1. Forgattu lohko lähetetään `ProcessNewBlock()`-kautta
2. Lohko validoidaan ja lisätään ketjuun
3. Verkkoilmoitus: `m_options.signals->BlockConnected()`
4. P2P-kerros lähettää lohkon vertaisille

**Toteutus:** Vakio Bitcoin Core net_processing

### Lohkon välitys

**Compact Blocks (BIP 152):**
- Käytetään tehokkaaseen lohkon propagaatioon
- Vain transaktiotunnisteet lähetetään aluksi
- Vertaiset pyytävät puuttuvat transaktiot

**Täyden lohkon välitys:**
- Varajärjestelmä kun compact blocks epäonnistuu
- Täydellinen lohkodata lähetetään

### Ketjun uudelleenjärjestelyt

**Reorg-käsittely:**
```cpp
// Forger-työsäikeessä
if (current_tip_hash != stored_tip_hash) {
    // Ketjun uudelleenjärjestely havaittu
    reset_forging_state();
    log("Chain tip changed, resetting forging");
}
```

**Lohkoketjutasolla:**
- Vakio Bitcoin Core reorg-käsittely
- Paras ketju määritetään chainwork-arvon perusteella
- Irrotetut lohkot palautetaan mempooliin

---

## Tekniset yksityiskohdat

### Deadlock-esto

**ABBA-deadlock-kuvio (estetty):**
```
Säie A: cs_main → cs_wallet
Säie B: cs_wallet → cs_main
```

**Ratkaisu:**
1. **submit_nonce:** `cs_main` otetaan lyhyesti kahdesti, eikä sitä koskaan pidetä todisteen validoinnin aikana
   - `GetNewBlockContext()` käsittelee lukituksen sisäisesti
   - Toinen lyhyt lukitus delegoinnin hakua varten
   - Kaikki validointi ennen forger-lähetystä

2. **Forger:** Jonopohjainen arkkitehtuuri
   - Yksi työsäie (liitetään sammutuksen yhteydessä)
   - Tuore konteksti jokaisella käyttökerralla
   - `cs_main` otetaan vain lyhyitä kärjen hakuja varten, ei koskaan `cs_wallet`-lukkoa pidettäessä

3. **Lompakon tarkistukset:** Suoritetaan ennen kalliita operaatioita
   - Aikainen hylkäys jos avainta ei ole
   - Erillään lohkoketjun tilan käytöstä

### Suorituskykyoptimoinnit

**Nopean epäonnistumisen validointi:**
```
1. Muototarkistukset (välitön)
2. Kontekstivalidointi (kevyt)
3. Lompakkovarmistus (paikallinen)
4. Todisteen validointi (kallis SIMD)
```

**Yksittäinen kontekstihaku:**
- Yksi `GetNewBlockContext()`-kutsu lähetystä kohti
- Tulokset tallennetaan välimuistiin useita tarkistuksia varten
- Yksi lyhyt cs_main-lisälukitus (delegoinnin haku RPC:ssä, kärjen aika forgerissa)

**Jonon tehokkuus:**
- Kevyt lähetysrakenne
- Ei base_targetia/deadlinea jonossa (lasketaan tuoreena)
- Minimaalinen muistijalanjälki

### Vanhentumisen käsittely

**"Tyhmä" forger-suunnittelu:**
- Ei validointirajapinnan tapahtumatilauksia (ainoa koukku on otsikon validoinnista kutsuttava puolustavan forgingin takaisinkutsu)
- Laiska validointi kun tarvitaan
- Hiljaiset hylkäykset vanhentuneille lähetyksille

**Hyödyt:**
- Yksinkertainen arkkitehtuuri
- Ei monimutkaista synkronointia
- Robusti reunatapauksille

**Käsitellyt reunatapaukset:**
- Kärjen tiivisteen muutokset (uusi lohko, uusi korkeus, uusi generoinnin allekirjoitus) → hylkää
- Perustavoitteen muutokset → laske deadline uudelleen
- Reorgit → nollaa forging-tila

### Kryptografiset yksityiskohdat

**Generoinnin allekirjoitus:**
```cpp
dSHA256(prev_generation_signature || prev_account_id_20bytes)
```

**Lohkon allekirjoituksen tiiviste:**
```cpp
// Käyttää HashWriteria (kaksois-SHA256) Bitcoin-sarjallistuksella (pituusetuliitteiset merkkijonot)
HashWriter hasher{};
hasher << POCX_BLOCK_MAGIC << block_hash.ToString();
hash = hasher.GetHash();  // kaksois-SHA256
```

**Kompakti allekirjoitusmuoto:**
- 65 tavua: [recovery_id][r][s]
- Mahdollistaa julkisen avaimen palauttamisen
- Käytetään tilan säästämiseksi

**Tilitunniste:**
- 20-tavuinen pakatun julkisen avaimen HASH160
- Sama 20-tavuinen avaintiiviste kuin P2WPKH-todistajaohjelmassa; PoCX hyväksyy vain P2WPKH (bech32) -osoitteita

### Tunnetut rajoitukset

1. Ei suorituskykymittareita (lähetysnopeudet, deadline-jakaumat)
2. Ei yksityiskohtaista virhekategorisointia louhijoille
3. Rajoitettu forger-tilan kysely (nykyinen deadline, jonon syvyys)

---

## Koodiviittaukset

**Ydintoteutukset:**
- RPC-rajapinta: `src/pocx/rpc/mining.cpp`
- Forger-jono: `src/pocx/mining/scheduler.cpp`
- Todisteen validointi: `src/pocx/consensus/proof.cpp`
- Allekirjoituksen validointi: `src/pocx/consensus/signature.cpp`
- Time Bending: `src/pocx/algorithms/time_bending.cpp`
- Lohkon validointi: `src/validation.cpp` (CheckBlockHeader, ConnectBlock)
- Delegointilogiikka: `src/pocx/assignments/assignment_state.cpp:GetEffectiveSigner()`
- Kontekstin hallinta: `src/pocx/mining/block_context.cpp:GetNewBlockContext()`

**Datarakenteet:**
- Lohkomuoto: `src/primitives/block.h`
- Konsensusparametrit: `src/consensus/params.h`
- Delegointien seuranta: `src/coins.h` (CCoinsViewCache-laajennukset)

---

## Liite: Algoritmimäärittelyt

### Time Bending -kaava

**Matemaattinen määritelmä:**
```
raw_deadline = quality / base_target  (raaka)

time_bended_deadline = scale * (raw_deadline)^(1/3)

missä:
  scale = target_spacing / (cbrt(target_spacing) * Gamma(4/3))
  Gamma(4/3) ≈ 0.892979511
```

**Toteutus:**
- Kiintopistearitmetiikka (Q42-muoto)
- Vain kokonaislukujen kuutiojuurilaskenta
- Optimoitu 256-bittiselle aritmetiikalle

### Laadun laskenta

**Prosessi:**
1. Johda scoop-indeksi (0–4095) generoinnin allekirjoituksesta ja korkeudesta
2. Hae noncen kyseinen scoop väitetyllä skaalaustasolla: louhija lukee sen plotista, validoija generoi sen uudelleen (2^taso perus-noncen XOR)
3. Tiivistä: `Shabal256Lite(scoop_data, generation_signature)`
4. Tulos on laatu (pienempi on parempi)

**Skaalaus:**
- Taso X0: POC2-perustaso (teoreettinen)
- Taso X1: XOR-transpose-perustaso
- Taso Xn: 2^(n-1) × X1-työ upotettuna
- Korkeampi skaalaus = enemmän plotin generointityötä

### Perustavoitteen säätö

**Joka lohkon säätö:**
1. Laske viimeaikaisten perustavoitteiden liukuva keskiarvo
2. Laske todellinen aikaväli vs tavoiteaikaväli liukuvalle ikkunalle
3. Säädä perustavoite suhteellisesti
4. Rajoita estämään äärimmäiset heilahtelut

**Kaava:**
```
avg_base_target = moving_average(viimeaikaiset perustavoitteet)

// Hybridikorjaus: seinäkelloaika, jota korjataan taivutetuilla deadlineilla
actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)
// quality_adj = ikkunan kunkin lohkon quality / base_target (sen raaka, taivuttamaton deadline)
actual_timespan = clamp(actual_timespan, target_timespan / 2, target_timespan * 2)

adjustment_factor = actual_timespan / target_timespan
new_base_target = avg_base_target * adjustment_factor
new_base_target = clamp(new_base_target, ±20% of prev_base_target)
new_base_target = min(new_base_target, genesis_base_target)   // ei koskaan helpompi kuin genesis
new_base_target = max(new_base_target, 1)
```

Genesistä seuraava lohko käyttää genesis-perustavoitetta muuttumattomana.

---

*Tämä dokumentaatio kuvaa PoCX-konsensustoteutusta versiossa v31.3.1-pocx (joulukuu 2026).*

---

[← Edellinen: Plottimuoto](2-plot-format.md) | [📘 Sisällysluettelo](index.md) | [Seuraava: Forging-delegoinnit →](4-forging-assignments.md)
