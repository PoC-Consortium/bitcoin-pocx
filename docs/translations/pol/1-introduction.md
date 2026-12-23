[📘 Spis treści](index.md) | [Dalej: Format plot →](2-plot-format.md)

---

# Rozdział 1: Wprowadzenie i przegląd

## Czym jest Bitcoin-PoCX?

Bitcoin-PoCX to integracja Bitcoin Core dodająca wsparcie dla konsensusu **Proof of Capacity neXt generation (PoCX)**. Zachowuje architekturę Bitcoin Core i całkowicie zastępuje Proof of Work energooszczędnym wydobyciem Proof of Capacity.

**Kluczowe rozróżnienie**: Jest to **nowy łańcuch** bez kompatybilności wstecznej z Bitcoin PoW. Bloki PoCX są celowo niekompatybilne z węzłami PoW.

---

## Tożsamość projektu

- **Organizacja**: Proof of Capacity Consortium
- **Nazwa projektu**: Bitcoin-PoCX
- **Pełna nazwa**: Bitcoin Core z integracją PoCX
- **Status**: Mainnet uruchomiony (od 3 maja 2026)

---

## Czym jest Proof of Capacity?

Proof of Capacity (PoC) to mechanizm konsensusu, w którym moc wydobywcza jest proporcjonalna do **przestrzeni dyskowej**, a nie mocy obliczeniowej. Górnicy wstępnie generują duże pliki plot zawierające kryptograficzne hashe, a następnie używają tych plotów do znajdowania prawidłowych rozwiązań bloków.

**Efektywność energetyczna**: Pliki plot są generowane raz i używane wielokrotnie w nieskończoność. Wydobycie zużywa minimalną moc CPU — głównie operacje wejścia/wyjścia dysku.

**Ulepszenia PoCX**:
- Naprawiony atak kompresji XOR (50% kompromis czas–pamięć w POC2)
- Układ wyrównany do 16 nonce'ów dla nowoczesnego sprzętu
- Skalowalny proof-of-work w generowaniu plotów (poziomy skalowania Xn)
- Natywna integracja C++ bezpośrednio w Bitcoin Core
- Algorytm Time Bending dla lepszego rozkładu czasów bloków

### Terminy używane w tej dokumentacji

- **Plot**: plik wstępnie obliczonych hashy powiązany z jednym adresem. **Nonce**: jednostka plotu o rozmiarze 256 KiB, złożona z 4096 **scoopów** po 64 bajty. **Warp**: 4096 nonce'ów (1 GiB).
- **Adres plotu**: adres P2WPKH, z którym powiązany jest plot. **ID konta** (także *payload konta*, ang. *account payload*): 20-bajtowy hash klucza zawarty w tym adresie, zapisywany jako 40 znaków hex.
- **Poziom skalowania** (Xn): ilość proof-of-work osadzona w plocie. W kodzie, polach RPC i nazwach błędów nazywa się go *compression* (kompresja).
- **Jakość**: 64-bitowa liczba, którą nonce daje dla bieżącego bloku; niższa jest lepsza. **Base target**: odwrotność trudności. **Deadline**: czas oczekiwania wyznaczony z jakości i base targetu.
- **Kucie** (ang. *forging*): utworzenie i podpisanie bloku po upływie deadline'u. **Efektywny podpisujący**: adres, który musi podpisać blok: adres plotu albo adres kucia, dopóki przydział jest aktywny.

---

## Przegląd architektury

### Struktura repozytorium

```
bitcoin-pocx/
├── bitcoin/             # Bitcoin Core v31.3 + integracja PoCX
│   └── src/pocx/        # Implementacja PoCX
└── docs/                # Ta dokumentacja
```

### Filozofia integracji

**Minimalna powierzchnia integracji**: Zmiany izolowane w katalogu `/src/pocx/` z czystymi punktami zaczepienia do warstw walidacji, wydobycia i RPC Bitcoin Core.

**Flagi funkcji**: Wszystkie modyfikacje pod strażnikami preprocesora `#ifdef ENABLE_POCX`. Bitcoin Core kompiluje się normalnie, gdy są wyłączone.

**Kompatybilność z upstream**: Regularna synchronizacja z aktualizacjami Bitcoin Core utrzymywana poprzez izolowane punkty integracji.

