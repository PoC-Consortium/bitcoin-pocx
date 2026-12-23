[← Ankstesnis: Įvadas](1-introduction.md) | [📘 Turinys](index.md) | [Toliau: Konsensusas ir kasimas →](3-consensus-and-mining.md)

---

# 2 skyrius: PoCX ploto formato specifikacija

Šis dokumentas aprašo PoCX ploto formatą - patobulintą POC2 formato versiją su pagerintu saugumu, SIMD optimizacijomis ir keičiamu darbo įrodymu.

## Formato apžvalga

PoCX ploto failuose yra iš anksto apskaičiuotos Shabal256 maišos reikšmės, organizuotos efektyvioms kasimo operacijoms. Sekant PoC tradiciją nuo POC1, **visi metaduomenys įterpti failo pavadinime** - failo antraštės nėra.

### Failo plėtinys
- **Standartinis**: `.pocx` (užbaigti plotai)
- **Vykdomas**: `.tmp` (kūrimo metu, pervadinama į `.pocx` kai užbaigta)

## Istorinis kontekstas ir pažeidžiamumo evoliucija

### POC1 formatas (palikimas)
**Du pagrindiniai pažeidžiamumai (laiko-atminties kompromisai):**

1. **PoW pasiskirstymo trūkumas**
   - Netolygus darbo įrodymo pasiskirstymas per scoop
   - Maži scoop numeriai galėjo būti skaičiuojami realiu laiku
   - **Poveikis**: Sumažinti saugyklos reikalavimai užpuolikams

2. **XOR suspaudimo ataka** (50% laiko-atminties kompromisas)
   - Išnaudojo matematines savybes 50% saugyklos sumažinimui
   - **Poveikis**: Užpuolikai galėjo kasti su puse reikalingos saugyklos

**Išdėstymo optimizacija**: Bazinis nuoseklus scoop išdėstymas HDD efektyvumui

### POC2 formatas (Burstcoin)
- ✅ **Ištaisytas PoW pasiskirstymo trūkumas**
- ❌ **XOR suspaudimo ataka vis dar įmanoma**
- **Išdėstymas**: Išlaikytas nuoseklus scoop optimizavimas

### PoCX formatas (dabartinis)
- ✅ **Ištaisytas PoW pasiskirstymas** (paveldėtas iš POC2)
- ✅ **Užkirstas kelias XOR suspaudimo atakai** (unikalu PoCX)
- ✅ **Patobulintas SIMD/GPU išdėstymas** optimizuotas lygiagrečiam apdorojimui ir atminties sujungimui
- ✅ **Keičiamas darbo įrodymas** apsaugo nuo laiko-atminties kompromisų augant skaičiavimo galiai (PoW atliekamas tik kuriant ar atnaujinant ploto failus)

## XOR-transpozicijos kodavimas

### Problema: 50% laiko-atminties kompromisas

POC1/POC2 formatuose užpuolikai galėjo išnaudoti matematinį ryšį tarp scoop, kad saugotų tik pusę duomenų ir skaičiuotų likusią dalį kasimo metu. Ši "XOR suspaudimo ataka" pakenkė saugyklos garantijai.

### Sprendimas: XOR-transpozicijos sustiprinimas

PoCX išveda savo kasimo formatą (X1) taikydamas XOR-transpozicijos kodavimą bazinių warp poroms (X0). Warp yra 4096 nonce grupė (1 GiB):

**X1 warp scoop S nonce N konstrukcijai:**
1. Imkite scoop S nonce N iš pirmo X0 warp (tiesioginė pozicija)
2. Imkite scoop N nonce S iš antro X0 warp (transponuota pozicija)
3. XOR dvi 64 baitų reikšmes gauti X1 scoop

Transpozicijos žingsnis sukeičia scoop ir nonce indeksus. Matricos terminais - kur eilutės reprezentuoja scoop, o stulpeliai reprezentuoja nonce - jis sujungia elementą pozicijoje (S, N) pirmame warp su elementu pozicijoje (N, S) antrame.

### Kodėl tai pašalina ataką

XOR-transpozicija susieja kiekvieną scoop su visa eilute ir visu stulpeliu pagrindiniuose X0 duomenyse. Vieno X1 scoop atkūrimui reikia prieigos prie duomenų, apimančių visus 4096 scoop indeksus. Bet koks bandymas skaičiuoti trūkstamus duomenis pareikalautų atgeneruoti 4096 pilnus nonce, o ne vieną nonce - pašalinant asimetrinę kaštų struktūrą, kurią išnaudojo XOR ataka.

Todėl pilno X1 warp saugojimas tampa vienintele skaičiavimų požiūriu perspektyvia strategija kasėjams.

## Failo pavadinimo metaduomenų struktūra

Visi ploto metaduomenys užkoduoti failo pavadinime šiuo tiksliu formatu:

```
{ACCOUNT_PAYLOAD}_{SEED}_{WARPS}_{SCALING}.pocx
```

### Failo pavadinimo komponentai

