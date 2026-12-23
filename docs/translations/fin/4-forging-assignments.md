[← Edellinen: Konsensus ja louhinta](3-consensus-and-mining.md) | [📘 Sisällysluettelo](index.md) | [Seuraava: Aikasynkronointi →](5-timing-security.md)

---

# Luku 4: PoCX Forging-delegointijärjestelmä

## Tiivistelmä

Tämä dokumentti kuvaa **toteutetun** PoCX forging-delegointijärjestelmän, joka käyttää vain OP_RETURN-pohjaista arkkitehtuuria. Järjestelmä mahdollistaa plotin omistajien delegoida forging-oikeudet erillisille osoitteille ketjuun tallennettavien transaktioiden kautta, täydellä uudelleenjärjestelyn turvallisuudella ja atomisilla tietokantaoperaatioilla.

**Tila:** Täysin toteutettu ja toiminnassa

## Keskeinen suunnittelufilosofia

**Avainperiaate:** Delegoinnit ovat oikeuksia, eivät omaisuutta

- Ei erityisiä UTXO:ita seurattavaksi tai kulutettavaksi
- Delegointitila tallennetaan erillään UTXO-joukosta
- Omistajuus todistetaan transaktion allekirjoituksella, ei UTXO:n kuluttamisella
- Täysi historiatiedot täydellistä auditointia varten
- Atomiset tietokantapäivitykset LevelDB-eräkirjoituksilla

## Transaktiorakenne

### Delegointitransaktion muoto

```
Syötteet:
  Vähintään yhden syötteen on kulutettava plotin osoitteen P2WPKH-tuloste,
  allekirjoitettuna pelkällä SIGHASH_ALL:lla (todistaa omistajuuden + maksaa kulut).
  Lompakko sijoittaa tämän syötteen ensimmäiseksi; lisäsyötteet voivat kattaa kuluja.

Tulosteet:
  [0]: OP_RETURN (POCX-merkki + plotin osoite + forging-osoite)
       Muoto: OP_RETURN <0x2c> "POCX" <plot_addr_20> <forge_addr_20>
       Koko: 46 tavua yhteensä (1 tavu OP_RETURN + 1 tavu pituus + 44 tavua dataa)
       Arvo: 0 BTC (ei kulutettavissa, ei lisätä UTXO-joukkoon)

  [1]: Vaihtoraha takaisin käyttäjälle (valinnainen, tavallinen P2WPKH)
```

**Toteutus:** `src/pocx/assignments/opcodes.cpp`

### Peruutustransaktion muoto

```
Syötteet:
  Vähintään yhden syötteen on kulutettava plotin osoitteen P2WPKH-tuloste,
  allekirjoitettuna pelkällä SIGHASH_ALL:lla (todistaa omistajuuden + maksaa kulut).
  Lompakko sijoittaa tämän syötteen ensimmäiseksi; lisäsyötteet voivat kattaa kuluja.

Tulosteet:
  [0]: OP_RETURN (XCOP-merkki + plotin osoite)
       Muoto: OP_RETURN <0x18> "XCOP" <plot_addr_20>
       Koko: 26 tavua yhteensä (1 tavu OP_RETURN + 1 tavu pituus + 24 tavua dataa)
       Arvo: 0 BTC (ei kulutettavissa, ei lisätä UTXO-joukkoon)

  [1]: Vaihtoraha takaisin käyttäjälle (valinnainen, tavallinen P2WPKH)
```

**Toteutus:** `src/pocx/assignments/opcodes.cpp`

### Merkit

- **Delegointimerkki:** `POCX` (0x50, 0x4F, 0x43, 0x58) = "Proof of Capacity neXt"
- **Peruutusmerkki:** `XCOP` (0x58, 0x43, 0x4F, 0x50) = "eXit Capacity OPeration"

**Toteutus:** `src/pocx/assignments/opcodes.cpp`

### Transaktion keskeiset ominaisuudet

- Vakio Bitcoin-transaktioita (ei protokollamuutoksia)
- OP_RETURN-tulosteet ovat todistetusti kuluttamattomia (ei koskaan lisätä UTXO-joukkoon)
- Plotin omistajuus todistetaan SIGHASH_ALL-allekirjoituksella missä tahansa syötteessä, joka kuluttaa plotin osoitteesta
- Edullinen (~200 tavua, tyypillisesti <0.0001 BTC maksu)
- Lompakko valitsee automaattisesti suurimman UTXO:n plotin osoitteesta omistajuuden todistamiseen

## Tietokanta-arkkitehtuuri

### Tallennusrakenne

Kaikki delegointidata tallennetaan samaan LevelDB-tietokantaan kuin UTXO-joukko (`chainstate/`), mutta erillisillä avain-etuliitteillä:

```
chainstate/ LevelDB:
├─ UTXO-joukko (Bitcoin Core standardi)
│  └─ 'C'-etuliite: COutPoint → Coin
│
└─ Delegointitila (PoCX-lisäykset)
   └─ 'A'-etuliite: (plot_address, assignment_height, assignment_txid) → ForgingAssignment
       └─ Täysi historia: kaikki delegoinnit per plotti ajan myötä
```

