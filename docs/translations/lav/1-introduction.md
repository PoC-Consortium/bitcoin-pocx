[📘 Satura rādītājs](index.md) | [Nākamā: Plota formāts →](2-plot-format.md)

---

# 1. nodaļa: Ievads un pārskats

## Kas ir Bitcoin-PoCX?

Bitcoin-PoCX ir Bitcoin Core integrācija, kas pievieno **jaunās paaudzes ietilpības pierādījuma (PoCX — Proof of Capacity neXt generation)** konsensa atbalstu. Tā saglabā Bitcoin Core arhitektūru un pilnībā aizstāj darba pierādījumu ar energoefektīvu ietilpības pierādījuma rakšanu.

**Galvenā atšķirība**: Šī ir **jauna ķēde** bez atpakaļejošas saderības ar Bitcoin PoW. PoCX bloki pēc dizaina nav saderīgi ar PoW mezgliem.

---

## Projekta identitāte

- **Organizācija**: Proof of Capacity Consortium
- **Projekta nosaukums**: Bitcoin-PoCX
- **Pilns nosaukums**: Bitcoin Core ar PoCX integrāciju
- **Statuss**: Mainnet darbojas (kopš 2026. gada 3. maija)

---

## Kas ir ietilpības pierādījums?

Ietilpības pierādījums (PoC — Proof of Capacity) ir konsensa mehānisms, kurā rakšanas jauda ir proporcionāla **diska vietai**, nevis skaitļošanas jaudai. Racēji iepriekš ģenerē lielus plotfailus, kas satur kriptogrāfiskās jaucējvērtības, pēc tam izmanto šos plotus, lai atrastu derīgus bloku risinājumus.

**Energoefektivitāte**: Plotfaili tiek ģenerēti vienreiz un atkārtoti izmantoti bezgalīgi. Rakšana patērē minimālu CPU jaudu — galvenokārt diska I/O.

**PoCX uzlabojumi**:
- Novērsts XOR kompresijas uzbrukums (50% laika-atmiņas kompromiss POC2)
- 16 noncu izlīdzināts izkārtojums modernai aparatūrai
- Mērogojams darba pierādījums plotu ģenerēšanā (Xn mērogošanas līmeņi)
- Vietēja C++ integrācija tieši Bitcoin Core
- Time Bending algoritms uzlabotam bloku laika sadalījumam

### Šajā dokumentācijā lietotie termini

- **Plots**: iepriekš aprēķinātu jaucējvērtību fails, kas piesaistīts vienai adresei. **Nonce**: viena 256 KiB plota vienība, ko veido 4096 **scoopi** pa 64 baitiem. **Warps**: 4096 nonces (1 GiB).
- **Plota adrese**: P2WPKH adrese, kurai plots ir piesaistīts. **Konta ID** (arī *account payload*): 20 baitu atslēgas jaucējvērtība šajā adresē, pierakstīta kā 40 heksadecimālie simboli.
- **Mērogošanas līmenis** (Xn): plotā iegultā darba pierādījuma apjoms. Kodā, RPC laukos un kļūdu nosaukumos to sauc par *compression* (kompresija).
- **Kvalitāte**: 64 bitu skaitlis, ko nonce dod pašreizējam blokam; zemāka ir labāka. **Bāzes mērķis**: grūtības apgrieztā vērtība. **Termiņš**: gaidīšanas laiks, kas izriet no kvalitātes un bāzes mērķa.
- **Kalšana**: bloka izveide un parakstīšana, kad termiņš ir pagājis. **Efektīvais parakstītājs**: adrese, kurai jāparaksta bloks: plota adrese vai — kamēr ir aktīvs piešķīrums — kalšanas adrese.

---

## Arhitektūras pārskats

### Repozitorija struktūra

```
bitcoin-pocx/
├── bitcoin/             # Bitcoin Core v31.3 + PoCX integrācija
│   └── src/pocx/        # PoCX implementācija
└── docs/                # Šī dokumentācija
```

### Integrācijas filozofija

**Minimāla integrācijas virsma**: Izmaiņas izolētas `/src/pocx/` direktorijā ar tīriem āķiem Bitcoin Core validācijā, rakšanā un RPC slāņos.

**Funkciju karodziņi**: Visas modifikācijas zem `#ifdef ENABLE_POCX` preprocesora aizsargiem. Bitcoin Core būvējas normāli, kad tie ir atspējoti.

