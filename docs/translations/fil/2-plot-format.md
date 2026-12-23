[← Nakaraan: Panimula](1-introduction.md) | [📘 Talaan ng mga Nilalaman](index.md) | [Susunod: Consensus at Mining →](3-consensus-and-mining.md)

---

# Kabanata 2: Ispesipikasyon ng PoCX Plot Format

Inilalarawan ng dokumentong ito ang format ng PoCX plot, isang pinahusay na bersyon ng POC2 format na may pinahusay na seguridad, mga SIMD optimization, at scalable proof-of-work.

## Pangkalahatang-tanaw ng Format

Ang mga PoCX plot file ay naglalaman ng mga pre-computed Shabal256 hash value na nakaayos para sa mahusay na mga operasyon ng mining. Kasunod ng tradisyon ng PoC mula pa noong POC1, **lahat ng metadata ay naka-embed sa filename** - walang file header.

### Extension ng File
- **Standard**: `.pocx` (mga natapos na plot)
- **Kasalukuyang Ginagawa**: `.tmp` (habang nagplo-plot, pinalitan ng pangalan sa `.pocx` kapag kumpleto)

## Makasaysayang Konteksto at Ebolusyon ng Vulnerability

### Format na POC1 (Legacy)
**Dalawang Pangunahing Vulnerability (Mga Time-Memory Tradeoff):**

1. **PoW Distribution Flaw**
   - Hindi pantay na distribusyon ng proof-of-work sa mga scoop
   - Ang mga mababang scoop number ay maaaring kalkulahin nang on-the-fly
   - **Epekto**: Nabawasang mga kinakailangan sa storage para sa mga attacker

2. **XOR Compression Attack** (50% na Time-Memory Tradeoff)
   - Sinamantala ang mga mathematical property upang makamit ang 50% na pagbawas sa storage
   - **Epekto**: Ang mga attacker ay maaaring mag-mine gamit ang kalahati ng kinakailangang storage

**Layout Optimization**: Pangunahing sequential scoop layout para sa kahusayan ng HDD

### Format na POC2 (Burstcoin)
- ✅ **Naayos ang PoW distribution flaw**
- ❌ **Posible pa rin ang XOR compression attack**
- **Layout**: Pinanatili ang sequential scoop optimization

### Format na PoCX (Kasalukuyan)
- ✅ **Naayos na PoW distribution** (minana mula sa POC2)
- ✅ **Naisara ang XOR compression attack** (natatangi sa PoCX)
- ✅ **Pinahusay na SIMD/GPU layout** na na-optimize para sa parallel processing at memory coalescing
- ✅ **Scalable proof-of-work** na pumipigil sa mga time-memory tradeoff habang lumalaki ang computational power (ginagawa lamang ang PoW kapag gumagawa o nag-a-upgrade ng mga plot file)

## Encoding na XOR-Transpose

### Ang Problema: 50% Time-Memory Tradeoff

Sa mga format ng POC1/POC2, ang mga attacker ay maaaring samantalahin ang mathematical na relasyon sa pagitan ng mga scoop upang mag-imbak ng kalahati lamang ng data at kalkulahin ang natitira nang on-the-fly sa panahon ng mining. Ang "XOR compression attack" na ito ay sumira sa garantiya ng storage.

### Ang Solusyon: XOR-Transpose Hardening

Kinukuha ng PoCX ang mining format nito (X1) sa pamamagitan ng pag-apply ng XOR-transpose encoding sa mga pares ng base warp (X0). Ang warp ay isang grupo ng 4096 nonce (1 GiB):

**Upang buuin ang scoop S ng nonce N sa isang X1 warp:**
1. Kunin ang scoop S ng nonce N mula sa unang X0 warp (direktang posisyon)
2. Kunin ang scoop N ng nonce S mula sa pangalawang X0 warp (transposed na posisyon)
3. I-XOR ang dalawang 64-byte na halaga upang makuha ang X1 scoop

Ang transpose step ay nagpapalit ng mga scoop at nonce index. Sa mga termino ng matrix—kung saan ang mga row ay kumakatawan sa mga scoop at ang mga column ay kumakatawan sa mga nonce—pinagsasama nito ang elemento sa posisyon (S, N) sa unang warp kasama ang elemento sa (N, S) sa pangalawa.

### Bakit Ito Nag-aalis ng Attack

Ang XOR-transpose ay nag-i-interlock ng bawat scoop sa isang buong row at isang buong column ng underlying X0 data. Ang pag-recover ng isang solong X1 scoop ay nangangailangan ng access sa data na sumasaklaw sa lahat ng 4096 scoop index. Anumang pagtatangkang kalkulahin ang nawawalang data ay mangangailangan ng pag-regenerate ng 4096 buong nonce sa halip na isang solong nonce—inaalis ang asymmetric cost structure na sinamantala ng XOR attack.

