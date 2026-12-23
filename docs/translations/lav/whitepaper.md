# Bitcoin-PoCX: Energoefektīvs konsenss Bitcoin Core platformai

- **Versija**: 2.1
- **Datums**: 2026. gada decembris
- **Organizācija**: Proof of Capacity Consortium

---

## Kopsavilkums

Bitcoin darba pierādījuma (Proof-of-Work, PoW) konsenss nodrošina stabilu drošību, taču patērē ievērojamu enerģijas daudzumu nepārtrauktu reāllaika jaucējvērtību aprēķinu dēļ. Mēs prezentējam Bitcoin-PoCX — jaunu ķēdi, kas būvēta uz Bitcoin Core atzarojuma un aizstāj PoW ar ietilpības pierādījumu (Proof of Capacity, PoC), kur racēji plotēšanas laikā iepriekš aprēķina lielas jaucējvērtību kopas un saglabā tās diskā, bet pēc tam rok, izpildot vieglus meklējumus, nevis nepārtrauktu jaukšanu. Pārvietojot aprēķinus no rakšanas posma uz vienreizēju plotēšanas posmu, Bitcoin-PoCX būtiski samazina enerģijas patēriņu, vienlaikus ļaujot rakt ar standarta aparatūru, pazeminot dalības barjeru un mazinot centralizācijas spiedienu, kas raksturīgs ASIC dominētai PoW ekosistēmai, saglabājot Bitcoin drošības pieņēmumus un ekonomisko uzvedību.

Mūsu implementācija ievieš vairākas būtiskas inovācijas:
(1) Nostiprinātu plota formātu, kas novērš visus zināmos laika-atmiņas kompromisa uzbrukumus esošajās PoC sistēmās, nodrošinot, ka efektīvā rakšanas jauda paliek stingri proporcionāla atvēlētajai krātuves ietilpībai;
(2) Time Bending algoritmu, kas transformē termiņu sadalījumus no eksponenciālā uz Weibull (forma k=3) sadalījumu, samazinot bloku laika dispersiju, nemainot vidējo vērtību;
(3) OP_RETURN balstītu kalšanas piešķīrumu mehānismu, kas nodrošina nekustodālu pūla rakšanu; un
(4) Dinamisku mērogošanu, kas palielina plotu ģenerēšanas grūtību saskaņā ar halvingu grafiku, lai uzturētu ilgtermiņa drošības rezerves, aparatūrai attīstoties.

Bitcoin-PoCX saglabā Bitcoin Core arhitektūru ar minimālām, funkciju karodziņiem kontrolētām modifikācijām, izolējot PoC loģiku no esošā konsensa koda. Sistēma saglabā Bitcoin monetāro politiku, mērķējot uz 120 sekunžu bloku intervālu un pielāgojot bloka subsīdiju līdz 10 BTCX. Samazinātā subsīdija kompensē piecu reižu palielināto bloku biežumu, saglabājot ilgtermiņa emisijas likmi saskaņā ar Bitcoin sākotnējo grafiku un uzturot ~21 miljona maksimālo piedāvājumu.

---

## 1. Ievads

### 1.1 Motivācija

Bitcoin darba pierādījuma (PoW) konsenss ir pierādījis savu drošību vairāk nekā desmit gadu garumā, taču ar būtiskām izmaksām: racējiem nepārtraukti jāpatērē skaitļošanas resursi, kas rada augstu enerģijas patēriņu. Papildus efektivitātes jautājumiem pastāv plašāka motivācija: alternatīvu konsensa mehānismu izpēte, kas saglabā drošību, vienlaikus pazeminot dalības barjeru. PoC ļauj praktiski jebkuram ar standarta krātuves aparatūru efektīvi veikt rakšanu, samazinot centralizācijas spiedienu, kas vērojams ASIC dominētā PoW rakšanā.

Ietilpības pierādījums (PoC) to panāk, iegūstot rakšanas jaudu no atvēlētās krātuves, nevis no nepārtrauktas skaitļošanas. Racēji vienreizējā plotēšanas posmā iepriekš aprēķina lielas jaucējvērtību kopas un saglabā tās diskā kā plotus. Pēc tam rakšana sastāv no viegliem meklējumiem, krasi samazinot enerģijas patēriņu, vienlaikus saglabājot uz resursiem balstīta konsensa drošības pieņēmumus.

### 1.2 Integrācija ar Bitcoin Core

Bitcoin-PoCX integrē PoC konsensu Bitcoin Core programmatūrā, nevis veido jaunu mezgla implementāciju. Tā ir atsevišķa ķēde ar savu ģenēzes bloku. Šī pieeja izmanto Bitcoin Core pārbaudīto drošību, nobriedušo tīkla steku un plaši pieņemtos rīkus, vienlaikus saglabājot modifikācijas minimālas un kontrolētas ar funkciju karodziņiem. PoC loģika ir izolēta no esošā konsensa koda, nodrošinot, ka pamata funkcionalitāte — bloku validācija, maciņa operācijas, darījumu formāti — paliek lielākoties nemainīta.

### 1.3 Projektēšanas mērķi

**Drošība**: Saglabāt Bitcoin līmeņa stabilitāti; uzbrukumiem nepieciešama vairākuma krātuves ietilpība.

**Efektivitāte**: Samazināt nepārtraukto skaitļošanas slodzi līdz diska I/O līmenim.

**Pieejamība**: Nodrošināt rakšanu ar standarta aparatūru, pazeminot ienākšanas barjeras.

**Minimāla integrācija**: Ieviest PoC konsensu ar minimālu modifikāciju pēdu.

---

## 2. Priekšvēsture: Ietilpības pierādījums

### 2.1 Vēsture

Ietilpības pierādījumu (PoC) 2014. gadā ieviesa Burstcoin kā energoefektīvu alternatīvu darba pierādījumam (PoW). Burstcoin demonstrēja, ka rakšanas jaudu var iegūt no atvēlētas krātuves, nevis no nepārtrauktas reāllaika jaukšanas: racēji vienreiz iepriekš aprēķināja lielas datu kopas ("plotus") un pēc tam raka, nolasot nelielas, fiksētas to daļas.

Agrīnās PoC implementācijas pierādīja koncepta dzīvotspēju, taču atklāja arī to, ka plota formāts un kriptogrāfiskā struktūra ir kritiski drošībai. Vairāki laika-atmiņas kompromisi ļāva uzbrucējiem efektīvi veikt rakšanu ar mazāku krātuvi nekā godīgiem dalībniekiem. Tas uzsvēra, ka PoC drošība balstās uz plota projektējumu — ne tikai uz krātuves izmantošanu kā resursu.

Burstcoin mantojums nostiprināja PoC kā praktisku konsensa mehānismu un nodrošināja pamatu, uz kura balstās PoCX.

### 2.2 Pamatkoncepcijas

PoC rakšana balstās uz lieliem, iepriekš aprēķinātiem plotfailiem, kas glabājas diskā. Šie ploti satur "iesaldētu skaitļošanu": dārga jaukšana tiek veikta vienreiz plotēšanas laikā, un rakšana pēc tam sastāv no viegliem diska nolasījumiem un vienkāršas verifikācijas. Pamatkomponenti ietver:

**Nonce:**
Plota datu pamatvienība. Katra nonce satur 4096 scoopus (kopā 256 KiB), kas ģenerēti ar Shabal256 no racēja adreses un nonces indeksa.

**Scoops:**
64 baitu segments nonces iekšienē. Katram blokam tīkls deterministiski izvēlas scoopa indeksu (0–4095), balstoties uz bloka ģenerēšanas parakstu un augstumu. No katras nonces jānolasa tikai šis scoops.

**Ģenerēšanas paraksts:**
256 bitu vērtība, kas iegūta no iepriekšējā bloka. Tā nodrošina entropiju scoopa izvēlei un neļauj racējiem paredzēt nākotnes scoopu indeksus.

**Warps:**
Strukturāla 4096 nonču grupa (1 GiB). Warpi ir būtiska vienība pret kompresiju izturīgiem plotu formātiem.

### 2.3 Rakšanas process un kvalitātes konveijers

PoC rakšana sastāv no vienreizēja plotēšanas soļa un vieglas katram blokam paredzētas rutīnas:

