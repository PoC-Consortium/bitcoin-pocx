[← Zurück: Einführung](1-introduction.md) | [Inhaltsverzeichnis](index.md) | [Weiter: Konsens und Mining →](3-consensus-and-mining.md)

---

# Kapitel 2: PoCX Plot-Format-Spezifikation

Dieses Dokument beschreibt das PoCX-Plot-Format, eine erweiterte Version des POC2-Formats mit verbesserter Sicherheit, SIMD-Optimierungen und skalierbarem Proof-of-Work.

## Formatübersicht

PoCX-Plot-Dateien enthalten vorberechnete Shabal256-Hashwerte, die für effiziente Mining-Operationen organisiert sind. Gemäß der PoC-Tradition seit POC1 sind **alle Metadaten im Dateinamen eingebettet** – es gibt keinen Dateiheader.

### Dateierweiterung
- **Standard**: `.pocx` (abgeschlossene Plots)
- **In Bearbeitung**: `.tmp` (während des Plottens, wird nach Abschluss in `.pocx` umbenannt)

## Historischer Kontext und Entwicklung der Schwachstellen

### POC1-Format (Veraltet)
**Zwei große Schwachstellen (Zeit-Speicher-Kompromisse):**

1. **PoW-Verteilungsfehler**
   - Ungleichmäßige Verteilung des Proof-of-Work über Scoops
   - Niedrige Scoop-Nummern konnten spontan berechnet werden
   - **Auswirkung**: Reduzierte Speicheranforderungen für Angreifer

2. **XOR-Kompressionsangriff** (50% Zeit-Speicher-Kompromiss)
   - Nutzte mathematische Eigenschaften aus, um 50% Speicherreduktion zu erreichen
   - **Auswirkung**: Angreifer konnten mit der Hälfte des erforderlichen Speichers minen

**Layout-Optimierung**: Einfaches sequenzielles Scoop-Layout für HDD-Effizienz

### POC2-Format (Burstcoin)
- ✅ **PoW-Verteilungsfehler behoben**
- ❌ **XOR-Kompressionsangriff weiterhin möglich**
- **Layout**: Behielt sequenzielle Scoop-Optimierung bei

### PoCX-Format (Aktuell)
- ✅ **PoW-Verteilung behoben** (von POC2 geerbt)
- ✅ **XOR-Kompressionsangriff unterbunden** (einzigartig bei PoCX)
- ✅ **Erweitertes SIMD/GPU-Layout** optimiert für parallele Verarbeitung und Speicherkoaleszenz
- ✅ **Skalierbares Proof-of-Work** verhindert Zeit-Speicher-Kompromisse bei wachsender Rechenleistung (PoW wird nur beim Erstellen oder Upgraden von Plot-Dateien ausgeführt)

## XOR-Transpose-Kodierung

### Das Problem: 50% Zeit-Speicher-Kompromiss

Bei POC1/POC2-Formaten konnten Angreifer die mathematische Beziehung zwischen Scoops ausnutzen, um nur die Hälfte der Daten zu speichern und den Rest während des Minings spontan zu berechnen. Dieser "XOR-Kompressionsangriff" untergrub die Speichergarantie.

### Die Lösung: XOR-Transpose-Härtung

PoCX leitet sein Mining-Format (X1) ab, indem es XOR-Transpose-Kodierung auf Paare von Basis-Warps (X0) anwendet. Ein Warp ist eine Gruppe von 4096 Nonces (1 GiB):

**Um Scoop S von Nonce N in einem X1-Warp zu konstruieren:**
1. Nimm Scoop S von Nonce N vom ersten X0-Warp (direkte Position)
2. Nimm Scoop N von Nonce S vom zweiten X0-Warp (transponierte Position)
3. Verknüpfe die beiden 64-Byte-Werte mit XOR, um den X1-Scoop zu erhalten

Der Transpose-Schritt tauscht Scoop- und Nonce-Indizes. In Matrixbegriffen – wobei Zeilen Scoops und Spalten Nonces darstellen – kombiniert er das Element an Position (S, N) im ersten Warp mit dem Element an (N, S) im zweiten.

### Warum dies den Angriff eliminiert

Die XOR-Transpose-Kodierung verknüpft jeden Scoop mit einer gesamten Zeile und einer gesamten Spalte der zugrundeliegenden X0-Daten. Die Wiederherstellung eines einzelnen X1-Scoops erfordert Zugriff auf Daten, die alle 4096 Scoop-Indizes umfassen. Jeder Versuch, fehlende Daten zu berechnen, würde die Neugenerierung von 4096 vollständigen Nonces erfordern statt eines einzelnen – was die asymmetrische Kostenstruktur beseitigt, die vom XOR-Angriff ausgenutzt wurde.

Folglich wird das Speichern des vollständigen X1-Warps zur einzigen rechnerisch tragfähigen Strategie für Miner.

## Dateinamen-Metadatenstruktur

