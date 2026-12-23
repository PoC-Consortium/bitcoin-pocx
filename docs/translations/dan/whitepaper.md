# Bitcoin-PoCX: Energieffektiv konsensus for Bitcoin Core

- **Version**: 2.1
- **Dato**: December 2026
- **Organisation**: Proof of Capacity Consortium

---

## Resumé

Bitcoins Proof-of-Work (PoW)-konsensus giver robust sikkerhed, men forbruger betydelig energi på grund af kontinuerlig realtids-hashberegning. Vi præsenterer Bitcoin-PoCX, en ny kæde bygget på en fork af Bitcoin Core, der erstatter PoW med Proof of Capacity (PoC), hvor minere forberegner store sæt af hashes og gemmer dem på disk under plotting og efterfølgende miner ved at udføre letvægts-opslag i stedet for igangværende hashing. Ved at flytte beregning fra miningfasen til en engangsplottingfase reducerer Bitcoin-PoCX drastisk energiforbruget, mens det muliggør mining på standardhardware, sænker adgangsbarrieren og mindsker centraliseringspresset, der er iboende i ASIC-domineret PoW, alt imens Bitcoins sikkerhedsantagelser og økonomiske adfærd bevares.

Vores implementering introducerer flere nøgleinnovationer:
(1) Et hærdet plotformat, der eliminerer alle kendte tid-hukommelse-afvejningsangreb i eksisterende PoC-systemer, hvilket sikrer, at effektiv miningkraft forbliver strengt proportional med engageret lagerkapacitet;
(2) Time Bending-algoritmen, der transformerer deadline-fordelinger fra eksponentiel til Weibull (shape k=3), reducerer bloktidsvarians uden at ændre gennemsnittet;
(3) En OP_RETURN-baseret forging assignment-mekanisme, der muliggør ikke-custodial pool-mining; og
(4) Dynamisk skalering, der øger sværhedsgraden for plotgenerering i overensstemmelse med halveringsplaner for at opretholde langsigtede sikkerhedsmarginer, efterhånden som hardware forbedres.

Bitcoin-PoCX opretholder Bitcoin Cores arkitektur gennem minimale, feature-flaggede modifikationer, der isolerer PoC-logik fra den eksisterende konsensuskode. Systemet bevarer Bitcoins pengepolitik ved at sigte mod et 120-sekunders blokinterval og justere bloksubsidien til 10 BTCX. Den reducerede subsidie opvejer den femdobbelte forøgelse i blokfrekvens og holder den langsigtede udstedelsesrate i overensstemmelse med Bitcoins oprindelige plan og opretholder den maksimale forsyning på ~21 millioner.

---

## 1. Introduktion

### 1.1 Motivation

Bitcoins Proof-of-Work (PoW)-konsensus har vist sig sikker i mere end et årti, men til betydelige omkostninger: minere skal kontinuerligt forbruge beregningsressourcer, hvilket resulterer i højt energiforbrug. Ud over effektivitetsbekymringer er der en bredere motivation: at udforske alternative konsensusmekanismer, der opretholder sikkerhed, mens de sænker adgangsbarrieren. PoC muliggør, at praktisk talt alle med standardlagringshardware kan mine effektivt, hvilket reducerer det centraliseringspres, der ses i ASIC-domineret PoW-mining.

Proof of Capacity (PoC) opnår dette ved at udlede miningkraft fra lagerforpligtelse i stedet for igangværende beregning. Minere forberegner store sæt af hashes og gemmer dem på disk – som plots – under en engangsplottingfase. Mining består derefter af letvægts-opslag, hvilket drastisk reducerer energiforbrug, mens sikkerhedsantagelserne for ressourcebaseret konsensus bevares.

### 1.2 Integration med Bitcoin Core

Bitcoin-PoCX integrerer PoC-konsensus i Bitcoin Core-softwaren i stedet for at bygge en ny node-implementering. Det er en separat kæde med sin egen genesis-blok. Denne tilgang udnytter Bitcoin Cores beviste sikkerhed, modne netværksstack og bredt adopterede værktøjer, mens modifikationer holdes minimale og feature-flaggede. PoC-logik er isoleret fra eksisterende konsensuskode, hvilket sikrer, at kernefunktionalitet – blokvalidering, wallet-operationer, transaktionsformater – forbliver stort set uændret.

### 1.3 Designmål

**Sikkerhed**: Bevar Bitcoin-ækvivalent robusthed; angreb kræver flertalskapacitet.

**Effektivitet**: Reducer igangværende beregningsbelastning til disk-I/O-niveauer.

**Tilgængelighed**: Muliggør mining med standardhardware, sænker adgangsbarrierer.

**Minimal integration**: Introducer PoC-konsensus med minimalt modifikationsaftryk.

---

## 2. Baggrund: Proof of Capacity

### 2.1 Historie

Proof of Capacity (PoC) blev introduceret af Burstcoin i 2014 som et energieffektivt alternativ til Proof-of-Work (PoW). Burstcoin demonstrerede, at miningkraft kunne udledes fra engageret lager i stedet for kontinuerlig realtids-hashing: minere forberegnede store datasæt ("plots") en gang og minede derefter ved at læse små, faste dele af dem.

Tidlige PoC-implementeringer beviste, at konceptet var levedygtigt, men afslørede også, at plotformat og kryptografisk struktur er kritiske for sikkerhed. Flere tid-hukommelse-afvejninger tillod angribere at mine effektivt med mindre lager end ærlige deltagere. Dette fremhævede, at PoC-sikkerhed afhænger af plotdesign – ikke blot af at bruge lager som en ressource.

Burstcoins arv etablerede PoC som en praktisk konsensusmekanisme og gav det fundament, som PoCX bygger på.

### 2.2 Kernebegreber

PoC-mining er baseret på store, forberegnede plotfiler gemt på disk. Disse plots indeholder "frosset beregning": dyr hashing udføres en gang under plotting, og mining består derefter af letvægts-disklæsninger og simpel verifikation. Kerneelementer inkluderer:

**Nonce:**
Den grundlæggende enhed af plotdata. Hver nonce indeholder 4096 scoops (256 KiB i alt) genereret via Shabal256 fra minerens adresse og nonce-indeks.

**Scoop:**
Et 64-byte segment inde i en nonce. For hver blok vælger netværket deterministisk et scoop-indeks (0–4095) baseret på blokkens generationssignatur og højde. Kun denne scoop pr. nonce skal læses.

**Generationssignatur:**
En 256-bit værdi afledt fra den forrige blok. Den giver entropi til scoopvalg og forebygger, at minere kan forudsige fremtidige scoop-indekser.

**Warp:**
En strukturel gruppe af 4096 nonces (1 GiB). Warps er den relevante enhed for kompressionsresistente plotformater.

### 2.3 Miningproces og kvalitetspipeline

PoC-mining består af et engangsplottingtrin og en letvægts pr.-blok-rutine:

**Engangsopsætning:**
- Plotgenerering: Beregn nonces via Shabal256 og skriv dem til disk.

