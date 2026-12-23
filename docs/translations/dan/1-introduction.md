[📘 Indholdsfortegnelse](index.md) | [Næste: Plotformat →](2-plot-format.md)

---

# Kapitel 1: Introduktion og overblik

## Hvad er Bitcoin-PoCX?

Bitcoin-PoCX er en Bitcoin Core-integration, der tilføjer understøttelse af **Proof of Capacity neXt generation (PoCX)**-konsensus. Den bevarer Bitcoin Cores arkitektur og erstatter Proof of Work fuldstændigt med energieffektiv Proof of Capacity-mining.

**Vigtig distinktion**: Dette er en **ny kæde** uden bagudkompatibilitet med Bitcoin PoW. PoCX-blokke er inkompatible med PoW-noder designmæssigt.

---

## Projektidentitet

- **Organisation**: Proof of Capacity Consortium
- **Projektnavn**: Bitcoin-PoCX
- **Fulde navn**: Bitcoin Core med PoCX-integration
- **Status**: Mainnet aktivt (siden 3. maj 2026)

---

## Hvad er Proof of Capacity?

Proof of Capacity (PoC) er en konsensusmekanisme, hvor miningkraft er proportional med **diskplads** i stedet for beregningskraft. Minere forgenererer store plotfiler indeholdende kryptografiske hashes og bruger derefter disse plots til at finde gyldige blokløsninger.

**Energieffektivitet**: Plotfiler genereres en gang og genbruges på ubestemt tid. Mining bruger minimal CPU-kraft – primært disk-I/O.

**PoCX-forbedringer**:
- Rettet XOR-kompressionsangrebet (50% tid–hukommelse-afvejning i POC2)
- 16-nonce-justeret layout til moderne hardware
- Skalerbar proof-of-work i plotgenerering (Xn-skaleringsniveauer)
- Nativ C++-integration direkte i Bitcoin Core
- Time Bending-algoritme til forbedret bloktidsfordeling

### Begreber i denne dokumentation

- **Plot**: en fil med forberegnede hashes, bundet til én adresse. **Nonce**: en enhed på 256 KiB i et plot, bestående af 4096 **scoops** à 64 bytes. **Warp**: 4096 nonces (1 GiB).
- **Plotadresse**: den P2WPKH-adresse, et plot er bundet til. **Konto-ID** (også *konto-payload*): den 20-byte nøglehash i adressen, skrevet som 40 hex-tegn.
- **Skaleringsniveau** (Xn): mængden af proof-of-work, der er indlejret i et plot. I kode, RPC-felter og fejlnavne hedder det *compression*.
- **Kvalitet**: det 64-bit tal, en nonce giver for den aktuelle blok; lavere er bedre. **Base target**: det omvendte af sværhedsgraden. **Deadline**: ventetiden afledt af kvalitet og base target.
- **Forging**: at producere og signere en blok, når deadlinen er udløbet. **Effektiv underskriver**: den adresse, der skal signere blokken: plotadressen eller, mens en assignment er aktiv, forging-adressen.

---

## Arkitekturoversigt

### Repository-struktur

```
bitcoin-pocx/
├── bitcoin/             # Bitcoin Core v31.3 + PoCX integration
│   └── src/pocx/        # PoCX-implementering
└── docs/                # Denne dokumentation
```

### Integrationsfilosofi

**Minimal integrationsoverflade**: Ændringer isoleret i `/src/pocx/`-mappen med rene hooks ind i Bitcoin Core-validering, mining og RPC-lag.

**Feature-flagning**: Alle modifikationer under `#ifdef ENABLE_POCX`-præprocessorbeskyttelser. Bitcoin Core bygger normalt, når det er deaktiveret.

**Upstream-kompatibilitet**: Regelmæssig synkronisering med Bitcoin Core-opdateringer vedligeholdt gennem isolerede integrationspunkter.

**Nativ C++-implementering**: SIMD-optimerede kryptografiske algoritmer (Shabal256 med AVX2/SSE2, scoop-beregning, kompression) integreret direkte i Bitcoin Core til konsensusvalidering.

---

## Nøglefunktioner

### 1. Komplet konsensusudskiftning

- **Blokstruktur**: PoCX-specifikke felter erstatter PoW-nonce og sværhedsgrads-bits
  - Generationssignatur (deterministisk mining-entropi)
  - Base target (det omvendte af sværhedsgraden)
  - PoCX-bevis (konto-ID, seed, nonce, kompression, kvalitet)
  - Bloksignatur (beviser plotejerskab)

- **Validering**: 5-trins valideringspipeline fra header-kontrol til blokforbindelse

- **Sværhedsjustering**: Justering ved hver blok ved hjælp af glidende gennemsnit af nylige base targets

### 2. Time Bending-algoritme

**Problem**: Traditionelle PoC-bloktider følger eksponentiel fordeling, hvilket fører til lange blokke, når ingen miner finder en god løsning.

**Løsning**: Fordelingstransformation fra eksponentiel til Weibull (shape k=3) ved hjælp af kubikrod: `Y = scale × (X^(1/3))`, hvor `X = raw_quality / base_target`.

