# Bitcoin-PoCX: Makubaliano ya Ufanisi wa Nishati kwa Bitcoin Core

- **Toleo**: 2.1
- **Tarehe**: Desemba 2026
- **Shirika**: Proof of Capacity Consortium

---

## Muhtasari

Makubaliano ya Proof-of-Work (PoW) ya Bitcoin yanatoa usalama imara lakini yanatumia nishati kubwa kutokana na hesabu za hash zinazofanywa kwa wakati halisi. Tunawasilisha Bitcoin-PoCX, mnyororo mpya uliojengwa juu ya fork ya Bitcoin Core unaobadilisha PoW na Proof of Capacity (PoC), ambapo wachimbaji wanahesabu mapema seti kubwa za hash na kuzihifadhi kwenye diski wakati wa uzalishaji wa plot na kisha kuchimba kwa kufanya utafutaji mwepesi badala ya kuhesabu kwa kuendelea. Kwa kuhamisha hesabu kutoka hatua ya uchimbaji hadi hatua ya uzalishaji wa plot inayofanywa mara moja, Bitcoin-PoCX inapunguza sana matumizi ya nishati huku ikiwezesha uchimbaji kwenye vifaa vya kawaida, kupunguza vikwazo vya kushiriki na kupunguza shinikizo la uwekaji mkuu uliopo katika PoW inayotawaliwa na ASIC, huku ikihifadhi mawazo ya usalama na tabia ya kiuchumi ya Bitcoin.

Utekelezaji wetu unaanzisha uvumbuzi kadhaa muhimu:
(1) Muundo wa plot ulioimarishwa unaondoa mashambulizi yote yanayojulikana ya ubadilishaji wa wakati-kumbukumbu katika mifumo iliyopo ya PoC, kuhakikisha kuwa nguvu ya uchimbaji inayofanya kazi inabaki kulingana sawia na uwezo wa kuhifadhi uliojitolea;
(2) Algorithm ya Kupinda Muda (Time Bending), inayobadilisha usambazaji wa deadline kutoka exponential hadi Weibull (kipimo cha umbo k=3), kupunguza tofauti ya muda wa bloku bila kubadilisha wastani;
(3) Utaratibu wa ugawaji wa ufuaji unaotegemea OP_RETURN unaowezesha uchimbaji wa dimbwi bila uhifadhi wa fedha; na
(4) Upanuzi unaobadilika, unaoongeza ugumu wa uzalishaji wa plot kulingana na ratiba za halving ili kudumisha margin za usalama za muda mrefu kadri vifaa vinavyoboreshwa.

Bitcoin-PoCX inahifadhi usanifu wa Bitcoin Core kupitia marekebisho madogo yaliyowekwa alama za vipengele, ikitenga mantiki ya PoC kutoka kwa msimbo uliopo wa makubaliano. Mfumo unahifadhi sera ya fedha ya Bitcoin kwa kulenga muda wa bloku wa sekunde 120 na kurekebisha ruzuku ya bloku hadi BTCX 10. Ruzuku iliyopunguzwa inalingana na ongezeko la mara tano la masafa ya bloku, ikihifadhi kiwango cha utoaji wa muda mrefu kulingana na ratiba asili ya Bitcoin na kudumisha ugavi wa juu zaidi wa ~milioni 21.

---

## 1. Utangulizi

### 1.1 Motisha

Makubaliano ya Proof-of-Work (PoW) ya Bitcoin yamethibitishwa kuwa salama kwa zaidi ya muongo mmoja, lakini kwa gharama kubwa: wachimbaji lazima watumie rasilimali za hesabu kwa kuendelea, na kusababisha matumizi makubwa ya nishati. Zaidi ya wasiwasi wa ufanisi, kuna motisha pana: kuchunguza taratibu mbadala za makubaliano zinazohifadhi usalama huku zikipunguza vikwazo vya kushiriki. PoC inaruhusu karibu mtu yeyote mwenye vifaa vya kuhifadhi vya kawaida kuchimba kwa ufanisi, kupunguza shinikizo la uwekaji mkuu linalopatikana katika uchimbaji wa PoW unaotawaliwa na ASIC.

Proof of Capacity (PoC) inafanikisha hili kwa kupata nguvu ya uchimbaji kutoka kwa ahadi ya kuhifadhi badala ya hesabu inayoendelea. Wachimbaji wanahesabu mapema seti kubwa za hash na kuzihifadhi kwenye diski—kama plot—wakati wa hatua ya uzalishaji wa plot inayofanywa mara moja. Kuchimba kisha kunajumuisha utafutaji mwepesi, kupunguza sana matumizi ya nishati huku kukihifadhi mawazo ya usalama ya makubaliano yanayotegemea rasilimali.

### 1.2 Ujumuishaji na Bitcoin Core

Bitcoin-PoCX inajumuisha makubaliano ya PoC katika programu ya Bitcoin Core badala ya kujenga utekelezaji mpya wa nodi. Ni mnyororo tofauti wenye bloku yake ya mwanzo. Njia hii inatumia usalama uliothibitishwa wa Bitcoin Core, stakili za mtandao zilizokomaa, na zana zinazotumika sana, huku marekebisho yakibaki madogo na yaliyowekwa alama za vipengele. Mantiki ya PoC imetenga kutoka kwa msimbo uliopo wa makubaliano, kuhakikisha kuwa kazi za msingi—uthibitishaji wa bloku, operesheni za pochi, muundo wa miamala—zinabaki bila kubadilika kwa kiasi kikubwa.

### 1.3 Malengo ya Muundo

**Usalama**: Kudumisha uimara sawa na Bitcoin; mashambulizi yanahitaji uwezo wa wingi wa kuhifadhi.

**Ufanisi**: Kupunguza mzigo wa hesabu unaoendelea hadi viwango vya I/O ya diski.

**Upatikanaji**: Kuwezesha uchimbaji kwa vifaa vya kawaida, kupunguza vikwazo vya kuingia.

**Ujumuishaji Mdogo**: Kuanzisha makubaliano ya PoC na alama ndogo za marekebisho.

---

## 2. Historia: Proof of Capacity

### 2.1 Historia

Proof of Capacity (PoC) ilianzishwa na Burstcoin mwaka 2014 kama mbadala wa Proof-of-Work (PoW) yenye ufanisi wa nishati. Burstcoin ilionyesha kuwa nguvu ya uchimbaji inaweza kupatikana kutoka kwa kuhifadhi kulikojitolea badala ya kuhesabu kwa wakati halisi kwa kuendelea: wachimbaji walihesabu mapema seti kubwa za data ("plot") mara moja na kisha kuchimba kwa kusoma sehemu ndogo, zilizowekwa za data hiyo.

Utekelezaji wa awali wa PoC ulithibitisha dhana kuwa inafanya kazi lakini pia ulifunua kuwa muundo wa plot na muundo wa kriptografia ni muhimu kwa usalama. Ubadilishaji kadhaa wa wakati-kumbukumbu uliruhusu washambuliaji kuchimba kwa ufanisi na kuhifadhi kidogo kuliko washiriki waaminifu. Hii ilisisitiza kuwa usalama wa PoC unategemea muundo wa plot—si tu kutumia kuhifadhi kama rasilimali.

Urithi wa Burstcoin ulianzisha PoC kama utaratibu wa makubaliano unaofanya kazi na kutoa msingi ambao PoCX inajengwa juu yake.

### 2.2 Dhana za Msingi

Uchimbaji wa PoC unategemea faili kubwa za plot zilizohesabiwa mapema na kuhifadhiwa kwenye diski. Plot hizi zina "hesabu zilizohifadhiwa": kuhesabu hash ghali kunafanywa mara moja wakati wa uzalishaji wa plot, na kuchimba kisha kunajumuisha kusoma diski mwepesi na uthibitishaji rahisi. Vipengele vya msingi vinajumuisha:

**Nonce:**
Kitengo cha msingi cha data ya plot. Kila nonce ina scoop 4096 (jumla ya KiB 256) zinazozalishwa kupitia Shabal256 kutoka anwani ya mchimbaji na fahirisi ya nonce.

**Scoop:**
Sehemu ya byte 64 ndani ya nonce. Kwa kila bloku, mtandao unachagua fahirisi ya scoop (0–4095) kwa njia ya kubainisha kulingana na sahihi ya uzalishaji ya bloku hiyo na urefu wake. Scoop hii pekee kwa kila nonce lazima isomwe.

**Sahihi ya Uzalishaji (Generation Signature):**
Thamani ya bit 256 inayotokana na bloku iliyotangulia. Inatoa entropi kwa uchaguzi wa scoop na kuzuia wachimbaji kutabiri fahirisi za scoop za baadaye.

**Warp:**
Kikundi cha muundo wa nonce 4096 (GiB 1). Warp ni kitengo husika kwa muundo wa plot unaostahimili ukandamizaji.

### 2.3 Mchakato wa Uchimbaji na Mkondo wa Ubora

