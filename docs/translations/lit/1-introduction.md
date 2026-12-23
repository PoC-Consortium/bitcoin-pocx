[📘 Turinys](index.md) | [Toliau: Ploto formatas →](2-plot-format.md)

---

# 1 skyrius: Įvadas ir apžvalga

## Kas yra Bitcoin-PoCX?

Bitcoin-PoCX yra Bitcoin Core integracija, pridedanti **Proof of Capacity neXt generation (PoCX)** konsensuso palaikymą. Ji išlaiko Bitcoin Core architektūrą ir visiškai pakeičia Proof of Work energiją taupančiu Proof of Capacity kasimu.

**Pagrindinis skirtumas**: Tai yra **nauja grandinė** be atgalinio suderinamumo su Bitcoin PoW. PoCX blokai pagal projektą nesuderinami su PoW mazgais.

---

## Projekto tapatybė

- **Organizacija**: Proof of Capacity Consortium
- **Projekto pavadinimas**: Bitcoin-PoCX
- **Pilnas pavadinimas**: Bitcoin Core su PoCX integracija
- **Būsena**: Pagrindinis tinklas veikia (nuo 2026 m. gegužės 3 d.)

---

## Kas yra Proof of Capacity?

Proof of Capacity (PoC) yra konsensuso mechanizmas, kuriame kasimo galia proporcinga **disko vietai**, o ne skaičiavimo galiai. Kasėjai iš anksto generuoja didelius ploto failus, kuriuose yra kriptografinės maišos, tada naudoja šiuos plotus galimiems bloko sprendimams rasti.

**Energijos efektyvumas**: Ploto failai generuojami vieną kartą ir naudojami neribotą laiką. Kasimas sunaudoja minimaliai procesoriaus galios - daugiausia disko I/O.

**PoCX patobulinimai**:
- Ištaisyta XOR suspaudimo ataka (50% laiko-atminties kompromisas POC2)
- 16-nonce sulygiuotas išdėstymas šiuolaikinei aparatinei įrangai
- Keičiamas darbo įrodymas ploto generavime (Xn mastelio lygiai)
- Natūrali C++ integracija tiesiai į Bitcoin Core
- Laiko lenkimo algoritmas patobulintam bloko laiko pasiskirstymui

### Šioje dokumentacijoje vartojamos sąvokos

- **Plotas** (angl. *plot*): iš anksto apskaičiuotų maišų failas, susietas su vienu adresu. **Nonce**: vienas 256 KiB ploto vienetas, sudarytas iš 4096 **scoop** po 64 baitus. **Warp**: 4096 nonce (1 GiB).
- **Ploto adresas**: P2WPKH adresas, su kuriuo susietas plotas. **Paskyros ID** (dar vadinamas *account payload*): tame adrese esanti 20 baitų rakto maiša, užrašoma 40 šešioliktainių simbolių.
- **Mastelio lygis** (Xn): į plotą įterpto darbo įrodymo kiekis. Kode, RPC laukuose ir klaidų pavadinimuose jis vadinamas *compression* (suspaudimas).
- **Kokybė**: 64 bitų skaičius, kurį nonce duoda dabartiniam blokui; mažesnis yra geresnis. **Bazinis tikslas**: sudėtingumo atvirkštinė reikšmė. **Terminas**: laukimo laikas, išvedamas iš kokybės ir bazinio tikslo.
- **Kalimas**: bloko sukūrimas ir pasirašymas praėjus terminui. **Efektyvusis pasirašytojas**: adresas, kuris turi pasirašyti bloką: ploto adresas arba, kol priskyrimas aktyvus, kalimo adresas.

---

## Architektūros apžvalga

### Saugyklos struktūra

```
bitcoin-pocx/
├── bitcoin/             # Bitcoin Core v31.3 + PoCX integracija
│   └── src/pocx/        # PoCX įgyvendinimas
└── docs/                # Ši dokumentacija
```

### Integracijos filosofija

**Minimali integracijos aplinka**: Pakeitimai izoliuoti `/src/pocx/` kataloge su švariomis jungtimis į Bitcoin Core validacijos, kasimo ir RPC sluoksnius.

**Funkcijų žymėjimas**: Visi pakeitimai pažymėti `#ifdef ENABLE_POCX` preprocesoriaus sargybiniais. Bitcoin Core kompiliuojasi normaliai, kai išjungta.