**Augšupēja saderība**: Regulāra sinhronizācija ar Bitcoin Core atjauninājumiem tiek uzturēta caur izolētiem integrācijas punktiem.

**Vietēja C++ implementācija**: SIMD optimizēti kriptogrāfiskie algoritmi (Shabal256 ar AVX2/SSE2, scoopa aprēķins, kompresija) integrēti tieši Bitcoin Core konsensa validācijai.

---

## Galvenās funkcijas

### 1. Pilnīga konsensa aizstāšana

- **Bloka struktūra**: PoCX specifiskie lauki aizstāj PoW nonces un grūtības bitus
  - Ģenerēšanas paraksts (deterministiska rakšanas entropija)
  - Bāzes mērķis (grūtības apgrieztā vērtība)
  - PoCX pierādījums (konta ID, sēkla, nonce, kompresija, kvalitāte)
  - Bloka paraksts (pierāda plota īpašumtiesības)

- **Validācija**: 5 posmu validācijas cauruļvads no galvenes pārbaudes līdz bloka savienošanai

- **Grūtības pielāgošana**: Pielāgošana katru bloku, izmantojot neseno bāzes mērķu mainīgo vidējo

### 2. Time Bending algoritms

**Problēma**: Tradicionālais PoC bloku laiki seko eksponenciālajam sadalījumam, kas noved pie gariem blokiem, kad neviens racējs neatrod labu risinājumu.

**Risinājums**: Sadalījuma transformācija no eksponenciālā uz Weibull (forma k=3), izmantojot kubsakni: `Y = scale × (X^(1/3))`, kur `X = raw_quality / base_target`.

**Efekts**: Ārkārtīgi ātri bloki tiek aizkavēti un ārkārtīgi lēni bloki tiek saīsināti, samazinot dispersiju un saglabājot vidējo bloka laiku 120 sekundes.

**Detaļas**: [3. nodaļa: Konsensa un rakšanas process](3-consensus-and-mining.md)

### 3. Kalšanas piešķīrumu sistēma

**Iespēja**: Plotu īpašnieki var deleģēt kalšanas tiesības citām adresēm, saglabājot plotu īpašumtiesības.

**Lietošanas gadījumi**:
- Pūla rakšana (ploti piešķir pūla adresei)
- Aukstā glabāšana (rakšanas atslēga atdalīta no plotu īpašumtiesībām)
- Daudzpušu rakšana (dalīta infrastruktūra)

**Arhitektūra**: Tikai OP_RETURN dizains — nav speciālu UTXO, piešķīrumi tiek izsekoti atsevišķi chainstate datu bāzē.

**Detaļas**: [4. nodaļa: Kalšanas piešķīrumi](4-forging-assignments.md)

### 4. Aizsardzības kalšana

**Problēma**: Ātri pulksteņi varētu nodrošināt laika priekšrocības 15 sekunžu nākotnes tolerances ietvaros.

**Risinājums**: Saņemot konkurējošu bloku tam pašam augstumam (būvētu uz tā paša vecākbloka), automātiski pārbauda lokālo kvalitāti. Ja labāka, nekavējoties kaļ.

**Efekts**: Novērš stimulu pulksteņa manipulācijai — ātri pulksteņi palīdz tikai tad, ja jums jau ir labākais risinājums.

**Detaļas**: [5. nodaļa: Laika drošība](5-timing-security.md)

### 5. Dinamiskā kompresijas mērogošana

**Ekonomiskā saskaņošana**: Mērogošanas līmeņa prasības palielinās pēc grafika ar eksponenciāli augošiem intervāliem (4., 12., 28., 60., 124. gads = 1., 3., 7., 15., 31. halvings, t. i., bloka atlīdzības samazināšana uz pusi).

**Efekts**: Samazinoties bloku atlīdzībām, plotu ģenerēšanas grūtība palielinās. Uztur drošības rezervi starp plotu izveides un meklēšanas izmaksām.

**Novērš**: Ietilpības inflāciju no ātrākas aparatūras laika gaitā.

**Detaļas**: [6. nodaļa: Tīkla parametri](6-network-parameters.md)

---

## Projektēšanas filozofija

### Koda drošība

- Aizsardzības programmēšanas prakse visur
- Visaptveroša kļūdu apstrāde validācijas ceļos
- Nav ligzdotu bloķēšanu (strupceļu novēršana)
- Atomāras datu bāzes operācijas (UTXO + piešķīrumi kopā)