**Effekt**: Ekstremt hurtige blokke forsinkes, og ekstremt langsomme blokke forkortes, hvilket reducerer variansen, mens den gennemsnitlige bloktid på 120 sekunder bevares.

**Detaljer**: [Kapitel 3: Konsensus og mining](3-consensus-and-mining.md)

### 3. Forging Assignment-system

**Kapabilitet**: Plotejere kan delegere forging-rettigheder til andre adresser, mens de bevarer plotejerskabet.

**Anvendelsestilfælde**:
- Pool-mining (plots tildeles pooladresse)
- Cold storage (miningnøgle adskilt fra plotejerskab)
- Multi-party mining (delt infrastruktur)

**Arkitektur**: Rent OP_RETURN-design – ingen specielle UTXO'er, assignments spores separat i chainstate-databasen.

**Detaljer**: [Kapitel 4: Forging Assignments](4-forging-assignments.md)

### 4. Defensiv forging

**Problem**: Hurtige ure kunne give timing-fordele inden for 15-sekunders fremtidstolerance.

**Løsning**: Når en konkurrerende blok modtages for samme højde (bygget på samme forælderblok), kontrolleres automatisk lokal kvalitet. Hvis bedre, forges med det samme.

**Effekt**: Eliminerer incitament til urmanipulation – hurtige ure hjælper kun, hvis du allerede har den bedste løsning.

**Detaljer**: [Kapitel 5: Tidssynkronisering og sikkerhed](5-timing-security.md)

### 5. Dynamisk kompressionsskalering

**Økonomisk tilpasning**: Krav til skaleringsniveau stiger efter en tidsplan med eksponentielt voksende intervaller (år 4, 12, 28, 60, 124 = halveringer 1, 3, 7, 15, 31).

**Effekt**: Efterhånden som blokbelønninger falder, stiger sværhedsgraden for plotgenerering. Opretholder sikkerhedsmargin mellem plotoprettelse og opslagsomkostninger.

**Forebygger**: Kapacitetsinflation fra hurtigere hardware over tid.

**Detaljer**: [Kapitel 6: Netværksparametre](6-network-parameters.md)

---

## Designfilosofi

### Kodesikkerhed

- Defensiv programmeringspraksis hele vejen igennem
- Omfattende fejlhåndtering i valideringsstier
- Ingen indlejrede låse (deadlock-forebyggelse)
- Atomare databaseoperationer (UTXO + assignments sammen)

### Modulær arkitektur

- Ren adskillelse mellem Bitcoin Core-infrastruktur og PoCX-konsensus
- PoCX core framework leverer kryptografiske primitiver
- Bitcoin Core leverer valideringsramme, database, netværk

### Ydelsesoptimeringer

- Hurtig-fejl-valideringsrækkefølge (billige kontroller først)
- Enkelt konteksthentning pr. indsendelse (ingen gentagne cs_main-anskaffelser)
- Atomare databaseoperationer for konsistens

### Reorg-sikkerhed

- Fulde undo-data for assignment-tilstandsændringer
- Forging-tilstand nulstilles ved kæde-tip-ændringer
- Forældelsesdetektering på alle valideringspunkter

---

## Hvordan PoCX adskiller sig fra Proof of Work

| Aspekt | Bitcoin (PoW) | Bitcoin-PoCX |
|--------|---------------|--------------|
| **Mining-ressource** | Beregningskraft (hashrate) | Diskplads (kapacitet) |
| **Energiforbrug** | Højt (kontinuerlig hashing) | Lavt (kun disk-I/O) |
| **Mining-proces** | Find nonce med hash < target | Find nonce med deadline < forløbet tid |
| **Sværhedsgrad** | `bits`-felt, justeret hver 2016 blok | `base_target`-felt, justeret ved hver blok |
| **Bloktid** | ~10 minutter (eksponentiel fordeling) | 120 sekunder (time-bended, reduceret varians) |
| **Subsidie** | 50 BTC → 25 → 12.5 → ... | 10 BTCX → 5 → 2.5 → ... |
| **Hardware** | ASIC'er (specialiseret) | HDD'er (standardhardware) |
| **Mining-identitet** | Anonym | Plotejer eller delegeret |

---

## Systemkrav

### Node-drift

**Samme som Bitcoin Core**:
- **CPU**: Moderne x86_64-processor
- **Hukommelse**: 4-8 GB RAM
- **Lagring**: Kan vokse ~5× hurtigere end Bitcoins kæde (2-minutters blokke, assignment-database)
- **Netværk**: Stabil internetforbindelse
- **Ur**: NTP-synkronisering anbefales til optimal drift

**Bemærkning**: Plotfiler kræves IKKE til node-drift.

### Mining-krav

**Yderligere krav til mining**:
- **Plotfiler**: Forgenereret ved hjælp af `pocx_plotter` (referenceimplementering)
- **Miner-software**: `pocx_miner` (referenceimplementering) forbinder via RPC
- **Wallet**: `bitcoind` eller `bitcoin-qt` med private nøgler til miningadressen. Pool-mining kræver ikke lokal wallet.

