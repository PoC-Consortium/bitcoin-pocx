[← Iliyotangulia: Ugawaji wa Ufuaji](4-forging-assignments.md) | [Yaliyomo](index.md) | [Inayofuata: Vigezo vya Mtandao →](6-network-parameters.md)

---

# Sura ya 5: Usawazishaji wa Muda na Usalama

## Muhtasari

Makubaliano ya PoCX yanahitaji usawazishaji sahihi wa muda kote kwenye mtandao. Sura hii inaandika taratibu za usalama zinazohusiana na muda, uvumilivu wa mkengeuko wa saa, na tabia ya ufuaji wa kujilinda.

**Taratibu Muhimu**:
- Uvumilivu wa sekunde 15 za baadaye kwa muda wa bloku
- Mfumo wa onyo wa mkengeuko wa saa wa sekunde 10
- Ufuaji wa kujilinda (kuzuia udanganyifu wa saa)
- Muungano wa algorithm ya Kupinda Muda

---

## Yaliyomo

1. [Mahitaji ya Usawazishaji wa Muda](#mahitaji-ya-usawazishaji-wa-muda)
2. [Kugundua Mkengeuko wa Saa na Maonyo](#kugundua-mkengeuko-wa-saa-na-maonyo)
3. [Utaratibu wa Ufuaji wa Kujilinda](#utaratibu-wa-ufuaji-wa-kujilinda)
4. [Uchambuzi wa Vitisho vya Usalama](#uchambuzi-wa-vitisho-vya-usalama)
5. [Mazoea Bora kwa Waendeshaji wa Nodi](#mazoea-bora-kwa-waendeshaji-wa-nodi)
6. [Maamuzi ya Usanifu na Sababu](#maamuzi-ya-usanifu-na-sababu)

---

## Mahitaji ya Usawazishaji wa Muda

### Viwango na Vigezo

**Usanidi wa Bitcoin-PoCX:**
```cpp
// src/chain.h
static constexpr int64_t MAX_FUTURE_BLOCK_TIME = 15;  // sekunde 15

// src/node/timeoffsets.h
static constexpr std::chrono::seconds WARN_THRESHOLD{10};  // sekunde 10
```

### Ukaguzi wa Uthibitishaji

**Uthibitishaji wa Muda wa Bloku** (`src/validation.cpp:ContextualCheckBlockHeader()`):
```cpp
// 1. Ukaguzi wa baadaye: muda <= sasa + sekunde 15
if (block.Time() > NodeClock::now() + std::chrono::seconds{MAX_FUTURE_BLOCK_TIME}) {
    return state.Invalid("time-too-new");
}

// 2. Ukaguzi wa monotonic: muda >= muda wa bloku iliyotangulia
if (block.nTime < pindexPrev->nTime) {
    return state.Invalid("time-too-old");
}

// 3. Ukaguzi wa deadline: muda uliopita >= deadline
uint32_t elapsed_time = block.nTime - pindexPrev->nTime;
if (poc_time > elapsed_time) {
    return state.Invalid("bad-pocx-timing");
}
```

### Jedwali la Athari za Mkengeuko wa Saa

| Mkengeuko wa Saa | Inaweza Kusawazisha? | Inaweza Kuchimba? | Hali ya Uthibitishaji | Athari ya Ushindani |
|--------------|-----------|-----------|-------------------|-------------------|
| -30s polepole | ❌ HAPANA - Ukaguzi wa baadaye unashindwa | N/A | Nodi imetengwa | Haiwezi kushiriki |
| -14s polepole | ✅ Ndiyo | ✅ Ndiyo | Ufuaji wa kuchelewa, unapita uthibitishaji | Inapoteza mashindano |
| 0s kamili | ✅ Ndiyo | ✅ Ndiyo | Bora | Bora |
| +14s haraka | ✅ Ndiyo | ✅ Ndiyo | Ufuaji wa mapema, unapita uthibitishaji | Inashinda mashindano ⚠️ |
| +16s haraka | ✅ Ndiyo | ❌ Ukaguzi wa baadaye unashindwa | Haiwezi kusambaza bloku | Inaweza kusawazisha, haiwezi kuchimba |

**Ufahamu Muhimu**: Dirisha la sekunde 15 ni sawa kwa ushiriki (±14.9s), lakini saa za haraka zinatoa faida isiyofaa ya ushindani ndani ya uvumilivu.

### Muungano wa Kupinda Muda

Algorithm ya Kupinda Muda (iliyoelezwa kwa undani katika [Sura ya 3](3-consensus-and-mining.md#hatua-ya-7-hesabu-ya-kupinda-muda)) inabadilisha deadline ghafi kwa kutumia mzizi wa tatu:

```
time_bended_deadline = scale × (raw_deadline)^(1/3)
```

**Mwingiliano na Mkengeuko wa Saa**:
- Suluhisho bora bado zinafua kwanza (ubadilishaji ni wa monotonic), lakini deadline fupi sana zinarefushwa na ndefu zinafupishwa
- Mkengeuko wa saa unaathiri muda wa ufuaji kulinganishwa na mtandao
- Ufuaji wa kujilinda unahakikisha ushindani wa msingi wa ubora licha ya tofauti za muda

---

## Kugundua Mkengeuko wa Saa na Maonyo

### Mfumo wa Onyo

Bitcoin-PoCX inafuatilia mkengeuko wa muda kati ya nodi ya ndani na wenzake wa mtandao.

**Ujumbe wa Onyo** (mkengeuko unapozidi sekunde 10):
> "Your computer's date and time appear to be more than 10 seconds out of sync with the network, this may lead to PoCX consensus failure. Please check your system clock."
>
> (Tarehe na muda wa kompyuta yako vinaonekana kutofautiana na mtandao kwa zaidi ya sekunde 10, jambo linaloweza kusababisha kushindwa kwa makubaliano ya PoCX. Tafadhali angalia saa ya mfumo wako.)

**Utekelezaji**: `src/node/timeoffsets.cpp`

### Sababu ya Usanifu

**Kwa nini sekunde 10?**
- Inatoa akiba ya usalama ya sekunde 5 kabla ya kikomo cha uvumilivu wa sekunde 15
- Kali zaidi kuliko default ya Bitcoin Core (dakika 10)
- Inafaa kwa mahitaji ya muda ya PoC

**Mbinu ya Kuzuia**:
- Onyo la mapema kabla ya kushindwa muhimu
- Inaruhusu waendeshaji kurekebisha matatizo kwa bidii
- Inapunguza kugawanyika kwa mtandao kutokana na kushindwa kunakohusiana na muda

---

## Utaratibu wa Ufuaji wa Kujilinda

### Ni Nini

Ufuaji wa kujilinda ni tabia ya kawaida ya nodi katika Bitcoin-PoCX inayoondoa faida za msingi wa muda katika uzalishaji wa bloku. Nodi yako inapopokea bloku inayoshindana iliyojengwa juu ya mzazi yuleyule (urefu uleule, ncha ileile), inaangalia moja kwa moja ikiwa una suluhisho bora zaidi. Ikiwa ndio, inafua bloku yako mara moja, kuhakikisha ushindani wa msingi wa ubora badala ya ushindani wa msingi wa kudanganya saa.

### Tatizo

Makubaliano ya PoCX yanaruhusu bloku zenye muda hadi sekunde 15 katika siku zijazo. Uvumilivu huu ni muhimu kwa usawazishaji wa mtandao wa kimataifa. Hata hivyo, unaunda fursa ya kudanganya saa:

**Bila Ufuaji wa Kujilinda:**
- Mchimbaji A: Muda sahihi, ubora 800 (bora zaidi), anasubiri deadline sahihi
- Mchimbaji B: Saa haraka (+14s), ubora 1000 (mbaya zaidi), anafua sekunde 14 mapema
- Matokeo: Mchimbaji B anashinda shindano licha ya kazi duni ya proof-of-capacity

**Tatizo:** Kudanganya saa kunatoa faida hata na ubora mbaya zaidi, kudhoofisha kanuni ya proof-of-capacity.

### Suluhisho: Ulinzi wa Tabaka Mbili

#### Tabaka la 1: Onyo la Mkengeuko wa Saa (Kuzuia)

Bitcoin-PoCX inafuatilia mkengeuko wa muda kati ya nodi yako na wenzake wa mtandao. Saa yako ikipotoka zaidi ya sekunde 10 kutoka makubaliano ya mtandao, unapokea onyo linalokutahadharisha kurekebisha matatizo ya saa kabla hayajasababisha matatizo.

#### Tabaka la 2: Ufuaji wa Kujilinda (Majibu)

Mchimbaji mwingine anapochapisha bloku juu ya mzazi yuleyule unaochimba juu yake:

1. **Kugundua**: Nodi yako inagundua ushindani wa urefu sawa
2. **Uthibitishaji**: Inatoa na kuthibitisha ubora wa bloku inayoshindana
3. **Ulinganisho**: Inaangalia ikiwa ubora wako ni bora zaidi
4. **Majibu**: Ikiwa ni bora zaidi, inakataa bloku inayoshindana ndani ya nodi yako (`pocx-defensive-forge`, bila adhabu kwa mwenzake) na kufua bloku yako mara moja

**Matokeo:** Sehemu iliyobaki ya mtandao inapokea bloku zote mbili na kuchagua ile yenye ubora bora kupitia utatuzi wa kawaida wa fork.

### Jinsi Inavyofanya Kazi

#### Hali: Ushindani wa Urefu Sawa

```
Muda 150s: Mchimbaji B (saa +10s) anafua na ubora 1000
           → Muda wa bloku unaonyesha 160s (10s katika siku zijazo)

Muda 150s: Nodi yako inapokea bloku ya Mchimbaji B
           → Inagundua: urefu sawa, ubora 1000
           → Una: ubora 800 (bora zaidi!)
           → Hatua: Kataa bloku ya Mchimbaji B ndani ya nodi yako, fua mara moja
           → Muda wa bloku unasogezwa mbele kwa deadline iliyobaki ili
             ukaguzi wa deadline upite (lazima ubaki ndani ya uvumilivu wa 15s)

Muda 152s: Nodi nyingine zinathibitisha bloku zote mbili
           → Zote halali (ndani ya uvumilivu wa 15s)
           → Ubora 800 unashinda (chini = bora zaidi)
           → Bloku yako inakuwa ncha ya mnyororo
```

#### Hali: Reorg ya Kweli

```
Urefu wako wa uchimbaji 100, mshindani anachapisha bloku 99
→ Sio ushindani wa urefu sawa
→ Ufuaji wa kujilinda HAUSABABISHWI
→ Kushughulikia reorg kwa kawaida kunaendelea
```

### Faida

**Motisha ya Sifuri kwa Kudanganya Saa**
- Saa za haraka zinasaidia tu ikiwa tayari una ubora bora zaidi
- Kudanganya saa kunakuwa kitu kisichofanya kazi kiuchumi

**Ushindani wa Msingi wa Ubora Unalazimishwa**
- Inalazimisha wachimbaji kushindana kwa kazi halisi ya proof-of-capacity
- Inahifadhi uadilifu wa makubaliano ya PoCX

**Usalama wa Mtandao**
- Ina ustahimilivu dhidi ya mikakati ya mchezo wa msingi wa muda
- Hakuna mabadiliko ya makubaliano yanayohitajika - tabia safi ya nodi

**Moja kwa Moja Kikamilifu**
- Hakuna usanidi unaohitajika
- Inasababishwa wakati inapohitajika tu
- Tabia ya kawaida katika nodi zote za Bitcoin-PoCX

### Biashara

**Kuongezeka Kidogo kwa Kiwango cha Yatima**
- Makusudi - bloku za shambulio zinakuwa yatima
- Kunafanyika tu wakati wa majaribio halisi ya kudanganya saa
- Matokeo ya asili ya utatuzi wa fork wa msingi wa ubora

**Ushindani Mfupi wa Mtandao**
- Mtandao unaona kwa muda mfupi bloku mbili zinazoshindana
- Unatatuliwa kwa sekunde kupitia uthibitishaji wa kawaida
- Tabia sawa na uchimbaji wa wakati mmoja katika Bitcoin

### Maelezo ya Kiufundi

- Inasababishwa tu kwa ushindani wa urefu sawa
- Inatumia data ya kumbukumbu (hakuna I/O ya diski)
- Uthibitishaji unakamilika kwa millisekunde
- Utekelezaji mfupi katika `scheduler.cpp` na `defensive_forge.cpp`
- Inatumia tena miundombinu iliyopo ya uthibitishaji
- Upataji miwili mifupi ya mutex

---

## Uchambuzi wa Vitisho vya Usalama

### Shambulio la Saa Haraka (Limepunguzwa na Ufuaji wa Kujilinda)

**Njia ya Shambulio**:
Mchimbaji mwenye saa **+14s mbele** anaweza:
1. Kupokea bloku kawaida (timestamp zake zinaonekana za zamani kwa saa ya mshambuliaji)
2. Kufua bloku mara moja deadline inapopita
3. Kutangaza bloku zinazoonekana "mapema" sekunde 14 kwa mtandao
4. **Bloku zinakubaliwa** (ndani ya uvumilivu wa sekunde 15)
5. **Anashinda mashindano** dhidi ya wachimbaji waaminifu

**Athari Bila Ufuaji wa Kujilinda**:
Faida ni mdogo kwa sekunde 14.9 (si ya kutosha kuruka kazi kubwa ya PoC), lakini inatoa ukingo thabiti katika mashindano ya bloku.

**Upunguzaji (Ufuaji wa Kujilinda)**:
- Wachimbaji waaminifu wanagundua ushindani wa urefu sawa
- Wanalinganisha thamani za ubora
- Wanafua mara moja ikiwa ubora ni bora zaidi
- **Matokeo**: Saa haraka inasaidia tu ikiwa tayari una ubora bora zaidi
- **Motisha**: Sifuri - kudanganya saa kunakuwa kitu kisichofanya kazi kiuchumi

### Kushindwa kwa Saa Polepole (Muhimu)

**Hali ya Kushindwa**:
Saa iliyo nyuma kwa zaidi ya sekunde 15 inaitenga nodi:
- Haiwezi kuthibitisha bloku zinazoingia (ukaguzi wa baadaye unashindwa)
- Inakuwa imetengwa na mtandao
- Haiwezi kuchimba au kusawazisha

**Upunguzaji**:
- Onyo kali kwa mkengeuko wa 10s linatoa akiba ya sekunde 5 kabla ya kushindwa muhimu
- Waendeshaji wanaweza kurekebisha matatizo ya saa kwa bidii
- Ujumbe wazi wa makosa unaongoza utatuzi wa matatizo

---

## Mazoea Bora kwa Waendeshaji wa Nodi

### Usanidi wa Usawazishaji wa Muda

**Usanidi Unaopendekezwa**:
1. **Wezesha NTP**: Tumia Itifaki ya Muda ya Mtandao kwa usawazishaji wa moja kwa moja
   ```bash
   # Linux (systemd-timesyncd)
   sudo timedatectl set-ntp true

   # Angalia hali
   timedatectl status
   ```

2. **Thibitisha Usahihi wa Saa**: Angalia mara kwa mara mkengeuko wa muda
   ```bash
   # Angalia hali ya usawazishaji wa NTP
   ntpq -p

   # Au na chrony
   chronyc tracking
   ```

3. **Fuatilia Maonyo**: Angalia maonyo ya mkengeuko wa saa ya Bitcoin-PoCX katika kumbukumbu

### Kwa Wachimbaji

**Hakuna Hatua Inayohitajika**:
- Ufuaji wa kujilinda unafanya kazi daima
- Unafanya kazi moja kwa moja
- Dumisha tu saa yako ya mfumo kuwa sahihi

**Mazoea Bora**:
- Tumia usawazishaji wa muda wa NTP
- Fuatilia maonyo ya mkengeuko wa saa
- Shughulikia maonyo mara moja yakionekana

**Tabia Inayotarajiwa**:
- Mtandao wa binafsi au wenye mchimbaji mmoja: hausababishwi kamwe (hakuna bloku zinazoshindana)
- Mtandao wa umma: unasababishwa tu bloku duni inayoshindana inapofika kabla ya deadline yako
- Operesheni ya uwazi: Wachimbaji wengi hawataiona kamwe

### Utatuzi wa Matatizo

**Onyo: "10 seconds out of sync"**
- Hatua: Angalia na rekebisha usawazishaji wa saa ya mfumo
- Athari: Akiba ya sekunde 5 kabla ya kushindwa muhimu
- Zana: NTP, chrony, systemd-timesyncd

**Kosa: "time-too-new" kwenye bloku zinazoingia**
- Sababu: Saa yako ni >15 sekunde polepole
- Athari: Haiwezi kuthibitisha bloku, nodi imetengwa
- Kurekebisha: Sawazisha saa ya mfumo mara moja

**Kosa: Haiwezi kusambaza bloku zilizofuliwa**
- Sababu: Saa yako ni >15 sekunde haraka
- Athari: Bloku zinakataliwa na mtandao
- Kurekebisha: Sawazisha saa ya mfumo mara moja

---

## Maamuzi ya Usanifu na Sababu

### Kwa Nini Uvumilivu wa Sekunde 15?

**Sababu**:
- Sekunde 15 inatoa ulinzi wa kutosha huku ikizuia kugawanyika kwa mtandao

**Biashara**:
- Uvumilivu mkali zaidi = kugawanyika zaidi kwa mtandao kutoka mkengeuko mdogo
- Uvumilivu mpana zaidi = fursa zaidi za mashambulizi ya muda
- Sekunde 15 zinasawazisha usalama na uthabiti

### Kwa Nini Onyo la Sekunde 10?

**Sababu**:
- Inatoa akiba ya usalama ya sekunde 5
- Inafaa zaidi kwa PoC kuliko default ya Bitcoin ya dakika 10
- Inaruhusu marekebisho ya bidii kabla ya kushindwa muhimu

### Kwa Nini Ufuaji wa Kujilinda?

**Tatizo Lililoshugulikwa**:
- Uvumilivu wa sekunde 15 unawezesha faida ya saa haraka
- Makubaliano ya msingi wa ubora yangeweza kudhoofishwa na udanganyifu wa muda

**Faida za Suluhisho**:
- Ulinzi wa gharama ya sifuri (hakuna mabadiliko ya makubaliano)
- Operesheni ya moja kwa moja
- Inaondoa motisha ya shambulio
- Inahifadhi kanuni za proof-of-capacity

### Kwa Nini Hakuna Usawazishaji wa Muda wa Ndani ya Mtandao?

**Sababu ya Usalama**:
- Marekebisho ya muda ya msingi wa wenzake yana udhaifu kwa mashambulizi ya Sybil kwenye muda unaoonekana wa mtandao; Bitcoin Core imeyaondoa
- PoCX inazuia kwa makusudi kutegemea vyanzo vya muda vya ndani ya mtandao
- Saa ya mfumo inaweza kuaminika zaidi kuliko makubaliano ya wenzake
- Waendeshaji wanapaswa kusawazisha kwa kutumia NTP au chanzo sawa cha muda wa nje
- Nodi zinafuatilia mkengeuko wao wenyewe na kutoa maonyo ikiwa saa ya ndani inatofautiana kwa zaidi ya sekunde 10 na wastani wa kati (median) wa tofauti ya muda inayoripotiwa na wenzake wa outbound (onyo pekee, saa hairekebishwi kamwe)

---

## Marejeleo ya Utekelezaji

**Faili za Msingi**:
- Uthibitishaji wa muda: `src/validation.cpp:ContextualCheckBlockHeader()`
- Kiwango cha uvumilivu wa baadaye: `src/chain.h`
- Kizingiti cha onyo: `src/node/timeoffsets.h`
- Ufuatiliaji wa mkengeuko wa muda: `src/node/timeoffsets.cpp`
- Ufuaji wa kujilinda: `src/pocx/mining/scheduler.cpp`, `src/pocx/mining/defensive_forge.cpp`

**Nyaraka Zinazohusiana**:
- Algorithm ya Kupinda Muda: [Sura ya 3: Makubaliano na Uchimbaji](3-consensus-and-mining.md#hatua-ya-7-hesabu-ya-kupinda-muda)
- Uthibitishaji wa bloku: [Sura ya 3: Uthibitishaji wa Bloku](3-consensus-and-mining.md#uthibitishaji-wa-bloku)

---

[← Iliyotangulia: Ugawaji wa Ufuaji](4-forging-assignments.md) | [Yaliyomo](index.md) | [Inayofuata: Vigezo vya Mtandao →](6-network-parameters.md)