**Pr.-blok mining:**
- Scoopvalg: Bestem scoop-indekset fra generationssignaturen.
- Plotscanning: Læs den scoop fra alle nonces i minerens plots.

**Kvalitetspipeline:**
- Rå kvalitet: Hash hver scoop med generationssignaturen ved hjælp af Shabal256Lite for at få en 64-bit kvalitetsværdi (lavere er bedre).
- Deadline: Konverter kvalitet til en deadline ved hjælp af base target (en sværhedsjusteret parameter, der sikrer, at netværket når sit målbloktidsinterval): `deadline = quality / base_target`
- Bendet deadline: Anvend Time Bending-transformationen for at reducere varians, mens forventet bloktid bevares.

**Blokforging:**
Mineren med den korteste (bendede) deadline forger den næste blok, når den tid er forløbet.

I modsætning til PoW sker næsten al beregning under plotting; aktiv mining er primært diskbundet og meget lavenergi.

### 2.4 Kendte sårbarheder i tidligere systemer

**POC1-fordelingsfejl:**
Det originale Burstcoin POC1-format udviste en strukturel skævhed: lavindeks-scoops var betydeligt billigere at genberegne on-the-fly end højindeks-scoops. Dette introducerede en ujævn tid-hukommelse-afvejning, der tillod angribere at reducere det krævede lager til disse scoops, og brød antagelsen om, at alle forberegnede data var lige dyre.

**XOR-kompressionsangreb (POC2):**
I POC2 kan en angriber tage et hvilket som helst sæt af 8192 nonces og opdele dem i to grupper af 4096 nonces (A og B). I stedet for at gemme begge grupper gemmer angriberen kun en afledt struktur: `A ⊕ transpose(B)`, hvor transposen bytter scoop- og nonce-indekser – scoop S af nonce N i gruppe B bliver scoop N af nonce S.

Under mining, når scoop S af nonce N er nødvendig, rekonstruerer angriberen den ved at:
1. Læse den gemte XOR-værdi på position (S, N)
2. Beregne nonce N fra gruppe A for at få scoop S
3. Beregne nonce S fra gruppe B for at få den transponerede scoop N
4. XOR'e alle tre værdier for at gendanne den originale 64-byte scoop

Dette reducerer lager med 50%, mens det kun kræver to nonceberegninger pr. opslag – en omkostning langt under den grænse, der er nødvendig for at håndhæve fuld forberegning. Angrebet er levedygtigt, fordi beregning af en række (en nonce, 4096 scoops) er billig, mens beregning af en kolonne (en enkelt scoop på tværs af 4096 nonces) ville kræve regenerering af alle nonces. Transpose-strukturen eksponerer denne ubalance.

Dette demonstrerede behovet for et plotformat, der forebygger sådan struktureret rekombination og fjerner den underliggende tid-hukommelse-afvejning. Afsnit 3.3 beskriver, hvordan PoCX adresserer og løser denne svaghed.

### 2.5 Overgang til PoCX

Begrænsningerne ved tidligere PoC-systemer gjorde det klart, at sikker, fair og decentraliseret lagermining afhænger af omhyggeligt konstruerede plotstrukturer. Bitcoin-PoCX adresserer disse problemer med et hærdet plotformat, forbedret deadline-fordeling og mekanismer til decentraliseret pool-mining – beskrevet i næste afsnit.

---

## 3. PoCX-plotformat

### 3.1 Konstruktion af base-nonces

En nonce er en 256 KiB-datastruktur afledt deterministisk fra tre parametre: en 20-byte adressepayload, en 32-byte seed og et 64-bit nonce-indeks.

Konstruktion begynder med at kombinere disse inputs og hashe dem med Shabal256 for at producere en initial hash. Denne hash tjener som udgangspunkt for en iterativ udvidelsesproces: Shabal256 anvendes gentagne gange, hvor hvert trin afhænger af tidligere genererede data, indtil hele 256 KiB-bufferen er fyldt. Denne kædede proces repræsenterer det beregningsmæssige arbejde udført under plotting.

Et afsluttende diffusionstrin hasher den færdigudfyldte buffer og XOR'er resultatet på tværs af alle bytes. Dette sikrer, at den fulde buffer er blevet beregnet, og at minere ikke kan genvejsberegne. POC2-shuffle anvendes derefter, der bytter de nedre og øvre halvdele af hver scoop for at garantere, at alle scoops kræver ækvivalent beregningsindsats.

Den endelige nonce består af 4096 scoops à 64 bytes og danner den fundamentale enhed brugt i mining.

### 3.2 SIMD-justeret plotlayout

For at maksimere gennemstrømning på moderne hardware organiserer PoCX noncedata på disk for at lette vektoriseret behandling. I stedet for at gemme hver nonce sekventielt justerer PoCX korresponderende 4-byte ord på tværs af flere fortløbende nonces sammenhængende. Dette tillader en enkelt hukommelseshentning at levere data til alle SIMD-baner, minimere cache-misses og eliminere scatter-gather-overhead.

```
Traditionelt layout:
Nonce0: [O0][O1][O2][O3]...
Nonce1: [O0][O1][O2][O3]...
Nonce2: [O0][O1][O2][O3]...

PoCX SIMD layout:
Ord0: [N0][N1][N2]...[N15]
Ord1: [N0][N1][N2]...[N15]
Ord2: [N0][N1][N2]...[N15]
```

Dette layout gavner både CPU- og GPU-minere og muliggør paralleliseret scoopevaluering med høj gennemstrømning, mens det bevarer et simpelt skalart adgangsmønster til konsensusverifikation. Det sikrer, at mining er begrænset af lagringsbåndbredde snarere end CPU-beregning og opretholder Proof of Capacitys lavenergi-natur.

### 3.3 Warpstruktur og XOR-transpose-kodning

En warp er den fundamentale lagerenhed i PoCX, bestående af 4096 nonces (1 GiB). Det ukomprimerede format, refereret til som X0, indeholder base-nonces præcis som produceret af konstruktionen i afsnit 3.1.

**XOR-transpose-kodning (X1)**

For at fjerne de strukturelle tid-hukommelse-afvejninger til stede i tidligere PoC-systemer udleder PoCX et hærdet miningformat, X1, ved at anvende XOR-transpose-kodning på par af X0-warps.

For at konstruere scoop S af nonce N i en X1-warp:

1. Tag scoop S af nonce N fra den første X0-warp (direkte position)
2. Tag scoop N af nonce S fra den anden X0-warp (transponeret position)
3. XOR de to 64-byte værdier for at få X1-scoopen

Transposetrinnet bytter scoop- og nonce-indekser. I matrixtermer – hvor rækker repræsenterer scoops og kolonner repræsenterer nonces – kombinerer det elementet på position (S, N) i den første warp med elementet på (N, S) i den anden.

**Hvorfor dette eliminerer kompressionsangrebsoverfladen**

