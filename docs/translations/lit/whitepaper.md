# Bitcoin-PoCX: energiją taupantis konsensusas, skirtas Bitcoin Core

- **Versija**: 2.1
- **Data**: 2026 m. gruodis
- **Organizacija**: Proof of Capacity Consortium

---

## Santrauka

Bitcoin Proof-of-Work (PoW) konsensusas užtikrina tvirtą saugumą, tačiau dėl nuolatinio maišos skaičiavimo realiuoju laiku sunaudoja daug energijos. Pristatome Bitcoin-PoCX - naują grandinę, sukurtą Bitcoin Core atšakos pagrindu, kurioje PoW pakeičiamas Proof of Capacity (PoC): kasėjai plotų kūrimo metu iš anksto apskaičiuoja didelius maišų rinkinius ir išsaugo juos diske, o vėliau kasa atlikdami lengvas paieškas vietoj nuolatinio maišymo. Perkeldamas skaičiavimus iš kasimo fazės į vienkartinę plotų kūrimo fazę, Bitcoin-PoCX drastiškai sumažina energijos sąnaudas ir leidžia kasti įprasta aparatine įranga - taip sumažinamas dalyvavimo slenkstis ir sušvelninamas centralizacijos spaudimas, būdingas ASIC dominuojamam PoW, kartu išsaugant Bitcoin saugumo prielaidas ir ekonominę elgseną.

Mūsų įgyvendinimas pristato kelias esmines naujoves:
(1) Sustiprintą ploto formatą, kuris pašalina visas žinomas laiko-atminties kompromiso atakas esamose PoC sistemose ir užtikrina, kad efektyvi kasimo galia išliktų griežtai proporcinga skirtai saugyklos talpai;
(2) Laiko lenkimo (Time Bending) algoritmą, kuris terminų pasiskirstymą transformuoja iš eksponentinio į Weibull (formos parametras k=3) ir taip sumažina bloko laiko dispersiją nekeisdamas vidurkio;
(3) OP_RETURN pagrįstą kalimo priskyrimo mechanizmą, įgalinantį baseinų kasimą neperduodant turto saugojimo; ir
(4) Dinaminį mastelio keitimą, kuris plotų generavimo sudėtingumą didina derindamas su pusėjimo grafiku, kad tobulėjant aparatinei įrangai būtų išlaikytos ilgalaikės saugumo ribos.

Bitcoin-PoCX išlaiko Bitcoin Core architektūrą, nes pakeitimai minimalūs ir pažymėti funkcijos vėliavėle, o PoC logika izoliuota nuo esamo konsensuso kodo. Sistema išsaugo Bitcoin pinigų politiką: tikslinis bloko intervalas yra 120 sekundžių, o bloko subsidija pakoreguota iki 10 BTCX. Sumažinta subsidija kompensuoja penkis kartus didesnį blokų dažnį, todėl ilgalaikis emisijos tempas atitinka pradinį Bitcoin grafiką ir išlaikoma ~21 milijono maksimali pasiūla.

---

## 1. Įvadas

### 1.1 Motyvacija

Bitcoin Proof-of-Work (PoW) konsensusas per daugiau nei dešimtmetį įrodė savo saugumą, tačiau už didelę kainą: kasėjai turi nuolat eikvoti skaičiavimo išteklius, todėl energijos sąnaudos yra didelės. Be efektyvumo klausimų, yra ir platesnė motyvacija: ištirti alternatyvius konsensuso mechanizmus, kurie išlaiko saugumą ir kartu sumažina dalyvavimo slenkstį. PoC leidžia efektyviai kasti praktiškai kiekvienam, turinčiam įprastą saugojimo įrangą, ir taip sumažina centralizacijos spaudimą, matomą ASIC dominuojamame PoW kasime.

Proof of Capacity (PoC) tai pasiekia kasimo galią kildindamas iš skirtos saugyklos, o ne iš nuolatinių skaičiavimų. Kasėjai vienkartinės plotų kūrimo fazės metu iš anksto apskaičiuoja didelius maišų rinkinius ir išsaugo juos diske kaip plotus. Tada kasimą sudaro lengvos paieškos, todėl energijos naudojimas drastiškai sumažėja, o ištekliais pagrįsto konsensuso saugumo prielaidos išlieka.

### 1.2 Integracija su Bitcoin Core

Bitcoin-PoCX integruoja PoC konsensusą į Bitcoin Core programinę įrangą, užuot kūręs naują mazgo įgyvendinimą. Tai atskira grandinė su savo pradiniu bloku. Toks požiūris išnaudoja patikrintą Bitcoin Core saugumą, brandų tinklo steką ir plačiai naudojamus įrankius, o pakeitimai lieka minimalūs ir pažymėti funkcijos vėliavėle. PoC logika izoliuota nuo esamo konsensuso kodo, todėl pagrindinis funkcionalumas - blokų validacija, piniginės operacijos, transakcijų formatai - iš esmės lieka nepakitęs.

### 1.3 Projektavimo tikslai

**Saugumas**: Išlaikyti Bitcoin lygiavertį tvirtumą; atakoms reikia daugumos saugyklos talpos.

**Efektyvumas**: Sumažinti nuolatinę skaičiavimo apkrovą iki disko I/O lygio.

**Prieinamumas**: Leisti kasti įprasta aparatine įranga ir taip sumažinti dalyvavimo barjerus.

**Minimali integracija**: Įdiegti PoC konsensusą su kuo mažesne pakeitimų apimtimi.

---

## 2. Pagrindai: Proof of Capacity

### 2.1 Istorija

Proof of Capacity (PoC) 2014 m. pristatė Burstcoin kaip energiją taupančią Proof-of-Work (PoW) alternatyvą. Burstcoin parodė, kad kasimo galią galima kildinti iš skirtos saugyklos, o ne iš nuolatinio maišymo realiuoju laiku: kasėjai vieną kartą iš anksto apskaičiuodavo didelius duomenų rinkinius („plotus“), o tada kasdavo skaitydami mažas, fiksuotas jų dalis.

Ankstyvieji PoC įgyvendinimai įrodė, kad koncepcija gyvybinga, tačiau taip pat atskleidė, kad ploto formatas ir kriptografinė struktūra yra kritiškai svarbūs saugumui. Keli laiko-atminties kompromisai leido užpuolikams efektyviai kasti su mažesne saugykla nei sąžiningiems dalyviams. Tai parodė, kad PoC saugumas priklauso nuo ploto dizaino, o ne vien nuo to, kad saugykla naudojama kaip išteklius.

Burstcoin palikimas įtvirtino PoC kaip praktišką konsensuso mechanizmą ir padėjo pagrindą, ant kurio statomas PoCX.

### 2.2 Pagrindinės sąvokos

PoC kasimas remiasi dideliais, iš anksto apskaičiuotais ploto failais, saugomais diske. Šiuose plotuose yra „užšaldyti skaičiavimai“: brangus maišymas atliekamas vieną kartą ploto kūrimo metu, o kasimą tada sudaro lengvi disko skaitymai ir paprastas tikrinimas. Pagrindiniai elementai:

**Nonce:**
Bazinis ploto duomenų vienetas. Kiekviename nonce yra 4096 scoop (iš viso 256 KiB), sugeneruotų per Shabal256 iš kasėjo adreso ir nonce indekso.

**Scoop:**
64 baitų segmentas nonce viduje. Kiekvienam blokui tinklas deterministiškai parenka scoop indeksą (0–4095) pagal bloko generavimo parašą ir aukštį. Iš kiekvieno nonce reikia perskaityti tik šį scoop.

**Generavimo parašas:**
256 bitų reikšmė, išvesta iš ankstesnio bloko. Ji suteikia entropiją scoop parinkimui ir neleidžia kasėjams numatyti būsimų scoop indeksų.

**Warp:**
Struktūrinė 4096 nonce grupė (1 GiB). Warp yra svarbus vienetas suspaudimui atspariuose ploto formatuose.

### 2.3 Kasimo procesas ir kokybės konvejeris

PoC kasimą sudaro vienkartinis plotų kūrimo žingsnis ir lengva kiekvieno bloko procedūra:

**Vienkartinis paruošimas:**
- Ploto generavimas: apskaičiuoti nonce per Shabal256 ir įrašyti juos į diską.

**Kasimas kiekvienam blokui:**
- Scoop parinkimas: nustatyti scoop indeksą iš generavimo parašo.
- Ploto nuskaitymas: perskaityti tą scoop iš visų kasėjo plotų nonce.

**Kokybės konvejeris:**
- Neapdorota kokybė: kiekvieną scoop sumaišyti su generavimo parašu naudojant Shabal256Lite, kad būtų gauta 64 bitų kokybės reikšmė (mažesnė yra geresnė).
- Terminas: kokybę paversti terminu naudojant bazinį tikslą (pagal sudėtingumą koreguojamą parametrą, užtikrinantį, kad tinklas pasiektų tikslinį bloko intervalą): `deadline = quality / base_target`
- Lenktas terminas: pritaikyti laiko lenkimo transformaciją, kad sumažėtų dispersija ir būtų išsaugotas tikėtinas bloko laikas.

**Bloko kalimas:**
Kasėjas, turintis trumpiausią (lenktą) terminą, nukala kitą bloką, kai tas laikas praeina.

Kitaip nei PoW, beveik visi skaičiavimai atliekami plotų kūrimo metu; aktyvų kasimą daugiausia riboja diskas, ir jis sunaudoja labai mažai energijos.

### 2.4 Žinomi ankstesnių sistemų pažeidžiamumai

**POC1 pasiskirstymo trūkumas:**
Pradinis Burstcoin POC1 formatas turėjo struktūrinį šališkumą: mažų indeksų scoop buvo gerokai pigiau perskaičiuoti realiuoju laiku nei didelių indeksų scoop. Dėl to atsirado netolygus laiko-atminties kompromisas, leidęs užpuolikams sumažinti tiems scoop reikalingą saugyklą ir sugriovęs prielaidą, kad visi iš anksto apskaičiuoti duomenys yra vienodai brangūs.

**XOR suspaudimo ataka (POC2):**
POC2 formate užpuolikas gali paimti bet kurį 8192 nonce rinkinį ir padalyti jį į dvi 4096 nonce grupes (A ir B). Užuot saugojęs abi grupes, užpuolikas saugo tik išvestinę struktūrą: `A ⊕ transpose(B)`, kur transpozicija sukeičia scoop ir nonce indeksus - grupės B nonce N scoop S tampa nonce S scoop N.

Kasimo metu, kai reikia nonce N scoop S, užpuolikas jį atkuria taip:
1. Perskaito saugomą XOR reikšmę pozicijoje (S, N)
2. Apskaičiuoja nonce N iš grupės A, kad gautų scoop S
3. Apskaičiuoja nonce S iš grupės B, kad gautų transponuotą scoop N
4. Atlieka visų trijų reikšmių XOR, kad atkurtų pradinį 64 baitų scoop

Tai sumažina saugyklą 50%, o vienai paieškai reikia tik dviejų nonce skaičiavimų - tokia kaina yra gerokai mažesnė už slenkstį, reikalingą pilnam išankstiniam skaičiavimui užtikrinti. Ataka įmanoma, nes apskaičiuoti eilutę (vieną nonce, 4096 scoop) yra nebrangu, o apskaičiuoti stulpelį (vieną scoop per 4096 nonce) reikštų iš naujo sugeneruoti visus nonce. Transpozicijos struktūra atskleidžia šį disbalansą.

Tai parodė, kad reikia ploto formato, kuris užkerta kelią tokiam struktūriniam perkombinavimui ir pašalina patį laiko-atminties kompromisą. 3.3 skirsnyje aprašoma, kaip PoCX sprendžia ir pašalina šią silpnybę.

### 2.5 Perėjimas prie PoCX

Ankstesnių PoC sistemų apribojimai aiškiai parodė, kad saugus, sąžiningas ir decentralizuotas saugyklos kasimas priklauso nuo kruopščiai suprojektuotų ploto struktūrų. Bitcoin-PoCX šias problemas sprendžia sustiprintu ploto formatu, patobulintu terminų pasiskirstymu ir decentralizuoto baseinų kasimo mechanizmais - jie aprašyti kitame skyriuje.

---

## 3. PoCX ploto formatas

### 3.1 Bazinio nonce konstravimas

Nonce yra 256 KiB duomenų struktūra, deterministiškai išvedama iš trijų parametrų: 20 baitų adreso naudingosios apkrovos, 32 baitų sėklos ir 64 bitų nonce indekso.

Konstravimas pradedamas sujungiant šias įvestis ir sumaišant jas su Shabal256, kad būtų gauta pradinė maiša. Ši maiša yra iteracinio plėtimo proceso pradžios taškas: Shabal256 taikomas pakartotinai, kiekvienam žingsniui priklausant nuo anksčiau sugeneruotų duomenų, kol užpildomas visas 256 KiB buferis. Šis grandininis procesas ir yra skaičiavimo darbas, atliekamas ploto kūrimo metu.

Baigiamasis difuzijos žingsnis sumaišo užbaigtą buferį ir rezultatą XOR operacija pritaiko visiems baitams. Tai užtikrina, kad buvo apskaičiuotas visas buferis ir kad kasėjai negali sutrumpinti skaičiavimo. Tada taikomas POC2 maišymas (shuffle), sukeičiantis kiekvieno scoop apatinę ir viršutinę puses, kad visiems scoop reikėtų vienodų skaičiavimo pastangų.

Galutinį nonce sudaro 4096 scoop po 64 baitus; tai pagrindinis kasime naudojamas vienetas.

### 3.2 SIMD sulygiuotas ploto išdėstymas

Kad šiuolaikinėje aparatinėje įrangoje pralaidumas būtų kuo didesnis, PoCX nonce duomenis diske organizuoja taip, kad palengvintų vektorizuotą apdorojimą. Užuot saugojęs kiekvieną nonce nuosekliai, PoCX atitinkamus 4 baitų žodžius iš kelių iš eilės einančių nonce išdėsto greta. Tai leidžia vienu atminties nuskaitymu pateikti duomenis visoms SIMD juostoms, sumažina podėlio praleidimus ir pašalina išsklaidymo-surinkimo (scatter-gather) pridėtines sąnaudas.

```
Tradicinis išdėstymas:
Nonce0: [W0][W1][W2][W3]...
Nonce1: [W0][W1][W2][W3]...
Nonce2: [W0][W1][W2][W3]...

PoCX SIMD išdėstymas:
Word0: [N0][N1][N2]...[N15]
Word1: [N0][N1][N2]...[N15]
Word2: [N0][N1][N2]...[N15]
```

Šis išdėstymas naudingas ir CPU, ir GPU kasėjams: jis įgalina didelio pralaidumo, lygiagretų scoop vertinimą ir kartu išlaiko paprastą skaliarinį prieigos šabloną konsensuso tikrinimui. Jis užtikrina, kad kasimą ribotų saugyklos pralaidumas, o ne CPU skaičiavimai, ir taip išsaugo mažai energijos naudojantį Proof of Capacity pobūdį.

### 3.3 Warp struktūra ir XOR-transpozicijos kodavimas

Warp yra pagrindinis PoCX saugojimo vienetas, sudarytas iš 4096 nonce (1 GiB). Nesuspaustas formatas, vadinamas X0, turi bazinius nonce tiksliai tokius, kokius sukuria 3.1 skirsnyje aprašytas konstravimas.

**XOR-transpozicijos kodavimas (X1)**

Kad pašalintų struktūrinius laiko-atminties kompromisus, būdingus ankstesnėms PoC sistemoms, PoCX išveda sustiprintą kasimo formatą X1, X0 warp poroms taikydamas XOR-transpozicijos kodavimą.

X1 warp nonce N scoop S konstruojamas taip:

1. Imamas nonce N scoop S iš pirmojo X0 warp (tiesioginė pozicija)
2. Imamas nonce S scoop N iš antrojo X0 warp (transponuota pozicija)
3. Atliekamas šių dviejų 64 baitų reikšmių XOR ir gaunamas X1 scoop