### Modulāra arhitektūra

- Tīra atdalīšana starp Bitcoin Core infrastruktūru un PoCX konsensu
- PoCX pamata ietvars nodrošina kriptogrāfiskos primitīvus
- Bitcoin Core nodrošina validācijas ietvaru, datu bāzi, tīklošanu

### Veiktspējas optimizācijas

- Ātrās neveiksmes validācijas secība (lētas pārbaudes vispirms)
- Viena konteksta ielāde uz iesniegumu (nav atkārtotu cs_main iegūšanu)
- Atomāras datu bāzes operācijas konsekvencei

### Reorganizāciju drošība

- Pilni atcelšanas dati piešķīrumu stāvokļa izmaiņām
- Kalšanas stāvokļa atiestatīšana ķēdes virsotnes izmaiņās
- Novecojušuma noteikšana visos validācijas punktos

---

## Kā PoCX atšķiras no darba pierādījuma

| Aspekts | Bitcoin (PoW) | Bitcoin-PoCX |
|---------|---------------|--------------|
| **Rakšanas resurss** | Skaitļošanas jauda (jaucējātrums) | Diska vieta (ietilpība) |
| **Enerģijas patēriņš** | Augsts (nepārtraukta jaukšana) | Zems (tikai diska I/O) |
| **Rakšanas process** | Atrast nonci ar jaucējvērtību < mērķis | Atrast nonci ar termiņu < pagājušais laiks |
| **Grūtība** | `bits` lauks, pielāgots ik 2016 blokus | `base_target` lauks, pielāgots katru bloku |
| **Bloka laiks** | ~10 minūtes (eksponenciālais sadalījums) | 120 sekundes (Time Bending, samazināta dispersija) |
| **Subsīdija** | 50 BTC → 25 → 12.5 → ... | 10 BTCX → 5 → 2.5 → ... |
| **Aparatūra** | ASIC (specializēta) | HDD (standarta aparatūra) |
| **Rakšanas identitāte** | Anonīma | Plota īpašnieks vai pilnvarnieks |

---

## Sistēmas prasības

### Mezgla darbība

**Tāpat kā Bitcoin Core**:
- **CPU**: Moderns x86_64 procesors
- **Atmiņa**: 4-8 GB RAM
- **Krātuve**: Var augt ~5× ātrāk nekā Bitcoin ķēde (2 minūšu bloki, piešķīrumu datu bāze)
- **Tīkls**: Stabils interneta savienojums
- **Pulkstenis**: NTP sinhronizācija ieteicama optimālai darbībai

**Piezīme**: Plotfaili NAV nepieciešami mezgla darbībai.

### Rakšanas prasības

**Papildu prasības rakšanai**:
- **Plotfaili**: Iepriekš ģenerēti, izmantojot `pocx_plotter` (atsauces implementācija)
- **Rakšanas programmatūra**: `pocx_miner` (atsauces implementācija) savienojas caur RPC
- **Maciņš**: `bitcoind` vai `bitcoin-qt` ar privātajām atslēgām rakšanas adresei. Pūla rakšanai nav nepieciešams lokāls maciņš.

---

## Darba sākšana

### 1. Būvēt Bitcoin-PoCX

```bash
# Klonēt ar apakšmoduļiem
git clone --recursive https://github.com/PoC-Consortium/bitcoin-pocx.git
cd bitcoin-pocx/bitcoin

# Būvēt (-DBUILD_GUI=ON ir nepieciešams bitcoin-qt)
cmake -B build -DBUILD_GUI=ON
cmake --build build
```

**Detaļas**: Platformai specifiskas būvēšanas instrukcijas skatiet `bitcoin/doc/build-*.md`

### 2. Palaist mezglu

```bash
./build/bin/bitcoind             # RPC serveris ir ieslēgts pēc noklusējuma
./build/bin/bitcoin-qt -server   # GUI; -server iespējo RPC ārējiem racējiem
```

**Detaļas**: [6. nodaļa: Tīkla parametri](6-network-parameters.md)

### 3. Ģenerēt plotfailus

Izmantojiet `pocx_plotter` (atsauces implementācija), lai ģenerētu PoCX formāta plotfailus.

**Detaļas**: [2. nodaļa: Plota formāts](2-plot-format.md)

### 4. Iestatīt rakšanu

