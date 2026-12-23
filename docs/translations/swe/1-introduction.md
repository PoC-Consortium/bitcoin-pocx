[📘 Innehållsförteckning](index.md) | [Nästa: Plotformat →](2-plot-format.md)

---

# Kapitel 1: Introduktion och översikt

## Vad är Bitcoin-PoCX?

Bitcoin-PoCX är en Bitcoin Core-integration som lägger till stöd för **Proof of Capacity neXt generation (PoCX)**-konsensus. Den behåller Bitcoin Cores arkitektur och ersätter Proof of Work helt med energieffektiv Proof of Capacity-mining.

**Viktig distinktion**: Detta är en **ny kedja** utan bakåtkompatibilitet med Bitcoin PoW. PoCX-block är inkompatibla med PoW-noder avsiktligt.

---

## Projektidentitet

- **Organisation**: Proof of Capacity Consortium
- **Projektnamn**: Bitcoin-PoCX
- **Fullständigt namn**: Bitcoin Core med PoCX-integration
- **Status**: Mainnet live (sedan 3 maj 2026)

---

## Vad är Proof of Capacity?

Proof of Capacity (PoC) är en konsensusmekanism där miningkraft är proportionell mot **diskutrymme** snarare än beräkningskraft. Miners förgenererar stora plotfiler som innehåller kryptografiska hashar och använder sedan dessa plotfiler för att hitta giltiga blocklösningar.

**Energieffektivitet**: Plotfiler genereras en gång och återanvänds på obestämd tid. Mining förbrukar minimal CPU-kraft - huvudsakligen disk-I/O.

**PoCX-förbättringar**:
- Åtgärdad XOR-kompressionsattack (50% tid-minnesavvägning i POC2)
- 16-nonce-justerad layout för modern hårdvara
- Skalbart proof-of-work i plotgenerering (Xn-skalningsnivåer)
- Native C++-integration direkt i Bitcoin Core
- Time Bending-algoritm för förbättrad blocktidsfördelning

### Termer i denna dokumentation

- **Plot**: en fil med förberäknade hashar som är bunden till en adress. **Nonce**: en enhet på 256 KiB i en plot, bestående av 4096 **scoops** om 64 bytes. **Warp**: 4096 nonces (1 GiB).
- **Plotadress**: den P2WPKH-adress som en plot är bunden till. **Konto-ID** (även *kontopayload*): den 20 bytes långa nyckelhashen i adressen, skriven som 40 hextecken.
- **Skalningsnivå** (Xn): mängden proof-of-work som är inbäddad i en plot. I kod, RPC-fält och felnamn kallas den *compression* (kompression).
- **Kvalitet**: det 64-bitarstal som en nonce ger för det aktuella blocket; lägre är bättre. **Basmål**: det inverterade värdet av svårigheten. **Deadline**: den väntetid som härleds ur kvalitet och basmål.
- **Forgning**: att producera och signera ett block när deadlinen har passerat. **Effektiv signerare**: den adress som måste signera blocket: plotadressen, eller forgningsadressen medan en tilldelning är aktiv.

---

## Arkitekturöversikt

### Arkivstruktur

```
bitcoin-pocx/
├── bitcoin/             # Bitcoin Core v31.3 + PoCX-integration
│   └── src/pocx/        # PoCX-implementation
└── docs/                # Denna dokumentation
```

### Integrationsfilosofi

**Minimal integrationsyta**: Ändringar isolerade i `/src/pocx/`-katalogen med rena kopplingar till Bitcoin Cores validerings-, mining- och RPC-lager.

**Funktionsflaggning**: Alla modifikationer under `#ifdef ENABLE_POCX`-preprocessordirektiv. Bitcoin Core bygger normalt när det är inaktiverat.

**Uppströmskompatibilitet**: Regelbunden synkronisering med Bitcoin Core-uppdateringar upprätthålls genom isolerade integrationspunkter.

**Native C++-implementation**: SIMD-optimerade kryptografiska algoritmer (Shabal256 med AVX2/SSE2, scoop-beräkning, kompression) integrerade direkt i Bitcoin Core för konsensusvalidering.

---

## Nyckelfunktioner

### 1. Fullständig konsensusersättning

- **Blockstruktur**: PoCX-specifika fält ersätter PoW-nonce och svårighetsbitarna
  - Generationssignatur (deterministisk miningentropi)
  - Basmål (inverterad svårighet)
  - PoCX-bevis (konto-ID, seed, nonce, kompression, kvalitet)
  - Blocksignatur (bevisar plotägarskap)

- **Validering**: 5-stegs valideringspipeline från headerkontroll till blockanslutning

- **Svårighetsjustering**: Justering varje block med glidande medelvärde av senaste basmålen

### 2. Time Bending-algoritm

**Problem**: Traditionella PoC-blocktider följer exponentiell fördelning, vilket leder till långa block när ingen miner hittar en bra lösning.

**Lösning**: Fördelningsomvandling från exponentiell till Weibull (formparameter k=3) med kubikrot: `Y = scale × (X^(1/3))` där `X = raw_quality / base_target`.