Transpozicijos žingsnis sukeičia scoop ir nonce indeksus. Matricos terminais - kai eilutės atitinka scoop, o stulpeliai atitinka nonce - jis sujungia pirmojo warp elementą pozicijoje (S, N) su antrojo warp elementu pozicijoje (N, S).

**Kodėl tai pašalina suspaudimo atakos paviršių**

XOR-transpozicija susieja kiekvieną scoop su visa pagrindinių X0 duomenų eilute ir visu stulpeliu. Todėl vienam X1 scoop atkurti reikia prieigos prie duomenų, apimančių visus 4096 scoop indeksus. Bet koks bandymas apskaičiuoti trūkstamus duomenis pareikalautų iš naujo sugeneruoti 4096 pilnus nonce, o ne vieną nonce - taip pašalinama asimetrinė kaštų struktūra, kuria naudojosi XOR ataka prieš POC2 (2.4 skirsnis).

Todėl viso X1 warp saugojimas tampa vienintele skaičiavimų požiūriu perspektyvia strategija kasėjams, ir laiko-atminties kompromisas, kuriuo naudotasi ankstesniuose dizainuose, užkertamas.

### 3.4 Išdėstymas diske

PoCX ploto failus sudaro daug iš eilės einančių X1 warp. Kad kasimo metu veikimas būtų kuo efektyvesnis, duomenys kiekviename faile organizuojami pagal scoop: visi scoop 0 duomenys iš kiekvieno warp saugomi nuosekliai, po jų eina visi scoop 1 duomenys ir taip toliau iki scoop 4095.

Toks **nuoseklus išdėstymas pagal scoop** leidžia kasėjams visus pasirinktam scoop reikalingus duomenis perskaityti vienu nuosekliu kreipimusi į diską, sumažinant paieškos laiką ir padidinant pralaidumą įprastuose saugojimo įrenginiuose.

Kartu su 3.3 skirsnio XOR-transpozicijos kodavimu šis išdėstymas užtikrina, kad failas būtų ir **struktūriškai sustiprintas**, ir **efektyvus eksploatuoti**: nuoseklus scoop išdėstymas palaiko optimalų disko I/O, o SIMD sulygiuoti atminties išdėstymai (žr. 3.2 skirsnį) leidžia didelio pralaidumo, lygiagretų scoop vertinimą.

### 3.5 Darbo įrodymo mastelio keitimas (Xn)

PoCX įgyvendina keičiamo masto išankstinį skaičiavimą per mastelio lygių, žymimų Xn, sąvoką, kad prisitaikytų prie kintančio aparatinės įrangos našumo. Bazinis X1 formatas yra pirmoji XOR-transpozicija sustiprinta warp struktūra.

Kiekvienas mastelio lygis Xn eksponentiškai, palyginti su X1, padidina kiekviename warp įterptą darbo įrodymą: lygyje Xn reikalingas darbas yra 2^(n-1) karto didesnis nei X1. Perėjimas iš Xn į Xn+1 operaciniu požiūriu prilygsta XOR taikymui gretimų warp poroms - taip laipsniškai įterpiama daugiau darbo įrodymo nekeičiant pagrindinio ploto dydžio.

Esamus ploto failus, sukurtus žemesniais mastelio lygiais, vis dar galima naudoti kasimui, tačiau jų indėlis į blokų generavimą yra proporcingai mažesnis ir atspindi mažesnį juose įterptą darbo įrodymą. Šis mechanizmas užtikrina, kad PoCX plotai laikui bėgant išliktų saugūs, lankstūs ir ekonomiškai subalansuoti.

### 3.6 Sėklos funkcionalumas

Sėklos parametras leidžia vienam adresui turėti kelis nepersidengiančius plotus be rankinio koordinavimo.

**Problema (POC2)**: Kasėjai turėjo rankiniu būdu sekti nonce intervalus ploto failuose, kad išvengtų persidengimo. Persidengiantys nonce eikvoja saugyklą nedidindami kasimo galios.

**Sprendimas**: Kiekviena `(address, seed)` pora apibrėžia nepriklausomą raktų erdvę. Plotai su skirtingomis sėklomis niekada nepersidengia, nepaisant nonce intervalų. Kasėjai gali laisvai kurti plotus be koordinavimo.

---

## 4. Proof of Capacity konsensusas

PoCX išplečia Bitcoin Nakamoto konsensusą saugykla pagrįstu įrodymo mechanizmu. Užuot eikvoję energiją pakartotiniam maišymui, kasėjai diske laiko didelius iš anksto apskaičiuotų duomenų kiekius - plotus. Generuojant bloką jie turi surasti mažą, nenuspėjamą šių duomenų dalį ir paversti ją įrodymu. Kasėjas, pateikęs geriausią įrodymą per numatytą laiko langą, įgyja teisę nukalti kitą bloką.

Šiame skyriuje aprašoma, kaip PoCX struktūruoja bloko metaduomenis, išveda nenuspėjamumą ir statinę saugyklą paverčia saugiu, mažos dispersijos konsensuso mechanizmu.

### 4.1 Bloko struktūra

PoCX išlaiko įprastą Bitcoin stiliaus bloko antraštę, tačiau prideda papildomus konsensuso laukus, reikalingus talpa pagrįstam kasimui. Šie laukai kartu susieja bloką su kasėjo saugomu plotu, tinklo sudėtingumu ir kriptografine entropija, apibrėžiančia kiekvieną kasimo iššūkį.

Aukštu lygmeniu PoCX bloką sudaro: bloko aukštis, įrašomas aiškiai, kad būtų paprastesnė kontekstinė validacija; generavimo parašas - šviežios entropijos šaltinis, susiejantis kiekvieną bloką su jo pirmtaku; bazinis tikslas, išreiškiantis tinklo sudėtingumą atvirkštine forma (didesnės reikšmės atitinka lengvesnį kasimą); PoCX įrodymas, identifikuojantis kasėjo plotą, ploto mastelio lygį, pasirinktą nonce ir iš jo išvestą kokybę; ir pasirašymo raktas bei parašas, įrodantys bloko kalimui naudotos talpos (arba priskirto kalimo rakto) kontrolę.

Įrodyme yra visa konsensusui svarbi informacija, kurios validatoriams reikia iššūkiui perskaičiuoti, pasirinktam scoop patikrinti ir gautai kokybei patvirtinti. Kadangi bloko struktūra išplečiama, o ne projektuojama iš naujo, PoCX konceptualiai lieka suderintas su Bitcoin ir kartu įgalina iš esmės kitokį kasimo darbo šaltinį.

### 4.2 Generavimo parašų grandinė

Generavimo parašas suteikia nenuspėjamumą, reikalingą saugiam Proof of Capacity kasimui. Kiekvienas blokas savo generavimo parašą išveda iš ankstesnio bloko generavimo parašo ir ploto paskyros - tai užtikrina, kad kasėjai negalėtų numatyti būsimų iššūkių ar iš anksto apskaičiuoti palankių ploto sričių:

`generationSignature[n] = dSHA256(generationSignature[n-1] || account_id[n-1])`

Čia `account_id` yra ploto paskyra, įrašyta ankstesnio bloko įrodyme - ploto savininko viešojo rakto 20 baitų HASH160, nepriklausantis nuo jokio kalimo priskyrimo. Taip gaunama kriptografiškai stiprių, nuo kasėjo priklausančių entropijos reikšmių seka. Kadangi kasėjo paskyros ID nežinomas, kol nepaskelbtas ankstesnis blokas, joks dalyvis negali numatyti būsimų scoop parinkimų. Tai užkerta kelią atrankiniam išankstiniam skaičiavimui ar strateginiam plotų kūrimui ir užtikrina, kad kiekvienas blokas įneštų tikrai šviežią kasimo darbą.

### 4.3 Kalimo procesas

Kasimas PoCX sistemoje - tai saugomų duomenų pavertimas įrodymu, kurį visiškai lemia generavimo parašas. Nors procesas deterministinis, parašo nenuspėjamumas užtikrina, kad kasėjai negali pasiruošti iš anksto ir turi nuolat kreiptis į savo saugomus plotus.