**Toteutus:** `src/txdb.cpp`

### ForgingAssignment-rakenne

```cpp
struct ForgingAssignment {
    // Identiteetti
    std::array<uint8_t, 20> plotAddress;      // Plotin omistaja (20-tavuinen P2WPKH-tiiviste)
    std::array<uint8_t, 20> forgingAddress;   // Forging-oikeuksien haltija (20-tavuinen P2WPKH-tiiviste)

    // Delegoinnin elinkaari
    uint256 assignment_txid;                   // Transaktio joka loi delegoinnin
    int assignment_height;                     // Lohkon korkeus luotaessa
    int assignment_effective_height;           // Milloin tulee aktiiviseksi (korkeus + viive)

    // Peruutuksen elinkaari
    bool revoked;                              // Onko tämä peruutettu?
    uint256 revocation_txid;                   // Transaktio joka peruutti
    int revocation_height;                     // Lohkon korkeus peruutettaessa
    int revocation_effective_height;           // Milloin peruutus voimassa (korkeus + viive)

    // Tilakyselyn metodit
    ForgingState GetStateAtHeight(int height) const;
    bool IsActiveAtHeight(int height) const;
};
```

**Toteutus:** `src/coins.h`

### Delegointitilat

```cpp
enum class ForgingState : uint8_t {
    UNASSIGNED = 0,  // Ei delegointia
    ASSIGNING = 1,   // Delegointi luotu, odottaa aktivointiviivettä
    ASSIGNED = 2,    // Delegointi aktiivinen, forging sallittu
    REVOKING = 3,    // Peruutettu, mutta yhä aktiivinen viivejakson ajan
    REVOKED = 4      // Täysin peruutettu, ei enää aktiivinen
};
```

**Toteutus:** `src/coins.h`

### Tietokanta-avaimet

```cpp
// Historia-avain: tallentaa täyden delegointitietueen
// Avainmuoto: (etuliite, plotAddress, assignment_height, assignment_txid)
struct AssignmentHistoryKey {
    uint8_t prefix;                       // DB_ASSIGNMENT_HISTORY = 'A'
    std::array<uint8_t, 20> plotAddress;  // Plotin osoite (20 tavua)
    int assignment_height;                // Korkeus lajittelun optimointia varten
    uint256 assignment_txid;              // Transaktiotunniste
};
```

**Toteutus:** `src/txdb.cpp`

### Historian seuranta

- Jokainen delegointi tallennetaan pysyvästi (ei koskaan poisteta ellei reorg)
- Useita delegointeja per plotti seurataan ajan myötä
- Mahdollistaa täydellisen auditointijäljen ja historiallisten tilakyselyiden
- Peruutetut delegoinnit pysyvät tietokannassa `revoked=true`-tilassa

## Lohkon käsittely

### ConnectBlock-integraatio

Delegointi- ja peruutus-OP_RETURNit käsitellään lohkon liittämisen aikana `validation.cpp`-tiedostossa:

```cpp
// Sijainti: Skriptivalidoinnin jälkeen, ennen UpdateCoinsia
#ifdef ENABLE_POCX
for (const auto& tx : block.vtx) {
    for (const CTxOut& output : tx.vout) {
        if (IsAssignmentOpReturn(output)) {
            // Jäsennä OP_RETURN-data
            auto [plot_addr, forge_addr] = ParseAssignmentOpReturn(output);

            // Varmenna omistajuus (tx:n on oltava plotin omistajan allekirjoittama)
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-assignment-ownership");

            // Tarkista plotin tila (on oltava UNASSIGNED tai REVOKED)
            ForgingState plotState = pocx::assignments::GetAssignmentState(
                height, view.GetForgingAssignment(plot_addr, height));
            if (plotState != UNASSIGNED && plotState != REVOKED)
                return state.Invalid("plot-not-available-for-assignment");

            // Enintään yksi delegointi per plotti per lohko
            if (!plots_assigned_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-assignment-in-block");

            // Luo uusi delegointi
            int activation_height = height + consensus.nForgingAssignmentDelay;
            ForgingAssignment assignment(plot_addr, forge_addr, tx.GetHash(),
                                       height, activation_height);

            view.AddForgingAssignment(assignment);

            // Tallenna kumoamisdata
            blockundo.vforgingundo.emplace_back(UndoType::ADDED, assignment);
        }
        else if (IsRevocationOpReturn(output)) {
            // Jäsennä OP_RETURN-data
            auto plot_addr = ParseRevocationOpReturn(output);

            // Varmenna omistajuus
            if (!VerifyPlotOwnership(tx, plot_addr, view))
                return state.Invalid("bad-revocation-ownership");

            // Hae nykyinen delegointi - peruuttaminen edellyttää ASSIGNED-tilaa
            auto existing = view.GetForgingAssignment(plot_addr, height);
            if (!existing || existing->GetStateAtHeight(height) != ForgingState::ASSIGNED)
                return state.Invalid("cannot-revoke-inactive");

            // Enintään yksi peruutus per plotti per lohko, eikä yhtään
            // plotille, joka delegoitiin samassa lohkossa
            if (!plots_revoked_in_block.insert(plot_addr).second)
                return state.Invalid("duplicate-revocation-in-block");
            if (plots_assigned_in_block.contains(plot_addr))
                return state.Invalid("revoke-after-assign-in-block");

            // Tallenna vanha tila kumoamista varten
            blockundo.vforgingundo.emplace_back(UndoType::REVOKED, *existing);

            // Merkitse peruutetuksi
            ForgingAssignment revoked = *existing;
            revoked.revoked = true;
            revoked.revocation_txid = tx.GetHash();
            revoked.revocation_height = height;
            revoked.revocation_effective_height = height + consensus.nForgingRevocationDelay;

            view.UpdateForgingAssignment(revoked);
        }
    }
}
#endif

// UpdateCoins jatkuu normaalisti (ohittaa automaattisesti OP_RETURN-tulosteet)
```

