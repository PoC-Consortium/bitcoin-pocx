[📘 Sisukord](index.md) | [Järgmine: Plotivorming →](2-plot-format.md)

---

# Peatükk 1: Sissejuhatus ja ülevaade

## Mis on Bitcoin-PoCX?

Bitcoin-PoCX on Bitcoin Core'i integratsioon, mis lisab **uue põlvkonna mahtutõestuse (Proof of Capacity neXt generation, PoCX)** konsensuse toe. See säilitab Bitcoin Core'i arhitektuuri ja asendab tööst tuletatud tõestuse (Proof of Work) täielikult energiasäästliku mahtutõestuse kaevandamisega.

**Põhiline erinevus**: See on **uus ahel** ilma tagasiühilduvuseta Bitcoin PoW-ga. PoCX plokid on disaini järgi ühildumatud PoW sõlmedega.

---

## Projekti identiteet

- **Organisatsioon**: Proof of Capacity Consortium
- **Projekti nimi**: Bitcoin-PoCX
- **Täisnimi**: Bitcoin Core PoCX integratsiooniga
- **Staatus**: Põhivõrk töötab (alates 3. maist 2026)

---

## Mis on mahtutõestus?

Mahtutõestus (Proof of Capacity, PoC) on konsensusmehhanism, kus kaevandamisvõimsus on proportsionaalne **kettaruumiga**, mitte arvutusvõimsusega. Kaevandajad genereerivad eelnevalt suuri plotifaile, mis sisaldavad krüptograafilisi räsisid, seejärel kasutavad neid plotte kehtivate plokilahenduste leidmiseks.

**Energiatõhusus**: Plotifailid genereeritakse üks kord ja neid kasutatakse määramata ajani. Kaevandamine tarbib minimaalset protsessorivõimsust - peamiselt ketta sisend/väljund operatsioone.

**PoCX täiustused**:
- Parandatud XOR kompressiooni rünnak (50% aja-mälu kompromiss POC2-s)
- 16-nonce-joondatud paigutus kaasaegsele riistvarale
- Skaleeritav tööst tuletatud tõestus ploti genereerimisel (Xn skaleerimistasemed)
- Natiivne C++ integratsioon otse Bitcoin Core'i
- Ajapainde (Time Bending) algoritm paremaks plokkide aja jaotuseks

### Selles dokumentatsioonis kasutatavad terminid

- **Plott** (plot): eelarvutatud räside fail, mis on seotud ühe aadressiga. **Nonce**: ploti üks 256 KiB suurune ühik, mis koosneb 4096 **scoop'ist**, igaüks 64 baiti. **Warp**: 4096 nonce'i (1 GiB).
- **Plotiaadress**: P2WPKH aadress, millega plott on seotud. **Konto ID** (ka *konto koorem*, account payload): selles aadressis sisalduv 20-baidine võtmeräsi, kirjutatuna 40 hex tähemärgina.
- **Skaleerimistase** (Xn): plotti manustatud tööst tuletatud tõestuse hulk. Koodis, RPC väljades ja veanimedes nimetatakse seda *compression* (kompressioon).
- **Kvaliteet**: 64-bitine arv, mille nonce annab praeguse ploki jaoks; madalam on parem. **Baassihtmärk**: raskuse pöördväärtus. **Tähtaeg**: kvaliteedist ja baassihtmärgist tuletatud ooteaeg.
- **Sepistamine**: ploki tootmine ja allkirjastamine pärast tähtaja möödumist. **Efektiivne allkirjastaja**: aadress, mis peab ploki allkirjastama: plotiaadress või, kuni määrang on aktiivne, sepistamisaadress.

---

## Arhitektuuri ülevaade

### Hoidla struktuur

```
bitcoin-pocx/
├── bitcoin/             # Bitcoin Core v31.3 + PoCX integratsioon
│   └── src/pocx/        # PoCX implementatsioon
└── docs/                # See dokumentatsioon
```

### Integratsiooni filosoofia

**Minimaalne integratsioonipind**: Muudatused on isoleeritud `/src/pocx/` kataloogis puhaste haakidega Bitcoin Core'i valideerimis-, kaevandamis- ja RPC kihtidesse.

**Funktsiooni lipud**: Kõik modifikatsioonid on `#ifdef ENABLE_POCX` eelprotsessori kaitsete all. Bitcoin Core kompileerub normaalselt, kui see on keelatud.