Uchimbaji wa PoC unajumuisha hatua ya uzalishaji wa plot inayofanywa mara moja na utaratibu mwepesi kwa kila bloku:

**Usanidi wa Mara Moja:**
- Uzalishaji wa plot: Hesabu nonce kupitia Shabal256 na uziandike kwenye diski.

**Uchimbaji kwa Kila Bloku:**
- Uchaguzi wa scoop: Bainisha fahirisi ya scoop kutoka kwa sahihi ya uzalishaji.
- Uchunguzi wa plot: Soma scoop hiyo kutoka kwa nonce zote katika plot za mchimbaji.

**Mkondo wa Ubora:**
- Ubora ghafi: Hesabu hash ya kila scoop na sahihi ya uzalishaji kwa kutumia Shabal256Lite kupata thamani ya ubora ya bit 64 (ndogo ni bora).
- Deadline: Badilisha ubora kuwa deadline kwa kutumia lengo la msingi (kipengele kilichorekebishwa kwa ugumu kinachohakikisha mtandao unafikia muda wa bloku unaolengwa): `deadline = quality / base_target`
- Deadline iliyopindwa: Tumia mabadiliko ya Kupinda Muda kupunguza tofauti huku ukihifadhi muda wa bloku unaotarajiwa.

**Ufuaji wa Bloku:**
Mchimbaji mwenye deadline (iliyopindwa) fupi zaidi anafua bloku inayofuata mara tu muda huo umepita.

Tofauti na PoW, karibu hesabu zote zinafanyika wakati wa uzalishaji wa plot; uchimbaji unaoendelea kimsingi unategemea diski na unahitaji nishati ndogo sana.

### 2.4 Udhaifu Unaojulikana katika Mifumo ya Awali

**Kasoro ya Usambazaji wa POC1:**
Muundo wa asili wa Burstcoin POC1 ulionyesha upendeleo wa muundo: scoop za fahirisi ndogo zilikuwa nafuu sana kuhesabu upya wakati wa hitaji kuliko scoop za fahirisi kubwa. Hii ilianzisha ubadilishaji usio sawa wa wakati-kumbukumbu, kuruhusu washambuliaji kupunguza kuhifadhi kunakohitajika kwa scoop hizo na kuvunja wazo kwamba data zote zilizohesabiwa mapema zilikuwa ghali sawa.

**Shambulio la Ukandamizaji wa XOR (POC2):**
Katika POC2, mshambuliaji anaweza kuchukua seti yoyote ya nonce 8192 na kuzigawanya katika makundi mawili ya nonce 4096 (A na B). Badala ya kuhifadhi makundi yote mawili, mshambuliaji anahifadhi muundo uliotokana pekee: `A ⊕ transpose(B)`, ambapo transpose inabadilisha fahirisi za scoop na nonce—scoop S ya nonce N katika kundi B inakuwa scoop N ya nonce S.

Wakati wa uchimbaji, wakati scoop S ya nonce N inahitajika, mshambuliaji anairejesha kwa:
1. Kusoma thamani ya XOR iliyohifadhiwa katika nafasi (S, N)
2. Kuhesabu nonce N kutoka kundi A kupata scoop S
3. Kuhesabu nonce S kutoka kundi B kupata scoop ya transposed N
4. Ku-XOR thamani zote tatu kurejesha scoop ya awali ya byte 64

Hii inapunguza kuhifadhi kwa 50%, huku ikihitaji hesabu mbili za nonce pekee kwa kila utafutaji—gharama chini sana ya kizingiti kinachohitajika kutekeleza kuhesabu mapema kikamilifu. Shambulio linafanya kazi kwa sababu kuhesabu safu (nonce moja, scoop 4096) ni nafuu, wakati kuhesabu safu wima (scoop moja kwa nonce 4096) kungehitaji kuzalisha upya nonce zote. Muundo wa transpose unafichua usawa huu.

Hii ilionyesha hitaji la muundo wa plot unaozuia ujumuishaji kama huo wa muundo na kuondoa ubadilishaji wa msingi wa wakati-kumbukumbu. Sehemu ya 3.3 inaelezea jinsi PoCX inavyoshughulikia na kutatua udhaifu huu.

### 2.5 Mpito kwa PoCX

Mapungufu ya mifumo ya awali ya PoC yalifanya wazi kuwa uchimbaji wa kuhifadhi salama, wa haki, na usio na uwekaji mkuu unategemea miundo ya plot iliyoundwa kwa uangalifu. Bitcoin-PoCX inashughulikia masuala haya kwa muundo wa plot ulioimarishwa, usambazaji bora wa deadline, na taratibu za uchimbaji wa dimbwi usio na uwekaji mkuu—zimeelezewa katika sehemu inayofuata.

---

## 3. Muundo wa Plot wa PoCX

### 3.1 Ujenzi wa Nonce ya Msingi

Nonce ni muundo wa data wa KiB 256 unaotokana kwa njia ya kubainisha kutoka vigezo vitatu: mzigo wa anwani wa byte 20, mbegu ya byte 32, na fahirisi ya nonce ya bit 64.

Ujenzi unaanza kwa kuchanganya pembejeo hizi na kuzihesabu na Shabal256 kupata hash ya awali. Hash hii inatumika kama hatua ya kuanzia kwa mchakato wa utanuzi wa kurudia: Shabal256 inatumika mara kwa mara, na kila hatua ikitegemea data iliyozalishwa awali, hadi bafa yote ya KiB 256 ijae. Mchakato huu wa mnyororo unawakilisha kazi ya hesabu inayofanywa wakati wa uzalishaji wa plot.

Hatua ya mwisho ya usambazaji inahesabu hash ya bafa iliyokamilishwa na ku-XOR matokeo kwa byte zote. Hii inahakikisha kuwa bafa yote imehesabiwa na kwamba wachimbaji hawawezi kufupisha hesabu. Uchanganyaji (shuffle) wa POC2 kisha unatumika, ukibadilishana nusu za chini na juu za kila scoop kuhakikisha kuwa scoop zote zinahitaji juhudi sawa za hesabu.

Nonce ya mwisho inajumuisha scoop 4096 za byte 64 kila moja na inafanya kitengo cha msingi kinachotumika katika uchimbaji.

### 3.2 Mpangilio wa Plot Uliowekwa kwa SIMD

Ili kuongeza upitishaji kwenye vifaa vya kisasa, PoCX inapanga data ya nonce kwenye diski ili kuwezesha usindikaji wa vector. Badala ya kuhifadhi kila nonce kwa mfuatano, PoCX inaweka maneno ya byte 4 yanayolingana kwa nonce nyingi zinazofuatana kwa karibu. Hii inaruhusu kusoma kumbukumbu moja kutoa data kwa lane zote za SIMD, kupunguza kukosa cache na kuondoa gharama ya scatter-gather.

```
Mpangilio wa jadi:
Nonce0: [W0][W1][W2][W3]...
Nonce1: [W0][W1][W2][W3]...
Nonce2: [W0][W1][W2][W3]...

Mpangilio wa PoCX SIMD:
Word0: [N0][N1][N2]...[N15]
Word1: [N0][N1][N2]...[N15]
Word2: [N0][N1][N2]...[N15]
```

Mpangilio huu unanufaisha wachimbaji wa CPU na GPU, kuwezesha tathmini ya scoop ya upitishaji wa juu, iliyosambazwa huku ukihifadhi muundo rahisi wa upatikanaji wa scalar kwa uthibitishaji wa makubaliano. Inahakikisha kuwa uchimbaji unakuwa mdogo kwa kipimo data cha kuhifadhi badala ya hesabu za CPU, kudumisha tabia ya nishati ndogo ya Proof of Capacity.

### 3.3 Muundo wa Warp na Usimbaji wa XOR-Transpose

Warp ni kitengo cha msingi cha kuhifadhi katika PoCX, kinachojumuisha nonce 4096 (GiB 1). Muundo usiobanwa, unaojulikana kama X0, una nonce za msingi kama zinavyozalishwa na ujenzi katika Sehemu ya 3.1.

**Usimbaji wa XOR-Transpose (X1)**

Ili kuondoa ubadilishaji wa muundo wa wakati-kumbukumbu uliopo katika mifumo ya awali ya PoC, PoCX inapata muundo wa uchimbaji ulioimarishwa, X1, kwa kutumia usimbaji wa XOR-transpose kwa jozi za warp za X0.

Ili kujenga scoop S ya nonce N katika warp ya X1:

1. Chukua scoop S ya nonce N kutoka warp ya kwanza ya X0 (nafasi ya moja kwa moja)
2. Chukua scoop N ya nonce S kutoka warp ya pili ya X0 (nafasi ya transposed)
3. XOR thamani mbili za byte 64 kupata scoop ya X1

Hatua ya transpose inabadilisha fahirisi za scoop na nonce. Kwa maneno ya matrix—ambapo safu zinawakilisha scoop na safu wima zinawakilisha nonce—inachanganya kipengele katika nafasi (S, N) katika warp ya kwanza na kipengele katika (N, S) katika ya pili.