**Iššūkio išvedimas (scoop parinkimas):** Kasėjas sumaišo dabartinį generavimo parašą su bloko aukščiu ir gauna scoop indeksą intervale 0–4095. Šis indeksas nustato, kuris kiekvieno saugomo nonce 64 baitų segmentas dalyvauja įrodyme. Kadangi generavimo parašas priklauso nuo ankstesnio bloko ploto paskyros, scoop parinkimas tampa žinomas tik bloko paskelbimo momentu.

**Įrodymo vertinimas (kokybės skaičiavimas):** Kiekvienam ploto nonce kasėjas paima pasirinktą scoop ir sumaišo jį kartu su generavimo parašu, kad gautų kokybę - 64 bitų reikšmę, kurios dydis lemia kasėjo konkurencingumą. Mažesnė kokybės reikšmė atitinka geresnį įrodymą.

**Termino formavimas (laiko lenkimas):** Neapdorotas terminas yra proporcingas kokybei ir atvirkščiai proporcingas baziniam tikslui. Senesniuose PoC dizainuose šie terminai turėjo labai asimetrišką eksponentinį pasiskirstymą, lemiantį ilgus uodegos vėlavimus, kurie nesuteikė jokio papildomo saugumo. PoCX neapdorotą terminą transformuoja laiko lenkimu (4.4 skirsnis), sumažindamas dispersiją ir užtikrindamas nuspėjamus bloko intervalus. Kai lenktas terminas praeina, kasėjas nukala bloką: įterpia įrodymą ir pasirašo jį efektyviuoju kalimo raktu.

### 4.4 Laiko lenkimas

Proof of Capacity sukuria eksponentiškai pasiskirsčiusius terminus. Po trumpo laiko - paprastai kelių dešimčių sekundžių - kiekvienas kasėjas jau yra radęs geriausią savo įrodymą, ir bet koks papildomas laukimas prideda tik delsą, o ne saugumą.

Laiko lenkimas pakeičia pasiskirstymo formą taikydamas kubinės šaknies transformaciją:

`deadline_bended = scale × (raw_quality / base_target)^(1/3)`

Čia `scale = block_time / (block_time^(1/3) × Γ(4/3))` ir `Γ(4/3) ≈ 0.893`. Gama normalizavimas užtikrina, kad tikėtinas bloko laikas (120 sekundžių) būtų išsaugotas, o dispersija smarkiai sumažėtų. Trumpi terminai pailginami - tai pagerina blokų sklaidą ir tinklo saugumą. Ilgi terminai sutrumpinami, kad išskirtys nevėlintų grandinės.

![Bloko laiko pasiskirstymai](../../blocktime_distributions.svg)

Laiko lenkimas išsaugo pagrindinio įrodymo informacinį turinį. Jis nekeičia kasėjų tarpusavio konkurencingumo; jis tik perskirsto laukimo laiką, kad bloko intervalai būtų tolygesni ir labiau nuspėjami. Įgyvendinime naudojama fiksuoto taško aritmetika (Q42 formatas) ir 256 bitų sveikieji skaičiai, kad rezultatai būtų deterministiniai visose platformose.

### 4.5 Sudėtingumo koregavimas

PoCX reguliuoja blokų gamybą naudodamas bazinį tikslą - atvirkštinį sudėtingumo matą. Tikėtinas bloko laikas yra proporcingas santykiui `quality / base_target`, todėl bazinio tikslo didinimas pagreitina blokų kūrimą, o mažinimas sulėtina grandinę.

Sudėtingumas koreguojamas kiekviename bloke, naudojant 24 blokų slenkantį langą. Faktinis laiko tarpas apskaičiuojamas kaip hibridinė korekcija: `actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)`, kur `quality_adj` yra kiekvieno bloko neapdorotas terminas (`quality / base_target`), - taip kompensuojamas laiko lenkimo poveikis stebimiems bloko laikams. Toks dažnas koregavimas būtinas, nes saugyklos talpą galima greitai pridėti arba pašalinti - kitaip nei Bitcoin maišos galią, kuri kinta lėčiau.

Koregavimas laikosi dviejų pagrindinių apribojimų: **Laipsniškumas** - išmatuotas laiko tarpas ribojamas nuo pusės iki dvigubos tikslinės reikšmės, o pokyčiai vienam blokui yra riboti (daugiausia ±20%), kad būtų išvengta svyravimų ar manipuliavimo; **Sustiprinimas** - bazinis tikslas negali viršyti savo pradinio bloko reikšmės, todėl tinklas niekada negali sumažinti sudėtingumo žemiau pradinių saugumo prielaidų.

### 4.6 Bloko galiojimas

PoCX blokas galioja, kai jame pateikiamas patikrinamas, iš saugyklos išvestas įrodymas, atitinkantis konsensuso būseną. Validatoriai nepriklausomai perskaičiuoja scoop parinkimą, iš pateikto nonce ir ploto metaduomenų išveda tikėtiną kokybę, pritaiko laiko lenkimo transformaciją ir patvirtina, kad kasėjas turėjo teisę nukalti bloką deklaruotu laiku.

Konkrečiai, galiojančiam blokui reikia, kad: nuo pirminio bloko būtų praėjęs terminas; pateikta kokybė sutaptų su įrodymui apskaičiuota kokybe; mastelio lygis patektų į priimamą intervalą (tinklo minimumas arba vienu lygiu aukščiau); generavimo parašas sutaptų su tikėtina reikšme; bazinis tikslas sutaptų su tikėtina reikšme; ir bloko parašas būtų efektyviojo pasirašytojo. Coinbase gavėjas nėra šių taisyklių dalis: pagal numatytuosius nustatymus kalantis mazgas moka vieną išvestį efektyviajam pasirašytojui, o baseinas vietoj to gali nurodyti išmokų paskirstymą, kurio likutis atitenka efektyviajam pasirašytojui.

---

## 5. Kalimo priskyrimai

### 5.1 Motyvacija

Kalimo priskyrimai leidžia plotų savininkams deleguoti blokų kalimo įgaliojimus niekada neatsisakant savo plotų nuosavybės. Šis mechanizmas įgalina baseinų kasimą ir šaltojo saugojimo konfigūracijas, kartu išsaugodamas PoCX saugumo garantijas.

Baseinų kasime plotų savininkai gali įgalioti baseiną kalti blokus jų vardu. Baseinas surenka blokus ir paskirsto atlygius, tačiau niekada neįgyja pačių plotų valdymo. Delegavimą galima atšaukti, kai priskyrimas yra aktyvus, o plotų savininkai gali laisvai palikti baseiną ar keisti konfigūracijas nekurdami plotų iš naujo.

Priskyrimai taip pat leidžia aiškiai atskirti šaltuosius ir karštuosius raktus. Plotą valdantis privatus raktas gali likti neprijungtas prie tinklo, o atskiras kalimo raktas - saugomas prie tinklo prijungtame kompiuteryje - kuria blokus. Todėl kalimo rakto kompromitavimas pažeidžia tik kalimo įgaliojimus, o ne nuosavybę. Plotas lieka saugus, o priskyrimą galima atšaukti - tai nutraukia kalimo rakto įgaliojimus, kai praeina atšaukimo atidėjimas.

Taigi kalimo priskyrimai suteikia operacinį lankstumą ir kartu išlaiko principą, kad saugomos talpos kontrolė niekada neturi būti perduota tarpininkams.

### 5.2 Priskyrimo protokolas

Priskyrimai deklaruojami per OP_RETURN transakcijas, kad UTXO rinkinys be reikalo neaugtų. Priskyrimo transakcijoje nurodomas ploto adresas ir kalimo adresas, įgaliotas kurti blokus naudojant to ploto talpą. Atšaukimo transakcijoje yra tik ploto adresas. Abiem atvejais ploto savininkas įrodo kontrolę pasirašydamas transakcijos išleidžiamą įvestį.

Kiekvienas priskyrimas pereina aiškiai apibrėžtų būsenų seką (UNASSIGNED, ASSIGNING, ASSIGNED, REVOKING, REVOKED). Patvirtinus priskyrimo transakciją, sistema pereina į trumpą aktyvacijos fazę. Šis atidėjimas - 30 blokų, maždaug viena valanda - užtikrina stabilumą blokų lenktynių metu ir neleidžia piktavališkai greitai kaitalioti kalimo tapatybių. Pasibaigus šiam aktyvacijos periodui, priskyrimas tampa aktyvus ir toks lieka, kol ploto savininkas pateikia atšaukimą.