**Suderinamumas su pirminiu kodu**: Reguliarus sinchronizavimas su Bitcoin Core atnaujinimais palaikomas per izoliuotus integracijos taškus.

**Natūralus C++ įgyvendinimas**: SIMD optimizuoti kriptografiniai algoritmai (Shabal256 su AVX2/SSE2, scoop skaičiavimas, suspaudimas) integruoti tiesiai į Bitcoin Core konsensuso validacijai.

---

## Pagrindinės funkcijos

### 1. Pilnas konsensuso pakeitimas

- **Bloko struktūra**: PoCX specifiniai laukai pakeičia PoW nonce ir sudėtingumo bitus
  - Generavimo parašas (deterministinė kasimo entropija)
  - Bazinis tikslas (sudėtingumo atvirkštinė reikšmė)
  - PoCX įrodymas (paskyros ID, sėkla, nonce, suspaudimas, kokybė)
  - Bloko parašas (įrodo ploto nuosavybę)

- **Validacija**: 5 etapų validacijos konvejeris nuo antraštės patikros iki bloko prijungimo

- **Sudėtingumo koregavimas**: Koregavimas kiekviename bloke naudojant paskutinių bazinių tikslų slenkantį vidurkį

### 2. Laiko lenkimo algoritmas

**Problema**: Tradiciniai PoC bloko laikai seka eksponentinį pasiskirstymą, sukeliantį ilgus blokus, kai joks kasėjas neranda gero sprendimo.

**Sprendimas**: Pasiskirstymo transformacija iš eksponentinio į Weibull (formos parametras k=3) naudojant kubinę šaknį: `Y = scale × (X^(1/3))`, kur `X = raw_quality / base_target`.

**Poveikis**: Itin greiti blokai atidedami, o itin lėti sutrumpinami - taip sumažinama dispersija ir išlaikomas 120 sekundžių vidutinis bloko laikas.

**Detalės**: [3 skyrius: Konsensusas ir kasimas](3-consensus-and-mining.md)

### 3. Kalimo priskyrimo sistema

**Galimybė**: Ploto savininkai gali deleguoti kalimo teises kitiems adresams, išlaikydami ploto nuosavybę.

**Naudojimo atvejai**:
- Baseinų kasimas (plotai priskirti baseino adresui)
- Šaltoji saugykla (kasimo raktas atskirtas nuo ploto nuosavybės)
- Daugiašalis kasimas (bendra infrastruktūra)

**Architektūra**: Tik OP_RETURN dizainas - jokių specialių UTXO, priskyrimai sekami atskirai chainstate duomenų bazėje.

**Detalės**: [4 skyrius: Kalimo priskyrimai](4-forging-assignments.md)

### 4. Gynybinis kalimas

**Problema**: Greiti laikrodžiai galėtų suteikti laiko pranašumą 15 sekundžių ateities tolerancijos ribose.

**Sprendimas**: Gavus konkuruojantį bloką tam pačiam aukščiui (pastatytą ant to paties pirminio bloko), automatiškai tikrinama vietinė kokybė. Jei geresnė, kalama iš karto.

**Poveikis**: Pašalina paskatą laikrodžio manipuliavimui - greiti laikrodžiai padeda tik jei jau turite geriausią sprendimą.

**Detalės**: [5 skyrius: Laiko sinchronizacija](5-timing-security.md)

### 5. Dinaminis suspaudimo mastelio keitimas

**Ekonominis suderinimas**: Mastelio lygio reikalavimai didėja pagal eksponentiškai išdėstytą grafiką (4, 12, 28, 60, 124 metai = pusėjimai 1, 3, 7, 15, 31).

**Poveikis**: Mažėjant bloko atlyginimams, ploto generavimo sudėtingumas didėja. Išlaiko saugumo ribą tarp ploto kūrimo ir paieškos kaštų.

**Apsaugo**: Nuo talpos infliacijos dėl greitesnės aparatinės įrangos laikui bėgant.

**Detalės**: [6 skyrius: Tinklo parametrai](6-network-parameters.md)

---

## Projektavimo filosofija

### Kodo saugumas

- Gynybinio programavimo praktikos visame kode
- Išsamus klaidų tvarkymas validacijos keliuose
- Jokių įdėtų užraktų (aklavietės prevencija)
- Atominės duomenų bazės operacijos (UTXO + priskyrimai kartu)

### Modulinė architektūra