**Vienreizēja uzstādīšana:**
- Plota ģenerēšana: Aprēķināt nonces ar Shabal256 un ierakstīt tās diskā.

**Katram blokam paredzēta rakšana:**
- Scoopa izvēle: Noteikt scoopa indeksu no ģenerēšanas paraksta.
- Plota skenēšana: Nolasīt šo scoopu no visām noncēm racēja plotos.

**Kvalitātes konveijers:**
- Neapstrādāta kvalitāte: Jaukt katru scoopu kopā ar ģenerēšanas parakstu, izmantojot Shabal256Lite, lai iegūtu 64 bitu kvalitātes vērtību (zemāka ir labāka).
- Termiņš: Konvertēt kvalitāti termiņā, izmantojot bāzes mērķi (grūtībai pielāgotu parametru, kas nodrošina, ka tīkls sasniedz mērķa bloku intervālu): `deadline = quality / base_target`
- Liektais termiņš: Pielietot Time Bending transformāciju, lai samazinātu dispersiju, saglabājot paredzamo bloka laiku.

**Bloka kalšana:**
Racējs ar īsāko (liekto) termiņu kaļ nākamo bloku, kad šis laiks ir pagājis.

Atšķirībā no PoW, gandrīz visa skaitļošana notiek plotēšanas laikā; aktīvā rakšana galvenokārt ir diska ierobežota un ļoti zemas jaudas.

### 2.4 Zināmās ievainojamības iepriekšējās sistēmās

**POC1 sadalījuma kļūda:**
Sākotnējam Burstcoin POC1 formātam bija strukturāla novirze: zema indeksa scoopus bija ievērojami lētāk pārrēķināt lidojumā nekā augsta indeksa scoopus. Tas ieviesa nevienmērīgu laika-atmiņas kompromisu, ļaujot uzbrucējiem samazināt nepieciešamo krātuvi šiem scoopiem un laužot pieņēmumu, ka visi iepriekš aprēķinātie dati bija vienlīdz dārgi.

**XOR kompresijas uzbrukums (POC2):**
POC2 sistēmā uzbrucējs var paņemt jebkuru 8192 nonču kopu un sadalīt to divās grupās pa 4096 noncēm (A un B). Tā vietā, lai glabātu abas grupas, uzbrucējs glabā tikai atvasinātu struktūru: `A ⊕ transpose(B)`, kur transpozīcija apmaina scoopu un nonču indeksus — B grupas nonces N scoops S kļūst par nonces S scoopu N.

Rakšanas laikā, kad nepieciešams nonces N scoops S, uzbrucējs to rekonstruē:
1. Nolasot saglabāto XOR vērtību pozīcijā (S, N)
2. Aprēķinot nonci N no A grupas, lai iegūtu scoopu S
3. Aprēķinot nonci S no B grupas, lai iegūtu transponēto scoopu N
4. Veicot XOR visām trim vērtībām, lai atgūtu oriģinālo 64 baitu scoopu

Tas samazina krātuvi par 50%, prasot tikai divus nonču aprēķinus katrā meklējumā — izmaksas, kas ir krietni zem sliekšņa, kas nepieciešams pilnas iepriekšaprēķināšanas nodrošināšanai. Uzbrukums ir iespējams, jo rindas aprēķināšana (viena nonce, 4096 scoopi) ir lēta, turpretī kolonnas aprēķināšana (viens scoops pāri 4096 noncēm) prasītu visu nonču atjaunošanu. Transpozīcijas struktūra atsedz šo nelīdzsvarotību.

Tas demonstrēja nepieciešamību pēc plota formāta, kas novērš šādu strukturētu rekombināciju un likvidē pamatā esošo laika-atmiņas kompromisu. 3.3. sadaļā aprakstīts, kā PoCX risina un novērš šo vājību.

### 2.5 Pāreja uz PoCX

Agrāko PoC sistēmu ierobežojumi skaidri parādīja, ka droša, godīga un decentralizēta krātuves rakšana ir atkarīga no rūpīgi inženierētām plota struktūrām. Bitcoin-PoCX risina šīs problēmas ar nostiprinātu plota formātu, uzlabotu termiņu sadalījumu un mehānismiem decentralizētai pūla rakšanai — aprakstīti nākamajā sadaļā.

---

## 3. PoCX plota formāts

### 3.1 Pamata nonces konstrukcija

Nonce ir 256 KiB datu struktūra, kas deterministiski iegūta no trim parametriem: 20 baitu adreses slodzes, 32 baitu sēklas un 64 bitu nonces indeksa.

Konstrukcija sākas, apvienojot šīs ievades un jaucot tās ar Shabal256, lai iegūtu sākotnējo jaucējvērtību. Šī jaucējvērtība kalpo kā sākumpunkts iteratīvam paplašināšanas procesam: Shabal256 tiek pielietots atkārtoti, katram solim atkarīgam no iepriekš ģenerētiem datiem, līdz viss 256 KiB buferis ir aizpildīts. Šis ķēdētais process atspoguļo skaitļošanas darbu, kas veikts plotēšanas laikā.

Beigu difūzijas solis jauc pabeigto buferi un veic XOR rezultātam pāri visiem baitiem. Tas nodrošina, ka viss buferis ir ticis aprēķināts un ka racēji nevar saīsināt aprēķinu. Pēc tam tiek pielietota POC2 pārkārtošana (shuffle), apmainot katra scoopa apakšējo un augšējo pusi, lai garantētu, ka visi scoopi prasa ekvivalentu skaitļošanas piepūli.

Galīgā nonce sastāv no 4096 scoopiem pa 64 baitiem katrs un veido pamatvienību, ko izmanto rakšanā.

### 3.2 SIMD izlīdzināts plota izkārtojums

Lai maksimizētu caurlaidspēju uz mūsdienu aparatūras, PoCX organizē nonču datus diskā, lai atvieglotu vektorizētu apstrādi. Tā vietā, lai glabātu katru nonci secīgi, PoCX novieto blakus atbilstošos 4 baitu vārdus no vairākām secīgām noncēm. Tas ļauj vienai atmiņas ielādei nodrošināt datus visām SIMD joslām, minimizējot kešatmiņas netrāpījumus un novēršot izkliedēšanas-savākšanas pieskaitāmās izmaksas.

```
Tradicionāls izkārtojums:
Nonce0: [W0][W1][W2][W3]...
Nonce1: [W0][W1][W2][W3]...
Nonce2: [W0][W1][W2][W3]...

PoCX SIMD izkārtojums:
Word0: [N0][N1][N2]...[N15]
Word1: [N0][N1][N2]...[N15]
Word2: [N0][N1][N2]...[N15]
```

Šis izkārtojums sniedz labumu gan CPU, gan GPU racējiem, nodrošinot augstas caurlaidspējas, paralēlu scoopu novērtēšanu, vienlaikus saglabājot vienkāršu skalāru piekļuves modeli konsensa verifikācijai. Tas nodrošina, ka rakšanu ierobežo krātuves joslas platums, nevis CPU skaitļošana, uzturot Proof of Capacity zemas jaudas dabu.

### 3.3 Warpa struktūra un XOR-transpozīcijas kodēšana

Warps ir PoCX pamata krātuves vienība, kas sastāv no 4096 noncēm (1 GiB). Nekompresētais formāts, saukts par X0, satur pamata nonces tieši tādas, kā tās iegūtas ar 3.1. sadaļā aprakstīto konstrukciju.

**XOR-transpozīcijas kodēšana (X1)**

Lai novērstu strukturālus laika-atmiņas kompromisus, kas bija agrākajās PoC sistēmās, PoCX iegūst nostiprinātu rakšanas formātu X1, pielietojot XOR-transpozīcijas kodēšanu X0 warpu pāriem.

Lai konstruētu nonces N scoopu S X1 warpā:

1. Paņemt nonces N scoopu S no pirmā X0 warpa (tiešā pozīcija)
2. Paņemt nonces S scoopu N no otrā X0 warpa (transponētā pozīcija)
3. Veikt XOR abām 64 baitu vērtībām, lai iegūtu X1 scoopu

Transpozīcijas solis apmaina scoopu un nonču indeksus. Matricas izteiksmē — kur rindas attēlo scoopus un kolonnas attēlo nonces — tas apvieno elementu pozīcijā (S, N) pirmajā warpā ar elementu (N, S) otrajā.