**Ülesvoolu ühilduvus**: Regulaarne sünkroniseerimine Bitcoin Core'i uuendustega säilitatakse läbi isoleeritud integratsioonipunktide.

**Natiivne C++ implementatsioon**: SIMD-optimeeritud krüptograafilised algoritmid (Shabal256 AVX2/SSE2-ga, scoop arvutamine, kompressioon) on integreeritud otse Bitcoin Core'i konsensuse valideerimiseks.

---

## Põhifunktsioonid

### 1. Täielik konsensuse asendamine

- **Ploki struktuur**: PoCX-spetsiifilised väljad asendavad PoW nonce'i ja raskusbitte
  - Genereerimisallkiri (deterministiline kaevandamise entroopia)
  - Baassihtmärk (raskuse pöördväärtus)
  - PoCX tõestus (konto ID, seeme, nonce, kompressioon, kvaliteet)
  - Ploki allkiri (tõestab plotiomanikku)

- **Valideerimine**: 5-astmeline valideerimise töövoog päise kontrollist ploki ühendamiseni

- **Raskuse kohandamine**: Kohandamine igal plokil, kasutades hiljutiste baassihtmärkide libisevat keskmist

### 2. Ajapainde algoritm

**Probleem**: Traditsioonilised PoC plokkide ajad järgivad eksponentsiaalset jaotust, mis viib pikkade plokkideni, kui ükski kaevandaja ei leia head lahendust.

**Lahendus**: Jaotuse teisendamine eksponentsiaalsest Weibull (kuju k=3) jaotuseks kuupjuurega: `Y = scale × (X^(1/3))`, kus `X = raw_quality / base_target`.

**Tulemus**: Äärmiselt kiired plokid lükkuvad edasi ja äärmiselt aeglased plokid lühenevad, mis vähendab varieeruvust, säilitades samal ajal keskmise plokiaja 120 sekundit.

**Detailid**: [Peatükk 3: Konsensus ja kaevandamine](3-consensus-and-mining.md)

### 3. Sepistamismäärangute süsteem

**Võimekus**: Plotiomanikud saavad delegeerida sepistamisõigused teistele aadressidele, säilitades samal ajal plotiomandi.

**Kasutusjuhud**:
- Basseinikaevandamine (plotid määratakse basseini aadressile)
- Külm hoiustamine (kaevandamisvõti eraldi plotiomandist)
- Mitme osapoolega kaevandamine (jagatud infrastruktuur)

**Arhitektuur**: OP_RETURN-ainult disain - pole erilisi UTXO-sid, määranguid jälgitakse eraldi chainstate andmebaasis.

**Detailid**: [Peatükk 4: Sepistamismäärangud](4-forging-assignments.md)

### 4. Kaitsev sepistamine

**Probleem**: Kiired kellad võivad anda ajastuse eelise 15-sekundilise tuleviku tolerantsi piires.

**Lahendus**: Sama kõrguse jaoks (samale emaplokile ehitatud) konkureeriva ploki saamisel kontrolli automaatselt kohalikku kvaliteeti. Kui parem, sepista kohe.

**Tulemus**: Elimineerib kellamanipuleerimise stiimuli - kiired kellad aitavad ainult siis, kui sul juba on parim lahendus.

**Detailid**: [Peatükk 5: Ajastuse turvalisus](5-timing-security.md)

### 5. Dünaamiline kompressiooni skaleerimine

**Majanduslik joondamine**: Skaleerimistaseme nõuded suurenevad eksponentsiaalsete vahedega ajakava järgi (aastad 4, 12, 28, 60, 124 = poolnemised 1, 3, 7, 15, 31).

**Tulemus**: Kui plokkide tasud vähenevad, ploti genereerimise raskus suureneb. Säilitab ohutuspiiri plottimise ja otsimise kulude vahel.

**Takistab**: Mahtude inflatsiooni kiirema riistvara tõttu aja jooksul.

**Detailid**: [Peatükk 6: Võrguparameetrid](6-network-parameters.md)

---

## Disainifilosoofia

### Koodi turvalisus