**Effekt**: Extremt snabba block fördröjs och extremt långsamma block förkortas, vilket minskar variansen samtidigt som den genomsnittliga blocktiden på 120 sekunder bevaras.

**Detaljer**: [Kapitel 3: Konsensus och mining](3-consensus-and-mining.md)

### 3. System för forgningstilldelningar

**Förmåga**: Plotägare kan delegera forgningsrättigheter till andra adresser samtidigt som plotägarskapet bibehålls.

**Användningsfall**:
- Poolmining (plottar tilldelar till pooladress)
- Kall lagring (miningnyckel separat från plotägarskap)
- Flerpartsmining (delad infrastruktur)

**Arkitektur**: OP_RETURN-baserad design - inga speciella UTXO:er, tilldelningar spåras separat i chainstate-databasen.

**Detaljer**: [Kapitel 4: Forgningstilldelningar](4-forging-assignments.md)

### 4. Defensiv forgning

**Problem**: Snabba klockor kan ge tidsfördelar inom 15-sekunders framtidstolerans.

**Lösning**: Vid mottagande av ett konkurrerande block för samma höjd (byggt på samma föräldrablock), kontrollera automatiskt lokal kvalitet. Om bättre, forga omedelbart.

**Effekt**: Eliminerar incitament för klockmanipulation - snabba klockor hjälper bara om du redan har den bästa lösningen.

**Detaljer**: [Kapitel 5: Tidssynkronisering och säkerhet](5-timing-security.md)

### 5. Dynamisk kompressionsskalning

**Ekonomisk anpassning**: Skalningsnivåkrav ökar enligt ett schema med exponentiellt växande intervall (år 4, 12, 28, 60, 124 = halveringar 1, 3, 7, 15, 31).

**Effekt**: När blockbelöningar minskar ökar plotgenereringssvårigheten. Bibehåller säkerhetsmarginal mellan plotskapande och uppslagskostnader.

**Förhindrar**: Kapacitetsinflation från snabbare hårdvara över tid.

**Detaljer**: [Kapitel 6: Nätverksparametrar](6-network-parameters.md)

---

## Designfilosofi

### Kodsäkerhet

- Defensiv programmeringspraxis genomgående
- Omfattande felhantering i valideringsvägar
- Inga nästlade lås (deadlock-förebyggande)
- Atomära databasoperationer (UTXO + tilldelningar tillsammans)

### Modulär arkitektur

- Tydlig separation mellan Bitcoin Core-infrastruktur och PoCX-konsensus
- PoCX core framework tillhandahåller kryptografiska primitiver
- Bitcoin Core tillhandahåller valideringsramverk, databas, nätverk

### Prestandaoptimeringar

- Fail-fast-valideringsordning (billiga kontroller först)
- Enskild kontextinhämtning per inlämning (inga upprepade cs_main-förvärvningar)
- Atomära databasoperationer för konsistens

### Reorg-säkerhet

- Fullständig undo-data för tillståndändringar i tilldelningar
- Forgningstillstånd återställs vid kedjetippsändringar
- Inaktualitetsdetektering vid alla valideringspunkter

---

## Hur PoCX skiljer sig från Proof of Work

| Aspekt | Bitcoin (PoW) | Bitcoin-PoCX |
|--------|---------------|--------------|
| **Miningresurs** | Beräkningskraft (hashrate) | Diskutrymme (kapacitet) |
| **Energiförbrukning** | Hög (kontinuerlig hashning) | Låg (endast disk-I/O) |
| **Miningprocess** | Hitta nonce med hash < mål | Hitta nonce med deadline < förfluten tid |
| **Svårighet** | `bits`-fält, justeras var 2016:e block | `base_target`-fält, justeras varje block |
| **Blocktid** | ~10 minuter (exponentiell fördelning) | 120 sekunder (tidsböjd, reducerad varians) |
| **Subvention** | 50 BTC → 25 → 12.5 → ... | 10 BTCX → 5 → 2.5 → ... |
| **Hårdvara** | ASIC:ar (specialiserad) | Hårddiskar (standardhårdvara) |
| **Miningidentitet** | Anonym | Plotägare eller delegat |

---

## Systemkrav

### Noddrift

**Samma som Bitcoin Core**:
- **CPU**: Modern x86_64-processor
- **Minne**: 4-8 GB RAM
- **Lagring**: Kan växa ~5× snabbare än Bitcoins kedja (2-minutersblock, tilldelningsdatabas)
- **Nätverk**: Stabil internetanslutning
- **Klocka**: NTP-synkronisering rekommenderas för optimal drift

**Notera**: Plotfiler krävs INTE för noddrift.

### Miningkrav

**Ytterligare krav för mining**:
- **Plotfiler**: Förgenererade med `pocx_plotter` (referensimplementation)
- **Miningprogramvara**: `pocx_miner` (referensimplementation) ansluter via RPC
- **Plånbok**: `bitcoind` eller `bitcoin-qt` med privata nycklar för miningadress. Poolmining kräver inte lokal plånbok.

