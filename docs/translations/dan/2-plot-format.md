[← Forrige: Introduktion](1-introduction.md) | [📘 Indholdsfortegnelse](index.md) | [Næste: Konsensus og mining →](3-consensus-and-mining.md)

---

# Kapitel 2: PoCX-plotformatspecifikation

Dette dokument beskriver PoCX-plotformatet, en forbedret version af POC2-formatet med forbedret sikkerhed, SIMD-optimeringer og skalerbar proof-of-work.

## Formatoversigt

PoCX-plotfiler indeholder forberegnede Shabal256-hashværdier organiseret til effektive miningoperationer. I overensstemmelse med PoC-traditionen siden POC1 er **al metadata indlejret i filnavnet** - der er ingen filheader.

### Filendelse
- **Standard**: `.pocx` (færdige plots)
- **Under arbejde**: `.tmp` (under plotting, omdøbes til `.pocx` ved færdiggørelse)

## Historisk kontekst og sårbarhedsudvikling

### POC1-format (ældre)
**To store sårbarheder (tid-hukommelse-afvejninger):**

1. **PoW-fordelingsfejl**
   - Ujævnt fordelt proof-of-work på tværs af scoops
   - Lave scoop-numre kunne beregnes on-the-fly
   - **Konsekvens**: Reduceret lagringskrav for angribere

2. **XOR-kompressionsangreb** (50% tid-hukommelse-afvejning)
   - Udnyttede matematiske egenskaber til at opnå 50% lagerreduktion
   - **Konsekvens**: Angribere kunne mine med halvt så meget lagerplads

**Layout-optimering**: Grundlæggende sekventielt scoop-layout til HDD-effektivitet

### POC2-format (Burstcoin)
- ✅ **Rettet PoW-fordelingsfejl**
- ❌ **XOR-kompressionsangrebet er stadig muligt**
- **Layout**: Bevarede sekventiel scoop-optimering

### PoCX-format (nuværende)
- ✅ **Rettet PoW-fordeling** (arvet fra POC2)
- ✅ **Lukket for XOR-kompressionsangrebet** (unikt for PoCX)
- ✅ **Forbedret SIMD/GPU-layout** optimeret til parallel behandling og hukommelsessamling
- ✅ **Skalerbar proof-of-work** forebygger tid–hukommelse-afvejninger, efterhånden som beregningskraft vokser (PoW udføres kun ved oprettelse eller opgradering af plotfiler)

## XOR-transpose-kodning

### Problemet: 50% tid-hukommelse-afvejning

I POC1/POC2-formater kunne angribere udnytte det matematiske forhold mellem scoops til kun at gemme halvdelen af dataene og beregne resten on-the-fly under mining. Dette "XOR-kompressionsangreb" underminerede lagergarantien.

### Løsningen: XOR-transpose-hærdning

PoCX udleder sit miningformat (X1) ved at anvende XOR-transpose-kodning på par af base-warps (X0). En warp er en gruppe på 4096 nonces (1 GiB):

**For at konstruere scoop S af nonce N i en X1-warp:**
1. Tag scoop S af nonce N fra den første X0-warp (direkte position)
2. Tag scoop N af nonce S fra den anden X0-warp (transponeret position)
3. XOR de to 64-byte-værdier for at få X1-scoopen

Transpose-trinnet bytter scoop- og nonce-indekser. I matrixtermer – hvor rækker repræsenterer scoops og kolonner repræsenterer nonces – kombinerer det elementet på position (S, N) i den første warp med elementet på (N, S) i den anden.

### Hvorfor dette eliminerer angrebet

XOR-transposen sammenlåser hver scoop med en hel række og en hel kolonne af de underliggende X0-data. Gendannelse af en enkelt X1-scoop kræver adgang til data, der spænder over alle 4096 scoop-indekser. Ethvert forsøg på at beregne manglende data ville kræve regenerering af 4096 fulde nonces i stedet for en enkelt nonce – hvilket fjerner den asymmetriske omkostningsstruktur, der udnyttes af XOR-angrebet.

Som resultat bliver lagring af den fulde X1-warp den eneste beregningsmæssigt levedygtige strategi for minere.

## Filnavn-metadatastruktur

Al plotmetadata er kodet i filnavnet ved hjælp af dette præcise format:

```
{ACCOUNT_PAYLOAD}_{SEED}_{WARPS}_{SCALING}.pocx
```

### Filnavnskomponenter