Bilang resulta, ang pag-iimbak ng buong X1 warp ang nagiging tanging computationally viable na estratehiya para sa mga miner.

## Istruktura ng Filename Metadata

Lahat ng plot metadata ay naka-encode sa filename gamit ang eksaktong format na ito:

```
{ACCOUNT_PAYLOAD}_{SEED}_{WARPS}_{SCALING}.pocx
```

### Mga Komponent ng Filename

1. **ACCOUNT_PAYLOAD** (40 hex character)
   - Raw 20-byte account payload bilang uppercase hex
   - Hindi nakadepende sa network (walang network ID o checksum)
   - Halimbawa: `DEADBEEFCAFEBABE1337C0DEBADC0FFEE15DEAD0`

2. **SEED** (64 hex character)
   - 32-byte seed value bilang uppercase hex
   - Random 32-byte seed sa filename na pumapalit sa consecutive nonce numbering — pumipigil sa mga overlap ng plot
   - Halimbawa: `C0FFEEBEEFCAFEBABEDEADBEEF1337C0DE42424242FEEDFACECAFED00DABAD1D`

3. **WARPS** (decimal na numero)
   - Laki ng plot sa warp; pumapalit sa bilang ng nonce na ginagamit ng POC1/POC2
   - 1 warp = 4096 nonce, ang grupo kung saan gumagana ang XOR-transpose encoding
   - **Laki**: 1 warp = 1073741824 byte = 1 GiB (maginhawang unit)
   - Halimbawa: `1024` (1 TiB plot = 1024 warp)

4. **SCALING** (decimal na may prefix na X)
   - Scaling level bilang `X{level}`
   - Mas mataas na halaga = mas maraming proof-of-work na kinakailangan
   - Halimbawa: `X4` (2^4 = 16× POC2 difficulty)

### Mga Halimbawa ng Filename
```
DEADBEEFCAFEBABE1337C0DEBADC0FFEE15DEAD0_C0FFEEBEEFCAFEBABEDEADBEEF1337C0DE42424242FEEDFACECAFED00DABAD1D_1024_X4.pocx
FEEDFACEDEADC0DE123456789ABCDEF012345678_B00B1E5FEEDC0DEBABEFACE5DEA1DEADC0DE1337C0FFEEBABEFACE5BAD1DEA50_2048_X1.pocx
```


## File Layout at Istruktura ng Data

### Hierarchical na Organisasyon
```
Plot File (WALANG HEADER)
├── Scoop 0
│   ├── Warp 0 (Lahat ng nonce para sa scoop/warp na ito)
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

### Mga Constant at Laki

| Constant        | Laki                    | Paglalarawan                                     |
| --------------- | ----------------------- | ----------------------------------------------- |
| **HASH\_SIZE**  | 32 B                   | Isang Shabal256 hash output                    |
| **SCOOP\_SIZE** | 64 B (2 × HASH\_SIZE)  | Hash pair na binabasa sa isang mining round                |
| **NUM\_SCOOPS** | 4096 (2¹²)             | Mga scoop bawat nonce; isa ang pinipili bawat round        |
| **NONCE\_SIZE** | 262144 B (256 KiB)     | Lahat ng scoop ng isang nonce (pinakamaliit na unit ng POC1/POC2) |
| **WARP\_SIZE**  | 1073741824 B (1 GiB)   | Pinakamaliit na unit sa PoCX                           |

### SIMD-Optimized na Layout ng Plot File

Nagpapatupad ang PoCX ng SIMD-aware na nonce access pattern na nagpapagana ng vectorized processing
ng maraming nonce nang sabay-sabay. Ito ay bumubuo sa mga konsepto mula sa [POC2×16 optimization
research](https://www.reddit.com/r/burstcoin/comments/a1qyoq/cip_announcement_poc2x16_a_new_optimized_plot/) upang i-maximize ang memory throughput at SIMD efficiency.

---

#### Tradisyunal na Sequential Layout

Sequential storage ng mga nonce:

```
[Nonce 0: Scoop Data] [Nonce 1: Scoop Data] [Nonce 2: Scoop Data] ...
```

SIMD inefficiency: Ang bawat SIMD lane ay nangangailangan ng parehong word sa mga nonce:

```
Word 0 mula Nonce 0 -> offset 0
Word 0 mula Nonce 1 -> offset 512
Word 0 mula Nonce 2 -> offset 1024
...
```

Ang scatter-gather access ay nagpapababa ng throughput.

---

#### SIMD-Optimized na Layout ng PoCX

Iniimbak ng PoCX nang magkakadikit ang parehong 4-byte na word ng 16 na magkakasunod na nonce:

```
Cache Line (64 bytes):