1. **ACCOUNT_PAYLOAD** (40 šešioliktainių simbolių)
   - Neapdoroti 20 baitų paskyros duomenys kaip didžiosios šešioliktainės
   - Nepriklausoma nuo tinklo (be tinklo ID ar kontrolinės sumos)
   - Pavyzdys: `DEADBEEFCAFEBABE1337C0DEBADC0FFEE15DEAD0`

2. **SEED** (64 šešioliktainiai simboliai)
   - 32 baitų sėklos reikšmė kaip didžiosios šešioliktainės
   - Atsitiktinė 32 baitų sėkla failo pavadinime pakeičia nuoseklią nonce numeraciją - apsaugo nuo ploto persidengimų
   - Pavyzdys: `C0FFEEBEEFCAFEBABEDEADBEEF1337C0DE42424242FEEDFACECAFED00DABAD1D`

3. **WARPS** (dešimtainis skaičius)
   - Ploto dydis, išreikštas warp; pakeičia POC1/POC2 naudotą nonce skaičių
   - 1 warp = 4096 nonce - blokas, su kuriuo veikia XOR-transpozicijos kodavimas
   - **Dydis**: 1 warp = 1073741824 baitai = 1 GiB (patogus vienetas)
   - Pavyzdys: `1024` (1 TiB plotas = 1024 warp)

4. **SCALING** (dešimtainis skaičius su X priešdėliu)
   - Mastelio lygis kaip `X{level}`
   - Didesnės reikšmės = daugiau darbo įrodymo reikalaujama
   - Pavyzdys: `X4` (2^4 = 16× POC2 sudėtingumas)

### Failo pavadinimų pavyzdžiai
```
DEADBEEFCAFEBABE1337C0DEBADC0FFEE15DEAD0_C0FFEEBEEFCAFEBABEDEADBEEF1337C0DE42424242FEEDFACECAFED00DABAD1D_1024_X4.pocx
FEEDFACEDEADC0DE123456789ABCDEF012345678_B00B1E5FEEDC0DEBABEFACE5DEA1DEADC0DE1337C0FFEEBABEFACE5BAD1DEA50_2048_X1.pocx
```


## Failo išdėstymas ir duomenų struktūra

### Hierarchinė organizacija
```
Ploto failas (BE ANTRAŠTĖS)
├── Scoop 0
│   ├── Warp 0 (Visi nonce šiam scoop/warp)
│   ├── Warp 1
│   └── ...
├── Scoop 1
│   ├── Warp 0
│   ├── Warp 1
│   └── ...
└── Scoop 4095
    ├── Warp 0
    └── ...
```

### Konstantos ir dydžiai

| Konstanta       | Dydis                   | Aprašymas                                       |
| --------------- | ----------------------- | ----------------------------------------------- |
| **HASH\_SIZE**  | 32 B                   | Vienos Shabal256 maišos išvestis                |
| **SCOOP\_SIZE** | 64 B (2 × HASH\_SIZE)  | Maišos pora skaitoma kasimo raunde              |
| **NUM\_SCOOPS** | 4096 (2¹²)             | Scoop per nonce; vienas pasirenkamas per raundą|
| **NONCE\_SIZE** | 262144 B (256 KiB)     | Visi nonce scoop (POC1/POC2 mažiausias vienetas)|
| **WARP\_SIZE**  | 1073741824 B (1 GiB)   | Mažiausias vienetas PoCX                        |

### SIMD optimizuotas ploto failo išdėstymas