**Kāpēc tas novērš kompresijas uzbrukuma virsmu**

XOR-transpozīcija savstarpēji saslēdz katru scoopu ar veselu pamatā esošo X0 datu rindu un veselu kolonnu. Viena X1 scoopa atgūšana tāpēc prasa piekļuvi datiem, kas aptver visus 4096 scoopu indeksus. Jebkurš mēģinājums aprēķināt trūkstošos datus prasītu 4096 pilnu nonču atjaunošanu, nevis vienas nonces — likvidējot asimetrisko izmaksu struktūru, ko izmantoja XOR uzbrukums POC2 (2.4. sadaļa).

Rezultātā pilna X1 warpa glabāšana kļūst par vienīgo skaitļošanas ziņā dzīvotspējīgo stratēģiju racējiem, aizverot laika-atmiņas kompromisu, ko izmantoja iepriekšējie dizaini.

### 3.4 Diska izkārtojums

PoCX plotfaili sastāv no daudziem secīgiem X1 warpiem. Lai maksimizētu operacionālo efektivitāti rakšanas laikā, dati katrā failā ir organizēti pēc scoopiem: visi scoopa 0 dati no katra warpa tiek glabāti secīgi, kam seko visi scoopa 1 dati, un tā tālāk līdz scoopam 4095.

Šī **scoopu secīgā kārtošana** ļauj racējiem nolasīt pilnus datus, kas nepieciešami izvēlētajam scoopam, vienā secīgā diska piekļuvē, minimizējot meklēšanas laikus un maksimizējot caurlaidspēju uz standarta krātuves ierīcēm.

Kopā ar 3.3. sadaļas XOR-transpozīcijas kodēšanu šis izkārtojums nodrošina, ka fails ir gan **strukturāli nostiprināts**, gan **operacionāli efektīvs**: secīga scoopu kārtošana atbalsta optimālu diska I/O, bet SIMD izlīdzināti atmiņas izkārtojumi (skatīt 3.2. sadaļu) nodrošina augstas caurlaidspējas, paralēlu scoopu novērtēšanu.

### 3.5 Darba pierādījuma mērogošana (Xn)

PoCX implementē mērogojamu iepriekšaprēķināšanu caur mērogošanas līmeņu koncepciju, apzīmētu kā Xn, lai pielāgotos aparatūras veiktspējas attīstībai. Sākotnējais X1 formāts atspoguļo pirmo XOR-transpozīcijas nostiprināto warpa struktūru.

Katrs mērogošanas līmenis Xn eksponenciāli palielina katrā warpā iegulto darba pierādījumu salīdzinājumā ar X1: darbs, kas nepieciešams līmenī Xn, ir 2^(n-1) reižu lielāks nekā X1. Pāreja no Xn uz Xn+1 operacionāli ir ekvivalenta XOR pielietošanai pāri blakus esošu warpu pāriem, pakāpeniski ieguldot vairāk darba pierādījuma, nemainot pamatā esošo plota izmēru.

Esošos plotfailus, kas izveidoti zemākos mērogošanas līmeņos, joprojām var izmantot rakšanai, taču tie proporcionāli sniedz mazāku darbu bloku ģenerēšanā, atspoguļojot to zemāko iegulto darba pierādījumu. Šis mehānisms nodrošina, ka PoCX ploti laika gaitā paliek droši, elastīgi un ekonomiski līdzsvaroti.

### 3.6 Sēklas funkcionalitāte

Sēklas parametrs ļauj vienai adresei izveidot vairākus nepārklājošus plotus bez manuālas koordinācijas.

**Problēma (POC2)**: Racējiem bija manuāli jāizseko nonču diapazoni dažādos plotfailos, lai izvairītos no pārklāšanās. Pārklājošās nonces tērē krātuvi, nepalielinot rakšanas jaudu.

**Risinājums**: Katrs `(adrese, sēkla)` pāris definē neatkarīgu atslēgtelpu. Ploti ar dažādām sēklām nekad nepārklājas neatkarīgi no nonču diapazoniem. Racēji var brīvi veidot plotus bez koordinācijas.

---

## 4. Ietilpības pierādījuma konsenss

PoCX paplašina Bitcoin Nakamoto konsensu ar krātuvei piesaistītu pierādījuma mehānismu. Tā vietā, lai tērētu enerģiju atkārtotai jaukšanai, racēji iepriekš sagatavo lielus daudzumus iepriekš aprēķinātu datu — plotus — diskā. Bloka ģenerēšanas laikā viņiem jāatrod neliela, neprognozējama šo datu daļa un jāpārveido tā pierādījumā. Racējs, kurš nodrošina labāko pierādījumu paredzētajā laika logā, iegūst tiesības kalt nākamo bloku.

Šajā nodaļā aprakstīts, kā PoCX strukturē bloka metadatus, iegūst neprognozējamību un pārveido statisku krātuvi drošā, zemas dispersijas konsensa mehānismā.

### 4.1 Bloka struktūra

PoCX saglabā pazīstamo Bitcoin stila bloka galveni, bet ievieš papildu konsensa laukus, kas nepieciešami uz ietilpību balstītai rakšanai. Šie lauki kopā sasaista bloku ar racēja saglabāto plotu, tīkla grūtību un kriptogrāfisko entropiju, kas definē katru rakšanas izaicinājumu.

Augstā līmenī PoCX bloks satur: bloka augstumu, kas ierakstīts tieši, lai vienkāršotu kontekstuālu validāciju; ģenerēšanas parakstu, svaigas entropijas avotu, kas saista katru bloku ar tā priekšteci; bāzes mērķi, kas atspoguļo tīkla grūtību apgrieztā formā (augstākas vērtības atbilst vieglākai rakšanai); PoCX pierādījumu, kas identificē racēja plotu, plota mērogošanas līmeni, izvēlēto nonci un no tās iegūto kvalitāti; un parakstīšanas atslēgu un parakstu, kas pierāda kontroli pār ietilpību, kas izmantota bloka kalšanai (vai pār piešķirto kalšanas atslēgu).

Pierādījums iegulst visu konsensa ziņā būtisko informāciju, kas nepieciešama validatoriem, lai pārrēķinātu izaicinājumu, verificētu izvēlēto scoopu un apstiprinātu rezultējošo kvalitāti. Paplašinot, nevis pārprojektējot bloka struktūru, PoCX paliek konceptuāli saskaņots ar Bitcoin, vienlaikus nodrošinot fundamentāli atšķirīgu rakšanas darba avotu.

### 4.2 Ģenerēšanas parakstu ķēde

Ģenerēšanas paraksts nodrošina neprognozējamību, kas nepieciešama drošai Proof of Capacity rakšanai. Katrs bloks iegūst savu ģenerēšanas parakstu no iepriekšējā bloka ģenerēšanas paraksta un plota konta, nodrošinot, ka racēji nevar paredzēt nākotnes izaicinājumus vai iepriekš aprēķināt izdevīgus plota reģionus:

`generationSignature[n] = dSHA256(generationSignature[n-1] || account_id[n-1])`

Kur `account_id` ir iepriekšējā bloka pierādījumā ierakstītais plota konts — plota īpašnieka publiskās atslēgas 20 baitu HASH160, kas nav atkarīgs no kalšanas piešķīruma. Tas rada secību kriptogrāfiski stipru, no racēja atkarīgu entropijas vērtību. Tā kā racēja konta ID nav zināms, līdz iepriekšējais bloks ir publicēts, neviens dalībnieks nevar paredzēt nākotnes scoopu izvēles. Tas novērš selektīvu iepriekšaprēķināšanu vai stratēģisku plotēšanu un nodrošina, ka katrs bloks ievieš patiesi svaigu rakšanas darbu.

### 4.3 Kalšanas process

Rakšana PoCX sastāv no saglabāto datu pārveidošanas pierādījumā, kas pilnībā vadīts no ģenerēšanas paraksta. Lai gan process ir deterministisks, paraksta neprognozējamība nodrošina, ka racēji nevar sagatavoties iepriekš un tiem atkārtoti jāpiekļūst saviem saglabātajiem plotiem.