**Kwa Nini Hii Inaondoa Uso wa Shambulio la Ukandamizaji**

XOR-transpose inaunganisha kila scoop na safu nzima na safu wima nzima ya data ya msingi ya X0. Kurejesha scoop moja ya X1 kwa hivyo kunahitaji upatikanaji wa data inayoenea fahirisi zote 4096 za scoop. Jaribio lolote la kuhesabu data inayokosekana lingehitaji kuzalisha upya nonce 4096 kamili, badala ya nonce moja—kuondoa muundo wa gharama usio sawa unaotumika na shambulio la XOR kwa POC2 (Sehemu ya 2.4).

Kwa sababu hiyo, kuhifadhi warp kamili ya X1 inakuwa mkakati pekee unaowezekana kwa hesabu kwa wachimbaji, kufunga ubadilishaji wa wakati-kumbukumbu unaotumika katika miundo ya awali.

### 3.4 Mpangilio wa Diski

Faili za plot za PoCX zinajumuisha warp nyingi za X1 zinazofuatana. Ili kuongeza ufanisi wa uendeshaji wakati wa uchimbaji, data ndani ya kila faili imepangwa kwa scoop: data yote ya scoop 0 kutoka kila warp imehifadhiwa kwa mfuatano, ikifuatiwa na data yote ya scoop 1, na kadhalika, hadi scoop 4095.

**Mpangilio wa mfuatano wa scoop** huu unaruhusu wachimbaji kusoma data kamili inayohitajika kwa scoop iliyochaguliwa katika upatikanaji mmoja wa diski wa mfuatano, kupunguza muda wa kutafuta na kuongeza upitishaji kwenye vifaa vya kuhifadhi vya kawaida.

Pamoja na usimbaji wa XOR-transpose wa Sehemu ya 3.3, mpangilio huu unahakikisha kuwa faili ni **imeimarishwa kimuundo** na **ina ufanisi wa uendeshaji**: mpangilio wa mfuatano wa scoop unasaidia I/O bora ya diski, wakati mpangilio wa kumbukumbu uliowekwa kwa SIMD (angalia Sehemu ya 3.2) unaruhusu tathmini ya scoop ya upitishaji wa juu, iliyosambazwa.

### 3.5 Upanuzi wa Proof-of-Work (Xn)

PoCX inatekeleza kuhesabu mapema kunakopanuka kupitia dhana ya viwango vya upanuzi, vinavyoonyeshwa Xn, kuzoea utendaji wa vifaa unavyobadilika. Muundo wa msingi wa X1 unawakilisha muundo wa kwanza wa warp ulioimarishwa wa XOR-transpose.

Kila kiwango cha upanuzi Xn kinaongeza proof-of-work iliyoingizwa katika kila warp kwa kielelezo ikilinganishwa na X1: kazi inayohitajika katika kiwango Xn ni mara 2^(n-1) ya X1. Kuhamia kutoka Xn hadi Xn+1 kwa uendeshaji ni sawa na kutumia XOR kwa jozi za warp zinazopakana, kuingiza hatua kwa hatua proof-of-work zaidi bila kubadilisha ukubwa wa msingi wa plot.

Faili za plot zilizopo zilizozalishwa katika viwango vya chini vya upanuzi bado zinaweza kutumika kwa uchimbaji, lakini zinachangia kazi ndogo kwa uwiano kuelekea uzalishaji wa bloku, kuonyesha proof-of-work yao ndogo iliyoingizwa. Utaratibu huu unahakikisha kuwa plot za PoCX zinabaki salama, zenye kubadilika, na zenye usawa wa kiuchumi kwa muda.

### 3.6 Kazi ya Mbegu

Kigezo cha mbegu kinawezesha plot nyingi zisizoingiliana kwa kila anwani bila uratibu wa mikono.

**Tatizo (POC2)**: Wachimbaji walilazimika kufuatilia mipaka ya nonce kwa mikono kwa faili za plot ili kuepuka kuingiliana. Nonce zinazoingiliana zinapoteza kuhifadhi bila kuongeza nguvu ya uchimbaji.

**Suluhisho**: Kila jozi ya `(address, seed)` inafafanua nafasi ya funguo huru. Plot zenye mbegu tofauti haziwezi kuingiliana kamwe, bila kujali mipaka ya nonce. Wachimbaji wanaweza kuzalisha plot kwa uhuru bila uratibu.

---

## 4. Makubaliano ya Proof of Capacity

PoCX inapanua makubaliano ya Nakamoto ya Bitcoin na utaratibu wa uthibitisho unaotegemea kuhifadhi. Badala ya kutumia nishati kwa kuhesabu hash kwa kurudia, wachimbaji wanajitolea data nyingi zilizohesabiwa mapema—plot—kwenye diski. Wakati wa uzalishaji wa bloku, lazima wapate sehemu ndogo, isiyotabirika ya data hii na kuibadilisha kuwa uthibitisho. Mchimbaji anayetoa uthibitisho bora ndani ya dirisha la muda linalotarajiwa anapata haki ya kufua bloku inayofuata.

Sura hii inaelezea jinsi PoCX inavyopanga metadata ya bloku, kupata kutotabirika, na kubadilisha kuhifadhi tuli kuwa utaratibu wa makubaliano salama, wenye tofauti ndogo.

### 4.1 Muundo wa Bloku

PoCX inahifadhi kichwa cha bloku cha mtindo wa Bitcoin lakini inaanzisha sehemu za ziada za makubaliano zinazohitajika kwa uchimbaji unaotegemea uwezo. Sehemu hizi kwa pamoja zinaunganisha bloku na plot iliyohifadhiwa ya mchimbaji, ugumu wa mtandao, na entropi ya kriptografia inayofafanua kila changamoto ya uchimbaji.

Kwa ujumla, bloku ya PoCX ina: urefu wa bloku, uliorekodiwa wazi ili kurahisisha uthibitishaji wa muktadha; sahihi ya uzalishaji, chanzo cha entropi mpya kinachounganisha kila bloku na iliyoitangulia; lengo la msingi, linalowakilisha ugumu wa mtandao kwa muundo wa kinyume (thamani za juu zinalingana na uchimbaji rahisi); uthibitisho wa PoCX, unaobainisha plot ya mchimbaji, kiwango cha upanuzi cha plot, nonce iliyochaguliwa, na ubora unaotokana nayo; na ufunguo wa kusaini na sahihi, vinavyothibitisha udhibiti wa uwezo uliotumika kufua bloku (au wa ufunguo wa ufuaji uliogawiwa).

Uthibitisho unaingiza taarifa zote muhimu za makubaliano zinazohitajika na wathibitishaji kuhesabu upya changamoto, kuthibitisha scoop iliyochaguliwa, na kuthibitisha ubora unaotokana. Kwa kupanua badala ya kubuni upya muundo wa bloku, PoCX inabaki kulingana kidhana na Bitcoin huku ikiwezesha chanzo tofauti kabisa cha kazi ya uchimbaji.

### 4.2 Mnyororo wa Sahihi ya Uzalishaji

Sahihi ya uzalishaji inatoa kutotabirika kunakohitajika kwa uchimbaji salama wa Proof of Capacity. Kila bloku inapata sahihi yake ya uzalishaji kutoka kwa sahihi ya uzalishaji na akaunti ya plot ya bloku iliyotangulia, kuhakikisha kuwa wachimbaji hawawezi kutabiri changamoto za baadaye au kuhesabu mapema maeneo ya plot yenye faida:

`generationSignature[n] = dSHA256(generationSignature[n-1] || account_id[n-1])`

Ambapo `account_id` ni akaunti ya plot iliyorekodiwa katika uthibitisho wa bloku iliyotangulia—HASH160 ya byte 20 ya ufunguo wa umma wa mmiliki wa plot, isiyotegemea ugawaji wowote wa ufuaji. Hii inazalisha mfuatano wa thamani za entropi zenye nguvu za kriptografia, zinazotegemea mchimbaji. Kwa sababu kitambulisho cha akaunti cha mchimbaji hakijulikani hadi bloku iliyotangulia ichapishwe, hakuna mshiriki anayeweza kutabiri uchaguzi wa scoop za baadaye. Hii inazuia kuhesabu mapema kwa kuchagua au kupanga plot kwa kimkakati na inahakikisha kuwa kila bloku inaanzisha kazi ya uchimbaji mpya kweli.

### 4.3 Mchakato wa Ufuaji

Uchimbaji katika PoCX unajumuisha kubadilisha data iliyohifadhiwa kuwa uthibitisho unaodhibitiwa kabisa na sahihi ya uzalishaji. Ingawa mchakato unabainishwa, kutotabirika kwa sahihi kunahakikisha kuwa wachimbaji hawawezi kujiandaa mapema na lazima wapate tena na tena plot zao zilizohifadhiwa.