1. **ACCOUNT_PAYLOAD** (40 hex-tegn)
   - Rå 20-byte konto-payload som store hex-bogstaver
   - Netværksuafhængig (ingen netværks-ID eller checksum)
   - Eksempel: `DEADBEEFCAFEBABE1337C0DEBADC0FFEE15DEAD0`

2. **SEED** (64 hex-tegn)
   - 32-byte seed-værdi som store hex-bogstaver
   - Tilfældig 32-byte seed i filnavn erstatter fortløbende nonce-nummerering – og forebygger dermed plotoverlap
   - Eksempel: `C0FFEEBEEFCAFEBABEDEADBEEF1337C0DE42424242FEEDFACECAFED00DABAD1D`

3. **WARPS** (decimaltal)
   - Plotstørrelse i warps; erstatter det nonce-antal, POC1/POC2 brugte
   - 1 warp = 4096 nonces, den enhed, som XOR-transpose-kodningen arbejder på
   - **Størrelse**: 1 warp = 1073741824 bytes = 1 GiB (bekvem enhed)
   - Eksempel: `1024` (1 TiB plot = 1024 warps)

4. **SCALING** (X-præfiks decimal)
   - Skaleringsniveau som `X{niveau}`
   - Højere værdier = mere proof-of-work krævet
   - Eksempel: `X4` (2^4 = 16× POC2-sværhedsgrad)

### Eksempler på filnavne
```
DEADBEEFCAFEBABE1337C0DEBADC0FFEE15DEAD0_C0FFEEBEEFCAFEBABEDEADBEEF1337C0DE42424242FEEDFACECAFED00DABAD1D_1024_X4.pocx
FEEDFACEDEADC0DE123456789ABCDEF012345678_B00B1E5FEEDC0DEBABEFACE5DEA1DEADC0DE1337C0FFEEBABEFACE5BAD1DEA50_2048_X1.pocx
```


## Fillayout og datastruktur

### Hierarkisk organisering
```
Plotfil (INGEN HEADER)
├── Scoop 0
│   ├── Warp 0 (Alle nonces for denne scoop/warp)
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

### Konstanter og størrelser

| Konstant        | Størrelse                  | Beskrivelse                                     |
| --------------- | -------------------------- | ----------------------------------------------- |
| **HASH\_SIZE**  | 32 B                       | Enkelt Shabal256-hashoutput                     |
| **SCOOP\_SIZE** | 64 B (2 × HASH\_SIZE)      | Hashpar læst i en miningrunde                  |
| **NUM\_SCOOPS** | 4096 (2¹²)                 | Scoops pr. nonce; en valgt pr. runde            |
| **NONCE\_SIZE** | 262144 B (256 KiB)         | Alle scoops af en nonce (POC1/POC2 mindste enhed) |
| **WARP\_SIZE**  | 1073741824 B (1 GiB)       | Mindste enhed i PoCX                            |

### SIMD-optimeret plotfillayout

PoCX implementerer et SIMD-bevidst nonce-adgangsmønster, der muliggør vektoriseret behandling af flere nonces samtidigt. Det bygger på koncepter fra [POC2×16-optimeringsforskning](https://www.reddit.com/r/burstcoin/comments/a1qyoq/cip_announcement_poc2x16_a_new_optimized_plot/) for at maksimere hukommelsesgennemstrømning og SIMD-effektivitet.

---

#### Traditionelt sekventielt layout

Sekventiel lagring af nonces:

```
[Nonce 0: Scoop-data] [Nonce 1: Scoop-data] [Nonce 2: Scoop-data] ...
```

SIMD-ineffektivitet: Hver SIMD-bane kræver det samme ord på tværs af nonces:

```
Ord 0 fra Nonce 0 -> offset 0
Ord 0 fra Nonce 1 -> offset 512
Ord 0 fra Nonce 2 -> offset 1024
...
```

Scatter-gather-adgang reducerer gennemstrømning.

---

#### PoCX SIMD-optimeret layout

PoCX gemmer det samme 4-byte ord fra 16 fortløbende nonces sammenhængende:

```
Cache-linje (64 bytes):

Ord0_N0 Ord0_N1 Ord0_N2 ... Ord0_N15
Ord1_N0 Ord1_N1 Ord1_N2 ... Ord1_N15
...
```

**ASCII-diagram**

```
Traditionelt layout:

Nonce0: [O0][O1][O2][O3]...
Nonce1: [O0][O1][O2][O3]...
Nonce2: [O0][O1][O2][O3]...

PoCX layout:

Ord0: [N0][N1][N2][N3]...[N15]
Ord1: [N0][N1][N2][N3]...[N15]
Ord2: [N0][N1][N2][N3]...[N15]
```

---

#### Fordele ved hukommelsesadgang

- En cache-linje forsyner alle SIMD-baner.
- Eliminerer scatter-gather-operationer.
- Reducerer cache-misses.
- Fuldt sekventiel hukommelsesadgang til vektoriseret beregning.
- GPU'er drager også fordel af 16-nonce-justering, hvilket maksimerer cache-effektivitet.

---

#### SIMD-skalering

| SIMD       | Vektorbredde* | Nonces | Behandlingscyklusser pr. cache-linje |
|------------|---------------|--------|-------------------------------------|
| SSE2/AVX   | 128-bit       | 4      | 4 cyklusser                         |
| AVX2       | 256-bit       | 8      | 2 cyklusser                         |
| AVX512     | 512-bit       | 16     | 1 cyklus                            |

\* For heltaloperationer

---



## Proof-of-Work-skalering

### Skaleringsniveauer
- **X0**: Base-nonces uden XOR-transpose-kodning (teoretisk, bruges ikke til mining)
- **X1**: XOR-transpose-baseline, det første hærdede format (1× arbejde; 2× arbejdet i et POC2-plot, da hver X1-warp bygges af to X0-warps)
- **X2**: 2× X1-arbejde (XOR af 2 X1-warps = 4 X0-warps)
- **X3**: 4× X1-arbejde (XOR af 4 X1-warps = 8 X0-warps)
- **…**
- **Xn**: 2^(n-1) × X1-arbejde indlejret

### Fordele
- **Justerbar PoW-sværhedsgrad**: Øger beregningskrav for at holde trit med hurtigere hardware
- **Formatlevetid**: Muliggør fleksibel skalering af miningsværhedsgrad over tid

### Plotopgradering / bagudkompatibilitet

Når netværket hæver minimumsskaleringsniveauet med ét, skal et plot indeholde dobbelt så meget proof-of-work for at tælle for den samme kapacitet. Det arbejde, der allerede ligger i plottet, bevares: en opgradering føjer det manglende arbejde til den eksisterende fil, så det er ikke nødvendigt at genplotte.

Et plot, der ikke opgraderes, kan stadig bruges til mining, fordi miningsoftwaren kan skalere det on-the-fly, men det tæller da kun for 50% af sin tidligere effektive størrelse.

## Sammenligning med ældre formater

| Funktion | POC1 | POC2 | PoCX |
|----------|------|------|------|
| PoW-fordeling | ❌ Fejlbeheftet | ✅ Rettet | ✅ Rettet |
| XOR-kompressionsangreb | ❌ Sårbar | ❌ Sårbar | ✅ Rettet |
| SIMD-optimering | ❌ Ingen | ❌ Ingen | ✅ Avanceret |
| GPU-optimering | ❌ Ingen | ❌ Ingen | ✅ Optimeret |
| Skalerbar Proof-of-Work | ❌ Ingen | ❌ Ingen | ✅ Ja |
| Seed-understøttelse | ❌ Ingen | ❌ Ingen | ✅ Ja |

## Referencer og yderligere læsning

- **POC1/POC2-baggrund**: [Burstcoin Mining-oversigt](https://www.burstcoin.community/burstcoin-mining/) - Omfattende guide til traditionelle Proof of Capacity-miningformater
- **POC2×16-forskning**: [CIP-meddelelse: POC2×16 - Et nyt optimeret plotformat](https://www.reddit.com/r/burstcoin/comments/a1qyoq/cip_announcement_poc2x16_a_new_optimized_plot/) - Original SIMD-optimeringsforskning, der inspirerede PoCX
- **Shabal-hashalgoritme**: [Saphir-projektet: Shabal, et bidrag til NIST's kryptografiske hashalgoritmekonkurrence](https://www.cs.rit.edu/~ark/20090927/Round2Candidates/Shabal.pdf) - Teknisk specifikation af Shabal256-algoritmen brugt i PoC-mining

---

[← Forrige: Introduktion](1-introduction.md) | [📘 Indholdsfortegnelse](index.md) | [Næste: Konsensus og mining →](3-consensus-and-mining.md)