---

## Kom godt i gang

### 1. Byg Bitcoin-PoCX

```bash
# Klon med submoduler
git clone --recursive https://github.com/PoC-Consortium/bitcoin-pocx.git
cd bitcoin-pocx/bitcoin

# Byg (-DBUILD_GUI=ON er nødvendig for bitcoin-qt)
cmake -B build -DBUILD_GUI=ON
cmake --build build
```

**Detaljer**: Se `bitcoin/doc/build-*.md` for platformsspecifikke byggeinstruktioner

### 2. Kør node

```bash
./build/bin/bitcoind             # RPC-serveren er slået til som standard
./build/bin/bitcoin-qt -server   # GUI; -server aktiverer RPC for eksterne minere
```

**Detaljer**: [Kapitel 6: Netværksparametre](6-network-parameters.md)

### 3. Generer plotfiler

Brug `pocx_plotter` (referenceimplementering) til at generere PoCX-format plotfiler.

**Detaljer**: [Kapitel 2: Plotformat](2-plot-format.md)

### 4. Opsæt mining

Brug `pocx_miner` (referenceimplementering) til at forbinde til din nodes RPC-grænseflade.

**Detaljer**: [Kapitel 7: RPC-reference](7-rpc-reference.md) og [Kapitel 8: Wallet-guide](8-wallet-guide.md)

---

## Tilskrivning

### Plotformat

Baseret på POC2-format (Burstcoin) med forbedringer:
- Rettet sikkerhedsfejl (XOR-kompressionsangreb)
- Skalerbar proof-of-work
- SIMD-optimeret layout
- Seed-funktionalitet

### Kildeprojekter

- **pocx_miner**: Referenceimplementering baseret på [scavenger](https://github.com/PoC-Consortium/scavenger)
- **pocx_plotter**: Referenceimplementering baseret på [engraver](https://github.com/PoC-Consortium/engraver)

---

## Oversigt over tekniske specifikationer

- **Bloktid**: 120 sekunder (alle netværk: mainnet, testnet, regtest)
- **Bloksubsidie**: 10 BTCX indledningsvis, halvering hver 1050000 blok (~4 år)
- **Samlet forsyning**: ~21 millioner BTCX (samme som Bitcoin)
- **Fremtidstolerance**: 15 sekunder (blokke op til 15s forud accepteres)
- **Uradvarsel**: 10 sekunder (advarer operatører om tidsdrift)
- **Assignment-forsinkelse**: 30 blokke (~1 time)
- **Tilbagekaldelsesforsinkelse**: 720 blokke (~24 timer)
- **Adresseformat**: PoCX-mining og forging assignments accepterer kun P2WPKH-adresser (bech32, pocx1q...)

---

## Kodeorganisering

**Bitcoin Core-modifikationer**: Minimale ændringer til kernefiler, feature-flagget med `#ifdef ENABLE_POCX`

**Ny PoCX-implementering**: Isoleret i `src/pocx/`-mappen

---

## Sikkerhedsovervejelser

### Timing-sikkerhed

- 15-sekunders fremtidstolerance forebygger netværksfragmentering
- 10-sekunders advarselstærskel advarer operatører om urdrift
- Defensiv forging eliminerer incitament til urmanipulation
- Time Bending reducerer virkningen af timing-varians

**Detaljer**: [Kapitel 5: Tidssynkronisering og sikkerhed](5-timing-security.md)

### Assignment-sikkerhed

- Rent OP_RETURN-design (ingen UTXO-manipulation)
- Transaktionssignatur beviser plotejerskab
- Aktiveringsforsinkelser forebygger hurtig tilstandsmanipulation
- Reorg-sikre undo-data til alle tilstandsændringer

**Detaljer**: [Kapitel 4: Forging Assignments](4-forging-assignments.md)

### Konsensussikkerhed

- Signatur ekskluderet fra blokhash (forebygger formbarhed)
- Begrænsede signaturstørrelser (forebygger DoS)
- Kompressionsgrænsevalidering (forebygger svage beviser)
- Sværhedsjustering ved hver blok (responsiv over for kapacitetsændringer)

**Detaljer**: [Kapitel 3: Konsensus og mining](3-consensus-and-mining.md)

---

## Netværksstatus

- **Mainnet**: Aktivt (siden 3. maj 2026)
- **Testnet**: Tilgængeligt til test
- **Regtest**: Fuldt funktionelt til udvikling

**Genesis-blokparametre**: [Kapitel 6: Netværksparametre](6-network-parameters.md)

---

## Næste skridt

**For at forstå PoCX**: Fortsæt til [Kapitel 2: Plotformat](2-plot-format.md) for at lære om plotfilstruktur og formatudvikling.

**For mining-opsætning**: Hop til [Kapitel 7: RPC-reference](7-rpc-reference.md) for integrationsdetaljer.

**For at køre en node**: Gennemgå [Kapitel 6: Netværksparametre](6-network-parameters.md) for konfigurationsmuligheder.

---

[📘 Indholdsfortegnelse](index.md) | [Næste: Plotformat →](2-plot-format.md)