**Natywna implementacja C++**: Algorytmy kryptograficzne zoptymalizowane pod SIMD (Shabal256 z AVX2/SSE2, obliczanie scoop, kompresja) zintegrowane bezpośrednio w Bitcoin Core do walidacji konsensusu.

---

## Kluczowe funkcje

### 1. Całkowite zastąpienie konsensusu

- **Struktura bloku**: Pola specyficzne dla PoCX zastępują nonce PoW i bity trudności
  - Sygnatura generacji (deterministyczna entropia wydobycia)
  - Base target (odwrotność trudności)
  - Dowód PoCX (ID konta, seed, nonce, kompresja, jakość)
  - Podpis bloku (dowód własności plotu)

- **Walidacja**: 5-etapowy potok walidacji od sprawdzenia nagłówka po połączenie bloku

- **Dostosowanie trudności**: Dostosowanie przy każdym bloku przy użyciu średniej kroczącej ostatnich base targetów

### 2. Algorytm Time Bending

**Problem**: Tradycyjne czasy bloków PoC podlegają rozkładowi wykładniczemu, co prowadzi do długich bloków, gdy żaden górnik nie znajduje dobrego rozwiązania.

**Rozwiązanie**: Transformacja rozkładu z wykładniczego do Weibulla (parametr kształtu k=3) przy użyciu pierwiastka sześciennego: `Y = scale × (X^(1/3))`, gdzie `X = raw_quality / base_target`.

**Efekt**: Skrajnie szybkie bloki są opóźniane, a skrajnie wolne skracane, co zmniejsza wariancję przy zachowaniu średniego czasu bloku na poziomie 120 sekund.

**Szczegóły**: [Rozdział 3: Konsensus i wydobycie](3-consensus-and-mining.md)

### 3. System przydziału kucia

**Możliwość**: Właściciele plotów mogą delegować prawa kucia na inne adresy, zachowując własność plotów.

**Przypadki użycia**:
- Wydobycie w puli (ploty przydzielone do adresu puli)
- Zimne przechowywanie (klucz wydobywczy oddzielony od własności plotu)
- Wydobycie wielostronowe (współdzielona infrastruktura)

**Architektura**: Projekt oparty wyłącznie na OP_RETURN — brak specjalnych UTXO, przydziały śledzone oddzielnie w bazie danych chainstate.

**Szczegóły**: [Rozdział 4: Przydziały kucia](4-forging-assignments.md)

### 4. Kucie obronne

**Problem**: Szybkie zegary mogą zapewnić przewagę czasową w ramach 15-sekundowej tolerancji przyszłości.

**Rozwiązanie**: Przy otrzymaniu konkurencyjnego bloku dla tej samej wysokości (zbudowanego na tym samym bloku nadrzędnym) automatycznie sprawdź lokalną jakość. Jeśli lepsza, kuj natychmiast.

**Efekt**: Eliminuje zachętę do manipulacji zegarem — szybkie zegary pomagają tylko wtedy, gdy już masz najlepsze rozwiązanie.

**Szczegóły**: [Rozdział 5: Bezpieczeństwo czasowe](5-timing-security.md)

### 5. Dynamiczne skalowanie kompresji

**Wyrównanie ekonomiczne**: Wymagania poziomu skalowania rosną według harmonogramu o wykładniczo rosnących odstępach (lata 4, 12, 28, 60, 124 = halvingi 1, 3, 7, 15, 31).

**Efekt**: Wraz ze zmniejszaniem nagród za blok, trudność generowania plotów rośnie. Utrzymuje margines bezpieczeństwa między kosztami tworzenia plotu a kosztami wyszukiwania.

**Zapobiega**: Inflacji pojemności spowodowanej szybszym sprzętem w czasie.

**Szczegóły**: [Rozdział 6: Parametry sieci](6-network-parameters.md)

---

## Filozofia projektowa

### Bezpieczeństwo kodu

- Praktyki programowania defensywnego w całym kodzie
- Kompleksowa obsługa błędów w ścieżkach walidacji
- Brak zagnieżdżonych blokad (zapobieganie zakleszczeniom)
- Atomowe operacje bazodanowe (UTXO + przydziały razem)

### Architektura modularna