Izmantojiet `pocx_miner` (atsauces implementācija), lai savienotos ar jūsu mezgla RPC saskarni.

**Detaļas**: [7. nodaļa: RPC atsauce](7-rpc-reference.md) un [8. nodaļa: Maciņa ceļvedis](8-wallet-guide.md)

---

## Atsauces

### Plota formāts

Balstīts uz POC2 formātu (Burstcoin) ar uzlabojumiem:
- Novērsts drošības trūkums (XOR kompresijas uzbrukums)
- Mērogojams darba pierādījums
- SIMD optimizēts izkārtojums
- Sēklas funkcionalitāte

### Avota projekti

- **pocx_miner**: Atsauces implementācija balstīta uz [scavenger](https://github.com/PoC-Consortium/scavenger)
- **pocx_plotter**: Atsauces implementācija balstīta uz [engraver](https://github.com/PoC-Consortium/engraver)

---

## Tehnisko specifikāciju kopsavilkums

- **Bloka laiks**: 120 sekundes (visi tīkli: mainnet, testnet, regtest)
- **Bloka subsīdija**: 10 BTCX sākotnēji, halvings ik 1050000 blokus (~4 gadi)
- **Kopējais piedāvājums**: ~21 miljons BTCX (tāpat kā Bitcoin)
- **Nākotnes tolerance**: 15 sekundes (bloki līdz 15s uz priekšu tiek pieņemti)
- **Pulksteņa brīdinājums**: 10 sekundes (brīdina operatorus par laika nobīdi)
- **Piešķīruma aizkave**: 30 bloki (~1 stunda)
- **Atsaukšanas aizkave**: 720 bloki (~24 stundas)
- **Adrešu formāts**: PoCX rakšana un kalšanas piešķīrumi pieņem tikai P2WPKH adreses (bech32, pocx1q...)

---

## Koda organizācija

**Bitcoin Core modifikācijas**: Minimālas izmaiņas pamata failos, iezīmētas ar funkciju karodziņiem `#ifdef ENABLE_POCX`

**Jauna PoCX implementācija**: Izolēta `src/pocx/` direktorijā

---

## Drošības apsvērumi

### Laika drošība

- 15 sekunžu nākotnes tolerance novērš tīkla fragmentāciju
- 10 sekunžu brīdinājuma slieksnis brīdina operatorus par pulksteņa nobīdi
- Aizsardzības kalšana novērš stimulu pulksteņa manipulācijai
- Time Bending samazina laika dispersijas ietekmi

**Detaļas**: [5. nodaļa: Laika drošība](5-timing-security.md)

### Piešķīrumu drošība

- Tikai OP_RETURN dizains (nav UTXO manipulācijas)
- Darījuma paraksts pierāda plota īpašumtiesības
- Aktivizācijas aizkaves novērš ātru stāvokļa manipulāciju
- Reorganizāciju droši atcelšanas dati visām stāvokļa izmaiņām

**Detaļas**: [4. nodaļa: Kalšanas piešķīrumi](4-forging-assignments.md)

### Konsensa drošība

- Paraksts izslēgts no bloka jaucējvērtības (novērš maināmību)
- Ierobežoti parakstu izmēri (novērš DoS)
- Kompresijas robežu validācija (novērš vājus pierādījumus)
- Grūtības pielāgošana katru bloku (reaģē uz ietilpības izmaiņām)

**Detaļas**: [3. nodaļa: Konsensa un rakšanas process](3-consensus-and-mining.md)

---

## Tīkla statuss

- **Mainnet**: Darbojas (kopš 2026. gada 3. maija)
- **Testnet**: Pieejams testēšanai
- **Regtest**: Pilnībā funkcionāls izstrādei

**Ģenēzes bloka parametri**: [6. nodaļa: Tīkla parametri](6-network-parameters.md)

---

## Nākamie soļi

**PoCX izpratnei**: Turpiniet uz [2. nodaļu: Plota formāts](2-plot-format.md), lai uzzinātu par plotfailu struktūru un formāta evolūciju.

**Rakšanas iestatīšanai**: Pārejiet uz [7. nodaļu: RPC atsauce](7-rpc-reference.md) integrācijas detaļām.

**Mezgla darbināšanai**: Pārskatiet [6. nodaļu: Tīkla parametri](6-network-parameters.md) konfigurācijas opcijām.

---

[📘 Satura rādītājs](index.md) | [Nākamā: Plota formāts →](2-plot-format.md)
