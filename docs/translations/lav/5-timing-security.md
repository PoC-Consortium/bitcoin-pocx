[← Iepriekšējā: Kalšanas piešķīrumi](4-forging-assignments.md) | [📘 Satura rādītājs](index.md) | [Nākamā: Tīkla parametri →](6-network-parameters.md)

---

# 5. nodaļa: Laika sinhronizācija un drošība

## Pārskats

PoCX konsensam nepieciešama precīza laika sinhronizācija visā tīklā. Šī nodaļa dokumentē ar laiku saistītos drošības mehānismus, pulksteņa nobīdes toleranci un aizsardzības kalšanas uzvedību.

**Galvenie mehānismi**:
- 15 sekunžu nākotnes tolerance bloku laika zīmogiem
- 10 sekunžu pulksteņa nobīdes brīdinājuma sistēma
- Aizsardzības kalšana (pretpulksteņa manipulācija)
- Time Bending algoritma integrācija

---

## Satura rādītājs

1. [Laika sinhronizācijas prasības](#laika-sinhronizācijas-prasības)
2. [Pulksteņa nobīdes noteikšana un brīdinājumi](#pulksteņa-nobīdes-noteikšana-un-brīdinājumi)
3. [Aizsardzības kalšanas mehānisms](#aizsardzības-kalšanas-mehānisms)
4. [Drošības draudu analīze](#drošības-draudu-analīze)
5. [Labākā prakse mezglu operatoriem](#labākā-prakse-mezglu-operatoriem)
6. [Dizaina lēmumi un pamatojums](#dizaina-lēmumi-un-pamatojums)

---

## Laika sinhronizācijas prasības

### Konstantes un parametri

**Bitcoin-PoCX konfigurācija:**
```cpp
// src/chain.h
static constexpr int64_t MAX_FUTURE_BLOCK_TIME = 15;  // 15 sekundes

// src/node/timeoffsets.h
static constexpr std::chrono::seconds WARN_THRESHOLD{10};  // 10 sekundes
```

### Validācijas pārbaudes

**Bloka laika zīmoga validācija** (`src/validation.cpp:ContextualCheckBlockHeader()`):
```cpp
// 1. Nākotnes pārbaude: laika zīmogs <= tagad + 15 sekundes
if (block.Time() > NodeClock::now() + std::chrono::seconds{MAX_FUTURE_BLOCK_TIME}) {
    return state.Invalid("time-too-new");
}

// 2. Monotonā pārbaude: laika zīmogs >= iepriekšējā bloka laika zīmogs
if (block.nTime < pindexPrev->nTime) {
    return state.Invalid("time-too-old");
}

// 3. Termiņa pārbaude: pagājušais laiks >= termiņš
uint32_t elapsed_time = block.nTime - pindexPrev->nTime;
if (poc_time > elapsed_time) {
    return state.Invalid("bad-pocx-timing");
}
```

### Pulksteņa nobīdes ietekmes tabula

| Pulksteņa nobīde | Var sinhronizēties? | Var rakt? | Validācijas statuss | Konkurences efekts |
|--------------|-----------|-----------|-------------------|-------------------|
| -30s lēns | ❌ NĒ - Nākotnes pārbaude neizdodas | Nav piemērojams | Mezgls izolēts | Nevar piedalīties |
| -14s lēns | ✅ Jā | ✅ Jā | Vēla kalšana, iziet validāciju | Zaudē sacensībās |
| 0s perfekts | ✅ Jā | ✅ Jā | Optimāls | Optimāls |
| +14s ātrs | ✅ Jā | ✅ Jā | Agrīna kalšana, iziet validāciju | Uzvar sacensībās ⚠️ |
| +16s ātrs | ✅ Jā | ❌ Nākotnes pārbaude neizdodas | Nevar izplatīt blokus | Var sinhronizēties, nevar rakt |

**Galvenā atziņa**: 15 sekunžu logs ir simetrisks dalībai (±14.9s), bet ātri pulksteņi nodrošina negodīgu konkurences priekšrocību tolerances ietvaros.

### Time Bending integrācija

Time Bending algoritms (detalizēts [3. nodaļā](3-consensus-and-mining.md#7-solis-time-bending-aprēķins)) transformē neapstrādātos termiņus, izmantojot kubsakni:

```
time_bended_deadline = scale × (raw_deadline)^(1/3)
```

**Mijiedarbība ar pulksteņa nobīdi**:
- Labāki risinājumi joprojām tiek kalti pirmie (transformācija ir monotona), taču ļoti īsi termiņi tiek pastiepti, bet gari — saspiesti
- Pulksteņa nobīde ietekmē kalšanas laiku attiecībā pret tīklu
- Aizsardzības kalšana nodrošina uz kvalitāti balstītu konkurenci, neskatoties uz laika dispersiju

---

## Pulksteņa nobīdes noteikšana un brīdinājumi

### Brīdinājumu sistēma

Bitcoin-PoCX uzrauga laika nobīdi starp lokālo mezglu un tīkla vienaudžiem.

**Brīdinājuma ziņojums** (kad nobīde pārsniedz 10 sekundes):
> "Your computer's date and time appear to be more than 10 seconds out of sync with the network, this may lead to PoCX consensus failure. Please check your system clock." (Jūsu datora datums un laiks, šķiet, par vairāk nekā desmit sekundēm atšķiras no tīkla laika; tas var izraisīt PoCX konsensa kļūmi. Lūdzu, pārbaudiet sistēmas pulksteni.)

**Implementācija**: `src/node/timeoffsets.cpp`

### Dizaina pamatojums

**Kāpēc 10 sekundes?**
- Nodrošina 5 sekunžu drošības buferi pirms 15 sekunžu tolerances robežas
- Stingrāks nekā Bitcoin Core noklusējums (10 minūtes)
- Piemērots PoC laika prasībām

**Preventīvā pieeja**:
- Agrīns brīdinājums pirms kritiskas kļūmes
- Ļauj operatoriem proaktīvi novērst problēmas
- Samazina tīkla fragmentāciju no ar laiku saistītām kļūmēm

---

## Aizsardzības kalšanas mehānisms

### Kas tas ir

Aizsardzības kalšana ir standarta mezgla uzvedība Bitcoin-PoCX, kas novērš uz laiku balstītas priekšrocības bloku ražošanā. Kad jūsu mezgls saņem konkurējošu bloku, kas būvēts uz tā paša vecākbloka (tas pats augstums, tā pati virsotne), tas automātiski pārbauda, vai jums ir labāks risinājums. Ja tā, tas nekavējoties kaļ jūsu bloku, nodrošinot uz kvalitāti balstītu konkurenci, nevis uz pulksteņa manipulāciju balstītu konkurenci.

### Problēma

PoCX konsenss pieļauj blokus ar laika zīmogiem līdz 15 sekundēm nākotnē. Šī tolerance ir nepieciešama globālai tīkla sinhronizācijai. Tomēr tā rada iespēju pulksteņa manipulācijai:

**Bez aizsardzības kalšanas:**
- Racējs A: Pareizs laiks, kvalitāte 800 (labāka), gaida pienācīgu termiņu
- Racējs B: Ātrs pulkstenis (+14s), kvalitāte 1000 (sliktāka), kaļ 14 sekundes agrāk
- Rezultāts: Racējs B uzvar sacensībās, neraugoties uz zemāku ietilpības pierādījuma darbu

**Problēma:** Pulksteņa manipulācija nodrošina priekšrocību pat ar sliktāku kvalitāti, graujot ietilpības pierādījuma principu.

### Risinājums: Divslāņu aizsardzība

#### 1. slānis: Pulksteņa nobīdes brīdinājums (preventīvs)

Bitcoin-PoCX uzrauga laika nobīdi starp jūsu mezglu un tīkla vienaudžiem. Ja jūsu pulkstenis novirzās vairāk nekā 10 sekundes no tīkla konsensa, jūs saņemat brīdinājumu, kas brīdina labot pulksteņa problēmas pirms tās izraisa problēmas.

#### 2. slānis: Aizsardzības kalšana (reaktīva)

Kad cits racējs publicē bloku uz tā paša vecākbloka, uz kura rokat jūs:

1. **Noteikšana**: Jūsu mezgls identificē tā paša augstuma konkurenci
2. **Validācija**: Iegūst un validē konkurējošā bloka kvalitāti
3. **Salīdzināšana**: Pārbauda, vai jūsu kvalitāte ir labāka
4. **Reakcija**: Ja labāka, lokāli noraida konkurējošo bloku (nesodošs `pocx-defensive-forge`) un nekavējoties kaļ jūsu bloku

**Rezultāts:** Pārējais tīkls saņem abus blokus un izvēlas to ar labāku kvalitāti ar standarta sazarojuma atrisināšanu.

### Kā tas darbojas

#### Scenārijs: Tā paša augstuma konkurence

```
Laiks 150s: Racējs B (pulkstenis +10s) kaļ ar kvalitāti 1000
           → Bloka laika zīmogs rāda 160s (10s nākotnē)

Laiks 150s: Jūsu mezgls saņem racēja B bloku
           → Nosaka: tas pats augstums, kvalitāte 1000
           → Jums ir: kvalitāte 800 (labāka!)
           → Darbība: Lokāli noraidīt racēja B bloku, nekavējoties kalt
           → Bloka laika zīmogs tiek pavirzīts uz priekšu par atlikušo termiņu, lai
             termiņa pārbaude izdotos (jāpaliek 15s tolerances ietvaros)

Laiks 152s: Pārējie mezgli validē abus blokus
           → Abi derīgi (15s tolerances ietvaros)
           → Kvalitāte 800 uzvar (zemāka = labāka)
           → Jūsu bloks kļūst par ķēdes virsotni
```

#### Scenārijs: Īsta reorganizācija

```
Jūs rokat augstumā 100, konkurents publicē bloku 99
→ Nav tā paša augstuma konkurence
→ Aizsardzības kalšana NEAKTIVIZĒJAS
→ Normāla reorganizācijas apstrāde turpinās
```

### Ieguvumi

**Nulles stimuls pulksteņa manipulācijai**
- Ātri pulksteņi palīdz tikai tad, ja jums jau ir labākā kvalitāte
- Pulksteņa manipulācija kļūst ekonomiski bezjēdzīga

**Uz kvalitāti balstīta konkurence tiek nodrošināta**
- Piespiež racējus konkurēt ar faktisko ietilpības pierādījuma darbu
- Saglabā PoCX konsensa integritāti

**Tīkla drošība**
- Izturīgs pret uz laiku balstītām spēlēšanas stratēģijām
- Nav nepieciešamas konsensa izmaiņas - tīra mezgla uzvedība

**Pilnībā automātisks**
- Nav nepieciešama konfigurācija
- Aktivizējas tikai nepieciešamības gadījumā
- Standarta uzvedība visos Bitcoin-PoCX mezglos

### Kompromisi

**Minimāls bāreņu līmeņa pieaugums**
- Apzināts - uzbrukuma bloki kļūst par bāreņiem
- Notiek tikai faktiskas pulksteņa manipulācijas mēģinājumu laikā
- Dabisks uz kvalitāti balstītas sazarojuma atrisināšanas rezultāts

**Īsa tīkla konkurence**
- Tīkls īslaicīgi redz divus konkurējošus blokus
- Atrisinājas sekundēs caur standarta validāciju
- Tāda pati uzvedība kā vienlaicīga rakšana Bitcoin

### Tehniskās detaļas

- Aktivizējas tikai tā paša augstuma konkurencē
- Izmanto atmiņas datus (nav diska I/O)
- Validācija pabeidzas milisekundēs
- Kompakta implementācija failos `scheduler.cpp` un `defensive_forge.cpp`
- Atkārtoti izmanto esošo validācijas infrastruktūru
- Divas īsas mutex iegūšanas

---

## Drošības draudu analīze

### Ātrā pulksteņa uzbrukums (mazināts ar aizsardzības kalšanu)

**Uzbrukuma vektors**:
Racējs ar pulksteni **+14s uz priekšu** var:
1. Saņemt blokus normāli (to laika zīmogi pēc uzbrucēja pulksteņa izskatās veci)
2. Kalt blokus nekavējoties, kad termiņš iziet
3. Pārraidīt blokus, kas izskatās 14s "agri" tīklam
4. **Bloki tiek pieņemti** (15s tolerances ietvaros)
5. **Uzvar sacensībās** pret godīgiem racējiem

**Ietekme bez aizsardzības kalšanas**:
Priekšrocība ir ierobežota līdz 14.9 sekundēm (nepietiekami, lai izlaistu ievērojamu PoC darbu), bet nodrošina konsekventu priekšrocību bloku sacensībās.

**Mazināšana (aizsardzības kalšana)**:
- Godīgi racēji nosaka tā paša augstuma konkurenci
- Salīdzina kvalitātes vērtības
- Nekavējoties kaļ, ja kvalitāte ir labāka
- **Rezultāts**: Ātrs pulkstenis palīdz tikai tad, ja jums jau ir labākā kvalitāte
- **Stimuls**: Nulle - pulksteņa manipulācija kļūst ekonomiski bezjēdzīga

### Lēnā pulksteņa kļūme (kritiska)

**Kļūmes režīms**:
Pulkstenis, kas atpaliek par vairāk nekā 15 s, izolē mezglu:
- Nevar validēt ienākošos blokus (nākotnes pārbaude neizdodas)
- Kļūst izolēts no tīkla
- Nevar rakt vai sinhronizēties

**Mazināšana**:
- Stingrs brīdinājums pie 10s nobīdes dod 5 sekunžu buferi pirms kritiskas kļūmes
- Operatori var proaktīvi labot pulksteņa problēmas
- Skaidri kļūdu ziņojumi vada problēmu novēršanu

---

## Labākā prakse mezglu operatoriem

### Laika sinhronizācijas iestatīšana

**Ieteicamā konfigurācija**:
1. **Iespējot NTP**: Izmantojiet tīkla laika protokolu automātiskai sinhronizācijai
   ```bash
   # Linux (systemd-timesyncd)
   sudo timedatectl set-ntp true

   # Pārbaudīt statusu
   timedatectl status
   ```

2. **Pārbaudīt pulksteņa precizitāti**: Regulāri pārbaudiet laika nobīdi
   ```bash
   # Pārbaudīt NTP sinhronizācijas statusu
   ntpq -p

   # Vai ar chrony
   chronyc tracking
   ```

3. **Uzraudzīt brīdinājumus**: Sekojiet Bitcoin-PoCX pulksteņa nobīdes brīdinājumiem žurnālos

### Racējiem

**Nav nepieciešama darbība**:
- Aizsardzības kalšana vienmēr ir aktīva
- Darbojas automātiski
- Vienkārši uzturiet precīzu sistēmas pulksteni

**Labākā prakse**:
- Izmantojiet NTP laika sinhronizāciju
- Uzraugiet pulksteņa nobīdes brīdinājumus
- Nekavējoties risiniet brīdinājumus, ja tie parādās

**Paredzamā uzvedība**:
- Privāts vai viena racēja tīkls: neaktivizējas nekad (nav konkurējošu bloku)
- Publisks tīkls: aktivizējas tikai tad, ja pirms jūsu termiņa pienāk sliktāks konkurējošs bloks
- Caurspīdīga darbība: Lielākā daļa racēju to nekad nepamana

### Problēmu novēršana

**Brīdinājums: "10 seconds out of sync"**
- Darbība: Pārbaudiet un labojiet sistēmas pulksteņa sinhronizāciju
- Ietekme: 5 sekunžu buferis pirms kritiskas kļūmes
- Rīki: NTP, chrony, systemd-timesyncd

**Kļūda: "time-too-new" ienākošajiem blokiem**
- Cēlonis: Jūsu pulkstenis ir >15 sekundes lēns
- Ietekme: Nevar validēt blokus, mezgls izolēts
- Labojums: Nekavējoties sinhronizējiet sistēmas pulksteni

**Kļūda: Nevar izplatīt kaltus blokus**
- Cēlonis: Jūsu pulkstenis ir >15 sekundes ātrs
- Ietekme: Bloki noraidīti tīklā
- Labojums: Nekavējoties sinhronizējiet sistēmas pulksteni

---

## Dizaina lēmumi un pamatojums

### Kāpēc 15 sekunžu tolerance?

**Pamatojums**:
- 15s nodrošina adekvātu aizsardzību, vienlaikus novēršot tīkla fragmentāciju

**Kompromisi**:
- Stingrāka tolerance = vairāk tīkla fragmentācijas no nelielas nobīdes
- Vaļīgāka tolerance = vairāk iespēju laika uzbrukumiem
- 15s līdzsvaro drošību un izturību

### Kāpēc 10 sekunžu brīdinājums?

**Pamatojums**:
- Nodrošina 5 sekunžu drošības buferi
- Piemērotāks PoC nekā Bitcoin 10 minūšu noklusējums
- Ļauj proaktīvus labojumus pirms kritiskas kļūmes

### Kāpēc aizsardzības kalšana?

**Risināmā problēma**:
- 15 sekunžu tolerance iespējo ātra pulksteņa priekšrocību
- Uz kvalitāti balstīts konsenss varētu tikt apgrauts ar laika manipulāciju

**Risinājuma ieguvumi**:
- Nulles izmaksu aizsardzība (nav konsensa izmaiņu)
- Automātiska darbība
- Novērš uzbrukuma stimulu
- Saglabā ietilpības pierādījuma principus

### Kāpēc nav iekštīkla laika sinhronizācijas?

**Drošības pamatojums**:
- Uz vienaudžiem balstīta laika pielāgošana ir ievainojama pret Sybil uzbrukumiem uztvertajam tīkla laikam; Bitcoin Core to ir noņēmis
- PoCX apzināti izvairās paļauties uz tīkla iekšējiem laika avotiem
- Sistēmas pulkstenis ir uzticamāks nekā vienaudžu konsenss
- Operatoriem jāsinhronizē, izmantojot NTP vai līdzvērtīgu ārēju laika avotu
- Mezgli uzrauga savu nobīdi un izdod brīdinājumus, ja lokālais pulkstenis par vairāk nekā 10 sekundēm atšķiras no laika nobīdes mediānas, ko ziņo izejošie vienaudži (tikai brīdinājums, pulkstenis nekad netiek koriģēts)

---

## Implementācijas atsauces

**Pamata faili**:
- Laika validācija: `src/validation.cpp:ContextualCheckBlockHeader()`
- Nākotnes tolerances konstante: `src/chain.h`
- Brīdinājuma slieksnis: `src/node/timeoffsets.h`
- Laika nobīdes uzraudzība: `src/node/timeoffsets.cpp`
- Aizsardzības kalšana: `src/pocx/mining/scheduler.cpp`, `src/pocx/mining/defensive_forge.cpp`

**Saistītā dokumentācija**:
- Time Bending algoritms: [3. nodaļa: Konsensa un rakšanas process](3-consensus-and-mining.md#7-solis-time-bending-aprēķins)
- Bloku validācija: [3. nodaļa: Bloku validācija](3-consensus-and-mining.md#bloku-validācija)

---

[← Iepriekšējā: Kalšanas piešķīrumi](4-forging-assignments.md) | [📘 Satura rādītājs](index.md) | [Nākamā: Tīkla parametri →](6-network-parameters.md)