**Toteutus:** `src/validation.cpp:ConnectBlock()`

### Omistajuuden varmennus

```cpp
bool VerifyPlotOwnership(const CTransaction& tx,
                        const std::array<uint8_t, 20>& plotAddress,
                        const CCoinsViewCache& view)
{
    // Tarkista että vähintään yksi syöte on plotin omistajan allekirjoittama pelkällä SIGHASH_ALL:lla
    for (const auto& input : tx.vin) {
        auto coin = view.GetCoin(input.prevout);
        if (!coin.has_value()) continue;

        // Check if P2WPKH witness program matches plot address
        int wit_version;
        std::vector<unsigned char> wit_program;
        if (!coin->out.scriptPubKey.IsWitnessProgram(wit_version, wit_program)) continue;
        if (wit_version != 0 || wit_program.size() != 20) continue;

        if (std::equal(wit_program.begin(), wit_program.end(),
                      plotAddress.begin())) {
            // P2WPKH-todistaja on <signature> <pubkey>; allekirjoituksen viimeinen
            // tavu on tiivistetyyppi. Skriptivalidointi tarkistaa itse allekirjoituksen.
            const auto& stack = input.scriptWitness.stack;
            if (stack.size() == 2 && !stack[0].empty() && stack[0].back() == SIGHASH_ALL)
                return true;
        }
    }
    return false;
}
```

Vain pelkkä `SIGHASH_ALL` valtuuttaa merkin: `NONE` ja `SINGLE` eivät sitoudu OP_RETURN-tulosteeseen, ja `ALL|ANYONECANPAY` on suljettu pois tarkoituksella tiukempana sääntönä.

**Toteutus:** `src/pocx/assignments/opcodes.cpp:VerifyPlotOwnership()`

### Aktivointiviiveet

Delegoinneilla ja peruutuksilla on konfiguroitavat aktivointiviiveet reorg-hyökkäysten estämiseksi:

```cpp
// Konsensusparametrit (konfiguroitavissa verkkokohtaisesti)
// Mainnet/testnet-arvot (2 minuutin lohkoaika); regtest käyttää arvoja 4 ja 8
consensus.nForgingAssignmentDelay = 30;    // Delegoinnin aktivointiviive (~1 tunti)
consensus.nForgingRevocationDelay = 720;   // Peruutuksen aktivointiviive (~1 päivä)
```

**Tilasiirtymät:**
- Delegointi: `UNASSIGNED → ASSIGNING (viive) → ASSIGNED`
- Peruutus: `ASSIGNED → REVOKING (viive) → REVOKED`

**Toteutus:** `src/consensus/params.h`, `src/kernel/chainparams.cpp`

## Mempoolin validointi

Delegointi- ja peruutustransaktiot validoidaan mempoolin hyväksynnässä kelvollisuuden hylkäämiseksi ennen verkkopropagaatiota.

### Transaktiotason tarkistukset (CheckTransaction)

Suoritetaan `src/consensus/tx_check.cpp`-tiedostossa ilman ketjun tilan käyttöä:

1. **Maksimissaan yksi POCX OP_RETURN:** Transaktio ei voi sisältää useita POCX/XCOP-merkkejä

**Toteutus:** `src/consensus/tx_check.cpp`

### Mempoolin hyväksyntätarkistukset (PreChecks)

Suoritetaan `src/validation.cpp`-tiedostossa täydellä ketjun tilan ja mempoolin käytöllä:

#### Delegoinnin validointi

1. **Plotin omistajuus:** Transaktion on oltava plotin omistajan allekirjoittama (pelkkä SIGHASH_ALL)
2. **Plotin tila:** Plotin on oltava UNASSIGNED (0) tai REVOKED (4) -tilassa
3. **Mempoolin konfliktit:** Ei muuta delegointia tälle plotille mempoolissa (`assignment-conflict`), ellei tämä transaktio korvaa sitä RBF:llä

#### Peruutuksen validointi

