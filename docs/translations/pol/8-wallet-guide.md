[← Poprzedni: Dokumentacja RPC](7-rpc-reference.md) | [📘 Spis treści](index.md)

---

# Rozdział 8: Przewodnik po portfelu i GUI

Kompletny przewodnik po portfelu Qt Bitcoin-PoCX i zarządzaniu przydziałami kucia.

---

## Spis treści

1. [Przegląd](#przegląd)
2. [Jednostki waluty](#jednostki-waluty)
3. [Dialog przydziału kucia](#dialog-przydziału-kucia)
4. [Historia transakcji](#historia-transakcji)
5. [Wymagania adresów](#wymagania-adresów)
6. [Integracja wydobycia](#integracja-wydobycia)
7. [Rozwiązywanie problemów](#rozwiązywanie-problemów)
8. [Najlepsze praktyki bezpieczeństwa](#najlepsze-praktyki-bezpieczeństwa)

---

## Przegląd

### Funkcje portfela Bitcoin-PoCX

Portfel Qt Bitcoin-PoCX (`bitcoin-qt`) zapewnia:
- Standardową funkcjonalność portfela Bitcoin Core (wysyłanie, odbieranie, zarządzanie transakcjami)
- **Menedżer przydziałów kucia**: GUI do tworzenia/cofania przydziałów plotów
- **Funkcje wydobycia**: RPC wydobycia i przydziały kucia są zawsze dostępne po skompilowaniu z `ENABLE_POCX=ON`
- **Historia transakcji**: Wyświetlanie transakcji przydziałów i cofnięć

### Uruchamianie portfela

**Tylko węzeł** (bez wydobycia):
```bash
./build/bin/bitcoin-qt
```

**Z RPC** (dla zewnętrznych górników):
```bash
./build/bin/bitcoin-qt -server
```

**Alternatywa linii poleceń**:
```bash
./build/bin/bitcoind
```

### Wymagania wydobycia

**Do operacji wydobycia**:
- Portfel z adresami P2WPKH i kluczami prywatnymi
- Zewnętrzny plotter (`pocx_plotter`) do generowania plotów
- Zewnętrzny górnik (`pocx_miner`) do wydobycia

**Do wydobycia w puli**:
- Utwórz przydział kucia na adres puli
- Na maszynie wydobywającej portfel nie jest potrzebny; klucz kucia przechowuje w swoim portfelu węzeł puli

---

## Jednostki waluty

### Wyświetlanie jednostek

Bitcoin-PoCX używa jednostki waluty **BTCX** (nie BTC):

| Jednostka | Satoshi | 1 BTCX wyświetlane jako |
|-----------|---------|--------------|
| **BTCX** | 100000000 | 1.00000000 BTCX |
| **mBTCX** | 100000 | 1,000.00000 mBTCX |
| **µBTCX (bits)** | 100 | 1,000,000.00 bits |
| **satoshi** | 1 | 100,000,000 sat |

**Ustawienia GUI**: Settings → Options… → Display → Unit to show amounts in (macOS: Preferences)

---

## Dialog przydziału kucia

### Dostęp do dialogu

- **Karta paska narzędzi**: "Forging Assignment" na głównym pasku narzędzi (widoczna po skompilowaniu z `ENABLE_POCX=ON`). Najpierw musi być załadowany portfel: przy pierwszym uruchomieniu kliknij "Create a new wallet", a następnie utwórz adres plotu w zakładce Receive z typem adresu "Bech32 (SegWit)".
- **Rozmiar okna**: 600×450 pikseli

### Tryby dialogu

#### Tryb 1: Utwórz przydział

**Cel**: Deleguj prawa kucia na pulę lub inny adres, zachowując własność plotu.

**Przypadki użycia**:
- Wydobycie w puli (przydziel do adresu puli)
- Zimne przechowywanie (klucz wydobywczy oddzielony od własności plotu)
- Współdzielona infrastruktura (deleguj do gorącego portfela)

**Wymagania**:
- Adres plotu (P2WPKH bech32, musi posiadać klucz prywatny)
- Adres kucia (P2WPKH bech32, inny niż adres plotu)
- Portfel odblokowany (jeśli zaszyfrowany). Dialog nie pyta o hasło: najpierw odblokuj portfel w Window → Console poleceniem `walletpassphrase "your_passphrase" 300`
- Adres plotu ma potwierdzone UTXO

**Kroki**:
1. Wybierz tryb "Create Assignment" (Utwórz przydział)
2. Wybierz adres plotu z listy rozwijanej lub wprowadź ręcznie
3. Wprowadź adres kucia (pula lub delegat)
4. Kliknij "Send Assignment" (Wyślij przydział; do czasu wybrania trybu przycisk ma etykietę "Send Transaction"; jest aktywny, gdy dane wejściowe są prawidłowe)
5. Transakcja rozgłaszana natychmiast
6. Przydział aktywny po `nForgingAssignmentDelay` blokach:
   - Mainnet/Testnet: 30 bloków (~1 godzina)
   - Regtest: 4 bloki (~8 minut przy odstępie 120s)

**Opłata transakcyjna**: W GUI stała, 10× `minRelayFee`; RPC `create_assignment` / `revoke_assignment` przyjmują opcjonalny `fee_rate`

**Struktura transakcji**:
- Wejście: UTXO z adresu plotu (dowodzi własności)
- Wyjście OP_RETURN (skrypt 46 bajtów, ładunek danych 44 bajty): znacznik `POCX` + plot_address + forging_address
- Wyjście reszty: Zwracane do portfela

#### Tryb 2: Cofnij przydział

**Cel**: Anuluj przydział kucia i zwróć prawa właścicielowi plotu.

**Wymagania**:
- Adres plotu (musi posiadać klucz prywatny)
- Plot jest w stanie ASSIGNED (plotu w stanie ASSIGNING nie można cofnąć, dopóki przydział się nie aktywuje; w przeciwnym razie: "Cannot revoke assignment: plot is in ... state")
- Portfel odblokowany (jeśli zaszyfrowany); odblokuj go tak, jak opisano w Trybie 1
- Adres plotu ma potwierdzone UTXO

**Kroki**:
1. Wybierz tryb "Revoke Assignment" (Cofnij przydział)
2. Wybierz adres plotu
3. Kliknij "Send Revocation" (Wyślij cofnięcie)
4. Transakcja rozgłaszana natychmiast
5. Cofnięcie wchodzi w życie po `nForgingRevocationDelay` blokach:
   - Mainnet/Testnet: 720 bloków (~24 godziny)
   - Regtest: 8 bloków (~16 minut przy odstępie 120s)

**Efekt**:
- Adres kucia nadal może kuć podczas okresu opóźnienia
- Właściciel plotu odzyskuje prawa po zakończeniu cofnięcia
- Można później utworzyć nowy przydział

**Struktura transakcji**:
- Wejście: UTXO z adresu plotu (dowodzi własności)
- Wyjście OP_RETURN (skrypt 26 bajtów, ładunek danych 24 bajty): znacznik `XCOP` + plot_address
- Wyjście reszty: Zwracane do portfela

#### Tryb 3: Sprawdź status przydziału

**Cel**: Zapytaj o aktualny stan przydziału dla dowolnego adresu plotu.

**Wymagania**: Załadowany portfel (tylko odczyt, klucze prywatne ani odblokowanie nie są potrzebne). Bez portfela użyj `bitcoin-cli get_assignment`.

**Kroki**:
1. Wybierz tryb "Check Assignment Status" (Sprawdź status przydziału)
2. Wprowadź adres plotu
3. Kliknij "Check Status" (Sprawdź status)
4. Pole statusu wyświetla aktualny stan ze szczegółami

**Wskaźniki stanu** (oznaczone kolorami):

**Szary - UNASSIGNED**
```
UNASSIGNED - No assignment exists
```

**Pomarańczowy - ASSIGNING**
```
ASSIGNING - Assignment pending activation
Forging Address: pocx1qforger...
Created at height: 12000
Activates at height: 12030 (5 blocks remaining)
```

**Zielony - ASSIGNED**
```
ASSIGNED - Active assignment
Forging Address: pocx1qforger...
Created at height: 12000
Activated at height: 12030
```

**Czerwono-pomarańczowy - REVOKING**
```
REVOKING - Revocation pending
Forging Address: pocx1qforger... (still active)
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation becomes effective at: 13020 (50 blocks remaining)
```

**Czerwony - REVOKED**
```
REVOKED - Assignment revoked
Previously assigned to: pocx1qforger...
Assignment created: 12000, activated: 12030
Revoked at height: 12300
Revocation effective: 13020
```

---

## Historia transakcji

### Wyświetlanie transakcji przydziału

- **Typ**: "Assignment" (Przydział)
- **Ikona**: Ikona wydobycia (taka sama jak wykute bloki)
- **Kolumna adresu**: Adres plotu (adres którego prawa kucia są przydzielane)
- **Kolumna kwoty**: Opłata transakcyjna (ujemna, transakcja wychodząca)
- **Kolumna statusu**: Liczba potwierdzeń (0-6+)

**Szczegóły** (po kliknięciu):
- ID transakcji
- Adres plotu przydziału
- Adres kucia przydziału (parsowany z OP_RETURN)
- Wysokość aktywacji przydziału ("Pending confirmation" — oczekuje na potwierdzenie — do czasu potwierdzenia)
- Opłata transakcyjna
- Znacznik czasu

### Wyświetlanie transakcji cofnięcia

- **Typ**: "Revocation" (Cofnięcie)
- **Ikona**: Ikona wydobycia
- **Kolumna adresu**: Adres plotu
- **Kolumna kwoty**: Opłata transakcyjna (ujemna)
- **Kolumna statusu**: Liczba potwierdzeń

**Szczegóły** (po kliknięciu):
- ID transakcji
- Adres plotu cofnięcia
- Wysokość wejścia w życie cofnięcia
- Opłata transakcyjna
- Znacznik czasu

### Filtrowanie transakcji

**Dostępne filtry**:
- "All" (Wszystkie; domyślnie, zawiera przydziały/cofnięcia)
- Zakres dat
- Minimalna kwota
- Szukaj po adresie
- Szukaj po ID transakcji
- Szukaj po etykiecie (jeśli adres ma etykietę)

**Uwaga**: Transakcje przydziałów/cofnięć obecnie pojawiają się pod filtrem "All". Dedykowany filtr typu jeszcze nie zaimplementowany.

### Sortowanie transakcji

**Kolejność sortowania** (według klucza sortowania interfejsu):
- Wysłane (SendToAddress, SendToOther)
- Otrzymane (RecvWithAddress, RecvFromOther)
- Przydział (PoCXAssignment)
- Cofnięcie (PoCXRevocation)
- Inne / Wygenerowane

---

## Wymagania adresów

### Tylko P2WPKH (SegWit v0)

**Operacje kucia wymagają**:
- Adresy zakodowane bech32 (zaczynające się od "pocx1q" mainnet, "tpocx1q" testnet, "rpocx1q" regtest)
- Format P2WPKH (Pay-to-Witness-Public-Key-Hash)
- 20-bajtowy hash klucza

**NIE obsługiwane**:
- P2PKH (starsze, zaczynające się od "b" na mainnecie)
- P2SH (opakowany SegWit, zaczynający się od "d" na mainnecie)
- P2TR (Taproot, zaczynający się od "pocx1p")

**Uzasadnienie**: Podpisy bloków PoCX wymagają specyficznego formatu witness v0 do walidacji dowodów.

### Filtrowanie listy rozwijanej adresów

**Lista adresów plotu**:
- Automatycznie wypełniana adresami odbiorczymi portfela
- Filtruje adresy nie-P2WPKH
- Pokazuje format: "Label (address)" (etykieta i adres), jeśli adres ma etykietę, w przeciwnym razie sam adres
- Pierwsza pozycja: "-- Enter custom address --" (wprowadź własny adres) do ręcznego wpisu

**Wpis ręczny**:
- Waliduje format przy wprowadzaniu
- Musi być prawidłowy bech32 P2WPKH
- Przycisk wyłączony przy nieprawidłowym formacie

### Komunikaty błędów walidacji

**Błędy dialogu**:
- "Plot address must be segwit v0 (bech32)"
- Nieprawidłowy adres kucia po cichu wyłącza przycisk Send
- "Invalid address format"
- "No coins available at the plot address. Cannot prove ownership."
- "Cannot create transactions with watch-only wallet"
- "Wallet not available"
- "Failed to sign forging assignment transaction" / "Failed to sign forging revocation transaction" (portfel jest zablokowany; RPC zgłaszają zamiast tego "Error: Please enter the wallet passphrase with walletpassphrase first.")

---

## Integracja wydobycia

### Wymagania konfiguracji

**Konfiguracja węzła**:
```ini
# ~/.bitcoin-pocx/bitcoin.conf (Linux; macOS: ~/Library/Application Support/Bitcoin-PocX, Windows: %LOCALAPPDATA%\Bitcoin-PocX)
server=1
```

**Wymagania portfela**:
- Adresy P2WPKH dla własności plotu
- Klucz prywatny adresu plotu (lub adresu kucia, dopóki przydział jest aktywny)
- Potwierdzone UTXO do tworzenia transakcji

**Zewnętrzne narzędzia**:
- `pocx_plotter`: Generowanie plików plot
- `pocx_miner`: Skanowanie plotów i zgłaszanie nonce'ów

### Przepływ pracy

#### Wydobycie solo

1. **Wygeneruj pliki plot**:
   ```bash
   pocx_plotter -i <plot_address> -p /path/to/plots -w <warps>
   ```
   1 warp = 1 GiB. Opcjonalny parametr `-x <scaling_level>` ustawia poziom skalowania plotu (domyślnie: 1).

2. **Uruchom węzeł** z włączonym RPC:
   ```bash
   bitcoin-qt -server
   ```

3. **Skonfiguruj górnika** w `miner_config.yaml`:
   - W sekcji `chains:` ustaw endpoint RPC węzła (`rpc_host: '127.0.0.1'`, `rpc_port: 8332`), uwierzytelnianie plikiem cookie (`rpc_auth` z `type: cookie` oraz `cookie_path` wskazującym plik `.cookie` w katalogu danych węzła) i `submission_mode: wallet`
   - Wymień katalogi plików plot w sekcji `plot_dirs:`

4. **Uruchom wydobycie**:
   ```bash
   pocx_miner -c miner_config.yaml
   ```

5. **Monitoruj**:
   - Górnik wywołuje `get_mining_info` przy każdym bloku
   - Skanuje ploty w poszukiwaniu najlepszego deadline'u
   - Wywołuje `submit_nonce` gdy rozwiązanie znalezione
   - Węzeł waliduje i automatycznie kuje blok

#### Wydobycie w puli

1. **Wygeneruj pliki plot** (tak samo jak przy wydobyciu solo)

2. **Utwórz przydział kucia**:
   - Otwórz dialog przydziału kucia
   - Wybierz adres plotu
   - Wprowadź adres kucia puli
   - Kliknij "Send Assignment"
   - Poczekaj na opóźnienie aktywacji (30 bloków mainnet/testnet)

3. **Skonfiguruj górnika**:
   - Wskaż endpoint **puli** (nie lokalnego węzła)
   - Pula obsługuje `submit_nonce` do łańcucha

4. **Działanie puli**:
   - Portfel puli ma klucze prywatne adresu kucia
   - Pula waliduje zgłoszenia od górników
   - Pula wywołuje `submit_nonce` do blockchainu
   - Pula dystrybuuje nagrody zgodnie z polityką puli

### Nagrody coinbase

**Bez przydziału**:
- Coinbase płaci bezpośrednio do adresu właściciela plotu
- Sprawdź saldo na adresie plotu

**Z przydziałem**:
- Coinbase płaci do adresu kucia
- Pula otrzymuje nagrody
- Górnik otrzymuje udział od puli

Jest to domyślne zachowanie węzła. Pula może wypłacać uczestnikom bezpośrednio przez parametr `coinbase_outputs` polecenia `submit_nonce`, a miejsce docelowe coinbase nie jest wymuszane przez konsensus.

**Harmonogram nagród**:
- Początkowe: 10 BTCX na blok
- Halving: Co 1050000 bloków (~4 lata)
- Harmonogram: 10 → 5 → 2.5 → 1.25 → ...

---

## Rozwiązywanie problemów

### Typowe problemy

#### "Cannot create transactions with watch-only wallet"

- **Przyczyna**: Załadowany portfel został utworzony z wyłączonymi kluczami prywatnymi
- **Rozwiązanie**: Otwórz lub utwórz portfel z włączonymi kluczami prywatnymi (File → Create Wallet…, pozostaw "Disable Private Keys" niezaznaczone), zaimportuj do niego klucz plotu przez RPC `importdescriptors` (np. deskryptor `wpkh(<WIF>)`) i wybierz ten portfel

#### "Cannot create assignment: plot is in ... state"

- **Przyczyna**: Plot nie jest w stanie UNASSIGNED ani REVOKED
- **Rozwiązanie**:

1. Cofnij istniejący przydział
2. Poczekaj na opóźnienie cofnięcia (720 bloków mainnet/testnet, 8 bloków regtest)
3. Utwórz nowy przydział

#### "Plot address must be P2WPKH (bech32)" / "Forging address must be P2WPKH (bech32)"

- **Przyczyna**: Adres nie jest P2WPKH bech32
- **Rozwiązanie**:
  - Używaj adresów zaczynających się od "pocx1q" (mainnet) lub "tpocx1q" (testnet)
  - Wygeneruj nowy adres jeśli potrzeba: `getnewaddress "" "bech32"`

#### "min relay fee not met"

- **Przyczyna**: Zatłoczenie mempoola sieci lub opłata za niska do przekazania
- **Rozwiązanie**:
  - Użyj RPC `create_assignment` / `revoke_assignment` z wyższym `fee_rate` (opłata w dialogu jest stała)
  - Poczekaj na opróżnienie mempoola

#### "ASSIGNING - Assignment pending activation"

- **Przyczyna**: Opóźnienie aktywacji jeszcze nie upłynęło
- **Rozwiązanie**:
  - Sprawdź status: bloków pozostałych do aktywacji
  - Poczekaj na zakończenie okresu opóźnienia

#### "No coins available at the plot address"

- **Przyczyna**: Adres plotu nie ma potwierdzonych UTXO
- **Rozwiązanie**:

1. Wyślij środki na adres plotu
2. Poczekaj na 1 potwierdzenie
3. Spróbuj ponownie utworzyć przydział

### Kroki debugowania

1. **Sprawdź status portfela**:
   ```bash
   bitcoin-cli getwalletinfo
   ```

2. **Zweryfikuj własność adresu**:
   ```bash
   bitcoin-cli getaddressinfo pocx1qplot...
   # Sprawdź: "ismine": true, "solvable": true
   ```

3. **Sprawdź status przydziału**:
   ```bash
   bitcoin-cli get_assignment pocx1qplot...
   ```

4. **Wyświetl ostatnie transakcje**:
   ```bash
   bitcoin-cli listtransactions "*" 10
   ```

5. **Sprawdź synchronizację węzła**:
   ```bash
   bitcoin-cli getblockchaininfo
   # Zweryfikuj: blocks == headers (w pełni zsynchronizowany)
   ```

---

## Najlepsze praktyki bezpieczeństwa

### Bezpieczeństwo adresu plotu

**Zarządzanie kluczami**:
- Przechowuj klucze prywatne adresu plotu bezpiecznie
- Transakcje przydziału dowodzą własności przez podpis
- Tylko właściciel plotu może tworzyć/cofać przydziały

**Kopia zapasowa**:
- Regularnie twórz kopię portfela (`backupwallet`)
- Przechowuj wallet.dat w bezpiecznej lokalizacji

### Delegacja adresu kucia

**Model bezpieczeństwa**:
- Adres kucia otrzymuje nagrody za bloki
- Adres kucia może podpisywać bloki (wydobycie)
- Adres kucia **nie może** modyfikować ani cofać przydziału
- Właściciel plotu zachowuje pełną kontrolę

**Przypadki użycia**:
- **Delegacja do gorącego portfela**: Klucz plotu w zimnym przechowywaniu, klucz kucia w gorącym portfelu do wydobycia
- **Wydobycie w puli**: Deleguj do puli, zachowaj własność plotu
- **Współdzielona infrastruktura**: Wielu górników, jeden adres kucia

### Synchronizacja czasu sieciowego

**Znaczenie**:
- Konsensus PoCX wymaga dokładnego czasu
- Dryf zegara >10s wyzwala ostrzeżenie
- Dryf zegara >15s uniemożliwia wydobycie

**Rozwiązanie**:
- Utrzymuj zegar systemowy zsynchronizowany z NTP
- Monitoruj: `bitcoin-cli getnetworkinfo` dla ostrzeżeń o przesunięciu czasu
- Używaj niezawodnych serwerów NTP

### Opóźnienia przydziałów

**Opóźnienie aktywacji** (30 bloków mainnet/testnet):
- Zapobiega szybkim zmianom przydziałów podczas forków łańcucha
- Pozwala sieci osiągnąć konsensus
- Nie może być ominięte

**Opóźnienie cofnięcia** (720 bloków mainnet/testnet):
- Zapewnia stabilność dla pul wydobywczych
- Zapobiega atakom typu "griefing" na przydziały
- Adres kucia pozostaje aktywny podczas opóźnienia

### Szyfrowanie portfela

**Włącz szyfrowanie**:
```bash
bitcoin-cli encryptwallet "your_passphrase"
```

**Odblokuj do transakcji**:
```bash
bitcoin-cli walletpassphrase "your_passphrase" 300
```

**Najlepsze praktyki**:
- Używaj silnego hasła (20+ znaków)
- Nie przechowuj hasła w zwykłym tekście
- Zablokuj portfel po utworzeniu przydziałów, chyba że ten węzeł wydobywa solo: podpisywanie bloków wymaga odblokowanego portfela. Węzeł wydobywający solo musi pozostać odblokowany (`walletpassphrase "your_passphrase" <seconds>` z limitem czasu obejmującym sesję wydobycia); w przeciwnym razie `submit_nonce` kończy się błędem "Wallet holding key for effective signer ... is locked - unlock with walletpassphrase first"

---

## Odniesienia do kodu

- **Dialog przydziału kucia**: `src/qt/forgingassignmentdialog.cpp`, `src/qt/forgingassignmentdialog.h`
- **Wyświetlanie transakcji**: `src/qt/transactionrecord.cpp`, `src/qt/transactiontablemodel.cpp`
- **Parsowanie transakcji**: `src/qt/transactionrecord.cpp`
- **Integracja portfela**: `src/pocx/assignments/transactions.cpp`
- **RPC przydziałów**: `src/pocx/rpc/assignments_wallet.cpp`
- **Główne GUI**: `src/qt/bitcoingui.cpp`

---

## Odnośniki wewnętrzne

Powiązane rozdziały:
- [Rozdział 3: Konsensus i wydobycie](3-consensus-and-mining.md) - Proces wydobycia
- [Rozdział 4: Przydziały kucia](4-forging-assignments.md) - Architektura przydziałów
- [Rozdział 6: Parametry sieci](6-network-parameters.md) - Wartości opóźnień przydziałów
- [Rozdział 7: Dokumentacja RPC](7-rpc-reference.md) - Szczegóły poleceń RPC

---

[← Poprzedni: Dokumentacja RPC](7-rpc-reference.md) | [📘 Spis treści](index.md)