- Kaitsvad programmeerimispraktikad läbivalt
- Põhjalik vigade käsitlemine valideerimisteedel
- Pole pesastatud lukke (deadlock'i ennetamine)
- Aatomilised andmebaasi operatsioonid (UTXO + määrangud koos)

### Modulaarne arhitektuur

- Puhas eraldatus Bitcoin Core'i infrastruktuuri ja PoCX konsensuse vahel
- PoCX põhiraamistik pakub krüptograafilisi primitiive
- Bitcoin Core pakub valideerimise raamistikku, andmebaasi, võrgu

### Jõudluse optimeerimised

- Kiire ebaõnnestumine valideerimise järjestuses (odavad kontrollid esimesena)
- Üks konteksti hankimine esitamise kohta (pole korduvaid cs_main haaramisi)
- Aatomilised andmebaasi operatsioonid järjepidevuse tagamiseks

### Ümberkorralduste ohutus

- Täielikud tagasivõtmise andmed määrangute olekumuutusteks
- Sepistamise oleku lähtestamine ahela tipu muutustel
- Aegumise tuvastamine kõigis valideerimispunktides

---

## Kuidas PoCX erineb tööst tuletatud tõestusest

| Aspekt | Bitcoin (PoW) | Bitcoin-PoCX |
|--------|---------------|--------------|
| **Kaevandamisressurss** | Arvutusvõimsus (räsimäär) | Kettaruum (maht) |
| **Energiatarbimine** | Kõrge (pidev räsimine) | Madal (ainult ketta I/O) |
| **Kaevandamisprotsess** | Leia nonce räsiga < sihtmärk | Leia nonce tähtajaga < möödunud aeg |
| **Raskus** | `bits` väli, kohandatakse iga 2016 ploki järel | `base_target` väli, kohandatakse igal plokil |
| **Plokkide aeg** | ~10 minutit (eksponentsiaalne jaotus) | 120 sekundit (ajapaindega, vähendatud varieeruvus) |
| **Subsiidium** | 50 BTC → 25 → 12.5 → ... | 10 BTCX → 5 → 2.5 → ... |
| **Riistvara** | ASIC-id (spetsialiseeritud) | HDD-d (tavapärane riistvara) |
| **Kaevandamise identiteet** | Anonüümne | Plotiomanik või delegaat |

---

## Süsteeminõuded

### Sõlme opereerimine

**Sama mis Bitcoin Core'il**:
- **Protsessor**: Kaasaegne x86_64 protsessor
- **Mälu**: 4-8 GB RAM
- **Hoiustamine**: Võib kasvada ~5× kiiremini kui Bitcoini ahel (2-minutilised plokid, määrangute andmebaas)
- **Võrk**: Stabiilne internetiühendus
- **Kell**: NTP sünkroniseerimine soovitatav optimaalseks tööks

**Märkus**: Plotifailid EI ole sõlme opereerimiseks vajalikud.

### Kaevandamise nõuded

**Täiendavad nõuded kaevandamiseks**:
- **Plotifailid**: Eelgenereeritud kasutades `pocx_plotter` (referentsimplementatsioon)
- **Kaevandamistarkvara**: `pocx_miner` (referentsimplementatsioon) ühendub RPC kaudu
- **Rahakott**: `bitcoind` või `bitcoin-qt` privaatvõtmetega kaevandamise aadressi jaoks. Basseinikaevandamine ei nõua kohalikku rahakotti.

---

## Alustamine

### 1. Kompileeri Bitcoin-PoCX

```bash
# Klooni koos alammoodulitega
git clone --recursive https://github.com/PoC-Consortium/bitcoin-pocx.git
cd bitcoin-pocx/bitcoin

# Kompileeri (bitcoin-qt jaoks on vaja -DBUILD_GUI=ON)
cmake -B build -DBUILD_GUI=ON
cmake --build build
```

**Detailid**: Vaata platvormispetsiifilisi kompileerimisjuhiseid failidest `bitcoin/doc/build-*.md`

### 2. Käivita sõlm

```bash
./build/bin/bitcoind             # RPC server on vaikimisi sees
./build/bin/bitcoin-qt -server   # GUI; -server lubab RPC välistele kaevandajatele
```

**Detailid**: [Peatükk 6: Võrguparameetrid](6-network-parameters.md)

### 3. Genereeri plotifailid

Kasuta `pocx_plotter` (referentsimplementatsioon) PoCX-vormingus plotifailide genereerimiseks.

**Detailid**: [Peatükk 2: Plotivorming](2-plot-format.md)

### 4. Seadista kaevandamine

Kasuta `pocx_miner` (referentsimplementatsioon), et ühenduda sinu sõlme RPC liidesega.

**Detailid**: [Peatükk 7: RPC viide](7-rpc-reference.md) ja [Peatükk 8: Rahakoti juhend](8-wallet-guide.md)

---

## Omistamine

### Plotivorming

Põhineb POC2 vormingul (Burstcoin) täiustustega:
- Parandatud turvaviga (XOR kompressiooni rünnak)
- Skaleeritav tööst tuletatud tõestus
- SIMD-optimeeritud paigutus
- Seemefunktsioon

### Lähteprojektid

- **pocx_miner**: Referentsimplementatsioon põhineb [scavenger](https://github.com/PoC-Consortium/scavenger)
- **pocx_plotter**: Referentsimplementatsioon põhineb [engraver](https://github.com/PoC-Consortium/engraver)

---

## Tehniliste spetsifikatsioonide kokkuvõte

- **Plokkide aeg**: 120 sekundit (kõik võrgud: mainnet, testnet, regtest)
- **Ploki subsiidium**: 10 BTCX algne, poolnemine iga 1050000 ploki järel (~4 aastat)
- **Kogumaht**: ~21 miljonit BTCX (sama mis Bitcoinil)
- **Tuleviku tolerants**: 15 sekundit (plokid kuni 15s ees aktsepteeritakse)
- **Kella hoiatus**: 10 sekundit (hoiatab operaatoreid ajanihkest)
- **Määrangu viivitus**: 30 plokki (~1 tund)
- **Tühistamise viivitus**: 720 plokki (~24 tundi)
- **Aadressi vorming**: PoCX kaevandamine ja sepistamismäärangud aktsepteerivad ainult P2WPKH aadresse (bech32, pocx1q...)

---

## Koodi korraldus

**Bitcoin Core'i modifikatsioonid**: Minimaalsed muudatused põhifailides, märgitud funktsiooni lipuga `#ifdef ENABLE_POCX`

**Uus PoCX implementatsioon**: Isoleeritud `src/pocx/` kataloogis

---

## Turvaküsimused

### Ajastuse turvalisus

- 15-sekundiline tuleviku tolerants takistab võrgu fragmenteerumist
- 10-sekundiline hoiatuslävi teavitab operaatoreid kellanihetest
- Kaitsev sepistamine elimineerib kellamanipuleerimise stiimuli
- Ajapaine vähendab ajastuse varieeruvuse mõju

**Detailid**: [Peatükk 5: Ajastuse turvalisus](5-timing-security.md)

### Määrangute turvalisus

- OP_RETURN-ainult disain (pole UTXO manipuleerimist)
- Tehingu allkiri tõestab plotiomandit
- Aktiveerimise viivitused takistavad kiiret olekumanipuleerimist
- Ümberkorralduskindlad tagasivõtmise andmed kõigi olekumuutuste jaoks

**Detailid**: [Peatükk 4: Sepistamismäärangud](4-forging-assignments.md)

### Konsensuse turvalisus

- Allkiri välja arvatud ploki räsist (takistab muudetavust)
- Piiratud allkirja suurused (takistab DoS-i)
- Kompressiooni piiride valideerimine (takistab nõrku tõestusi)
- Raskuse kohandamine igal plokil (reageerib mahu muutustele)

**Detailid**: [Peatükk 3: Konsensus ja kaevandamine](3-consensus-and-mining.md)

---

## Võrgu staatus

- **Mainnet**: Töötab (alates 3. maist 2026)
- **Testivõrk**: Saadaval testimiseks
- **Regtest**: Täielikult funktsionaalne arenduseks

**Geneesisploki parameetrid**: [Peatükk 6: Võrguparameetrid](6-network-parameters.md)

---

## Järgmised sammud

**PoCX mõistmiseks**: Jätka [Peatükk 2: Plotivorming](2-plot-format.md), et õppida plotifaili struktuuri ja vormingu arengut.

**Kaevandamise seadistamiseks**: Hüppa [Peatükk 7: RPC viide](7-rpc-reference.md) integratsiooni detailide jaoks.

**Sõlme käitamiseks**: Vaata [Peatükk 6: Võrguparameetrid](6-network-parameters.md) konfiguratsiooni valikute jaoks.

---

[📘 Sisukord](index.md) | [Järgmine: Plotivorming →](2-plot-format.md)