**Upatikanaji wa Changamoto (Uchaguzi wa Scoop):** Mchimbaji anahesabu hash ya sahihi ya sasa ya uzalishaji na urefu wa bloku kupata fahirisi ya scoop katika mipaka ya 0–4095. Fahirisi hii inabainisha ni sehemu ipi ya byte 64 ya kila nonce iliyohifadhiwa inayoshiriki katika uthibitisho. Kwa sababu sahihi ya uzalishaji inategemea akaunti ya plot ya bloku iliyotangulia, uchaguzi wa scoop unajulikana tu wakati wa kuchapishwa kwa bloku.

**Tathmini ya Uthibitisho (Hesabu ya Ubora):** Kwa kila nonce katika plot, mchimbaji anapata scoop iliyochaguliwa na kuihesabu pamoja na sahihi ya uzalishaji kupata ubora—thamani ya bit 64 ambayo ukubwa wake unabainisha ushindani wa mchimbaji. Ubora mdogo unalingana na uthibitisho bora.

**Uundaji wa Deadline (Kupinda Muda):** Deadline ghafi inalingana na ubora na kulingana kinyume na lengo la msingi. Katika miundo ya zamani ya PoC, deadline hizi zilifuata usambazaji wa exponential uliopindika sana, ukizalisha ucheleweshaji mrefu wa mkia ambao haukutoa usalama wa ziada. PoCX inabadilisha deadline ghafi kwa kutumia Kupinda Muda (Sehemu ya 4.4), kupunguza tofauti na kuhakikisha muda wa bloku unaotabirika. Mara tu deadline iliyopindwa inapopita, mchimbaji anafua bloku kwa kuingiza uthibitisho na kuisaini na ufunguo wa ufuaji unaofanya kazi.

### 4.4 Kupinda Muda

Proof of Capacity inazalisha deadline zilizosambazwa kwa exponential. Baada ya kipindi kifupi—kawaida makumi machache ya sekunde—kila mchimbaji tayari amebainisha uthibitisho wao bora, na muda wowote wa ziada wa kusubiri unachangia tu latency, si usalama.

Kupinda Muda (Time Bending) kunaumba upya usambazaji kwa kutumia mabadiliko ya mzizi wa mchemraba:

`deadline_bended = scale × (raw_quality / base_target)^(1/3)`

Ambapo `scale = block_time / (block_time^(1/3) × Γ(4/3))` na `Γ(4/3) ≈ 0.893`. Usawazishaji wa Gamma unahakikisha kuwa muda wa bloku unaotarajiwa (sekunde 120) unahifadhiwa huku tofauti ikipunguzwa sana. Deadline fupi zinapanuliwa, kuboresha usambazaji wa bloku na usalama wa mtandao. Deadline ndefu zinakandamizwa, kuzuia vipengele vya nje kuchelewisha mnyororo.

![Usambazaji wa Muda wa Bloku](../../blocktime_distributions.svg)

Kupinda Muda kunahifadhi maudhui ya taarifa ya uthibitisho wa msingi. Hakubadilishi ushindani kati ya wachimbaji; kunagawanya upya tu muda wa kusubiri kuzalisha muda wa bloku laini, unaotabirika zaidi. Utekelezaji unatumia aritmetiki ya nukta-imara (muundo wa Q42) na nambari kamili za bit 256 kuhakikisha matokeo ya kubainisha kwenye majukwaa yote.

### 4.5 Urekebishaji wa Ugumu

PoCX inadhibiti uzalishaji wa bloku kwa kutumia lengo la msingi, kipimo cha ugumu cha kinyume. Muda wa bloku unaotarajiwa unalingana na uwiano `quality / base_target`, kwa hivyo kuongeza lengo la msingi kunaharakisha uundaji wa bloku wakati kulipunguza kunapunguza kasi ya mnyororo.

Ugumu unarekebishwa kila bloku kwa kutumia dirisha la kusogea la bloku 24. Muda halisi unahesabiwa kama marekebisho ya mseto: `actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)`, ambapo `quality_adj` ni deadline ghafi ya kila bloku (`quality / base_target`), ili kufidia athari ya Kupinda Muda kwenye muda wa bloku unaoonekana. Urekebishaji huu wa mara kwa mara ni muhimu kwa sababu uwezo wa kuhifadhi unaweza kuongezwa au kuondolewa haraka—tofauti na nguvu ya hash ya Bitcoin, inayobadilika polepole zaidi.

Urekebishaji unafuata vikwazo viwili vya kuongoza: **Taratibu**—muda uliopimwa unawekewa mipaka kati ya nusu na mara mbili ya lengo lake, na mabadiliko kwa kila bloku yamepunguzwa (±20% upeo) ili kuepuka oscillation au udanganyifu; **Uimarishaji**—lengo la msingi haliwezi kuzidi thamani yake ya genesis, kuzuia mtandao kupunguza kamwe ugumu chini ya mawazo ya awali ya usalama.

### 4.6 Uhalali wa Bloku

Bloku katika PoCX ni halali inapotoa uthibitisho unaotokana na kuhifadhi unaothibitishika kulingana na hali ya makubaliano. Wathibitishaji wanahesabu upya kwa uhuru uchaguzi wa scoop, wanapata ubora unaotarajiwa kutoka kwa nonce iliyowasilishwa na metadata ya plot, wanatumia mabadiliko ya Kupinda Muda, na wanathibitisha kuwa mchimbaji alikuwa na haki ya kufua bloku wakati uliotangazwa.

Kwa usahihi, bloku halali inahitaji: deadline imepita tangu bloku ya mzazi; ubora uliowasilishwa unalingana na ubora uliohesabiwa kwa uthibitisho; kiwango cha upanuzi kiko ndani ya mipaka inayokubalika (kiwango cha chini cha mtandao au kiwango kimoja juu yake); sahihi ya uzalishaji inalingana na thamani inayotarajiwa; lengo la msingi linalingana na thamani inayotarajiwa; na sahihi ya bloku inatoka kwa msaini anayefanya kazi. Mahali coinbase inapolipwa si sehemu ya sheria hizi: kwa chaguo-msingi nodi inayofua inalipa tokeo moja kwa msaini anayefanya kazi, na dimbwi linaweza badala yake kubainisha mgawanyo wa malipo ambao salio lake linakwenda kwa msaini anayefanya kazi.

---

## 5. Ugawaji wa Ufuaji

### 5.1 Motisha

Ugawaji wa ufuaji unaruhusu wamiliki wa plot kukasimu mamlaka ya kufua bloku bila kuachia kamwe umiliki wa plot zao. Utaratibu huu unawezesha uchimbaji wa dimbwi na usanidi wa kuhifadhi baridi huku ukihifadhi dhamana za usalama za PoCX.

Katika uchimbaji wa dimbwi, wamiliki wa plot wanaweza kuidhinisha dimbwi kufua bloku kwa niaba yao. Dimbwi linapanga bloku na kusambaza zawadi, lakini kamwe halipati uhifadhi wa plot zenyewe. Uwakilishaji unaweza kubatilishwa mara tu ugawaji unapokuwa hai, na wamiliki wa plot wanabaki huru kuondoka kwenye dimbwi au kubadilisha usanidi bila kuzalisha upya plot.

Ugawaji pia unasaidia utengano safi kati ya funguo baridi na moto. Ufunguo wa kibinafsi unaodhibiti plot unaweza kubaki nje ya mtandao, wakati ufunguo tofauti wa ufuaji—uliohifadhiwa kwenye mashine ya mtandaoni—unazalisha bloku. Kuvunjwa kwa ufunguo wa ufuaji kwa hivyo kunavunja tu mamlaka ya ufuaji, si umiliki. Plot inabaki salama na ugawaji unaweza kubatilishwa, jambo linalokomesha mamlaka ya ufunguo wa ufuaji mara ucheleweshaji wa kubatilisha unapopita.

Ugawaji wa ufuaji kwa hivyo unatoa kubadilika kwa uendeshaji huku ukihifadhi kanuni kwamba udhibiti wa uwezo wa kuhifadhi hauwezi kamwe kuhamishwa kwa waamuzi.

### 5.2 Itifaki ya Ugawaji

Ugawaji unatangazwa kupitia miamala ya OP_RETURN kuepuka ukuaji usio wa lazima wa seti ya UTXO. Miamala ya ugawaji inabainisha anwani ya plot na anwani ya ufuaji iliyoidhinishwa kuzalisha bloku kwa kutumia uwezo wa plot hiyo. Miamala ya kubatilisha ina anwani ya plot pekee. Katika visa vyote viwili, mmiliki wa plot anathibitisha udhibiti kwa kusaini pembejeo ya kutumia ya miamala.

Kila ugawaji unaendelea kupitia mfuatano wa hali zilizofafanuliwa vizuri (UNASSIGNED, ASSIGNING, ASSIGNED, REVOKING, REVOKED). Baada ya miamala ya ugawaji kuthibitishwa, mfumo unaingia katika awamu fupi ya uanzishaji. Ucheleweshaji huu—bloku 30, takriban saa moja—unahakikisha utulivu wakati wa mashindano ya bloku na kuzuia kubadilisha haraka kwa utambulisho wa ufuaji kwa adui. Mara tu kipindi hiki cha uanzishaji kinapomalizika, ugawaji unakuwa hai na unabaki hivyo hadi mmiliki wa plot anapoubatilisha.

