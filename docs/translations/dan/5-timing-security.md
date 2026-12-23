[← Forrige: Forging Assignments](4-forging-assignments.md) | [📘 Indholdsfortegnelse](index.md) | [Næste: Netværksparametre →](6-network-parameters.md)

---

# Kapitel 5: Tidssynkronisering og sikkerhed

## Oversigt

PoCX-konsensus kræver præcis tidssynkronisering på tværs af netværket. Dette kapitel dokumenterer tidsrelaterede sikkerhedsmekanismer, urdriftstolerance og defensiv forging-adfærd.

**Nøglemekanismer**:
- 15-sekunders fremtidstolerance for bloktidsstempler
- 10-sekunders urdriftsadvarselssystem
- Defensiv forging (anti-urmanipulation)
- Time Bending-algoritmeintegration

---

## Indholdsfortegnelse

1. [Tidssynkroniseringskrav](#tidssynkroniseringskrav)
2. [Urdriftsdetektion og advarsler](#urdriftsdetektion-og-advarsler)
3. [Defensiv forging-mekanisme](#defensiv-forging-mekanisme)
4. [Sikkerhedstrusselanalyse](#sikkerhedstrusselanalyse)
5. [Bedste praksis for node-operatører](#bedste-praksis-for-node-operatører)

---

## Tidssynkroniseringskrav

### Konstanter og parametre

**Bitcoin-PoCX-konfiguration:**
```cpp
// src/chain.h
static constexpr int64_t MAX_FUTURE_BLOCK_TIME = 15;  // 15 sekunder

// src/node/timeoffsets.h
static constexpr std::chrono::seconds WARN_THRESHOLD{10};  // 10 sekunder
```

### Valideringskontroller

**Bloktidsstempelvalidering** (`src/validation.cpp:ContextualCheckBlockHeader()`):
```cpp
// 1. Monoton kontrol: tidsstempel >= forrige bloks tidsstempel
if (block.nTime < pindexPrev->nTime) {
    return state.Invalid("time-too-old");
}

// 2. Fremtidskontrol: tidsstempel <= nu + 15 sekunder
if (block.Time() > NodeClock::now() + std::chrono::seconds{MAX_FUTURE_BLOCK_TIME}) {
    return state.Invalid("time-too-new");
}

// 3. Deadline-kontrol: forløbet tid >= deadline
uint32_t elapsed_time = block.nTime - pindexPrev->nTime;
if (poc_time > elapsed_time) {
    return state.Invalid("bad-pocx-timing");
}
```

### Urdriftskonsekvenstabel

| Uroffset | Kan synkronisere? | Kan mine? | Valideringsstatus | Konkurrenceeffekt |
|----------|-------------------|-----------|-------------------|-------------------|
| -30s langsom | ❌ NEJ - Fremtidskontrol fejler | N/A | **DØD NODE** 💀 | Kan ikke deltage |
| -14s langsom | ✅ Ja | ✅ Ja | Sen forging, består validering | Taber væddeløb |
| 0s perfekt | ✅ Ja | ✅ Ja | Optimal | Optimal |
| +14s hurtig | ✅ Ja | ✅ Ja | Tidlig forging, består validering | Vinder væddeløb ⚠️ |
| +16s hurtig | ✅ Ja | ❌ Fremtidskontrol fejler | Kan ikke udbrede blokke | Kan synkronisere, kan ikke mine |

**Vigtig indsigt**: 15-sekunders vinduet er symmetrisk for deltagelse (±14.9s), men hurtige ure giver unfair konkurrencefordel inden for tolerancen.

### Time Bending-integration

Time Bending-algoritmen (detaljeret i [Kapitel 3](3-consensus-and-mining.md#trin-7-time-bending-beregning)) transformerer rå deadlines ved hjælp af kubikrod:

```
time_bended_deadline = scale × (deadline_seconds)^(1/3)
```

**Interaktion med urdrift**:
- Bedre løsninger forger hurtigere (kubikrod forstærker kvalitetsforskelle)
- Urdrift påvirker forgetid relativt til netværk
- Defensiv forging sikrer kvalitetsbaseret konkurrence på trods af timingvarians

---

## Urdriftsdetektion og advarsler

### Advarselssystem

Bitcoin-PoCX overvåger tidsforskydning mellem lokal node og netværkspeers.

**Advarselsmeddelelse** (når drift overstiger 10 sekunder):
> "Your computer's date and time appear to be more than 10 seconds out of sync with the network, this may lead to PoCX consensus failure. Please check your system clock." (Din computers dato og tid ser ud til at være mere end 10 sekunder ude af synkronisering med netværket. Dette kan føre til PoCX-konsensusfejl. Kontroller venligst dit systemur.)

**Implementering**: `src/node/timeoffsets.cpp`

### Designrationale

**Hvorfor 10 sekunder?**
- Giver 5-sekunders sikkerhedsbuffer før 15-sekunders tolerancegrænsen
- Strengere end Bitcoin Cores standard (10 minutter)
- Passende til PoC-timingkrav

**Forebyggende tilgang**:
- Tidlig advarsel før kritisk fejl
- Tillader operatører at rette problemer proaktivt
- Reducerer netværksfragmentering fra tidsrelaterede fejl

---

## Defensiv forging-mekanisme

### Hvad det er

Defensiv forging er en standard mineradfærd i Bitcoin-PoCX, der eliminerer timingbaserede fordele i blokproduktion. Når din miner modtager en konkurrerende blok på samme højde, kontrollerer den automatisk, om du har en bedre løsning. Hvis ja, forger den din blok øjeblikkelig, hvilket sikrer kvalitetsbaseret konkurrence i stedet for urmanipulationsbaseret konkurrence.

### Problemet

PoCX-konsensus tillader blokke med tidsstempler op til 15 sekunder i fremtiden. Denne tolerance er nødvendig for global netværkssynkronisering. Den skaber imidlertid en mulighed for urmanipulation:

**Uden defensiv forging:**
- Miner A: Korrekt tid, kvalitet 800 (bedre), venter på korrekt deadline
- Miner B: Hurtigt ur (+14s), kvalitet 1000 (dårligere), forger 14 sekunder for tidligt
- Resultat: Miner B vinder væddeløbet på trods af ringere proof-of-capacity-arbejde

**Problemet:** Urmanipulation giver fordel selv med dårligere kvalitet, hvilket underminerer proof-of-capacity-princippet.

### Løsningen: To-lags forsvar

#### Lag 1: Urdriftsadvarsel (forebyggende)

Bitcoin-PoCX overvåger tidsforskydning mellem din node og netværkspeers. Hvis dit ur drifter mere end 10 sekunder fra netværkskonsensus, modtager du en advarsel, der advarer dig om at rette urproblemer, før de forårsager problemer.

#### Lag 2: Defensiv forging (reaktiv)

Når en anden miner offentliggør en blok på samme højde, du miner:

1. **Detektion**: Din node identificerer samme-højde-konkurrence
2. **Validering**: Udtrækker og validerer den konkurrerende bloks kvalitet
3. **Sammenligning**: Kontrollerer om din kvalitet er bedre
4. **Respons**: Hvis bedre, afviser den konkurrerende blok lokalt (ikke-straffende `pocx-defensive-forge`) og forger din blok øjeblikkelig

**Resultat:** Resten af netværket modtager begge blokke og vælger den med bedre kvalitet gennem standard forkopløsning.

### Hvordan det fungerer

#### Scenarie: Samme-højde-konkurrence

```
Tid 150s: Miner B (ur +10s) forger med kvalitet 1000
           → Bloktidsstempel viser 160s (10s i fremtiden)

Tid 150s: Din node modtager Miner B's blok
           → Detekterer: samme højde, kvalitet 1000
           → Du har: kvalitet 800 (bedre!)
           → Handling: Afvis Miner B's blok lokalt, forg øjeblikkelig
           → Bloktidsstemplet rykkes frem med den resterende deadline, så
             deadline-kontrollen bestås (skal holde sig inden for 15s-tolerancen)

Tid 152s: Andre noder validerer begge blokke
           → Begge gyldige (inden for 15s tolerance)
           → Kvalitet 800 vinder (lavere = bedre)
           → Din blok bliver kæde-tip
```

#### Scenarie: Ægte reorg

```
Din mininghøjde 100, konkurrent offentliggør blok 99
→ Ikke samme-højde-konkurrence
→ Defensiv forging udløses IKKE
→ Normal reorg-håndtering fortsætter
```

### Fordele

**Nul incitament til urmanipulation**
- Hurtige ure hjælper kun, hvis du allerede har den bedste kvalitet
- Urmanipulation bliver økonomisk meningsløst

**Kvalitetsbaseret konkurrence håndhævet**
- Tvinger minere til at konkurrere på faktisk proof-of-capacity-arbejde
- Bevarer PoCX-konsensusintegritet

**Netværkssikkerhed**
- Modstandsdygtig over for timingbaserede spillestrategier
- Ingen konsensusændringer krævet - ren mineradfærd

**Fuldt automatisk**
- Ingen konfiguration nødvendig
- Udløses kun når nødvendigt
- Standardadfærd i alle Bitcoin-PoCX-noder

### Afvejninger

**Minimal orphan-rateforøgelse**
- Tilsigtet - angrebsblokke bliver orphaned
- Sker kun under faktiske urmanipulationsforsøg
- Naturligt resultat af kvalitetsbaseret forkopløsning

**Kort netværkskonkurrence**
- Netværket ser kortvarigt to konkurrerende blokke
- Løses på sekunder gennem standardvalidering
- Samme adfærd som samtidig mining i Bitcoin

### Tekniske detaljer

**Ydelsespåvirkning:** Ubetydelig
- Udløses kun ved samme-højde-konkurrence
- Bruger in-memory-data (ingen disk-I/O)
- Validering gennemføres på millisekunder

**Ressourceforbrug:** Minimalt
- Kompakt implementering i `scheduler.cpp` og `defensive_forge.cpp`
- Genbruger eksisterende valideringsinfrastruktur
- To korte mutex-anskaffelser

**Kompatibilitet:** Fuld
- Ingen konsensusregelændringer
- Fungerer med alle Bitcoin Core-funktioner
- Valgfri overvågning via debug-logfiler

**Status**: Aktiv i alle Bitcoin-PoCX-udgivelser
**Først introduceret**: 2025-10-10

---

## Sikkerhedstrusselanalyse

### Hurtigt ur-angreb (afbødet af defensiv forging)

**Angrebsvektor**:
En miner med et ur **+14s foran** kan:
1. Modtage blokke normalt (de ser gamle ud for dem)
2. Forge blokke øjeblikkelig, når deadline er passeret
3. Udsende blokke, der virker 14s "tidlige" for netværket
4. **Blokke accepteres** (inden for 15s tolerance)
5. **Vinder væddeløb** mod ærlige minere

**Konsekvens uden defensiv forging**:
Fordelen er begrænset til 14.9 sekunder (ikke nok til at springe betydeligt PoC-arbejde over), men giver konsekvent fordel i blokvæddeløb.

**Afbødning (defensiv forging)**:
- Ærlige minere detekterer samme-højde-konkurrence
- Sammenligner kvalitetsværdier
- Forger øjeblikkelig, hvis kvalitet er bedre
- **Resultat**: Hurtigt ur hjælper kun, hvis du allerede har bedste kvalitet
- **Incitament**: Nul - urmanipulation bliver økonomisk meningsløst

### Langsomt ur-fejl (kritisk)

**Fejltilstand**:
En node **>15s bagud** er katastrofal:
- Kan ikke validere indgående blokke (fremtidskontrol fejler)
- Bliver isoleret fra netværk
- Kan ikke mine eller synkronisere

**Afbødning**:
- Stærk advarsel ved 10s drift giver 5-sekunders buffer før kritisk fejl
- Operatører kan rette urproblemer proaktivt
- Klare fejlmeddelelser guider fejlfinding

---

## Bedste praksis for node-operatører

### Tidssynkroniseringsopsætning

**Anbefalet konfiguration**:
1. **Aktiver NTP**: Brug Network Time Protocol til automatisk synkronisering
   ```bash
   # Linux (systemd-timesyncd)
   sudo timedatectl set-ntp true

   # Kontroller status
   timedatectl status
   ```

2. **Bekræft urnøjagtighed**: Kontroller regelmæssigt tidsforskydning
   ```bash
   # Kontroller NTP-synkroniseringsstatus
   ntpq -p

   # Eller med chrony
   chronyc tracking
   ```

3. **Overvåg advarsler**: Hold øje med Bitcoin-PoCX-urdriftsadvarsler i logfiler

### For minere

**Ingen handling krævet**:
- Funktionen er altid aktiv
- Fungerer automatisk
- Hold blot dit systemur nøjagtigt

**Bedste praksis**:
- Brug NTP-tidssynkronisering
- Hold øje med urdriftsadvarsler
- Adresser advarsler omgående, hvis de dukker op

**Forventet adfærd**:
- Solo-mining: Defensiv forging udløses sjældent (ingen konkurrence)
- Netværksmining: Beskytter mod urmanipulationsforsøg
- Transparent drift: De fleste minere bemærker det aldrig

### Fejlfinding

**Advarsel: "10 seconds out of sync"**
- Handling: Kontroller og ret systemursynkronisering
- Konsekvens: 5-sekunders buffer før kritisk fejl
- Værktøjer: NTP, chrony, systemd-timesyncd

**Fejl: "time-too-new" på indgående blokke**
- Årsag: Dit ur er >15 sekunder langsomt
- Konsekvens: Kan ikke validere blokke, node isoleret
- Løsning: Synkroniser systemur øjeblikkelig

**Fejl: Kan ikke udbrede forgede blokke**
- Årsag: Dit ur er >15 sekunder hurtigt
- Konsekvens: Blokke afvises af netværk
- Løsning: Synkroniser systemur øjeblikkelig

---

## Designbeslutninger og rationale

### Hvorfor 15-sekunders tolerance?

**Rationale**:
- Bitcoin-PoCX variabel deadline-timing er mindre tidskritisk end fixed-timing-konsensus
- 15s giver tilstrækkelig beskyttelse, mens det forebygger netværksfragmentering

**Afvejninger**:
- Strammere tolerance = mere netværksfragmentering fra mindre drift
- Løsere tolerance = mere mulighed for timingangreb
- 15s balancerer sikkerhed og robusthed

### Hvorfor 10-sekunders advarsel?

**Ræsonnement**:
- Giver 5-sekunders sikkerhedsbuffer
- Mere passende for PoC end Bitcoins 10-minutters standard
- Tillader proaktive rettelser før kritisk fejl

### Hvorfor defensiv forging?

**Problem adresseret**:
- 15-sekunders tolerance muliggør hurtigt ur-fordel
- Kvalitetsbaseret konsensus kunne undermineres af timingmanipulation

**Løsningsfordele**:
- Nul-omkostningsforsvar (ingen konsensusændringer)
- Automatisk drift
- Eliminerer angrebsincitament
- Bevarer proof-of-capacity-principper

### Hvorfor ingen intra-netværkstidssynkronisering?

**Sikkerhedsræsonnement**:
- Moderne Bitcoin Core fjernede peer-baseret tidsjustering
- Sårbar over for Sybil-angreb på opfattet netværkstid
- PoCX undgår bevidst at stole på netværksinterne tidskilder
- Systemur er mere troværdigt end peer-konsensus
- Operatører bør synkronisere ved hjælp af NTP eller tilsvarende ekstern tidskilde
- Noder overvåger deres egen drift og udsender advarsler, hvis lokalt ur afviger mere end 10 sekunder fra den mediane tidsforskydning rapporteret af udgående peers (kun advarsel, uret justeres aldrig)

---

## Implementeringsreferencer

**Kernefiler**:
- Tidsvalidering: `src/validation.cpp:ContextualCheckBlockHeader()`
- Fremtidstolerancekonstant: `src/chain.h`
- Advarselsgrænseværdi: `src/node/timeoffsets.h`
- Tidsforskydningsovervågning: `src/node/timeoffsets.cpp`
- Defensiv forging: `src/pocx/mining/scheduler.cpp`, `src/pocx/mining/defensive_forge.cpp`

**Relateret dokumentation**:
- Time Bending-algoritme: [Kapitel 3: Konsensus og mining](3-consensus-and-mining.md#trin-7-time-bending-beregning)
- Blokvalidering: [Kapitel 3: Blokvalidering](3-consensus-and-mining.md#blokvalidering)

---

**Genereret**: 2025-10-10
**Status**: Komplet implementering
**Dækning**: Tidssynkroniseringskrav, urdrifthåndtering, defensiv forging

---

[← Forrige: Forging Assignments](4-forging-assignments.md) | [📘 Indholdsfortegnelse](index.md) | [Næste: Netværksparametre →](6-network-parameters.md)