1. **Plotin omistajuus:** Transaktion on oltava plotin omistajan allekirjoittama (pelkkä SIGHASH_ALL)
2. **Aktiivinen delegointi:** Plotin on oltava vain ASSIGNED (2) -tilassa
3. **Mempoolin konfliktit:** Ei muuta peruutusta tälle plotille mempoolissa (`revocation-conflict`), ellei tämä transaktio korvaa sitä RBF:llä

Lompakon rakentamat delegointi- ja peruutustransaktiot signaloivat RBF:ää, joten jumiin jääneen transaktion maksua voi korottaa. Paketit tarkistetaan samalla tavalla: kaksi saman paketin transaktiota ei saa kohdistua samaan plottiin (`package-assignment-conflict`).

**Toteutus:** `src/validation.cpp:PreChecks()`

### Mempoolista poistaminen

Kun lohko on liitetty tai reorg on valmistunut, `Chainstate::RemoveInvalidAssignmentTxsFromMempool()` poistaa mempoolista delegointi- ja peruutustransaktiot, joita plotin tila ei enää salli seuraavalla korkeudella (esimerkiksi toinen delegointi plotille, joka juuri delegoitiin lohkossa).

**Toteutus:** `src/validation.cpp:RemoveInvalidAssignmentTxsFromMempool()`

### Validointivirta

```
Transaktion lähetys
       ↓
CheckTransaction() [tx_check.cpp]
  ✓ Max yksi POCX OP_RETURN
       ↓
MemPoolAccept::PreChecks() [validation.cpp]
  ✓ Varmenna plotin omistajuus
  ✓ Tarkista delegoinnin tila
  ✓ Tarkista mempoolin konfliktit
       ↓
   Kelvollinen → Hyväksy mempooliin
   Kelvoton → Hylkää (älä propagoi)
       ↓
Lohkon louhinta
       ↓
ConnectBlock() [validation.cpp]
  ✓ Uudelleenvalidoi kaikki tarkistukset (syvyyspuolustus)
  ✓ Sovella tilamuutokset
  ✓ Tallenna kumoamistiedot
```

### Syvyyspuolustus

Kaikki mempoolin validointitarkistukset suoritetaan uudelleen `ConnectBlock()`-vaiheessa suojaamaan:
- Mempoolin ohitushyökkäyksiltä
- Kelvottomilta lohkoilta haitallisten louhijoiden toimesta
- Reunatapauksissa reorg-skenaarioiden aikana

Lohkon validointi pysyy konsensuksen kannalta määräävänä.

## Atomiset tietokantapäivitykset

### Kolmitasoinen arkkitehtuuri

```
┌─────────────────────────────────────────┐
│   CCoinsViewCache (muistivälimuisti)    │  ← Delegointimuutokset seurataan muistissa
│   - Coins: cacheCoins                   │
│   - Delegoinnit: pendingAssignments     │
│   - Muutosseuranta: dirtyPlots          │
│   - Poistot: deletedAssignments         │
│   - Muistiseuranta: cachedAssignmentsUsage │
└─────────────────────────────────────────┘
                    ↓ Flush()
┌─────────────────────────────────────────┐
│   CCoinsViewDB (tietokantakerros)       │  ← Yksi atominen kirjoitus
│   - BatchWrite(): UTXO:t + Delegoinnit  │
└─────────────────────────────────────────┘
                    ↓ WriteBatch()
┌─────────────────────────────────────────┐
│   LevelDB (levytallennus)               │  ← ACID-takuut
│   - Atominen transaktio                 │
└─────────────────────────────────────────┘
```

### Flush-prosessi

Kun `view.Flush()` kutsutaan lohkon liittämisen aikana:

```cpp
void CCoinsViewCache::Flush(bool reallocate_cache) {
    auto cursor = CoinsViewCacheCursor(/*...*/, /*will_erase=*/true);

    // Kerää kaikkien muuttuneiden plottien delegointirivit
    ForgingAssignmentsMap assignmentsToWrite;
    if (!dirtyPlots.empty()) {
        GatherDirtyAssignments(dirtyPlots, pendingAssignments, assignmentsToWrite);
    }

    // Yksi kutsu välittää kolikot, delegointikirjoitukset ja poistomerkinnät pohjanäkymälle
    base->BatchWrite(cursor, hashBlock, assignmentsToWrite, deletedAssignments);

    // BatchWrite heittää poikkeuksen epäonnistuessaan, joten tähän päästään vain, jos kirjoitus vahvistettiin
    cacheCoins.clear();
    pendingAssignments.clear();
    deletedAssignments.clear();
    dirtyPlots.clear();
    cachedAssignmentsUsage = 0;
    if (reallocate_cache) ReallocateCache();
}
```

**Toteutus:** `src/coins.cpp:Flush()`

### Tietokannan eräkirjoitus