XOR-transposen sammenlåser hver scoop med en hel række og en hel kolonne af de underliggende X0-data. Gendannelse af en enkelt X1-scoop kræver derfor adgang til data, der spænder over alle 4096 scoop-indekser. Ethvert forsøg på at beregne manglende data ville kræve regenerering af 4096 fulde nonces, snarere end en enkelt nonce – hvilket fjerner den asymmetriske omkostningsstruktur, der udnyttes af XOR-angrebet for POC2 (afsnit 2.4).

Som resultat bliver lagring af den fulde X1-warp den eneste beregningsmæssigt levedygtige strategi for minere, hvilket lukker tid-hukommelse-afvejningen udnyttet i tidligere designs.

### 3.4 Disklayout

PoCX-plotfiler består af mange fortløbende X1-warps. For at maksimere operationel effektivitet under mining er dataene inden for hver fil organiseret efter scoop: alle scoop 0-data fra hver warp gemmes sekventielt, efterfulgt af alle scoop 1-data, og så videre op til scoop 4095.

Denne **scoop-sekventielle ordning** tillader minere at læse de komplette data krævet til en valgt scoop i en enkelt sekventiel diskadgang, minimere søgetider og maksimere gennemstrømning på standardlagringsenheder.

Kombineret med XOR-transpose-kodningen fra afsnit 3.3 sikrer dette layout, at filen er både **strukturelt hærdet** og **operationelt effektiv**: sekventiel scoopordning understøtter optimal disk-I/O, mens SIMD-justerede hukommelseslayouts (se afsnit 3.2) tillader paralleliseret scoopevaluering med høj gennemstrømning.

### 3.5 Proof-of-Work-skalering (Xn)

PoCX implementerer skalerbar forberegning gennem konceptet skaleringsniveauer, betegnet Xn, for at tilpasse sig udviklende hardwareydeevne. Baseline X1-formatet repræsenterer den første XOR-transpose-hærdede warpstruktur.

Hvert skaleringsniveau Xn øger den proof-of-work, der er indlejret i hver warp, eksponentielt i forhold til X1: det arbejde, der kræves på niveau Xn, er 2^(n-1) gange det for X1. Overgang fra Xn til Xn+1 svarer operationelt til at anvende en XOR på tværs af par af tilstødende warps, hvilket gradvist indlejrer mere proof-of-work uden at ændre den underliggende plotstørrelse.

Eksisterende plotfiler oprettet på lavere skaleringsniveauer kan stadig bruges til mining, men de bidrager proportionalt mindre arbejde mod blokgenerering, hvilket afspejler deres lavere indlejrede proof-of-work. Denne mekanisme sikrer, at PoCX-plots forbliver sikre, fleksible og økonomisk balancerede over tid.

### 3.6 Seed-funktionalitet

Seedparameteren muliggør flere ikke-overlappende plots pr. adresse uden manuel koordinering.

**Problem (POC2)**: Minere skulle manuelt spore nonceintervaller på tværs af plotfiler for at undgå overlap. Overlappende nonces spilder lager uden at øge miningkraft.

**Løsning**: Hvert `(address, seed)`-par definerer et uafhængigt nøglerum. Plots med forskellige seeds overlapper aldrig, uanset nonceintervaller. Minere kan oprette plots frit uden koordinering.

---

## 4. Proof of Capacity-konsensus

PoCX udvider Bitcoins Nakamoto-konsensus med en lagerbundet bevismekanisme. I stedet for at forbruge energi på gentagen hashing forpligter minere store mængder forberegnede data – plots – til disk. Under blokgenerering skal de lokalisere en lille, uforudsigelig del af disse data og transformere dem til et bevis. Mineren, der leverer det bedste bevis inden for det forventede tidsvindue, optjener retten til at forge den næste blok.

Dette kapitel beskriver, hvordan PoCX strukturerer blokmetadata, udleder uforudsigelighed og transformerer statisk lager til en sikker, lavvarians-konsensusmekanisme.

### 4.1 Blokstruktur

PoCX bevarer den velkendte Bitcoin-stil blokheader, men introducerer yderligere konsensusfelter krævet til kapacitetsbaseret mining. Disse felter binder tilsammen blokken til minerens gemte plot, netværkets sværhedsgrad og den kryptografiske entropi, der definerer hver miningudfordring.

På et højt niveau indeholder en PoCX-blok: blokhøjden, registreret eksplicit for at forenkle kontekstuel validering; generationssignaturen, en kilde til frisk entropi, der forbinder hver blok til sin forgænger; base target, der repræsenterer netværkets sværhedsgrad i omvendt form (højere værdier svarer til lettere mining); PoCX-beviset, der identificerer minerens plot, plottets skaleringsniveau, den valgte nonce og kvaliteten afledt fra den; og en signeringsnøgle og signatur, der beviser kontrol over den kapacitet, der bruges til at forge blokken (eller af en tildelt forging-nøgle).

Beviset indlejrer al konsensusrelevant information, der er nødvendig for, at validatorer kan genberegne udfordringen, verificere den valgte scoop og bekræfte den resulterende kvalitet. Ved at udvide snarere end at omdesigne blokstrukturen forbliver PoCX konceptuelt tilpasset Bitcoin, mens det muliggør en fundamentalt anderledes kilde til miningarbejde.

### 4.2 Generationssignaturkæde

Generationssignaturen giver den uforudsigelighed, der kræves til sikker Proof of Capacity-mining. Hver blok udleder sin generationssignatur fra den forrige bloks generationssignatur og plotkonto, hvilket sikrer, at minere ikke kan forudsige fremtidige udfordringer eller forberegne fordelagtige plotområder:

`generationSignature[n] = dSHA256(generationSignature[n-1] || account_id[n-1])`

Hvor `account_id` er den plotkonto, der er registreret i den forrige bloks bevis – 20-byte HASH160 af plotejerens offentlige nøgle, uafhængigt af enhver forging assignment. Dette producerer en sekvens af kryptografisk stærke, minerafhængige entropiværdier. Fordi en miners konto-ID er ukendt, indtil den forrige blok offentliggøres, kan ingen deltager forudsige fremtidige scoopvalg. Dette forebygger selektiv forberegning eller strategisk plotting og sikrer, at hver blok introducerer ægte frisk miningarbejde.

### 4.3 Forgingproces

Mining i PoCX består af at transformere gemte data til et bevis drevet udelukkende af generationssignaturen. Selvom processen er deterministisk, sikrer signaturens uforudsigelighed, at minere ikke kan forberede sig på forhånd og gentagne gange skal tilgå deres gemte plots.

**Udfordringsafledning (scoopvalg):** Mineren hasher den nuværende generationssignatur med blokhøjden for at få et scoop-indeks i intervallet 0–4095. Dette indeks bestemmer, hvilket 64-byte segment af hver gemt nonce deltager i beviset. Fordi generationssignaturen afhænger af den forrige bloks plotkonto, bliver scoopvalg først kendt i øjeblikket for blokoffentliggørelse.