**Izaicinājuma atvasināšana (scoopa izvēle):** Racējs jauc pašreizējo ģenerēšanas parakstu kopā ar bloka augstumu, lai iegūtu scoopa indeksu diapazonā 0–4095. Šis indekss nosaka, kurš 64 baitu segments no katras saglabātās nonces piedalās pierādījumā. Tā kā ģenerēšanas paraksts ir atkarīgs no iepriekšējā bloka plota konta, scoopa izvēle kļūst zināma tikai bloka publicēšanas brīdī.

**Pierādījuma novērtēšana (kvalitātes aprēķins):** Katrai noncei plotā racējs izgūst izvēlēto scoopu un jauc to kopā ar ģenerēšanas parakstu, lai iegūtu kvalitāti — 64 bitu vērtību, kuras lielums nosaka racēja konkurētspēju. Zemāka kvalitāte atbilst labākam pierādījumam.

**Termiņa formēšana (Time Bending):** Neapstrādātais termiņš ir proporcionāls kvalitātei un apgriezti proporcionāls bāzes mērķim. Mantotajos PoC dizainos šie termiņi sekoja ļoti šķībi eksponenciālam sadalījumam, radot garās astes aizkaves, kas nesniedza papildu drošību. PoCX transformē neapstrādāto termiņu, izmantojot Time Bending (4.4. sadaļa), samazinot dispersiju un nodrošinot prognozējamus bloku intervālus. Kad liektais termiņš beidzas, racējs kaļ bloku, ieguldot tajā pierādījumu un parakstot to ar efektīvo kalšanas atslēgu.

### 4.4 Time Bending

Proof of Capacity rada eksponenciāli sadalītus termiņus. Pēc īsa perioda — parasti dažas desmitiem sekundes — katrs racējs jau ir identificējis savu labāko pierādījumu, un jebkurš papildu gaidīšanas laiks sniedz tikai latentumu, nevis drošību.

Time Bending pārveido sadalījumu, pielietojot kubsaknes transformāciju:

`deadline_bended = scale × (raw_quality / base_target)^(1/3)`

Kur `scale = block_time / (block_time^(1/3) × Γ(4/3))` un `Γ(4/3) ≈ 0.893`. Gamma normalizācija nodrošina, ka paredzamais bloka laiks (120 sekundes) tiek saglabāts, vienlaikus dramatiski samazinot dispersiju. Īsie termiņi tiek paplašināti, uzlabojot bloku izplatīšanos un tīkla drošību. Garie termiņi tiek saspiesti, novēršot izņēmumus no ķēdes aizkavēšanas.

![Bloka laika sadalījumi](../../blocktime_distributions.svg)

Time Bending saglabā pamatā esošā pierādījuma informatīvo saturu. Tas nemodificē konkurētspēju starp racējiem; tas tikai pārdala gaidīšanas laiku, lai radītu gludākus, prognozējamākus bloku intervālus. Implementācija izmanto fiksēta punkta aritmētiku (Q42 formāts) un 256 bitu veselus skaitļus, lai nodrošinātu deterministiskus rezultātus visās platformās.

### 4.5 Grūtības pielāgošana

PoCX regulē bloku ražošanu, izmantojot bāzes mērķi — apgrieztu grūtības mēru. Paredzamais bloka laiks ir proporcionāls attiecībai `quality / base_target`, tāpēc bāzes mērķa palielināšana paātrina bloku veidošanu, bet tā samazināšana palēnina ķēdi.

Grūtība tiek pielāgota katrā blokā, izmantojot 24 bloku ritošo logu. Faktiskais laika posms tiek aprēķināts kā hibrīda korekcija: `actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)`, kur `quality_adj` ir katra bloka neapstrādātais termiņš (`quality / base_target`), kompensējot Time Bending ietekmi uz novērotajiem bloku laikiem. Šī biežā pielāgošana ir nepieciešama, jo krātuves ietilpību var pievienot vai noņemt ātri — atšķirībā no Bitcoin jaucējjaudas, kas mainās lēnāk.

Pielāgošana seko diviem vadošajiem ierobežojumiem: **Pakāpeniskums** — izmērītais laika posms tiek ierobežots robežās no puses līdz divkāršam mērķa laika posmam, un katram blokam izmaiņas ir ierobežotas (±20% maksimums), lai izvairītos no svārstībām vai manipulācijām; **Nostiprināšana** — bāzes mērķis nevar pārsniegt savu ģenēzes vērtību, novēršot tīkla grūtības pazemināšanu zem sākotnējiem drošības pieņēmumiem.

### 4.6 Bloka derīgums

Bloks PoCX ir derīgs, kad tas uzrāda verificējamu no krātuves iegūtu pierādījumu, kas saskan ar konsensa stāvokli. Validatori neatkarīgi pārrēķina scoopa izvēli, iegūst paredzamo kvalitāti no iesniegtās nonces un plota metadatiem, pielieto Time Bending transformāciju un apstiprina, ka racējam bija tiesības kalt bloku deklarētajā laikā.

Konkrēti, derīgam blokam nepieciešams: termiņš kopš vecākbloka ir beidzies; iesniegtā kvalitāte sakrīt ar aprēķināto kvalitāti pierādījumam; mērogošanas līmenis ir pieņemtajā diapazonā (tīkla minimums vai vienu līmeni augstāk); ģenerēšanas paraksts sakrīt ar paredzamo vērtību; bāzes mērķis sakrīt ar paredzamo vērtību; un bloka paraksts nāk no efektīvā parakstītāja. Coinbase saņēmējs nav šo noteikumu daļa: pēc noklusējuma kalšanas mezgls maksā vienu izvadi efektīvajam parakstītājam, un pūls tā vietā var norādīt izmaksu sadalījumu, kura atlikums nonāk pie efektīvā parakstītāja.

---

## 5. Kalšanas piešķīrumi

### 5.1 Motivācija

Kalšanas piešķīrumi ļauj plotu īpašniekiem deleģēt bloku kalšanas pilnvaras, nekad nenododot savu plotu īpašumtiesības. Šis mehānisms nodrošina pūla rakšanu un aukstās glabāšanas iestatījumus, vienlaikus saglabājot PoCX drošības garantijas.

Pūla rakšanā plotu īpašnieki var pilnvarot pūlu kalt blokus viņu vārdā. Pūls komplektē blokus un sadala atlīdzības, bet tas nekad neiegūst turējuma tiesības pār pašiem plotiem. Deleģēšana ir atsaucama, tiklīdz piešķīrums ir aktīvs, un plotu īpašnieki paliek brīvi pamest pūlu vai mainīt konfigurācijas bez plotēšanas atkārtošanas.

Piešķīrumi arī atbalsta skaidru nodalījumu starp aukstajām un karstajām atslēgām. Privātā atslēga, kas kontrolē plotu, var palikt bezsaistē, kamēr atsevišķa kalšanas atslēga — kas glabājas tiešsaistes mašīnā — veido blokus. Tādējādi kalšanas atslēgas kompromitēšana apdraud tikai kalšanas pilnvaras, nevis īpašumtiesības. Plots paliek drošībā, un piešķīrumu var atsaukt, un tas izbeidz kalšanas atslēgas pilnvaras, tiklīdz ir pagājusi atsaukšanas aizkave.

Tādējādi kalšanas piešķīrumi nodrošina operacionālu elastību, vienlaikus uzturot principu, ka kontrole pār saglabāto ietilpību nekad nedrīkst tikt nodota starpniekiem.

### 5.2 Piešķīrumu protokols

Piešķīrumi tiek deklarēti ar OP_RETURN darījumiem, lai izvairītos no nevajadzīgas UTXO kopas pieauguma. Piešķīruma darījums norāda plota adresi un kalšanas adresi, kas ir pilnvarota veidot blokus, izmantojot šī plota ietilpību. Atsaukšanas darījums satur tikai plota adresi. Abos gadījumos plota īpašnieks pierāda kontroli, parakstot darījuma tērēšanas ievadi.

Katrs piešķīrums iziet labi definētu stāvokļu secību (UNASSIGNED, ASSIGNING, ASSIGNED, REVOKING, REVOKED). Pēc piešķīruma darījuma apstiprināšanas sistēma ieiet īsā aktivizācijas fāzē. Šī aizkave — 30 bloki, aptuveni viena stunda — nodrošina stabilitāti bloku sacensību laikā un novērš pretrunīgu ātru kalšanas identitāšu pārslēgšanu. Kad šis aktivizācijas periods beidzas, piešķīrums kļūst aktīvs un paliek tāds, līdz plota īpašnieks izsniedz atsaukšanu.