```cpp
void CCoinsViewDB::BatchWrite(CoinsViewCacheCursor& cursor, const uint256& hashBlock,
                              const ForgingAssignmentsMap& assignments,
                              const DeletedAssignmentsSet& deletedAssignments) {
    CDBBatch batch(*m_db);

    // 1. Merkitse siirtymätila
    batch.Erase(DB_BEST_BLOCK);
    batch.Write(DB_HEAD_BLOCKS, Vector(hashBlock, old_tip));

    // 2. Kirjoita kaikki kolikkomuutokset (suuret flushit jaetaan useaan erään)
    for (auto it = cursor.Begin(); it != cursor.End(); it = cursor.NextAndMaybeErase(*it)) {
        if (it->second.coin.IsSpent())
            batch.Erase(CoinEntry(&it->first));
        else
            batch.Write(CoinEntry(&it->first), it->second.coin);
    }

    // 3. Lisää delegointimuutokset viimeiseen erään
    WriteAssignmentsToBatch(batch, assignments, deletedAssignments);

    // 4. Merkitse yhdenmukainen tila
    batch.Erase(DB_HEAD_BLOCKS);
    batch.Write(DB_BEST_BLOCK, hashBlock);

    // 5. COMMIT (heittää poikkeuksen epäonnistuessaan)
    m_db->WriteBatch(batch);
}

void CCoinsViewDB::WriteAssignmentsToBatch(
    CDBBatch& batch,
    const ForgingAssignmentsMap& assignments,
    const DeletedAssignmentsSet& deletedAssignments)  // joukko rivien (plot, height, txid) avaimia
{
    // Kirjoita historiarivit ja ohita rivit, jotka ollaan poistamassa
    for (const auto& [key, assignment] : assignments) {
        if (deletedAssignments.contains(AssignmentRowKey(assignment))) continue;
        batch.Write(AssignmentHistoryKey(assignment.plotAddress, assignment.assignment_height,
                                         assignment.assignment_txid), assignment);
    }

    // Poista poistomerkityt rivit; jokainen poistomerkintä nimeää fyysisen rivinsä
    for (const auto& row : deletedAssignments) {
        batch.Erase(AssignmentHistoryKey(row.plotAddress, row.assignment_height, row.assignment_txid));
    }
}
```

**Toteutus:** `src/txdb.cpp:BatchWrite()`, `src/txdb.cpp:WriteAssignmentsToBatch()`

### Atomiisuustakuut

- Delegointien kirjoitukset ja poistot menevät viimeiseen kolikkoerään ja vahvistetaan atomisesti `DB_BEST_BLOCK`-merkin kanssa
- Kolikoita ja delegointeja ei koskaan kirjoiteta erillisissä operaatioissa
- Jos flush keskeytyy, Bitcoin Coren `DB_HEAD_BLOCKS`-kaatumispalautus toistaa kyseiset lohkot ja rakentaa sekä kolikot että delegoinnit uudelleen lohkodatasta (`ApplyAssignmentEffectsForReplay` tiedostossa `src/pocx/assignments/replay.cpp`)

## Reorg-käsittely

### Kumoamisdatarakenne

```cpp
struct ForgingUndo {
    enum class UndoType : uint8_t {
        ADDED = 0,      // Delegointi lisättiin (poista kumoamisessa)
        MODIFIED = 1,   // Delegointia muokattiin (palauta kumoamisessa)
        REVOKED = 2     // Delegointi peruutettiin (palauta kumoamisessa)
    };

    UndoType type;
    ForgingAssignment assignment;  // Täysi tila ennen muutosta
};

struct CBlockUndo {
    std::vector<CTxUndo> vtxundo;           // UTXO-kumoamisdata
    std::vector<ForgingUndo> vforgingundo;  // Delegoinnin kumoamisdata
};
```

**Toteutus:** `src/undo.h`

### DisconnectBlock-prosessi

Kun lohko irrotetaan reorgin aikana:

```cpp
DisconnectResult Chainstate::DisconnectBlock(const CBlock& block,
                                              const CBlockIndex* pindex,
                                              CCoinsViewCache& view)
{
    // ... vakio UTXO-irrotus ...

    // Lue kumoamisdata levyltä
    CBlockUndo blockUndo;
    if (!ReadBlockUndo(blockUndo, *pindex))
        return DISCONNECT_FAILED;

    #ifdef ENABLE_POCX
    // Kumoa delegointimuutokset (käsittele käänteisessä järjestyksessä)
    for (auto it = blockUndo.vforgingundo.rbegin();
         it != blockUndo.vforgingundo.rend(); ++it) {

        switch (it->type) {
            case UndoType::ADDED:
                // Delegointi lisättiin - poista se
                view.RemoveForgingAssignment(
                    it->assignment.plotAddress,
                    it->assignment.assignment_txid
                );
                break;

            case UndoType::REVOKED:
                // Delegointi peruutettiin - palauta peruuttamaton tila
                view.RestoreForgingAssignment(it->assignment);
                break;

            case UndoType::MODIFIED:
                // Delegointia muokattiin - palauta edellinen tila
                view.UpdateForgingAssignment(it->assignment);
                break;
        }
    }
    #endif

    return DISCONNECT_OK;
}
```

**Toteutus:** `src/validation.cpp:DisconnectBlock()`

### Välimuistin hallinta reorgin aikana