Word0_N0 Word0_N1 Word0_N2 ... Word0_N15
Word1_N0 Word1_N1 Word1_N2 ... Word1_N15
...
```

**ASCII na Diagram**

```
Tradisyunal na layout:

Nonce0: [W0][W1][W2][W3]...
Nonce1: [W0][W1][W2][W3]...
Nonce2: [W0][W1][W2][W3]...

PoCX layout:

Word0: [N0][N1][N2][N3]...[N15]
Word1: [N0][N1][N2][N3]...[N15]
Word2: [N0][N1][N2][N3]...[N15]
```

---

#### Mga Benepisyo ng Memory Access

- Isang cache line ang nagsu-supply sa lahat ng SIMD lane.
- Inaalis ang mga scatter-gather operation.
- Binabawasan ang mga cache miss.
- Ganap na sequential memory access para sa vectorized computation.
- Ang mga GPU ay nakikinabang din sa 16-nonce alignment, na nag-maximize ng cache efficiency.

---

#### Pag-scale ng SIMD

| SIMD       | Vector Width* | Mga Nonce | Processing Cycle bawat Cache Line |
|------------|---------------|--------|---------------------------------|
| SSE2/AVX   | 128-bit       | 4      | 4 na cycle                        |
| AVX2       | 256-bit       | 8      | 2 cycle                        |
| AVX512     | 512-bit       | 16     | 1 cycle                         |

\* Para sa mga integer operation

---



## Pag-scale ng Proof-of-Work

### Mga Scaling Level
- **X0**: Base nonce na walang XOR-transpose encoding (teoretikal, hindi ginagamit para sa mining)
- **X1**: XOR-transpose baseline, ang unang hardened format (1× work; 2× ng work ng isang POC2 plot, dahil ang bawat X1 warp ay binubuo mula sa dalawang X0 warp)
- **X2**: 2× X1 work (XOR ng 2 X1 warp = 4 X0 warp)
- **X3**: 4× X1 work (XOR ng 4 X1 warp = 8 X0 warp)
- **…**
- **Xn**: 2^(n-1) × X1 work na naka-embed

### Mga Benepisyo
- **Adjustable PoW difficulty**: Pinapataas ang mga computational requirement upang makasabay sa mas mabilis na hardware
- **Matagal na format**: Nagpapagana ng flexible na pag-scale ng mining difficulty sa paglipas ng panahon

### Pag-upgrade ng Plot / Backward Compatibility

Kapag itinaas ng network nang isa ang minimum na scaling level, kailangan ng isang plot ang dobleng proof-of-work upang mabilang para sa parehong kapasidad. Nananatili ang work na nasa plot na: idinadagdag ng upgrade ang kulang na work sa kasalukuyang file, kaya hindi kailangang mag-replot.

Ang plot na hindi na-upgrade ay maaari pa ring gamitin sa mining, dahil kaya itong i-scale ng mining software nang on-the-fly, ngunit 50% na lamang ng dati nitong epektibong laki ang bibilangin.

## Paghahambing sa mga Legacy Format

| Tampok | POC1 | POC2 | PoCX |
|---------|------|------|------|
| PoW Distribution | ❌ May Depekto | ✅ Naayos | ✅ Naayos |
| XOR Compression Attack | ❌ Vulnerable | ❌ Vulnerable | ✅ Naayos |
| SIMD Optimization | ❌ Wala | ❌ Wala | ✅ Advanced |
| GPU Optimization | ❌ Wala | ❌ Wala | ✅ Na-optimize |
| Scalable Proof-of-Work | ❌ Wala | ❌ Wala | ✅ Oo |
| Seed Support | ❌ Wala | ❌ Wala | ✅ Oo |

## Mga Sanggunian at Karagdagang Pagbabasa

- **POC1/POC2 Background**: [Burstcoin Mining Overview](https://www.burstcoin.community/burstcoin-mining/) - Komprehensibong gabay sa mga tradisyunal na format ng Proof of Capacity mining
- **POC2×16 Research**: [CIP Announcement: POC2×16 - A new optimized plot format](https://www.reddit.com/r/burstcoin/comments/a1qyoq/cip_announcement_poc2x16_a_new_optimized_plot/) - Orihinal na SIMD optimization research na naging inspirasyon ng PoCX
- **Shabal Hash Algorithm**: [The Saphir Project: Shabal, a Submission to NIST's Cryptographic Hash Algorithm Competition](https://www.cs.rit.edu/~ark/20090927/Round2Candidates/Shabal.pdf) - Teknikal na ispesipikasyon ng Shabal256 algorithm na ginagamit sa PoC mining

---

[← Nakaraan: Panimula](1-introduction.md) | [📘 Talaan ng mga Nilalaman](index.md) | [Susunod: Consensus at Mining →](3-consensus-and-mining.md)