**Bevisevaluering (kvalitetsberegning):** For hver nonce i et plot henter mineren den valgte scoop og hasher den sammen med generationssignaturen for at få en kvalitet – en 64-bit værdi, hvis størrelse bestemmer minerens konkurrenceevne. Lavere kvalitet svarer til et bedre bevis.

**Deadlineformation (Time Bending):** Den rå deadline er proportional med kvaliteten og omvendt proportional med base target. I ældre PoC-designs fulgte disse deadlines en stærkt skæv eksponentiel fordeling, der producerede lange haleforsinkelser, der ikke gav yderligere sikkerhed. PoCX transformerer den rå deadline ved hjælp af Time Bending (afsnit 4.4), reducerer varians og sikrer forudsigelige blokintervaller. Når den bendede deadline udløber, forger mineren en blok ved at indlejre beviset og signere det med den effektive forging-nøgle.

### 4.4 Time Bending

Proof of Capacity producerer eksponentielt fordelte deadlines. Efter en kort periode – typisk nogle få dusin sekunder – har hver miner allerede identificeret deres bedste bevis, og enhver yderligere ventetid bidrager kun med latens, ikke sikkerhed.

Time Bending omformer fordelingen ved at anvende en kubikrodstransformation:

`deadline_bended = scale × (raw_quality / base_target)^(1/3)`

Hvor `scale = block_time / (block_time^(1/3) × Γ(4/3))` og `Γ(4/3) ≈ 0.893`. Gamma-normaliseringen sikrer, at den forventede bloktid (120 sekunder) bevares, mens variansen reduceres dramatisk. Korte deadlines strækkes, hvilket forbedrer blokpropagering og netværkssikkerhed. Lange deadlines komprimeres, hvilket forhindrer, at afvigere forsinker kæden.

![Bloktidsfordelinger](../../blocktime_distributions.svg)

Time Bending opretholder informationsindholdet i det underliggende bevis. Det modificerer ikke konkurrenceevne blandt minere; det omfordeler kun ventetid for at producere glattere, mere forudsigelige blokintervaller. Implementeringen bruger fikspunkt-aritmetik (Q42-format) og 256-bit heltal for at sikre deterministiske resultater på tværs af alle platforme.

### 4.5 Sværhedsjustering

PoCX regulerer blokproduktion ved hjælp af base target, et omvendt mål for sværhedsgraden. Den forventede bloktid er proportional med forholdet `quality / base_target`, så forøgelse af base target accelererer blokoprettelse, mens reduktion af det sænker kæden.

Sværhedsgraden justeres ved hver blok ved hjælp af et rullende vindue på 24 blokke. Det faktiske tidsrum beregnes som en hybridkorrektion: `actual_timespan = total_wait - Σ(bended_deadlines) + Σ(quality_adj)`, hvor `quality_adj` er hver bloks rå deadline (`quality / base_target`), hvilket kompenserer for Time Bendings effekt på de observerede bloktider. Denne hyppige justering er nødvendig, fordi lagerkapacitet kan tilføjes eller fjernes hurtigt – i modsætning til Bitcoins hashkraft, der ændrer sig langsommere.

Justeringen følger to vejledende begrænsninger: **Gradualitet** – det målte tidsrum begrænses til mellem det halve og det dobbelte af målet, og pr.-blok-ændringer er begrænsede (±20% maksimalt) for at undgå oscillationer eller manipulation; **Hærdning** – base target kan ikke overstige sin genesis-værdi, hvilket forebygger, at netværket nogensinde sænker sværhedsgraden under de oprindelige sikkerhedsantagelser.

### 4.6 Blokgyldighed

En blok i PoCX er gyldig, når den præsenterer et verificerbart lagerafledt bevis, der er konsistent med konsensustilstanden. Validatorer genberegner uafhængigt scoopvalget, udleder den forventede kvalitet fra den indsendte nonce og plotmetadata, anvender Time Bending-transformationen og bekræfter, at mineren var berettiget til at forge blokken på det erklærede tidspunkt.

Specifikt kræver en gyldig blok: deadlinen er udløbet siden forælderblokken; den indsendte kvalitet matcher den beregnede kvalitet for beviset; skaleringsniveauet ligger inden for det accepterede interval (netværksminimum eller et niveau over); generationssignaturen matcher den forventede værdi; base target matcher den forventede værdi; og bloksignaturen kommer fra den effektive underskriver. Coinbase-destinationen er ikke en del af disse regler: som standard betaler den forgende node et enkelt output til den effektive underskriver, og en pool kan i stedet angive en udbetalingsfordeling, hvis rest går til den effektive underskriver.

---

## 5. Forging Assignments

### 5.1 Motivation

Forging assignments tillader plotejere at delegere blokforging-autoritet uden nogensinde at opgive ejerskab af deres plots. Denne mekanisme muliggør pool-mining og cold-storage-opsætninger, mens sikkerhedsgarantierne for PoCX bevares.

I pool-mining kan plotejere autorisere en pool til at forge blokke på deres vegne. Poolen samler blokke og distribuerer belønninger, men den får aldrig custody over selve plottene. Delegering er reversibel, når assignmenten er aktiv, og plotejere forbliver frie til at forlade en pool eller ændre konfigurationer uden genplotning.

Assignments understøtter også en ren adskillelse mellem kolde og varme nøgler. Den private nøgle, der kontrollerer plottet, kan forblive offline, mens en separat forging-nøgle – gemt på en online maskine – producerer blokke. Et kompromis af forging-nøglen kompromitterer derfor kun forging-autoritet, ikke ejerskab. Plottet forbliver sikkert, og assignmenten kan tilbagekaldes, hvilket bringer forging-nøglens autoritet til ophør, når tilbagekaldelsesforsinkelsen er udløbet.

Forging assignments giver således operationel fleksibilitet, mens princippet om, at kontrol over gemt kapacitet aldrig må overføres til mellemænd, opretholdes.

### 5.2 Assignment-protokol

Assignments erklæres gennem OP_RETURN-transaktioner for at undgå unødvendig vækst af UTXO-sættet. En assignment-transaktion specificerer plotadressen og forging-adressen, der er autoriseret til at producere blokke ved hjælp af det plots kapacitet. En tilbagekaldelsestransaktion indeholder kun plotadressen. I begge tilfælde beviser plotejeren kontrol ved at signere forbrugsinputtet af transaktionen.

Hver assignment skrider frem gennem en sekvens af veldefinerede tilstande (UNASSIGNED, ASSIGNING, ASSIGNED, REVOKING, REVOKED). Efter at en assignment-transaktion bekræftes, går systemet ind i en kort aktiveringsfase. Denne forsinkelse – 30 blokke, omkring en time – sikrer stabilitet under blokvæddeløb og forebygger fjendtligt hurtigt skift af forging-identiteter. Når denne aktiveringsperiode udløber, bliver assignmenten aktiv og forbliver det, indtil plotejeren udsteder en tilbagekaldelse.