```cpp
class CCoinsViewCache {
private:
    // Delegointivälimuistit
    mutable PendingAssignmentsMap pendingAssignments;      // plotti → odottavat delegointirivit
    mutable std::set<std::array<uint8_t, 20>> dirtyPlots;  // Seuraa muutettuja plotteja
    mutable DeletedAssignmentsSet deletedAssignments;      // Poistomerkinnät (tombstone): flushissa poistettavat rivit (plot, height, txid)
    mutable size_t cachedAssignmentsUsage{0};              // Muistiseuranta

public:
    void AddForgingAssignment(const ForgingAssignment& assignment) {
        // Peru saman fyysisen rivin poistomerkintä (tx louhittu uudelleen samalla korkeudella)
        deletedAssignments.erase(AssignmentRowKey(assignment));
        pendingAssignments[assignment.plotAddress].push_back(assignment);
        dirtyPlots.insert(assignment.plotAddress);
        cachedAssignmentsUsage += sizeof(ForgingAssignment);
    }

    void RemoveForgingAssignment(const std::array<uint8_t, 20>& plotAddress,
                                 const uint256& assignment_txid) {
        // 1. Poista rivi pendingAssignments-rakenteesta, jos se on siellä
        // 2. Merkitse jokainen flushattu rivi, jolla on tämä txid, poistettavaksi fyysisen avaimensa perusteella
        for (const auto& assignment : base->GetForgingAssignmentHistory(plotAddress)) {
            if (assignment.assignment_txid != assignment_txid) continue;
            deletedAssignments.insert(AssignmentRowKey(assignment));
            dirtyPlots.insert(plotAddress);
        }
        // 3. Kirjaa varoitus lokiin, jos delegointia ei löytynyt kummastakaan paikasta
    }

    void RestoreForgingAssignment(const ForgingAssignment& assignment) {
        deletedAssignments.erase(AssignmentRowKey(assignment));
        // Korvaa tämän txid:n olemassa oleva odottava rivi paikallaan (säilyttää yhden
        // rivin per plotti ja txid); lisää loppuun vain, jos sellaista ei ole
        // ...
        dirtyPlots.insert(assignment.plotAddress);
    }
};
```

**Toteutus:** `src/coins.cpp`

## RPC-rajapinta

### Solmukomennot (ei vaadi lompakkoa)

#### get_assignment
```bash
bitcoin-cli get_assignment "pocx1qplot..." ( height )
```

Palauttaa plotin osoitteen vahvistetun delegointitilan nykyisessä kärjessä tai valinnaisella korkeudella `height`:
```json
{
  "plot_address": "pocx1qplot...",
  "height": 130,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 100,
  "activation_height": 130,
  "revoked": false
}
```

- Peruutettu delegointi ilmoittaa lisäksi kentät `revocation_txid`, `revocation_height` ja `revocation_effective_height`
- Plotti, jolla ei ole delegointia, palauttaa `has_assignment: false`, `state: "UNASSIGNED"` ja tyhjän `forging_address`-kentän
- Kun `height` jätetään pois ja mempoolissa on plotille vahvistamaton delegointi tai peruutus, vastaukseen lisätään `pending`-objekti: `{"type": "assignment"|"revocation", "txid": "...", "forging_address": "..."}` (`forging_address` vain delegoinneille). Kaikki muut kentät pysyvät vahvistettuna näkymänä.

**Toteutus:** `src/pocx/rpc/assignments.cpp`

### Lompakkokomennot (vaatii lompakon)