PoCX įgyvendina SIMD-sąmoningą nonce prieigos šabloną, kuris įgalina vektorizuotą kelių nonce apdorojimą vienu metu. Jis remiasi konceptais iš [POC2×16 optimizavimo tyrimų](https://www.reddit.com/r/burstcoin/comments/a1qyoq/cip_announcement_poc2x16_a_new_optimized_plot/), siekiant maksimalaus atminties pralaidumo ir SIMD efektyvumo.

---

#### Tradicinis nuoseklus išdėstymas

Nuoseklus nonce saugojimas:

```
[Nonce 0: Scoop duomenys] [Nonce 1: Scoop duomenys] [Nonce 2: Scoop duomenys] ...
```

SIMD neefektyvumas: Kiekvienai SIMD juostai reikia to paties žodžio per nonce:

```
Žodis 0 iš Nonce 0 -> poslinkis 0
Žodis 0 iš Nonce 1 -> poslinkis 512
Žodis 0 iš Nonce 2 -> poslinkis 1024
...
```

Išsklaidytas prieigos būdas sumažina pralaidumą.

---

#### PoCX SIMD optimizuotas išdėstymas

PoCX saugo tą patį 4 baitų žodį iš 16 iš eilės einančių nonce greta:

```
Podėlio eilutė (64 baitai):

Žodis0_N0 Žodis0_N1 Žodis0_N2 ... Žodis0_N15
Žodis1_N0 Žodis1_N1 Žodis1_N2 ... Žodis1_N15
...
```

**ASCII diagrama**

```
Tradicinis išdėstymas:

Nonce0: [Ž0][Ž1][Ž2][Ž3]...
Nonce1: [Ž0][Ž1][Ž2][Ž3]...
Nonce2: [Ž0][Ž1][Ž2][Ž3]...

PoCX išdėstymas:

Žodis0: [N0][N1][N2][N3]...[N15]
Žodis1: [N0][N1][N2][N3]...[N15]
Žodis2: [N0][N1][N2][N3]...[N15]
```

---

#### Atminties prieigos privalumai

- Viena podėlio eilutė tiekia visoms SIMD juostoms.
- Pašalina išsklaidymo-surinkimo operacijas.
- Sumažina podėlio praleidimus.
- Visiškai nuosekli atminties prieiga vektorizuotiems skaičiavimams.
- GPU taip pat gauna naudos iš 16-nonce sulygiavimo, maksimizuojant podėlio efektyvumą.

---

#### SIMD mastelio keitimas

| SIMD       | Vektoriaus plotis* | Nonce | Apdorojimo ciklai per podėlio eilutę |
|------------|-------------------|--------|---------------------------------|
| SSE2/AVX   | 128-bit           | 4      | 4 ciklai                        |
| AVX2       | 256-bit           | 8      | 2 ciklai                        |
| AVX512     | 512-bit           | 16     | 1 ciklas                        |

\* Sveikųjų skaičių operacijoms

---



## Darbo įrodymo mastelio keitimas

### Mastelio lygiai
- **X0**: Baziniai nonce be XOR-transpozicijos kodavimo (teorinis, nenaudojamas kasimui)
- **X1**: XOR-transpozicijos bazinė linija, pirmasis sustiprintas formatas (1× darbas; 2× POC2 ploto darbas, nes kiekvienas X1 warp sudaromas iš dviejų X0 warp)
- **X2**: 2× X1 darbas (2 X1 warp XOR = 4 X0 warp)
- **X3**: 4× X1 darbas (4 X1 warp XOR = 8 X0 warp)
- **…**
- **Xn**: 2^(n-1) × X1 darbas įterptas

### Privalumai
- **Reguliuojamas PoW sudėtingumas**: Padidina skaičiavimo reikalavimus neatsilikti nuo greitesnės aparatinės įrangos
- **Formato ilgaamžiškumas**: Įgalina lankstų kasimo sudėtingumo mastelio keitimą laikui bėgant

### Ploto atnaujinimas / atgalinis suderinamumas

Kai tinklas minimalų mastelio lygį padidina vienetu, plotui reikia dvigubai daugiau darbo įrodymo, kad jis būtų įskaitomas kaip ta pati talpa. Plote jau esantis darbas išlieka: atnaujinimas prideda trūkstamą darbą prie esamo failo, todėl ploto kurti iš naujo nereikia.

Neatnaujintu plotu vis dar galima kasti, nes kasimo programinė įranga gali keisti jo mastelį vykdymo metu, tačiau tada jis įskaitomas tik kaip 50% ankstesnio efektyvaus dydžio.

## Palyginimas su palikimo formatais

| Funkcija | POC1 | POC2 | PoCX |
|---------|------|------|------|
| PoW pasiskirstymas | ❌ Klaidingas | ✅ Ištaisytas | ✅ Ištaisytas |
| XOR suspaudimo ataka | ❌ Pažeidžiamas | ❌ Pažeidžiamas | ✅ Ištaisyta |
| SIMD optimizacija | ❌ Nėra | ❌ Nėra | ✅ Pažangi |
| GPU optimizacija | ❌ Nėra | ❌ Nėra | ✅ Optimizuota |
| Keičiamas darbo įrodymas | ❌ Nėra | ❌ Nėra | ✅ Taip |
| Sėklos palaikymas | ❌ Nėra | ❌ Nėra | ✅ Taip |

## Nuorodos ir papildoma literatūra

- **POC1/POC2 pagrindai**: [Burstcoin kasimo apžvalga](https://www.burstcoin.community/burstcoin-mining/) - išsamus tradicinių Proof of Capacity kasimo formatų vadovas
- **POC2×16 tyrimai**: [CIP skelbimas: POC2×16 - naujas optimizuotas ploto formatas](https://www.reddit.com/r/burstcoin/comments/a1qyoq/cip_announcement_poc2x16_a_new_optimized_plot/) - originalūs SIMD optimizavimo tyrimai, kurie įkvėpė PoCX
- **Shabal maišos algoritmas**: [Saphir projektas: Shabal, pateikimas NIST kriptografinių maišos algoritmų konkursui](https://www.cs.rit.edu/~ark/20090927/Round2Candidates/Shabal.pdf) - Shabal256 algoritmo, naudojamo PoC kasime, techninė specifikacija

---

[← Ankstesnis: Įvadas](1-introduction.md) | [📘 Turinys](index.md) | [Toliau: Konsensusas ir kasimas →](3-consensus-and-mining.md)