Tilbagekaldelser overgår til en længere forsinkelsesperiode på 720 blokke, ca. en dag. I denne tid forbliver den tidligere forging-adresse aktiv. Denne længere forsinkelse giver operationel stabilitet for pools, forebygger strategisk "assignment-hopping" og giver infrastrukturudbydere nok sikkerhed til at operere effektivt. Efter at tilbagekaldelsesforsinkelsen er udløbet, er tilbagekaldelsen gennemført, og plotejeren er fri til at udpege en ny forging-nøgle.

Assignment-tilstanden vedligeholdes i en konsensuslag-struktur parallelt med UTXO-sættet og understøtter undo-data til sikker håndtering af kædereorganiseringer.

### 5.3 Valideringsregler

For hver blok bestemmer validatorer den effektive underskriver – adressen, der skal signere blokken, og som modtager coinbase-belønningen som standard. Denne underskriver afhænger udelukkende af assignment-tilstanden ved blokkens højde.

Hvis der ikke eksisterer nogen assignment, eller assignmenten endnu ikke har færdiggjort sin aktiveringsfase, forbliver plotejeren den effektive underskriver. Når en assignment bliver aktiv, skal den tildelte forging-adresse signere. Under tilbagekaldelse fortsætter forging-adressen med at signere, indtil tilbagekaldelsesforsinkelsen udløber. Først derefter vender autoritet tilbage til plotejeren.

Validatorer håndhæver, at bloksignaturen er produceret af den effektive underskriver, og at alle overgange følger de foreskrevne aktiverings- og tilbagekaldelsesforsinkelser. Coinbase-destinationen håndhæves ikke af konsensus: som standard betaler den forgende node et enkelt output til den effektive underskriver, og en valgfri udbetalingsfordeling kan angive yderligere outputs, hvor en eventuel rest går til den effektive underskriver. Kun plotejeren kan oprette eller tilbagekalde assignments; forging-nøgler kan ikke modificere eller udvide deres egne tilladelser.

Forging assignments introducerer således fleksibel delegering uden at introducere tillid. Ejerskab af den underliggende kapacitet forbliver altid kryptografisk forankret til plotejeren, mens forging-autoritet kan delegeres, roteres eller tilbagekaldes, efterhånden som operationelle behov udvikler sig.

---

## 6. Dynamisk skalering

Efterhånden som hardware udvikler sig, falder omkostningerne ved at beregne plots i forhold til at læse forberegnet arbejde fra disk. Uden modforanstaltninger kunne angribere til sidst generere beviser on-the-fly hurtigere end minere, der læser gemt arbejde, hvilket underminerer sikkerhedsmodellen for Proof of Capacity.

For at bevare den tilsigtede sikkerhedsmargin implementerer PoCX en skaleringsplan: det mindste krævede skaleringsniveau for plots stiger over tid. Hvert skaleringsniveau Xn, som beskrevet i afsnit 3.5, indlejrer eksponentielt mere proof-of-work inden i plotstrukturen, hvilket sikrer, at minere fortsat forpligter betydelige lagerressourcer, selv efterhånden som beregning bliver billigere.

Planen tilpasser sig netværkets økonomiske incitamenter, særligt blokbelønningshalveringer. Efterhånden som belønningen pr. blok falder, stiger minimumsniveauet gradvist, hvilket bevarer balancen mellem plottingsindsats og miningpotentiale:

| Periode | År | Halveringer | Min. skalering | Plotarbejde (vs. POC2-baseline) |
|---------|-----|------------|----------------|-------------------------|
| Epoke 0 | 0-4 | 0 | X1 | 2× POC2 |
| Epoke 1 | 4-12 | 1-2 | X2 | 4× POC2 |
| Epoke 2 | 12-28 | 3-6 | X3 | 8× POC2 |
| Epoke 3 | 28-60 | 7-14 | X4 | 16× POC2 |
| Epoke 4 | 60-124 | 15-30 | X5 | 32× POC2 |
| Epoke 5 | 124+ | 31+ | X6 | 64× POC2 |

Multiplikatorkolonnen er udtrykt relativt til det uhærdede **POC2**-baseline-format. Da det hærdede X1-format allerede indlejrer 2× arbejdet i POC2, er niveau Xn lig med 2ⁿ × POC2 – svarende til 2^(n-1) × X1, i overensstemmelse med definitionen pr. niveau i afsnit 3.5.

Minere kan valgfrit forberede plots, der overstiger det nuværende minimum med et niveau, hvilket tillader dem at planlægge forud og undgå øjeblikkelige opgraderinger, når netværket overgår til den næste epoke. Dette valgfrie trin giver ikke yderligere fordel med hensyn til bloksandsynlighed – det tillader blot en glattere operationel overgang.

Blokke indeholdende beviser under minimumsskaleringsniveauet for deres højde, eller mere end et niveau over det, betragtes som ugyldige. Validatorer kontrollerer det erklærede skaleringsniveau i beviset mod det aktuelle netværkskrav under konsensusvalidering, hvilket sikrer, at alle deltagende minere opfylder de udviklende sikkerhedsforventninger.

---

## 7. Miningarkitektur

PoCX adskiller konsensuskritiske operationer fra de ressourceintensive opgaver ved mining og muliggør både sikkerhed og effektivitet. Noden vedligeholder blockchainen, validerer blokke, styrer mempoolen og eksponerer en RPC-grænseflade. Eksterne minere håndterer plotlagring, scooplæsning, kvalitetsberegning og deadlinestyring. Denne adskillelse holder konsensuslogik simpel og reviderbar, mens den tillader minere at optimere til diskgennemstrømning.

### 7.1 Mining RPC-grænseflade

Minere interagerer med noden gennem et minimalt sæt af RPC-kald. RPC'en `get_mining_info` giver den nuværende blokhøjde, generationssignatur, base target, målkvalitet, hashen af det aktuelle kæde-tip og det acceptable interval af plotskaleringsniveauer. Ved hjælp af denne information beregner minere kandidatnonces. RPC'en `submit_nonce` tillader minere at indsende en foreslået løsning, inklusive konto-ID, plot-seed, nonce og skaleringsniveau. Noden evaluerer indsendelsen og svarer med den beregnede kvalitet og time-bendede deadline, hvis beviset er gyldigt.

### 7.2 Forging-scheduler

Noden vedligeholder en forging-scheduler, der sporer indgående indsendelser og kun bevarer den bedste løsning for det aktuelle kæde-tip. Indsendte nonces sættes i kø med indbyggede beskyttelser mod indsendelsesflooding eller denial-of-service-angreb. Scheduleren venter, indtil den beregnede deadline udløber, eller en bedre løsning ankommer, hvorefter den samler en blok, signerer den med den effektive forging-nøgle og offentliggør den til netværket.

### 7.3 Defensiv forging

For at forebygge timingangreb eller incitamenter til urmanipulation implementerer PoCX defensiv forging. Hvis en konkurrerende blok bygget på samme forælderblok ankommer, sammenligner scheduleren den lokale løsning med den nye blok. Hvis den lokale kvalitet er overlegen, forger noden øjeblikkelig i stedet for at vente på den oprindelige deadline. Dette sikrer, at minere ikke kan opnå en fordel blot ved at justere lokale ure; den bedste løsning sejrer altid, hvilket bevarer fairness og netværkssikkerhed.