#### create_assignment
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." ( fee_rate )
```

Luo delegointitransaktion:
- Valitsee automaattisesti suurimman UTXO:n plotin osoitteesta omistajuuden todistamiseksi
- Rakentaa transaktion OP_RETURN + vaihtorahatulosteella (vaihtoraha jätetään pois, jos se olisi pölyä)
- Allekirjoittaa plotin omistajan avaimella
- Lähettää verkkoon

Palauttaa kentät `txid`, `hex`, `plot_address` ja `forging_address`. Valinnainen `fee_rate` annetaan yksikössä BTCX/kvB.

**Toteutus:** `src/pocx/rpc/assignments_wallet.cpp`

#### revoke_assignment
```bash
bitcoin-cli revoke_assignment "pocx1qplot..." ( fee_rate )
```

Luo peruutustransaktion:
- Valitsee automaattisesti suurimman UTXO:n plotin osoitteesta omistajuuden todistamiseksi
- Rakentaa transaktion OP_RETURN + vaihtorahatulosteella (vaihtoraha jätetään pois, jos se olisi pölyä)
- Allekirjoittaa plotin omistajan avaimella
- Lähettää verkkoon

Palauttaa kentät `txid`, `hex` ja `plot_address`.

**Toteutus:** `src/pocx/rpc/assignments_wallet.cpp`

#### Hylätyt transaktiot

Jos paikallinen mempool ei hyväksy transaktiota (esimerkiksi `plot-not-available-for-assignment`, `cannot-revoke-inactive` tai mempool-konflikti), molemmat komennot epäonnistuvat virheellä `RPC_TRANSACTION_REJECTED` ja lompakko hylkää transaktion (abandon), jolloin sen syötteet ovat jälleen käytettävissä eikä sitä lähetetä myöhemmin uudelleen. Asetuksella `-walletbroadcast=0` transaktio vain kirjataan lompakkoon eikä tarkistusta tehdä.

### Lompakon transaktion luonti

Lompakon transaktion luontiprosessi:

```cpp
1. Jäsennä ja validoi osoitteet (on oltava P2WPKH bech32)
2. Rakenna OP_RETURN-tuloste
3. Selvitä maksutaso; vain vahvistettuja kolikoita käytetään
4. Aloita plotin osoitteen suurimmasta UTXO:sta (todistaa omistajuuden)
5. Lisää muita plotin syötteitä ja sen jälkeen muita lompakon syötteitä, kunnes maksu on katettu
6. Lisää vaihtorahatuloste tai jätä vaihtoraha pois, jos se olisi pölyä
7. Allekirjoita kerran SIGHASH_ALL:lla
8. RPC vahvistaa (commit) ja lähettää transaktion
```

**Keskeinen oivallus:** Lompakon on kulutettava plotin osoitteesta omistajuuden todistamiseksi, joten se pakottaa automaattisesti kolikon valinnan kyseisestä osoitteesta.

**Toteutus:** `src/pocx/assignments/transactions.cpp:CreateForgingAssignmentTransaction()`, `CreateForgingRevocationTransaction()`

## Tiedostorakenne

### Keskeiset toteutustiedostot

```
src/
├── coins.h                        # ForgingAssignment-rakenne, CCoinsViewCache-metodit
├── coins.cpp                      # Välimuistin hallinta, eräkirjoitukset
│
├── txdb.h                         # CCoinsViewDB-delegointimetodit
├── txdb.cpp                       # Tietokannan luku/kirjoitus
│
├── undo.h                         # ForgingUndo-rakenne reorgeille
│
├── validation.cpp                 # ConnectBlock/DisconnectBlock-integraatio
│
└── pocx/
    ├── assignments/
    │   ├── opcodes.h              # OP_RETURN-muoto, jäsennys, varmennus
    │   ├── opcodes.cpp            # Merkkimäärittelyt, OP_RETURN-operaatiot, omistajuustarkistus
    │   ├── assignment_state.h     # GetEffectiveSigner, GetAssignmentState-apufunktiot
    │   ├── assignment_state.cpp   # Delegointitilan kyselyfunktiot
    │   ├── replay.h               # Delegointivaikutusten uudelleenjärjestely/toisto
    │   ├── replay.cpp             # ApplyAssignmentEffectsForReplay (reorg-polku)
    │   ├── transactions.h         # Lompakon transaktion luonti-API
    │   └── transactions.cpp       # CreateForgingAssignmentTransaction, CreateForgingRevocationTransaction
    │
    ├── rpc/
    │   ├── assignments.h          # Solmun RPC-komennot (ei lompakkoa)
    │   ├── assignments.cpp        # get_assignment RPC
    │   ├── assignments_wallet.h   # Lompakon RPC-komennot
    │   └── assignments_wallet.cpp # create_assignment, revoke_assignment RPC:t
    │
    └── consensus/
        └── params.h               # PoCXCompressionBounds, genesis-perustavoite, pakkausaikataulu
