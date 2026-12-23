[← Předchozí: Forging přiřazení](4-forging-assignments.md) | [📘 Obsah](index.md) | [Další: Síťové parametry →](6-network-parameters.md)

---

# Kapitola 5: Časová synchronizace a bezpečnost

## Přehled

Konsenzus PoCX vyžaduje přesnou časovou synchronizaci napříč sítí. Tato kapitola dokumentuje bezpečnostní mechanismy související s časem, toleranci driftu hodin a obranné chování při forgingu.

**Klíčové mechanismy**:
- 15sekundová tolerance budoucnosti pro časová razítka bloků
- Systém varování při 10sekundovém driftu hodin
- Obranný forging (ochrana proti manipulaci s hodinami)
- Integrace algoritmu Time Bending

---

## Obsah

1. [Požadavky na časovou synchronizaci](#požadavky-na-časovou-synchronizaci)
2. [Detekce driftu hodin a varování](#detekce-driftu-hodin-a-varování)
3. [Mechanismus obranného forgingu](#mechanismus-obranného-forgingu)
4. [Analýza bezpečnostních hrozeb](#analýza-bezpečnostních-hrozeb)
5. [Osvědčené postupy pro provozovatele uzlů](#osvědčené-postupy-pro-provozovatele-uzlů)
6. [Designová rozhodnutí a zdůvodnění](#designová-rozhodnutí-a-zdůvodnění)

---

## Požadavky na časovou synchronizaci

### Konstanty a parametry

**Konfigurace Bitcoin-PoCX:**
```cpp
// src/chain.h
static constexpr int64_t MAX_FUTURE_BLOCK_TIME = 15;  // 15 sekund

// src/node/timeoffsets.h
static constexpr std::chrono::seconds WARN_THRESHOLD{10};  // 10 sekund
```

### Validační kontroly

**Validace časového razítka bloku** (`src/validation.cpp:ContextualCheckBlockHeader()`):
```cpp
// 1. Kontrola budoucnosti: časové razítko <= nyní + 15 sekund
if (block.Time() > NodeClock::now() + std::chrono::seconds{MAX_FUTURE_BLOCK_TIME}) {
    return state.Invalid("time-too-new");
}

// 2. Monotónní kontrola: časové razítko >= časové razítko předchozího bloku
if (block.nTime < pindexPrev->nTime) {
    return state.Invalid("time-too-old");
}

// 3. Kontrola deadline: uplynulý čas >= deadline
uint32_t elapsed_time = block.nTime - pindexPrev->nTime;
if (poc_time > elapsed_time) {
    return state.Invalid("bad-pocx-timing");
}
```

### Tabulka dopadu driftu hodin

| Offset hodin | Může synchronizovat? | Může těžit? | Stav validace | Konkurenční efekt |
|--------------|---------------------|-------------|---------------|-------------------|
| -30s pomalé | ❌ NE - Kontrola budoucnosti selže | N/A | Uzel izolován | Nemůže participovat |
| -14s pomalé | ✅ Ano | ✅ Ano | Pozdní forging, projde validací | Prohrává závody |
| 0s perfektní | ✅ Ano | ✅ Ano | Optimální | Optimální |
| +14s rychlé | ✅ Ano | ✅ Ano | Brzký forging, projde validací | Vyhrává závody ⚠️ |
| +16s rychlé | ✅ Ano | ❌ Kontrola budoucnosti selže | Nemůže šířit bloky | Může synchronizovat, nemůže těžit |

**Klíčový poznatek**: 15sekundové okno je symetrické pro participaci (±14.9s), ale rychlé hodiny poskytují neférovou konkurenční výhodu v rámci tolerance.

### Integrace Time Bending

Algoritmus Time Bending (podrobně v [Kapitole 3](3-consensus-and-mining.md#krok-7-výpočet-time-bending)) transformuje surové deadliny pomocí třetí odmocniny:

```
time_bended_deadline = scale × (raw_deadline)^(1/3)
```

**Interakce s driftem hodin**:
- Lepší řešení se stále forgují jako první (transformace je monotónní), ale velmi krátké deadliny se prodlužují a dlouhé zkracují
- Drift hodin ovlivňuje čas forgingu relativně k síti
- Obranný forging zajišťuje soutěž založenou na kvalitě navzdory varianci časování

---

## Detekce driftu hodin a varování

### Systém varování

Bitcoin-PoCX monitoruje časový offset mezi lokálním uzlem a síťovými peery.

**Varovná zpráva** (když drift překročí 10 sekund):
> "Your computer's date and time appear to be more than 10 seconds out of sync with the network, this may lead to PoCX consensus failure. Please check your system clock."
>
> (Datum a čas vašeho počítače se zdají být o více než 10 sekund mimo synchronizaci se sítí, což může vést k selhání konsenzu PoCX. Zkontrolujte prosím systémové hodiny.)

**Implementace**: `src/node/timeoffsets.cpp`

### Zdůvodnění návrhu

**Proč 10 sekund?**
- Poskytuje 5sekundový bezpečnostní buffer před limitem 15sekundové tolerance
- Přísnější než výchozí Bitcoin Core (10 minut)
- Vhodné pro požadavky časování PoC

**Preventivní přístup**:
- Včasné varování před kritickým selháním
- Umožňuje provozovatelům proaktivně opravit problémy
- Snižuje fragmentaci sítě z časově souvisejících selhání

---

## Mechanismus obranného forgingu

### Co to je

Obranný forging je standardní chování uzlu v Bitcoin-PoCX, které eliminuje výhody založené na časování při produkci bloků. Když váš uzel přijme konkurenční blok postavený na stejném rodiči (stejná výška, stejný tip), automaticky zkontroluje, zda máte lepší řešení. Pokud ano, okamžitě vyforguje váš blok, čímž zajistí soutěž založenou na kvalitě místo soutěže založené na manipulaci s hodinami.

### Problém

Konsenzus PoCX umožňuje bloky s časovými razítky až 15 sekund v budoucnosti. Tato tolerance je nezbytná pro globální síťovou synchronizaci. Vytváří však příležitost pro manipulaci s hodinami:

**Bez obranného forgingu:**
- Těžař A: Správný čas, kvalita 800 (lepší), čeká na správný deadline
- Těžař B: Rychlé hodiny (+14s), kvalita 1000 (horší), forguje o 14 sekund dříve
- Výsledek: Těžař B vyhrává závod navzdory horší práci proof-of-capacity

**Problém:** Manipulace s hodinami poskytuje výhodu i při horší kvalitě, což podkopává princip proof-of-capacity.

### Řešení: Dvouvrstvá obrana

#### Vrstva 1: Varování při driftu hodin (preventivní)

Bitcoin-PoCX monitoruje časový offset mezi vaším uzlem a síťovými peery. Pokud se vaše hodiny odchýlí o více než 10 sekund od síťového konsenzu, dostanete varování upozorňující vás na opravu problémů s hodinami, než způsobí potíže.

#### Vrstva 2: Obranný forging (reaktivní)

Když jiný těžař publikuje blok na stejném rodiči, na kterém těžíte:

1. **Detekce**: Váš uzel identifikuje soutěž ve stejné výšce
2. **Validace**: Extrahuje a validuje kvalitu konkurenčního bloku
3. **Porovnání**: Zkontroluje, zda je vaše kvalita lepší
4. **Odpověď**: Pokud je lepší, lokálně odmítne konkurenční blok (nepenalizující `pocx-defensive-forge`) a okamžitě vyforguje váš blok

**Výsledek:** Zbytek sítě přijme oba bloky a vybere ten s lepší kvalitou prostřednictvím standardního řešení forků.

### Jak to funguje

#### Scénář: Soutěž ve stejné výšce

```
Čas 150s: Těžař B (hodiny +10s) forguje s kvalitou 1000
          → Časové razítko bloku ukazuje 160s (10s v budoucnosti)

Čas 150s: Váš uzel přijímá blok těžaře B
          → Detekuje: stejná výška, kvalita 1000
          → Vy máte: kvalitu 800 (lepší!)
          → Akce: Lokálně odmítnout blok těžaře B, okamžitě vyforgovat vlastní
          → Časové razítko bloku je posunuto vpřed o zbývající deadline, aby
            kontrola deadline prošla (musí zůstat v rámci 15s tolerance)

Čas 152s: Ostatní uzly validují oba bloky
          → Oba platné (v rámci 15s tolerance)
          → Kvalita 800 vyhrává (nižší = lepší)
          → Váš blok se stává tipem řetězce
```

#### Scénář: Skutečný reorg

```
Vaše těžební výška 100, konkurent publikuje blok 99
→ Není soutěž ve stejné výšce
→ Obranný forging se NESPOUŠTÍ
→ Pokračuje normální zpracování reorgu
```

### Výhody

**Nulová motivace pro manipulaci s hodinami**
- Rychlé hodiny pomáhají pouze tehdy, pokud již máte nejlepší kvalitu
- Manipulace s hodinami se stává ekonomicky nesmyslnou

**Vynucena soutěž založená na kvalitě**
- Nutí těžaře soutěžit na skutečné práci proof-of-capacity
- Zachovává integritu konsenzu PoCX

**Bezpečnost sítě**
- Odolná vůči strategiím zneužívajícím časování
- Nevyžaduje žádné změny konsenzu - čistě chování uzlu

**Plně automatické**
- Nevyžaduje žádnou konfiguraci
- Spouští se pouze když je to nutné
- Standardní chování ve všech uzlech Bitcoin-PoCX

### Kompromisy

**Minimální zvýšení míry osiřelých bloků**
- Záměrné - útočné bloky jsou osiřelé
- Vyskytuje se pouze během skutečných pokusů o manipulaci s hodinami
- Přirozený výsledek řešení forků založeného na kvalitě

**Krátká síťová soutěž**
- Síť krátce vidí dva soutěžící bloky
- Vyřeší se během sekund prostřednictvím standardní validace
- Stejné chování jako simultánní těžba v Bitcoinu

### Technické podrobnosti

- Spouští se pouze při soutěži ve stejné výšce
- Používá data v paměti (žádné diskové I/O)
- Validace se dokončí v milisekundách
- Kompaktní implementace v `scheduler.cpp` a `defensive_forge.cpp`
- Znovu používá existující validační infrastrukturu
- Dvě krátká získání mutexu

---

## Analýza bezpečnostních hrozeb

### Útok rychlými hodinami (zmírněn obranným forgingem)

**Vektor útoku**:
Těžař s hodinami **+14s dopředu** může:
1. Přijímat bloky normálně (jejich časová razítka se hodinám útočníka jeví jako stará)
2. Forgovat bloky okamžitě, když uplyne deadline
3. Vysílat bloky, které se zdají být 14s "brzy" pro síť
4. **Bloky jsou přijaty** (v rámci 15s tolerance)
5. **Vyhrává závody** proti poctivým těžařům

**Dopad bez obranného forgingu**:
Výhoda je omezena na 14.9 sekundy (nestačí k přeskočení významné práce PoC), ale poskytuje konzistentní výhodu v závodech o bloky.

**Zmírnění (obranný forging)**:
- Poctiví těžaři detekují soutěž ve stejné výšce
- Porovnávají hodnoty kvality
- Okamžitě forgují, pokud je kvalita lepší
- **Výsledek**: Rychlé hodiny pomáhají pouze tehdy, pokud již máte nejlepší kvalitu
- **Motivace**: Nulová - manipulace s hodinami se stává ekonomicky nesmyslnou

### Selhání pomalých hodin (kritické)

**Režim selhání**:
Hodiny zpožděné o více než 15 s uzel izolují:
- Nemůže validovat příchozí bloky (kontrola budoucnosti selže)
- Stává se izolovaným od sítě
- Nemůže těžit ani synchronizovat

**Zmírnění**:
- Silné varování při 10s driftu dává 5sekundový buffer před kritickým selháním
- Provozovatelé mohou proaktivně opravit problémy s hodinami
- Jasné chybové zprávy vedou k řešení problémů

---

## Osvědčené postupy pro provozovatele uzlů

### Nastavení časové synchronizace

**Doporučená konfigurace**:
1. **Povolte NTP**: Použijte Network Time Protocol pro automatickou synchronizaci
   ```bash
   # Linux (systemd-timesyncd)
   sudo timedatectl set-ntp true

   # Kontrola stavu
   timedatectl status
   ```

2. **Ověřte přesnost hodin**: Pravidelně kontrolujte časový offset
   ```bash
   # Kontrola stavu synchronizace NTP
   ntpq -p

   # Nebo s chrony
   chronyc tracking
   ```

3. **Monitorujte varování**: Sledujte varování o driftu hodin v logech Bitcoin-PoCX

### Pro těžaře

**Nevyžaduje žádnou akci**:
- Obranný forging je vždy aktivní
- Funguje automaticky
- Jen udržujte systémové hodiny přesné

**Osvědčené postupy**:
- Používejte NTP časovou synchronizaci
- Monitorujte varování o driftu hodin
- Řešte varování okamžitě, pokud se objeví

**Očekávané chování**:
- Soukromá síť nebo síť s jediným těžařem: nespouští se nikdy (žádné konkurenční bloky)
- Veřejná síť: spouští se pouze tehdy, když před vaším deadline dorazí horší konkurenční blok
- Transparentní provoz: Většina těžařů si ho nikdy nevšimne

### Řešení problémů

**Varování: "10 seconds out of sync"** (10 sekund mimo synchronizaci)
- Akce: Zkontrolujte a opravte synchronizaci systémových hodin
- Dopad: 5sekundový buffer před kritickým selháním
- Nástroje: NTP, chrony, systemd-timesyncd

**Chyba: "time-too-new" u příchozích bloků**
- Příčina: Vaše hodiny jsou >15 sekund pomalé
- Dopad: Nemůže validovat bloky, uzel izolován
- Oprava: Okamžitě synchronizujte systémové hodiny

**Chyba: Nelze šířit vyforgované bloky**
- Příčina: Vaše hodiny jsou >15 sekund rychlé
- Dopad: Bloky odmítnuty sítí
- Oprava: Okamžitě synchronizujte systémové hodiny

---

## Designová rozhodnutí a zdůvodnění

### Proč 15sekundová tolerance?

**Zdůvodnění**:
- 15s poskytuje adekvátní ochranu při prevenci fragmentace sítě

**Kompromisy**:
- Těsnější tolerance = více fragmentace sítě z menšího driftu
- Volnější tolerance = více příležitostí pro útoky časováním
- 15s vyvažuje bezpečnost a robustnost

### Proč 10sekundové varování?

**Zdůvodnění**:
- Poskytuje 5sekundový bezpečnostní buffer
- Vhodnější pro PoC než výchozí 10 minut Bitcoinu
- Umožňuje proaktivní opravy před kritickým selháním

### Proč obranný forging?

**Řešený problém**:
- 15sekundová tolerance umožňuje výhodu rychlých hodin
- Konsenzus založený na kvalitě by mohl být podkopán manipulací s časováním

**Výhody řešení**:
- Obrana s nulovými náklady (žádné změny konsenzu)
- Automatický provoz
- Eliminuje motivaci k útoku
- Zachovává principy proof-of-capacity

### Proč žádná vnitrosíťová časová synchronizace?

**Bezpečnostní zdůvodnění**:
- Úprava času založená na peerech je zranitelná vůči Sybil útokům na vnímaný síťový čas; Bitcoin Core ji odstranil
- PoCX se záměrně vyhýbá spoléhání na vnitrosíťové zdroje času
- Systémové hodiny jsou důvěryhodnější než peerový konsenzus
- Provozovatelé by měli synchronizovat pomocí NTP nebo ekvivalentního externího zdroje času
- Uzly monitorují svůj vlastní drift a vydávají varování, pokud se lokální hodiny odchylují o více než 10 sekund od mediánu časového offsetu hlášeného odchozími peery (pouze varování, hodiny se nikdy neupravují)

---

## Reference implementace

**Základní soubory**:
- Validace času: `src/validation.cpp:ContextualCheckBlockHeader()`
- Konstanta tolerance budoucnosti: `src/chain.h`
- Práh varování: `src/node/timeoffsets.h`
- Monitorování časového offsetu: `src/node/timeoffsets.cpp`
- Obranný forging: `src/pocx/mining/scheduler.cpp`, `src/pocx/mining/defensive_forge.cpp`

**Související dokumentace**:
- Algoritmus Time Bending: [Kapitola 3: Konsenzus a těžba](3-consensus-and-mining.md#krok-7-výpočet-time-bending)
- Validace bloků: [Kapitola 3: Validace bloků](3-consensus-and-mining.md#validace-bloků)

---

[← Předchozí: Forging přiřazení](4-forging-assignments.md) | [📘 Obsah](index.md) | [Další: Síťové parametry →](6-network-parameters.md)