Kubatilisha kunaingia katika kipindi kirefu cha ucheleweshaji wa bloku 720, takriban siku moja. Wakati huu, anwani ya awali ya ufuaji inabaki hai. Ucheleweshaji huu mrefu zaidi unatoa utulivu wa uendeshaji kwa madimbwi, kuzuia "kuruka ugawaji" wa kimkakati na kuwapa watoa huduma za miundombinu uhakika wa kutosha kufanya kazi kwa ufanisi. Baada ya ucheleweshaji wa kubatilisha kumalizika, kubatilisha kunakamilika, na mmiliki wa plot yuko huru kuteua ufunguo mpya wa ufuaji.

Hali ya ugawaji inahifadhiwa katika muundo wa tabaka la makubaliano sambamba na seti ya UTXO na inasaidia data ya kutengua kwa kushughulikia salama upangaji upya wa mnyororo.

### 5.3 Sheria za Uthibitishaji

Kwa kila bloku, wathibitishaji wanabainisha msaini anayefanya kazi—anwani ambayo lazima isaini bloku na ambayo kwa chaguo-msingi inapokea zawadi ya coinbase. Msaini huyu anategemea pekee hali ya ugawaji katika urefu wa bloku.

Ikiwa hakuna ugawaji au ugawaji haujamalizisha bado awamu yake ya uanzishaji, mmiliki wa plot anabaki msaini anayefanya kazi. Mara tu ugawaji unapokuwa hai, anwani ya ufuaji iliyogawiwa lazima isaini. Wakati wa kubatilisha, anwani ya ufuaji inaendelea kusaini hadi ucheleweshaji wa kubatilisha umalizike. Tu ndipo mamlaka yanarudishwa kwa mmiliki wa plot.

Wathibitishaji wanatekeleza kuwa sahihi ya bloku inazalishwa na msaini anayefanya kazi na kuwa mabadiliko yote yanafuata ucheleweshaji wa uanzishaji na kubatilisha uliowekwa. Mahali coinbase inapolipwa hapatekelezwi na makubaliano: kwa chaguo-msingi nodi inayofua inalipa tokeo moja kwa msaini anayefanya kazi, na mgawanyo wa hiari wa malipo unaweza kuorodhesha matokeo zaidi, huku salio lolote likienda kwa msaini anayefanya kazi. Mmiliki wa plot pekee anaweza kuunda au kubatilisha ugawaji; funguo za ufuaji haziwezi kurekebisha au kupanua ruhusa zao wenyewe.

Ugawaji wa ufuaji kwa hivyo unaanzisha uwakilishaji unaobadilika bila kuanzisha uaminifu. Umiliki wa uwezo wa msingi daima unabaki kuunganishwa kwa kriptografia na mmiliki wa plot, wakati mamlaka ya ufuaji yanaweza kuwakilishwa, kubadilishwa, au kubatilishwa kadri mahitaji ya uendeshaji yanavyobadilika.

---

## 6. Upanuzi Unaobadilika

Kadri vifaa vinavyobadilika, gharama ya kuhesabu plot inapungua ikilinganishwa na kusoma kazi iliyohesabiwa mapema kutoka kwa diski. Bila hatua za kukabiliana, washambuliaji hatimaye wangeweza kuzalisha uthibitisho wakati wa hitaji haraka kuliko wachimbaji wanaosoma kazi iliyohifadhiwa, kudhoofisha mfano wa usalama wa Proof of Capacity.

Ili kuhifadhi margin ya usalama iliyokusudiwa, PoCX inatekeleza ratiba ya upanuzi: kiwango cha chini cha upanuzi kinachohitajika kwa plot kinaongezeka kwa muda. Kila kiwango cha upanuzi Xn, kama ilivyoelezewa katika Sehemu ya 3.5, kinaingiza proof-of-work zaidi kwa kielelezo ndani ya muundo wa plot, kuhakikisha kuwa wachimbaji wanaendelea kujitolea rasilimali kubwa za kuhifadhi hata kadri hesabu inavyokuwa nafuu.

Ratiba inalingana na motisha za kiuchumi za mtandao, hasa halving za zawadi za bloku. Kadri zawadi kwa bloku inavyopungua, kiwango cha chini kinaongezeka polepole, kuhifadhi usawa kati ya juhudi za uzalishaji wa plot na uwezekano wa uchimbaji:

| Kipindi | Miaka | Halving | Upanuzi wa Chini | Kazi ya Plot (ikilinganishwa na msingi wa POC2) |
|---------|-------|------|---------------------|----------------------------|
| Epoch 0 | 0-4 | 0 | X1 | 2× POC2 |
| Epoch 1 | 4-12 | 1-2 | X2 | 4× POC2 |
| Epoch 2 | 12-28 | 3-6 | X3 | 8× POC2 |
| Epoch 3 | 28-60 | 7-14 | X4 | 16× POC2 |
| Epoch 4 | 60-124 | 15-30 | X5 | 32× POC2 |
| Epoch 5 | 124+ | 31+ | X6 | 64× POC2 |

Safu ya kizidishio imeonyeshwa ikilinganishwa na msingi wa **POC2** usioimarishwa. Kwa kuwa muundo ulioimarishwa wa X1 tayari unajumuisha 2× ya kazi ya POC2, kiwango Xn ni sawa na 2ⁿ × POC2 — sawa na 2^(n-1) × X1, kulingana na ufafanuzi wa kila kiwango katika Sehemu 3.5.

Wachimbaji wanaweza kwa hiari kuandaa plot zinazozidi kiwango cha sasa cha chini kwa kiwango kimoja, kuwaruhusu kupanga mapema na kuepuka maboresho ya mara moja wakati mtandao unapohamia epoch inayofuata. Hatua hii ya hiari haitoi faida ya ziada kulingana na uwezekano wa bloku—inaruhusu tu mpito laini wa uendeshaji.

Bloku zenye uthibitisho chini ya kiwango cha chini cha upanuzi kwa urefu wao, au zaidi ya kiwango kimoja juu yake, zinachukuliwa kuwa batili. Wathibitishaji wanaangalia kiwango cha upanuzi kilichotangazwa katika uthibitisho dhidi ya mahitaji ya sasa ya mtandao wakati wa uthibitishaji wa makubaliano, kuhakikisha kuwa wachimbaji wote wanaoshiriki wanakidhi matarajio ya usalama yanayobadilika.

---

## 7. Usanifu wa Uchimbaji

PoCX inatenganisha operesheni muhimu za makubaliano kutoka kwa kazi zenye rasilimali nyingi za uchimbaji, kuwezesha usalama na ufanisi. Nodi inahifadhi blockchain, inathibitisha bloku, inasimamia mempool, na inafunua kiolesura cha RPC. Wachimbaji wa nje wanashughulikia kuhifadhi plot, kusoma scoop, kuhesabu ubora, na kusimamia deadline. Utengano huu unahifadhi mantiki ya makubaliano kuwa rahisi na inayokaguliwa huku ukuruhusu wachimbaji kuboresha kwa upitishaji wa diski.

### 7.1 Kiolesura cha RPC cha Uchimbaji

Wachimbaji wanaingiliana na nodi kupitia seti ndogo ya wito wa RPC. RPC ya `get_mining_info` inatoa urefu wa sasa wa bloku, sahihi ya uzalishaji, lengo la msingi, ubora lengwa, hash ya ncha ya sasa ya mnyororo, na mipaka inayokubalika ya viwango vya upanuzi wa plot. Kwa kutumia taarifa hii, wachimbaji wanahesabu nonce wagombea. RPC ya `submit_nonce` inaruhusu wachimbaji kuwasilisha suluhisho lililopendekezwa, ikiwa ni pamoja na kitambulisho cha akaunti, mbegu ya plot, nonce, na kiwango cha upanuzi. Nodi inatathmini uwasilishaji na kujibu na ubora uliohesabiwa na deadline iliyopindwa muda ikiwa uthibitisho ni halali.

### 7.2 Kipangaji cha Ufuaji

Nodi inahifadhi kipangaji cha ufuaji, kinachofuatilia uwasilishaji unaoingia na kuhifadhi suluhisho bora pekee kwa ncha ya sasa ya mnyororo. Nonce zilizowasilishwa zinapangwa kwa ulinzi uliojengwa ndani dhidi ya mafuriko ya uwasilishaji au mashambulizi ya kukataa huduma. Kipangaji kinasubiri hadi deadline iliyohesabiwa ipite au suluhisho bora zaidi lifike, wakati huo kinapanga bloku, kuisaini kwa kutumia ufunguo wa ufuaji unaofanya kazi, na kuichapisha kwenye mtandao.