Atsaukšanas pāriet ilgākā aizkaves periodā — 720 bloki, aptuveni viena diena. Šajā laikā iepriekšējā kalšanas adrese paliek aktīva. Šī garākā aizkave nodrošina operacionālu stabilitāti pūliem, novēršot stratēģisku "piešķīrumu lēkāšanu" un dodot infrastruktūras nodrošinātājiem pietiekamu noteiktību efektīvai darbībai. Pēc atsaukšanas aizkaves beigām atsaukšana ir pabeigta, un plota īpašnieks ir brīvs noteikt jaunu kalšanas atslēgu.

Piešķīrumu stāvoklis tiek uzturēts konsensa slāņa struktūrā paralēli UTXO kopai un atbalsta atcelšanas datus drošai ķēdes reorganizāciju apstrādei.

### 5.3 Validācijas noteikumi

Katram blokam validatori nosaka efektīvo parakstītāju — adresi, kurai jāparaksta bloks un kura pēc noklusējuma saņem coinbase atlīdzību. Šis parakstītājs ir atkarīgs tikai no piešķīruma stāvokļa bloka augstumā.

Ja piešķīruma nav vai piešķīrums vēl nav pabeidzis savu aktivizācijas fāzi, plota īpašnieks paliek efektīvais parakstītājs. Kad piešķīrums kļūst aktīvs, piešķirtajai kalšanas adresei ir jāparaksta. Atsaukšanas laikā kalšanas adrese turpina parakstīt, līdz atsaukšanas aizkave beidzas. Tikai tad pilnvaras atgriežas pie plota īpašnieka.

Validatori nodrošina, ka bloka paraksts ir izveidots no efektīvā parakstītāja un ka visas pārejas seko noteiktajām aktivizācijas un atsaukšanas aizkavēm. Coinbase saņēmēju konsenss nepārbauda: pēc noklusējuma kalšanas mezgls maksā vienu izvadi efektīvajam parakstītājam, un neobligāts izmaksu sadalījums var uzskaitīt papildu izvades, bet atlikums nonāk pie efektīvā parakstītāja. Tikai plota īpašnieks var izveidot vai atsaukt piešķīrumus; kalšanas atslēgas nevar modificēt vai paplašināt savas atļaujas.

Tādējādi kalšanas piešķīrumi ievieš elastīgu deleģēšanu bez uzticēšanās ieviešanas. Pamatā esošās ietilpības īpašumtiesības vienmēr paliek kriptogrāfiski piesaistītas plota īpašniekam, kamēr kalšanas pilnvaras var tikt deleģētas, rotētas vai atsauktas atbilstoši operacionālajām vajadzībām.

---

## 6. Dinamiskā mērogošana

Aparatūrai attīstoties, plotu aprēķināšanas izmaksas samazinās salīdzinājumā ar iepriekš aprēķinātā darba nolasīšanu no diska. Bez pretpasākumiem uzbrucēji galu galā varētu ģenerēt pierādījumus lidojumā ātrāk nekā racēji, kas lasa saglabāto darbu, graujot Proof of Capacity drošības modeli.

Lai saglabātu paredzēto drošības rezervi, PoCX implementē mērogošanas grafiku: minimālais nepieciešamais mērogošanas līmenis plotiem laika gaitā pieaug. Katrs mērogošanas līmenis Xn, kā aprakstīts 3.5. sadaļā, iegulst eksponenciāli vairāk darba pierādījuma plota struktūrā, nodrošinot, ka racēji turpina atvēlēt būtiskus krātuves resursus pat tad, kad skaitļošana kļūst lētāka.

Grafiks ir saskaņots ar tīkla ekonomiskajiem stimuliem, it īpaši bloka atlīdzības halvingiem. Atlīdzībai par bloku samazinoties, minimālais līmenis pakāpeniski pieaug, saglabājot līdzsvaru starp plotēšanas piepūli un rakšanas potenciālu:

| Periods | Gadi | Halvingi | Min. mērogošana | Plota darbs (salīdzinājumā ar POC2 bāzlīniju) |
|---------|------|-----------|-----------------|------------------------|
| Ēra 0 | 0-4 | 0 | X1 | 2× POC2 |
| Ēra 1 | 4-12 | 1-2 | X2 | 4× POC2 |
| Ēra 2 | 12-28 | 3-6 | X3 | 8× POC2 |
| Ēra 3 | 28-60 | 7-14 | X4 | 16× POC2 |
| Ēra 4 | 60-124 | 15-30 | X5 | 32× POC2 |
| Ēra 5 | 124+ | 31+ | X6 | 64× POC2 |

Reizinātāja kolonna ir izteikta attiecībā pret nenostiprināto **POC2** bāzlīniju. Tā kā nostiprinātais X1 formāts jau iegulst 2× POC2 darbu, līmenis Xn ir vienāds ar 2ⁿ × POC2 — ekvivalenti 2^(n-1) × X1, atbilstoši 3.5. sadaļas līmeņu definīcijai.

Racēji pēc izvēles var sagatavot plotus, kas pārsniedz pašreizējo minimumu par vienu līmeni, ļaujot viņiem plānot uz priekšu un izvairīties no tūlītējiem jauninājumiem, kad tīkls pāriet uz nākamo ēru. Šis neobligātais solis nesniedz papildu priekšrocības bloka varbūtības ziņā — tas tikai ļauj gludāku operacionālu pāreju.

Bloki, kas satur pierādījumus zem minimālā mērogošanas līmeņa to augstumam vai vairāk nekā vienu līmeni virs tā, tiek uzskatīti par nederīgiem. Validatori pārbauda deklarēto mērogošanas līmeni pierādījumā pret pašreizējo tīkla prasību konsensa validācijas laikā, nodrošinot, ka visi iesaistītie racēji atbilst mainīgajām drošības prasībām.

---

## 7. Rakšanas arhitektūra

PoCX nodala konsensa kritiskās operācijas no resursu ietilpīgajiem rakšanas uzdevumiem, nodrošinot gan drošību, gan efektivitāti. Mezgls uztur blokķēdi, validē blokus, pārvalda mempool un atklāj RPC saskarni. Ārējie racēji apstrādā plotu glabāšanu, scoopu nolasīšanu, kvalitātes aprēķinu un termiņu pārvaldību. Šis nodalījums uztur konsensa loģiku vienkāršu un auditējamu, vienlaikus ļaujot racējiem optimizēt diska caurlaidspēju.

### 7.1 Rakšanas RPC saskarne

Racēji mijiedarbojas ar mezglu caur minimālu RPC izsaukumu kopu. `get_mining_info` RPC nodrošina pašreizējo bloka augstumu, ģenerēšanas parakstu, bāzes mērķi, mērķa kvalitāti, pašreizējās ķēdes virsotnes jaucējvērtību un pieņemamo plota mērogošanas līmeņu diapazonu. Izmantojot šo informāciju, racēji aprēķina kandidātu nonces. `submit_nonce` RPC ļauj racējiem iesniegt ierosinātu risinājumu, ietverot konta ID, plota sēklu, nonci un mērogošanas līmeni. Mezgls novērtē iesniegumu un atbild ar aprēķināto kvalitāti un liekto termiņu, ja pierādījums ir derīgs.

### 7.2 Kalšanas plānotājs

Mezgls uztur kalšanas plānotāju, kas seko ienākošajiem iesniegumiem un saglabā tikai labāko risinājumu pašreizējai ķēdes virsotnei. Iesniegtās nonces tiek ievietotas rindā ar iebūvētām aizsardzībām pret iesniegumu pārpludināšanu vai pakalpojuma atteikuma uzbrukumiem. Plānotājs gaida, līdz aprēķinātais termiņš beidzas vai pienāk labāks risinājums, kurā brīdī tas komplektē bloku, paraksta to ar efektīvo kalšanas atslēgu un publicē to tīklā.

### 7.3 Aizsardzības kalšana