- Czyste rozdzielenie między infrastrukturą Bitcoin Core a konsensusem PoCX
- Framework core PoCX dostarcza prymitywy kryptograficzne
- Bitcoin Core dostarcza framework walidacji, bazę danych, sieć

### Optymalizacje wydajności

- Szybkie niepowodzenie w kolejności walidacji (tanie sprawdzenia najpierw)
- Pojedyncze pobranie kontekstu na zgłoszenie (brak powtarzanych pobrań cs_main)
- Atomowe operacje bazodanowe dla spójności

### Bezpieczeństwo reorganizacji

- Pełne dane cofania dla zmian stanu przydziałów
- Reset stanu kucia przy zmianach końcówki łańcucha
- Wykrywanie nieaktualności we wszystkich punktach walidacji

---

## Jak PoCX różni się od Proof of Work

| Aspekt | Bitcoin (PoW) | Bitcoin-PoCX |
|--------|---------------|--------------|
| **Zasób wydobywczy** | Moc obliczeniowa (hash rate) | Przestrzeń dyskowa (pojemność) |
| **Zużycie energii** | Wysokie (ciągłe hashowanie) | Niskie (tylko I/O dysku) |
| **Proces wydobycia** | Znajdź nonce z hashem < cel | Znajdź nonce z deadline < upływający czas |
| **Trudność** | Pole `bits`, dostosowywane co 2016 bloków | Pole `base_target`, dostosowywane przy każdym bloku |
| **Czas bloku** | ~10 minut (rozkład wykładniczy) | 120 sekund (time-bended, zmniejszona wariancja) |
| **Dotacja** | 50 BTC → 25 → 12.5 → ... | 10 BTCX → 5 → 2.5 → ... |
| **Sprzęt** | ASIC (wyspecjalizowany) | HDD (sprzęt konsumencki) |
| **Tożsamość wydobywcy** | Anonimowa | Właściciel plotu lub delegat |

---

## Wymagania systemowe

### Obsługa węzła

**Takie same jak Bitcoin Core**:
- **CPU**: Nowoczesny procesor x86_64
- **Pamięć**: 4-8 GB RAM
- **Dysk**: Może rosnąć ~5× szybciej niż łańcuch Bitcoina (2-minutowe bloki, baza danych przydziałów)
- **Sieć**: Stabilne połączenie internetowe
- **Zegar**: Synchronizacja NTP zalecana dla optymalnego działania

**Uwaga**: Pliki plot NIE są wymagane do obsługi węzła.

### Wymagania wydobycia

**Dodatkowe wymagania do wydobycia**:
- **Pliki plot**: Wstępnie wygenerowane przy użyciu `pocx_plotter` (implementacja referencyjna)
- **Oprogramowanie górnicze**: `pocx_miner` (implementacja referencyjna) łączy się przez RPC
- **Portfel**: `bitcoind` lub `bitcoin-qt` z kluczami prywatnymi dla adresu wydobywczego. Wydobycie w puli nie wymaga lokalnego portfela.

---

## Pierwsze kroki

### 1. Zbuduj Bitcoin-PoCX

```bash
# Klonuj z submodułami
git clone --recursive https://github.com/PoC-Consortium/bitcoin-pocx.git
cd bitcoin-pocx/bitcoin

# Kompilacja (-DBUILD_GUI=ON jest potrzebne dla bitcoin-qt)
cmake -B build -DBUILD_GUI=ON
cmake --build build
```

**Szczegóły**: Zobacz `bitcoin/doc/build-*.md`, aby poznać instrukcje kompilacji dla poszczególnych platform

### 2. Uruchom węzeł

```bash
./build/bin/bitcoind             # serwer RPC jest domyślnie włączony
./build/bin/bitcoin-qt -server   # GUI; -server włącza RPC dla zewnętrznych górników
```

**Szczegóły**: [Rozdział 6: Parametry sieci](6-network-parameters.md)

### 3. Wygeneruj pliki plot

Użyj `pocx_plotter` (implementacja referencyjna) do generowania plików plot w formacie PoCX.

**Szczegóły**: [Rozdział 2: Format plot](2-plot-format.md)

### 4. Skonfiguruj wydobycie

Użyj `pocx_miner` (implementacja referencyjna) do połączenia z interfejsem RPC twojego węzła.