### 7.3 Ufuaji wa Kujilinda

Ili kuzuia mashambulizi ya wakati au motisha za kudanganya saa, PoCX inatekeleza ufuaji wa kujilinda. Ikiwa bloku inayoshindana iliyojengwa juu ya mzazi yuleyule inafika, kipangaji kinalinganisha suluhisho la ndani na bloku mpya. Ikiwa ubora wa ndani ni bora, nodi inafua mara moja badala ya kusubiri deadline ya awali. Hii inahakikisha kuwa wachimbaji hawawezi kupata faida tu kwa kurekebisha saa za ndani; suluhisho bora daima linashinda, kuhifadhi haki na usalama wa mtandao.

---

## 8. Uchambuzi wa Usalama

### 8.1 Mfano wa Vitisho

PoCX inaunda mfano wa adui wenye uwezo mkubwa lakini wenye mipaka. Washambuliaji wanaweza kujaribu kusumbua mtandao na miamala batili, bloku zenye muundo mbaya, au uthibitisho ulioundwa kujaribu njia za uthibitishaji. Wanaweza kudanganya saa zao za ndani kwa uhuru na wanaweza kujaribu kutumia visa vya makali katika tabia ya makubaliano kama vile kushughulikia timestamp, mienendo ya urekebishaji wa ugumu, au sheria za upangaji upya. Adui pia wanatarajiwa kuchunguza fursa za kuandika upya historia kupitia fork za mnyororo zinazolengwa.

Mfano unachukulia kuwa hakuna chama kimoja kinachoudhibiti wingi wa uwezo wa jumla wa kuhifadhi wa mtandao. Kama ilivyo na utaratibu wowote wa makubaliano unaotegemea rasilimali, mshambuliaji wa uwezo wa 51% anaweza kupanga upya mnyororo peke yake; mapungufu haya ya msingi si mahususi kwa PoCX. PoCX pia inachukulia kuwa washambuliaji hawawezi kuhesabu data ya plot haraka kuliko wachimbaji waaminifu wanavyoweza kuisoma kutoka kwa diski. Ratiba ya upanuzi (Sehemu ya 6) inahakikisha kuwa pengo la hesabu linalohitajika kwa usalama linaongezeka kwa muda kadri vifaa vinavyoboreshwa.

Sehemu zinazofuata zinachunguza kila darasa kuu la shambulio kwa undani na zinaelezea hatua za kukabiliana zilizojengwa katika PoCX.

### 8.2 Mashambulizi ya Uwezo

Kama ilivyo katika PoW, mshambuliaji mwenye uwezo wa wingi anaweza kuandika upya historia (shambulio la 51%). Kufanikisha hili kunahitaji kupata alama ya kimwili ya kuhifadhi kubwa kuliko mtandao mwaminifu—jambo la gharama kubwa na linalouhitaji mpangilio mkubwa. Mara tu vifaa vinapopatikana, gharama za uendeshaji ni ndogo, lakini uwekezaji wa awali unaunda motisha kali ya kiuchumi ya kuishi kwa uaminifu: kudhoofisha mnyororo kungeharibu thamani ya msingi wa mali wa mshambuliaji mwenyewe.

PoC pia inaepuka suala la nothing-at-stake linalohusishwa na PoS. Ingawa wachimbaji wanaweza kuchunguza plot dhidi ya fork nyingi zinazoshindana, kila uchunguzi unatumia muda halisi—kawaida makumi ya sekunde kwa kila mnyororo. Na muda wa bloku wa sekunde 120, hii kwa asili inapunguza uchimbaji wa fork nyingi, na kujaribu kuchimba fork nyingi kwa wakati mmoja kunadhoofisha utendaji kwa zote. Kuchimba fork kwa hivyo si bila gharama; kunakuwa na mipaka ya I/O.

Hata kama vifaa vya baadaye vinaruhusu uchunguzi wa plot karibu papo hapo (k.m., SSD za kasi kubwa), mshambuliaji bado angekabiliwa na mahitaji makubwa ya rasilimali za kimwili kudhibiti wingi wa uwezo wa mtandao, na kufanya shambulio la mtindo wa 51% kuwa la gharama kubwa na changamoto kwa mpangilio.

Hatimaye, mashambulizi ya uwezo ni magumu zaidi kukodisha kuliko mashambulizi ya nguvu ya hash. Hesabu za GPU zinaweza kupatikana kwa mahitaji na kuelekeza kwa mnyororo wowote wa PoW mara moja. Kinyume chake, PoC inahitaji vifaa vya kimwili, uzalishaji wa plot unaochukua muda, na operesheni zinazoendelea za I/O. Vikwazo hivi vinafanya mashambulizi ya muda mfupi, ya fursa kuwa na uwezekano mdogo zaidi.

### 8.3 Mashambulizi ya Wakati

Wakati una jukumu muhimu zaidi katika Proof of Capacity kuliko katika Proof of Work. Katika PoW, timestamp zinaathiri hasa urekebishaji wa ugumu; katika PoC, zinabainisha kama deadline ya mchimbaji imepita na hivyo kama bloku ina haki ya kufuliwa. Deadline zinahesabiwa kulingana na timestamp ya bloku ya mzazi, lakini saa ya ndani ya nodi inatumika kuhukumu kama bloku inayoingia iko mbali sana katika wakati ujao. Kwa sababu hii PoCX inatekeleza uvumilivu mdogo wa timestamp: timestamp ya bloku haiwezi kuwa zaidi ya sekunde 15 mbele ya saa ya ndani ya nodi inayothibitisha (ikilinganishwa na dirisha la masaa 2 la Bitcoin). Kikomo hiki kinakata pande zote mbili: bloku kutoka kwa mchimbaji ambaye saa yake inakwenda haraka zinakataliwa, na nodi ambayo saa yake inakwenda polepole inakataa bloku halali zinazoingia.

Kwa hivyo nodi zinapaswa kusawazisha saa zao kwa kutumia NTP au chanzo sawa cha wakati. PoCX kwa makusudi inaepuka kutegemea vyanzo vya wakati vya ndani ya mtandao ili kuzuia washambuliaji kudanganya wakati unaofahamika wa mtandao. Nodi zinafuatilia mwelekeo wao wenyewe na kutoa onyo ikiwa saa ya ndani inatofautiana kwa zaidi ya sekunde 10 na wastani wa kati (median) wa saa za wenzao wa mtandao; ulinganisho huu ni wa ushauri tu na kamwe haurekebishi wakati unaotumika kwa uthibitishaji.

Kuharakisha saa—kuendesha saa ya ndani ya haraka ili kufua mapema kidogo—kunatoa faida ndogo tu. Ndani ya uvumilivu unaoruhusiwa, ufuaji wa kujilinda (Sehemu ya 7.3) unahakikisha kuwa mchimbaji mwenye suluhisho bora atachapisha mara moja akiona bloku duni ya mapema. Saa ya haraka inasaidia tu mchimbaji kuchapisha suluhisho linaloshinda tayari sekunde chache mapema; haiwezi kubadilisha uthibitisho duni kuwa wa kushinda.

Jaribio la kudanganya ugumu kupitia timestamp linakuwa na mipaka kwa kofia ya urekebishaji wa ±20% kwa kila bloku na dirisha la kusogea la bloku 24, kuzuia wachimbaji kuathiri kwa maana ugumu kupitia michezo ya wakati ya muda mfupi.

### 8.4 Mashambulizi ya Ubadilishaji wa Wakati-Kumbukumbu

Ubadilishaji wa wakati-kumbukumbu unajaribu kupunguza mahitaji ya kuhifadhi kwa kuhesabu upya sehemu za plot wakati wa hitaji. Mifumo ya awali ya Proof of Capacity ilikuwa na udhaifu kwa mashambulizi kama hayo, hasa kasoro ya usawa wa scoop wa POC1 na shambulio la ukandamizaji wa XOR-transpose wa POC2 (Sehemu ya 2.4). Yote mawili yalitumia usawa usio sawa katika jinsi ilivyokuwa ghali kuzalisha upya sehemu fulani za data ya plot, kuruhusu adui kupunguza kuhifadhi huku wakilipa adhabu ndogo ya hesabu. Miundo iliyo nje ya familia ya PoC ina udhaifu sawa wa ubadilishaji wa wakati-kumbukumbu; muundo wa plot wa Chia, kwa mfano, unaweza kupunguzwa kwa zaidi ya mara 4.

PoCX inaondoa uso huu wa shambulio kabisa kupitia ujenzi wake wa nonce na muundo wa warp. Ndani ya kila nonce, hatua ya mwisho ya usambazaji inahesabu hash ya bafa iliyohesabiwa kikamilifu na ku-XOR matokeo kwa byte zote, kuhakikisha kuwa kila sehemu ya bafa inategemea kila sehemu nyingine na haiwezi kufupishwa. Baadaye, uchanganyaji (shuffle) wa POC2 unabadilishana nusu za chini na juu za kila scoop, kusawazisha gharama ya hesabu ya kurejesha scoop yoyote.

