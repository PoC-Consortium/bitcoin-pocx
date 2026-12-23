# Bitcoin-PoCX Teknisk Dokumentation

**Version**: 1.0
**Bitcoin Core-base**: v31.3
**Status**: Mainnet aktivt (siden 3. maj 2026)
**Senest opdateret**: 2026-06-08

---

## Om denne dokumentation

Dette er den komplette tekniske dokumentation for Bitcoin-PoCX, en Bitcoin Core-integration der tilføjer understøttelse af Proof of Capacity neXt generation (PoCX) konsensus. Dokumentationen er organiseret som en gennemsøgelig guide med sammenkoblede kapitler, der dækker alle aspekter af systemet.

**Målgrupper**:
- **Node-operatører**: Kapitel 1, 5, 6, 8
- **Minere**: Kapitel 2, 3, 7
- **Udviklere**: Alle kapitler
- **Forskere**: Kapitel 3, 4, 5




## Oversættelser

| | | | | | |
|---|---|---|---|---|---|
| [🇸🇦 Arabisk](../ara/index.md) | [🇧🇬 Bulgarsk](../bul/index.md) | [🇬🇧 Engelsk](../../index.md) | [🇪🇪 Estisk](../est/index.md) | [🇵🇭 Filippinsk](../fil/index.md) | [🇫🇮 Finsk](../fin/index.md) |
| [🇫🇷 Fransk](../fra/index.md) | [🇬🇷 Græsk](../ell/index.md) | [🇮🇱 Hebraisk](../heb/index.md) | [🇮🇳 Hindi](../hin/index.md) | [🇳🇱 Hollandsk](../nld/index.md) | [🇮🇩 Indonesisk](../ind/index.md) |
| [🇮🇹 Italiensk](../ita/index.md) | [🇯🇵 Japansk](../jpn/index.md) | [🇨🇳 Kinesisk](../zho/index.md) | [🇰🇷 Koreansk](../kor/index.md) | [🇱🇻 Lettisk](../lav/index.md) | [🇱🇹 Litauisk](../lit/index.md) |
| [🇳🇴 Norsk](../nor/index.md) | [🇵🇱 Polsk](../pol/index.md) | [🇵🇹 Portugisisk](../por/index.md) | [🇷🇴 Rumænsk](../ron/index.md) | [🇷🇺 Russisk](../rus/index.md) | [🇷🇸 Serbisk](../srp/index.md) |
| [🇪🇸 Spansk](../spa/index.md) | [🇰🇪 Swahili](../swa/index.md) | [🇸🇪 Svensk](../swe/index.md) | [🇨🇿 Tjekkisk](../ces/index.md) | [🇹🇷 Tyrkisk](../tur/index.md) | [🇩🇪 Tysk](../deu/index.md) |
| [🇺🇦 Ukrainsk](../ukr/index.md) | [🇭🇺 Ungarsk](../hun/index.md) | [🇻🇳 Vietnamesisk](../vie/index.md) | | | |


---

## Indholdsfortegnelse

### Del I: Grundlæggende

**[Kapitel 1: Introduktion og overblik](1-introduction.md)**
Projektoversigt, arkitektur, designfilosofi, nøglefunktioner og hvordan PoCX adskiller sig fra Proof of Work.

**[Kapitel 2: Plotfilformat](2-plot-format.md)**
Komplet specifikation af PoCX-plotformatet inklusive SIMD-optimering, proof-of-work-skalering og formatudvikling fra POC1/POC2.

**[Kapitel 3: Konsensus og mining](3-consensus-and-mining.md)**
Komplet teknisk specifikation af PoCX-konsensusmekanismen: blokstruktur, generationssignaturer, base target-justering, miningproces, valideringspipeline og Time Bending-algoritmen.

---

### Del II: Avancerede funktioner

**[Kapitel 4: Forging Assignment-system](4-forging-assignments.md)**
Ren OP_RETURN-arkitektur til delegering af forging-rettigheder: transaktionsstruktur, databasedesign, tilstandsmaskine, reorg-håndtering og RPC-grænseflade.

**[Kapitel 5: Tidssynkronisering og sikkerhed](5-timing-security.md)**
Urdriftstolerance, defensiv forging-mekanisme, anti-urmanipulation og timing-relaterede sikkerhedsovervejelser.

**[Kapitel 6: Netværksparametre](6-network-parameters.md)**
Chainparams-konfiguration, genesis-blok, konsensusparametre, coinbase-regler, dynamisk skalering og økonomisk model.

---

### Del III: Brug og integration

**[Kapitel 7: RPC-grænsefladereference](7-rpc-reference.md)**
Komplet RPC-kommandoreference til mining, assignments og blockchain-forespørgsler. Essentiel for miner- og pool-integration.

**[Kapitel 8: Wallet- og GUI-guide](8-wallet-guide.md)**
Brugervejledning til Bitcoin-PoCX Qt-wallet: forging assignment-dialog, transaktionshistorik, mining-opsætning og fejlfinding.