```

> **Huom:** Delegoinnin viivevakiot `nForgingAssignmentDelay` / `nForgingRevocationDelay` sijaitsevat Bitcoin Coren `Consensus::Params`-rakenteessa (`src/consensus/params.h`) ja asetetaan verkkokohtaisesti tiedostossa `src/kernel/chainparams.cpp` — ei tiedostossa `pocx/consensus/params.h`.

## Suorituskykyominaisuudet

### Tietokantaoperaatiot

- **Hae nykyinen delegointi:** O(n) - skannaa kaikki plotin osoitteen delegoinnit löytääkseen viimeisimmän
- **Hae delegointihistoria:** O(n) - iteroi kaikki plotin delegoinnit
- **Luo delegointi:** O(1) - yksi lisäys
- **Peruuta delegointi:** O(1) - yksi päivitys
- **Reorg (per delegointi):** O(1) - suora kumoamisdatan soveltaminen

Missä n = plotin delegointien määrä (tyypillisesti pieni, < 10)

### Muistinkäyttö

- **Per delegointi:** ~160 tavua (ForgingAssignment-rakenne)
- **Välimuistin yläpuoli:** Hajautustaulun yläpuoli muutosseurannalle
- **Tyypillinen lohko:** <10 delegointia = <2 KB muistia

### Levynkäyttö

- **Per delegointi:** ~200 tavua levyllä (LevelDB-yläpuolella)
- **10000 delegointia:** ~2 MB levytilaa
- **Merkityksetön verrattuna UTXO-joukkoon:** <0.001 % tyypillisestä chainstatesta

## Nykyiset rajoitukset ja tuleva työ

### Delegointihistorian leikkaus

**Nykyinen:** Kaikki delegoinnit tallennetaan loputtomiin

**Vaikutus:** ~200 tavua per delegointi ikuisesti

**Tulevaisuus:** Valinnainen täysin peruutettujen delegointien leikkaus N lohkon jälkeen

**Huomautus:** Tuskin tarvitaan – jopa 1 miljoonaa delegointia = 200 MB

## Testaustila

### Toteutetut testit

✅ OP_RETURN-jäsennys ja validointi
✅ Omistajuuden varmennus
✅ ConnectBlock-delegoinnin luonti
✅ ConnectBlock-peruutus
✅ DisconnectBlock-reorg-käsittely
✅ Tietokannan luku/kirjoitusoperaatiot
✅ Tilasiirtymät (UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED)
✅ RPC-komennot (get_assignment, create_assignment, revoke_assignment)
✅ Lompakon transaktion luonti

### Testien kattavuusalueet

- Yksikkötestit: `src/pocx/test/pocx_*_tests.cpp`
- Integraatiotestit: `test/pocx/functional/feature_pocx_*.py`

## Konsensussäännöt

### Delegoinnin luontisäännöt

1. **Omistajuus:** Transaktion on oltava plotin omistajan allekirjoittama (P2WPKH-syöte plotin osoitteesta, pelkkä SIGHASH_ALL)
2. **Tila:** Plotin on oltava UNASSIGNED- tai REVOKED-tilassa
3. **Muoto:** Kelvollinen OP_RETURN POCX-merkillä + 2x 20-tavuinen osoite
4. **Uniikkius:** Yksi aktiivinen delegointi per plotti kerrallaan, ja enintään yksi delegointi per plotti per lohko

### Peruutussäännöt

1. **Omistajuus:** Transaktion on oltava plotin omistajan allekirjoittama (P2WPKH-syöte plotin osoitteesta, pelkkä SIGHASH_ALL)
2. **Tila:** Plotin on oltava ASSIGNED-tilassa (ei ASSIGNING, REVOKING tai REVOKED)
3. **Muoto:** Kelvollinen OP_RETURN XCOP-merkillä + 20-tavuinen osoite
4. **Uniikkius:** Enintään yksi peruutus per plotti per lohko, eikä yhtään plotille, joka delegoitiin samassa lohkossa

### Aktivointisäännöt

- **Delegoinnin aktivointi:** `assignment_height + nForgingAssignmentDelay`
- **Peruutuksen aktivointi:** `revocation_height + nForgingRevocationDelay`
- **Viiveet:** Konfiguroitavissa verkkokohtaisesti (mainnet/testnet: 30 lohkoa ≈ 1 tunti delegoinneille, 720 lohkoa ≈ 1 päivä peruutuksille; regtest: 4 ja 8)

### Lohkon validointi

- Kelvoton delegointi/peruutus → lohko hylätään (konsensusvirhe)
- OP_RETURN-tulosteet poissuljetaan automaattisesti UTXO-joukosta (vakio Bitcoin-käyttäytyminen)
- Delegointien käsittely tapahtuu ennen UTXO-päivityksiä ConnectBlockissa

## Johtopäätökset

Toteutettu PoCX forging-delegointijärjestelmä tarjoaa:

✅ **Yksinkertaisuus:** Vakio Bitcoin-transaktioita, ei erityisiä UTXO:ita
✅ **Kustannustehokkuus:** Ei pölyvaatimusta, vain transaktiomaksut
✅ **Reorg-turvallisuus:** Kattava kumoamisdata palauttaa oikean tilan
✅ **Atomiset päivitykset:** Tietokantayhdenmukaisuus LevelDB-erien kautta
✅ **Täysi historia:** Täydellinen auditointijälki kaikista delegoinneista ajan myötä
✅ **Puhdas arkkitehtuuri:** Minimaaliset Bitcoin Core -muutokset, eristetty PoCX-koodi
✅ **Tuotantovalmis:** Täysin toteutettu, testattu ja toiminnassa

### Toteutuksen laatu

- **Koodin organisointi:** Erinomainen - selkeä erottelu Bitcoin Coren ja PoCX:n välillä
- **Virheenkäsittely:** Kattava konsensusvalidointi
- **Dokumentaatio:** Koodikommentit ja rakenne hyvin dokumentoitu
- **Testaus:** Ydintoiminnallisuus testattu, integraatio varmennettu

### Keskeiset suunnittelupäätökset vahvistettu

1. ✅ Vain OP_RETURN -lähestymistapa (vs UTXO-pohjainen)
2. ✅ Erillinen tietokantatallennus (vs Coin extraData)
3. ✅ Täysi historiaseuranta (vs vain nykyinen)
4. ✅ Omistajuus allekirjoituksella (vs UTXO:n kulutus)
5. ✅ Aktivointiviiveet (estää reorg-hyökkäykset)

Järjestelmä saavuttaa onnistuneesti kaikki arkkitehtuuritavoitteet puhtaalla, ylläpidettävällä toteutuksella.

---

[← Edellinen: Konsensus ja louhinta](3-consensus-and-mining.md) | [📘 Sisällysluettelo](index.md) | [Seuraava: Aikasynkronointi →](5-timing-security.md)