Atšaukimai pereina į ilgesnį, 720 blokų (maždaug vienos dienos) atidėjimo periodą. Per šį laiką ankstesnis kalimo adresas lieka aktyvus. Šis ilgesnis atidėjimas suteikia baseinams veiklos stabilumą, užkerta kelią strateginiam „šokinėjimui tarp priskyrimų“ ir suteikia infrastruktūros teikėjams pakankamai tikrumo efektyviai dirbti. Pasibaigus atšaukimo atidėjimui, atšaukimas užbaigiamas ir ploto savininkas gali paskirti naują kalimo raktą.

Priskyrimo būsena saugoma konsensuso lygmens struktūroje, lygiagrečioje UTXO rinkiniui, ir palaiko anuliavimo (undo) duomenis, kad grandinės reorganizacijos būtų tvarkomos saugiai.

### 5.3 Validacijos taisyklės

Kiekvienam blokui validatoriai nustato efektyvųjį pasirašytoją - adresą, kuris turi pasirašyti bloką ir kuris pagal numatytuosius nustatymus gauna coinbase atlygį. Šis pasirašytojas priklauso tik nuo priskyrimo būsenos bloko aukštyje.

Jei priskyrimo nėra arba priskyrimas dar nebaigė aktyvacijos fazės, efektyviuoju pasirašytoju lieka ploto savininkas. Kai priskyrimas tampa aktyvus, pasirašyti turi priskirtas kalimo adresas. Atšaukimo metu kalimo adresas toliau pasirašo, kol baigiasi atšaukimo atidėjimas. Tik tada įgaliojimai grįžta ploto savininkui.

Validatoriai užtikrina, kad bloko parašą sukurtų efektyvusis pasirašytojas ir kad visi perėjimai atitiktų nustatytus aktyvacijos ir atšaukimo atidėjimus. Coinbase gavėjo konsensusas netikrina: pagal numatytuosius nustatymus kalantis mazgas moka vieną išvestį efektyviajam pasirašytojui, o neprivalomame išmokų paskirstyme gali būti išvardytos papildomos išvestys, likučiui atitenkant efektyviajam pasirašytojui. Tik ploto savininkas gali kurti arba atšaukti priskyrimus; kalimo raktai negali keisti ar išplėsti savo pačių teisių.

Taigi kalimo priskyrimai suteikia lankstų delegavimą neįvesdami pasitikėjimo poreikio. Pagrindinės talpos nuosavybė visada lieka kriptografiškai susieta su ploto savininku, o kalimo įgaliojimus galima deleguoti, keisti ar atšaukti pagal kintančius veiklos poreikius.

---

## 6. Dinaminis mastelio keitimas

Aparatinei įrangai tobulėjant, plotų skaičiavimo kaina mažėja, palyginti su iš anksto apskaičiuoto darbo skaitymu iš disko. Be atsakomųjų priemonių užpuolikai ilgainiui galėtų generuoti įrodymus realiuoju laiku greičiau, nei kasėjai skaito saugomą darbą, ir taip pakirstų Proof of Capacity saugumo modelį.

Kad būtų išlaikyta numatyta saugumo riba, PoCX įgyvendina mastelio keitimo grafiką: minimalus reikalaujamas plotų mastelio lygis laikui bėgant didėja. Kiekvienas mastelio lygis Xn, kaip aprašyta 3.5 skirsnyje, ploto struktūroje įterpia eksponentiškai daugiau darbo įrodymo ir užtikrina, kad kasėjai ir toliau skirtų reikšmingus saugyklos išteklius, net kai skaičiavimai pinga.

Grafikas suderintas su tinklo ekonominėmis paskatomis, ypač su bloko atlygio pusėjimu. Mažėjant atlygiui už bloką, minimalus lygis palaipsniui didėja ir išlaiko pusiausvyrą tarp plotų kūrimo pastangų ir kasimo potencialo:

| Laikotarpis | Metai | Pusėjimai | Min. mastelis | Ploto darbas (palyginti su POC2 baze) |
|--------|-------|----------|-------------|---------------------|
| Epocha 0 | 0-4 | 0 | X1 | 2× POC2 |
| Epocha 1 | 4-12 | 1-2 | X2 | 4× POC2 |
| Epocha 2 | 12-28 | 3-6 | X3 | 8× POC2 |
| Epocha 3 | 28-60 | 7-14 | X4 | 16× POC2 |
| Epocha 4 | 60-124 | 15-30 | X5 | 32× POC2 |
| Epocha 5 | 124+ | 31+ | X6 | 64× POC2 |

Daugiklio stulpelis išreikštas nesustiprintos **POC2** bazės atžvilgiu. Kadangi sustiprintame X1 formate jau įterpta 2× daugiau darbo nei POC2, lygis Xn lygus 2ⁿ × POC2 - arba, lygiaverčiai, 2^(n-1) × X1, kaip ir apibrėžta kiekvienam lygiui 3.5 skirsnyje.

Kasėjai gali pasirinktinai paruošti plotus, viršijančius dabartinį minimumą vienu lygiu - tai leidžia planuoti iš anksto ir išvengti skubių atnaujinimų, kai tinklas pereina į kitą epochą. Šis neprivalomas žingsnis nesuteikia papildomo pranašumo bloko tikimybės požiūriu - jis tik leidžia sklandžiau pereiti.

Blokai, kuriuose yra įrodymų, žemesnių už jų aukščiui taikomą minimalų mastelio lygį arba viršijančių jį daugiau nei vienu lygiu, laikomi negaliojančiais. Konsensuso validacijos metu validatoriai įrodyme deklaruotą mastelio lygį palygina su dabartiniu tinklo reikalavimu ir užtikrina, kad visi dalyvaujantys kasėjai atitiktų kintančius saugumo lūkesčius.

---

## 7. Kasimo architektūra

PoCX atskiria konsensusui kritines operacijas nuo daug išteklių reikalaujančių kasimo užduočių ir taip užtikrina ir saugumą, ir efektyvumą. Mazgas prižiūri blockchain, validuoja blokus, valdo mempool ir teikia RPC sąsają. Išoriniai kasėjai rūpinasi plotų saugojimu, scoop skaitymu, kokybės skaičiavimu ir terminų valdymu. Šis atskyrimas išlaiko konsensuso logiką paprastą ir audituojamą, o kasėjams leidžia optimizuoti disko pralaidumą.

### 7.1 Kasimo RPC sąsaja

Kasėjai su mazgu sąveikauja per minimalų RPC iškvietimų rinkinį. RPC `get_mining_info` pateikia dabartinį bloko aukštį, generavimo parašą, bazinį tikslą, tikslinę kokybę, dabartinės grandinės viršūnės maišą ir priimamą plotų mastelio lygių intervalą. Naudodami šią informaciją kasėjai apskaičiuoja nonce kandidatus. RPC `submit_nonce` leidžia kasėjams pateikti siūlomą sprendimą, įskaitant paskyros ID, ploto sėklą, nonce ir mastelio lygį. Mazgas įvertina pateikimą ir, jei įrodymas galioja, atsako apskaičiuota kokybe ir laiko lenktu terminu.

### 7.2 Kalimo planuotojas

Mazgas turi kalimo planuotoją, kuris seka gaunamus pateikimus ir išsaugo tik geriausią sprendimą dabartinei grandinės viršūnei. Pateikti nonce dedami į eilę, turinčią integruotą apsaugą nuo pateikimų užtvindymo ar atsisakymo aptarnauti (DoS) atakų. Planuotojas laukia, kol baigsis apskaičiuotas terminas arba ateis geresnis sprendimas; tada jis surenka bloką, pasirašo jį efektyviuoju kalimo raktu ir paskelbia tinkle.

### 7.3 Gynybinis kalimas

Kad užkirstų kelią laiko atakoms ar paskatoms manipuliuoti laikrodžiu, PoCX įgyvendina gynybinį kalimą. Jei gaunamas konkuruojantis blokas, pastatytas ant to paties pirminio bloko, planuotojas palygina vietinį sprendimą su naujuoju bloku. Jei vietinė kokybė geresnė, mazgas kala iš karto, nelaukdamas pradinio termino. Tai užtikrina, kad kasėjai negali įgyti pranašumo vien koreguodami vietinius laikrodžius; visada laimi geriausias sprendimas, ir taip išsaugomas sąžiningumas bei tinklo saugumas.