Lai novērstu laika uzbrukumus vai stimulus pulksteņa manipulācijai, PoCX implementē aizsardzības kalšanu. Ja pienāk konkurējošs bloks, kas būvēts uz tā paša vecākbloka, plānotājs salīdzina lokālo risinājumu ar jauno bloku. Ja lokālā kvalitāte ir labāka, mezgls kaļ nekavējoties, nevis gaida sākotnējo termiņu. Tas nodrošina, ka racēji nevar iegūt priekšrocību, tikai pielāgojot lokālos pulksteņus; labākais risinājums vienmēr uzvar, saglabājot godīgumu un tīkla drošību.

---

## 8. Drošības analīze

### 8.1 Draudu modelis

PoCX modelē pretiniekus ar būtiskām, bet ierobežotām spējām. Uzbrucēji var mēģināt pārslogot tīklu ar nederīgiem darījumiem, nepareizi formatētiem blokiem vai viltotiem pierādījumiem, lai stresa testētu validācijas ceļus. Viņi var brīvi manipulēt savus lokālos pulksteņus un var mēģināt izmantot konsensa uzvedības malas gadījumus, piemēram, laika zīmogu apstrādi, grūtības pielāgošanas dinamiku vai reorganizācijas noteikumus. Tiek arī sagaidīts, ka pretinieki meklēs iespējas pārrakstīt vēsturi ar mērķtiecīgiem ķēdes sazarojumiem.

Modelis pieņem, ka neviena puse nekontrolē vairākumu no kopējās tīkla krātuves ietilpības. Tāpat kā ar jebkuru uz resursiem balstītu konsensa mehānismu, 51% ietilpības uzbrucējs var vienpusēji reorganizēt ķēdi; šis fundamentālais ierobežojums nav specifisks PoCX. PoCX arī pieņem, ka uzbrucēji nevar aprēķināt plota datus ātrāk nekā godīgi racēji var tos nolasīt no diska. Mērogošanas grafiks (6. sadaļa) nodrošina, ka drošībai nepieciešamā skaitļošanas plaisa laika gaitā pieaug, aparatūrai attīstoties.

Nākamajās sadaļās detalizēti aplūkota katra galvenā uzbrukumu klase un aprakstīti PoCX iebūvētie pretpasākumi.

### 8.2 Ietilpības uzbrukumi

Tāpat kā PoW gadījumā, uzbrucējs ar vairākuma ietilpību var pārrakstīt vēsturi (51% uzbrukums). Lai to panāktu, nepieciešams iegūt fizisko krātuves apjomu, kas lielāks par godīgo tīklu — dārgs un loģistiski prasīgs pasākums. Kad aparatūra ir iegūta, darbības izmaksas ir zemas, bet sākotnējais ieguldījums rada spēcīgu ekonomisku stimulu uzvesties godīgi: ķēdes graušana sabojātu paša uzbrucēja aktīvu bāzes vērtību.

PoC arī izvairās no problēmas "nekas nav likts uz spēles", kas saistīta ar PoS. Lai gan racēji var skenēt plotus pret vairākiem konkurējošiem sazarojumiem, katra skenēšana patērē reālu laiku — parasti desmitiem sekunžu uz ķēdi. Ar 120 sekunžu bloku intervālu tas būtiski ierobežo vairāku sazarojumu rakšanu, un mēģinājums rakt daudzos sazarojumos vienlaicīgi pasliktina veiktspēju visos. Tāpēc sazarojumu rakšana nav bezmaksas; to fundamentāli ierobežo I/O caurlaidspēja.

Pat ja nākotnes aparatūra ļautu gandrīz tūlītēju plotu skenēšanu (piem., ātrgaitas SSD), uzbrucējam joprojām būtu nepieciešams būtisks fizisko resursu apjoms, lai kontrolētu tīkla ietilpības vairākumu, padarot 51% stila uzbrukumu dārgu un loģistiski sarežģītu.

Visbeidzot, ietilpības uzbrukumus ir krietni grūtāk īrēt nekā jaucējjaudas uzbrukumus. GPU skaitļošanu var iegūt pēc pieprasījuma un nekavējoties novirzīt uz jebkuru PoW ķēdi. Turpretī PoC prasa fizisku aparatūru, laika ietilpīgu plotēšanu un nepārtrauktas I/O operācijas. Šie ierobežojumi padara īstermiņa, oportūnistiskus uzbrukumus daudz mazāk iespējamus.

### 8.3 Laika uzbrukumi

Laiks spēlē kritiskāku lomu Proof of Capacity nekā Proof of Work. PoW laika zīmogi galvenokārt ietekmē grūtības pielāgošanu; PoC tie nosaka, vai racēja termiņš ir beidzies un tādējādi vai bloks ir tiesīgs kalšanai. Termiņi tiek mērīti attiecībā pret vecākbloka laika zīmogu, bet mezgla lokālais pulkstenis tiek izmantots, lai spriestu, vai ienākošais bloks ir pārāk tālu nākotnē. Šī iemesla dēļ PoCX uzliek stingru laika zīmogu toleranci: bloka laika zīmogs drīkst būt ne vairāk kā 15 sekundes priekšā validējošā mezgla lokālajam pulkstenim (salīdzinājumā ar Bitcoin 2 stundu logu). Ierobežojums darbojas abos virzienos: bloki no racēja, kura pulkstenis steidzas, tiek noraidīti, un mezgls, kura pulkstenis atpaliek, noraida derīgus ienākošos blokus.

Tāpēc mezgliem vajadzētu sinhronizēt savus pulksteņus, izmantojot NTP vai līdzvērtīgu laika avotu. PoCX apzināti izvairās no paļaušanās uz tīkla iekšējiem laika avotiem, lai neļautu uzbrucējiem manipulēt uztverto tīkla laiku. Mezgli uzrauga savu nobīdi un izdod brīdinājumu, ja lokālais pulkstenis par vairāk nekā 10 sekundēm atšķiras no vienaudžu pulksteņu mediānas; šis salīdzinājums ir tikai informatīvs un nekad nekoriģē validācijā izmantoto laiku.

Pulksteņa paātrināšana — ātra lokālā pulksteņa palaišana, lai kaltu nedaudz agrāk — sniedz tikai marginālu labumu. Atļautās tolerances robežās aizsardzības kalšana (7.3. sadaļa) nodrošina, ka racējs ar labāku risinājumu nekavējoties publicēs, ieraugot zemāku agrīnu bloku. Ātrs pulkstenis palīdz racējam publicēt jau uzvarošu risinājumu dažas sekundes agrāk; tas nevar pārvērst zemāku pierādījumu uzvarošā.

Mēģinājumi manipulēt grūtību caur laika zīmogiem ir ierobežoti ar ±20% katram blokam pielāgošanas griestiem un 24 bloku ritošo logu, neļaujot racējiem būtiski ietekmēt grūtību ar īstermiņa laika spēlēm.

### 8.4 Laika-atmiņas kompromisa uzbrukumi

Laika-atmiņas kompromisi mēģina samazināt krātuves prasības, pārrēķinot plota daļas pēc pieprasījuma. Iepriekšējās Proof of Capacity sistēmas bija neaizsargātas pret šādiem uzbrukumiem, īpaši POC1 scoopu nelīdzsvarotības kļūda un POC2 XOR-transpozīcijas kompresijas uzbrukums (2.4. sadaļa). Abi izmantoja asimetrijas tajā, cik dārgi bija atjaunot noteiktas plota datu daļas, ļaujot pretiniekiem samazināt krātuvi, maksājot tikai nelielu skaitļošanas sodu. Līdzīgas laika-atmiņas kompromisa vājības ir arī formātiem ārpus PoC saimes; piemēram, Chia plota formātu var samazināt vairāk nekā 4 reizes.

PoCX pilnībā novērš šīs uzbrukuma virsmas ar savu nonces konstrukciju un warpa formātu. Katrā noncē beigu difūzijas solis jauc pilnībā aprēķināto buferi un veic XOR rezultātam pāri visiem baitiem, nodrošinot, ka katra bufera daļa ir atkarīga no katras citas daļas un to nevar saīsināt. Pēc tam POC2 pārkārtošana (shuffle) apmaina katra scoopa apakšējo un augšējo pusi, izlīdzinot jebkura scoopa atgūšanas skaitļošanas izmaksas.