**Szczegóły**: [Rozdział 7: Dokumentacja RPC](7-rpc-reference.md) i [Rozdział 8: Przewodnik po portfelu](8-wallet-guide.md)

---

## Atrybucja

### Format plot

Oparty na formacie POC2 (Burstcoin) z ulepszeniami:
- Naprawiona luka bezpieczeństwa (atak kompresji XOR)
- Skalowalny proof-of-work
- Układ zoptymalizowany pod SIMD
- Funkcjonalność seed

### Projekty źródłowe

- **pocx_miner**: Implementacja referencyjna oparta na [scavenger](https://github.com/PoC-Consortium/scavenger)
- **pocx_plotter**: Implementacja referencyjna oparta na [engraver](https://github.com/PoC-Consortium/engraver)

---

## Podsumowanie specyfikacji technicznych

- **Czas bloku**: 120 sekund (wszystkie sieci: mainnet, testnet, regtest)
- **Dotacja blokowa**: 10 BTCX początkowe, halving co 1050000 bloków (~4 lata)
- **Całkowita podaż**: ~21 milionów BTCX (tak jak Bitcoin)
- **Tolerancja przyszłości**: 15 sekund (bloki do 15s w przyszłości akceptowane)
- **Ostrzeżenie zegara**: 10 sekund (ostrzega operatorów o dryfie czasu)
- **Opóźnienie przydziału**: 30 bloków (~1 godzina)
- **Opóźnienie cofnięcia**: 720 bloków (~24 godziny)
- **Format adresu**: Wydobycie PoCX i przydziały kucia akceptują wyłącznie adresy P2WPKH (bech32, pocx1q...)

---

## Organizacja kodu

**Modyfikacje Bitcoin Core**: Minimalne zmiany w plikach core, oznaczone flagą funkcji `#ifdef ENABLE_POCX`

**Nowa implementacja PoCX**: Izolowana w katalogu `src/pocx/`

---

## Kwestie bezpieczeństwa

### Bezpieczeństwo czasowe

- 15-sekundowa tolerancja przyszłości zapobiega fragmentacji sieci
- 10-sekundowy próg ostrzegawczy informuje operatorów o dryfie zegara
- Kucie obronne eliminuje zachętę do manipulacji zegarem
- Time Bending redukuje wpływ wariancji czasowej

**Szczegóły**: [Rozdział 5: Bezpieczeństwo czasowe](5-timing-security.md)

### Bezpieczeństwo przydziałów

- Projekt oparty wyłącznie na OP_RETURN (brak manipulacji UTXO)
- Podpis transakcji dowodzi własności plotu
- Opóźnienia aktywacji zapobiegają szybkiej manipulacji stanem
- Dane cofania bezpieczne dla reorganizacji dla wszystkich zmian stanu

**Szczegóły**: [Rozdział 4: Przydziały kucia](4-forging-assignments.md)

### Bezpieczeństwo konsensusu

- Podpis wyłączony z hasha bloku (zapobiega plastyczności)
- Ograniczone rozmiary podpisów (zapobiega DoS)
- Walidacja granic kompresji (zapobiega słabym dowodom)
- Dostosowanie trudności przy każdym bloku (responsywne na zmiany pojemności)

**Szczegóły**: [Rozdział 3: Konsensus i wydobycie](3-consensus-and-mining.md)

---

## Status sieci

- **Mainnet**: Uruchomiony (od 3 maja 2026)
- **Testnet**: Dostępny do testowania
- **Regtest**: W pełni funkcjonalny do rozwoju

**Parametry bloku genesis**: [Rozdział 6: Parametry sieci](6-network-parameters.md)

---

## Następne kroki

**Aby zrozumieć PoCX**: Kontynuuj do [Rozdziału 2: Format plot](2-plot-format.md), aby poznać strukturę plików plot i ewolucję formatu.

**Dla konfiguracji wydobycia**: Przejdź do [Rozdziału 7: Dokumentacja RPC](7-rpc-reference.md) po szczegóły integracji.

**Dla uruchomienia węzła**: Przejrzyj [Rozdział 6: Parametry sieci](6-network-parameters.md) dla opcji konfiguracji.

---

[📘 Spis treści](index.md) | [Dalej: Format plot →](2-plot-format.md)