---

## 8. Saugumo analizė

### 8.1 Grėsmių modelis

PoCX modeliuoja priešininkus, turinčius dideles, bet ribotas galimybes. Užpuolikai gali bandyti perkrauti tinklą negaliojančiomis transakcijomis, netinkamai suformuotais blokais ar suklastotais įrodymais, kad išbandytų validacijos kelius. Jie gali laisvai manipuliuoti savo vietiniais laikrodžiais ir bandyti išnaudoti konsensuso elgsenos ribinius atvejus, tokius kaip laiko žymų tvarkymas, sudėtingumo koregavimo dinamika ar reorganizacijos taisyklės. Taip pat tikimasi, kad priešininkai ieškos galimybių perrašyti istoriją tikslinėmis grandinės šakomis.

Modelyje daroma prielaida, kad jokia viena šalis nekontroliuoja daugumos visos tinklo saugyklos talpos. Kaip ir bet kuriame ištekliais pagrįstame konsensuso mechanizme, 51% talpos turintis užpuolikas gali vienašališkai reorganizuoti grandinę; šis esminis apribojimas nėra būdingas vien PoCX. PoCX taip pat daro prielaidą, kad užpuolikai negali apskaičiuoti ploto duomenų greičiau, nei sąžiningi kasėjai gali juos perskaityti iš disko. Mastelio keitimo grafikas (6 skyrius) užtikrina, kad saugumui reikalingas skaičiavimo atotrūkis laikui bėgant, aparatinei įrangai tobulėjant, didėtų.

Tolesniuose skirsniuose išsamiai nagrinėjama kiekviena pagrindinė atakų klasė ir aprašomos į PoCX įdiegtos atsakomosios priemonės.

### 8.2 Talpos atakos

Kaip ir PoW atveju, daugumą talpos turintis užpuolikas gali perrašyti istoriją (51% ataka). Tam reikia įsigyti fizinę saugyklos bazę, didesnę už sąžiningą tinklą - tai brangus ir logistiškai sudėtingas užmojis. Įsigijus aparatinę įrangą, eksploatavimo kaštai yra maži, tačiau pradinė investicija sukuria stiprią ekonominę paskatą elgtis sąžiningai: grandinės pakirtimas sumenkintų paties užpuoliko turto bazės vertę.

PoC taip pat išvengia „nieko nerizikuojama“ (nothing-at-stake) problemos, siejamos su PoS. Nors kasėjai gali nuskaityti plotus kelioms konkuruojančioms šakoms, kiekvienas nuskaitymas užima realaus laiko - paprastai dešimtis sekundžių vienai grandinei. Esant 120 sekundžių bloko intervalui, tai savaime riboja kasimą keliose šakose, o bandymas vienu metu kasti daug šakų pablogina našumą visose jose. Todėl kasimas šakose nėra nemokamas; jį iš esmės riboja I/O pralaidumas.

Net jei ateities aparatinė įranga leistų plotus nuskaityti beveik akimirksniu (pvz., didelės spartos SSD), užpuolikui vis tiek reikėtų didelių fizinių išteklių, kad kontroliuotų daugumą tinklo talpos, todėl 51% tipo ataka būtų brangi ir logistiškai sudėtinga.

Galiausiai, talpos atakoms išsinuomoti išteklius yra daug sunkiau nei maišos galios atakoms. GPU skaičiavimo pajėgumus galima įsigyti pagal poreikį ir akimirksniu nukreipti į bet kurią PoW grandinę. PoC, priešingai, reikalauja fizinės aparatinės įrangos, daug laiko užimančio plotų kūrimo ir nuolatinių I/O operacijų. Dėl šių apribojimų trumpalaikės, oportunistinės atakos yra kur kas mažiau įgyvendinamos.

### 8.3 Laiko atakos

Laikas Proof of Capacity sistemoje yra svarbesnis nei Proof of Work. PoW sistemoje laiko žymos daugiausia veikia sudėtingumo koregavimą; PoC sistemoje jos lemia, ar kasėjo terminas jau praėjo ir ar bloką galima kalti. Terminai matuojami pirminio bloko laiko žymos atžvilgiu, tačiau sprendžiant, ar gaunamas blokas yra per toli ateityje, naudojamas mazgo vietinis laikrodis. Dėl šios priežasties PoCX taiko griežtą laiko žymų toleranciją: bloko laiko žyma gali lenkti validuojančio mazgo vietinį laikrodį ne daugiau kaip 15 sekundžių (palyginti su Bitcoin 2 valandų langu). Ši riba veikia abiem kryptimis: kasėjo, kurio laikrodis skuba, blokai atmetami, o mazgas, kurio laikrodis atsilieka, atmeta galiojančius gaunamus blokus.

Todėl mazgai turėtų sinchronizuoti savo laikrodžius naudodami NTP ar lygiavertį laiko šaltinį. PoCX sąmoningai vengia remtis tinklo vidaus laiko šaltiniais, kad užpuolikai negalėtų manipuliuoti suvokiamu tinklo laiku. Mazgai stebi savo nuokrypį ir išleidžia įspėjimą, jei vietinis laikrodis daugiau nei 10 sekundžių skiriasi nuo jų kolegų laikrodžių medianos; šis palyginimas yra tik informacinis ir niekada nekoreguoja validacijai naudojamo laiko.

Laikrodžio pagreitinimas - greitesnio vietinio laikrodžio naudojimas, kad būtų galima kalti šiek tiek anksčiau - duoda tik nežymią naudą. Leistinos tolerancijos ribose gynybinis kalimas (7.3 skirsnis) užtikrina, kad geresnį sprendimą turintis kasėjas, pamatęs prastesnį ankstyvą bloką, iš karto paskelbs savąjį. Greitas laikrodis tik padeda kasėjui keliomis sekundėmis anksčiau paskelbti jau laimintį sprendimą; jis negali prastesnio įrodymo paversti laiminčiu.

Bandymus manipuliuoti sudėtingumu per laiko žymas riboja ±20% koregavimo riba vienam blokui ir 24 blokų slenkantis langas, todėl kasėjai negali reikšmingai paveikti sudėtingumo trumpalaikiais laiko žaidimais.

### 8.4 Laiko-atminties kompromiso atakos

Laiko-atminties kompromisais bandoma sumažinti saugyklos poreikį, dalį ploto perskaičiuojant pagal poreikį. Ankstesnės Proof of Capacity sistemos buvo pažeidžiamos tokioms atakoms - žymiausios jų yra POC1 scoop disbalanso trūkumas ir POC2 XOR-transpozicijos suspaudimo ataka (2.4 skirsnis). Abi išnaudojo asimetrijas, susijusias su tuo, kiek kainuoja iš naujo sugeneruoti tam tikras ploto duomenų dalis, ir leido priešininkams sumažinti saugyklą sumokant tik nedidelę skaičiavimo kainą. Panašių laiko-atminties kompromiso silpnybių turi ir PoC šeimai nepriklausantys formatai; pavyzdžiui, Chia ploto formatą galima sumažinti daugiau nei 4 kartus.

PoCX šiuos atakų paviršius visiškai pašalina savo nonce konstravimu ir warp formatu. Kiekviename nonce baigiamasis difuzijos žingsnis sumaišo visiškai apskaičiuotą buferį ir rezultatą XOR operacija pritaiko visiems baitams - tai užtikrina, kad kiekviena buferio dalis priklauso nuo visų kitų dalių ir skaičiavimo sutrumpinti neįmanoma. Po to POC2 maišymas sukeičia kiekvieno scoop apatinę ir viršutinę puses ir suvienodina bet kurio scoop atkūrimo skaičiavimo kainą.

PoCX taip pat pašalina POC2 XOR-transpozicijos suspaudimo ataką, išvesdamas sustiprintą X1 formatą, kuriame kiekvienas scoop yra tiesioginės ir transponuotos pozicijų suporuotuose warp XOR; tai susieja kiekvieną scoop su visa pagrindinių X0 duomenų eilute ir visu stulpeliu, todėl atkūrimui reikia tūkstančių pilnų nonce, ir asimetrinis laiko-atminties kompromisas visiškai išnyksta.