PoCX tālāk novērš POC2 XOR-transpozīcijas kompresijas uzbrukumu, iegūstot savu nostiprināto X1 formātu, kur katrs scoops ir XOR no tiešās un transponētās pozīcijas pārī savienotos warpos; tas savstarpēji sasaista katru scoopu ar veselu rindu un veselu kolonnu pamatā esošo X0 datu, tāpēc rekonstrukcijai nepieciešami tūkstošiem pilnu nonču, un tādējādi asimetriskais laika-atmiņas kompromiss tiek pilnībā novērsts.

Rezultātā pilna plota glabāšana ir vienīgā skaitļošanas ziņā dzīvotspējīgā stratēģija racējiem. Neviens zināmais saīsinājums — vai tā būtu daļēja plotēšana, selektīva atjaunošana, strukturēta kompresija vai hibrīdas skaitļošanas-krātuves pieejas — nesniedz būtisku priekšrocību. PoCX nodrošina, ka rakšana paliek stingri piesaistīta krātuvei un ka ietilpība atspoguļo reālu, fizisku apņemšanos.

### 8.5 Piešķīrumu uzbrukumi

PoCX izmanto deterministisku stāvokļa mašīnu, lai pārvaldītu visus plota piešķīrumus kalšanai. Katrs piešķīrums iziet labi definētus stāvokļus — UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED — ar uzliktām aktivizācijas un atsaukšanas aizkavēm. Tas nodrošina, ka racējs nevar momentāni mainīt piešķīrumus, lai krāptu sistēmu, vai ātri pārslēgt kalšanas pilnvaras.

Tā kā visām pārejām nepieciešami kriptogrāfiski pierādījumi — konkrēti, plota īpašnieka paraksti, kas verificējami pret ievades UTXO — tīkls var uzticēties katra piešķīruma leģitimitātei. Mēģinājumi apiet stāvokļa mašīnu vai viltot piešķīrumus tiek automātiski noraidīti konsensa validācijas laikā. Atkārtošanas uzbrukumi tāpat tiek novērsti ar standarta Bitcoin stila darījumu atkārtošanas aizsardzību, nodrošinot, ka katra piešķīruma darbība ir unikāli piesaistīta derīgai, neiztērētai ievadei.

Stāvokļa mašīnas pārvaldības, uzlikto aizkavju un kriptogrāfiska pierādījuma kombinācija padara uz piešķīrumiem balstītu krāpšanu praktiski neiespējamu: racēji nevar pārņemt piešķīrumus, veikt ātru pārpiešķiršanu bloku sacensību laikā vai apiet atsaukšanas grafikus.

### 8.6 Parakstu drošība

Bloku paraksti PoCX kalpo kā kritiska saikne starp pierādījumu un efektīvo kalšanas atslēgu, nodrošinot, ka tikai pilnvaroti racēji var veidot derīgus blokus.

Lai novērstu mainīguma uzbrukumus, paraksti tiek izslēgti no bloka jaucējvērtības aprēķina. Tas novērš mainīgu parakstu riskus, kas varētu graut validāciju vai ļaut bloku aizvietošanas uzbrukumus.

Lai mazinātu pakalpojuma atteikuma vektorus, parakstu un publisko atslēgu izmēri ir fiksēti — 65 baiti kompaktiem parakstiem un 33 baiti saspiestām publiskajām atslēgām — novēršot uzbrucējus no bloku piepūšanas, lai izraisītu resursu izsīkumu vai palēninātu tīkla izplatīšanu.

---

## 9. Implementācija

PoCX ir implementēta kā modulārs paplašinājums Bitcoin Core, ar visu būtisko kodu, kas ietverts savā veltītā apakšdirektorijā un aktivizēts caur funkciju karodziņu. Šis dizains saglabā oriģinālā koda integritāti, ļaujot PoCX tikt iespējotai vai atspējotai tīri, kas vienkāršo testēšanu, auditēšanu un sinhronizāciju ar augšupējām izmaiņām.

Integrācija skar tikai būtiskos punktus, kas nepieciešami Proof of Capacity atbalstam. Bloka galvene ir paplašināta, lai iekļautu PoCX specifiskus laukus, un konsensa validācija ir pielāgota, lai apstrādātu uz krātuvi balstītus pierādījumus līdzās tradicionālajām Bitcoin pārbaudēm. Kalšanas sistēma, kas atbildīga par termiņu pārvaldību, plānošanu un racēju iesniegumiem, ir pilnībā ietverta PoCX moduļos, kamēr RPC paplašinājumi atklāj rakšanas un piešķīrumu funkcionalitāti ārējiem klientiem. Lietotājiem maciņa saskarne ir uzlabota, lai pārvaldītu piešķīrumus ar OP_RETURN darījumiem, nodrošinot netraucētu mijiedarbību ar jaunajām konsensa funkcijām.

Visas konsensa kritiskās operācijas ir implementētas deterministiskā C++ bez ārējām atkarībām, nodrošinot starpplatformu konsekvenci. Shabal256 tiek izmantots jaukšanai, kamēr Time Bending un kvalitātes aprēķins balstās uz fiksēta punkta aritmētiku un 256 bitu operācijām. Kriptogrāfiskās operācijas, piemēram, parakstu verifikācija, izmanto Bitcoin Core esošo secp256k1 bibliotēku.

Izolējot PoCX funkcionalitāti šādā veidā, implementācija paliek auditējama, uzturama un pilnībā saderīga ar notiekošo Bitcoin Core izstrādi, demonstrējot, ka fundamentāli jauns uz krātuvi piesaistīts konsensa mehānisms var līdzāspastāvēt ar nobriedušu darba pierādījuma koda bāzi, netraucējot tās integritāti vai lietojamību.

---

## 10. Tīkla parametri

PoCX balstās uz Bitcoin tīkla infrastruktūru un atkārtoti izmanto tās ķēdes parametru ietvaru. Lai atbalstītu uz ietilpību balstītu rakšanu, bloku intervālus, piešķīrumu apstrādi un plotu mērogošanu, vairāki parametri ir paplašināti vai pārrakstīti. Tas ietver bloka laika mērķi, sākotnējo subsīdiju, halvingu grafiku, piešķīrumu aktivizācijas un atsaukšanas aizkaves, kā arī tīkla identifikatorus, piemēram, maģiskos baitus, portus un Bech32 prefiksus. Regtest vide tālāk pielāgo šos parametrus, lai nodrošinātu ātru iterāciju un zemas ietilpības testēšanu.

Zemāk esošās tabulas apkopo rezultējošos mainnet, testnet un regtest iestatījumus, uzsverot, kā PoCX pielāgo Bitcoin pamata parametrus uz krātuvi piesaistītam konsensa modelim.

### 10.1 Mainnet

| Parametrs | Vērtība |
|-----------|---------|
| Maģiskie baiti | `0xa7 0x3c 0x91 0x5e` |
| Noklusējuma ports | 8338 |
| Bech32 HRP | `pocx` |
| Bloka laika mērķis | 120 sekundes |
| Sākotnējā subsīdija | 10 BTCX |
| Halvinga intervāls | 1050000 bloki (~4 gadi) |
| Kopējais piedāvājums | ~21 miljons BTCX |
| Piešķīruma aktivizācija | 30 bloki |
| Piešķīruma atsaukšana | 720 bloki |
| Ritošais logs | 24 bloki |

### 10.2 Testnet

| Parametrs | Vērtība |
|-----------|---------|
| Maģiskie baiti | `0x6d 0xf2 0x48 0xb4` |
| Noklusējuma ports | 18338 |
| Bech32 HRP | `tpocx` |
| Bloka laika mērķis | 120 sekundes |
| Pārējie parametri | Tādi paši kā mainnet |

### 10.3 Regtest

| Parametrs | Vērtība |
|-----------|---------|
| Maģiskie baiti | `0xfa 0xbf 0xb5 0xda` |
| Noklusējuma ports | 18444 |
| Bech32 HRP | `rpocx` |
| Bloka laika mērķis | 120 sekundes |
| Halvinga intervāls | 500 bloki |
| Piešķīruma aktivizācija | 4 bloki |
| Piešķīruma atsaukšana | 8 bloki |
| Zemas ietilpības režīms | Iespējots (~16 MiB ploti, 64 nonces) |

---

## 11. Saistītie darbi

Gadu gaitā vairāki blokķēdes un konsensa projekti ir izpētījuši uz krātuvi balstītus vai hibrīdus rakšanas modeļus. PoCX balstās uz šo mantojumu, vienlaikus ieviešot uzlabojumus drošībā, efektivitātē un saderībā.