---

## 8. Sikkerhedsanalyse

### 8.1 Trusselmodel

PoCX modellerer modstandere med betydelige, men begrænsede kapaciteter. Angribere kan forsøge at overbelaste netværket med ugyldige transaktioner, misdannede blokke eller fabrikerede beviser for at stresseteste valideringsstier. De kan frit manipulere deres lokale ure og kan forsøge at udnytte kanttilfælde i konsensusadfærd såsom tidsstempelhåndtering, sværhedsjusteringsdynamik eller reorganiseringsregler. Modstandere forventes også at sonde efter muligheder for at omskrive historie gennem målrettede forks af kæden.

Modellen antager, at ingen enkelt part kontrollerer et flertal af den samlede netværkslagringskapacitet. Som med enhver ressourcebaseret konsensusmekanisme kan en 51%-kapacitetsangriber ensidigt reorganisere kæden; denne fundamentale begrænsning er ikke specifik for PoCX. PoCX antager også, at angribere ikke kan beregne plotdata hurtigere end ærlige minere kan læse det fra disk. Skaleringsplanen (afsnit 6) sikrer, at det beregningsmæssige gab, der kræves til sikkerhed, vokser over tid, efterhånden som hardware forbedres.

De følgende afsnit undersøger hver større angrebsklasse i detaljer og beskriver de modforanstaltninger, der er indbygget i PoCX.

### 8.2 Kapacitetsangreb

Ligesom i PoW kan en angriber med flertalskapacitet omskrive historie (et 51%-angreb). At opnå dette kræver anskaffelse af et fysisk lageraftryk større end det ærlige netværk – en dyr og logistisk krævende bestræbelse. Når hardwaren er anskaffet, er driftsomkostningerne lave, men den indledende investering skaber et stærkt økonomisk incitament til at opføre sig ærligt: at underminere kæden ville skade værdien af angriberens egen aktivbase.

PoC undgår også nothing-at-stake-problemet forbundet med PoS. Selvom minere kan scanne plots mod flere konkurrerende forks, forbruger hver scanning reel tid – typisk i størrelsesordenen titals sekunder pr. kæde. Med et 120-sekunders blokinterval begrænser dette iboende multi-fork-mining, og forsøg på at mine mange forks samtidig forringer ydeevnen på dem alle. Fork-mining er derfor ikke omkostningsfrit; det er fundamentalt begrænset af I/O-gennemstrømning.