Todėl viso ploto saugojimas yra vienintelė skaičiavimų požiūriu perspektyvi strategija kasėjams. Joks žinomas trumpinys - nei dalinis plotų kūrimas, nei atrankinis pergeneravimas, nei struktūrinis suspaudimas, nei hibridiniai skaičiavimo ir saugojimo metodai - nesuteikia reikšmingo pranašumo. PoCX užtikrina, kad kasimas išliktų griežtai susietas su saugykla, o talpa atspindėtų realų, fizinį įsipareigojimą.

### 8.5 Priskyrimo atakos

PoCX naudoja deterministinę būsenų mašiną visiems plotų priskyrimams kalėjams valdyti. Kiekvienas priskyrimas pereina aiškiai apibrėžtas būsenas - UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED - su privalomais aktyvacijos ir atšaukimo atidėjimais. Tai užtikrina, kad kasėjas negali akimirksniu pakeisti priskyrimų, kad apgautų sistemą, ar greitai perjunginėti kalimo įgaliojimų.

Kadangi visiems perėjimams reikia kriptografinių įrodymų - konkrečiai, ploto savininko parašų, patikrinamų pagal įvesties UTXO - tinklas gali pasitikėti kiekvieno priskyrimo teisėtumu. Bandymai apeiti būsenų mašiną ar suklastoti priskyrimus automatiškai atmetami konsensuso validacijos metu. Pakartojimo (replay) atakoms kelią taip pat užkerta standartinės Bitcoin stiliaus transakcijų pakartojimo apsaugos, užtikrinančios, kad kiekvienas priskyrimo veiksmas būtų unikaliai susietas su galiojančia, neišleista įvestimi.

Būsenų mašinos valdymo, privalomų atidėjimų ir kriptografinio įrodymo derinys daro priskyrimais pagrįstą sukčiavimą praktiškai neįmanomą: kasėjai negali užgrobti priskyrimų, atlikti greito perpriskyrimo blokų lenktynių metu ar apeiti atšaukimo grafikų.

### 8.6 Parašų saugumas

Blokų parašai PoCX sistemoje yra kritinė grandis tarp įrodymo ir efektyviojo kalimo rakto, užtikrinanti, kad galiojančius blokus galėtų kurti tik įgalioti kasėjai.

Kad būtų užkirstas kelias kintamumo (malleability) atakoms, parašai neįtraukiami į bloko maišos skaičiavimą. Tai pašalina kintamų parašų riziką, kuri galėtų pakirsti validaciją ar leisti bloko pakeitimo atakas.

Kad būtų sušvelninti atsisakymo aptarnauti vektoriai, parašų ir viešųjų raktų dydžiai yra fiksuoti - 65 baitai kompaktiškiems parašams ir 33 baitai suspaustiems viešiesiems raktams - todėl užpuolikai negali išpūsti blokų, kad sukeltų išteklių išsekimą ar sulėtintų tinklo sklaidą.

---

## 9. Įgyvendinimas

PoCX įgyvendintas kaip modulinis Bitcoin Core plėtinys: visas susijęs kodas yra atskirame, tam skirtame pakatalogyje ir aktyvuojamas funkcijos vėliavėle. Toks dizainas išsaugo pradinio kodo vientisumą ir leidžia PoCX švariai įjungti arba išjungti, o tai supaprastina testavimą, auditą ir sinchronizavimą su pirminio projekto pakeitimais.

Integracija paliečia tik esminius taškus, būtinus Proof of Capacity palaikyti. Bloko antraštė išplėsta PoCX specifiniais laukais, o konsensuso validacija pritaikyta apdoroti saugykla pagrįstus įrodymus greta tradicinių Bitcoin tikrinimų. Kalimo sistema, atsakinga už terminų valdymą, planavimą ir kasėjų pateikimus, visiškai telpa PoCX moduliuose, o RPC plėtiniai kasimo ir priskyrimo funkcijas pateikia išoriniams klientams. Naudotojams piniginės sąsaja papildyta priskyrimų valdymu per OP_RETURN transakcijas, kad sąveika su naujomis konsensuso funkcijomis būtų sklandi.

Visos konsensusui kritinės operacijos įgyvendintos deterministiniu C++ be išorinių priklausomybių, užtikrinant nuoseklumą tarp platformų. Maišymui naudojamas Shabal256, o laiko lenkimas ir kokybės skaičiavimas remiasi fiksuoto taško aritmetika ir 256 bitų operacijomis. Kriptografinės operacijos, tokios kaip parašų tikrinimas, naudoja esamą Bitcoin Core secp256k1 biblioteką.

Taip izoliavus PoCX funkcionalumą, įgyvendinimas lieka audituojamas, prižiūrimas ir visiškai suderinamas su tebevykstančiu Bitcoin Core kūrimu - tai rodo, kad iš esmės naujas, saugykla pagrįstas konsensuso mechanizmas gali sugyventi su brandžia darbo įrodymo kodo baze nepažeisdamas jos vientisumo ar patogumo naudoti.

---

## 10. Tinklo parametrai

PoCX remiasi Bitcoin tinklo infrastruktūra ir pakartotinai naudoja jo grandinės parametrų karkasą. Kad būtų palaikomas talpa pagrįstas kasimas, bloko intervalai, priskyrimų tvarkymas ir plotų mastelio keitimas, keli parametrai buvo išplėsti arba pakeisti. Tai apima tikslinį bloko laiką, pradinę subsidiją, pusėjimo grafiką, priskyrimo aktyvacijos ir atšaukimo atidėjimus, taip pat tinklo identifikatorius, tokius kaip magiški baitai, prievadai ir Bech32 prefiksai. Regtest aplinkoje šie parametrai dar pakoreguoti, kad būtų galima greitai iteruoti ir testuoti su maža talpa.

Toliau pateiktose lentelėse apibendrinami gauti pagrindinio tinklo, testinio tinklo ir regtest nustatymai, parodantys, kaip PoCX pritaiko pagrindinius Bitcoin parametrus saugykla pagrįstam konsensuso modeliui.

### 10.1 Pagrindinis tinklas

| Parametras | Reikšmė |
|-----------|-------|
| Magiški baitai | `0xa7 0x3c 0x91 0x5e` |
| Numatytasis prievadas | 8338 |
| Bech32 HRP | `pocx` |
| Tikslinis bloko laikas | 120 sekundžių |
| Pradinė subsidija | 10 BTCX |
| Pusėjimo intervalas | 1050000 blokų (~4 metai) |
| Bendra pasiūla | ~21 milijonas BTCX |
| Priskyrimo aktyvacija | 30 blokų |
| Priskyrimo atšaukimas | 720 blokų |
| Slenkantis langas | 24 blokai |

### 10.2 Testinis tinklas

| Parametras | Reikšmė |
|-----------|-------|
| Magiški baitai | `0x6d 0xf2 0x48 0xb4` |
| Numatytasis prievadas | 18338 |
| Bech32 HRP | `tpocx` |
| Tikslinis bloko laikas | 120 sekundžių |
| Kiti parametrai | Tokie pat kaip pagrindinio tinklo |

### 10.3 Regtest

| Parametras | Reikšmė |
|-----------|-------|
| Magiški baitai | `0xfa 0xbf 0xb5 0xda` |
| Numatytasis prievadas | 18444 |
| Bech32 HRP | `rpocx` |
| Tikslinis bloko laikas | 120 sekundžių |
| Pusėjimo intervalas | 500 blokų |
| Priskyrimo aktyvacija | 4 blokai |
| Priskyrimo atšaukimas | 8 blokai |
| Mažos talpos režimas | Įjungtas (~16 MiB plotai, 64 nonce) |

---

## 11. Susiję darbai

Per daugelį metų keli blockchain ir konsensuso projektai tyrinėjo saugykla pagrįstus ar hibridinius kasimo modelius. PoCX remiasi šia kilme ir kartu pristato saugumo, efektyvumo ir suderinamumo patobulinimus.