**Burstcoin / Signum.** Burstcoin 2014. gadā ieviesa pirmo praktisko Proof-of-Capacity (PoC) sistēmu, definējot pamatkoncepcijas, piemēram, plotus, nonces, scoopus un uz termiņiem balstītu rakšanu. Tā pēctecis Signum (pārdēvētais Burstcoin) paplašināja ekosistēmu un galu galā attīstījās par to, kas pazīstams kā Proof-of-Commitment (PoC+), apvienojot krātuves apņemšanos ar neobligātu stekingu, lai ietekmētu efektīvo ietilpību. PoCX manto uz krātuvi balstīto rakšanas pamatu no šiem projektiem, bet būtiski atšķiras ar nostiprinātu plota formātu (XOR-transpozīcijas kodēšana), dinamisku plota darba mērogošanu, termiņu izlīdzināšanu ("Time Bending") un elastīgu piešķīrumu sistēmu — turklāt balstoties Bitcoin Core koda bāzē, nevis atsevišķā koda bāzē.

**Chia.** Chia implementē Proof of Space and Time, apvienojot uz disku balstītus krātuves pierādījumus ar laika komponentu, ko uzliek Verificējamas aizkaves funkcijas (VDF). Tās dizains risina noteiktas problēmas par pierādījumu atkārtotu izmantošanu un svaigu izaicinājumu ģenerēšanu, atšķiroties no klasiskā PoC. PoCX nepieņem šo laikā noenkuroto pierādījuma modeli; tā vietā tā uztur uz krātuvi piesaistītu konsensu ar prognozējamiem intervāliem, optimizētu ilgtermiņa saderībai ar UTXO ekonomiku un no Bitcoin atvasinātiem rīkiem.

**Spacemesh.** Spacemesh piedāvā Proof-of-Space-Time (PoST) shēmu, izmantojot DAG balstītu (tīkla) topoloģiju. Šajā modelī dalībniekiem periodiski jāpierāda, ka atvēlētā krātuve paliek neskarta laika gaitā, nevis jāpaļaujas uz vienu iepriekš aprēķinātu datu kopu. PoCX, turpretī, verificē krātuves apņemšanos tikai bloka laikā — ar nostiprinātiem plota formātiem un stingru pierādījuma validāciju — izvairoties no nepārtrauktu krātuves pierādījumu pieskaitāmajām izmaksām, vienlaikus saglabājot efektivitāti un decentralizāciju.

---

## 12. Secinājums

Bitcoin-PoCX demonstrē, ka energoefektīvu konsensu var integrēt Bitcoin Core, vienlaikus saglabājot Bitcoin drošības īpašības un ekonomisko modeli. Galvenie ieguldījumi ietver XOR-transpozīcijas kodēšanu (piespiež uzbrucējus aprēķināt 4096 nonces katrā meklējumā, novēršot kompresijas uzbrukumu), Time Bending algoritmu (sadalījuma transformācija samazina bloka laika dispersiju), kalšanas piešķīrumu sistēmu (OP_RETURN balstīta deleģēšana nodrošina nekustodālu pūla rakšanu), dinamisko mērogošanu (saskaņota ar halvingiem, lai uzturētu drošības rezerves) un minimālo integrāciju (funkciju karodziņiem kontrolēts kods, izolēts veltītā direktorijā).

Sistēma darbojas mainnet kopš 2026. gada 3. maija. Rakšanas jauda izriet no krātuves ietilpības, nevis no jaucējātruma, samazinot enerģijas patēriņu par kārtām, vienlaikus uzturot Bitcoin pārbaudīto ekonomisko modeli.

---

## Atsauces

Bitcoin Core. *Bitcoin Core repozitorijs.* https://github.com/bitcoin/bitcoin

Burstcoin. *Proof of Capacity tehniskā dokumentācija.* 2014.

NIST. *SHA-3 konkurss: Shabal.* 2008.

Cohen, B., Pietrzak, K. *The Chia Network Blockchain.* 2019.

Spacemesh. *Spacemesh protokola dokumentācija.* 2021.

PoC Consortium. *PoCX ietvars.* https://github.com/PoC-Consortium/pocx

PoC Consortium. *Bitcoin-PoCX integrācija.* https://github.com/PoC-Consortium/bitcoin-pocx

---

## Izmaiņu vēsture

### Versija 2.1 (2026. gada decembris)

**Atvieglots ierobežojums: coinbase saņēmējs.** Versijā 2.0 bija teikts, ka derīgam blokam coinbase jāizmaksā uz efektīvā parakstītāja adresi. Šis ierobežojums tika noņemts pirms mainnet palaišanas: mainnet laidiens v30.2 (2026. gada 3. maijs) to nesatur, tāpēc mainnet tīklā tas nekad nav bijis konsensa noteikums. Efektīvajam parakstītājam joprojām ir jāparaksta bloks, taču viņš var izlemt, kur nonāk atlīdzība: pēc noklusējuma kalšanas mezgls maksā vienu izvadi efektīvajam parakstītājam, un kopš v30.2.2 (2026. gada 12. jūnijs) pūls var norādīt izmaksu sadalījumu, kura atlikums nonāk pie efektīvā parakstītāja. Tas ļauj pūlam izmaksāt saviem dalībniekiem tieši coinbase darījumā. Attiecīgi ir mainīta 4.6. un 5.3. sadaļa.

**Labojumi.** Turpmāk minētie apgalvojumi ir precizēti, lai tie atbilstu implementācijai; pats protokols nav mainīts:

- Kopsavilkums un 1. sadaļa: Bitcoin-PoCX ir atsevišķa ķēde ar savu ģenēzes bloku, kas būvēta uz Bitcoin Core programmatūras atzarojuma.
- 2.2. sadaļa: scoopa indekss tiek izvēlēts pēc paša bloka ģenerēšanas paraksta un augstuma.
- 4.2. un 4.3. sadaļa: ģenerēšanas paraksts tiek iegūts no iepriekšējā bloka ģenerēšanas paraksta un plota konta neatkarīgi no kalšanas piešķīruma.
- 4.5. sadaļa: grūtības pielāgošanā izmantotais izmērītais laika posms tiek ierobežots robežās no puses līdz divkāršam mērķa laika posmam; ir definēts `quality_adj`.
- 4.6. un 6. sadaļa: pieņemtais mērogošanas līmenis ir tīkla minimums vai vienu līmeni virs tā.
- 5.1. sadaļa: atsaukšana izbeidz kalšanas atslēgas pilnvaras, tiklīdz ir pagājusi atsaukšanas aizkave, nevis nekavējoties; piešķīrumu var atsaukt, tiklīdz tas ir aktīvs.
- 7.1. sadaļa: `get_mining_info` ziņo mērķa kvalitāti un pašreizējās ķēdes virsotnes jaucējvērtību; `submit_nonce` pieņem konta ID, plota sēklu, nonci un mērogošanas līmeni un atgriež aprēķināto kvalitāti un liekto termiņu.
- 7.2. sadaļa: plānotājs saglabā labāko risinājumu pašreizējai ķēdes virsotnei.
- 7.3. sadaļa: aizsardzības kalšanu izraisa konkurējošs bloks, kas būvēts uz tā paša vecākbloka.
- 8.3. sadaļa: bloka laika zīmogs drīkst būt ne vairāk kā 15 sekundes priekšā validējošā mezgla pulkstenim; virzienā uz pagātni nav atsevišķa ierobežojuma, izņemot vecākbloka laika zīmogu. Pulksteņa brīdinājums salīdzina lokālo pulksteni ar vienaudžu pulksteņu mediānu un ir tikai informatīvs.
- 8.4. sadaļa: piezīme par plotu formātiem ārpus PoC saimes ir formulēta uzmanīgāk.
- 10. sadaļa: parametrus ātrai iterācijai pielāgo tikai regtest vide.

### Versija 2.0 (2025. gada decembris)

Sākotnējā publikācija melnraksta veidā. Mainnet statuss tika pievienots pēc palaišanas 2026. gada 3. maijā.

---

- **Licence**: MIT
- **Organizācija**: Proof of Capacity Consortium
- **Statuss**: Mainnet darbojas (kopš 2026. gada 3. maija)