PoCX zaidi inaondoa shambulio la ukandamizaji wa XOR–transpose wa POC2 kwa kupata muundo wake ulioimarishwa wa X1, ambapo kila scoop ni XOR ya nafasi ya moja kwa moja na nafasi ya transposed kwa warp zilizounganishwa; hii inaunganisha kila scoop na safu nzima na safu wima nzima ya data ya msingi ya X0, kufanya ujenzi upya uhitaji nonce elfu kadhaa kamili na hivyo kuondoa kabisa ubadilishaji usio sawa wa wakati-kumbukumbu.

Kwa sababu hiyo, kuhifadhi plot kamili ni mkakati pekee unaowezekana kwa hesabu kwa wachimbaji. Hakuna njia fupi inayojulikana—iwe ni uzalishaji wa plot wa sehemu, uzalishaji upya wa kuchagua, ukandamizaji wa muundo, au njia za mseto za hesabu-kuhifadhi—inayotoa faida ya maana. PoCX inahakikisha kuwa uchimbaji unabaki kutegemea kabisa kuhifadhi na kuwa uwezo unaonyesha ahadi halisi, ya kimwili.

### 8.5 Mashambulizi ya Ugawaji

PoCX inatumia mashine ya hali ya kubainisha kusimamia ugawaji wote wa plot-kwa-mfuaji. Kila ugawaji unaendelea kupitia hali zilizofafanuliwa vizuri—UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED—na ucheleweshaji wa uanzishaji na kubatilisha uliotekelezwa. Hii inahakikisha kuwa mchimbaji hawezi kubadilisha mara moja ugawaji kudanganya mfumo au kubadilisha haraka mamlaka ya ufuaji.

Kwa sababu mabadiliko yote yanahitaji uthibitisho wa kriptografia—hasa, sahihi za mmiliki wa plot zinazothibitishika dhidi ya pembejeo ya UTXO—mtandao unaweza kuamini uhalali wa kila ugawaji. Jaribio la kupita mashine ya hali au kutengeneza ugawaji zinakataliwa moja kwa moja wakati wa uthibitishaji wa makubaliano. Mashambulizi ya kurudia pia yanazuiwa na ulinzi wa kawaida wa kurudia miamala wa mtindo wa Bitcoin, kuhakikisha kuwa kila hatua ya ugawaji imeunganishwa kipekee na pembejeo halali, isiyotumika.

Mchanganyiko wa usimamizi wa mashine ya hali, ucheleweshaji uliotekelezwa, na uthibitisho wa kriptografia unafanya udanganyifu unaotegemea ugawaji kuwa hauwezekani kivitendo: wachimbaji hawawezi kuteka ugawaji, kufanya ugawaji upya wa haraka wakati wa mashindano ya bloku, au kupita ratiba za kubatilisha.

### 8.6 Usalama wa Sahihi

Sahihi za bloku katika PoCX zinatumika kama kiungo muhimu kati ya uthibitisho na ufunguo wa ufuaji unaofanya kazi, kuhakikisha kuwa wachimbaji walioidhinishwa pekee wanaweza kuzalisha bloku halali.

Ili kuzuia mashambulizi ya kubadilika, sahihi haziingizwi katika hesabu ya hash ya bloku. Hii inaondoa hatari za sahihi zinazoweza kubadilika ambazo zingeweza kudhoofisha uthibitishaji au kuruhusu mashambulizi ya kubadilisha bloku.

Ili kupunguza njia za kukataa huduma, ukubwa wa sahihi na wa ufunguo wa umma umewekwa—byte 65 kwa sahihi zilizoshupazwa na byte 33 kwa funguo za umma zilizokandamizwa—kuzuia washambuliaji kuvimbisha bloku ili kusababisha uchovu wa rasilimali au kupunguza usambazaji wa mtandao.

---

## 9. Utekelezaji

PoCX imetekelezwa kama ugani wa moduli kwa Bitcoin Core, na msimbo wote husika umehifadhiwa ndani ya saraka yake maalum na kuanzishwa kupitia bendera ya kipengele. Muundo huu unahifadhi uadilifu wa msimbo wa asili, kuruhusu PoCX kuwezeshwa au kuzimwa kwa usafi, ambayo inarahisisha upimaji, ukaguzi, na kubaki kulingana na mabadiliko ya juu.

Ujumuishaji unagusa tu maeneo muhimu yanayohitajika kusaidia Proof of Capacity. Kichwa cha bloku kimepanuliwa kujumuisha sehemu mahususi za PoCX, na uthibitishaji wa makubaliano umerekebishwa kusindika uthibitisho unaotegemea kuhifadhi pamoja na ukaguzi wa kawaida wa Bitcoin. Mfumo wa ufuaji, unaohusika na kusimamia deadline, kupanga ratiba, na uwasilishaji wa wachimbaji, umehifadhiwa kikamilifu ndani ya moduli za PoCX, wakati ugani wa RPC unafunua kazi za uchimbaji na ugawaji kwa wateja wa nje. Kwa watumiaji, kiolesura cha pochi kimeboreshwa kusimamia ugawaji kupitia miamala ya OP_RETURN, kuwezesha mwingiliano laini na vipengele vipya vya makubaliano.

Operesheni zote muhimu za makubaliano zimetekelezwa katika C++ ya kubainisha bila utegemezi wa nje, kuhakikisha uthabiti wa jukwaa. Shabal256 inatumika kwa kuhesabu hash, wakati Kupinda Muda na hesabu ya ubora zinategemea aritmetiki ya nukta-imara na operesheni za bit 256. Operesheni za kriptografia kama uthibitishaji wa sahihi zinatumia maktaba iliyopo ya secp256k1 ya Bitcoin Core.

Kwa kutenga kazi ya PoCX kwa njia hii, utekelezaji unabaki unaokaguliwa, unaohifadhiwa, na wenye utangamano kamili na maendeleo yanayoendelea ya Bitcoin Core, kuonyesha kuwa utaratibu mpya kabisa wa makubaliano unaotegemea kuhifadhi unaweza kuishi pamoja na codebase ya proof-of-work iliyokomaa bila kusumbua uadilifu au utumiaji wake.

---

## 10. Vigezo vya Mtandao

PoCX inajengwa juu ya miundombinu ya mtandao ya Bitcoin na kutumia tena mfumo wake wa vigezo vya mnyororo. Kusaidia uchimbaji unaotegemea uwezo, muda wa bloku, usimamizi wa ugawaji, na upanuzi wa plot, vigezo kadhaa vimepanuliwa au kubadilishwa. Hii inajumuisha lengo la muda wa bloku, ruzuku ya awali, ratiba ya halving, ucheleweshaji wa uanzishaji na wa kubatilisha ugawaji, pamoja na vitambulisho vya mtandao kama byte za uchawi, milango, na viambishi vya Bech32. Mazingira ya regtest zaidi yanarekebisha vigezo hivi kuwezesha marudio ya haraka na upimaji wa uwezo mdogo.

Jedwali zilizo hapa chini zinaonyesha muhtasari wa mipangilio ya mainnet, testnet, na regtest inayotokana, zikionyesha jinsi PoCX inavyozoea vigezo vya msingi vya Bitcoin kwa mfano wa makubaliano unaotegemea kuhifadhi.

### 10.1 Mainnet

| Kigezo | Thamani |
|--------|---------|
| Byte za uchawi | `0xa7 0x3c 0x91 0x5e` |
| Mlango wa kawaida | 8338 |
| Bech32 HRP | `pocx` |
| Lengo la muda wa bloku | sekunde 120 |
| Ruzuku ya awali | BTCX 10 |
| Kipindi cha halving | bloku 1050000 (~miaka 4) |
| Ugavi wa jumla | ~milioni 21 BTCX |
| Uanzishaji wa ugawaji | bloku 30 |
| Kubatilisha ugawaji | bloku 720 |
| Dirisha la kusogea | bloku 24 |

### 10.2 Testnet

| Kigezo | Thamani |
|--------|---------|
| Byte za uchawi | `0x6d 0xf2 0x48 0xb4` |
| Mlango wa kawaida | 18338 |
| Bech32 HRP | `tpocx` |
| Lengo la muda wa bloku | sekunde 120 |
| Vigezo vingine | Sawa na mainnet |

### 10.3 Regtest

| Kigezo | Thamani |
|--------|---------|
| Byte za uchawi | `0xfa 0xbf 0xb5 0xda` |
| Mlango wa kawaida | 18444 |
| Bech32 HRP | `rpocx` |
| Lengo la muda wa bloku | sekunde 120 |
| Kipindi cha halving | bloku 500 |
| Uanzishaji wa ugawaji | bloku 4 |
| Kubatilisha ugawaji | bloku 8 |
| Hali ya uwezo mdogo | Imewezeshwa (~16 MiB plot, nonce 64) |

---

## 11. Kazi Zinazohusiana