**Burstcoin / Signum.** Burstcoin 2014 m. pristatė pirmąją praktišką Proof-of-Capacity (PoC) sistemą, apibrėžusią pagrindines sąvokas, tokias kaip plotai, nonce, scoop ir terminais pagrįstas kasimas. Jo įpėdinis Signum (pervadintas Burstcoin) išplėtė ekosistemą ir ilgainiui išsivystė į tai, kas vadinama Proof-of-Commitment (PoC+), derinančiu saugyklos įsipareigojimą su neprivalomu statymu (staking), darančiu įtaką efektyviai talpai. PoCX iš šių projektų paveldi saugykla pagrįsto kasimo pagrindą, tačiau reikšmingai nuo jų skiriasi sustiprintu ploto formatu (XOR-transpozicijos kodavimu), dinaminiu ploto darbo mastelio keitimu, terminų glodinimu („Time Bending“) ir lanksčia priskyrimo sistema - visa tai remiantis Bitcoin Core kodo baze, o ne atskira kodo baze.

**Chia.** Chia įgyvendina Proof of Space and Time, derindama diske saugomus vietos įrodymus su laiko komponentu, užtikrinamu per patikrinamas delsos funkcijas (Verifiable Delay Functions, VDF). Jos dizainas sprendžia tam tikrus įrodymų pakartotinio naudojimo ir šviežių iššūkių generavimo klausimus ir skiriasi nuo klasikinio PoC. PoCX nenaudoja šio su laiku susieto įrodymo modelio; vietoj to jis išlaiko saugykla pagrįstą konsensusą su nuspėjamais intervalais, optimizuotą ilgalaikiam suderinamumui su UTXO ekonomika ir iš Bitcoin kilusiais įrankiais.

**Spacemesh.** Spacemesh siūlo Proof-of-Space-Time (PoST) schemą, naudojančią DAG pagrįstą (tinklelio) tinklo topologiją. Šiame modelyje dalyviai turi periodiškai įrodyti, kad skirta saugykla laikui bėgant lieka nepažeista, užuot rėmęsi vienu iš anksto apskaičiuotu duomenų rinkiniu. PoCX, priešingai, saugyklos įsipareigojimą tikrina tik bloko metu - naudodamas sustiprintus ploto formatus ir griežtą įrodymų validaciją - ir taip išvengia nuolatinių saugyklos įrodymų pridėtinių sąnaudų, išsaugodamas efektyvumą ir decentralizaciją.

---

## 12. Išvada

Bitcoin-PoCX parodo, kad energiją taupantį konsensusą galima integruoti į Bitcoin Core išsaugant Bitcoin saugumo savybes ir ekonominį modelį. Pagrindiniai indėliai: XOR-transpozicijos kodavimas (verčia užpuolikus vienai paieškai apskaičiuoti 4096 nonce ir taip pašalina suspaudimo ataką), laiko lenkimo algoritmas (pasiskirstymo transformacija sumažina bloko laiko dispersiją), kalimo priskyrimo sistema (OP_RETURN pagrįstas delegavimas įgalina baseinų kasimą neperduodant turto saugojimo), dinaminis mastelio keitimas (suderintas su pusėjimais, kad būtų išlaikytos saugumo ribos) ir minimali integracija (funkcijos vėliavėle pažymėtas kodas, izoliuotas atskirame kataloge).

Sistema pagrindiniame tinkle veikia nuo 2026 m. gegužės 3 d. Kasimo galia kyla iš saugyklos talpos, o ne iš maišos galios, todėl energijos sąnaudos sumažėja keliomis eilėmis, kartu išlaikant patikrintą Bitcoin ekonominį modelį.

---

## Literatūra

Bitcoin Core. *Bitcoin Core Repository.* https://github.com/bitcoin/bitcoin

Burstcoin. *Proof of Capacity Technical Documentation.* 2014.

NIST. *SHA-3 Competition: Shabal.* 2008.

Cohen, B., Pietrzak, K. *The Chia Network Blockchain.* 2019.

Spacemesh. *Spacemesh Protocol Documentation.* 2021.

PoC Consortium. *PoCX Framework.* https://github.com/PoC-Consortium/pocx

PoC Consortium. *Bitcoin-PoCX Integration.* https://github.com/PoC-Consortium/bitcoin-pocx

---

## Pakeitimų istorija

### Versija 2.1 (2026 m. gruodis)

**Sušvelnintas apribojimas: coinbase gavėjas.** 2.0 versijoje buvo teigiama, kad galiojantis blokas turi išmokėti savo coinbase efektyviojo pasirašytojo adresui. Šis apribojimas pašalintas dar prieš pagrindinio tinklo paleidimą: pagrindinio tinklo leidime v30.2 (2026 m. gegužės 3 d.) jo nėra, todėl pagrindiniame tinkle jis niekada nebuvo konsensuso taisyklė. Efektyvusis pasirašytojas vis dar turi pasirašyti bloką, tačiau gali nuspręsti, kur keliauja atlygis: pagal numatytuosius nustatymus kalantis mazgas moka vieną išvestį efektyviajam pasirašytojui, o nuo v30.2.2 (2026 m. birželio 12 d.) baseinas gali nurodyti išmokų paskirstymą, kurio likutis atitenka efektyviajam pasirašytojui. Tai leidžia baseinui atsiskaityti su savo dalyviais tiesiogiai coinbase transakcijoje. 4.6 ir 5.3 skirsniai atitinkamai pakeisti.

**Pataisymai.** Šie teiginiai patikslinti, kad atitiktų įgyvendinimą; pats protokolas nepakito:

- Santrauka ir 1 skyrius: Bitcoin-PoCX yra atskira grandinė su savo pradiniu bloku, sukurta Bitcoin Core programinės įrangos atšakos pagrindu.
- 2.2 skirsnis: scoop indeksas parenkamas pagal paties bloko generavimo parašą ir aukštį.
- 4.2 ir 4.3 skirsniai: generavimo parašas išvedamas iš ankstesnio bloko generavimo parašo ir ploto paskyros, nepriklausomai nuo jokio kalimo priskyrimo.
- 4.5 skirsnis: sudėtingumo koregavimui naudojamas išmatuotas laiko tarpas ribojamas nuo pusės iki dvigubos tikslinės reikšmės; apibrėžtas `quality_adj`.
- 4.6 ir 6 skirsniai: priimamas mastelio lygis yra tinklo minimumas arba vienu lygiu aukštesnis.
- 5.1 skirsnis: atšaukimas nutraukia kalimo rakto įgaliojimus ne iš karto, o praėjus atšaukimo atidėjimui; priskyrimą galima atšaukti, kai jis yra aktyvus.
- 7.1 skirsnis: `get_mining_info` pateikia tikslinę kokybę ir dabartinės grandinės viršūnės maišą; `submit_nonce` priima paskyros ID, ploto sėklą, nonce ir mastelio lygį ir grąžina apskaičiuotą kokybę bei laiko lenktą terminą.
- 7.2 skirsnis: planuotojas išsaugo geriausią sprendimą dabartinei grandinės viršūnei.
- 7.3 skirsnis: gynybinį kalimą sužadina konkuruojantis blokas, pastatytas ant to paties pirminio bloko.
- 8.3 skirsnis: bloko laiko žyma gali lenkti validuojančio mazgo laikrodį ne daugiau kaip 15 sekundžių; atskiros ribos praeities kryptimi, išskyrus pirminio bloko laiko žymą, nėra. Laikrodžio įspėjimas lygina vietinį laikrodį su kolegų laikrodžių mediana ir yra tik informacinis.
- 8.4 skirsnis: pastaba apie PoC šeimai nepriklausančius ploto formatus suformuluota atsargiau.
- 10 skyrius: parametrus greitam iteravimui pakoreguoja tik regtest aplinka.

### Versija 2.0 (2025 m. gruodis)

Pirmasis paskelbimas, kaip juodraštis. Pagrindinio tinklo būsena pridėta po paleidimo 2026 m. gegužės 3 d.

---

- **Licencija**: MIT
- **Organizacija**: Proof of Capacity Consortium
- **Būsena**: Pagrindinis tinklas veikia (nuo 2026 m. gegužės 3 d.)