Selv hvis fremtidig hardware tillod nær-øjeblikkelig plotscanning (f.eks. højhastigheds-SSD'er), ville en angriber stadig stå over for et betydeligt fysisk ressourcekrav for at kontrollere et flertal af netværkskapacitet, hvilket gør et 51%-stil angreb dyrt og logistisk udfordrende.

Endelig er kapacitetsangreb langt sværere at leje end hashkraftangreb. GPU-beregning kan anskaffes på efterspørgsel og omdirigeres til enhver PoW-kæde øjeblikkelig. I modsætning hertil kræver PoC fysisk hardware, tidskrævende plotting og igangværende I/O-operationer. Disse begrænsninger gør kortsigtede, opportunistiske angreb langt mindre gennemførlige.

### 8.3 Timingangreb

Timing spiller en mere kritisk rolle i Proof of Capacity end i Proof of Work. I PoW påvirker tidsstempler primært sværhedsjustering; i PoC bestemmer de, om en miners deadline er udløbet, og dermed om en blok er berettiget til forging. Deadlines måles i forhold til forælderblokkens tidsstempel, men en nodes lokale ur bruges til at bedømme, om en indgående blok ligger for langt i fremtiden. Af denne grund håndhæver PoCX en stram tidsstempeltolerance: en bloks tidsstempel må højst ligge 15 sekunder foran den validerende nodes lokale ur (sammenlignet med Bitcoins 2-timers vindue). Grænsen virker begge veje: blokke fra en miner, hvis ur går for hurtigt, afvises, og en node, hvis ur går for langsomt, afviser gyldige indgående blokke.

Noder bør derfor synkronisere deres ure ved hjælp af NTP eller en ækvivalent tidskilde. PoCX undgår bevidst at stole på netværksinterne tidskilder for at forhindre angribere i at manipulere opfattet netværkstid. Noder overvåger deres egen drift og udsender en advarsel, hvis det lokale ur afviger mere end 10 sekunder fra medianen af deres peers' ure; denne sammenligning er kun vejledende og justerer aldrig den tid, der bruges til validering.

Uracceleration – at køre et hurtigt lokalt ur for at forge lidt tidligere – giver kun marginal fordel. Inden for den tilladte tolerance sikrer defensiv forging (afsnit 7.3), at en miner med en bedre løsning øjeblikkelig offentliggør ved at se en ringere tidlig blok. Et hurtigt ur hjælper kun en miner med at offentliggøre en allerede-vindende løsning et par sekunder tidligere; det kan ikke konvertere et ringere bevis til et vindende.

Forsøg på at manipulere sværhedsgraden via tidsstempler er begrænset af et ±20% pr.-blok-justeringsloft og et 24-blok rullende vindue, hvilket forhindrer minere i at påvirke sværhedsgraden nævneværdigt gennem kortsigtede timingspil.

### 8.4 Tid-hukommelse-afvejningsangreb

Tid-hukommelse-afvejninger forsøger at reducere lagerkrav ved at genberegne dele af plottet on-demand. Tidligere Proof of Capacity-systemer var sårbare over for sådanne angreb, mest bemærkelsesværdigt POC1 scoop-ubalancefejlen og POC2 XOR-transpose-kompressionsangrebet (afsnit 2.4). Begge udnyttede asymmetrier i, hvor dyrt det var at regenerere bestemte dele af plotdata, hvilket tillod modstandere at skære i lager, mens de kun betalte en lille beregningsstraf. Formater uden for PoC-familien har lignende svagheder over for tid-hukommelse-afvejninger; Chias plotformat kan for eksempel reduceres med en faktor på mere end 4.

PoCX fjerner disse angrebsoverflader fuldstændigt gennem sin noncekonstruktion og warpformat. Inden for hver nonce hasher det afsluttende diffusionstrin den fuldstændigt beregnede buffer og XOR'er resultatet på tværs af alle bytes, hvilket sikrer, at hver del af bufferen afhænger af hver anden del og ikke kan genvejsberegnes. Bagefter bytter POC2-shuffle de nedre og øvre halvdele af hver scoop, hvilket udligner den beregningsmæssige omkostning ved at gendanne enhver scoop.

PoCX eliminerer yderligere POC2 XOR-transpose-kompressionsangrebet ved at udlede sit hærdede X1-format, hvor hver scoop er XOR af en direkte og en transponeret position på tværs af parrede warps; dette sammenlåser hver scoop med en hel række og en hel kolonne af underliggende X0-data, så rekonstruktion kræver tusindvis af fulde nonces, hvorved den asymmetriske tid-hukommelse-afvejning fjernes fuldstændigt.

Som resultat er lagring af det fulde plot den eneste beregningsmæssigt levedygtige strategi for minere. Ingen kendt genvej – hvad enten det er delvis plotting, selektiv regenerering, struktureret kompression eller hybrid beregnings-lager-tilgange – giver en meningsfuld fordel. PoCX sikrer, at mining forbliver strengt lagerbundet, og at kapacitet afspejler reel, fysisk forpligtelse.

### 8.5 Assignment-angreb

PoCX bruger en deterministisk tilstandsmaskine til at styre alle plot-til-forger-assignments. Hver assignment skrider frem gennem veldefinerede tilstande – UNASSIGNED → ASSIGNING → ASSIGNED → REVOKING → REVOKED – med håndhævede aktiverings- og tilbagekaldelsesforsinkelser. Dette sikrer, at en miner ikke øjeblikkeligt kan ændre assignments for at snyde systemet eller hurtigt skifte forging-autoritet.

Fordi alle overgange kræver kryptografiske beviser – specifikt signaturer fra plotejeren, der kan verificeres mod input-UTXO'en – kan netværket stole på legitimiteten af hver assignment. Forsøg på at omgå tilstandsmaskinen eller forfalske assignments afvises automatisk under konsensusvalidering. Replay-angreb forebygges ligeledes af standard Bitcoin-stil transaktions-replay-beskyttelser, hvilket sikrer, at hver assignment-handling er unikt knyttet til et gyldigt, ubrugt input.

Kombinationen af tilstandsmaskinestyring, håndhævede forsinkelser og kryptografisk bevis gør assignment-baseret snyd praktisk umuligt: minere kan ikke kapre assignments, udføre hurtig omtildeling under blokvæddeløb eller omgå tilbagekaldelsesplaner.

### 8.6 Signatursikkerhed

Bloksignaturer i PoCX tjener som et kritisk link mellem et bevis og den effektive forging-nøgle og sikrer, at kun autoriserede minere kan producere gyldige blokke.

For at forebygge formbarhedsangreb ekskluderes signaturer fra blokhash-beregningen. Dette eliminerer risici for formbare signaturer, der kunne underminere validering eller tillade blokerstatningsangreb.

For at afbøde denial-of-service-vektorer er signatur- og offentlig nøgle-størrelser faste – 65 bytes til kompakte signaturer og 33 bytes til komprimerede offentlige nøgler – hvilket forhindrer angribere i at oppuste blokke for at udløse ressourceudtømning eller langsommere netværkspropagering.

---

## 9. Implementering

PoCX er implementeret som en modulær udvidelse til Bitcoin Core, med al relevant kode indeholdt i sin egen dedikerede undermappe og aktiveret gennem et feature-flag. Dette design bevarer integriteten af den originale kode og tillader PoCX at blive aktiveret eller deaktiveret rent, hvilket forenkler test, revision og at holde sig synkroniseret med upstream-ændringer.

Integrationen berører kun de væsentlige punkter, der er nødvendige for at understøtte Proof of Capacity. Blokheaderen er blevet udvidet til at inkludere PoCX-specifikke felter, og konsensusvalidering er blevet tilpasset til at behandle lagerbaserede beviser sammen med traditionelle Bitcoin-kontroller. Forging-systemet, der er ansvarligt for styring af deadlines, planlægning og minerindsendelser, er fuldt indeholdt i PoCX-modulerne, mens RPC-udvidelser eksponerer mining- og assignment-funktionalitet til eksterne klienter. For brugere er wallet-grænsefladen blevet forbedret til at styre assignments gennem OP_RETURN-transaktioner, hvilket muliggør gnidningsløs interaktion med de nye konsensusfunktioner.

Alle konsensuskritiske operationer er implementeret i deterministisk C++ uden eksterne afhængigheder, hvilket sikrer tværplatformskonsekvens. Shabal256 bruges til hashing, mens Time Bending og kvalitetsberegning er afhængige af fikspunkt-aritmetik og 256-bit operationer. Kryptografiske operationer såsom signaturverifikation udnytter Bitcoin Cores eksisterende secp256k1-bibliotek.

Ved at isolere PoCX-funktionalitet på denne måde forbliver implementeringen reviderbar, vedligeholdelig og fuldt kompatibel med igangværende Bitcoin Core-udvikling, hvilket demonstrerer, at en fundamentalt ny lagerbundet konsensusmekanisme kan sameksistere med en moden proof-of-work-kodebase uden at forstyrre dens integritet eller brugbarhed.

---

## 10. Netværksparametre

PoCX bygger på Bitcoins netværksinfrastruktur og genbruger dens kædeparameterramme. For at understøtte kapacitetsbaseret mining, blokintervaller, assignment-håndtering og plotskalering er flere parametre blevet udvidet eller tilsidesat. Dette inkluderer bloktidsmål, indledende subsidie, halveringsplan, assignment-aktiverings- og tilbagekaldelsesforsinkelser samt netværksidentifikatorer såsom magic bytes, porte og Bech32-præfikser. Regtest-miljøet justerer yderligere disse parametre for at muliggøre hurtig iteration og lavkapacitetstest.

Tabellerne nedenfor opsummerer de resulterende mainnet-, testnet- og regtest-indstillinger og fremhæver, hvordan PoCX tilpasser Bitcoins kerneparametre til en lagerbundet konsensusmodel.

### 10.1 Mainnet

| Parameter | Værdi |
|-----------|--------|
| Magic bytes | `0xa7 0x3c 0x91 0x5e` |
| Standardport | 8338 |
| Bech32 HRP | `pocx` |
| Bloktidsmål | 120 sekunder |
| Indledende subsidie | 10 BTCX |
| Halveringsinterval | 1050000 blokke (~4 år) |
| Samlet forsyning | ~21 millioner BTCX |
| Assignment-aktivering | 30 blokke |
| Assignment-tilbagekaldelse | 720 blokke |
| Rullende vindue | 24 blokke |

### 10.2 Testnet

| Parameter | Værdi |
|-----------|--------|
| Magic bytes | `0x6d 0xf2 0x48 0xb4` |
| Standardport | 18338 |
| Bech32 HRP | `tpocx` |
| Bloktidsmål | 120 sekunder |
| Andre parametre | Samme som mainnet |

### 10.3 Regtest

| Parameter | Værdi |
|-----------|--------|
| Magic bytes | `0xfa 0xbf 0xb5 0xda` |
| Standardport | 18444 |
| Bech32 HRP | `rpocx` |
| Bloktidsmål | 120 sekunder |
| Halveringsinterval | 500 blokke |
| Assignment-aktivering | 4 blokke |
| Assignment-tilbagekaldelse | 8 blokke |
| Lavkapacitetstilstand | Aktiveret (~16 MiB plots, 64 nonces) |

---

## 11. Relateret arbejde

Gennem årene har flere blockchain- og konsensusprojekter udforsket lagerbaserede eller hybride miningmodeller. PoCX bygger på denne slægtslinje, mens det introducerer forbedringer i sikkerhed, effektivitet og kompatibilitet.

**Burstcoin / Signum.** Burstcoin introducerede det første praktiske Proof-of-Capacity (PoC)-system i 2014 og definerede kernebegreber såsom plots, nonces, scoops og deadline-baseret mining. Dets efterfølger Signum (det omdøbte Burstcoin) udvidede økosystemet og udviklede sig til sidst til det, der er kendt som Proof-of-Commitment (PoC+), der kombinerer lagerforpligtelse med valgfrit staking for at påvirke effektiv kapacitet. PoCX arver det lagerbaserede miningfundament fra disse projekter, men adskiller sig betydeligt gennem et hærdet plotformat (XOR-transpose-kodning), dynamisk plotarbejdsskalering, deadline-udglatning ("Time Bending") og et fleksibelt assignment-system – alt imens det forankres i Bitcoin Core-kodebasen snarere end i en selvstændig kodebase.

**Chia.** Chia implementerer Proof of Space and Time, der kombinerer diskbaserede lagerbeviser med en tidskomponent håndhævet via Verifiable Delay Functions (VDFs). Dets design adresserer visse bekymringer om bevisgenbrug og frisk udfordringsgenerering, distinkt fra klassisk PoC. PoCX adopterer ikke den tidsforankrede bevismodel; i stedet opretholder det en lagerbundet konsensus med forudsigelige intervaller, optimeret til langsigtet kompatibilitet med UTXO-økonomi og Bitcoin-afledt værktøj.

**Spacemesh.** Spacemesh foreslår et Proof-of-Space-Time (PoST)-skema ved hjælp af en DAG-baseret (mesh) netværkstopologi. I denne model skal deltagere periodisk bevise, at allokeret lager forbliver intakt over tid, snarere end at stole på et enkelt forberegnet datasæt. PoCX verificerer derimod lagerforpligtelse kun ved bloktid – med hærdede plotformater og rigorøs bevisvalidering – og undgår overheaden af kontinuerlige lagerbeviser, mens effektivitet og decentralisering bevares.

---

## 12. Konklusion

Bitcoin-PoCX demonstrerer, at energieffektiv konsensus kan integreres i Bitcoin Core, mens Bitcoins sikkerhedsegenskaber og økonomiske model bevares. Nøglebidrag inkluderer XOR-transpose-kodning (tvinger angribere til at beregne 4096 nonces pr. opslag, eliminerer kompressionsangrebet), Time Bending-algoritmen (fordelingstransformation reducerer bloktidsvarians), forging assignment-systemet (OP_RETURN-baseret delegering muliggør ikke-custodial pool-mining), dynamisk skalering (tilpasset halveringer for at opretholde sikkerhedsmarginer) og minimal integration (feature-flagget kode isoleret i en dedikeret mappe).

Systemet har været aktivt på mainnet siden 3. maj 2026. Miningkraft stammer fra lagerkapacitet snarere end hashrate, hvilket reducerer energiforbrug med størrelsesordener, mens Bitcoins beviste økonomiske model opretholdes.

---

## Referencer

Bitcoin Core. *Bitcoin Core Repository.* https://github.com/bitcoin/bitcoin

Burstcoin. *Proof of Capacity Technical Documentation.* 2014.

NIST. *SHA-3 Competition: Shabal.* 2008.

Cohen, B., Pietrzak, K. *The Chia Network Blockchain.* 2019.

Spacemesh. *Spacemesh Protocol Documentation.* 2021.

PoC Consortium. *PoCX Framework.* https://github.com/PoC-Consortium/pocx

PoC Consortium. *Bitcoin-PoCX Integration.* https://github.com/PoC-Consortium/bitcoin-pocx

---

## Ændringshistorik

### Version 2.1 (december 2026)

**Lempet begrænsning: coinbase-destination.** Version 2.0 angav, at en gyldig blok skal betale sin coinbase til den effektive underskrivers adresse. Denne begrænsning blev fjernet før mainnet-lanceringen: mainnet-releasen v30.2 (3. maj 2026) indeholder den ikke, så den har aldrig været en konsensusregel på mainnet. Den effektive underskriver skal stadig signere blokken, men kan bestemme, hvor belønningen går hen: som standard betaler den forgende node et enkelt output til den effektive underskriver, og siden v30.2.2 (12. juni 2026) kan en pool angive en udbetalingsfordeling, hvis rest går til den effektive underskriver. Dette gør det muligt for en pool at betale sine deltagere direkte i coinbasen. Afsnit 4.6 og 5.3 er ændret tilsvarende.

**Rettelser.** Følgende udsagn er gjort mere præcise, så de svarer til implementeringen; selve protokollen er uændret:

- Resumé og afsnit 1: Bitcoin-PoCX er en separat kæde med sin egen genesis-blok, bygget på en fork af Bitcoin Core-softwaren.
- Afsnit 2.2: scoop-indekset vælges ud fra blokkens egen generationssignatur og højde.
- Afsnit 4.2 og 4.3: generationssignaturen udledes fra den forrige bloks generationssignatur og plotkonto, uafhængigt af enhver forging assignment.
- Afsnit 4.5: det målte tidsrum, der bruges til sværhedsjustering, begrænses til mellem det halve og det dobbelte af målet; `quality_adj` er defineret.
- Afsnit 4.6 og 6: det accepterede skaleringsniveau er netværksminimum eller et niveau over.
- Afsnit 5.1: en tilbagekaldelse bringer forging-nøglens autoritet til ophør, når tilbagekaldelsesforsinkelsen er udløbet, ikke med det samme; en assignment kan tilbagekaldes, når den er aktiv.
- Afsnit 7.1: `get_mining_info` rapporterer målkvaliteten og hashen af det aktuelle kæde-tip; `submit_nonce` tager konto-ID, plot-seed, nonce og skaleringsniveau og returnerer den beregnede kvalitet og den time-bendede deadline.
- Afsnit 7.2: scheduleren bevarer den bedste løsning for det aktuelle kæde-tip.
- Afsnit 7.3: defensiv forging udløses af en konkurrerende blok bygget på samme forælderblok.
- Afsnit 8.3: en bloks tidsstempel må højst ligge 15 sekunder foran den validerende nodes ur; der er ingen særskilt grænse bagud ud over forælderblokkens tidsstempel. Uradvarslen sammenligner det lokale ur med medianen af peers' ure og er kun vejledende.
- Afsnit 8.4: bemærkningen om plotformater uden for PoC-familien er formuleret mere forsigtigt.
- Afsnit 10: kun regtest-miljøet justerer parametrene for hurtig iteration.

### Version 2.0 (december 2025)

Første udgivelse, som udkast. Mainnet-status blev tilføjet efter lanceringen den 3. maj 2026.

---

- **Licens**: MIT
- **Organisation**: Proof of Capacity Consortium
- **Status**: Mainnet aktivt (siden 3. maj 2026)