Alle Plot-Metadaten sind im Dateinamen in diesem exakten Format kodiert:

```
{ACCOUNT_PAYLOAD}_{SEED}_{WARPS}_{SCALING}.pocx
```

### Dateinamenkomponenten

1. **ACCOUNT_PAYLOAD** (40 Hex-Zeichen)
   - Rohe 20-Byte-Konto-Nutzlast als Großbuchstaben-Hex
   - Netzwerkunabhängig (keine Netzwerk-ID oder Prüfsumme)
   - Beispiel: `DEADBEEFCAFEBABE1337C0DEBADC0FFEE15DEAD0`

2. **SEED** (64 Hex-Zeichen)
   - 32-Byte-Seed-Wert als Großbuchstaben-Hex
   - Zufälliger 32-Byte-Seed im Dateinamen ersetzt aufeinanderfolgende Nonce-Nummerierung – verhindert Plot-Überlappungen
   - Beispiel: `C0FFEEBEEFCAFEBABEDEADBEEF1337C0DE42424242FEEDFACECAFED00DABAD1D`

3. **WARPS** (Dezimalzahl)
   - Plot-Größe in Warps; ersetzt die von POC1/POC2 verwendete Nonce-Anzahl
   - 1 Warp = 4096 Nonces, der Block, auf dem die XOR-Transpose-Kodierung arbeitet
   - **Größe**: 1 Warp = 1073741824 Bytes = 1 GiB (praktische Einheit)
   - Beispiel: `1024` (1 TiB Plot = 1024 Warps)

4. **SCALING** (X-präfixierte Dezimalzahl)
   - Skalierungsstufe als `X{stufe}`
   - Höhere Werte = mehr Proof-of-Work erforderlich
   - Beispiel: `X4` (2^4 = 16× POC2-Schwierigkeit)

### Beispiel-Dateinamen
```
DEADBEEFCAFEBABE1337C0DEBADC0FFEE15DEAD0_C0FFEEBEEFCAFEBABEDEADBEEF1337C0DE42424242FEEDFACECAFED00DABAD1D_1024_X4.pocx
FEEDFACEDEADC0DE123456789ABCDEF012345678_B00B1E5FEEDC0DEBABEFACE5DEA1DEADC0DE1337C0FFEEBABEFACE5BAD1DEA50_2048_X1.pocx
```


## Dateilayout und Datenstruktur

### Hierarchische Organisation
```
Plot-Datei (KEIN HEADER)
├── Scoop 0
│   ├── Warp 0 (Alle Nonces für diesen Scoop/Warp)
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

### Konstanten und Größen

| Konstante        | Größe                    | Beschreibung                                     |
| --------------- | ----------------------- | ----------------------------------------------- |
| **HASH\_SIZE**  | 32 B                   | Einzelne Shabal256-Hash-Ausgabe                    |
| **SCOOP\_SIZE** | 64 B (2 × HASH\_SIZE)  | Hash-Paar, das in einer Mining-Runde gelesen wird                |
| **NUM\_SCOOPS** | 4096 (2¹²)             | Scoops pro Nonce; einer wird pro Runde ausgewählt        |
| **NONCE\_SIZE** | 262144 B (256 KiB)     | Alle Scoops einer Nonce (POC1/POC2 kleinste Einheit) |
| **WARP\_SIZE**  | 1073741824 B (1 GiB)   | Kleinste Einheit bei PoCX                           |

### SIMD-optimiertes Plot-Datei-Layout

PoCX implementiert ein SIMD-bewusstes Nonce-Zugriffsmuster, das vektorisierte Verarbeitung
mehrerer Nonces gleichzeitig ermöglicht. Es baut auf Konzepten aus der [POC2×16-Optimierungsforschung](https://www.reddit.com/r/burstcoin/comments/a1qyoq/cip_announcement_poc2x16_a_new_optimized_plot/) auf, um Speicherdurchsatz und SIMD-Effizienz zu maximieren.

---

#### Traditionelles sequenzielles Layout

Sequenzielle Speicherung von Nonces:

```
[Nonce 0: Scoop-Daten] [Nonce 1: Scoop-Daten] [Nonce 2: Scoop-Daten] ...
```

SIMD-Ineffizienz: Jede SIMD-Lane benötigt dasselbe Wort über Nonces hinweg:

```
Wort 0 von Nonce 0 -> Offset 0
Wort 0 von Nonce 1 -> Offset 512
Wort 0 von Nonce 2 -> Offset 1024
...
```

Scatter-Gather-Zugriff reduziert den Durchsatz.

---

#### PoCX SIMD-optimiertes Layout

PoCX speichert dasselbe 4-Byte-Wort von 16 aufeinanderfolgenden Nonces zusammenhängend:

```
Cache-Line (64 Bytes):

Wort0_N0 Wort0_N1 Wort0_N2 ... Wort0_N15
Wort1_N0 Wort1_N1 Wort1_N2 ... Wort1_N15
...
```

**ASCII-Diagramm**

```
Traditionelles Layout:

Nonce0: [W0][W1][W2][W3]...
Nonce1: [W0][W1][W2][W3]...
Nonce2: [W0][W1][W2][W3]...

PoCX-Layout:

Wort0: [N0][N1][N2][N3]...[N15]
Wort1: [N0][N1][N2][N3]...[N15]
Wort2: [N0][N1][N2][N3]...[N15]
```

---

#### Vorteile beim Speicherzugriff

- Eine Cache-Line versorgt alle SIMD-Lanes.
- Eliminiert Scatter-Gather-Operationen.
- Reduziert Cache-Misses.
- Vollständig sequenzieller Speicherzugriff für vektorisierte Berechnung.
- GPUs profitieren ebenfalls von der 16-Nonce-Ausrichtung, maximiert Cache-Effizienz.

---

#### SIMD-Skalierung

| SIMD       | Vektorbreite* | Nonces | Verarbeitungszyklen pro Cache-Line |
|------------|---------------|--------|---------------------------------|
| SSE2/AVX   | 128-bit       | 4      | 4 Zyklen                        |
| AVX2       | 256-bit       | 8      | 2 Zyklen                        |
| AVX512     | 512-bit       | 16     | 1 Zyklus                         |

\* Für Integer-Operationen

---



## Proof-of-Work-Skalierung

### Skalierungsstufen
- **X0**: Basis-Nonces ohne XOR-Transpose-Kodierung (theoretisch, nicht für Mining verwendet)
- **X1**: XOR-Transpose-Baseline, das erste gehärtete Format (1× Arbeit; 2× die Arbeit eines POC2-Plots, da jeder X1-Warp aus zwei X0-Warps gebildet wird)
- **X2**: 2× X1-Arbeit (XOR von 2 X1-Warps = 4 X0-Warps)
- **X3**: 4× X1-Arbeit (XOR von 4 X1-Warps = 8 X0-Warps)
- **…**
- **Xn**: 2^(n-1) × X1-Arbeit eingebettet

### Vorteile
- **Anpassbare PoW-Schwierigkeit**: Erhöht Rechenanforderungen, um mit schnellerer Hardware Schritt zu halten
- **Formatlanglebigkeit**: Ermöglicht flexible Skalierung der Mining-Schwierigkeit im Laufe der Zeit

### Plot-Upgrade / Rückwärtskompatibilität

Wenn das Netzwerk die minimale Skalierungsstufe um eins anhebt, benötigt ein Plot doppelt so viel Proof-of-Work, um für dieselbe Kapazität zu zählen. Die bereits im Plot enthaltene Arbeit bleibt erhalten: Ein Upgrade fügt der bestehenden Datei die fehlende Arbeit hinzu, sodass kein Neu-Plotten nötig ist.

Ein Plot ohne Upgrade kann weiterhin für das Mining verwendet werden, weil die Mining-Software ihn spontan (on the fly) skalieren kann; er zählt dann aber nur noch mit 50% seiner vorherigen effektiven Größe.

## Vergleich mit älteren Formaten

| Funktion | POC1 | POC2 | PoCX |
|---------|------|------|------|
| PoW-Verteilung | ❌ Fehlerhaft | ✅ Behoben | ✅ Behoben |
| XOR-Kompressionsangriff | ❌ Anfällig | ❌ Anfällig | ✅ Behoben |
| SIMD-Optimierung | ❌ Keine | ❌ Keine | ✅ Fortgeschritten |
| GPU-Optimierung | ❌ Keine | ❌ Keine | ✅ Optimiert |
| Skalierbares Proof-of-Work | ❌ Keine | ❌ Keine | ✅ Ja |
| Seed-Unterstützung | ❌ Keine | ❌ Keine | ✅ Ja |

## Referenzen und weiterführende Literatur

- **POC1/POC2-Hintergrund**: [Burstcoin Mining-Übersicht](https://www.burstcoin.community/burstcoin-mining/) - Umfassende Anleitung zu traditionellen Proof of Capacity Mining-Formaten
- **POC2×16-Forschung**: [CIP-Ankündigung: POC2×16 - Ein neues optimiertes Plot-Format](https://www.reddit.com/r/burstcoin/comments/a1qyoq/cip_announcement_poc2x16_a_new_optimized_plot/) - Originale SIMD-Optimierungsforschung, die PoCX inspiriert hat
- **Shabal-Hash-Algorithmus**: [Das Saphir-Projekt: Shabal, ein Beitrag zum NIST Kryptografischen Hash-Algorithmus-Wettbewerb](https://www.cs.rit.edu/~ark/20090927/Round2Candidates/Shabal.pdf) - Technische Spezifikation des im PoC-Mining verwendeten Shabal256-Algorithmus

---

[← Zurück: Einführung](1-introduction.md) | [Inhaltsverzeichnis](index.md) | [Weiter: Konsens und Mining →](3-consensus-and-mining.md)