- Švarus atskyrimas tarp Bitcoin Core infrastruktūros ir PoCX konsensuso
- PoCX pagrindinis karkasas teikia kriptografinius primityvus
- Bitcoin Core teikia validacijos karkasą, duomenų bazę, tinklaveiką

### Našumo optimizacijos

- Greito atmetimo validacijos tvarka (pigios patikros pirma)
- Vienas konteksto gavimas kiekvienam pateikimui (be pakartotinių cs_main užgrobimų)
- Atominės duomenų bazės operacijos nuoseklumui

### Reorganizacijos saugumas

- Pilni anuliavimo (undo) duomenys priskyrimo būsenos pakeitimams
- Kalimo būsenos atstatymas pasikeitus grandinės viršūnei
- Pasenimo aptikimas visuose validacijos taškuose

---

## Kuo PoCX skiriasi nuo Proof of Work

| Aspektas | Bitcoin (PoW) | Bitcoin-PoCX |
|----------|---------------|--------------|
| **Kasimo išteklius** | Skaičiavimo galia (maišos greitis) | Disko vieta (talpa) |
| **Energijos suvartojimas** | Didelis (nuolatinis maišymas) | Mažas (tik disko I/O) |
| **Kasimo procesas** | Rasti nonce su maiša < tikslas | Rasti nonce su terminu < praėjęs laikas |
| **Sudėtingumas** | `bits` laukas, koreguojamas kas 2016 blokų | `base_target` laukas, koreguojamas kiekviename bloke |
| **Bloko laikas** | ~10 minučių (eksponentinis pasiskirstymas) | 120 sekundžių (laiko lenkimas, sumažinta dispersija) |
| **Subsidija** | 50 BTC → 25 → 12.5 → ... | 10 BTCX → 5 → 2.5 → ... |
| **Aparatinė įranga** | ASIC (specializuota) | HDD (įprastinė aparatinė įranga) |
| **Kasimo tapatybė** | Anoniminė | Ploto savininkas arba įgaliotinis |

---

## Sistemos reikalavimai

### Mazgo veikimas

**Tokie pat kaip Bitcoin Core**:
- **Procesorius**: Šiuolaikinis x86_64 procesorius
- **Atmintis**: 4-8 GB RAM
- **Saugykla**: Gali augti ~5× greičiau nei Bitcoin grandinė (2 minučių blokai, priskyrimo duomenų bazė)
- **Tinklas**: Stabilus interneto ryšys
- **Laikrodis**: Rekomenduojama NTP sinchronizacija optimaliam veikimui

**Pastaba**: Ploto failai NĖRA reikalingi mazgo veikimui.

### Kasimo reikalavimai

**Papildomi reikalavimai kasimui**:
- **Ploto failai**: Iš anksto sugeneruoti naudojant `pocx_plotter` (referencinis įgyvendinimas)
- **Kasėjo programinė įranga**: `pocx_miner` (referencinis įgyvendinimas) jungiasi per RPC
- **Piniginė**: `bitcoind` arba `bitcoin-qt` su privačiais raktais kasimo adresui. Baseinų kasimui nereikia vietinės piniginės.

---

## Pradžia

### 1. Kompiliuoti Bitcoin-PoCX

```bash
# Klonuoti su submoduliais
git clone --recursive https://github.com/PoC-Consortium/bitcoin-pocx.git
cd bitcoin-pocx/bitcoin

# Kompiliuoti (bitcoin-qt reikia -DBUILD_GUI=ON)
cmake -B build -DBUILD_GUI=ON
cmake --build build
```

**Detalės**: Platformai būdingas kompiliavimo instrukcijas žr. `bitcoin/doc/build-*.md`

### 2. Paleisti mazgą

```bash
./build/bin/bitcoind             # RPC serveris įjungtas pagal numatytuosius nustatymus
./build/bin/bitcoin-qt -server   # GUI; -server įjungia RPC išoriniams kasėjams
```

**Detalės**: [6 skyrius: Tinklo parametrai](6-network-parameters.md)

### 3. Generuoti ploto failus

Naudokite `pocx_plotter` (referencinis įgyvendinimas) PoCX formato ploto failams generuoti.

**Detalės**: [2 skyrius: Ploto formatas](2-plot-format.md)

### 4. Nustatyti kasimą

Naudokite `pocx_miner` (referencinis įgyvendinimas) prisijungimui prie jūsų mazgo RPC sąsajos.