Kwa miaka mingi, miradi kadhaa ya blockchain na makubaliano imechunguza mifumo ya uchimbaji inayotegemea kuhifadhi au ya mseto. PoCX inajengwa juu ya urithi huu huku ikianzisha maboresho katika usalama, ufanisi, na utangamano.

**Burstcoin / Signum.** Burstcoin ilianzisha mfumo wa kwanza wa Proof-of-Capacity (PoC) wa vitendo mwaka 2014, ikifafanua dhana za msingi kama plot, nonce, scoop, na uchimbaji unaotegemea deadline. Mrithi wake Signum (Burstcoin iliyopewa jina jipya) ulipanua mfumo wa ikolojia na hatimaye ulibadilika kuwa kinachojulikana kama Proof-of-Commitment (PoC+), kuchanganya ahadi ya kuhifadhi na staking ya hiari kuathiri uwezo wa ufanisi. PoCX inarithi msingi wa uchimbaji unaotegemea kuhifadhi kutoka kwa miradi hii, lakini inapotoka sana kupitia muundo wa plot ulioimarishwa (usimbaji wa XOR-transpose), upanuzi wa kazi ya plot unaobadilika, usawazishaji wa deadline ("Kupinda Muda"), na mfumo wa ugawaji unaobadilika—yote huku ukiangika katika codebase ya Bitcoin Core badala ya codebase inayojitegemea.

**Chia.** Chia inatekeleza Proof of Space and Time, kuchanganya uthibitisho wa kuhifadhi unaotegemea diski na sehemu ya wakati inayotekelezwa kupitia Verifiable Delay Functions (VDF). Muundo wake unashughulikia wasiwasi fulani kuhusu matumizi tena ya uthibitisho na uzalishaji wa changamoto mpya, tofauti na PoC ya kawaida. PoCX haipitishi mfano huo wa uthibitisho uliounganishwa na wakati; badala yake, inahifadhi makubaliano yanayotegemea kuhifadhi na muda unaotabirika, ulioimarishwa kwa utangamano wa muda mrefu na uchumi wa UTXO na zana zinazotokana na Bitcoin.

**Spacemesh.** Spacemesh inapendekeza mpango wa Proof-of-Space-Time (PoST) ukitumia topology ya mtandao wa DAG (mesh). Katika mfano huu, washiriki lazima wathibitishe mara kwa mara kuwa kuhifadhi kulikowekwa kunabaki bila kubadilika kwa muda, badala ya kutegemea seti moja ya data iliyohesabiwa mapema. PoCX, kinyume chake, inathibitisha ahadi ya kuhifadhi wakati wa bloku pekee—kwa muundo wa plot ulioimarishwa na uthibitishaji mkali wa uthibitisho—kuepuka gharama ya ziada ya uthibitisho wa kuhifadhi unaoendelea huku ukihifadhi ufanisi na kutokuwa na uwekaji mkuu.

---

## 12. Hitimisho

Bitcoin-PoCX inaonyesha kuwa makubaliano ya ufanisi wa nishati yanaweza kujumuishwa katika Bitcoin Core huku yakihifadhi sifa za usalama na mfano wa kiuchumi wa Bitcoin. Michango muhimu inajumuisha usimbaji wa XOR-transpose (unaolazimisha washambuliaji kuhesabu nonce 4096 kwa kila utafutaji, kuondoa shambulio la ukandamizaji), algorithm ya Kupinda Muda (mabadiliko ya usambazaji yanapunguza tofauti ya muda wa bloku), mfumo wa ugawaji wa ufuaji (uwakilishaji unaotegemea OP_RETURN unawezesha uchimbaji wa dimbwi bila uhifadhi wa fedha), upanuzi unaobadilika (ulioratibiwa na halving kudumisha margin za usalama), na ujumuishaji mdogo (msimbo uliowekwa alama za vipengele umetenga katika saraka maalum).

Mfumo umekuwa ukifanya kazi kwenye mainnet tangu 3 Mei 2026. Nguvu ya uchimbaji inatokana na uwezo wa kuhifadhi badala ya kiwango cha hash, kupunguza matumizi ya nishati kwa viwango kadhaa vya ukubwa huku ukihifadhi mfano wa kiuchumi uliothibitishwa wa Bitcoin.

---

## Marejeleo

Bitcoin Core. *Bitcoin Core Repository.* https://github.com/bitcoin/bitcoin

Burstcoin. *Proof of Capacity Technical Documentation.* 2014.

NIST. *SHA-3 Competition: Shabal.* 2008.

Cohen, B., Pietrzak, K. *The Chia Network Blockchain.* 2019.

Spacemesh. *Spacemesh Protocol Documentation.* 2021.

PoC Consortium. *PoCX Framework.* https://github.com/PoC-Consortium/pocx

PoC Consortium. *Bitcoin-PoCX Integration.* https://github.com/PoC-Consortium/bitcoin-pocx

---

## Historia ya Mabadiliko

### Toleo 2.1 (Desemba 2026)

**Sharti lililolegezwa: mahali coinbase inapolipwa.** Toleo 2.0 lilieleza kuwa bloku halali lazima ilipe coinbase yake kwa anwani ya msaini anayefanya kazi. Sharti hili liliondolewa kabla ya uzinduzi wa mainnet: toleo la mainnet v30.2 (3 Mei 2026) halina sharti hilo, kwa hivyo halijawahi kuwa sheria ya makubaliano kwenye mainnet. Msaini anayefanya kazi bado lazima asaini bloku, lakini anaweza kuamua zawadi iende wapi: kwa chaguo-msingi nodi inayofua inalipa tokeo moja kwa msaini anayefanya kazi, na tangu v30.2.2 (12 Juni 2026) dimbwi linaweza kubainisha mgawanyo wa malipo ambao salio lake linakwenda kwa msaini anayefanya kazi. Hii inaruhusu dimbwi kuwalipa washiriki wake moja kwa moja katika coinbase. Sehemu za 4.6 na 5.3 zimebadilishwa ipasavyo.

**Masahihisho.** Kauli zifuatazo zimefanywa kuwa sahihi zaidi ili zilingane na utekelezaji; itifaki yenyewe haijabadilika:

- Muhtasari na Sehemu ya 1: Bitcoin-PoCX ni mnyororo tofauti wenye bloku yake ya mwanzo, uliojengwa juu ya fork ya programu ya Bitcoin Core.
- Sehemu ya 2.2: fahirisi ya scoop inachaguliwa kutoka sahihi ya uzalishaji ya bloku yenyewe na urefu wake.
- Sehemu za 4.2 na 4.3: sahihi ya uzalishaji inatokana na sahihi ya uzalishaji na akaunti ya plot ya bloku iliyotangulia, bila kutegemea ugawaji wowote wa ufuaji.
- Sehemu ya 4.5: muda uliopimwa unaotumika kwa urekebishaji wa ugumu unawekewa mipaka kati ya nusu na mara mbili ya lengo lake; `quality_adj` imefafanuliwa.
- Sehemu za 4.6 na 6: kiwango cha upanuzi kinachokubalika ni kiwango cha chini cha mtandao au kiwango kimoja juu yake.
- Sehemu ya 5.1: kubatilisha kunakomesha mamlaka ya ufunguo wa ufuaji mara ucheleweshaji wa kubatilisha unapopita, si mara moja; ugawaji unaweza kubatilishwa mara tu unapokuwa hai.
- Sehemu ya 7.1: `get_mining_info` inaripoti ubora lengwa na hash ya ncha ya sasa ya mnyororo; `submit_nonce` inapokea kitambulisho cha akaunti, mbegu ya plot, nonce na kiwango cha upanuzi, na inarudisha ubora uliohesabiwa na deadline iliyopindwa muda.
- Sehemu ya 7.2: kipangaji kinahifadhi suluhisho bora kwa ncha ya sasa ya mnyororo.
- Sehemu ya 7.3: ufuaji wa kujilinda unasababishwa na bloku inayoshindana iliyojengwa juu ya mzazi yuleyule.
- Sehemu ya 8.3: timestamp ya bloku haiwezi kuwa zaidi ya sekunde 15 mbele ya saa ya nodi inayothibitisha; hakuna kikomo tofauti kuelekea wakati uliopita zaidi ya timestamp ya mzazi. Onyo la saa linalinganisha saa ya ndani na wastani wa kati (median) wa saa za wenzao na ni la ushauri tu.
- Sehemu ya 8.4: kauli kuhusu miundo ya plot iliyo nje ya familia ya PoC imeandikwa kwa uangalifu zaidi.
- Sehemu ya 10: ni mazingira ya regtest pekee yanayorekebisha vigezo kwa marudio ya haraka.

### Toleo 2.0 (Desemba 2025)

Uchapishaji wa awali, kama rasimu. Hali ya mainnet iliongezwa baada ya uzinduzi wa 3 Mei 2026.

---

- **Leseni**: MIT
- **Shirika**: Proof of Capacity Consortium
- **Hali**: Mainnet Inafanya Kazi (tangu 3 Mei 2026)