---

## Kom igång

### 1. Bygg Bitcoin-PoCX

```bash
# Klona med submoduler
git clone --recursive https://github.com/PoC-Consortium/bitcoin-pocx.git
cd bitcoin-pocx/bitcoin

# Bygg (-DBUILD_GUI=ON krävs för bitcoin-qt)
cmake -B build -DBUILD_GUI=ON
cmake --build build
```

**Detaljer**: Se `bitcoin/doc/build-*.md` för plattformsspecifika bygginstruktioner

### 2. Kör nod

```bash
./build/bin/bitcoind             # RPC-servern är på som standard
./build/bin/bitcoin-qt -server   # GUI; -server aktiverar RPC för externa miners
```

**Detaljer**: [Kapitel 6: Nätverksparametrar](6-network-parameters.md)

### 3. Generera plotfiler

Använd `pocx_plotter` (referensimplementation) för att generera PoCX-formaterade plotfiler.

**Detaljer**: [Kapitel 2: Plotformat](2-plot-format.md)

### 4. Konfigurera mining

Använd `pocx_miner` (referensimplementation) för att ansluta till din nods RPC-gränssnitt.

**Detaljer**: [Kapitel 7: RPC-referens](7-rpc-reference.md) och [Kapitel 8: Plånboksguide](8-wallet-guide.md)

---

## Attribution

### Plotformat

Baserat på POC2-format (Burstcoin) med förbättringar:
- Åtgärdad säkerhetsbrist (XOR-kompressionsattack)
- Skalbart proof-of-work
- SIMD-optimerad layout
- Seed-funktionalitet

### Källprojekt

- **pocx_miner**: Referensimplementation baserad på [scavenger](https://github.com/PoC-Consortium/scavenger)
- **pocx_plotter**: Referensimplementation baserad på [engraver](https://github.com/PoC-Consortium/engraver)

---

## Sammanfattning av tekniska specifikationer

- **Blocktid**: 120 sekunder (alla nätverk: mainnet, testnet, regtest)
- **Blocksubvention**: 10 BTCX initialt, halvering var 1050000:e block (~4 år)
- **Total tillgång**: ~21 miljoner BTCX (samma som Bitcoin)
- **Framtidstolerans**: 15 sekunder (block upp till 15s framåt accepteras)
- **Klockvarning**: 10 sekunder (varnar operatörer om tidsdrift)
- **Tilldelningsfördröjning**: 30 block (~1 timme)
- **Återkallelsefördröjning**: 720 block (~24 timmar)
- **Adressformat**: PoCX-mining och forgningstilldelningar accepterar endast P2WPKH-adresser (bech32, pocx1q...)

---

## Kodorganisation

**Bitcoin Core-modifikationer**: Minimala ändringar i kärnfiler, funktionsflaggade med `#ifdef ENABLE_POCX`

**Ny PoCX-implementation**: Isolerad i `src/pocx/`-katalogen

---

## Säkerhetsöverväganden

### Tidssäkerhet

- 15 sekunders framtidstolerans förhindrar nätverksfragmentering
- 10 sekunders varningströskel alerterar operatörer om klockdrift
- Defensiv forgning eliminerar incitament för klockmanipulation
- Time Bending reducerar inverkan av tidsvarians

**Detaljer**: [Kapitel 5: Tidssynkronisering och säkerhet](5-timing-security.md)

### Tilldelningssäkerhet

- OP_RETURN-baserad design (ingen UTXO-manipulation)
- Transaktionssignatur bevisar plotägarskap
- Aktiveringsfördröjningar förhindrar snabb tillståndsmanipulation
- Reorg-säker undo-data för alla tillståndsändringar

**Detaljer**: [Kapitel 4: Forgningstilldelningar](4-forging-assignments.md)

### Konsensussäkerhet

- Signatur exkluderad från blockhash (förhindrar formbarhet)
- Begränsade signaturstorlekar (förhindrar DoS)
- Validering av kompressionsgränser (förhindrar svaga bevis)
- Svårighetsjustering varje block (responsiv för kapacitetsändringar)

**Detaljer**: [Kapitel 3: Konsensus och mining](3-consensus-and-mining.md)

---

## Nätverksstatus

- **Mainnet**: Live (sedan 3 maj 2026)
- **Testnet**: Tillgängligt för testning
- **Regtest**: Fullt funktionellt för utveckling

**Genesisblockparametrar**: [Kapitel 6: Nätverksparametrar](6-network-parameters.md)

---

## Nästa steg

**För att förstå PoCX**: Fortsätt till [Kapitel 2: Plotformat](2-plot-format.md) för att lära dig om plotfilstruktur och formatutveckling.

**För miningkonfiguration**: Hoppa till [Kapitel 7: RPC-referens](7-rpc-reference.md) för integrationsdetaljer.

**För att köra en nod**: Granska [Kapitel 6: Nätverksparametrar](6-network-parameters.md) för konfigurationsalternativ.

---

[📘 Innehållsförteckning](index.md) | [Nästa: Plotformat →](2-plot-format.md)