**Detalės**: [7 skyrius: RPC informacija](7-rpc-reference.md) ir [8 skyrius: Piniginės vadovas](8-wallet-guide.md)

---

## Autorystė

### Ploto formatas

Paremtas POC2 formatu (Burstcoin) su patobulinimais:
- Ištaisyta saugumo spraga (XOR suspaudimo ataka)
- Keičiamas darbo įrodymas
- SIMD optimizuotas išdėstymas
- Sėklos funkcionalumas

### Pirminiai projektai

- **pocx_miner**: Referencinis įgyvendinimas paremtas [scavenger](https://github.com/PoC-Consortium/scavenger)
- **pocx_plotter**: Referencinis įgyvendinimas paremtas [engraver](https://github.com/PoC-Consortium/engraver)

---

## Techninių specifikacijų santrauka

- **Bloko laikas**: 120 sekundžių (visuose tinkluose: mainnet, testnet, regtest)
- **Bloko subsidija**: 10 BTCX pradinė, pusėjimas kas 1050000 blokų (~4 metai)
- **Bendra pasiūla**: ~21 milijonas BTCX (kaip Bitcoin)
- **Ateities tolerancija**: 15 sekundžių (blokai iki 15s į priekį priimami)
- **Laikrodžio įspėjimas**: 10 sekundžių (įspėja operatorius apie laiko nuokrypį)
- **Priskyrimo atidėjimas**: 30 blokų (~1 valanda)
- **Atšaukimo atidėjimas**: 720 blokų (~24 valandos)
- **Adreso formatas**: PoCX kasimas ir kalimo priskyrimai priima tik P2WPKH adresus (bech32, pocx1q...)

---

## Kodo organizacija

**Bitcoin Core pakeitimai**: Minimalūs pakeitimai pagrindiniuose failuose, pažymėti su `#ifdef ENABLE_POCX`

**Naujas PoCX įgyvendinimas**: Izoliuotas `src/pocx/` kataloge

---

## Saugumo svarstybos

### Laiko saugumas

- 15 sekundžių ateities tolerancija apsaugo nuo tinklo fragmentacijos
- 10 sekundžių įspėjimo riba informuoja operatorius apie laikrodžio nuokrypį
- Gynybinis kalimas pašalina paskatą laikrodžio manipuliavimui
- Laiko lenkimas sumažina laiko dispersijos poveikį

**Detalės**: [5 skyrius: Laiko sinchronizacija](5-timing-security.md)

### Priskyrimo saugumas

- Tik OP_RETURN dizainas (jokio UTXO manipuliavimo)
- Transakcijos parašas įrodo ploto nuosavybę
- Aktyvacijos atidėjimai apsaugo nuo greito būsenos manipuliavimo
- Reorganizacijoms saugūs anuliavimo duomenys visiems būsenos pakeitimams

**Detalės**: [4 skyrius: Kalimo priskyrimai](4-forging-assignments.md)

### Konsensuso saugumas

- Parašas neįtrauktas į bloko maišą (apsaugo nuo kintamumo)
- Riboti parašų dydžiai (apsaugo nuo DoS)
- Suspaudimo ribų validacija (apsaugo nuo silpnų įrodymų)
- Sudėtingumo koregavimas kiekviename bloke (reaguoja į talpos pokyčius)

**Detalės**: [3 skyrius: Konsensusas ir kasimas](3-consensus-and-mining.md)

---

## Tinklo būsena

- **Pagrindinis tinklas**: Veikia (nuo 2026 m. gegužės 3 d.)
- **Testinis tinklas**: Prieinamas testavimui
- **Regtest**: Pilnai funkcionalus kūrimui

**Pradinio bloko parametrai**: [6 skyrius: Tinklo parametrai](6-network-parameters.md)

---

## Kiti žingsniai

**PoCX supratimui**: Tęskite su [2 skyriumi: Ploto formatas](2-plot-format.md) kad sužinotumėte apie ploto failų struktūrą ir formato evoliuciją.

**Kasimo nustatymui**: Pereikite prie [7 skyriaus: RPC informacija](7-rpc-reference.md) integracijos detalėms.

**Mazgo valdymui**: Peržiūrėkite [6 skyrių: Tinklo parametrai](6-network-parameters.md) konfigūracijos parinkčių.

---

[📘 Turinys](index.md) | [Toliau: Ploto formatas →](2-plot-format.md)
