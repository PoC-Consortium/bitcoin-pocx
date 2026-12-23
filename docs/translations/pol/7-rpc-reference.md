[← Poprzedni: Parametry sieci](6-network-parameters.md) | [📘 Spis treści](index.md) | [Dalej: Przewodnik po portfelu →](8-wallet-guide.md)

---

# Rozdział 7: Dokumentacja interfejsu RPC

Kompletna dokumentacja poleceń RPC Bitcoin-PoCX, w tym RPC wydobycia, zarządzanie przydziałami oraz zmodyfikowane RPC blockchainu.

---

## Spis treści

1. [Konfiguracja](#konfiguracja)
2. [RPC wydobycia PoCX](#rpc-wydobycia-pocx)
3. [RPC przydziałów](#rpc-przydziałów)
4. [Zmodyfikowane RPC blockchainu](#zmodyfikowane-rpc-blockchainu)
5. [Wyłączone i ograniczone RPC](#wyłączone-i-ograniczone-rpc)
6. [Przykłady integracji](#przykłady-integracji)
7. [Obsługa błędów](#obsługa-błędów)

---

## Konfiguracja

### RPC wydobycia

`get_mining_info` jest zawsze dostępne po skompilowaniu z `ENABLE_POCX=ON`; `submit_nonce` wymaga dodatkowo kompilacji z obsługą portfela (`ENABLE_WALLET`). Wymagane jest standardowe uwierzytelnianie RPC. `submit_nonce` jest ograniczone wyłącznie kolejką zgłoszeń (1000 wpisów); gdy kolejka jest pełna, wywołanie kończy się błędem, a górnik powinien je ponowić.

**Implementacja**: `src/pocx/rpc/mining.cpp`

---

## RPC wydobycia PoCX

### get_mining_info

**Kategoria**: mining

**Wymaga portfela**: Nie

**Cel**: Zwraca aktualne parametry wydobycia potrzebne zewnętrznym górnikom do skanowania plików plot i obliczania deadline'ów.

**Parametry**: Brak

**Wartości zwracane**:
```jsonc
{
  "blocks": 12344,                           // numeryczny, aktualna wysokość bloku
  "currentblockweight": 4000,                // numeryczny, opcjonalny (ostatnio złożony blok)
  "currentblocktx": 0,                       // numeryczny, opcjonalny (ostatnio złożony blok)
  "pooledtx": 3,                             // numeryczny, transakcje w mempoolu
  "blockmintxfee": 0.00000001,               // BTCX/kvB
  "chain": "main",                           // nazwa sieci
  "signet_challenge": "5121...",             // hex, tylko signet
  "generation_signature": "abc123...",       // hex, 64 znaki
  "base_target": 36650387592,                // numeryczny
  "height": 12345,                           // numeryczny, wysokość następnego bloku
  "block_hash": "def456...",                 // hex, aktualna końcówka łańcucha
  "target_quality": 18446744073709551615,    // uint64_max (wszystkie rozwiązania akceptowane)
  "minimum_compression_level": 1,            // numeryczny
  "target_compression_level": 2,             // numeryczny
  "warnings": []                             // tablica stringów (ostrzeżenia sieci i blockchainu)
}
```

**Opisy pól**:
- `blocks`, `currentblockweight`, `currentblocktx`, `pooledtx`, `blockmintxfee`, `chain`, `signet_challenge`, `warnings`: Ogólne pola węzła, tak jak w `getmininginfo` Bitcoin Core
- `generation_signature`: Deterministyczna entropia wydobycia dla tej wysokości bloku
- `base_target`: Aktualna trudność (wyższa = łatwiejsza)
- `height`: Wysokość bloku, którą górnicy powinni celować
- `block_hash`: Hash aktualnej końcówki łańcucha (bloku nadrzędnego dla wydobywanego bloku). Musi zostać przekazany bez zmian do `submit_nonce`; niezgodność jest odrzucana jako nieaktualna
- `target_quality`: Próg jakości (obecnie uint64_max, bez filtrowania)
- `minimum_compression_level`: Minimalny akceptowany poziom skalowania
- `target_compression_level`: Zalecany poziom skalowania

**Kody błędów**:
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Węzeł importuje lub reindeksuje bloki (nie jest zgłaszany podczas normalnej synchronizacji z siecią)

**Przykład**:
```bash
bitcoin-cli get_mining_info
```

**Implementacja**: `src/pocx/rpc/mining.cpp:get_mining_info()`

---

### submit_nonce

**Kategoria**: mining

**Wymaga portfela**: Tak (dla kluczy prywatnych)

**Cel**: Zgłoś rozwiązanie wydobywcze PoCX. Waliduje dowód, kolejkuje do zgiętego czasowo kucia i automatycznie tworzy blok w zaplanowanym czasie.

**Parametry**:
1. `block_hash` (string hex, wymagany) - Hash aktualnej końcówki łańcucha (`block_hash` z `get_mining_info`)
2. `height` (numeryczny, wymagany) - Wysokość wydobywanego bloku (`height` z `get_mining_info`)
3. `generation_signature` (string hex, wymagany) - Sygnatura generacji (64 znaki)
4. `base_target` (numeryczny, wymagany) - Base target dla tego bloku
5. `account_id` (string hex, wymagany) - ID konta (dokładnie 40 znaków hex = 20 bajtów; adres nie jest akceptowany)
6. `seed` (string hex, wymagany) - Seed plotu (64 znaki hex = 32 bajty)
7. `nonce` (numeryczny, wymagany) - Nonce wydobywczy
8. `compression` (numeryczny, wymagany) - Poziom skalowania plotu; musi mieścić się w zakresie `minimum_compression_level`..`target_compression_level` z `get_mining_info` (obecnie 1-2)
9. `raw_quality` (numeryczny, wymagany) - Jakość obliczona przez górnika (informacyjna; węzeł oblicza ją ponownie)
10. `coinbase_outputs` (tablica, opcjonalny) - Podział wypłaty puli `[{"address": "...", "amount_sat": n}, ...]`; reszta (nieprzydzielona część nagrody plus wszystkie opłaty) trafia do efektywnego podpisującego. Pominięty = jedno wyjście dla efektywnego podpisującego

**Wartości zwracane** (sukces):
```jsonc
{
  "raw_quality": 120,       // surowa jakość z walidacji dowodu
  "poc_time": 45            // zgięty czasowo czas kucia w sekundach
}
```

Nie ma pola `accepted`. Przy odrzuceniu RPC **nie** zwraca obiektu JSON — zgłasza `JSONRPCError` (zobacz Kody błędów poniżej).

**Kroki walidacji**:
1. **Walidacja formatu** (szybkie niepowodzenie):
   - ID konta: dokładnie 40 znaków hex
   - Seed: dokładnie 64 znaki hex
2. **Walidacja kontekstu**:
   - Hash bloku musi pasować do aktualnej końcówki
   - Wysokość musi pasować do aktualnej końcówki + 1
   - Sygnatura generacji musi pasować do aktualnej
   - Base target musi pasować do aktualnego
3. **Weryfikacja portfela**:
   - Określ efektywnego podpisującego (sprawdź aktywne przydziały)
   - Zweryfikuj czy portfel ma klucz prywatny dla efektywnego podpisującego
4. **Walidacja dowodu** (kosztowna):
   - Zwaliduj dowód PoCX z granicami kompresji
   - Oblicz surową jakość
5. **Zgłoszenie do schedulera**:
   - Kolejkuj nonce do zgiętego czasowo kucia
   - Blok zostanie utworzony automatycznie w forge_time

**Kody błędów** (zgłaszane jako `JSONRPCError`):
- `RPC_INVALID_PARAMETER`: Nieprawidłowy format (account_id, seed), niezgodność wysokości (`"Invalid height: expected X, got Y"`), poziom kompresji poza zakresem [minimum, cel] lub błędnie sformułowany wpis `coinbase_outputs`
- `RPC_VERIFY_REJECTED`: Niezgodność hasha bloku, niezgodność sygnatury generacji, niezgodność base targetu lub niepowodzenie walidacji dowodu
- `RPC_INVALID_ADDRESS_OR_KEY`: Brak klucza prywatnego dla efektywnego podpisującego lub nieprawidłowy adres w `coinbase_outputs`
- `RPC_TYPE_ERROR`: `amount_sat` poza zakresem w `coinbase_outputs`
- `RPC_WALLET_UNLOCK_NEEDED`: Portfel przechowujący klucz efektywnego podpisującego jest zablokowany (odblokuj za pomocą `walletpassphrase`)
- `RPC_CLIENT_IN_INITIAL_DOWNLOAD`: Kolejka zgłoszeń pełna
- `RPC_INTERNAL_ERROR`: Nie udało się zainicjalizować schedulera PoCX

**Kody błędów walidacji dowodu** (`error_code` w komunikacie `PoCX validation failed: ...` błędu `RPC_VERIFY_REJECTED`; `-2`, `-107` i `-108` występują tylko w walidacji bloku, nigdy w `submit_nonce`):
- `0`: VALIDATION_SUCCESS
- `-1`: VALIDATION_ERROR_NULL_POINTER
- `-2`: VALIDATION_ERROR_INVALID_INPUT
- `-100`: VALIDATION_ERROR_GENERATION_SIGNATURE_PARSE
- `-101`: VALIDATION_ERROR_GENERATION_SIGNATURE_DECODE
- `-106`: VALIDATION_ERROR_QUALITY_CALCULATION
- `-107`: VALIDATION_ERROR_QUALITY_MISMATCH
- `-108`: VALIDATION_ERROR_COMPRESSION_OUT_OF_RANGE

**Przykład**:
```bash
bitcoin-cli submit_nonce \
  "blockhash..." \
  12345 \
  "gensig..." \
  18325193796 \
  "1234567890abcdef1234567890abcdef12345678" \
  "seed..." \
  999888777 \
  1 \
  123456789
```

**Uwagi**:
- Zgłoszenie jest asynchroniczne — RPC zwraca natychmiast, blok kuty później
- Time Bending opóźnia dobre rozwiązania, aby umożliwić skanowanie plotów w całej sieci
- System przydziałów: jeśli plot przydzielony, portfel musi mieć klucz adresu kucia
- Granice kompresji dynamicznie dostosowywane na podstawie wysokości bloku

**Implementacja**: `src/pocx/rpc/mining.cpp:submit_nonce()`

---

## RPC przydziałów

### get_assignment

**Kategoria**: mining

**Wymaga portfela**: Nie

**Cel**: Zapytaj o status przydziału kucia dla adresu plotu. Tylko odczyt, portfel nie wymagany.

**Parametry**:
1. `plot_address` (string, wymagany) - Adres plotu (format bech32 P2WPKH)
2. `height` (numeryczny, opcjonalny) - Wysokość bloku do zapytania (domyślnie: aktualna końcówka)

**Wartości zwracane** (brak przydziału):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": ""
}
```

**Wartości zwracane** (aktywny przydział):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "ASSIGNED",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": false
}
```

**Wartości zwracane** (cofanie):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": true,
  "state": "REVOKING",
  "forging_address": "pocx1qforger...",
  "assignment_txid": "abc123...",
  "assignment_height": 12000,
  "activation_height": 12030,
  "revoked": true,
  "revocation_txid": "def456...",
  "revocation_height": 12300,
  "revocation_effective_height": 13020
}
```

**Wartości zwracane** (oczekująca operacja w mempoolu, dodawane do dowolnego z powyższych):
```json
{
  "plot_address": "pocx1qplot...",
  "height": 12345,
  "has_assignment": false,
  "state": "UNASSIGNED",
  "forging_address": "",
  "pending": {
    "type": "assignment",
    "txid": "abc123...",
    "forging_address": "pocx1qforger..."
  }
}
```

`pending` pojawia się tylko wtedy, gdy nie podano `height`, a mempool zawiera niepotwierdzony przydział lub cofnięcie dla tego plotu. `type` to `"assignment"` lub `"revocation"`; `forging_address` występuje tylko dla przydziału. Wszystkie pozostałe pola nadal przedstawiają stan potwierdzony.

**Stany przydziałów**:
- `UNASSIGNED`: Brak przydziału
- `ASSIGNING`: Transakcja przydziału potwierdzona, opóźnienie aktywacji w trakcie
- `ASSIGNED`: Przydział aktywny, prawa kucia delegowane
- `REVOKING`: Transakcja cofnięcia potwierdzona, nadal aktywny do upływu opóźnienia
- `REVOKED`: Cofnięcie zakończone, prawa kucia zwrócone właścicielowi plotu

**Kody błędów**:
- `RPC_INVALID_ADDRESS_OR_KEY`: Nieprawidłowy adres lub nie P2WPKH (bech32)

**Przykład**:
```bash
bitcoin-cli get_assignment "pocx1qplot..."
bitcoin-cli get_assignment "pocx1qplot..." 800000
```

**Implementacja**: `src/pocx/rpc/assignments.cpp:get_assignment()`

---

### create_assignment

**Kategoria**: wallet

**Wymaga portfela**: Tak (musi być załadowany i odblokowany)

**Cel**: Utwórz transakcję przydziału kucia, aby delegować prawa kucia na inny adres (np. pulę wydobywczą).

**Parametry**:
1. `plot_address` (string, wymagany) - Adres właściciela plotu (musi posiadać klucz prywatny, P2WPKH bech32)
2. `forging_address` (string, wymagany) - Adres do przydzielenia praw kucia (P2WPKH bech32)
3. `fee_rate` (numeryczny, opcjonalny) - Stawka opłaty w BTCX/kvB (domyślnie: `0` → standardowy szacunek minimalnej opłaty portfela; domyślna wartość 10× minRelayFee dotyczy wyłącznie okna dialogowego Qt GUI, a nie tego RPC)

**Wartości zwracane**:
```json
{
  "txid": "abc123...",
  "hex": "020000...",
  "plot_address": "pocx1qplot...",
  "forging_address": "pocx1qforger..."
}
```

**Wymagania**:
- Portfel załadowany i odblokowany
- Klucz prywatny dla plot_address w portfelu
- Oba adresy muszą być P2WPKH (format bech32: pocx1q... mainnet, tpocx1q... testnet)
- Adres plotu musi mieć potwierdzone UTXO (dowodzi własności)
- Plot musi być w stanie UNASSIGNED lub REVOKED (plot w stanie ASSIGNING, ASSIGNED lub REVOKING jest odrzucany; najpierw cofnij przydział i odczekaj opóźnienie cofnięcia)

**Struktura transakcji**:
- Wejście: UTXO z adresu plotu (dowodzi własności)
- Wyjście: skrypt OP_RETURN (46 bajtów) = opkod `OP_RETURN` + 1-bajtowa długość push + 44-bajtowy ładunek danych (znacznik `POCX` 4 + plot_address 20 + forging_address 20)
- Wyjście: Reszta zwracana do portfela

**Aktywacja**:
- Przydział staje się ASSIGNING przy potwierdzeniu
- Staje się ASSIGNED po `nForgingAssignmentDelay` blokach
- Opóźnienie zapobiega szybkim zmianom przydziałów podczas forków łańcucha

**Kody błędów**:
- `RPC_WALLET_NOT_FOUND`: Brak dostępnego portfela
- `RPC_WALLET_UNLOCK_NEEDED`: Portfel zaszyfrowany i zablokowany
- `RPC_WALLET_ERROR`: Niepowodzenie tworzenia transakcji (adres inny niż P2WPKH, brak monet na adresie plotu, niewystarczające środki, szacowanie opłaty, podpisywanie)
- `RPC_TRANSACTION_REJECTED`: Lokalny mempool odrzucił transakcję (np. `plot-not-available-for-assignment`, `assignment-conflict`); portfel ją porzuca, więc moneta z adresu plotu jest znów wydawalna

Przy `-walletbroadcast=0` transakcja jest jedynie zapisywana w portfelu, nie jest zgłaszana i żadne sprawdzenie mempoola nie jest wykonywane.

**Przykład**:
```bash
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..."
bitcoin-cli create_assignment "pocx1qplot..." "pocx1qforger..." 0.0001
```

**Implementacja**: `src/pocx/rpc/assignments_wallet.cpp:create_assignment()`

---

### revoke_assignment

**Kategoria**: wallet

**Wymaga portfela**: Tak (musi być załadowany i odblokowany)

**Cel**: Cofnij istniejący przydział kucia, zwracając prawa kucia właścicielowi plotu.

**Parametry**:
1. `plot_address` (string, wymagany) - Adres plotu (musi posiadać klucz prywatny, P2WPKH bech32)
2. `fee_rate` (numeryczny, opcjonalny) - Stawka opłaty w BTCX/kvB (domyślnie: `0` → standardowy szacunek minimalnej opłaty portfela; domyślna wartość 10× minRelayFee dotyczy wyłącznie okna dialogowego Qt GUI, a nie tego RPC)

**Wartości zwracane**:
```json
{
  "txid": "def456...",
  "hex": "020000...",
  "plot_address": "pocx1qplot..."
}
```

**Wymagania**:
- Portfel załadowany i odblokowany
- Klucz prywatny dla plot_address w portfelu
- Adres plotu musi być P2WPKH (format bech32)
- Adres plotu musi mieć potwierdzone UTXO

**Struktura transakcji**:
- Wejście: UTXO z adresu plotu (dowodzi własności)
- Wyjście: skrypt OP_RETURN (26 bajtów) = opkod `OP_RETURN` + 1-bajtowa długość push + 24-bajtowy ładunek danych (znacznik `XCOP` 4 + plot_address 20)
- Wyjście: Reszta zwracana do portfela

**Efekt**:
- Stan przechodzi do REVOKING, gdy cofnięcie zostanie potwierdzone (do tego czasu `get_assignment` zgłasza je jako `pending`)
- Adres kucia nadal może kuć podczas okresu opóźnienia
- Staje się REVOKED po `nForgingRevocationDelay` blokach
- Właściciel plotu może kuć po wejściu w życie cofnięcia
- Można utworzyć nowy przydział po zakończeniu cofnięcia

**Kody błędów**:
- `RPC_WALLET_NOT_FOUND`: Brak dostępnego portfela
- `RPC_WALLET_UNLOCK_NEEDED`: Portfel zaszyfrowany i zablokowany
- `RPC_WALLET_ERROR`: Niepowodzenie tworzenia transakcji (adres inny niż P2WPKH, brak monet na adresie plotu, niewystarczające środki, szacowanie opłaty, podpisywanie)
- `RPC_TRANSACTION_REJECTED`: Lokalny mempool odrzucił transakcję (np. `cannot-revoke-inactive`, `revocation-conflict`); portfel ją porzuca, więc moneta z adresu plotu jest znów wydawalna

Przy `-walletbroadcast=0` transakcja jest jedynie zapisywana w portfelu, nie jest zgłaszana i żadne sprawdzenie mempoola nie jest wykonywane.

**Przykład**:
```bash
bitcoin-cli revoke_assignment "pocx1qplot..."
bitcoin-cli revoke_assignment "pocx1qplot..." 0.0001
```

**Uwagi**:
- Cofnąć można tylko plot w stanie ASSIGNED; w każdym innym stanie wywołanie kończy się błędem `RPC_TRANSACTION_REJECTED`, a transakcja zostaje porzucona
- Nie można anulować cofnięcia po zgłoszeniu

**Implementacja**: `src/pocx/rpc/assignments_wallet.cpp:revoke_assignment()`

---

## Zmodyfikowane RPC blockchainu

### getdifficulty

**Modyfikacje PoCX**:
- **Obliczenie**: `reference_base_target / current_base_target`
- **Odniesienie**: Pojemność sieci 1 TiB (base_target = 36650387592)
- **Interpretacja**: Szacowana pojemność pamięci sieci w TiB
  - Przykład: `1.0` = ~1 TiB
  - Przykład: `1024.0` = ~1 PiB
- **Różnica od PoW**: Reprezentuje pojemność, nie moc hashującą

**Przykład**:
```bash
bitcoin-cli getdifficulty
# Zwraca: 2048.5 (sieć ~2 PiB)
```

**Implementacja**: `src/rpc/blockchain.cpp`

---

### getblockheader

**Dodane pola PoCX**:
- `time_since_last_block` (numeryczny) - Sekundy od poprzedniego bloku (dodane obok mediantime)
- `poc_time` (numeryczny) - Zgięty czasowo czas kucia w sekundach
- `base_target` (numeryczny) - Base target trudności PoCX
- `generation_signature` (string hex) - Sygnatura generacji
- `pocx_proof` (obiekt):
  - `account_id` (string) - Konto plotu jako adres bech32
  - `seed` (string hex) - Seed plotu (32 bajty)
  - `nonce` (numeryczny) - Nonce wydobywczy
  - `compression` (numeryczny) - Użyty poziom skalowania
  - `quality` (numeryczny) - Zadeklarowana wartość jakości
- `pubkey` (string hex) - Klucz publiczny podpisującego blok (33 bajty)
- `signer_address` (string, opcjonalny) - Adres podpisującego blok (obecny tylko wtedy, gdy pubkey jest prawidłowy)
- `signature` (string hex) - Podpis bloku (65 bajtów)

**Usunięte pola PoCX**:
- `nonce`, `bits`, `target` - Usunięte (specyficzne dla PoW; `mediantime` zostaje zachowany)

**Przykład**:
```bash
bitcoin-cli getblockheader <blockhash>
```

**Implementacja**: `src/rpc/blockchain.cpp`

---

### getblock

**Modyfikacje PoCX**: Takie same jak getblockheader, plus pełne dane transakcji

**Przykład**:
```bash
bitcoin-cli getblock <blockhash>
bitcoin-cli getblock <blockhash> 2  # verbose ze szczegółami tx
```

**Implementacja**: `src/rpc/blockchain.cpp`

---

### getblockchaininfo

**Dodane pola PoCX**:
- `base_target` (numeryczny) - Aktualny base target
- `generation_signature` (string hex) - Aktualna sygnatura generacji

**Zmodyfikowane pola PoCX**:
- `difficulty` - Używa obliczenia PoCX (oparte na pojemności)

**Usunięte pola PoCX**:
- `bits`, `target` - Usunięte (specyficzne dla PoW; `mediantime` zostaje zachowany)

**Przykład**:
```bash
bitcoin-cli getblockchaininfo
```

**Implementacja**: `src/rpc/blockchain.cpp`

---

### getchainstates

**Dodane pola PoCX** (na każdy chainstate):
- `base_target` (numeryczny) - Base target trudności PoCX
- `generation_signature` (string hex) - Sygnatura generacji PoCX

**Usunięte pola PoCX**:
- `bits`, `target` - Usunięte (specyficzne dla PoW)

**Implementacja**: `src/rpc/blockchain.cpp`

---

### gettransaction, listtransactions, listsinceblock

**Dodane pola PoCX**:
- `pocx_type` (string, opcjonalny) - `assignment` lub `revocation`, jeśli transakcja zawiera znacznik OP_RETURN PoCX; w przeciwnym razie nieobecne

**Implementacja**: `src/wallet/rpc/transactions.cpp`

---

### getblocktemplate

**Dodane pola PoCX**:
- `generation_signature` (string hex) - Dla wydobycia w puli
- `base_target` (numeryczny) - Dla wydobycia w puli

**Usunięte pola PoCX**:
- `target` - Usunięty (zastąpiony przez `base_target`)
- `noncerange` - Usunięty (specyficzny dla PoW)
- `bits` - Usunięty (specyficzny dla PoW)

**Uwagi**:
- Nadal zawiera pełne dane transakcji do konstrukcji bloku
- Używany przez serwery pul do skoordynowanego wydobycia

**Przykład**:
```bash
bitcoin-cli getblocktemplate '{"rules": ["segwit"]}'
```

**Implementacja**: `src/rpc/mining.cpp`

---

### submitblock

**Modyfikacje PoCX**:
- Jeśli zgłoszony blok nie zawiera podpisu, węzeł podpisuje go w miejscu kluczem efektywnego podpisującego z portfela (portfel przechowujący ten klucz musi być załadowany i odblokowany)
- Blok, który jest już podpisany, jest przetwarzany bez zmian
- Jeśli bloku nie można podpisać, zgłaszany jest błąd `RPC_INVALID_ADDRESS_OR_KEY`

**Implementacja**: `src/rpc/mining.cpp`

---

## Wyłączone i ograniczone RPC

Następujące RPC specyficzne dla PoW są wyłączone lub ograniczone w trybie PoCX:

### getnetworkhashps
- **Powód**: Hash rate nie dotyczy Proof of Capacity
- **Alternatywa**: Użyj `getdifficulty` dla szacunku pojemności sieci

### getmininginfo
- **Powód**: Zwraca informacje specyficzne dla PoW
- **Alternatywa**: Użyj `get_mining_info` (specyficzne dla PoCX)

### generate, generatetoaddress, generatetodescriptor, generateblock
- **Status**: Dostępne jako ukryte polecenia (`generatetoaddress`, `generatetodescriptor`, `generateblock` działają w regtest na potrzeby testów; `generate` to zaślepka, która zawsze zwraca `RPC_METHOD_NOT_FOUND`, tak jak w Bitcoin Core)
- **Uwaga**: Na regtest polecenia te kują bloki z deterministycznym dowodem syntetycznym podpisanym przez wbudowane konto regtest; nie biorą w tym udziału ani pliki plot, ani portfel. Przy ustawionym mocktime (`-mocktime` / `setmocktime`) zegar jest przesuwany do czasu kucia; w przeciwnym razie wywołanie kończy się błędem "block not yet forgeable", dopóki deadline nie upłynie. Zobacz [Rebuilding Regtest](../../rebuilding-regtest.md)
- **Produkcja**: Użyj zewnętrznego plottera + górnika + `submit_nonce`

**Implementacja**: `src/rpc/mining.cpp`

---

## Przykłady integracji

### Integracja zewnętrznego górnika

**Podstawowa pętla wydobycia**:
```python
import requests
import time

RPC_URL = "http://user:pass@localhost:8332"

def rpc_call(method, params=[]):
    payload = {
        "jsonrpc": "2.0",
        "id": "miner",
        "method": method,
        "params": params
    }
    response = requests.post(RPC_URL, json=payload).json()
    if response.get("error"):
        raise RuntimeError(f"{response['error']['code']}: {response['error']['message']}")
    return response["result"]

# Pętla wydobycia
while True:
    # 1. Pobierz parametry wydobycia
    info = rpc_call("get_mining_info")

    gen_sig = info["generation_signature"]
    base_target = info["base_target"]
    height = info["height"]

    # 2. Skanuj pliki plot (zewnętrzna implementacja)
    best_nonce = scan_plots(gen_sig, height)

    # 3. Zgłoś najlepsze rozwiązanie (rpc_call zgłasza RuntimeError przy odrzuceniu)
    try:
        result = rpc_call("submit_nonce", [
            info["block_hash"],
            height,
            gen_sig,
            base_target,
            best_nonce["account_id"],
            best_nonce["seed"],
            best_nonce["nonce"],
            best_nonce["compression"],
            best_nonce["raw_quality"]
        ])
        print(f"Solution accepted! Quality: {result['raw_quality']}, "
              f"Forge time: {result['poc_time']}s")
    except RuntimeError as e:
        print(f"Rejected: {e}")

    # 4. Czekaj na następny blok
    time.sleep(10)  # Interwał odpytywania
```

---

### Wzorzec integracji puli

**Przepływ pracy serwera puli**:
1. Górnicy tworzą przydziały kucia na adres puli
2. Pula uruchamia portfel z kluczami adresu kucia
3. Pula wywołuje `get_mining_info` i dystrybuuje do górników
4. Górnicy zgłaszają rozwiązania przez pulę (nie bezpośrednio do łańcucha)
5. Pula waliduje i wywołuje `submit_nonce` z kluczami puli
6. Pula dystrybuuje nagrody zgodnie z polityką puli

**Zarządzanie przydziałami**:
```bash
# Górnik tworzy przydział (z portfela górnika)
bitcoin-cli create_assignment "pocx1qminer_plot..." "pocx1qpool..."

# Czekaj na aktywację (30 bloków mainnet)

# Pula sprawdza status przydziału
bitcoin-cli get_assignment "pocx1qminer_plot..."

# Pula może teraz zgłaszać nonce'y dla tego plotu
# (portfel puli musi mieć klucz prywatny pocx1qpool...)
```

---

### Zapytania eksploratora bloków

**Zapytanie o dane bloku PoCX**:
```bash
# Pobierz najnowszy blok
BLOCK_HASH=$(bitcoin-cli getbestblockhash)

# Pobierz szczegóły bloku z dowodem PoCX
BLOCK=$(bitcoin-cli getblock $BLOCK_HASH 2)

# Wyodrębnij pola specyficzne dla PoCX
echo $BLOCK | jq '{
  height: .height,
  time_since_last: .time_since_last_block,
  poc_time: .poc_time,
  base_target: .base_target,
  generation_signature: .generation_signature,
  pocx_proof: .pocx_proof,
  signer_address: .signer_address,
  plot_address: .pocx_proof.account_id
}'
```

**Wykrywanie transakcji przydziałów**:
```bash
# Skanuj transakcję pod kątem OP_RETURN
TX=$(bitcoin-cli getrawtransaction <txid> 1)

# Sprawdź znacznik przydziału (POCX = 0x504f4358)
echo $TX | jq '.vout[] | select(.scriptPubKey.asm | startswith("OP_RETURN 504f4358"))'
```

---

## Obsługa błędów

### Typowe wzorce błędów

**Niezgodność wysokości** (zgłaszane `RPC_INVALID_PARAMETER`, kod -8):
```json
{
  "code": -8,
  "message": "Invalid height: expected 12346, got 12345"
}
```
**Rozwiązanie**: Ponownie pobierz informacje wydobycia, łańcuch poszedł do przodu

**Niezgodność sygnatury generacji** (zgłaszane `RPC_VERIFY_REJECTED`, kod -26):
```json
{
  "code": -26,
  "message": "Generation signature mismatch"
}
```
**Rozwiązanie**: Ponownie pobierz informacje wydobycia, przybył nowy blok

**Brak klucza prywatnego**:
```json
{
  "code": -5,
  "message": "No private key available for effective signer pocx1qforger... (plot: pocx1qplot...)"
}
```
**Rozwiązanie**: Zaimportuj klucz dla adresu plotu lub kucia

**Oczekiwanie na aktywację przydziału**:
```json
{
  "plot_address": "pocx1qplot...",
  "state": "ASSIGNING",
  "activation_height": 12030
}
```
**Rozwiązanie**: Czekaj na upłynięcie opóźnienia aktywacji

---

## Odniesienia do kodu

- **RPC wydobycia**: `src/pocx/rpc/mining.cpp`
- **RPC przydziałów**: `src/pocx/rpc/assignments.cpp`, `src/pocx/rpc/assignments_wallet.cpp`
- **RPC blockchainu**: `src/rpc/blockchain.cpp`
- **Walidacja dowodu**: `src/pocx/consensus/proof.cpp`, `src/pocx/consensus/signature.cpp`
- **Stan przydziału**: `src/pocx/assignments/assignment_state.cpp`
- **Tworzenie transakcji**: `src/pocx/assignments/transactions.cpp`

---

## Odnośniki wewnętrzne

Powiązane rozdziały:
- [Rozdział 3: Konsensus i wydobycie](3-consensus-and-mining.md) - Szczegóły procesu wydobycia
- [Rozdział 4: Przydziały kucia](4-forging-assignments.md) - Architektura systemu przydziałów
- [Rozdział 6: Parametry sieci](6-network-parameters.md) - Wartości opóźnień przydziałów
- [Rozdział 8: Przewodnik po portfelu](8-wallet-guide.md) - GUI do zarządzania przydziałami

---

[← Poprzedni: Parametry sieci](6-network-parameters.md) | [📘 Spis treści](index.md) | [Dalej: Przewodnik po portfelu →](8-wallet-guide.md)