---

## Hurtig navigation

### For node-operatører
→ Start med [Kapitel 1: Introduktion](1-introduction.md)
→ Gennemgå derefter [Kapitel 6: Netværksparametre](6-network-parameters.md)
→ Konfigurer mining med [Kapitel 8: Wallet-guide](8-wallet-guide.md)

### For minere
→ Forstå [Kapitel 2: Plotformat](2-plot-format.md)
→ Lær processen i [Kapitel 3: Konsensus og mining](3-consensus-and-mining.md)
→ Integrer ved hjælp af [Kapitel 7: RPC-reference](7-rpc-reference.md)

### For pool-operatører
→ Gennemgå [Kapitel 4: Forging Assignments](4-forging-assignments.md)
→ Studer [Kapitel 7: RPC-reference](7-rpc-reference.md)
→ Implementer ved hjælp af assignment-RPC'er og submit_nonce

### For udviklere
→ Læs alle kapitler sekventielt
→ Krydshenvis implementeringsfiler noteret hele vejen igennem
→ Undersøg `src/pocx/`-mappestrukturen
→ Byg releases med [GUIX](../../../bitcoin/contrib/guix/README.md)

---

## Dokumentationskonventioner

**Filreferencer**: Implementeringsdetaljer refererer til kildefiler som `sti/til/fil.cpp:linje`

**Kodeintegration**: Alle ændringer er feature-flagget med `#ifdef ENABLE_POCX`

**Krydsreferencer**: Kapitler linker til relaterede sektioner ved hjælp af relative markdown-links

**Teknisk niveau**: Dokumentationen forudsætter kendskab til Bitcoin Core og C++-udvikling

---

## Bygning

### Udviklingsbygning

```bash
# Klon med submoduler
git clone --recursive https://github.com/PoC-Consortium/bitcoin-pocx.git
cd bitcoin-pocx/bitcoin

# Konfigurer
cmake -B build

# Byg
cmake --build build -j$(nproc)
```

**Byggevarianter**:
```bash
# Med Qt GUI
cmake -B build -DBUILD_GUI=ON

# Debug-bygning
cmake -B build -DCMAKE_BUILD_TYPE=Debug
```

**Afhængigheder**: Standard Bitcoin Core-byggeafhængigheder. Se [Bitcoin Core-byggedokumentation](https://github.com/bitcoin/bitcoin/tree/master/doc#building) for platformsspecifikke krav.

### Release-bygninger

For reproducerbare release-binærfiler, brug GUIX-byggesystemet: Se [bitcoin/contrib/guix/README.md](../../../bitcoin/contrib/guix/README.md)

---

## Yderligere ressourcer

**Repository**: [https://github.com/PoC-Consortium/bitcoin-pocx](https://github.com/PoC-Consortium/bitcoin-pocx)

**PoCX Core Framework**: [https://github.com/PoC-Consortium/pocx](https://github.com/PoC-Consortium/pocx)

**Relaterede projekter**:
- Plotter: Baseret på [engraver](https://github.com/PoC-Consortium/engraver)
- Miner: Baseret på [scavenger](https://github.com/PoC-Consortium/scavenger)

---

## Sådan læser du denne dokumentation

**Sekventiel læsning**: Kapitlerne er designet til at blive læst i rækkefølge, hvor hvert kapitel bygger på tidligere begreber.

**Referencelæsning**: Brug indholdsfortegnelsen til at springe direkte til specifikke emner. Hvert kapitel er selvstændigt med krydsreferencer til relateret materiale.

**Browsernavigation**: Åbn `index.md` i en markdown-fremviser eller browser. Alle interne links er relative og fungerer offline.

**PDF-eksport**: Denne dokumentation kan sammenkædes til en enkelt PDF til offline-læsning.

---

## Projektstatus

**✅ Fuldt implementeret**: Alle konsensusregler, mining, assignments og wallet-funktioner implementeret.

**✅ Dokumentation færdig**: Alle 8 kapitler færdige og verificeret mod kodebasen.

**🚀 Mainnet aktivt**: Mainnet har været aktivt siden 3. maj 2026.

---

## Bidrag

Bidrag til dokumentationen modtages gerne. Overhold venligst følgende:
- Teknisk nøjagtighed frem for ordrigdom
- Korte, præcise forklaringer
- Ingen kode eller pseudokode i dokumentationen (referer til kildefiler i stedet)
- Kun som-implementeret (ingen spekulative funktioner)

---

## Licens

Bitcoin-PoCX arver Bitcoin Cores MIT-licens. Se `bitcoin/COPYING` i repository-roden.

PoCX core framework-tilskrivning dokumenteret i [Kapitel 2: Plotformat](2-plot-format.md).

---

**Begynd at læse**: [Kapitel 1: Introduktion og overblik →](1-introduction.md)
